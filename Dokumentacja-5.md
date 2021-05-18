# Dokumentacja do zadania 5 z ANRO

## Cel zadania:
Celem zadania było rozwiązanie rozszerzenie dotychczas stworzonego projektu o węzeł rozwiązujący kinematykę odwrotną manipulatora.

## Wyznaczenie kinematyki odwrotnej:
Kinematykę odwrotną należało rozwiązać bez wykorzystania gotowych algorytmów KDL. Skorzystaliśmy z metody graficznej, rysując manipulator kartezjański z trzech różnych stron i na tej podstawie wyznaczając zależności pomiędzy przesunięciami w poszczególnych stawach a położeniem końcówki robota. Wyznaczone zależności:

W węźle IKIN, rozwiązującym kinematykę odwrotną manipulatora oraz w węźle OINT, zadającym pożądaną pozycję końcówki wykorzystaliśmy parametry długości linków, bazy oraz narzędzia, zdefiniowane w pliku params_server.json.

## Wyznaczenie trajektorii:
Zgodnie z poleceniem, w celu sprawdzenie poprawności działania algorytmu wyznaczającego kinematykę odwrotną manipulatora, należało wysłać szereg pozycji, w których końcówka miała się ustawić.
W tym celu utworzyliśmy funkcje:
1. interpolate_rectangle -> publikującą kolejne punkty położenia końcówki, leżące na prostokącie o zadanych bokach.
2. interpolate_ellipse -> publikującą kolejne punkty położenia końcówki, leżące na elipsie o zadanych mimośrodach.
