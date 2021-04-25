### Laboratorium z Anatomii Robotów: dokumentacja projektu 3.
Autorzy: Maciej Święch, Piotr Szmurło 25.04.2021

***

**Cel projektu**

Celem projektu było stworzenie dwóch węzłów rozwiązujących proste zadanie kinematyki dla naszego manipulatora - jeden z użyciem biblioteki KDL, drugi bez.

Węzeł nonkdl_dkin rozwiązywał PZK korzystając z przekształceń tabeli DH dla kolejnych jointów na macierze transformacji, z których następnie wyznaczane były parametry położenia x, y, z końcówki robota w przestrzeni oraz orientacji wyrażonej za pomocą kwaternionu.

Węzeł kdl_dkin rozwiązywał PZK korzystając z biblioteki KDL ?????

**Instrukcja**
Za pomocą komendy ros2 launch zadanie3 zadanie3.launch.py uruchamiamy węzły robot_state_publisher, rviz2 oraz joint_state_publisher_gui. Następnie za pomocą komendy ros2 launch zadanie3 fk.launch.py uruchamiamy węzły nonkdl_dkin oraz kdl_dkin, rozwiązujące proste zadanie kinematyki. Położeniem końcówki robota możemy sterować za pomocą suwaków w GUI węzła joint state publisher.

**Struktura projektu**

![image](https://user-images.githubusercontent.com/80161486/116008715-32667980-a616-11eb-80d5-4eafa8c34b38.png)

**Działanie programu**



**Wizualizacja**

![image](https://user-images.githubusercontent.com/80161486/116009126-0fd56000-a618-11eb-9038-5ab1cdfb3c9c.png)
