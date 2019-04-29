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
## Plik konfiguracyjny
Konfiguracja jest otrzymywana przez użycie pliku JSON. Plik ten zawiera listę obiektów, gdzie pierwszy z nich to obiekt zawierający atrybuty globalne takie jak liczba iteracji lub typ problemu. Następnie kolejne obiekty zawierają informację o kolejności wywoływania filtrów pożądaną przez użytkownika. Poniżej została przedstawiona przykładowa forma takiego pliku.

````
[
  {
    "name": "GLOBALINFO",
    "problemType": "COMBINATORIAL",
    "iterations": 100
  },
  {
    "name": "INITIATION",
    "populationSize": 300
  },
  {
    "name": "FITNESSCAL"
  },
  {
    "name": "SELECTION",
    "selectionNum": 200
  },
  {
    "name": "CROSSING",
    "newGenerationSize": 300
  },
  {
    "name": "MUTATION",
    "mutationProbability": 5
  }
]
````
## Klasy
### UserConfig
Klasa odpowiedzialna za odbieranie informacji od użytkownika w postaci pliku konfiguracyjnego JSON oraz sprawdzanie jego poprawności.

### ProcessConnector
Klasa odpowiedzialna za sprawdzenie poprawności otrzymanej konfiguracji od użytkownika oraz połączenie ze sobą odpowiednich bundli z filtrami w zależności od rodzaju problemu
