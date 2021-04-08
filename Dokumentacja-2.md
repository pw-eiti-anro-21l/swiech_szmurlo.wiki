# Sprawozdanie z Laboratorium 2
Anatomia Robotów
Piotr Szmurło
Maciej Święch
6.04.2021

Celem zadania 2 było modelowanie i wizualizacja manipulatora.
Wizualizacja manipulatora:

![image](https://user-images.githubusercontent.com/80161486/114034283-54be7000-987e-11eb-916f-966e1c0d16f5.png)

**Działanie programu**
Działanie programu jest zdefiniowane w pliku dh_transformation.py.
Do tego pliku ładujemy dane z tabeli parametrów Denavita Hartenberga, które są zdefiniowane w pliku dh_params.json.
W pliku my_robot.urdf.xml znajduje się opis robota, w postaci gotowej do zamodelowania w programie Rviz. 

**Generowanie pliku urdf**
Zgodnie z poleceniem zadania, robot powinien znajdować się na podstawie, zaś do ostatniego członu powinno być dołączone narzędzie.

Korzystając z biblioteki etree dla języka python, generujemy element drzewa xml dla każdego stawu i każdego łącznika. Na końcu łączymy elementy w jeden i generujemy plik my_robot.urdf.xml. 

**Funkcje programu**

`get_parameters()`
Funkcja pobiera dane o danym członie (stawie, łączniku) z pliku params_server.json. Plik ten jest serwerem parametrów dla członów. Zawiera następujące dane o członach:

**Łączniki:**

- nazwa łącznika
- masa
- parametry inercji
- promień 
- nazwa materiału
- kolor
- parametry kolizji

**Stawy:**

- nazwa stawu
- typ stawu
- dziecko
- rodzic 
- oś obrotu
- parametry ograniczeń

`get_xyz_rpy()`
Funkcja pobiera parametry DH manipulatora, które zdefiniowane są w pliku dh_params.json. Na ich podstawie, korzystając z biblioteki transformations dla języka python wyznaczamy parametry roll, pitch, yaw oraz przesunięcia x, y, z pomiędzy kolejnymi członami.

`create_xml_link()`
Funkcja tworzy element drzewa xml dla łączników. Wywoływana w niej jest funkcja get_parameters() dla konkretnego łącznika. Wartości tych parametrów są następnie zapisywane drzewa xml.

`create_xml_link()`
Funkcja tworzy element drzewa xml dla łączników. Wywoływana w niej jest funkcja get_parameters() dla konkretnego łącznika. Wartości tych parametrów są następnie zapisywane drzewa xml.

`create_xml_joint()`
Funkcja tworzy element drzewa xml dla stawów. Wywoływana w niej jest funkcja get_parameters() dla konkretnego stawu. Wartości tych parametrów są następnie zapisywane drzewa xml.

Graf reprezentujący komunikację między węzłami:
![image](https://user-images.githubusercontent.com/80161486/114061105-57c55a80-9896-11eb-9c59-878f6cb59118.png)

Węzeł joint_state_publisher_gui publikuje wartości translacji poszczególnych stawów na temacie /joint_states. Wartość publikowanych przesunięć można modyfikować w okienku joint_state_publisher.

Węzeł robot_state_publisher_robot publikuje na tematach /tf i /robot description. Subscriberami wiadomości przesyłanych na temacie /robot description są węzły n_rviz2 oraz /joint_state_publisher_gui. Robot_state_publisher_robot zawiera model kinematyczny robota i rozsyła pozycje złącz na temacie /tf do Rviza.


# Uruchomienie wizualizacji:
Stawy ruchome:

`ros2 launch zadanie2 joint_state_publisher.launch.py`

`ros2 launch zadanie2 rviz.launch.py`

Stawy nieruchome:

`ros2 launch zadanie2 rviz_static.launch.py`