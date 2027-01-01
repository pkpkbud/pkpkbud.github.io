# Ściany murowe i żelbetowe

[Wideo](#wideo) | [Instrukcja](#instrukcja) | [Moduły do ABC](https://pkpkbud.github.io/)

Moduł do szybkiego projektowania ścian murowych i żelbetowych zgodnie z Eurokodami w
programach **ABC** firmy [PRO-SOFT](https://www.pro-soft.gliwice.pl/). Przed zakupem
działa w trybie DEMO, gdzie nie można zmieniać parametrów materiałowych jak: element
murowy, beton i stal.

<script>
  if (["#zakup", "#instalacja", "#kontakt"].includes(location.hash))
    location.replace("https://pkpkbud.github.io/" + location.hash);
</script>

## Wideo

<iframe width="560" height="315" src="https://www.youtube.com/embed/CLbIOKY00J4" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

<iframe width="560" height="315" src="https://www.youtube.com/embed/4C1No9RfA6Q" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

<iframe width="560" height="315" src="https://www.youtube.com/embed/luqXvd_8IM0" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

## Instrukcja

Wskazówki dotyczące danej funkcji pojawiają się po najechaniu na opis kursorem myszy.
Wartości można wpisywać, zatwierdzając klawiszem `Enter`, lub zmieniać strzałkami przy
polu albo klawiszami `↑`-`↓`.

### Uruchomienie

Moduł można uruchomić samodzielnie w trybie kalkulatora. W tym celu należy wybrać
odnośnik `murowe` lub `żelbetowe` w ramce `Dodatki` na pierwszej planszy programu
**ABC**, alternatywnie plik `mury.exe` lub `zelbet.exe` z lokalizacji instalacji
(np. *C:\ABC6\EXE*). Odnośnik `murowe` i plik `mury.exe` uruchamiają kalkulator
do projektowania ścian murowych, natomiast `żelbetowe` i `zelbet.exe` - kalkulator
do projektowania ścian żelbetowych.
**Pierwsze uruchomienie należy wykonać z poziomu programu ABC.**
Zapisany wcześniej plik z końcówką *.MUR* lub *.BET* otwiera się w odpowiednim module
dwukrotnym kliknięciem - instalacja kojarzy te rozszerzenia z plikami `mury.exe`
i `zelbet.exe`.

W programach **ABC** dla podpór typu `Ściana` można zaprojektować ścianę murową
lub żelbetową. Odpowiedni moduł uruchamia się w zależności od rodzaju podpory.
W wynikach zadania w menu `Wymiar` dostępna jest opcja `Projektowanie ściany`.
W przypadku, gdy ta możliwość nie jest dostępna, trzeba zaktualizować program
**ABC** do wersji 6.24, włączyć pełny zakres menu przyciskiem "M" lub wybrać
z menu opcję `Pokaż → Wybór wymiarowania`.

![Menu Wymiar w programie ABC](menu_wymiar.png)

### Obciążenia

Po uruchomieniu pokaże się pytanie o obciążenia. W przypadku wariantu będzie można
zmienić mnożnik obciążenia, podpowiadany z opisu obciążeń przyjmowanych do obwiedni.
Obwiednia generalnie będzie obliczana jako `Automat EN`, chyba że są zdefiniowane
własne kombinacje wg PN-EN, to wtedy będzie można je wybrać. Przycisk `Usuń` usuwa
wcześniej zadane miejsca.

![Okno Obciążenie ściany w programie ABC](obciazenie.png)

### Wybór miejsca

Po zatwierdzeniu obciążeń plansza zostanie zamknięta i pokaże się rysunek modelu.
Pojawią się podpory liniowe typu `Ściana`, należy wybrać dwa skrajne węzły
projektowanego miejsca. Punkty należy wybierać między innymi ścianami, między ścianą
i otworem lub pomiędzy otworami. Alternatywnie, można wybrać dowolne punkty na długości
ściany w celu sprawdzenia wybranego obszaru ściany pod obciążeniem skupionym.

### Usztywnienia

![Okno Usztywnienia](usztywnienia.png)

W oknie można wybrać dla każdego z węzłów czy jego krawędź pionowa jest `Podparta`
czy `Swobodna`. Wybór ten ma wpływ na wysokość efektywną ściany i wartości momentów
gnących (schemat statyczny belki w przypadku braku usztywnień lub płyty).
Wybranie podpartej krawędzi włącza długość ściany, bo bez niej podparcie krawędzi
nie ma znaczenia. Dodatkowo, w przypadku ścian murowych, wybór ten wpływa na stan
graniczny użytkowalności (sprawdzenie ograniczenia wysokości i długości ściany
w zależności od jej grubości zgodnie z załącznikiem F normy *PN-EN 1996-1-1*).
Opcja `Ściana obciążona siłą skupioną` pozwala na sprawdzenie wybranego obszaru
ściany pod obciążeniem skupionym, np. w miejscu oparcia belki.

### Projektowanie

Przycisk `OK` na pierwszej planszy otwiera planszę główną ściany murowej lub żelbetowej.

#### Plansza projektowania ściany murowej:

![Plansza projektowania ściany murowej](mury_plansza.png)

**Ramki z danymi u góry**, gdzie podaje się założenia projektowe, materiały, wymiary
oraz obciążenia obliczeniowe. Opcja `Typowy` pozwala na wybór elementu murowego z listy
i automatyczne uzupełnienie parametrów elementu murowego oraz ciężaru. Przycisk `Warunki
pożarowe` otwiera okno, gdzie można sprawdzić i zastosować minimalną grubość ściany
metodą tabelaryczną normy PN-EN 1996-1-2/AC (załącznik B).

![Okno Warunki pożarowe ściany murowej](mury_pozar.png)

W oknach dodatkowych przycisk `Zastosuj` przenosi wynik do danych ściany, a zaznaczenie
`Do notki` dołącza obliczenia do notki obliczeniowej, także po zamknięciu okna.

![Okno Miejsce doraźnego schronienia ściany murowej](mury_mds.png)

Przycisk `Miejsce doraźnego schronienia` otwiera okno sprawdzenia wymagań
rozporządzenia Ministra Spraw Wewnętrznych i Administracji z dnia 9 lipca 2025 r.
(Dz. U. poz. 932). Rozporządzenie daje do wyboru dwa załączniki:
- `nr 1` - ściana zaprojektowana na obciążenie wyjątkowe `Ad` (domyślnie 10 kN/m²)
działające prostopadle do ściany. Okno pokazuje stopień wytężenia każdego warunku
nośności modułu przy współczynniku materiałowym γM = 1,30. Siły podłużnej
w kombinacji wyjątkowej program **ABC** nie podaje, a przy zginaniu działa ona korzystnie,
więc każdy warunek sprawdzany jest także z najmniejszą siłą z obwiedni, a przy jednym
wariancie z siłą N1,Ed / 1,5. Przy dużych obciążeniach zmiennych należy wczytać obwiednię.
- `nr 2` - element konstrukcyjny przystosowany: ściana grubości co najmniej 24 cm
z elementów pełnych (cegła pełna, bloczki silikatowe lub betonowe pełne, czyli grupa 1S
lub 1). Przycisk `Zastosuj` podnosi grubość do 24 cm, a przy elemencie niepełnym
rozwija listę elementów pełnych do wyboru. Wymagania dotyczą pomieszczeń z podłogą
co najmniej 1,5 m poniżej terenu, na kondygnacji podziemnej lub w garażu podziemnym.

Wymagań dotyczących okien w ścianach zewnętrznych moduł nie sprawdza - przypomina
o nich podpowiedź przy werdykcie. Sprawdzenie jest nieczynne przy ścianie obciążonej
siłą skupioną.

#### Plansza projektowania ściany żelbetowej:

![Plansza projektowania ściany żelbetowej](zelbet_plansza.png)

Opcja `Ściana zbrojona` pozwala na zwymiarowanie zbrojenia ściany żelbetowej na
ściskanie ze zginaniem. Jest to rozwiązanie zalecane w przypadku, gdy zostanie
przekroczona wartość dopuszczalnego mimośrodu. Po wybraniu tej opcji odblokuje się
menu `Klasa szczelności`, które pozwala na ograniczenie stanu zarysowania ze względu
na szczelność wg PN-EN 1992-3. W przypadku projektowania ściany w technologii tzw.
"białej wanny" zaleca się wybrać klasę szczelności "1" lub "2", dla których szerokość
rysy ogranicza się w zależności od wysokości parcia hydrostatycznego (0,05÷0,20 mm).
W przypadku wybrania klasy szczelności "2" dodatkowo sprawdzane jest ograniczenie
zasięgu strefy ściskanej, aby wykluczyć powstanie rys na całej wysokości przekroju.
Przycisk `Krzywa interakcji` w menu `Wyniki` po prawej stronie pozwala na pokazanie
nośności przekroju symetrycznie zbrojonego jako zależności siły podłużnej do
granicznego momentu gnącego. Wykres można przybliżać i oddalać za pomocą pokrętła
myszy. Wartości na wykresie można odczytać dowolnym przyciskiem myszy. Przycisk
`Do pliku` pozwala na zapisanie krzywej interakcji jako obrazu w formacie *.PNG*.

![Okno Krzywa interakcji](zelbet_krzywa.png)

Przycisk `Warunki pożarowe` otwiera okno, gdzie można sprawdzić i zastosować minimalną
grubość ściany oraz otulinę zbrojenia metodą tabelaryczną normy PN-EN 1992-1-2 (p. 5.4.2).

![Okno Warunki pożarowe ściany żelbetowej](zelbet_pozar.png)

Przycisk `Obliczenie otulenia` otwiera okno, gdzie można sprawdzić i zastosować
nominalne otulenie betonem zbrojenia wg p. 4.4.1 normy PN-EN 1992-1-1 oraz
klasę betonu ze względu na trwałość wg załącznika E normy PN-EN 1992-1-1.

![Okno Obliczenie otulenia](zelbet_otulenie.png)

![Okno Miejsce doraźnego schronienia ściany żelbetowej](zelbet_mds.png)

Przycisk `Miejsce doraźnego schronienia` otwiera okno sprawdzenia wymagań
rozporządzenia Ministra Spraw Wewnętrznych i Administracji z dnia 9 lipca 2025 r.
(Dz. U. poz. 932). Rozporządzenie daje do wyboru dwa załączniki:
- `nr 1` - ściana zaprojektowana na obciążenie wyjątkowe `Ad` (domyślnie 10 kN/m²)
działające prostopadle do ściany. Okno pokazuje stopień wytężenia każdego warunku
nośności modułu przy współczynnikach materiałowych dla sytuacji wyjątkowej γC = 1,20
i γS = 1,00. Siły podłużnej w kombinacji wyjątkowej program **ABC** nie podaje, a przy
zginaniu działa ona korzystnie, więc każdy warunek sprawdzany jest także z najmniejszą
siłą z obwiedni, a przy jednym wariancie z siłą N1,Ed / 1,5. Przy dużych obciążeniach
zmiennych należy wczytać obwiednię.
- `nr 2` - element konstrukcyjny przystosowany: ściana zbrojona grubości co najmniej
20 cm. Przycisk `Zastosuj` podnosi grubość do 20 cm i włącza opcję `Ściana zbrojona`.
Wymagania dotyczą pomieszczeń z podłogą co najmniej 1,5 m poniżej terenu, na
kondygnacji podziemnej lub w garażu podziemnym.

Wymagań dotyczących okien w ścianach zewnętrznych moduł nie sprawdza - przypomina
o nich podpowiedź przy werdykcie. Sprawdzenie jest nieczynne przy ścianie obciążonej
siłą skupioną.

`Opis` można dowolnie modyfikować, domyślnie wpisane są numery węzłów.
Ściana jest zawsze oparta u góry na stropie, także w trybie kalkulatora.
W celu policzenia ściany jako metrowego pasma ściany o nieskończonej długości
należy odznaczyć opcję `Długość`. Przycisk `Wiatr` otwiera okno, gdzie po
wprowadzeniu danych dotyczących lokalizacji oraz obiektu budowlanego,
oddziaływanie wiatru według normy *PN-EN 1991-1-4* można wprowadzić przyciskiem
`Zastosuj` jako obciążenie prostopadłe do powierzchni. Jeżeli jest zadana długość
ściany i nie ma zadanych usztywnień pionowych krawędzi, możemy określić inne niż
długość ściany pasmo zbierania obciążenia od wiatru.

![Okno Oddziaływanie wiatru wg PN-EN 1991-1-4](wiatr.png)

Przycisk `Grunt / Woda` pozwala na zaprojektowanie ścian obciążonych parciem gruntu i
wody prostopadle do swojej powierzchni. W oknie podaje się dane gruntu zasypowego,
obciążenie obliczeniowe naziomu oraz wysokość parcia hydrostatycznego (np. poziom wody
gruntowej). Ściana oparta na stropie i fundamencie nie może się przemieścić, więc parcie
gruntu jest spoczynkowe, ze współczynnikiem K0 = 1 - sin φ według p. 9.5.2 normy *PN-EN
1997-1*. Obciążenie naziomu daje trapezowy wykres parcia, a notka podaje jego wartości u
góry i u dołu. Parcie gruntu mnożone jest przez γG = 1,35, a parcie wody przez γQ =
1,50. Dodatkowe momenty gnące od parcia gruntu i wody zostaną uwzględnione przy
sprawdzaniu nośności na zginanie. Dane w oknie działają od razu. Przycisk `Zeruj` zeruje
podane wysokości i obciążenie, a ponowne wciśnięcie je przywraca.

![Okno Parcie gruntu i wody](grunt_woda.png)

**Siły oraz momenty przyjmowane w module są wyliczone na podstawie obliczeń
statycznych.** **W programie ABC należy uwzględniać ewentualne obciążenia z wyższych
kondygnacji.** Po włączeniu opcji `Własne` wszystkie wartości obciążeń można dowolnie
modyfikować oraz można wybrać wariant z obwiedni sił. W ten sposób można zadać własną
siłę skupioną, np. po wybraniu opcji `Ściana obciążona siłą skupioną`, albo można zadać
własne momenty gnące, np. obliczone uproszczoną metodą zgodnie z załącznikiem C normy
*PN-EN 1996-1-1*. Przycisk `Zeruj` zeruje wszystkie obciążenia, a ponowne wciśnięcie je
przywraca. Wymiary ściany oraz materiał są pobierane z opisu podpory w programie **ABC**
lub są przyjmowane wartości domyślne. Jeżeli podczas definiowania podpory zostanie
wybrana opcja `Przegub u góry` (bez ściany NAD) lub gdy mimośród od obciążeń jest
większy niż 0,45 grubości ściany, przyjmuje się przegubową pracę połączenia ściana-strop
i zakłada nie większy niż 0,1 grubości ściany mimośród według (5) załącznika C normy
*PN-EN 1996-1-1*.

![Okno Ściana jako podpora ciągła w programie ABC](sciana_podpora.png)

**Ramka z wynikami u dołu**, która aktualizuje się po zmianie wartości parametrów
lub po naciśnięciu przycisku `Oblicz`. Każda linijka zawiera opis sprawdzanego warunku,
wzór oraz stopień wytężenia podany w procentach. Stopień wytężenia większy niż 999%
podawany jest jako `> 999%`. W przypadku, gdy któryś warunek nie jest spełniony, kolor
tekstu zmienia się na czerwony. Nie są również pokazywane sprawdzenia wyników o zerowym
wytężeniu. W przypadku wymiarowania na obwiednię sił, na końcu każdego wzoru w nawiasie
kwadratowym podany jest decydujący przypadek. Po najechaniu na niego kursorem myszy
wyświetlone zostaną wartości sił pobrane z programu **ABC**. Nazwa przypadku oznacza
wiodące obciążenie dla warunku.

W przypadku konstrukcji murowych sprawdzane są następujące warunki nośności zgodnie
z normą *PN-EN 1996-1-1*:
- Smukłość ściany murowej zgodnie z punktem 5.5.1.4.
- Ściana murowa niezbrojona obciążona głównie pionowo zgodnie z punktem 6.1.2
(obciążenia pionowe u góry, dołu lub w środku wysokości ściany) lub w przypadku
wybrania opcji `Uproszczona metoda obliczania ścian usztywnionych` nośność obliczeniowa
sprawdzana jest w sposób uproszczony, metodą podaną w załączniku A normy PN-EN 1996-3.
Aby skorzystać z metody uproszczonej muszą zostać spełnione warunki:
    - wysokość budynku nie przekracza 3 kondygnacji nadziemnych,
    - ściany są usztywnione w kierunku poziomym za pomocą stropów i dachu,
    - stropy i dach opierają się na ≥ 2/3 grubości ściany i nie mniej niż 85 mm,
    - wysokość kondygnacji w świetle nie przekracza 3,0 m,
    - minimalna długość ściany wynosi ≥ 1/3 jej wysokości,
    - obciążenie charakterystyczne zmienne na stropie i dachu poniżej 5,0 kN/m²,
    - maksymalna rozpiętość stropu i dachu w świetle wynosi 6,0 m.
- Ściana murowa niezbrojona obciążona prostopadle do swojej powierzchni zgodnie
z punktem 6.3.1 (zginanie równolegle lub prostopadle do spoin wspornych).

Gdy wypadkowa wychodzi poza przekrój ściany, zamiast wzoru wyświetlany jest napis
`PRZEKROCZONY MIMOŚRÓD`, a gdy siła pionowa jest skierowana do góry - `ODRYWANIE`.
Stopień wytężenia podawany jest wtedy jako `> 999%`.

Jeżeli została wybrana opcja `Ściana obciążona siłą skupioną` sprawdzany jest warunek
nośności ściany obciążonej siłą skupioną zgodnie z p. 6.1.3 normy *PN-EN 1996-1-1*:

![Ściana murowa obciążona siłą skupioną](mury_skupiona.png)

W przypadku konstrukcji z betonu sprawdzane są następujące warunki nośności zgodnie
z normą *PN-EN 1992-1-1*:
- Smukłość ściany zgodnie z punktem 12.6.5.1(5).
- Nośność obliczeniowa ze względu na moment zginający i siłę podłużną zgodnie
z punktem 12.6.1 (obciążenia pionowe u góry, dołu lub w środku wysokości ściany) lub
w przypadku wybrania opcji `Uproszczona metoda obliczania ścian usztywnionych`
nośność obliczeniowa sprawdzana jest w sposób uproszczony zgodnie z punktem 12.6.5.2.

![Ściana z betonu niezbrojonego](zelbet_niezbrojona.png)

Po włączeniu opcji `Ściana zbrojona` sprawdzane są następujące warunki normowe:
- Nośność obliczeniowa jako moment graniczny przekroju symetrycznie zbrojonego według
wytycznych podanych w punkcie 6.1. Przyjmowany jest prostokątny rozkład naprężeń jak
w punkcie 3.1.7(3).
- Wymagane zbrojenie wynikające z sił wewnętrznych oraz reguł podanych w punkcie 9.6.
Ze względów praktycznych zbrojenie przyjmowane jest jako symetryczne po obu stronach
oraz pręty poziome są zlokalizowane bliżej powierzchni ściany niż pręty pionowe (główne).
Zbrojenie poziome podawane jest na 1 m wysokości ściany.
- Szerokość rys zgodnie z punktem 7.3 normy *PN-EN 1992-1-1* wraz z uzupełnieniem
tego punktu z normy *PN-EN 1992-3*.

W ścianie niezbrojonej efekty drugiego rzędu uwzględnia współczynnik Φ według wzoru (12.11).
W ścianie zbrojonej wykonywana jest uproszczona analiza efektów drugiego rzędu zgodnie
z zasadami z punktu 5.8 normy *PN-EN 1992-1-1*. Po wybraniu opcji `Automatyczny`
sprawdzane jest kryterium smukłości elementów wydzielonych (p. 5.8.3.1). Jeżeli nie
jest spełnione, wybierana jest jedna z metod, oparta na nominalnej sztywności lub
oparta na nominalnej krzywiźnie, prowadząca do większych wartości momentów zginających.
Wybranie opcji `Brak` powoduje pominięcie efektów drugiego rzędu. Gdy siła podłużna
osiąga siłę krytyczną z metody nominalnej sztywności, zamiast warunków przekroju
wyświetlany jest jeden wiersz `Utrata stateczności` z siłą i siłą krytyczną.

Jeżeli została wybrana opcja `Ściana obciążona siłą skupioną` sprawdzany jest warunek
nośności ściany obciążonej miejscowo zgodnie z p. 6.7 normy *PN-EN 1992-1-1*, czyli
nośność na docisk. W przypadku, gdy nośność ta jest przekroczona opcją `Ściana zbrojona`
możemy zwymiarować dodatkowe zbrojenie pionowe na siły rozciągające spowodowane
obciążeniem miejscowym:

![Ściana żelbetowa obciążona siłą skupioną](zelbet_skupiona.png)

**Ramka przycisków po prawej** stronie zawierająca następujące funkcje:
- Przycisk `Oblicz` aktualizuje część z wynikami dla zadanych wartości.
- Przycisk `Usztywnienia` otwiera ponownie wcześniej opisane okno
[Usztywnienia](#usztywnienia).
- Przycisk `Wczytaj` wczytuje dane z pliku z końcówką *.MUR* (ściany murowe) lub *.BET*
(ściany żelbetowe).
- Przycisk `Zapisz` zapisuje dane do takiego samego pliku.
- Przycisk `Do schowka` kopiuje listę z notką obliczeniową do schowka. Po zamknięciu
modułu schowek zostaje wyczyszczony.
- Przycisk `Do Worda` otwiera nowy dokument zawierający notkę obliczeniową. Ponowne
naciśnięcie przycisku powoduje dopisanie wyników do otwartego dokumentu. W przypadku
posiadania innego pakietu niż *Microsoft Office*, jest tworzony i otwierany
nowy plik *Nazwa_zadania.MUR.DOCX* lub *Nazwa_zadania.BET.DOCX* w lokalizacji zadania.
- Przycisk `Do DXF` zapisuje rysunek zbrojeniowy ściany żelbetowej z wykazem stali do
programu CAD, co opisano w części [Rysunek DXF](#rysunek-dxf). Przycisk jest aktywny po
włączeniu opcji `Ściana zbrojona`, nie ma go w module ścian murowych.
- Przycisk `Zestawienie` otwiera tabelę ścian zapisanych w pliku zadania z wymiarami,
materiałami, zbrojeniem, największym wytężeniem i warunkiem decydującym. Ściany inne niż
bieżąca pokazane są w stanie z ostatniego zapisu.
- Przycisk `Aktualizuj` pobiera i instaluje najnowszą wersję pakietu. Przed instalacją
należy zamknąć program **ABC**. Pomarańczowy kolor czcionki oznacza, że jest dostępna
aktualizacja.
- Przycisk `Instrukcja` otwiera tę stronę.
- Przycisk `Zamknij` zapisuje wyniki i zamyka moduł, skąd można przejść do wyboru
kolejnego miejsca.
- Przełączanie opcji `Zawsze na wierzchu` powoduje przypięcie lub odpięcie modułu ponad
innymi oknami (domyślnie włączony przy uruchamianiu z programu **ABC**).
- Zaznaczenie opcji `Domyślne` powoduje, że po zamknięciu modułu bieżące ustawienia
zostają zapisane jako domyślne do wymiarowania kolejnych miejsc.

### Rysunek DXF

![Okno Do DXF](zelbet_do_dxf.png)

Przycisk `Do DXF` w module ścian żelbetowych otwiera okno z ustawieniami rysunku.
Element narysowany jest zawsze w skali 1:1 w milimetrach, a `Skala wydruku` zmienia
tylko wielkość opisów, wymiarów i kreskowania. Zapisany rysunek otwiera się w programie
przypisanym do plików *.DXF*. Wybrane ustawienia są zapamiętywane razem z danymi
elementu.

Rysunek zawiera widok i przekrój ściany, pręty wyciągnięte oraz wykaz stali. Pręty
poziome leżą bliżej powierzchni ściany niż pionowe, jak w obliczeniach. Skrajne pręty
leżą przy otulinie, a pozostałe w równych odstępach, nie większych niż rozstaw przyjęty
w obliczeniach. Rozstaw na rysunku może być więc mniejszy, a masa stali w wykazie nieco
większa niż w notce obliczeniowej. Siatki łączą spinki, co najmniej 4 szt./m² według p.
9.6.4(2) normy *PN-EN 1992-1-1*, oznaczone na widoku krzyżykami.

Wykaz stali dotyczy długości ściany podanej na planszy głównej. Gdy opcja `Długość` jest
odznaczona, na widoku pokazany jest wycinek ściany, a długość odcinka do wykazu podaje
się w oknie. Pręty dłuższe niż 12 m należy łączyć na zakład, długość zakładów nie jest
ujęta w wykazie.

Rysunek nie zawiera zbrojenia naroży, krawędzi i otworów ani zakładów z prętami innych
kondygnacji. Rysunek jest podstawą do dalszego opracowania w programie CAD i wymaga
sprawdzenia przez projektanta.
