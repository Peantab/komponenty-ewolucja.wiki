## Opis projektu

Celem projektu jest stworzenie komponentu pozwalającego na zapis logów do bazy danych przez pozostałe komponenty. Potrzebna jest warstwa persystencji danych, które są zarówno w postaci ustrukturyzowanej jak i nieustrukturyzowanej.

## Wymagania

Wymagania funkcjonalne:
* Dodawanie logów
* Pobieranie logów (filtrowanie po zakresie czasu, wyciągnięcie n ostatnich wpisów, wyciągnięcie po identyfikatorze eksperymentu oraz nazwie)
* Wyświetlanie statystyk, rysowanie wykresów (opcjonalnie)

Wymagania niefunkcjonalne:
* Udostępnienie interfejsu do logowania modułom zewnętrznym
* Użycie bazy noSQL

## Wizja rozwiązania

![Schemat architektury](./img/LoggerArchitektura.png)

Wszystkie pozostałe komponenty rozwiązania będą miały możliwość zapisywania logów przy pomocy tego komponentu. Z punktu widzenia developerów komponentów, najważniejszym modułem dostarczanym w ramach niniejszego komponentu będzie biblioteka w języku Java zgodna z *OSGi*, przyjmująca zlecenia zapisania logów przy pomocy wygodnego, wysokopoziomowego API. Biblioteka będzie je tłumaczyła na wywołania REST API *ElasticSearch*, stanowiącego warstwę persystencji komponentu. Oprócz nich, dostarczymy również odrębną bibliotekę i wykorzystującą ją aplikację do wygodnego pobierania logów, z umożliwieniem ich przefiltrowania/wyszukiwania (np. “pokaż logi wszystkich eksperymentów, w których wykorzystano taki komponent”). Z niższym priorytetem planujemy także dostarczenie skonfigurowanego oprogramowania *Kibana*, umożliwiającego wygodne przeglądanie i wizualizację danych z logów.

## Interfejsy

Logowanie:
* `Logger()` – tworzy obiekt zawierający identyfikator eksperymentu, wywołujemy zlecenia logowania na nim, stąd nie potrzebujemy id w wywołaniu log. Logger jest przekazywany do pozostałych modułów przez moduł główny. Wypisuje w początkowym i każdym następnym logu identyfikator wykorzystywany do odczytu.
* `logger.startWork()` – wywoływany przez komponenty inne niż główny, loguje wykorzystany komponent i timestamp.
* `logger.endWork()` – loguje czas zakończenia pracy modułu, wywoływany przez poszczególne komponenty *ORAZ* główny komponent.
* `logger.log(String dane_jako_json)` – logowanie danych o dowolnej strukturze będącej prawidłowym obiektem *JSON*.
* `logger.log(Map<String, String> pola_i_wartości)` – logowanie danych umieszczonych w mapie (String, String).

Odczyt logów (biblioteka *LogReader*):
* `List<String> getLogs(int id_eksperymentu, String nazwa_indeksu)` – zwraca wszystkie logi dotyczące określonego eksperymentu z określonego indeksu (`general` dla logów użytkownika i `lifecycle` dla przebiegu eksperymentu)
* `List<String> getLastLogs(int liczba_wpisów, String nazwa_indeksu, int id_eksperymentu)` – zwraca zadaną liczbę ostatnich wpisów dotyczących określonego eksperymentu z określonego indeksu.

W sytuacjach wyjątkowych moduły zgłaszają `IOException` lub `RuntimeException`.

Odczyt logów jest także możliwy za pomocą wszelkich narzędzi do odczytu danych z bazy *ElasticSearch* (uruchomionej lokalnie na porcie 9200).