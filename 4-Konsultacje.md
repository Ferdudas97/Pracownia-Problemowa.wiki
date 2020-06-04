### Radosław Chrzanowski
Dzień dobry,
Zmieniłem sposób konstruowania skrzyżowań, zostało to opisane w tym samym miejscu co wcześniej. Wyznaczanie trasy działa na zasadzie minimalizacji dystansu geograficznego pomiedzy nową pozycją, a punktem docelowym. Myślałem także nad rozwiazaniem z Manhatan Distance (dystans liczony w nodach) lub wyznaczeniem trasy przed startem symulacji, lecz takie rozwiązania wydają się dosyć skomplikowane. Z drugiej strony stosując dystans geograficzny dosyć czesto wybierane zostają ślepe zaułki. Dodatkowo dodałem zbieranie części metryk. Póki co wypisywane są one na tylko na konsole, ale obecnie pracuje nad zapisem do pliku. Przeprowadziłem symulacje z 25000 samochodami jednoczesnie i z wyłączoną wizualizacją, jeden krok symulacji wykonuje się średnio z czasem 300 - 500 ms.
Pozdrawiam,
Radosław Chrzanowski.

### dr hab. inż. Wojciech Turek

Dziękuję. Muszę przyznać, że opis ciągle jest dość skrótowy i nie do
końca jestem w stanie wyobrazić sobie działanie tego podejścia we
wszystkich możliwych sytuacjach. Czy jest Pan pewien, że algorytm
zadziała poprawnie na każdym skrzyżowaniu OSM, czyli że finalnie
utworzone relacje między węzłami będą odwzorowywały rzeczywiste
możliwości przemieszczania pojazdów?

Do wyznaczania trasy warto użyć przeszukiwania grafu powstałego z
komórek i relacji między nimi. A* sprawdzi się tu dobrze, a odległość w
przestrzeni to dobra heurystyka. Oczywiście proszę użyć istniejącej
implementacji, jest ich pod dostatkiem.

Czy rozważał Pan już może reprezentowanie pierwszeństwa przejazdu?

### Radosław Chrzanowski
Dzień dobry.
Jestem tak na 90% pewny że te skrzyżowania działają dobrze. Co do pierwszeństwa, za bardzo nie rozumiem kiedy miało by ono być uwzględniane.
Pozdrawiam,
Radosław Chrzanowski