# Pręty żelbetowe

[Instrukcja](#instrukcja) | [Moduły do ABC](https://pkpkbud.github.io/)

Moduł do szybkiego projektowania belek i słupów żelbetowych zgodnie z Eurokodami w
programach **ABC** firmy [PRO-SOFT](https://www.pro-soft.gliwice.pl/). Przed zakupem
działa w trybie DEMO, gdzie nie można zmieniać parametrów materiałowych jak: beton
i stal (przyjmowane są C12/15 i 35G2Y).

## Instrukcja

Podczas korzystania z modułu, można uzyskać wskazówki dotyczące danej funkcji po
najechaniu na opis kursorem myszy. Jednostki, w jakich podane są wartości są po
lewej stronie każdego pola. Wartości można zmieniać, wpisując na klawiaturze i
zatwierdzając klawiszem `Enter`, klikając na znaki `góra`-`dół` po prawej stronie
pola lub wciskając klawisze strzałek `↑`-`↓` na klawiaturze.

### Uruchomienie

Moduł działa tylko z poziomu programu **ABC**, nie ma trybu kalkulatora.
W wynikach zadania w menu `Wymiar` dostępna jest opcja `Pręty żelbetowe`. Po wyborze
pręta i opisaniu miejsca wymiarowania w oknie `Opis miejsca` uruchamia się moduł.
Z programu **ABC** pobierane są wymiary przekroju, klasa betonu, numery węzłów oraz
siły wewnętrzne (wariant lub obwiednia) wraz z momentami do sprawdzenia rys i ugięcia
z wariantu wybranego jako `Obc. długotrwałe do rys`. Siły należy podawać od węzła do węzła,
bez odległości od krawędzi podpory.

Rodzaj pręta jest rozpoznawany automatycznie. Słupem jest pręt okrągły, pręt pionowy
(siła ściskająca rośnie o ciężar własny), pręt ściskany siłą ν ≥ 0,05 oraz ściskany
wspornik. Pozostałe pręty projektowane są jako belki. W przypadku słupa przy pierwszym
uruchomieniu otwiera się okno [Wyboczenie](#wyboczenie).

### Wyboczenie

![Okno Wyboczenie](wyboczenie.png)

W oknie można zdefiniować długości efektywne słupa l0 = μ l w obu kierunkach.
Współczynnik μ można wpisać lub obliczyć po zaznaczeniu opcji `Metoda normowa`
z podatności węzłów według wzorów (5.15) i (5.16) normy *PN-EN 1992-1-1*. Dla każdego
końca słupa należy wybrać zamocowanie: `Rygle`, `Utwierdzenie`, `Przegub` lub `Wolny`,
a w przypadku rygli podać ich wymiary i rozpiętości, czy element jest usztywniony oraz
długości słupów nad i pod węzłami. Zamocowania są podpowiadane na
podstawie momentów z programu **ABC**, a podstawa słupa to koniec, w którego stronę
rośnie siła ściskająca. Zmiany działają od razu, a okno zamyka się przyciskiem `OK`.
W przypadku belki przycisk `Wyboczenie` jest nieaktywny.

### Projektowanie

Po uruchomieniu pokazuje się plansza główna modułu. Na niej przeprowadzane jest całe
projektowanie. Składa się z opisanych poniżej elementów.

![Plansza projektowania pręta](plansza.png)

**Ramka z danymi po lewej stronie**, gdzie należy podać wartości dotyczące materiałów,
otuliny oraz zbrojenia. `Opis` można dowolnie modyfikować, domyślnie wpisana jest nazwa
miejsca z programu **ABC** i numery węzłów. Pręt można podzielić na maksymalnie pięć odcinków o różnym
zbrojeniu dolnym, górnym i rozstawie strzemion. `do x` to koniec odcinka liczony od
pierwszego węzła. Przy prętach dolnych i górnych można dodać pręty dodatkowe o innej
średnicy, a przycisk `=>` przepisuje średnice prętów dolnych na górne. Strzemiona `Auto`
mogą być czterocięte przy szerokości większej niż 350 mm: w belce z więcej niż trzema
prętami rozciąganymi (*PN-B-03264*), a w słupie, gdy pręt leży dalej niż 150 mm od
naroża strzemienia (p. 9.5.3(6) normy *PN-EN 1992-1-1*). Strzemiona `4-cięte` można też
wybrać samemu przy każdej szerokości przekroju prostokątnego lub teowego, gdy górą
i dołem są co najmniej cztery pręty. Przycisk
`Obliczenie otulenia` otwiera okno, gdzie można sprawdzić i zastosować nominalne
otulenie betonem zbrojenia wg p. 4.4.1 normy PN-EN 1992-1-1. Pod ramką pokazany jest
przekrój wybranego odcinka.

**Rysunek w centralnej części** przedstawia widok pręta ze zbrojeniem oraz wykres
wybranej siły wewnętrznej z nośnością. Słup rysowany jest podstawą na dole. Kliknięcie
wybiera odcinek, podwójne kliknięcie dzieli odcinek w tym miejscu, a prawy przycisk
myszy otwiera menu z doborem prętów lub strzemion tylko w tym odcinku. Wartości sił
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
ukośnych sprawdzana jest według normy *PN-B-03264*.

Przycisk `Krzywa interakcji` w menu `Wyniki` po prawej stronie pozwala na pokazanie
nośności przekroju wybranego odcinka jako zależności siły podłużnej do granicznego
momentu gnącego, wraz z punktami sił z programu **ABC**. Przycisk `Do pliku` pozwala
na zapisanie krzywej interakcji jako obrazu w formacie *.PNG*.

**Ramka przycisków po prawej** stronie zawierająca następujące funkcje:
- Przycisk `Oblicz` aktualizuje rysunek i część z wynikami dla zadanych wartości.
- Przycisk `Dobierz` dzieli pręt na odcinki i dobiera pręty oraz strzemiona, także ze
względu na rysy i ugięcie, maksymalnie do As,max = 0,04 Ac. W przypadku, gdy zbrojeniem
nie da się spełnić warunków, pojawia się komunikat - należy zmienić przekrój, klasę
betonu albo średnicę prętów. Prawy przycisk myszy na rysunku pozwala dobrać zbrojenie
tylko w wybranym odcinku.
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
- Przycisk `Aktualizuj` sprawdza, czy jest uruchomiona aktualna wersja pakietu oraz w
razie potrzeby umożliwia pobranie i aktualizację do najnowszej wersji. Plik instalacyjny
jest pobierany w tle, trzeba poczekać na jego pobranie. Następnie moduł jest wyłączany
i uruchamia się instalacja. Zaleca się zamknięcie programu **ABC** przed instalacją.
Pomarańczowy kolor czcionki przycisku sygnalizuje, że jest dostępna aktualizacja.
- Przycisk `Instrukcja` otwiera niniejszą stronę internetową z instrukcją modułu.
- Przycisk `Zamknij` zapisuje wyniki i zamyka moduł, skąd można przejść do wyboru
kolejnego miejsca. Przy ponownym uruchomieniu dla tego samego pręta dane są wczytywane.
- Przełączanie opcji `Zawsze na wierzchu` powoduje przypięcie lub odpięcie modułu ponad
innymi oknami (domyślnie włączony przy uruchamianiu z programu **ABC**).
- Zaznaczenie opcji `Wymiary na rysunku` pokazuje linie wymiarowe odcinków i pręta.
- Zaznaczenie opcji `Domyślne` powoduje, że po zamknięciu modułu bieżące ustawienia
zostają zapisane jako domyślne do wymiarowania kolejnych miejsc.

### Rysunek DXF

![Okno Do DXF](do_dxf.png)

Przycisk `Do DXF` otwiera okno z ustawieniami rysunku. Element narysowany jest zawsze w
skali 1:1 w milimetrach, a `Skala wydruku` zmienia tylko wielkość opisów, wymiarów i
kreskowania. Po naciśnięciu `Zapisz` wybiera się nazwę pliku, a rysunek otwiera się w
programie przypisanym do plików *.DXF*. Wybrane ustawienia są zapamiętywane razem z
danymi elementu.

Rysunek zawiera widok belki lub słupa, przekroje odcinków o różnym zbrojeniu, pręty
i strzemiona wyciągnięte z przekroju oraz wykaz stali dla podanej w oknie liczby
jednakowych elementów:
- Pręty obejmują odcinki, w których są potrzebne, i są przedłużone o zakotwienie
z uwzględnieniem przesunięcia wykresu momentów.
- Pręty górne belki sięgające jej końca są zagięte w dół. Gdy zagięcie nie mieści całej
długości zakotwienia `lbd`, podana jest ona w uwagach i należy ją zapewnić w podporze.
- Rozstaw strzemion w odcinku nie jest większy niż przyjęty w obliczeniach. Pierwsze
i ostatnie leży 50 mm od końca pręta.
- Strzemiona czterocięte to dwa jednakowe strzemiona zachodzące na siebie w środku
szerokości.
- Pręty boczne słupa leżące dalej niż 150 mm od naroża strzemienia mają spinki.

![Rysunek zbrojeniowy belki](rysunek_dxf.png)

Długości prętów liczone są w osiach węzłów, bez prętów łączących z sąsiednimi
elementami. Pręty dłuższe niż 12 m należy łączyć na zakład, długość zakładów nie jest
ujęta w wykazie. Rysunek jest podstawą do dalszego opracowania w programie CAD i wymaga
sprawdzenia przez projektanta.
