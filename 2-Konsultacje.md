## Radosław Chrzanowski

Dzień dobry,
W ciągu tych dwóch tygodni zrobiłem prototypy modelu, parsowania danych z osm oraz wizualizacja nodów na mapie.
Parsowanie, póki co  parsuje  Nody OSM na moje Traffic i Basic Nody, do zrobienia zostały jeszcze Nody reprezentujące skrzyżowania.
Zaczałem tez pracę nad samym algorytmem symulacji, na podstawie http://yadda.icm.edu.pl/baztech/element/bwmeta1.element.baztech-article-AGH1-0022-0043 .
Zakłada on, że pojazd zajmuje więcej niż 1 komórke. 
Pytania:
Jaką długość powinien mieć node?
Czy pojazd powinien znajdować się na jednym nodzie  czy na wielu, gdy długość node bedzie miała <2 m
Czy wszystkie pojazdy powinny mieć taki sam rozmiar?

Pozdrawiam,
Radosław Chrzanowski

## dr hab. inż. Wojciech Turek
Dziękuję za aktualizację postępów.

Nie do końca rozumiem co jest na screenach - wygląda jak część ulic z
danego obszaru, ale też widoczne są liczne błędy -linie przechodzące
przez budynki.

Model opisany w artykule prof Wąsa ma na celu dokładność modelowania
wybranych cech. Nas bardziej interesuje skalowalność obliczeń
symulacyjnych, dlatego zdecydowałbym się na uproszczenia. Pracy i
problemów i tak będzie dużo, a na razie nie wyobrażam sobie modelowania
przejeżdżania podjazdu przez granice liczone na dwóch różnych węzłach,
jeśli pojazd będzie zajmował kilka komórek.

Proszę przyjąć założenie modelu N-S - każdy pojazd mieści się w komórce,
komórka ma jakieś 6-10m długości (zakładamy także odstęp). Spróbujmy na
początek zaprojektować taki model d- ew później zastanowimy się nad
komplikacjami. Proszę zaproponować algorytm translacji mapy do takiego
podstawowego modelu N-S. Proszę stworzyć możliwie szczegółowy opis
takiego algorytmu, biorąc pod uwagę kwestię pasów, skrzyżowań, świateł
itp.

Proszę całą korespondencje, wszystkie nasze ustalenia, kopiować do
dokumentacji - wspominałem o rejestrze komunikacji? .