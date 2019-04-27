## Opis projektu

Celem projektu jest utworzenie głównego komponentu, który będzie przeprowadzać cały proces rozwiązywania problemu przy użyciu algorytmu populacyjnego. Odbywać się to będzie za pomocą łączenia ze sobą w odpowiedniej kolejności filtrów, które będą dobierane pod warunki zdefiniowane początkowo przez użytkownika oraz do kategorii problemu.

## Wymagania
### Wymagania funkcjonalne
* odbieranie konfiguracji od użytkownika
* sprawdzanie poprawności konfiguracji użytkownika
* połączenie ze sobą odpowiednich bundli z filtrami
* walidacja kompatybilności filtrów
* sprawdzanie warunków zatrzymania algorytmu 
### Wymagania niefunkcjonalne
*  użycie bundli OSGI

## Klasy
### UserConfig
Klasa odpowiedzialna za odbieranie informacji od użytkownika w postaci HashMapy. Wymagane jest dostarczenie wartości wszystkich parametrów (rodzaj rozwiązywanego problemu, rozmiar populacji, liczba generacji, liczba rodziców)
##### Atrybuty
* `HashMap<String, String> configParams;` – mapa zawierająca konfigurację użytkownika.
##### Metody
* `Object getParameter(String param);` – metoda zwracająca dany parametr.
### ProcessConnector
Klasa odpowiedzialna za sprawdzenie poprawności otrzymanej konfiguracji od użytkownika oraz połączenie ze sobą odpowiednich bundli z filtrami w zależności od rodzaju problemu
