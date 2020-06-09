## Máquina de control numérico por computadora
En este proyecto se construirá una máquina de control numérico por computadora con conexión inalámbrica. EL sistema estará basado en el proyecto [CIAA](http://www.proyecto-ciaa.com.ar/), de este se utilizará la placa de desarrollo [EDU-CIAA](https://github.com/ciaa/firmware_v3/blob/master/documentation/CIAA_Boards/NXP_LPC4337/EDU-CIAA-NXP/EDU-CIAA-NXP%20Informaci%C3%B3n%20general.pdf) que integra un microcontrolador de 32 bits [LPC4337] de NXP. Para la conexión inalámbrica se utilizará el [ESP8622](https://www.espressif.com/sites/default/files/documentation/0a-esp8266ex_datasheet_en.pdf) por su bajo costo y la gran cantidad de tutoriales y librerías que se pueden encontrar en internet. A continuación se muestra un diagrama en bloques general del proyecto.

![Diagrama en bloques ](https://github.com/matiassambrizzi/cnc-embebidos/blob/master/Doc/Img/dbloques.png "Diagrama en bloques")
> EL diagrama se realizó en [Inkscape](https://inkscape.org/)

En la imagen se pueden observar los 3 motores paso a paso, uno por cada eje de movimiento, con sus respectivos drivers, los sensores de fin de carrera para los motores y el módulo WiFi. 

### Propósito del proyecto
Con este proyecto se quiere comprender el funcionamiento básico de una máquina de control numérico por computadora. Por eso, se construirá una y se implementará el software de control. Luego se intentará escalar el diseño a una impresora 3D.

### Firmware
En el proyecto se trabajará con el framework [firmware-v3](https://github.com/ciaa/firmware_v3), que contiene varias librerías que facilitan la programación de la _EDU-CIAA_.

