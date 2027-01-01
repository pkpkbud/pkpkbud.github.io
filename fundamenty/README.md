# Stopy i ławy

[Wideo](#wideo) | [Instrukcja](#instrukcja) | [Moduły do ABC](https://pkpkbud.github.io/)

Moduł do szybkiego projektowania fundamentów bezpośrednich zgodnie z Eurokodami w
programach **ABC** firmy [PRO-SOFT](https://www.pro-soft.gliwice.pl/). Tam, gdzie Eurokod
zostawia swobodę, korzysta z normy *PN-81/B-03020* (parametry gruntu metodą B, sprawdzenie
na innej głębokości, zasięg szczeliny, rozkład naprężeń w osiadaniach). Przed zakupem
działa w trybie DEMO, gdzie nie można zmieniać parametrów podłoża.

<script>
  if (["#zakup", "#instalacja", "#kontakt"].includes(location.hash))
    location.replace("https://pkpkbud.github.io/" + location.hash);
</script>

## Wideo

<iframe width="560" height="315" src="https://www.youtube.com/embed/T7rEyB1jpJs" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

<iframe width="560" height="315" src="https://www.youtube.com/embed/MAA1BrUQ1LE" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

<iframe width="560" height="315" src="https://www.youtube.com/embed/dykUG6P5lk0" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

## Instrukcja

Wskazówki dotyczące danej funkcji pojawiają się po najechaniu na opis kursorem myszy.
Wartości można wpisywać, zatwierdzając klawiszem `Enter`, lub zmieniać strzałkami przy
polu albo klawiszami `↑`-`↓`.

### Uruchomienie

Moduł można uruchomić samodzielnie w trybie kalkulatora. W tym celu należy wybrać
odnośnik `Stopy` lub `Ławy` w ramce `Dodatki` na pierwszej planszy programu **ABC**,
alternatywnie odpowiedni plik `stopa.exe` lub `lawa.exe` z lokalizacji instalacji
(np. *C:\ABC6\EXE*). **Pierwsze uruchomienie należy wykonać z poziomu programu ABC.**
Zapisany wcześniej plik z końcówką *.STO* otwiera się dwukrotnym kliknięciem w module stopy -
instalacja kojarzy to rozszerzenie z plikiem `stopa.exe`. Ławy zapisuje się w plikach z tą
samą końcówką, więc plik ławy otwiera się przyciskiem `Wczytaj` w module ławy, przeciągając
go na plik `lawa.exe` albo poleceniem `Otwórz za pomocą` → `Wybierz inną aplikację`.

W każdym typie zadania, w którym wprowadzono podpory węzłowe lub typu `Słup` można
zaprojektować stopę fundamentową. W programach **ABC** dla podpór liniowych lub typu
`Ściana` oraz prętów na podłożu można zaprojektować ławę fundamentową.
W wynikach zadania w menu `Wymiar` dostępne są opcje `Projektowanie stopy` oraz
`Projektowanie ławy`. W przypadku, gdy ta możliwość nie jest dostępna, należy
zaktualizować program **ABC** do wersji 6.24, włączyć pełny zakres menu w **ABC**
przyciskiem "M" lub wybrać z menu opcję `Pokaż → Wybór wymiarowania`.

![Menu Wymiar w programie ABC](menu_wymiar.png)

### Obciążenia

Po uruchomieniu pokaże się pytanie o obciążenia. W przypadku wariantu będzie można
zmienić mnożnik obciążenia, podpowiadany z opisu obciążeń przyjmowanych do obwiedni.
Obwiednia generalnie będzie obliczana jako `Automat EN`, chyba że są zdefiniowane
własne kombinacje wg PN-EN, to wtedy będzie można je wybrać. Jeśli projektowanie
fundamentów było poprzedzone wymiarowaniem żelbetu, to nie będzie pytania o obciążenia,
ponieważ fundamenty będą projektowane na te same obciążenia co użyte w żelbecie. Jest
również możliwość dodania ciężaru własnego ścian i słupów do obciążeń po włączeniu
opcji `Dodaj ciężar ściany`. Przycisk `Usuń` usuwa wcześniej zadane miejsca.

![Okno Obciążenie stopy w programie ABC](obciazenie.png)

### Wybór miejsca

Po zatwierdzeniu obciążeń plansza zostanie zamknięta i pokaże się rysunek modelu. W
przypadku opcji `Projektowanie stopy` pojawią się podpory skupione (słupy) z zaznaczonym
miejscem o największej reakcji pionowej, należy wybrać projektowane miejsce. W przypadku
opcji `Projektowanie ławy` pojawią się podpory liniowe typu `Ściana`, należy wybrać dwa
skrajne węzły projektowanego miejsca. Istnieje możliwość dodania długości ściany.
Jej dodanie rozkłada obciążenie na większej długości.

### Podłoże

![Okno Podłoże](podloze.png)

W oknie można zdefiniować `Głębokość posadowienia`, którą należy liczyć od najniższego
poziomu naziomu. Pole zmienia kolor na pomarańczowy, gdy głębokość jest mniejsza niż
zalecane 0,5 m (p. 2.2.2 normy *PN-81/B-03020*), bo takie zagłębienie wymaga uzasadnienia.
W celu uwzględnienia sił wyporu spowodowanych wodą gruntową należy określić
`Poziom wody gruntowej`. Wypór zmniejsza nadkład i ciężar gruntu w nośności podłoża,
a także ciężar fundamentu i gruntu nad nim - od ciężarów odejmowane jest parcie wody
na podstawę (`Uk` w notce), przy sprawdzeniu na innej głębokości także na bryłę gruntu
pod podstawą.

Opcja `Sprawdź podłoże na innej głębokości` służy do uwzględnienia sytuacji, gdy
warstwa o niższych parametrach geotechnicznych zalega na głębokości mniejszej niż 2B
poniżej poziomu posadowienia fundamentu według metody fundamentu zastępczego normy
*PN-81/B-03020*. Należy zdefiniować, na jakiej głębokości od naziomu znajduje się strop
warstwy gruntu oraz jaki jest rodzaj gruntu bezpośrednio pod podstawą fundamentu.
Parametr ten służy do ustalenia zasięgu poszerzania podstawy fundamentu zastępczego.
Po zatwierdzeniu przyciskiem `OK` sprawdzenie podłoża odbywa się na nowej głębokości.
W celu sprawdzenia kolejnej warstwy gruntu można skopiować listę z wynikami
`Do schowka` lub `Do Worda` i wprowadzić nową głębokość oraz parametry geotechniczne.

![Rysunek ławy ze sprawdzeniem podłoża na innej głębokości](rysunek_lawa.png)

W celu definicji podłoża należy podać charakterystyczne wartości parametrów
geotechnicznych na podstawie badań geologicznych gruntu lub z normowych tablic. Przycisk
`Metoda B normy PN-81/B-03020` umożliwia wprowadzenie parametrów geotechnicznych na
podstawie zależności korelacyjnych z normy *PN-81/B-03020* oraz zalecane dopuszczalne
naprężenia według tabeli 12-2 książki *Zarys geotechniki* Zenona Wiłuna (2013 wyd. 10).
Po wyborze z menu rodzaju gruntu należy podać jego charakterystyczny parametr jak:
stopień zagęszczenia i wilgotność (grunty niespoiste) lub stopień plastyczności
i typ konsolidacji (grunty spoiste). Po zatwierdzeniu przyciskiem `Zastosuj` wartości
parametrów w oknie `Podłoże` są aktualizowane oraz blokowane. W celu ich zmiany należy
odznaczyć opcję `Metoda B normy PN-81/B-03020`. Dodatkowo, w celach informacyjnych,
podawane są współczynnik Poissona, moduł odkształcenia pierwotnego `E0` oraz wskaźnik
skonsolidowania gruntu `β` według tablicy 3 normy.

![Okno Metoda B normy PN-81/B-03020](metoda_b.png)

W celu sprawdzenia warunku naprężeń krawędziowych należy włączyć i podać
`Dopuszczalne naprężenia`. W celu sprawdzenia osiadania należy włączyć
`Sprawdź osiadanie` i podać `M0`, edometryczny moduł ściśliwości pierwotnej gruntu.
`Graniczna wartość osiadania` oraz `Graniczna wartość różnicy osiadań`
definiowana jest w oknie `Ustawienia`.

Przycisk `Budowla wysoka lub hala z suwnicą` zmienia parametry wymiarowania nie
dopuszczając, aby siła wypadkowa wychodziła poza rdzeń podstawy oraz aby nie było za
dużej dysproporcji pomiędzy minimalnymi i maksymalnymi naprężeniami krawędziowymi.

### Projektowanie

Przycisk `OK` na pierwszej planszy otwiera planszę główną modułu.

![Plansza projektowania stopy](plansza.png)

**Ramka z danymi po lewej stronie**, gdzie podaje się wymiary, materiały, otulinę oraz
zbrojenie. Kierunek X i Y jest zgodny z układem osi przyjętym w programach **ABC**.
`Opis` można dowolnie modyfikować, domyślnie wpisany jest numer węzła. Zaznaczenie opcji
`Okrągła` pozwala na projektowanie niezbrojonych, pionowo obciążonych stóp o podstawie
kołowej o promieniu R według normy *PN-81/B-03020*, gdzie przyjmuje się B = L = 1,77 R.
Przycisk `Obróć` obraca stopę o 90 stopni. `Wysokość` fundamentu to wartość od poziomu
posadowienia (głębokości wykopu) w górę. Przycisk `Centruj` zeruje mimośrody, a ponowne
wciśnięcie je przywraca. W celu policzenia ławy jako fundamentu pasmowego o
nieskończonej długości należy odznaczyć opcję `Długość`. Wymiary słupa, ściany oraz dane
fundamentu są pobierane z opisu podpory z wyjątkiem słupów okrągłych. Aby je zadać,
należy zaznaczyć opcję `Okrągły`. W innych przypadkach są przyjmowane wartości domyślne.

Zaznaczenie opcji `Schodkowa` pod wysokością fundamentu otwiera okienko z wymiarami
górnego stopnia: w stopie `xg`, `yg` i wysokość `dg`, w ławie szerokość `bg` i wysokość
`dg`. Stopień stoi współosiowo ze słupem lub ścianą, a płyta pod nim ma wysokość
`df - dg`, nie mniejszą niż 0,15 m. Wymiar stopnia jest daną projektową - mimośród
słupa lub ściany nie pozwoli wyjść stopniem poza podstawę, a w okienku stopnia nie
można powiększyć stopnia poza podstawę. Dwuklik na opcji otwiera okienko ponownie, a po
najechaniu kursorem myszy widać zadane wymiary. Stopa schodkowa nie łączy się
z podstawą okrągłą.

![Okno Słup jako podpora w programie ABC](slup_podpora.png)

**Ramka z wynikami u dołu**, która aktualizuje się po zmianie wartości parametrów
lub po naciśnięciu przycisku `Oblicz`. Każda linijka zawiera opis sprawdzanego warunku,
wzór oraz stopień wytężenia podany w procentach. Stopień wytężenia większy niż 999%
podawany jest jako `> 999%`. W przypadku, gdy któryś warunek nie jest spełniony, kolor
tekstu zmienia się na czerwony. Nie są również pokazywane sprawdzenia wyników o zerowym
wytężeniu. Zachowanie to można zmienić w oknie `Ustawienia`. W przypadku wymiarowania na
obwiednię sił, na końcu każdego wzoru w nawiasie kwadratowym podany jest decydujący
przypadek. Po najechaniu na niego kursorem myszy wyświetlone zostaną wartości sił pobrane
z programu **ABC**. Nazwa przypadku oznacza wiodące obciążenie dla warunku.

Sprawdzane są następujące warunki nośności podłoża zgodnie z normą *PN-EN 1997-1*:
- Opór pionowy podłoża (wyparcie) obliczony metodą analityczną według załącznika D.
- Nośność na przesunięcie poziome (poślizg) obliczona zgodnie z punktem 6.5.3. Gdy pod
podstawą powstaje szczelina, a podłoże jest spoiste lub pracuje bez odpływu, opór
ogranicza się do 0,4 Vd według punktu 6.5.3(12)P.
- Sprawdzenie, czy siła wypadkowa znajduje się w rdzeniu podstawy. W przypadku
większych wartości mimośrodów (> 1/6) pojawiają się naprężenia rozciągające w kontakcie
grunt-fundament, czego konsekwencją jest powstanie szczeliny, tzw. odrywanie. Można
dopuścić przyciskiem `ODRYWANIE` w przypadku, gdy obiekt budowlany nie ma wysoko
umiejscowionego środka ciężkości. Zaleca się, aby były to szczególne i wyjątkowe
sytuacje.
- Gdy włączono opcję `ODRYWANIE`, to znaczy, że sprawdzany jest poszerzony rdzeń podstawy
fundamentu (w przybliżeniu dwa razy większy od rdzenia właściwego). Sprawdzenie zasięgu
szczeliny między podłożem i podstawą fundamentu jest przeprowadzone według normy
*PN-81/B-03020* (p. 2.3 c), gdzie wymagane jest, aby zasięg szczeliny był mniejszy niż
połowa odległości między narożem, w którym występuje odrywanie, a prostą równoległą do
osi obojętnej przeprowadzonej przez środek fundamentu.
- Dopuszczalne naprężenia krawędziowe, które są porównywane z wartością graniczną podaną
na pierwszej planszy modułu [Podłoże](#podłoże).
- Osiadania średnie, obliczone metodą sumowania odkształceń warstw podłoża według punktu
F.1 normy. Metoda ta jest analogiczna do zalecanych zasad normy *PN-81/B-03020*.
- Różnica osiadań, obliczona w sposób analogiczny do osiadań średnich, zamiast naprężeń
średnich uwzględnia się maksymalne i minimalne. Warunek można interpretować jako
ograniczenie obrotu fundamentu wywołane nierównomiernym osiadaniem naroży od
mimośrodowego obciążenia.
- Stosunek nacisków na podłoże, który jest zaleceniem z doświadczeń praktyki projektowej
w celu ograniczenia nierównomiernego osiadania fundamentu. Sprawdzany jest poprzez
porównanie ilorazu maksymalnych i minimalnych naprężeń krawędziowych z wartościami
dopuszczalnymi z normy *PN-93/B-03201* lub z książki dr. inż. Olgierda Puły
*Projektowanie fundamentów bezpośrednich według Eurokodu 7*.

![Wyniki sprawdzenia podłoża](wyniki_podloze.png)

Ciężar fundamentu i gruntu nad nim jest mnożony przez częściowy współczynnik 1,35,
gdy działa niekorzystnie (docisk), a przez 1,0, gdy przytrzymuje fundament (odrywanie).
Warunek rdzenia podstawy stopy dotyczy sumy |ex / x| + |ey / y|, więc mimośrody
w obu kierunkach sumują się niezależnie od znaku.

Moduł sprawdza, czy element można zaprojektować jako niezbrojony zgodnie z
p. 12.9.3 normy *PN-EN 1992-1-1*. Wynik koloru pomarańczowego oznacza, że wysokość
fundamentu jest mniejsza niż zalecany podwójny wysięg odsadzki. W fundamencie
schodkowym ten sam warunek sprawdzany jest także dla płyty pod stopniem, z jej
wysokością i wysięgiem poza stopniem, a w wynikach pokazany jest warunek decydujący.

![Wynik fundamentu niezbrojonego](wyniki_niezbrojony.png)

Jeżeli nie jest spełniony warunek to zbrojenie jest wymiarowane na zginanie zgodnie
z normą *PN-EN 1992-1-1* w przekroju cofniętym od krawędzi na odległość 0,15 wymiaru
słupa lub ściany. Podane wartości powierzchni zbrojenia wymaganego `As,req`
oraz założonego `As,prov` dotyczą zbrojenia na całej długości krawędzi fundamentu.
Gdy pod częścią podstawy lub pod całą podstawą występuje odrywanie, przyjmowane jest
takie samo zbrojenie dolne i górne, a podane wartości są sumą obu siatek. Każda z nich
spełnia też warunek zbrojenia minimalnego.
W przypadku ław fundamentowych nie uwzględniono konstrukcyjnego zbrojenia podłużnego,
które wybiera się dopiero przy zapisie [rysunku DXF](#rysunek-dxf).
W przypadku stóp fundamentowych momenty gnące są wyznaczane domyślnie
*metodą wydzielonych wsporników prostokątnych*, alternatywnie można wybrać
*metodę wydzielonych wsporników trapezowych* w oknie `Ustawienia`. W obu metodach
długość wspornika wynika z położenia słupa względem krawędzi stopy, a mimośród
obciążenia jest uwzględniony w naciskach na podłoże.
Przyjęto, że zbrojenie w kierunku dłuższego boku stopy jest układane dołem
(kierunek Y w przypadku stopy kwadratowej). W fundamencie schodkowym zbrojenie
wymiarowane jest także w przekroju na krawędzi stopnia, z wysokością użyteczną płyty
pod stopniem i bez cofania przekroju, ponieważ stopień jest monolityczny z płytą.
Decyduje gorszy z przekrojów, który wraz z momentem podany jest w notce i po
najechaniu kursorem myszy na opis warunku.

Nośność stopy na przebicie (przez ścinanie) jest sprawdzana na
obwodach kontrolnych leżących w odległości od 0,5d do 2d (co 0,1) od skraju słupa w
myśl p. 6.4.2 (2) *PN-EN 1992-1-1*. Sprawdzany jest także obwód przy licu słupa,
którego nośność ogranicza wytrzymałość ściskanego betonu. Dodatkowo w stopie i w ławie
sprawdzane jest ścinanie w przekroju w odległości 1d od słupa lub ściany.
Odległość krytyczna podana jest w opisie warunku. W przypadku, gdy obwód kontrolny
wykracza poza obręb powierzchni stopy nie zachodzi mechanizm przebicia.
W fundamencie schodkowym, podobnie jak przy głowicy słupa wg p. 6.4.2(8)÷(11),
obwody wokół słupa liczone są z pełną wysokością tylko w obrębie stopnia, a w płycie
sprawdzany jest obwód wokół stopnia (w ławie przekrój w odległości d od stopnia)
z wysokością użyteczną płyty. W wynikach pokazany jest obwód decydujący.

Rozstaw prętów można podać do 25 cm, czyli do największego rozstawu zbrojenia głównego
w strefie największych momentów według p. 9.3.1.1(3).

![Wyniki wymiarowania zbrojenia](wyniki_zbrojenie.png)

**Rysunek w centralnej części** przedstawia geometrię fundamentu w rzucie z góry w
przypadku stopy lub przekrój poprzeczny w przypadku ławy, wraz z przebiegiem i
wartościami naprężeń maksymalnych i minimalnych na każdej krawędzi. Dodatkowo na rysunku
jest układ osi, schematyczne zbrojenie oraz poziomy w przypadku ławy. W przypadku stopy
rysunek ma zakładki `Rzut`, `Przekrój X` i `Przekrój Y` - przekroje przez oś stopy
pokazują poziomy, stopień, zbrojenie i naciski na krawędziach w danym kierunku. Na
przekrojach stopy i ławy linia przerywana pokazuje sprawdzany obwód przebicia lub
przekrój ścinania od lica słupa, ściany lub stopnia, z odległością jak w opisie warunku.
Rysunek można przybliżać za pomocą pokrętła myszy oraz przesuwać trzymając lewy przycisk
myszy. Przycisk `Oblicz` przywraca położenie rysunku.

![Przekrój stopy schodkowej](rysunek.png)

**Ramka przycisków po prawej** stronie zawierająca następujące funkcje:
- Przycisk `Oblicz` aktualizuje rysunek i część z wynikami dla zadanych wartości.
- Przycisk `Dobierz` w sposób iteracyjny szuka geometrii fundamentu, która spełnia
wszystkie warunki sprawdzenia podłoża (nie dopuszcza odrywania). Jako kryterium
optymalnej geometrii przyjęto najmniejszą powierzchnię podstawy. Wymiary stopnia
fundamentu schodkowego pozostają bez zmian, a podstawa zawsze go obejmuje. W przypadku stopy
fundamentowej maksymalną proporcję długości do szerokości można zmienić w oknie
`Ustawienia`. Dla dobranej podstawy i wysokości podanej przez projektanta dobierane są
następnie rozstawy prętów (w stopie w obu kierunkach) przy średnicy wybranej przez
projektanta: największy rozstaw będący wielokrotnością 5 cm, w miarę możliwości nie
mniejszy niż 10 cm i nie większy niż smax, przy którym spełniony jest warunek zbrojenia na
zginanie. Większa średnica dobierana jest tylko wtedy, gdy wybrana nie wystarcza. Gdy nie jest
spełniony warunek przebicia (w ławie ścinania), zbrojenie zwiększa się we wszystkich
kierunkach do trzykrotności wymaganego; jeżeli i to nie wystarcza, pozostaje zbrojenie ze
zginania, a o przebiciu decyduje wysokość fundamentu. Fundament, który nie wymaga zbrojenia
obliczeniowego, zachowuje pręty podane przez projektanta. Obliczenia są przeprowadzane
w tle i przy obwiedni sił,
dużych wartościach sił lub słabym podłożu mogą trwać dłuższą chwilę.
- Przycisk `Podłoże` otwiera ponownie wcześniej opisane okno [Podłoże](#podłoże).
- Przycisk `Obciążenia` otwiera okno z wartościami obliczeniowych sił skupionych i
rozłożonych. Po włączeniu opcji `Własne` wszystkie wartości obciążeń można dowolnie
modyfikować oraz można wybrać wariant z obwiedni sił. Przycisk `Zeruj` zeruje wszystkie
obciążenia, a ponowne wciśnięcie je przywraca. Przycisk `Y ⟺ Z` zamienia wartości sił w
kierunku Y z wartościami w kierunku Z. Można go użyć w zadaniach, w których oś pionowa
to Y (domyślnie Z w górę).
- Przycisk `Ustawienia` zawiera dodatkowe opcje obliczeniowe oraz konfigurację wartości
parametrów takich jak dane materiałowe i częściowe współczynniki bezpieczeństwa (które
można przywrócić do wartości normowych przyciskiem `NA.2`). W dodatkowych opcjach
obliczeniowych można wybrać, czy podłoże sprawdzane jest w warunkach pracy
`Z odpływem` czy `Bez odpływu`. W przypadku wybrania opcji `Bez odpływu` należy podać
wartość wytrzymałości gruntu na ścinanie. `Metoda wydzielonych wsporników` dotyczy
sposobu wyznaczania momentów gnących do wymiarowania zbrojenia stopy. Włączenie opcji
`Pokazuj sprawdzenie zerowych warunków i minimalne zbrojenie` powoduje, że w ramce z
wynikami są pokazywane również warunki, gdy stopień wytężenia wynosi 0% oraz sprawia,
że fundament jest liczony jako żelbetowy. Osiadanie jest porównywane z wartością
podaną w `Graniczna wartość osiadania`. Różnica osiadań jest porównywana z wartością
podaną w `Graniczna wartość różnicy osiadań`. `Maksymalna proporcja L:B w "Dobierz"`
służy do wybrania maksymalnej proporcji długości do szerokości stopy fundamentowej
szukanej funkcją `Dobierz`. Wybranie `1:1` sprawia, że stopa w rzucie jest kwadratowa.
- Przycisk `Wczytaj` wczytuje dane z pliku z końcówką *.STO*.
- Przycisk `Zapisz` zapisuje dane do pliku z końcówką *.STO*.
- Przycisk `Do schowka` kopiuje listę z notką obliczeniową do schowka. Po zamknięciu
modułu schowek zostaje wyczyszczony.
- Przycisk `Do Worda` otwiera nowy dokument zawierający notkę obliczeniową z rysunkiem,
w przypadku stopy z rzutem i ostatnio oglądanym przekrojem obok siebie.
Ponowne naciśnięcie przycisku powoduje dopisanie wyników do otwartego dokumentu.
W przypadku posiadania innego pakietu niż *Microsoft Office*, jest tworzony i otwierany
nowy plik *Nazwa_zadania.STO.DOCX* w lokalizacji zadania.
- Przycisk `Do DXF` zapisuje rysunek zbrojeniowy fundamentu z wykazem stali do programu
CAD, co opisano w części [Rysunek DXF](#rysunek-dxf). W przypadku stopy niezbrojonej
przycisk jest nieaktywny.
- Przycisk `Zestawienie` otwiera tabelę stóp i ław zapisanych w pliku zadania z wymiarami,
materiałami, zbrojeniem, największym wytężeniem i warunkiem decydującym. Fundamenty inne niż
bieżący pokazane są w stanie z ostatniego zapisu.
- Przycisk `Aktualizuj` pobiera i instaluje najnowszą wersję pakietu. Przed instalacją
należy zamknąć program **ABC**. Pomarańczowy kolor czcionki oznacza, że jest dostępna
aktualizacja.
- Przycisk `Instrukcja` otwiera tę stronę.
- Przycisk `Zamknij` zapisuje wyniki i zamyka moduł, skąd można przejść do wyboru
kolejnego miejsca. W przypadku stóp fundamentowych miejsca zaprojektowane będą opisane
*Stopa*, a podpowiadane będzie kolejne miejsce z największą reakcją pionową.
- Przełączanie opcji `Zawsze na wierzchu` powoduje przypięcie lub odpięcie modułu ponad
innymi oknami (domyślnie włączony przy uruchamianiu z programu **ABC**).
- Zaznaczenie opcji `Domyślne` powoduje, że po zamknięciu modułu bieżące ustawienia
zostają zapisane jako domyślne do wymiarowania kolejnych miejsc.

![Wybór kolejnego miejsca w programie ABC](wybor_miejsca.png)

### Rysunek DXF

![Okno Do DXF w module stopy](do_dxf.png)

Przycisk `Do DXF` otwiera okno z ustawieniami rysunku. Element narysowany jest zawsze w
skali 1:1 w milimetrach, a `Skala wydruku` zmienia tylko wielkość opisów, wymiarów i
kreskowania. Zapisany rysunek otwiera się w programie przypisanym do plików *.DXF*.
Wybrane ustawienia są zapamiętywane razem z danymi elementu.

Rysunek stopy zawiera rzut, dwa przekroje, pręty wyciągnięte z przekrojów oraz wykaz
stali dla podanej w oknie liczby jednakowych stóp. Położenie siatek jest takie jak w
obliczeniach. Skrajne pręty leżą przy otulinie, a pozostałe w równych odstępach, nie
większych niż rozstaw przyjęty w obliczeniach. Rozstaw na rysunku może być więc
mniejszy, a masa stali w wykazie nieco większa niż w notce obliczeniowej. Pod górną
siatkę dodawane są podkładki dystansowe, co najmniej 1 szt./m², o średnicy zależnej od
wysokości stopy.

![Okno Do DXF w module ławy](do_dxf_lawa.png)

W module ławy w ramce `Zbrojenie podłużne` wybiera się dodatkowo zbrojenie
konstrukcyjne, które nie ma wpływu na obliczenia:
- Pręty wzdłuż ławy. Ich przekrój porównywany jest z 20% zbrojenia głównego według
p. 9.3.1.1(2) normy *PN-EN 1992-1-1*. Niespełnienie warunku zmienia tylko kolor tekstu.
- Strzemiona pod ścianą, obejmujące pręty podłużne. Zastępują podkładki dystansowe.

Ława, która nie wymaga zbrojenia obliczeniowego, rysowana jest z czterema prętami
podłużnymi i strzemionami. Wykaz stali dotyczy długości ławy podanej na planszy głównej,
a gdy opcja `Długość` jest odznaczona, długości odcinka podanej w oknie. Pręty dłuższe
niż 12 m należy łączyć na zakład, długość zakładów nie jest ujęta w wykazie.

Rysunek nie zawiera prętów startowych słupa lub ściany. Rysunek jest podstawą do
dalszego opracowania w programie CAD i wymaga sprawdzenia przez projektanta.
