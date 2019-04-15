## Opis projektu

Celem projektu jest implementacja filtrów używanych przez framework. Będą one odpowiedzialne za przetwarzanie rozwiązań na różne sposoby. Będą mogły być łączone w tzw pipy. Dzięki odpowiedniemu ich ułożeniu użytkownik będzie mógł rozwiązać problem z rodziny problemów populacyjnych. Jako przykładowe filtry zaimplementujemy filtry dla algorytmu genetycznego. Filtry będą miały spójne interfejsy, z dodatkowym wstrzykiwanie do nich konfiguracji. Filtry będą mogły być trzech możliwych wersjach: 
*Ciągłej
*Dyskretnej
*Kombinatorycznej
Każdy filtr będzie wystawiał także pole, do której z powyższych wersji należą. Walidacja kompatybilności filtrów będzie spoczywać na kolegach od flow frameworku. 


## Wymagania
### Wymagania funkcjonalne
* aplikowanie filtru na zadanej populacji
* trzy wersje filtrów (Ciągła, Dyskretna, Kombinatoryczna)
* wstrzykiwanie konfiguracji konfiguracji
### Wymagania niefunkcjonalne
* użycie bundli OSGI
* udostępnienie spójnego interfejsu


## Interfejsy
Interfejsy, które zostaną zaimplementowane przez komponenty wykonujące poszczególne etapy algorytmu populacyjnego.

### Interfejs operatora:
* `Population apply(Population population);` - operator przyjmuje na wejście populacje, wykonuje na niej potrzebne operacje i zwraca populacje. To umożliwia łączenie operatorów w pipeline

