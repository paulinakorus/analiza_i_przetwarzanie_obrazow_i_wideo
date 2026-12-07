# Lab 5: SIFT, parowanie punktów kluczowych, RANSAC (notatki)

## Spis treści
1. [Czym jest SIFT](#1-czym-jest-sift)
2. [Etapy algorytmu](#2-etapy-algorytmu)
3. [contrastThreshold: co znaczy „zbyt mały kontrast”](#3-contrastthreshold-co-znaczy-zbyt-mały-kontrast)
4. [edgeThreshold: odrzucanie krawędzi](#4-edgethreshold-odrzucanie-krawędzi)
5. [Nachylenie a krzywizna](#5-nachylenie-a-krzywizna)
6. [Macierz Hessego i krzywizny główne α, β](#6-macierz-hessego-i-krzywizny-główne-α-β)
7. [Dlaczego α i β są prostopadłe](#7-dlaczego-α-i-β-są-prostopadłe)
8. [Deskryptor: 128 liczb](#8-deskryptor-128-liczb)
9. [Użycie w OpenCV](#9-użycie-w-opencv)
10. [Parowanie i test Lowe'a (d1/d2)](#10-parowanie-i-test-lowea-d1d2)
11. [RANSAC i homografia](#11-ransac-i-homografia)
12. [Wnioski z laboratorium](#12-wnioski-z-laboratorium)

---

## 1. Czym jest SIFT

**SIFT** (*Scale-Invariant Feature Transform*, David Lowe, 2004) to:
- **detektor**: znajduje punkty kluczowe, czyli charakterystyczne miejsca (plamki, narożniki, tekstura), które da się ponownie odnaleźć na innym zdjęciu;
- **deskryptor**: dla każdego punktu liczy wektor **128 liczb** opisujący wygląd jego otoczenia.

Najważniejsza cecha to **niezmienniczość** względem przesunięcia, obrotu i skali oraz częściowo oświetlenia i niewielkiej zmiany perspektywy.

---

## 2. Etapy algorytmu

| etap | co się dzieje | co daje |
|---|---|---|
| 1. Przestrzeń skal + DoG | obraz rozmywany Gaussem z rosnącym σ i pomniejszany (oktawy); różnice sąsiednich rozmyć tworzą obrazy **DoG** | wykrywanie plamek o różnych rozmiarach |
| 2. Ekstrema + filtracja | kandydat = ekstremum wśród 26 sąsiadów (8 w poziomie + 9 wyżej + 9 niżej); odrzucenie słabych (`contrastThreshold`) i krawędziowych (`edgeThreshold`) | położenie (x, y) i **skala** punktu |
| 3. Orientacja | histogram kierunków gradientu (36 przedziałów po 10°); dominujący kierunek to orientacja | **niezmienniczość obrotowa** |
| 4. Deskryptor | siatka 4×4 komórek × histogram 8 kierunków | wektor 128 liczb |

- **Oktawa** to zakres skal, w którym rozmycie rośnie dwukrotnie. Potem obraz zmniejsza się o połowę i proces się powtarza.
- Skala, na której znaleziono ekstremum, daje **niezmienniczość skalową**: ta sama plamka na powiększonym obrazie pojawi się na większym σ.
- Jeśli drugi kierunek w histogramie orientacji ma ≥ 80% maksimum, powstaje dodatkowy punkt z drugą orientacją.

---

## 3. contrastThreshold: co znaczy „zbyt mały kontrast”

**Kontrast** = wartość DoG w punkcie, |D(x, y, σ)|, czyli **o ile plamka różni się jasnością od otoczenia** w danej skali.

- duże |D| oznacza wyraźną plamkę (ciemne jądro na jasnym tle, źrenica);
- małe |D| oznacza ledwo widoczną zmianę: szum, artefakty JPEG, lekko ciemniejszy piksel na skórze.

Ekstremum lokalne w DoG znajdzie się **zawsze**, nawet na jednolitym tle, bo szum tworzy małe „pagórki”. Takie punkty są **niestabilne**: na innym zdjęciu znikają lub się przesuwają, a ich deskryptor opisuje szum.

Warunek pozostawienia punktu (jasność w zakresie [0, 1]):

```
|D(x)| ≥ contrastThreshold / nOctaveLayers      (domyślnie 0.04 / 3 ≈ 0.013)
```

**Większy `contrastThreshold` = ostrzejszy filtr = mniej punktów.**

| `contrastThreshold` | cells | lena | co zostało |
|---|---|---|---|
| 0.01 | 2262 | 2116 | także szum na tle i skórze |
| 0.04 (domyślnie) | 705 | 1112 | jądra, włosy, oczy, kapelusz |
| 0.16 | 51 | 26 | tylko najwyraźniejsze jądra i oczy |

Intuicja: obraz DoG to mapa terenu, a `contrastThreshold` to **minimalna wysokość wzgórza**, żeby uznać je za punkt.

---

## 4. edgeThreshold: odrzucanie krawędzi

DoG reaguje silnie również na **krawędzie**. Kontrast tego nie odróżni, różnica jest w **kształcie** odpowiedzi:

```
PLAMKA (kopiec)                    KRAWĘDŹ (wał)
jasność zmienia się                jasność zmienia się tylko
we WSZYSTKICH kierunkach           W POPRZEK, wzdłuż prawie wcale
```

**Dlaczego krawędź jest złym punktem?** Wzdłuż krawędzi wszystko wygląda tak samo, więc:
- położenie ekstremum **„ślizga się”** wzdłuż krawędzi przy najmniejszym szumie;
- na drugim zdjęciu punkt pojawia się w innym miejscu tej samej krawędzi;
- deskryptory różnych miejsc krawędzi są prawie identyczne, co daje błędne pary.

To tzw. **problem apertury** (*aperture problem*).

**Większy `edgeThreshold` = łagodniejszy filtr = więcej punktów** (odwrotnie niż `contrastThreshold`).

| `edgeThreshold` | próg (r+1)²/r | cells | lena |
|---|---|---|---|
| 2 | 4.5 | 256 | 149 |
| 10 (domyślnie) | 12.1 | 705 | 1112 |
| 30 | 32.0 | 748 | 1469 |

- **cells:** mały przyrost, bo jądra to owalne plamki, krawędzi prawie nie ma;
- **lena:** duży przyrost, bo nowe punkty pojawiają się wzdłuż ronda kapelusza, konturu ramienia i ram w tle.

> `contrastThreshold` sprawdza, **czy odpowiedź jest dostatecznie silna**.
> `edgeThreshold` sprawdza, **czy ma dobry kształt** (plamka, a nie krawędź).
> Punkt musi przejść **oba** testy.

---

## 5. Nachylenie a krzywizna

| | nachylenie (1. pochodna) | krzywizna (2. pochodna) |
|---|---|---|
| mówi | **jak stromo** jest w danym miejscu | **jak zmienia się nachylenie**, czyli czy teren się wygina |
| płaska droga | 0 | 0 |
| równy podjazd | duże | **0**, bo nachylenie stałe |
| szczyt pagórka | **0** | **duża, ujemna** |
| dno doliny | **0** | **duża, dodatnia** |

Przykład 1D:

```
wysokość:    2    5    6    5    2       (kopiec)
nachylenie:   +3   +1   -1   -3          różnice sąsiednich wysokości
krzywizna:      -2   -2   -2             różnice sąsiednich nachyleń

wysokość:    2    4    6    8   10       (równy stok)
nachylenie:   +2   +2   +2   +2
krzywizna:      0    0    0              prosty stok: krzywizna 0
```

**Dlaczego w SIFT krzywizna?** Punkt kluczowy to ekstremum DoG, gdzie nachylenie zawsze wynosi 0 i niczego nie mówi. Krzywizna mówi, **jak wygląda szczyt**: kopiec (dobry punkt) czy wał (krawędź).

---

## 6. Macierz Hessego i krzywizny główne α, β

```
H = | Dxx  Dxy |
    | Dxy  Dyy |
```

| element | znaczenie | obliczenie na pikselach |
|---|---|---|
| Dxx | krzywizna w **poziomie** | D(x+1,y) + D(x−1,y) − 2·D(x,y) |
| Dyy | krzywizna w **pionie** | D(x,y+1) + D(x,y−1) − 2·D(x,y) |
| Dxy | „skręcenie”, ważne przy strukturach **ukośnych** | [D(x+1,y+1) − D(x+1,y−1) − D(x−1,y+1) + D(x−1,y−1)] / 4 |

Krzywizna w dowolnym kierunku θ:

```
k(θ) = Dxx·cos²θ + 2·Dxy·sinθ·cosθ + Dyy·sin²θ
```

**Wartości własne** macierzy H to **krzywizny główne**:
- **α**: największa krzywizna, czyli kierunek, w którym teren „zakręca” najmocniej;
- **β**: najmniejsza krzywizna, czyli kierunek do niego prostopadły.

Wartości własne same znajdują najważniejsze kierunki, **niezależnie od obrotu struktury** na obrazie.

### Przykłady

```
a) okrągła plamka         b) krawędź pionowa          c) krawędź ukośna 45°
H = | −10   0 |           H = | −10    0  |            H = | −5   5 |
    |   0 −10 |               |   0  −0.2 |                |  5  −5 |
α = β = −10               α = −10, β = −0.2           α = −10, β = 0
α/β = 1                   α/β = 50                    α/β = ∞
```

Przykład c pokazuje, po co jest Dxy: same Dxx = Dyy = −5 wyglądałyby jak okrągła plamka.

### Stosunek r = α/β jako miara „krawędziowości”

| kształt | α | β | α/β | edgeThreshold = 10 |
|---|---|---|---|---|
| okrągły kopiec | duża | duża, równa α | ≈ 1 | zostaje |
| owalny kopiec (wydłużone jądro) | duża | mniejsza | 2–5 | zostaje |
| wał (krawędź) | duża | ≈ 0 | bardzo duży | **odrzucony** |
| siodło (Det < 0) | różne znaki | | | **odrzucony** |

![Krzywizny główne: kopiec, owalny kopiec, wał](img/krzywizny.png)

Jak czytać rysunek:
- **kolumna 1:** obraz DoG jako teren (3D);
- **kolumna 2:** poziomice z góry; okręgi oznaczają kopiec, elipsy owalny kopiec, równoległe linie wał. Czerwona strzałka (α) i niebieska (β) są prostopadłe;
- **kolumna 3:** przekroje przez szczyt; czerwony ostro opada (duże α), niebieski łagodnie albo wcale (małe β);
- **kolumna 4:** krzywizna w każdym kierunku (wykres biegunowy): okrąg, „ósemka”, ósemka zwężona prawie do zera.

### Test w praktyce (bez liczenia wartości własnych)

```
Tr(H)  = Dxx + Dyy        = α + β
Det(H) = Dxx·Dyy − Dxy²   = α·β

punkt zostaje, jeśli:   Tr(H)² / Det(H)  <  (r + 1)² / r,     r = edgeThreshold
```

| przypadek | α/β | Tr²/Det | próg przy r = 10: 12.1 |
|---|---|---|---|
| okrągła plamka | 1 | 4.0 | zostaje |
| wydłużona plamka | 5 | 7.2 | zostaje |
| krawędź | 20 | 22.05 | odrzucona |

---

## 7. Dlaczego α i β są prostopadłe

Wzór na krzywiznę da się przekształcić (wzory na cos²θ, sin²θ, sin2θ):

```
k(θ) = (Dxx + Dyy)/2 + (Dxx − Dyy)/2 · cos2θ + Dxy · sin2θ
     = M + R · cos(2θ − φ)
```

Kluczowe jest **2θ**: krzywizna to cosinus o okresie **180°**, więc maksimum i minimum dzieli połowa okresu, czyli **90°**.

**Intuicja:** idąc w kierunku θ i θ+180°, poruszasz się po tej samej prostej, więc krzywizna jest ta sama. Cykl trwa 180°, maksimum i minimum przeplatają się co 90°.

**Sprawdzenie** dla H = [[−5, 5], [5, −5]]: k(θ) = −5 + 5·sin2θ. Dla θ = 45° wychodzi 0 (β, wzdłuż krawędzi), dla θ = 135° wychodzi −10 (α, w poprzek). Różnica kątów: 90°.

**Algebra liniowa:** H jest **symetryczna** (∂²D/∂x∂y = ∂²D/∂y∂x), a macierz symetryczna ma zawsze prostopadłe wektory własne (twierdzenie spektralne).

**Intuicja geometryczna:** poziomice wokół szczytu to elipsy. Krótka oś elipsy to α, długa to β, a osie elipsy są zawsze prostopadłe.

**Przypadek szczególny:** przy α = β (okrągły kopiec) mamy R = 0, a krzywizna jest jednakowa w każdym kierunku, więc żaden kierunek nie jest wyróżniony.

---

## 8. Deskryptor: 128 liczb

### Krok po kroku
1. **Okno wokół punktu**: rozmiar zależy od **skali** punktu, a okno jest **obrócone o orientację**. Zawartość okna wygląda więc tak samo po obrocie i przeskalowaniu obrazu.
2. **Gradienty**: każdy piksel daje strzałkę (kierunek od ciemnego do jasnego i siłę zmiany). Kierunki są liczone **względem orientacji punktu**. Każdy gradient dostaje **wagę gaussowską**, czyli bliżej środka liczy się bardziej.
3. **Siatka 4×4 komórek**, a w każdej **histogram 8 kierunków** (co 45°).
4. **Sklejenie**: 16 histogramów × 8 = **128 liczb**.
5. **Normalizacja**: do długości 1 (odporność na jasność i kontrast), potem przycięcie wartości > 0.2 (żeby jedna silna krawędź nie dominowała) i ponowna normalizacja. OpenCV mnoży jeszcze przez 512 i ogranicza do 0–255.

### Co jest w histogramie
- **oś X:** kierunek gradientu (8 przedziałów);
- **oś Y:** **suma długości** gradientów w danym kierunku, a nie liczba pikseli.

```
piksel  kierunek  długość        histogram komórki:
  A       0°        5.0          0°   45°  90°  135° 180° 225° 270° 315°
  B       0°        4.0          9.0  0    1.0  0    0.2  0    0    0
  C      90°        1.0          ▇▇▇▇▇     ▇         ▁
  D     180°        0.2
```

Silna krawędź (A, B) liczy się bardziej niż szum (D).

To **nie** jest histogram jasności:

| histogram jasności | histogram gradientów (SIFT) |
|---|---|
| X: jasność 0–255 | X: **kierunek** zmiany jasności |
| Y: liczba pikseli | Y: **suma siły** gradientów |
| jak jasny jest obraz | **jakie krawędzie i w którą stronę** |

### 4×4 i 8: dwie różne rzeczy

- **4×4 = 16 komórek**: podział **przestrzeni**, czyli **gdzie** w otoczeniu punktu;
- **8 = przedziały kierunku**: słupki histogramu, czyli **w którą stronę** biegną krawędzie.

```
     ┌────┬────┬────┬────┐
     │ K1 │ K2 │ K3 │ K4 │        każda komórka K ma własny
     ├────┼────┼────┼────┤        histogram 8 liczb
     │ K5 │ K6 │ K7 │ K8 │
     ├────┼────●────┼────┤        ● = punkt kluczowy
     │ K9 │K10 │K11 │K12 │
     ├────┼────┼────┼────┤
     │K13 │K14 │K15 │K16 │
     └────┴────┴────┴────┘

des = [ K1: 8 liczb | K2: 8 liczb | ... | K16: 8 liczb ]
        0–7           8–15                 120–127

indeks = numer_komórki · 8 + numer_kierunku     (numeracja od 0)
```

| indeks | komórka (gdzie) | kierunek |
|---|---|---|
| `des[0]` | K1, lewy górny | 0° → |
| `des[2]` | K1, lewy górny | 90° ↑ |
| `des[8]` | K2 | 0° → |
| `des[127]` | K16, prawy dolny | 315° ↘ |

**Dlaczego nie jeden histogram na całe okno?** Wiedziałby tylko, **jakie** kierunki krawędzi występują, ale nie **gdzie**. Różne fragmenty z tymi samymi krawędziami w innych miejscach dałyby ten sam opis.

**Dlaczego histogramy, a nie surowe piksele?** Histogram nie zapamiętuje dokładnej pozycji gradientu w komórce, więc przesunięcie o 1–2 piksele lub lekkie zniekształcenie prawie go nie zmienia.

---

## 9. Użycie w OpenCV

### 9.1. Schemat ogólny

W OpenCV wszystkie detektory i deskryptory (SIFT, ORB, AKAZE, …) dziedziczą po klasie bazowej `cv::Feature2D`. Mają więc **ten sam interfejs**: tworzysz obiekt, a potem wołasz `detect`, `compute` lub `detectAndCompute`. Zamiana SIFT na inny detektor wymaga zmiany jednej linijki.

```python
import cv2

img = cv2.imread('obraz.jpg')                  # BGR, uint8

sift = cv2.SIFT_create()                       # 1. obiekt detektora (tu parametry)
kp = sift.detect(img, None)                    # 2a. tylko punkty kluczowe
kp, des = sift.compute(img, kp)                # 2b. deskryptory: NADPISZ kp!
kp, des = sift.detectAndCompute(img, None)     # 2a + 2b naraz
```

### 9.2. `cv2.SIFT_create(...)`: tworzenie detektora

Tworzy obiekt i zapamiętuje parametry. Sam niczego nie liczy, więc jeden obiekt można używać dla wielu obrazów:

```python
sift = cv2.SIFT_create(contrastThreshold=0.08, edgeThreshold=5)
kp1, des1 = sift.detectAndCompute(img1, None)
kp2, des2 = sift.detectAndCompute(img2, None)   # te same parametry dla obu obrazów
```

> Oba obrazy, które będą parowane, powinny być przetworzone **tym samym** detektorem z **tymi samymi** parametrami. Inaczej deskryptory nie są porównywalne.

#### Parametry szczegółowo

| parametr | domyślnie | co robi | kiedy zmieniać |
|---|---|---|---|
| `nfeatures` | 0 | sortuje punkty według `response` i zostawia N najsilniejszych; 0 = wszystkie | gdy punktów jest za dużo (szybsze parowanie) albo chcesz porównać obrazy przy tej samej liczbie punktów |
| `nOctaveLayers` | 3 | liczba poziomów skali w oktawie; więcej poziomów to gęstsze próbkowanie skali | rzadko; więcej daje trochę więcej punktów i wolniejsze działanie |
| `contrastThreshold` | 0.04 | minimalny kontrast ekstremum DoG; efektywny próg = wartość / `nOctaveLayers` | zwiększ przy zaszumionych obrazach; zmniejsz przy obrazach o niskim kontraście (mało punktów) |
| `edgeThreshold` | 10 | maksymalny stosunek krzywizn α/β | zmniejsz, aby usunąć punkty krawędziowe; zwiększ, gdy punktów jest za mało |
| `sigma` | 1.6 | rozmycie startowe pierwszej oktawy | zwiększ dla miękkich lub zaszumionych zdjęć (pomija najdrobniejsze detale) |

**Uwaga:** OpenCV domyślnie **dwukrotnie powiększa obraz** przed budową piramidy (oktawa −1). Dzięki temu wykrywa bardzo drobne struktury. Stąd na Lenie punkty o `size` ok. 2.5 px.

### 9.3. `detect(image, mask)`: tylko punkty

```python
kp = sift.detect(img, None)
print(len(kp))          # liczba punktów
```

- **wejście:** obraz (kolorowy jest automatycznie konwertowany do szarości przez `cvtColor(..., COLOR_BGR2GRAY)`, więc kolor nie wpływa na wynik) i maska;
- **wyjście:** lista (krotka) obiektów `cv2.KeyPoint`;
- **kiedy:** gdy chcesz tylko **zobaczyć lub policzyć** punkty (zad. 1 i 2).

**Maska** ogranicza szukanie do fragmentu obrazu:

```python
mask = np.zeros(img.shape[:2], np.uint8)       # 0 = pomiń
mask[100:300, 200:400] = 255                   # 255 = szukaj tylko w tym prostokącie
kp = sift.detect(img, mask)
```

Przydaje się, gdy wiadomo, gdzie może być obiekt, albo trzeba wykluczyć np. ramkę zdjęcia czy znak wodny.

### 9.4. `compute(image, keypoints)`: deskryptory

```python
kp, des = sift.compute(img, kp)
```

- **wejście:** obraz i lista punktów (np. z `detect`);
- **wyjście:** **nowa lista punktów** oraz macierz deskryptorów.

**Pułapka: `compute` modyfikuje listę punktów.** Może:
- **usunąć** punkty, dla których okna deskryptora nie da się wyciąć (za blisko brzegu);
- zmienić ich parametry.

Dlatego **zawsze** trzeba przypisać wynik z powrotem do `kp`:

```python
kp, des = sift.compute(img, kp)     # DOBRZE: des[i] opisuje kp[i]
_, des = sift.compute(img, kp)      # ŹLE: stara lista kp może mieć inną długość i kolejność
```

Gdyby długości się różniły, parowanie łączyłoby deskryptor jednego punktu ze współrzędnymi innego. Wynik wyglądałby na poprawny, ale homografia byłaby błędna.

### 9.5. `detectAndCompute(image, mask)`: oba kroki naraz

```python
kp, des = sift.detectAndCompute(img, None)
```

- daje to samo co `detect` + `compute`, ale **szybciej**, bo piramida skal jest liczona raz;
- to podstawowe wywołanie przy parowaniu (zad. 3, Lab5.2);
- osobne `detect` i `compute` stosuje się, gdy punkty mają pochodzić z innego detektora albo chcesz je przefiltrować przed liczeniem deskryptorów.

### 9.6. `cv2.KeyPoint`: co opisuje punkt

```python
k = kp[0]
print(k.pt, k.size, k.angle, k.response, k.octave)
# (321.47, 188.02)  19.6  127.3  0.031  8126975
```

| pole | typ | znaczenie | uwagi |
|---|---|---|---|
| `pt` | (float, float) | położenie **(x, y)** | dokładność **podpikselowa**; x = kolumna, y = wiersz (odwrotnie niż indeksowanie `img[y, x]`!) |
| `size` | float | **średnica** otoczenia punktu | proporcjonalna do skali; cells ok. 20 px, lena ok. 2.5 px |
| `angle` | float | orientacja w stopniach (0–360) | po obrocie obrazu o θ zmienia się o ok. −θ |
| `response` | float | siła odpowiedzi (wartość DoG) | im większa, tym wyraźniejszy punkt; według niej działa `nfeatures` |
| `octave` | int | oktawa i warstwa, w której znaleziono punkt | zakodowane bitowo; rzadko potrzebne bezpośrednio |
| `class_id` | int | identyfikator obiektu | SIFT go nie używa (−1) |

**Zamiana listy punktów na tablicę współrzędnych** (potrzebne do `findHomography`):

```python
pts = np.float32([k.pt for k in kp])           # kształt (N, 2)
```

### 9.7. Macierz deskryptorów `des`

```python
print(des.shape, des.dtype)    # (116, 128) float32
print(des[0][:8])              # histogram komórki K1 pierwszego punktu
```

- `numpy.ndarray`, typ `float32`, kształt **N × 128**;
- **wiersz `i` opisuje punkt `kp[i]`**: kolejność jest wspólna;
- wartości w zakresie **0–255** (OpenCV mnoży znormalizowany wektor przez 512 i obcina);
- dlatego **odległości L2 między deskryptorami są rzędu setek**: w zad. 3a typowa para miała ok. 380, a progi wynosiły 200–300;
- jeśli nie wykryto żadnego punktu, `des` jest równe **`None`**, a nie pustą tablicą. Warto to sprawdzić przed parowaniem:

```python
if des is None or len(kp) < 2:
    raise ValueError('za mało punktów kluczowych')
```

### 9.8. Rysowanie punktów: `cv2.drawKeypoints`

```python
vis = cv2.drawKeypoints(img, kp, None, color=(0, 255, 0),
                        flags=cv2.DRAW_MATCHES_FLAGS_DRAW_RICH_KEYPOINTS)
plt.imshow(vis[..., ::-1])     # BGR → RGB dla matplotlib
```

| flaga | co rysuje |
|---|---|
| `DRAW_MATCHES_FLAGS_DEFAULT` | małe kółko w miejscu punktu (bez skali i orientacji) |
| `DRAW_MATCHES_FLAGS_DRAW_RICH_KEYPOINTS` | **okrąg o średnicy `size`** i **odcinek w kierunku `angle`** |
| `DRAW_MATCHES_FLAGS_DRAW_OVER_OUTIMG` | rysuje na istniejącym obrazie wyjściowym (np. drugi kolor na tym samym obrazie) |
| `DRAW_MATCHES_FLAGS_NOT_DRAW_SINGLE_POINTS` | (dla `drawMatches`) nie rysuje punktów bez pary |

Wersja RICH pozwala **zobaczyć niezmienniczość**: po obrocie obrazu okręgi leżą na tych samych strukturach, a odcinki obracają się razem z obrazem.

### 9.9. Najczęstsze błędy

| błąd | skutek | rozwiązanie |
|---|---|---|
| `_, des = compute(...)` zamiast `kp, des = ...` | deskryptory nie odpowiadają punktom | zawsze nadpisuj `kp` |
| różne parametry SIFT dla obu obrazów | gorsze parowanie | jeden obiekt `sift` dla obu |
| `des is None` (brak punktów) | błąd w matcherze | sprawdź przed parowaniem |
| pomylenie (x, y) z [wiersz, kolumna] | punkty w złym miejscu | `x, y = k.pt` → `img[int(y), int(x)]` |
| `plt.imshow(img)` bez konwersji | zamienione kolory (czerwony ↔ niebieski) | `img[..., ::-1]` |

---

## 10. Parowanie i test Lowe'a (d1/d2)

### 10.1. Idea parowania

Mając deskryptory dwóch obrazów, dla każdego punktu z obrazu **query** szukamy punktu z obrazu **train** o **najbardziej podobnym deskryptorze**, czyli najmniejszej odległości w przestrzeni 128-wymiarowej.

- położenie punktów **nie jest brane pod uwagę**, liczy się tylko wygląd otoczenia;
- dopasowanie znajdzie się **zawsze**, lepsze lub gorsze, nawet dla punktu, który na drugim obrazie w ogóle nie występuje (np. tło). Dlatego potrzebna jest filtracja.

**Query i train:**

| | query | train |
|---|---|---|
| rola | obraz, **dla którego punktów** szukamy par | obraz, **w którym** szukamy |
| liczba par z `match` | po jednej na każdy punkt query | punkt train może być wybrany wiele razy |
| w zad. 3 | `table` (scena) | `coke` (wzorzec) |
| w Lab5.2 | `offset` | `base` |

```python
matches = matcher.match(des_query, des_train)
# m.queryIdx → indeks w kp_query, m.trainIdx → indeks w kp_train
```

### 10.2. Miara odległości

| typ deskryptora | przykłady | miara | stała OpenCV |
|---|---|---|---|
| zmiennoprzecinkowy | SIFT, SURF | euklidesowa L2 (lub L1) | `cv2.NORM_L2` |
| binarny | ORB, BRIEF, BRISK | Hamminga (liczba różnych bitów) | `cv2.NORM_HAMMING` |

Odległość L2 między deskryptorami a i b:

```
d(a, b) = sqrt( (a₀ − b₀)² + (a₁ − b₁)² + … + (a₁₂₇ − b₁₂₇)² )
```

Mała odległość oznacza podobne histogramy gradientów, czyli prawdopodobnie ten sam fragment sceny.

### 10.3. Rodzaje matcherów

```python
bf = cv2.BFMatcher_create(cv2.NORM_L2)                 # brute force
flann = cv2.FlannBasedMatcher_create()                 # przybliżone wyszukiwanie (FLANN)
# albo: cv2.DescriptorMatcher_create(cv2.DESCRIPTOR_MATCHER_BRUTEFORCE)
```

| matcher | jak działa | zalety | wady |
|---|---|---|---|
| **BFMatcher** | porównuje każdy z każdym | dokładny, prosty | wolny przy tysiącach punktów (N·M porównań) |
| **FLANN** | struktury drzewiaste, przybliżone najbliższe sąsiedztwo | bardzo szybki dla dużych zbiorów | wynik przybliżony; wymaga konfiguracji |

W laboratorium (setki do kilku tysięcy punktów) BFMatcher w zupełności wystarcza.

**`crossCheck=True`** (tylko BFMatcher z `match`) zostawia parę tylko wtedy, gdy A jest najlepsze dla B **i** B jest najlepsze dla A. To prosta filtracja wzajemności. Nie działa razem z `knnMatch(k=2)`.

### 10.4. `match` a `knnMatch`

```python
matches = matcher.match(des_q, des_t)          # lista DMatch: 1 najlepszy kandydat na punkt
knn = matcher.knnMatch(des_q, des_t, k=2)      # lista list: k najlepszych kandydatów na punkt
```

| | `match` | `knnMatch(k)` |
|---|---|---|
| wynik | `[DMatch, DMatch, …]` | `[[DMatch, DMatch], [DMatch, DMatch], …]` |
| na każdy punkt query | 1 para | k par, posortowanych od najlepszej |
| użycie | filtracja progiem bezwzględnym | test Lowe'a (k=2), wykrywanie wielu wystąpień obiektu (k > 2) |
| rysowanie | `cv2.drawMatches` | `cv2.drawMatchesKnn` |

**Obiekt `cv2.DMatch`:**

| pole | znaczenie |
|---|---|
| `queryIdx` | indeks punktu w obrazie query (`kp_query[m.queryIdx]`) |
| `trainIdx` | indeks punktu w obrazie train (`kp_train[m.trainIdx]`) |
| `distance` | odległość deskryptorów (im mniejsza, tym podobniejsze) |
| `imgIdx` | numer obrazu train (gdy matcher ma ich kilka) |

### 10.5. Filtracja 1: próg bezwzględny

```python
good = [m for m in matches if m.distance < 250]
```

Wyniki z zad. 3a (coke/table, 295 par):

| próg | par | udział par na puszce |
|---|---|---|
| brak | 295 | 79% |
| 300 | 71 | 90% |
| 250 | 36 | 92% |
| 200 | 14 | 86% |

**Problemy:**
- wartość odległości zależy od obrazu, tekstury i oświetlenia, więc **dobry próg dla jednej pary obrazów nie pasuje do innej**;
- rozkłady odległości par dobrych i złych **mocno na siebie zachodzą**, więc żaden próg ich nie rozdziela;
- zbyt ostry próg zostawia pary skupione w jednym miejscu obiektu (tu na napisie), co utrudnia wyznaczenie transformacji.

### 10.6. Filtracja 2: test Lowe'a (ratio test)

**Idea:** zamiast pytać, czy najlepszy kandydat jest dostatecznie blisko, pytamy, **czy najlepszy kandydat jest wyraźnie lepszy od drugiego**.

```python
knn = matcher.knnMatch(des_q, des_t, k=2)
good = [m for m, n in knn if m.distance < 0.75 * n.distance]
#        m = najlepszy (d1), n = drugi najlepszy (d2)
```

**Dlaczego to działa:**

```
punkt na unikalnym fragmencie (np. litera „C” logo):
  d1 = 120  (właściwe miejsce)
  d2 = 380  (przypadkowe miejsce)       d1/d2 = 0.32  →  zostaje ✓

punkt na powtarzalnej teksturze (np. wzór obrusu):
  d1 = 300  (jeden z podobnych kwadratów)
  d2 = 310  (inny podobny kwadrat)      d1/d2 = 0.97  →  odrzucony ✗

punkt bez odpowiednika (tło, którego nie ma na drugim obrazie):
  d1 = 410, d2 = 425                    d1/d2 = 0.96  →  odrzucony ✗
```

- poprawna para ma zwykle **jednego** wyraźnie najlepszego kandydata;
- błędna para to najczęściej przypadkowy wybór spośród wielu podobnie (źle) pasujących, więc d1 ≈ d2;
- test jest **względny**, więc nie zależy od bezwzględnej skali odległości. Ten sam próg (0.7–0.8) działa dla różnych obrazów.

**Dobór progu:**

| próg d1/d2 | efekt |
|---|---|
| 0.6 | mało par, bardzo pewnych (zad. 3a: 12 par, 100% na puszce) |
| 0.7–0.8 | typowy kompromis (zad. 3a, 0.75: 24 pary, 100% na puszce) |
| 0.9 | dużo par, coraz więcej błędnych (zad. 3a: 72 pary, 96%) |
| 1.0 | brak filtracji |

Lowe w artykule: przy progu 0.8 odpada ok. **90% fałszywych** par i tylko ok. **5% poprawnych**.

**Zabezpieczenie:** `knnMatch` może zwrócić mniej niż k kandydatów (gdy obraz train ma bardzo mało punktów). Bezpieczna wersja:

```python
good = [p[0] for p in knn if len(p) == 2 and p[0].distance < 0.75 * p[1].distance]
```

### 10.7. Rysowanie par

```python
vis = cv2.drawMatches(img_q, kp_q, img_t, kp_t, good, None,
                      matchColor=(0, 255, 0), singlePointColor=(0, 0, 255),
                      matchesMask=None,       # lista 0/1: które pary rysować (np. tylko inliery)
                      flags=cv2.DrawMatchesFlags_NOT_DRAW_SINGLE_POINTS)
```

- kolejność argumentów musi odpowiadać `match(des_q, des_t)`: najpierw obraz i punkty **query**, potem **train**;
- `matchesMask` pozwala narysować np. tylko pary zaakceptowane przez RANSAC;
- **jak ocenić wynik wzrokowo:** dobre pary tworzą „wiązkę” w miarę równoległych linii, a błędne pary **krzyżują się** i prowadzą w przypadkowe miejsca.

### 10.8. Podsumowanie filtracji

| metoda | kryterium | zalety | wady |
|---|---|---|---|
| brak | – | wszystkie pary | dużo błędnych (tło, powtarzalne tekstury) |
| próg bezwzględny | `d1 < T` | prosta | T zależy od obrazu; brak uniwersalnej wartości |
| test Lowe'a | `d1 < r · d2` | odporny, uniwersalny próg | odrzuca też poprawne pary na powtarzalnych wzorach |
| cross-check | A↔B wzajemnie najlepsze | prosta | słabsza od testu Lowe'a |

Żadna filtracja deskryptorowa nie sprawdza **geometrii**. To robi dopiero RANSAC.

---

## 11. RANSAC i homografia

### 11.1. Po co geometria

Parowanie ocenia pary **pojedynczo**, tylko na podstawie wyglądu. Nawet po teście Lowe'a zostają błędne pary, np. litera „o” dopasowana do innej litery „o” w napisie.

Wiemy jednak, że **poprawne pary muszą być zgodne z jednym przekształceniem geometrycznym**: jeśli puszka na drugim zdjęciu jest powiększona 1.6 razy i przesunięta, to wszystkie jej punkty przesunęły się w ten sam sposób. Błędne pary tego przekształcenia nie spełniają.

### 11.2. Rodzaje przekształceń

| przekształcenie | co potrafi | stopnie swobody | min. par | funkcja OpenCV |
|---|---|---|---|---|
| translacja | przesunięcie | 2 | 1 | – |
| podobieństwo (similarity) | przesunięcie, obrót, skala | 4 | 2 | `estimateAffinePartial2D` |
| afiniczne | + ścinanie, różne skale w osiach; równoległe linie zostają równoległe | 6 | 3 | `estimateAffine2D` |
| **homografia (perspektywa)** | + zmiana perspektywy; równoległe linie mogą się zbiegać | **8** | **4** | `findHomography` |

**Homografia** opisuje, jak **płaszczyzna** wygląda z dwóch różnych położeń kamery, albo dowolną scenę przy **obrocie kamery wokół jej środka**. Dlatego nadaje się do:
- znajdowania płaskiego obiektu (etykieta, książka, logo) na zdjęciu;
- sklejania panoram.

### 11.3. Homografia w praktyce: współrzędne jednorodne

Macierz H ma wymiar 3×3. Punkt (x, y) przekształca się tak:

```
| x' |   | h11 h12 h13 |   | x |
| y' | = | h21 h22 h23 | · | y |      a potem:  x_wynik = x'/w,  y_wynik = y'/w
| w  |   | h31 h32 h33 |   | 1 |
```

Co oznaczają elementy:
- **h11, h12, h21, h22:** obrót, skala, ścinanie (część afiniczna);
- **h13, h23:** przesunięcie;
- **h31, h32:** perspektywa (gdy są równe 0, przekształcenie jest afiniczne);
- **h33:** normalizacja, zwykle 1.

Przykłady z laboratorium:

```
czysta translacja (Lab5.2, offset_2):     obrót 20° (offset_4):              skala 1.5 (offset_5):
| 1  0  200 |                             | 0.940 −0.342  335 |              | 1.5  0   168 |
| 0  1   20 |                             | 0.342  0.940  −41 |              | 0   1.5  −90 |
| 0  0    1 |                             | 0      0        1 |              | 0    0     1 |
                                          (cos20° = 0.940, sin20° = 0.342)
```

### 11.4. Dlaczego nie najmniejsze kwadraty

Metoda najmniejszych kwadratów dopasowuje H tak, by **suma błędów wszystkich par** była najmniejsza. Każda błędna para „ciągnie” wynik w swoją stronę, a jedna para z błędem setek pikseli przeważa wiele dobrych par z błędem 1 px.

W zad. 3b najmniejsze kwadraty dawały ramkę zapadniętą do punktu albo wykręconą, a poprawnie przekształcane były 0–2 pary, **nawet po filtracji**.

### 11.5. RANSAC krok po kroku

**RANSAC** (*Random Sample Consensus*): zamiast dopasowywać model do wszystkich danych, szuka modelu, z którym **zgadza się największa grupa** danych.

```
powtarzaj N razy:
    1. wylosuj minimalną próbkę: 4 pary (tyle trzeba do homografii)
    2. policz z niej macierz H
    3. dla KAŻDEJ pary policz błąd reprojekcji:
           błąd = odległość( H · punkt_src , punkt_dst )
    4. inliery = pary z błędem < próg (np. 5 px)
    5. jeśli inlierów jest więcej niż w najlepszym dotąd modelu, zapamiętaj ten model
na koniec:
    6. dopasuj H ponownie, metodą najmniejszych kwadratów, ale tylko do inlierów najlepszego modelu
```

**Dlaczego to działa:** jeśli wylosowane 4 pary są poprawne, wyznaczona H jest prawdziwa i **wszystkie** poprawne pary się z nią zgadzają, więc inlierów jest dużo. Jeśli wśród 4 par jest choć jedna błędna, H jest przypadkowa i zgadza się z nią tylko kilka par. Błędne pary nie „głosują” zgodnie, bo każda jest błędna inaczej.

**Ile iteracji?** Prawdopodobieństwo, że wylosowana czwórka składa się z samych poprawnych par, wynosi w⁴, gdzie w to udział poprawnych par. Liczba iteracji potrzebna, by z prawdopodobieństwem p trafić choć raz:

```
N = log(1 − p) / log(1 − w⁴)
```

| udział poprawnych par w | N (dla p = 99%) |
|---|---|
| 90% | 5 |
| 50% | 72 |
| 26% (Lab5.2, zad2_1/zad2_2) | ok. 1000 |
| 10% | ok. 46 000 |

Wniosek: **przy małym udziale poprawnych par RANSAC potrzebuje ogromnie wielu losowań** i łatwo trafia na przypadkowy model. Dlatego filtracja przed RANSAC-iem (test Lowe'a) jest tak ważna. W zad. 3b bez filtracji (295 par, większość błędnych) RANSAC dawał zdegenerowaną, „przekręconą” ramkę.

### 11.6. `cv2.findHomography`

```python
src = np.float32([kp_train[m.trainIdx].pt for m in good])    # punkty obrazu, który przekształcamy
dst = np.float32([kp_query[m.queryIdx].pt for m in good])    # punkty obrazu docelowego
H, mask = cv2.findHomography(src, dst, cv2.RANSAC, 5.0)
```

| argument | znaczenie |
|---|---|
| `srcPoints` | punkty obrazu **źródłowego**, tablica `float32` N×2 |
| `dstPoints` | odpowiadające im punkty obrazu **docelowego** |
| `method` | `0` (najmniejsze kwadraty), `cv2.RANSAC`, `cv2.LMEDS`, `cv2.RHO`, `cv2.USAC_MAGSAC` (nowsze ulepszenia RANSAC) |
| `ransacReprojThreshold` | maksymalny błąd (w pikselach), przy którym para jest inlierem; typowo 3–5 px |

| wynik | znaczenie |
|---|---|
| `H` | macierz 3×3 przekształcająca `src → dst`, albo `None`, gdy się nie udało |
| `mask` | tablica N×1 z 0/1; 1 = para jest inlierem |

> **Kierunek ma znaczenie.** `findHomography(src, dst)` daje H przekształcające **src → dst**. W zad. 3b: `coke` (train) → `table` (query), więc src = punkty coke, dst = punkty table. Odwrotne przekształcenie: `np.linalg.inv(H)`.

### 11.7. Użycie macierzy H

**Przekształcenie całego obrazu:**

```python
warped = cv2.warpPerspective(img_src, H, (szerokość_dst, wysokość_dst))
```

Rozmiar wyjścia podaje się jako **(szerokość, wysokość)**, czyli odwrotnie niż `img.shape`. Piksele poza obrazem źródłowym są czarne.

**Przekształcenie pojedynczych punktów** (np. narożników, żeby narysować ramkę obiektu):

```python
h, w = img_src.shape[:2]
corners = np.float32([[0, 0], [w, 0], [w, h], [0, h]]).reshape(-1, 1, 2)   # kształt (N, 1, 2)!
corners_dst = cv2.perspectiveTransform(corners, H)
cv2.polylines(img_dst, [np.int32(corners_dst)], True, (255, 0, 0), 2)
```

`perspectiveTransform` wymaga kształtu **(N, 1, 2)**, a nie (N, 2).

**Panorama: płótno mieszczące oba obrazy** (Lab5.2). Rzut narożników offsetu może mieć ujemne współrzędne, które wypadłyby poza obraz. Rozwiązanie:

```python
# 1. narożniki obu obrazów po przekształceniu
allc = np.vstack([cv2.perspectiveTransform(corners_off, H).reshape(-1, 2),
                  [[0, 0], [wb, 0], [wb, hb], [0, hb]]])
x0, y0 = np.floor(allc.min(0)).astype(int)
x1, y1 = np.ceil(allc.max(0)).astype(int)
# 2. macierz przesunięcia T: wszystko na dodatnie współrzędne
T = np.array([[1, 0, -x0], [0, 1, -y0], [0, 0, 1]], float)
# 3. oba obrazy na wspólne płótno
w_off  = cv2.warpPerspective(offset, T @ H, (x1 - x0, y1 - y0))
w_base = cv2.warpPerspective(base,   T,     (x1 - x0, y1 - y0))
```

`T @ H` oznacza: najpierw H (offset do geometrii base), potem T (przesunięcie na płótno). Kolejność mnożenia macierzy jest od prawej do lewej.

### 11.8. Jak ocenić jakość dopasowania

| miara | co mierzy | pułapka |
|---|---|---|
| **liczba / udział inlierów** | ile par zgadza się z modelem | przy małej liczbie par RANSAC może znaleźć spójny, ale błędny model (zad. 3b: 26 „dobrych” par przy złej ramce) |
| **RMSE reprojekcji inlierów** | jak dokładnie model opisuje swoje inliery | liczony tylko na inlierach, więc **nie wykrywa porażki** (Lab5.2: 2.48 px przy błędnej panoramie) |
| **zgodność obrazów w części wspólnej** (MAE, mapa różnic) | czy całe obrazy się pokrywają | najlepiej oddaje faktyczną jakość |
| **ocena wzrokowa** | nałożenie 50/50, kanały R/G, rzut ramki | podwójne kontury lub „duchy” oznaczają złe dopasowanie |

### 11.9. Kiedy RANSAC + homografia zawodzi

| sytuacja | dlaczego | przykład z lab |
|---|---|---|
| za mało par (< 4) albo prawie same błędne | brak poprawnej próbki do wylosowania | zad. 3b bez filtracji |
| punkty skupione na linii lub w małym obszarze | perspektywa słabo uwarunkowana; małe błędy dają duże zniekształcenia poza obszarem punktów | coke: punkty tylko na napisie, ramka lekko trapezowa |
| obiekt nie jest płaski | homografia zakłada płaszczyznę | puszka (walec), pudełko Mascarpone (paralaksa) |
| scena się zmieniła | kilka niezależnych ruchów, a jedna H opisuje tylko jeden | zad2_1/zad2_2: przestawione przedmioty, 26% inlierów |
| zbyt mała część wspólna | za mało par | (offset_3 przy 21% wspólnej części jeszcze działał) |

### 11.10. Filtracja + RANSAC: podział ról

```
pary z matchera (dużo, wiele błędnych)
   │
   │  test Lowe'a d1/d2      ← odrzuca pary NIEJEDNOZNACZNE (wygląd)
   ▼
pary jednoznaczne (mniej, głównie dobre)
   │
   │  RANSAC                 ← odrzuca pary NIEZGODNE GEOMETRYCZNIE
   ▼
inliery + macierz H
   │
   │  warpPerspective / perspectiveTransform
   ▼
nałożenie obiektu / panorama
```

- **filtracja** zwiększa udział poprawnych par, dzięki czemu RANSAC szybciej i pewniej trafia w dobry model;
- **RANSAC** usuwa błędy, których nie da się wykryć po samym wyglądzie, i wyznacza transformację.

---

## 12. Wnioski z laboratorium

### Zad. 2: niezmienniczość
- Obroty: powtarzalność 67–93%, a **orientacja punktów zmienia się o kąt obrotu** (−29.9° przy 30°, −90.0° przy 90°), **rozmiar o skalę** (0.50, 0.90, 1.50).
- Obrót o 90° jest najlepszy (brak interpolacji).
- Lena pomniejszona 0.5x: tylko 24% powtarzalności, bo drobna tekstura (size ok. 2.5 px) znika. Niezmienniczość skalowa działa tylko, dopóki struktura istnieje na obrazie.
- Nowe punkty pojawiają się na artefaktach: krawędzie kadru po obrocie, interpolacja przy powiększeniu.

### Zad. 3: coke na stole
- Homografia z 19/24 par (błąd średnio 0.88 px); logo pokrywa się dobrze.
- Punkty leżą tylko na napisie (wąski pas), więc perspektywa jest słabo uwarunkowana, a ramka lekko trapezowa. Puszka to walec, a homografia zakłada płaszczyznę.
- **Liczba inlierów nie jest wystarczającą miarą jakości**: przy małej liczbie par RANSAC może znaleźć spójny, ale błędny model.

### Lab 5.2: panorama
- Homografia zakłada **statyczną, w przybliżeniu płaską scenę i ruch samej kamery**.
- Para zdjęć z przestawionymi przedmiotami: tylko 26% inlierów, MAE ok. 45, obiekty zdublowane. RANSAC wybiera jedną spójną grupę (magazyn + pocztówka) i odrzuca resztę.
- **RMSE inlierów nie wykrywa porażki** (był niski, 2.48 px); prawdziwą jakość pokazuje zgodność całej części wspólnej (MAE, nałożenie kanałów, mapa różnic).
- Kadry ze statycznej sceny: 92–98% inlierów, RMSE < 0.4 px, poprawne panoramy także przy przesunięciu o 3/4 kadru, obrocie i zmianie skali.

---

**Literatura:** D. G. Lowe, *Distinctive Image Features from Scale-Invariant Keypoints*, IJCV 2004 ([PDF](https://www.cs.ubc.ca/~lowe/papers/ijcv04.pdf)).
