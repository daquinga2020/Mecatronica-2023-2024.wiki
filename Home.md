Welcome to the Mecatronica-2023-2024 wiki!

Esto es una prueba de mi wiki

## Ejemplo de poner una imagen en la wiki

![](https://github.com/daquinga2020/Mecatronica-2023-2024/blob/main/L2/carretera-de-anochecer-nubes-y-bosque_2560x1440_xtrafondos.com.jpg)

## 18 de septiembre, Robots
En esta clase repasamos qué es un robot. Los **robots** son entidades físicas situadas en un entorno. Podemos definir el **entorno** como el lugar que rodea al robot, y es donde desarrolla sus actividades.
El robot interactúa con el entorno de dos formas diferentes. Por un lado recibe estímulos a través de los sensores, obtiendo información del entorno a través de ellos, por otro lado, el robot emplea actuadores para actuar en el entorno.

![imagen](https://github.com/daquinga2020/Mecatronica-2023-2024/assets/90764494/26e77002-5bf4-44a4-8aa2-094091454467)

En el anterior esquema podemos observar cómo sería nuestro robot. El **procesador** es el que determina la relación que hay entre los estímulos de entrada y las respuestas del robot.

Para la clasificación de los robots se podría separar en dos áreas:
- Robots manipuladores
- Robots de locomoción

En cuanto a los **grados de libertad (GDL)** de un sólido rígido se podría deficinir como el número mínimo de coordenadas independientes que se necesitan para su localización en ese espacio. Sin embargo estos **GDL** se pueden reducir si se añaden **restricciones** o si se trata de un objeto con **simetría de revolución** en el eje z.

## 25 de septiembre, Estructuras mecánicas
En esta clase hablamos sobre los dos tipos de articulaciones:
- Articulaciones de rotación. Imponen una restriccion en los eslabones, y sólo permite que exista un movimiento relativo de rotación entre ellos.
    - Modelo alámbrico. Las articulaciones se reducen a un punto y los eslabones a rectas. En ángulo entre ellos es φ. Esta configuración sólo tiene 1 GDL
    - Articulaciones pasivas. Se necesita un eje que atraviese los dos eslabones por sus extremos de unión. Al eje se le añaden unos topes en los extremos para que no se salga.
- Articulaciones lineales.

## 27 de septiembre, Diseño 2D
Para el diseño 2D utilizamos el programa de dibujo 2D **Inkscape**. Realizamos algunos ejemplos como por ejemplo un corazón y un mosaico con flechas.

![Captura desde 2023-11-15 08-54-40](https://github.com/daquinga2020/Mecatronica-2023-2024/assets/90764494/deeeb4ca-ba8f-403d-9d87-3419b187ff5b)

![mosaico](https://github.com/daquinga2020/Mecatronica-2023-2024/assets/90764494/4d45381f-10a7-4ef4-a65b-9785966a6bbe)

## 4 y 9 de octubre, Diseño 3D
Para el diseño 3D utilizamos el programa de diseño 3D **Libre** y multiplataforma **FreeCAD**. Realizamos algunos ejemplos como los siguientes:
- Anillo de Mickey Mouse
![Captura desde 2023-10-09 09-42-03](https://github.com/daquinga2020/Mecatronica-2023-2024/assets/90764494/bfe8d6d4-6de0-4628-a4f8-9712f67ad61f)

- Pieza plana con dos taladros
![Captura desde 2023-10-09 09-34-57](https://github.com/daquinga2020/Mecatronica-2023-2024/assets/90764494/17353c75-c323-476c-9eab-436c5f608183)

Además realizamos un croquis de un corazón para posteriormente realizar un extrusión del mismo.
![imagen](https://github.com/daquinga2020/Mecatronica-2023-2024/assets/90764494/814a4081-54c7-44fd-90e3-1435e909c6a8)

## 11, 16 y 18 de octubre, Continuación de estructuras mecánicas
En estas clases continuamos viendo más cosas acerca de las estructuras mecánicas como pinzas simples o paralelas, los tipos de ruedas como la estándar, la loca, la omnidireccional..., y cómo es la construcción de los robots diferenciales.

## 23 de octubre, FPGAs libres
Hoy hemos visto el funcionamiento de las FPGAs mediante los test ya integrados en el mismo. Al conectar la FPGA se encienden todos los LEDs y pulsando el pulsador SW1 cambia el modo en el que se encienden los LEDs, y pulsando el pulsador SW2 acelera la animación.

Para terminar de comprobar su funcionamiento hemos utilizado Icestudio con el que hemos cargado un circuito básico para encender un único LED.

