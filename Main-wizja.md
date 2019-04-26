## Opis projektu

Celem projektu jest utworzenie głównego komponentu, który będzie przeprowadzać cały proces rozwiązywania problemu przy użyciu algorytmu populacyjnego. Odbywać się to będzie za pomocą wywoływania odpowiednich metod z innych komponentów, które będą dobierane pod warunki zdefiniowane początkowo przez użytkownika.

## Wymagania
### Wymagania funkcjonalne
* 
### Wymagania niefunkcjonalne
*

## Interfejsy
Interfejsy, które zostaną zaimplementowane przez komponenty wykonujące poszczególne etapy algorytmu populacyjnego.

### Interfejs generowania populacji:
* `List<T> createPopulation(int pop_size);` - zwraca wygenerowaną populację o określonej ilości osobników.

### Interfejs oceny populacji:
* `List<double> callPopFitness(List<T> population);` - zwraca listę z oceną wszystkich osobników w danej populacji.

### Interfejs wyboru najlepszych osobników:
* `List<T> selectMatingPool(List<T> population, List<double> fitness, int parents_num);` - zwraca określoną ilość osobników o najlepszej uzyskanej ocenie.


### Interfejs tworzenia nowego pokolenia:
* `List<T> crossover(List<T> parents, int offspring_size);` - zwraca nowe pokolenie osobników powstałych ze skrzyżowania rodziców.

### Interfejs mutacji:
* `List<T> mutation(List<T> offspring, float probability);` - zwraca populacje, która została poddana procesowi mutacji polegającej na wystąpieniu zmiany pojedynczego genu z określonym prawdopodobieństwem.