### Laboratorium z Anatomii Robotów: dokumentacja projektu 4.
Autorzy: Maciej Święch, Piotr Szmurło 06.05.2021

***

**Cel projektu**

Celem projektu była interpolacja ruchu robota na podstawie zadanych położeń stawów (część 1) oraz na podstawie zadanej pozycji w przestrzeni kartezjańskiej (część 2).

**Instrukcja**

**Część pierwsza**

Program uruchamiamy przy pomocy komend: `ros2 launch zadanie4 zadanie4.launch.py` i `ros2 launch zadanie4 jint.launch.py`. Włączamy tym samym plik launch, którym uruchamiany jest węzeł jint oraz rviz z modelem robota, robot_state_publisher oraz joint_state_publisher. Następnie komendą ros2 run zadanie4 jcmd uruchamiamy węzeł klienta, który wysyła żądania do serwera jint.

**Część druga**

Program uruchamiamy przy pomocy komend: `ros2 launch zadanie4 zadanie4_axis.launch.py` `ros2 launch zadanie4 oint.launch.py`. Włączamy tym samym plik launch, którym uruchamiany jest węzeł oint oraz rviz bez modelu robota, robot_state_publisher oraz joint_state_publisher. Następnie komendą ros2 run zadanie4 ocmd uruchamiamy węzeł klienta, który wysyła żądania do serwera oint.

**Struktura projektu**

Wykresy rqt_graph węzłów i połączeń.

**Część pierwsza**

![zad4jingrraph](https://user-images.githubusercontent.com/80161486/117353414-5f394d00-aeb0-11eb-87c8-c3d8ec30b83b.png)

**Część druga**

![rqtzad4](https://user-images.githubusercontent.com/80161486/117352733-9e1ad300-aeaf-11eb-83ae-535b8d7ad5b5.png)

  
**Działanie programu**
**Część pierwsza:**
Struktura programu składa się z węzła jcmd oraz wezła jint, które komunikują się w strukturze klient - serwer. Struktura przesyłanych informacji jest następująca:

`float64 position_joint1`

`float64 position_joint2`

`float64 position_joint3`

`float64 interpolation_time`

`string method`

`---`

`string server_feedback`


Klient wysyła do serwera zadane współrzędne pozycji końcowej końcówki, czas oraz metodę interpolacji. W odpowiedzi na rozkaz, serwer jint interpoluje ruch końcówki manipulatora i publikuje jej położenie na temacie. Po zakończonej interpolacji serwer wysyła wiadomość do klienta informującą o zakończeniu działania.

Struktura przesyłanej od klienta wiadomości zdefiniowana jest w pliku Interpolation.srv. Znajduje się on w oddzielnym pakiecie - `zadanie4_interface` w folderze srv.

**Interpolacja liniowa**
Zgodnie z poleceniem, w wersji podstawowej stosowaliśmy interpolację liniową. Przebieg prędkości końcówki robota był stały na całej długości trwania ruchu.

**Wzory na interpolację liniową**

`joint_1_state = start_joint_states[0] + (request.position_joint1 - start_joint_states[0])/steps*step`
`joint_2_state = start_joint_states[1] + (request.position_joint2 - start_joint_states[1])/steps*step`
`joint_3_state = start_joint_states[2] + (request.position_joint3 - start_joint_states[2])/steps*step`

Gdzie:
request.position_joint -> pozycja końcowa jointa zadana przez klienta
start_joint_states -> pozycja startowa jointa
steps -> liczba kroków do wykonania w czasie ruchu końcówki
step -> aktualny krok

**Interpolacja trapezowa**
W wersji rozszerzonej stosowaliśmy interpolację trapezową. W wyniku przeprowadzonych testów wybraliśmy następujące parametry przebiegu prędkości końcówki.
1. Czas w którym prędkości końcówki rośnie liniowo: od początku do 0.2 czasu trwania ruchu.
2. Czas w którym prędkości końcówki jest stała: od 0.2 do 0.8 czasu trwania ruchu.
3. Czas w którym prędkości końcówki maleje liniowo: od 0.8 czasu trwania ruchu do końca.

Dla takich czasów narastania i opadania udało się uzyskać gładkie przebiegi położenie końcówki od czasu. Dzięki zastosowaniu interpolacji trapezowej ruch manipulatora jest zdecydowanie płynniejszy niż w przypadku interpolacji liniowej.

**Część druga:**

Struktura programu składa się z węzła ocmd oraz wezła oint, które komunikują się w strukturze klient - serwer. Struktura przesyłanych informacji jest następująca:

`float64 x_goal`

`float64 y_goal`

`float64 z_goal`

`float64 roll_goal`

`float64 pitch_goal`

`float64 yaw_goal`

`float64 interpolation_time`

`string method`

`string version`

`---`

`string server_feedback`


Klient wysyła do serwera zadane współrzędne pozycji oraz orientacji końcowej końcówki, czas oraz metodę interpolacji oraz wersję zadania (podstawową/rozszerzoną). W odpowiedzi na rozkaz, serwer jint interpoluje ruch układu i publikuje jej położenie na temacie. Po zakończonej interpolacji serwer wysyła wiadomość do klienta informującą o zakończeniu działania.

Struktura przesyłanej od klienta wiadomości zdefiniowana jest w pliku OpInterpolation.srv. Znajduje się on w oddzielnym pakiecie - `zadanie4_interface` w folderze srv.

**Interpolacja liniowa**
Zgodnie z poleceniem, w wersji podstawowej stosowaliśmy interpolację liniową. Przebieg prędkości końcówki robota był stały na całej długości trwania ruchu.
**Interpolacja trapezowa**
W wersji rozszerzonej stosowaliśmy interpolację trapezową. W wyniku przeprowadzonych testów wybraliśmy następujące parametry przebiegu prędkości końcówki.
1. Czas w którym prędkości końcówki rośnie liniowo: od początku do 0.2 czasu trwania ruchu.
2. Czas w którym prędkości końcówki jest stała: od 0.2 do 0.8 czasu trwania ruchu.
3. Czas w którym prędkości końcówki maleje liniowo: od 0.8 czasu trwania ruchu do końca.

Dla takich czasów narastania i opadania udało się uzyskać gładkie przebiegi położenie końcówki od czasu. Dzięki zastosowaniu interpolacji trapezowej ruch manipulatora jest zdecydowanie płynniejszy niż w przypadku interpolacji liniowej.

Wzory na interpolację dla układu są analogiczne do wzorów dla końcówki robota.


**Testy**

Wizualizacja trajektorii w rviz, z pozycji stawów (joint1, joint2, joint3) = (0, 0, 0) do (-0.3, -0.6, -1)

![trajektoria linear zero do rozne](https://user-images.githubusercontent.com/80161486/117284291-f679b280-ae66-11eb-9527-37b13b5fbd75.png)

Przebieg pozycji stawów z (0, 0, 0) do (-0.3, -0.6, -1) z wykorzystaniem interpolacji liniowej

![pozycja linearzerodorozne](https://user-images.githubusercontent.com/80161486/117284288-f5e11c00-ae66-11eb-8ade-1496ca22ec19.png)

Przebieg pozycji stawów z (0, 0, 0) do (-0.3, -0.6, -1) z wykorzystaniem interpolacji trapezowej

![zerodorozne4](https://user-images.githubusercontent.com/80161486/117284277-f2e62b80-ae66-11eb-8c77-bbf2c2290cdd.png)

Przebieg prędkości stawów z wykorzystaniem interpolacji trapezowej z (0, 0, 0) do (-0.3, -0.6, -1)

![trapez predkosci](https://user-images.githubusercontent.com/80161486/117284285-f4afef00-ae66-11eb-92db-f1e693c0194b.png)

Wizualizacja trajektorii w rviz, z pozycji stawów (-0.3, -0.6, -1) do 

![trajektoria lin rozne do zera](https://user-images.githubusercontent.com/80161486/117284292-f7124900-ae66-11eb-8b4c-27aedf80cc39.png)


Przebieg pozycji stawów z (-0.3, -0.6, -1) do (0, 0, 0) z wykorzystaniem interpolacji liniowej

![pozycjalinearroznedozera](https://user-images.githubusercontent.com/80161486/117284290-f5e11c00-ae66-11eb-99a3-7c00b00bd8c1.png)

Przebieg pozycji stawów z (-0.3, -0.6, -1) do (0, 0, 0) z wykorzystaniem interpolacji trapezowej

![roznedozera4](https://user-images.githubusercontent.com/80161486/117284281-f4175880-ae66-11eb-8a88-9f88b1dab576.png)

Przebieg prędkości stawów z wykorzystaniem interpolacji trapezowej z (-0.3, -0.6, -1) do (0, 0, 0)

![trapezpredkoscidodatni](https://user-images.githubusercontent.com/80161486/117284287-f5488580-ae66-11eb-8aa3-2f6f8dc2c435.png)

Dodatkowo: wolniejsze narastanie prędkości (0.3czas całkowity ruchu, w poprzednich jest to 0.2czas całkowity ruchu)

![przbiegstawuT3](https://user-images.githubusercontent.com/80161486/117284283-f4afef00-ae66-11eb-9d29-790e6f04260a.png)

Druga część: układ z interpolacją translacji i obrotu
na poniższych zdjęciach z pozycji (x, y, z, r, p, y) = (0, 0, 0, 0, 0, 0) do (5, 5, 5, 1.57, 1.57, 1.57)

![oint](https://user-images.githubusercontent.com/80161486/117350137-7bd38600-aeac-11eb-8ea4-854d51066e0e.png)

![kwaternion trapez](https://user-images.githubusercontent.com/80161486/117349961-4890f700-aeac-11eb-93f8-1658292bee30.png)

![kwaternion liniowy](https://user-images.githubusercontent.com/80161486/117349966-49c22400-aeac-11eb-97f5-1ecff15691dd.png)

