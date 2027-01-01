# Pręty żelbetowe

[Instrukcja](#instrukcja) | [Moduły do ABC](https://pkpkbud.github.io/)

Moduł do szybkiego projektowania belek i słupów żelbetowych zgodnie z Eurokodami w
programach **ABC** firmy [PRO-SOFT](https://www.pro-soft.gliwice.pl/). Tam, gdzie Eurokod
zostawia swobodę, korzysta z normy *PN-B-03264* (strzemiona czterocięte, rysy ukośne,
pręty przy bokach belki, uzwojenie słupa). Przed zakupem działa w trybie
DEMO, gdzie nie można zmieniać parametrów materiałowych jak: beton i stal (przyjmowane są
C12/15 i 35G2Y).

## Instrukcja

Wskazówki dotyczące danej funkcji pojawiają się po najechaniu na opis kursorem myszy.
Wartości można wpisywać, zatwierdzając klawiszem `Enter`, lub zmieniać strzałkami przy
polu albo klawiszami `↑`-`↓`.

### Uruchomienie

Moduł działa tylko z poziomu programu **ABC**, nie ma trybu kalkulatora.
W wynikach zadania w menu `Wymiar` dostępna jest opcja `Pręty żelbetowe`. Po wyborze
pręta i opisaniu miejsca wymiarowania w oknie `Opis miejsca` uruchamia się moduł.
W przypadku, gdy ta możliwość nie jest dostępna, należy zaktualizować program **ABC**
do wersji 6.27.
Z programu **ABC** pobierane są wymiary przekroju, klasa betonu, numery węzłów oraz
siły wewnętrzne (wariant lub obwiednia), położenie podpór i słupów, współczynniki długości
wyboczeniowej oraz momenty i przemieszczenia do sprawdzenia rys i ugięcia z wariantu
wybranego jako `Obc. długotrwałe do rys`. Bez tego wariantu pojawia się komunikat, rysy
i ugięcia nie są sprawdzane, a w efektach II rzędu przyjmuje się M,q = M,Ed / 1,5.

Rodzaj pręta jest rozpoznawany automatycznie:
- Pręt o przekroju okrągłym jest słupem, a o przekroju teowym i dwuteowym belką.
- Pręt pionowy, czyli taki, w którym siła ściskająca rośnie o ciężar własny, jest słupem.
- Pozostałe pręty są belkami, gdy siła ściskająca nie przekracza 0,1 Ac fcd, a powyżej
słupami (p. 5.1.2(1) normy *PN-EN 1998-1*). Gdy w obciążeniach nie ma ciężaru własnego,
słupem jest też ściskany wspornik.

Belka o szerokości co najmniej pięć razy większej od wysokości jest liczona jak pasmo płyty
(p. 5.3.1(4) normy *PN-EN 1992-1-1*).

W przypadku słupa i belki z efektami II rzędu przy pierwszym uruchomieniu otwiera się okno
[Wyboczenie](#wyboczenie).

### Siły nad podporami

W oknie `Opis miejsca` programu **ABC** wybiera się, czy siły przy podporach belki podawane są
`W osi podpory`, czy `Na krawędzi podparcia`. Przy opcji `W osi podpory` moduł przyjmuje siły
z programu **ABC** bez zmian. Przy opcji `Na krawędzi podparcia` zmniejsza je według
normy *PN-EN 1992-1-1*:
- Moment nad słupem i nad podporą pośrednią maleje o 0,125 F,Ed,sup t (p. 5.3.2.2(4)).
Przy słupie przyjmuje się co najmniej moment na jego krawędzi i co najmniej 0,65 momentu
pełnego zamocowania (p. 5.3.2.2(3)), dlatego moment może być większy niż z programu **ABC**.
- Siła poprzeczna brana jest z odległości d od krawędzi podpory (p. 6.2.1(8)), gdy przeważa
obciążenie równomierne. Nośność ściskanych krzyżulców sprawdzana jest dla pełnej siły.

W przęsłach belki ciągłej moment jest nie mniejszy niż przy pełnym utwierdzeniu podpór
wewnętrznych. Rysy i ugięcia liczone są zawsze z sił z programu **ABC**. Przyjęte zasady
podane są w notce.

### Wyboczenie

![Okno Wyboczenie](wyboczenie.png)

W oknie można zdefiniować długości efektywne pręta l0 = μ l w obu kierunkach. Domyślnie
przyjmowane są współczynniki μ z programu **ABC**. Dotyczą one zawsze całej długości
wybranego miejsca, także gdy słup przechodzi przez kilka kondygnacji. Współczynnik μ
można też wpisać lub, w przypadku słupa, obliczyć po zaznaczeniu opcji `Metoda normowa`
z podatności węzłów według wzorów (5.15) i (5.16) normy *PN-EN 1992-1-1*. Kondygnacje
liczone są wtedy osobno. Dla każdego końca słupa należy wybrać zamocowanie: `Rygle`,
`Utwierdzenie`, `Przegub` lub `Wolny`, a w przypadku rygli podać ich wymiary i
rozpiętości, czy element jest usztywniony oraz długości słupów nad i pod węzłami.
Zamocowania są podpowiadane na podstawie momentów z programu **ABC**, a podstawa słupa
to koniec, w którego stronę rośnie siła ściskająca. Zmiany działają od razu.

Słup podparty tylko w jednym kierunku moduł rozpoznaje po przemieszczeniach. Gdy w wolnym
kierunku nie ma obciążenia poziomego, przemieszczenia są zerowe i współczynnik μ = 2,00
trzeba wpisać samemu.

W belce przycisk `Wyboczenie` jest aktywny, gdy jest ona ściskana. Efekty II rzędu sprawdzane
są wtedy w każdym przęśle osobno.

### Projektowanie

Plansza główna modułu składa się z opisanych poniżej elementów.

![Plansza projektowania belki ciągłej](plansza.png)

![Plansza projektowania słupa](plansza_slup.png)

**Ramka z danymi po lewej stronie**, gdzie należy podać wartości dotyczące materiałów,
otuliny oraz zbrojenia. `Opis` pobierany jest z programu **ABC**: nazwa miejsca i numery węzłów.
Pręt można podzielić na maksymalnie pięć odcinków o różnym zbrojeniu dolnym, górnym
i rozstawie strzemion. `do x` to koniec odcinka liczony od pierwszego węzła. Lista `Odcinek`
nad tabelą zawiera podział i usuwanie wybranego odcinka oraz dobór zbrojenia tylko w nim.
Przy prętach dolnych i górnych można dodać pręty dodatkowe o innej
średnicy, a przycisk `=>` przepisuje średnice prętów dolnych na górne.

Strzemiona `Auto` w belce szerszej niż 350 mm z więcej niż trzema prętami rozciąganymi są
czterocięte (*PN-B-03264*). W słupie układ strzemion wynika z p. 9.5.3(6) normy
*PN-EN 1992-1-1*: gdy pręt leży dalej niż 150 mm od pręta trzymanego, dodawane jest strzemię
rombowe, wieloboczne, otwarte lub para strzemion zachodzących na siebie, według książki
*Konstrukcje żelbetowe według Eurokodu 2* Włodzimierza Starosolskiego. Strzemiona
`4-cięte` można też wybrać samemu przy każdej szerokości przekroju prostokątnego lub
teowego, gdy górą i dołem są co najmniej cztery pręty. W słupie okrągłym można wybrać
uzwojenie w oknie `Ustawienia`. Linia śrubowa ma jeden skok na całej długości.

Przycisk `Obliczenie otulenia` otwiera okno, gdzie można sprawdzić i zastosować nominalne
otulenie betonem zbrojenia wg p. 4.4.1 normy *PN-EN 1992-1-1*. Przycisk `Warunki pożarowe`
opisany jest [niżej](#warunki-pożarowe). Pod ramką pokazany jest przekrój wybranego odcinka.

**Rysunek w centralnej części** przedstawia widok pręta ze zbrojeniem oraz wykres
wybranej siły wewnętrznej z nośnością. Słup rysowany jest podstawą na dole. Kliknięcie
wybiera odcinek, podwójne kliknięcie dzieli odcinek w tym miejscu, a prawy przycisk
myszy otwiera to samo menu co lista `Odcinek`. Wartości sił
i nośności można odczytać po najechaniu kursorem myszy na rysunek. Miejsca, w których
przekroczona jest nośność, zaznaczone są na czerwono.

**Ramka z wynikami u dołu**, która aktualizuje się po zmianie wartości parametrów
lub po naciśnięciu przycisku `Oblicz`. Każda linijka zawiera opis sprawdzanego warunku,
wzór oraz stopień wytężenia podany w procentach. Stopień wytężenia większy niż 999%
podawany jest jako `> 999%`. W przypadku, gdy któryś warunek nie jest spełniony, kolor
tekstu zmienia się na czerwony. Nie są również pokazywane sprawdzenia wyników o zerowym
wytężeniu. Na końcu wzoru w nawiasie kwadratowym podane jest decydujące miejsce lub
odcinek, a w przypadku obwiedni sił także decydujący przypadek. Szczegóły obliczeń
wyświetlone zostaną po najechaniu kursorem myszy na opis warunku.

Sprawdzane są następujące warunki zgodnie z normą *PN-EN 1992-1-1*:
- Zginanie z siłą podłużną, również ukośne, a w przypadku słupa ściskanie
z imperfekcją lub z efektami II rzędu (metoda nominalnej sztywności lub krzywizny).
- Ścinanie, skręcanie oraz ścinanie między półką i środnikiem.
- Zbrojenie minimalne i maksymalne, rozstaw prętów i strzemion oraz pręty przy
powierzchniach bocznych.
- Szerokość rys oraz ugięcie obliczone przez całkowanie krzywizn. Szerokość rys
ukośnych sprawdzana jest według normy *PN-B-03264*. Ugięcie sprawdzane jest w każdym
przęśle, na końcu wspornika z obrotem podpory (granica l/250) oraz w słupie.

Siły podłużnej od obciążeń długotrwałych program **ABC** nie podaje, a ściskanie zmniejsza
rysy i ugięcia. Przyjmowana jest więc najmniejsza siła z obwiedni, a z jednego wariantu
N,Ed / 1,5. Przy dużych obciążeniach zmiennych należy wczytać obwiednię.

Przycisk `Krzywa interakcji` w menu `Wyniki` po prawej stronie pozwala na pokazanie
nośności przekroju wybranego odcinka jako zależności siły podłużnej do granicznego
momentu gnącego, wraz z punktami sił z programu **ABC**. Przycisk `Do pliku` pozwala
na zapisanie krzywej interakcji jako obrazu w formacie *.PNG*.

![Okno Krzywa interakcji](krzywa.png)

**Ramka przycisków po prawej** stronie zawierająca następujące funkcje:
- Przycisk `Oblicz` aktualizuje rysunek i część z wynikami dla zadanych wartości.
- Przycisk `Dobierz` dzieli pręt na odcinki i dobiera pręty oraz strzemiona, także ze
względu na rysy i ugięcie, maksymalnie do As,max = 0,04 Ac. W przypadku, gdy zbrojeniem
nie da się spełnić warunków, pojawia się komunikat - należy zmienić przekrój, klasę
betonu albo średnicę prętów. Do podpór doprowadzone jest co najmniej 25% zbrojenia
przęsłowego. Prawy przycisk myszy na przycisku pozwala dobrać tylko pręty albo tylko
strzemiona w wybranym odcinku.
- Przycisk `Wyboczenie` otwiera ponownie wcześniej opisane okno
[Wyboczenie](#wyboczenie).
- Przycisk `Siły wew.` otwiera tabelę sił wewnętrznych pobranych z programu **ABC**.
- Przycisk `Ustawienia` zawiera dodatkowe opcje obliczeniowe oraz konfigurację wartości
parametrów takich jak częściowe współczynniki bezpieczeństwa. W dodatkowych opcjach
obliczeniowych można wybrać sposób uwzględnienia efektów II rzędu w słupie, uzwojenie
słupa okrągłego oraz czas trwania obciążenia, graniczną szerokość rys i ugięcie
graniczne.
- Przycisk `Do schowka` kopiuje listę z notką obliczeniową do schowka. Po zamknięciu
modułu schowek zostaje wyczyszczony.
- Przycisk `Do Worda` otwiera nowy dokument zawierający notkę obliczeniową z rysunkiem
pręta i przekrojami wszystkich odcinków. Ponowne naciśnięcie przycisku powoduje
dopisanie wyników do otwartego dokumentu. W przypadku posiadania innego pakietu niż
*Microsoft Office*, jest tworzony i otwierany nowy plik *Nazwa_zadania.PRT.DOCX*
w lokalizacji zadania.
- Przycisk `Do DXF` zapisuje rysunek zbrojeniowy pręta z wykazem stali do programu CAD,
co opisano w części [Rysunek DXF](#rysunek-dxf).
- Przycisk `Zestawienie` otwiera tabelę prętów zapisanych w pliku zadania, co opisano
w części [Zestawienie](#zestawienie).
- Przycisk `Aktualizuj` pobiera i instaluje najnowszą wersję pakietu. Przed instalacją
należy zamknąć program **ABC**. Pomarańczowy kolor czcionki oznacza, że jest dostępna
aktualizacja.
- Przycisk `Instrukcja` otwiera tę stronę.
- Przycisk `Zamknij` zapisuje wyniki i zamyka moduł, skąd można przejść do wyboru
kolejnego miejsca. Przy ponownym uruchomieniu dla tego samego pręta dane są wczytywane.
- Przełączanie opcji `Zawsze na wierzchu` powoduje przypięcie lub odpięcie modułu ponad
innymi oknami (domyślnie włączony przy uruchamianiu z programu **ABC**).
- Zaznaczenie opcji `Wymiary na rysunku` pokazuje linie wymiarowe odcinków i pręta.
- Zaznaczenie opcji `Domyślne` powoduje, że po zamknięciu modułu bieżące ustawienia
zostają zapisane jako domyślne do wymiarowania kolejnych miejsc.

### Warunki pożarowe

![Okno Warunki pożarowe](pozar.png)

Przycisk `Warunki pożarowe` otwiera okno, gdzie dla wybranej klasy odporności ogniowej
i sposobu nagrzewania można sprawdzić i zastosować otulinę zbrojenia metodami tabelarycznymi
normy *PN-EN 1992-1-2*:
- Słupy: metoda A (tablica 5.2a i wzór (5.7)) oraz metoda B (tablice C.1÷C.9). Przyjmowana
jest ta, która daje mniejsze wymagania.
- Belki: tablice 5.5÷5.7, z temperaturą krytyczną stali zależną od wytężenia.
- Pasma płyt (b ≥ 5 h): tablica 5.8.

Wartości pośrednie są interpolowane, a poza zakresem tablic wynik nie jest podawany. Dotyczy
to przede wszystkim słupów nieusztywnionych i słupów o dużym mimośrodzie. Obliczenia
prowadzone są dla przekroju z programu **ABC**. Zmiana jego wymiarów wskazywana jest tylko
wtedy, gdy samą otuliną wymagań nie da się spełnić. Przycisk `Zastosuj` przenosi otulinę do
danych, a szczegóły obliczeń podaje podpowiedź.

### Rysunek DXF

![Okno Do DXF](do_dxf.png)

Przycisk `Do DXF` otwiera okno z ustawieniami rysunku. Element narysowany jest zawsze w
skali 1:1 w milimetrach, a `Skala wydruku` zmienia tylko wielkość opisów, wymiarów i
kreskowania. Zapisany rysunek otwiera się w programie przypisanym do plików *.DXF*.
Wybrane ustawienia są zapamiętywane razem z danymi elementu.

Rysunek zawiera widok belki lub słupa, przekroje odcinków o różnym zbrojeniu, pręty
i strzemiona wyciągnięte z przekroju oraz wykaz stali dla podanej w oknie liczby
jednakowych elementów:
- Pręty obejmują odcinki, w których są potrzebne, i są przedłużone o zakotwienie
z uwzględnieniem przesunięcia wykresu momentów.
- Pręty górne belki sięgające jej końca są zagięte w dół. Gdy zagięcie nie mieści całej
długości zakotwienia `lbd`, podana jest ona w uwagach i należy ją zapewnić w podporze.
- Rozstaw strzemion w odcinku nie jest większy niż przyjęty w obliczeniach. Pierwsze
i ostatnie leży za zagięciem prętów, co najmniej 50 mm od końca pręta.
- Strzemiona czterocięte to dwa jednakowe strzemiona zachodzące na siebie w środku
szerokości.
- Strzemiona dodatkowe słupa (rombowe, wieloboczne, otwarte) są takie jak w obliczeniach.

Długości prętów liczone są w osiach węzłów, bez prętów łączących z sąsiednimi
elementami. Pręty dłuższe niż 12 m należy łączyć na zakład, długość zakładów nie jest
ujęta w wykazie. Rysunek jest podstawą do dalszego opracowania w programie CAD i wymaga
sprawdzenia przez projektanta.

### Zestawienie

![Okno Zestawienie prętów żelbetowych](zestawienie.png)

Tabela zawiera pręty zapisane w pliku zadania: wymiary, materiały, zbrojenie, największe
wytężenie i warunek decydujący. Bieżący pręt jest pogrubiony, a pręty z niespełnionymi
warunkami są czerwone. Pozostałe pręty pokazane są w stanie z ostatniego zapisu. W celu ich
zmiany należy wybrać dane miejsce w programie **ABC**. Przycisk `Do schowka` kopiuje tabelę,
którą można wkleić do arkusza kalkulacyjnego.
