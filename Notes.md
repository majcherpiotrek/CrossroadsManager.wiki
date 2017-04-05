# Notatki 05.04

### Pomysły na klasę samochodu
* można zrobic pole informujące o tym, czy samochód porusza się czy stoi. Ruch pojazdu za pomocą  
TrnslateTransition będzie obsłużony w metodzie run() i uzależniony od stanu tegoż pola. 
* trasa samochodu utworzona przy jego tworzeniu określona jako lista dróg - a może po prostu jak ciąg  
zakrętów (N,E,S,W) ? Problem taki, żeby generować trasę, która jest możliwa do przejechania, a nie np  
dwie równoległe drogi.
* klasa będzie musiała mieć pole informujące o drodze, na której się samochód akurat znajduje oraz kierunek  
w którym się akurat porusza, aby wątek świateł, kontrolujący ruch, mógł sprawdzić czy dany samochód pod nie
podlega czy nie

### Pomysły na klasę sygnalizacji świetlnej
* wersja 1 : każde światła będą miały dostęp do globalnej listy wszystkich samochodów i będą sprawdzały  
które samochody im podlegają poprzez porównywanie swojej drogi oraz kierunku z drogą oraz kierunkiem każdego  
samochodu
* wersja 2: każde światła będą miały listę samochodów przypisaną do siebie, natomiast samochody przejeżdżając  
z jednej drogi na drugą będą przepisywane z jednej lity na drugą - PYTANIE JAK? Czy same będą się przepisywały  
-> musiałyby wtedy mieć dostęp poprzez swoje pola do list samochodów na wszystkic drogach, którymi mają jechać,
Czy może jakiś zewnętrzny kontroler będzie je przekładał z listy do listy? -> kontroler skrzyżowania,  
który byłby ponad światłami i sprawdzał co przejżdża z jednego miejsca na drugie?

* Światła będą zatrzymywały samochody poprzez zmianę ich flagi ruchu