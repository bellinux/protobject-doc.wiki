## Escenario
En este taller (basado en los prototipos [semáforo simple](https://github.com/bellinux/protobject-doc/wiki/Prototipo-Semaforo-Simple), [semáforo con parpadeo](https://github.com/bellinux/protobject-doc/wiki/Prototipo-Semaforo-Parpadeo), y [semáforo peatonal](https://github.com/bellinux/protobject-doc/wiki/Prototipo-Semaforo-Peatonal)) vamos a crear varios tipos de semáforos.

## Materiales necesarios
1. Calle de papel
2. Auto
3. Personaje que cruza la calle
4. Dos smartphones

## Conceptos ensenados
* Algoritmo
* Ciclos
* Condicional IF simple

## Semáforo simple
### Contexto
Se crea un semáforo que muestra la secuencia de colores: rojo - (espera) - verde.

![image](https://user-images.githubusercontent.com/4281991/202767853-d82381cd-b64d-432f-a726-fd25cc3d54e3.png)

### Funcionamiento
En este caso vamos a usar un smartphone como **lampara colorada** para reproducir el semáforo: 

![lampara-col](https://user-images.githubusercontent.com/4281991/202726651-665cec7d-64dd-4ce0-84ec-c9b8f0b20975.png)

Video: https://youtu.be/ia04uMihL54
[<img src="https://user-images.githubusercontent.com/4281991/202774038-d8ded6d4-186d-4556-b8a5-7741023e5acc.png" width="400"/>](https://youtu.be/ia04uMihL54)
[![image](https://user-images.githubusercontent.com/4281991/202774038-d8ded6d4-186d-4556-b8a5-7741023e5acc.png)](https://youtu.be/ia04uMihL54)


### Algoritmo
Un algoritmo es una secuencia de pasos ordenados para lograr un objetivo.

![image](https://user-images.githubusercontent.com/4281991/202769772-45c53678-1523-44aa-8cf2-cdf3d043e1fe.png)

Este algoritmo tiene 3 pasos que se ejecutan en orden, desde arriba hacia abajo. 
Cuando se completa un paso el programa avanzará al siguiente.

Los pasos son:
1. La lámpara se prende con un color rojo;
2. Espera 3 segundos;
3. La lámpara se prende con un color verde;

¿No hay más instrucciones? El programa **termina**.


## Semáforo con parpadeo en ciclo
### Contexto
Se crea un semáforo que muestra la secuencia: rojo, verde, verde parpadeando 8 veces. Ver video: https://youtu.be/zRCnc3yjcR8

![image](https://user-images.githubusercontent.com/4281991/202770995-aede02d5-2e3c-45bf-8ef7-66dad57b59f6.png)

### Ciclo simple

<img src="https://user-images.githubusercontent.com/4281991/202771420-928d5d46-3d8a-428b-ad17-215836d45f01.png" width="400"/>


El bloque **repeat _x_ times** repite las instrucciones dentro de él tantas veces como se indique.


### Un ciclo especial
¿Y si queremos que todo el ciclo del semáforo se repita hasta el infinito?

Creamos un semáforo donde se repite, hasta el infinito, la secuencia: rojo, verde, verde parpadeando 8 veces. Ver video: https://youtu.be/gsCF0cTziXU

![image](https://user-images.githubusercontent.com/4281991/202772028-e92aedc9-d5e7-4f36-840f-22d7901e710d.png)

El **main loop** repite las instrucciones dentro de él de forma infinita.

![image](https://user-images.githubusercontent.com/4281991/202772327-929d79bc-e860-4ebe-aa1d-1a63a4686c05.png)

## Semáforo peatonal
### Contexto
Hay una calle por la que pasan muchos autos y poca gente. Así que se decide crear un semáforo que:
* es siempre verde para los auto y rojo para las personas;
* si una persona quiere pasar, puede pulsar un botón para reservar el semáforo y así invertir el semáforo por algunos segundos y poder pasar.

### Funcionamiento

Se usan dos smartphone, uno como **semáforo peatonal** (lampara coloreada) con **botón touch** y otro como **semáforo para los autos** (otra lampara coloreada): 

![lampara-col](https://user-images.githubusercontent.com/4281991/202726651-665cec7d-64dd-4ce0-84ec-c9b8f0b20975.png)
![touch](https://user-images.githubusercontent.com/4281991/202727655-c025bc86-7378-4fba-abda-b60af06f9407.png)

Video: https://youtu.be/EYFBdTiFTyM
[![image](https://user-images.githubusercontent.com/4281991/202775284-e6f423a5-8077-4467-a35e-8ba3c5976f0e.png)](https://youtu.be/EYFBdTiFTyM)


### Condicional IF simple

![image](https://user-images.githubusercontent.com/4281991/202773210-8671de31-ed1c-4b61-ae66-c7d937fc2d37.png)

El programa **se repite al infinito** poniendo el color del semáforo del auto en verde y el del peatón en rojo.

El bloque **if (touched) do** verifica la condición: _¿el botón està siendo presionado?_

Si es así, **se invierten los semáforos** y **espera 4 segundos** para que el peatón pueda pasar.

El programa se repite hasta que no se interrumpe manualmente.



