## Opis projektu

Celem projektu jest utworzenie głównego komponentu, który będzie przeprowadzać cały proces rozwiązywania problemu przy użyciu algorytmu populacyjnego. Odbywać się to będzie za pomocą łączenia ze sobą w odpowiedniej kolejności filtrów, które będą dobierane pod warunki zdefiniowane początkowo przez użytkownika oraz do kategorii problemu.

## Wymagania
### Wymagania funkcjonalne
* odbieranie konfiguracji od użytkownika
* sprawdzanie poprawności konfiguracji użytkownika
* połączenie ze sobą odpowiednich bundli z filtrami
* sprawdzanie warunków zatrzymania algorytmu 
### Wymagania niefunkcjonalne
*  użycie bundli OSGI
## Konfiguracja
### Konfiguracja ogólna
Konfiguracja jest w tym przypadku wpisywana w kodzie głównego komponentu. Użytkownik wpisuje tam pożądane wartości dla poszczególnych procesów działania algorytmu.

Początkowym parametrem konfiguracji jest typ wprowadzanego problemu. Do dyspozycji użytkownika są jego dwa rodzaje:
* Binary 
* Continuous

definiuje się go w metodzie start poprzez:
````
this.problemType = "BINARY";
````
Następnie wymagana jest od użytkownika liczba iteracji jaka ma się odbyć na populacji oraz rozmiar genotypu indywiduów populacji. Ich liczbę określa się w metodzie start poprzez:
````
this.iterations = 1;
this.genotypeSize = 1;
````
W metodzie configInit definuje się parametry przesyłane bezpośrednio do operatorów. Przykładowa konfiguracja jest przedstawiona poniżej.
````
configMap.put("individuals.selected", 4);
configMap.put("problem.crossoverProbability", 0.4);
configMap.put("population.size", 8);
configMap.put("genotype.size", this.genotypeSize);
configMap.put("problem.mutationProbability", 0.1);
````
gdzie: 
individuals.selected to liczba wybieranych najlepszych osobników,
problem.crossoverProbability to prawdopodobieństwo nastąpienia krzyżowania genów osobników,
population.size to liczba osobników w populacji,
genotype.size to rozmiar genotypu indywidualnego osobnika populacji,
problem.mutationProbability to prawdopodobieństwo wystąpienia mutacji.

### Konfiguracja populacji
Geny całej populacji są definiowane w metodzie populationInit jako ciąg, gdzie następnie dzięki parametrowi genotypeSize są dzielone na poszczególne osobniki:
````
Double[] jgenes = {1.0,3.0,42.0,52.0,12.0,42.0,42.0,2.0,47.0,98.0,24.0,21.0,0.0,8.0,28.0,77.0};
````
### Konfiguracja procesu
Kolejność oraz ilość kroków w poszczególnej iteracji jest definiowana jako tablica Stringów zawierająca nazwy operatorów dopasowane do typu problemu. Przykładowa definicja:
````
private String[] steps = {"SumEvaluation", "HalfGenotypeCrossover", "HighestFitnessSelection", "RandomInitialization", "SwapMutation"};
````
## Klasy
### Main
Klasa odpowiedzialna za odbieranie informacji od użytkownika oraz sprawdzenie ich poprawności. Klasa ta jest odpowiedzialna za przeprowadzenie całego procesu działania algorytmu genetycznego.