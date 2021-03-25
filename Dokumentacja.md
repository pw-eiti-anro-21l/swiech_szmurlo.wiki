### Laboratorium z Anatomii Robotów: dokumentacja projektu 1.
Autorzy: Maciej Święch, Piotr Szmurło 21.03.2021

***

**Cel projektu**

Celem projektu było stworzenie programu do sterowania symulatorem żółwia turtlesim. Sterowanie powinno być możliwe przy pomocy klawiszy zdefiniowanych przez użytkownika jako parametry węzła sterującego. 

**Instrukcja włączenia**

Program włączamy jest poprzez polecenie `ros2 launch turtle_control turtle_control_launch.py`

Klawisze używane do sterowania żółwiem można zmienić edytując plik `swiech_szmurlo/turtle_control/config/turtle_key_control_node.yaml`

**Struktura projektu**

Struktura projektu składa się z dwóch węzłów – węzła symulatora żółwia (turtlesim_node) oraz węzła wysyłającego sterowanie dla żółwia  (turtle_control_talker).

Węzły komunikują się na temacie /turtle1/cmd_vel. Węzeł sterujący wysyła wiadomości typy geometry_msgs/Twist, które węzeł żółwia interpretuje jako zmianę wartości zadanej prędkości. Wiadomości na temacie są publikowane co 0.01 sekundy dzięki czemu zmiana sterowania powoduje zmianę ruchu żółwia praktycznie bez opóźnień. Przy mniejszej częstotliwości widać było opóźnienia co skutkowało tym, że zmiana sterowania wpływała na ruch żółwia dopiero po pewnym czasie.

W węźle turtle_control_talker zadeklarowano 4 parametry, którym domyślnie odpowiadają kolejno:
1.	‘up_key’ – ‘w’
2.	‘down_key’ – ‘s’
3.	‘left_key’ – ‘a’
4.	‘right_key’ – ‘d’

Parametry odpowiadają klawiszom, przy pomocy których można sterować ruchem żółwia. Naciśnięcie przycisku skutkuje:
1.	‘w’ – nadaniem żółwiowi prędkości liniowej o wartości 1,5 (jazda do przodu)
2.	‘s’ – nadaniem żółwiowi prędkości liniowej o wartości -1,5 (jazda do tyłu)
3.	‘a’ – nadaniem żółwiowi prędkości kątowej o wartości 1,5 (skręt w lewo)
4.	‘d’ – nadaniem żółwiowi prędkości kątowej o wartości -1,5 (skręt w prawo)

Do wczytywania klawiszy z klawiatury wykorzystaliśmy bibliotekę curses. 
Program można wyłączyć klikając ‘q’. Wówczas zamykany jest program i czyszczony terminal.

Strukturę sterowania można włączyć albo przy pomocy komendy ros2 run (włączamy oddzielnie 2 węzły), lub przy pomocy utworzonego pliku turtle_control_launch.py. Wywołanie tego pliku skutkuje włączeniem obu węzłów.
![](https://imgur.com/7Rj2jYZ)




