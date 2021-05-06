### Laboratorium z Anatomii Robotów: dokumentacja projektu 3.
Autorzy: Maciej Święch, Piotr Szmurło 25.04.2021

***

**Cel projektu**

Celem projektu było stworzenie dwóch węzłów rozwiązujących proste zadanie kinematyki dla naszego manipulatora - jeden z użyciem biblioteki KDL, drugi bez.

**Instrukcja**
Za pomocą komendy` ros2 launch zadanie3 zadanie3.launch.py` uruchamiamy węzły robot_state_publisher, rviz2 oraz joint_state_publisher_gui. Następnie za pomocą komendy `ros2 launch zadanie3 fk.launch.py` uruchamiamy węzły nonkdl_dkin oraz kdl_dkin, rozwiązujące proste zadanie kinematyki. Położeniem końcówki robota możemy sterować za pomocą suwaków w GUI węzła joint state publisher.

**Struktura projektu**

![image](https://user-images.githubusercontent.com/80161486/116008715-32667980-a616-11eb-80d5-4eafa8c34b38.png)

**Działanie programu**

Węzeł nonkdl_dkin:

Węzeł ten subskrybuje wiadomości wysyłane na temacie /joint_states przez węzeł joint_state_publisher_gui. Po otrzymaniu wiadomości na tym temacie wywoływana jest funkcja listener callback. Wewnątrz tej funkcji zawarta jest logika wyznaczająca nowe położenia końcówki robota. Po otrzymaniu wiadomości wyznaczana jest pozycja końcówki robota na podstawie tabeli DH i przesunięć stawów zadanych przez joint_state_publisher.  Na podstawie tych danych wyznaczamy macierz transformacji pomiędzy bazą a końcówką manipulatora, po czym przy użyciu funkcji z biblioteki mathutils wyznaczamy parametry położenia x, y, z oraz orientację wyrażoną za pomocą kwaternionu. Nowa pozycja jest następnie publikowana na temacie /nonkdl_fk i subskrybowana przez węzeł rviz-a.

Węzeł kdl_dkin:

Węzeł rozwiązywał PZK korzystając z biblioteki KDL. Węzeł przy uruchomieniu tworzy obiekt Chain odpowiadający parametrom DH z pliku DH_params.json, a następnie przy każdym odebraniu wiadomości z tematu /joint_states rozwiązuje PZK i wyznacza układ (frame) związany z końcówką, który jest publikowany na temacie /kdl_fk i subskrybowana przez węzeł rviz-a.



**Wizualizacja**

![image](https://user-images.githubusercontent.com/80161486/116009126-0fd56000-a618-11eb-9038-5ab1cdfb3c9c.png)

Na powyższym rysunku widać, że pozycje końcówki robota wyznaczone przez węzły kdl_dkin i nonkdl_dkin pokrywają się z położeniem końcówki oryginalnego modelu robota. Zgodna jest także orientacja wszystkich układów.
W celu rozróżnienia poszczególnych układów nadaliśmy różne grubości i długości wektorom osi układów. Wektory o największych średnicach odpowiadają układowi wyznaczonemu przez węzeł nonkdl_dkin, wektory o mniejszych średnicach odpowiadają układowi wyznaczonemu przez węzeł kdl_dkin, zaś wektory o najmniejszych średnicach odpowiadają układowi związanemu z oryginalnym modelem robota.

Przebiegi wartości współrzędnych końcówki uzyskanych za pomocą obu metod przy zmianie położenia stawów:

![przebieg xyz](https://user-images.githubusercontent.com/80161486/117336679-c51bd980-ae9c-11eb-97f2-24f39c77068d.png)

Na powyższym wykresie wyraźnie widać, iż obie metody prowadzą do tych samych współrzędnych końcówki.

Przebieg zmiany położenia stawów:

![joint_States](https://user-images.githubusercontent.com/80161486/117336940-1035ec80-ae9d-11eb-98e2-5e13a4bd8f95.png)


