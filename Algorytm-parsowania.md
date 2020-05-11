## Parser
# Czytanie danych z OSM
Parser przyjmuje plik z json z danymi z OSM. Następnie czytane są z tego pliku struktury z typu "node" oraz następuje filtracja ze wzgledu na występujące tagi (nie chcemy parsować np.ścieżek,parków itp.) na samym konću są one mapowane do klasy OsmNode, analogiczny proces zachodzi dla typu "way" czego wynikiem jest utworzenie listy obiektów OsmWay
`data class OsmWay(
    val id: String,
    val nodes: List<OsmNode>,
    val maxSpeed: Speed,
    val lanes: Int = 1,
    val oneWay: Boolean = false,
    val secondary: Boolean = false
)`. 
Kolejnym krokiem jest stworzenie już własciwych struktur wykorzystywanych podczas symulacji, co odbywa się poprzez iteracje po lisćie z OsmWay.
# Tworzenie Node
1. Tworzymy pary nodów z Osmway (node1,node2)(node2,node3)...(nodeN-1,nodeN).
2. Dla każdej z pary wyliczamy ile nodów, należy stworzyć między nimi (dystans/długośćKomórki)
3. 1 i ostatnia komórka może zostać zmapowana na TrafficLightNodel lub BasicNode w zależności od posiadanych tagów oraz dodawane są do Connectora(o tym pózniej), z kolei komórki między jedynie zostają zmapowane na BasicNode wraz z uaktualnioną pozycją.
4. Uzupełnioną liste komórek o nowo dodane komórki, znowu analogicznie parujemy i zaznaczamy sąsiedztwo. (pierwszy z pary zostaje lewym drugiego, a drugi prawym pierwszego).
5. Powtarzamy pkt 1-4 dla każdego z pasów jezdni, oraz zaznaczamy sąsiedztwo między pasami (TOP,BOTTOM)
6. Jeżeli droga jest dwukierunkowa  to powtarzamy pkt 1-5, z tym że liczba pasów dla każdego z kierunków jest równa połowie wszystkich pasów drogi.
# Connector - skrzyżowania
Gdy już wszystkie Node zostały stworzone następuje proces łączenia. Wcześniej wspomniany Connector posiada mapę (NodeId, List<Node>) wszystkich komórek które nie posiadają lewego lub prawego sąsiada. Jeżeli rozmiar List<Node> jest wiekszy od 2 (czyli, dany node jest skrzyżowaniem) to usuwamy sąsiadów TOP oraz BOTTOM.
Następnie dla każdej komórki z listy losujemy dla każdego brakującego sąsiada nową komórke z tej samej listy, oraz odpowiednio ustawiamy sąsiędztwa.
# Connector - skrzyżowania v2
W nowej wersji tworzenia skrzyżowań. Connector posiada mapę (String, List<Node>), gdzie klucz odpowiada identyfikatorowi komórki z OSM, a wartość liście naszych symulacyjnych Nodów powstałej na bazie komórki z OSM z danym Id. Iterując po kazdej takiej liscie i dla każdej komórki z listy jest tworzony ConnectorNode, który spełnia interfejs Node symulacyjnego, lecz podczas jego tworzenia przyjmuje listę nodów, a podczas gdy chcemy pobrać jego sąsiadów, w locie jest tworzona ich mapa. Oznacza to, że gdy dwa razy wywołamy na ConnectorNode node.neighbours, możemy uzyskać dwie różne struktury sąsiedztwa. Dodatkowo podczas samej symulacji ConnectorNode nie jest brany pod uwagę podczas przemieszczania się samochodu, jedynie wyciągni są jego sąsiedzi.