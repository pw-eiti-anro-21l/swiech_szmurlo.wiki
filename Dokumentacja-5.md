# Dokumentacja do zadania 5 z ANRO

## Cel zadania:
Celem zadania było rozwiązanie rozszerzenie dotychczas stworzonego projektu o węzeł rozwiązujący kinematykę odwrotną manipulatora.

## Wyznaczenie kinematyki odwrotnej:
Kinematykę odwrotną należało rozwiązać bez wykorzystania gotowych algorytmów KDL. Skorzystaliśmy z metody graficznej, rysując manipulator kartezjański z trzech różnych stron i na tej podstawie wyznaczając zależności pomiędzy przesunięciami w poszczególnych stawach a położeniem końcówki robota. Wyznaczone zależności:

W węźle IKIN, rozwiązującym kinematykę odwrotną manipulatora oraz w węźle OINT, zadającym pożądaną pozycję końcówki wykorzystaliśmy parametry długości linków, bazy oraz narzędzia, zdefiniowane w pliku params_server.json.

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
pos_server jest serwerem wyznaczającym trajektorię na podstawie parametrów wywołania węzła klienta -> pos_client. W węźle _IKIN_
## Pliki launch
W pakiecie zadanie5 zdefiniowaliśmy pliki launch: _oint.launch.py_, _zadanie5.launch.py_.
W pliku _oint.launch.py_ uruchamiamy węzły OINT oraz IKIN.
W pliku _zadanie5.launch.py_ uruchamiamy rviz, robot_state_publisher oraz joint_state_publisher.