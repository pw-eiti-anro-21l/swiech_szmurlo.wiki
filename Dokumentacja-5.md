# Dokumentacja do zadania 5 z ANRO

## Cel zadania:
Celem zadania było rozwiązanie rozszerzenie dotychczas stworzonego projektu o węzeł rozwiązujący kinematykę odwrotną manipulatora.

## Wyznaczenie kinematyki odwrotnej:
Kinematykę odwrotną należało rozwiązać bez wykorzystania gotowych algorytmów KDL. Skorzystaliśmy z metody graficznej, rysując manipulator kartezjański z trzech różnych stron i na tej podstawie wyznaczając zależności pomiędzy przesunięciami w poszczególnych stawach a położeniem końcówki robota. Wyznaczone zależności:

1. Położenie jointa 1 -> pozycja zadana z - długość linka 1 - długość bazy
2. Położenie jointa 1 -> - długość linka 2 - pozycja zadana y
3. Położenie jointa 1 -> pozycja zadana x - długość linka 3 - długość narzędzia

W węźle IKIN, rozwiązującym kinematykę odwrotną manipulatora oraz w węźle OINT, zadającym pożądaną pozycję końcówki wykorzystaliśmy parametry długości linków, bazy oraz narzędzia, zdefiniowane w pliku params_server.json.

Jeśli wyznaczenie położenia jointów nie jest możliwe, węzeł _IKIN_ nie publikuje pozycji oraz zwraca informację o błędzie.

## Wyznaczenie trajektorii:
Zgodnie z poleceniem, w celu sprawdzenie poprawności działania algorytmu wyznaczającego kinematykę odwrotną manipulatora, należało wysłać szereg pozycji, w których końcówka miała się ustawić.
W tym celu, w węźle oint utworzyliśmy funkcje:
1. interpolate_rectangle -> publikującą kolejne punkty położenia końcówki, leżące na prostokącie o zadanych bokach.
2. interpolate_ellipse -> publikującą kolejne punkty położenia końcówki, leżące na elipsie o zadanych mimośrodach.
## Działanie programu
Uruchamiamy węzeł klienta OCMD z parametrami trajektorii. Rozkaz (wiadomość typu _ToolPosition_, zdefiniowana w folderze _srv_ w pakiecie zadanie5_interface) jest przesyłany na temacie _/op_interpolation_ do węzła OINT. 

### Struktura wiadomości:
_string method_

_float64 a_

_float64 b_

_float64 interpolation_time_

_---_

_string server_feedback_

W węźle oint wyznaczana jest trajektoria o kształcie zdefiniowanym w _method_ (prostokąt lub elipa) o bokach/mimośrodach _a/b_. Czas interpolacji zdefiniowany jest jako _interpolation_time_. Podczas wykonywania kolejnych kroków interpolacji, węzeł _OINT_ publikuje na temacie _pose_ikin_ położenie końcówki robota (typu _/PoseStamped_). Węzeł _IKIN_ subskrybuje wiadomości na tym węźle, i dla kolejnych zadanych położeń końcówki robota, wyznacza kinematykę odwrotną. Wyliczone położenia stawów są następnie publikowane na temacie _/joint_interpolate_ (wiadomość typu _JointState_) i subskrybowane przez węzeł _joint_state_publisher_.

## Węzły i zależności pomiędzy nimi:
![](https://github.com/pw-eiti-anro-21l/swiech_szmurlo/blob/main/zadanie5/screenshots/screen_rgt_graph.png)

## Pliki launch
W pakiecie zadanie5 zdefiniowaliśmy pliki launch: _oint.launch.py_, _zadanie5.launch.py_.
W pliku _oint.launch.py_ uruchamiamy węzły OINT oraz IKIN.
W pliku _zadanie5.launch.py_ uruchamiamy rviz, robot_state_publisher oraz joint_state_publisher.

## Przebiegi trajektorii

Ślad niebieski, cienki oznacza rzeczywiste położenie końcówki; ślad przezroczysty, biały to interpolowana trajektoria.

**Przebieg trajektorii prostokątnej**

![](https://github.com/pw-eiti-anro-21l/swiech_szmurlo/blob/main/zadanie5/screenshots/188108619_1461859207513543_2874492519537400150_n.png)

**Przebieg trajektorii eliptycznej**

![](https://github.com/pw-eiti-anro-21l/swiech_szmurlo/blob/main/zadanie5/screenshots/188985623_503076587495726_7352707755427860373_n.png)

## Wykresy

**Legenda:**

_ _ _ _ _ _ -> wykres realnego położenia końcówki wyznaczonego przez algorytm KDL

_________  -> wykres zadanego położenia końcówki

Wykresy położenia końcówki i położenia zadanego pokrywają się, co świadczy poprawności działania algorytmu wyznaczającego kinematykę odwrotną.

**Wykresy dla trajektorii prostokątnej**

![](https://github.com/pw-eiti-anro-21l/swiech_szmurlo/blob/main/zadanie5/screenshots/kwadrat_polozenie_koncowy.png)

**Wykresy dla trajektorii eliptycznej**

![](https://github.com/pw-eiti-anro-21l/swiech_szmurlo/blob/main/zadanie5/screenshots/elipsa.png)

**Wykres przybliżony**

Poniższy fragment wykresu pokazuje, że pozycje realne oraz zadane położenia końcówki istotnie, różnią się, jednak są to rozbieżności bardzo niewielkie.

![](https://github.com/pw-eiti-anro-21l/swiech_szmurlo/blob/main/zadanie5/screenshots/kwadrat_przyblizony.png)