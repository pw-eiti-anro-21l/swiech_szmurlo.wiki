### Laboratorium z Anatomii Robotów: dokumentacja projektu 4.
Autorzy: Maciej Święch, Piotr Szmurło 06.05.2021

***

**Cel projektu**

Celem projektu była interpolacja ruchu robota na podstawie zadanych położeń stawów (część 1) oraz na podstawie zadanej pozycji w przestrzeni kartezjańskiej (część 2).

**Instrukcja**

**Struktura projektu**


**Działanie programu**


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


