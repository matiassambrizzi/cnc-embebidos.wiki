Código G
========
Generalidades del Código G
--------------------------
El código G le indica a la máquina que tipo de acción deberá tomar. Como por ejemplo:

- Movimiento rápido
- Movimiento en linea recta o arco
- Cambiar el sistema de coordenadas
- Que *offset* utilizar

Lista de códigos Aceptados por la máquina

| Código | Información               |
| ------ | ------------------------- |
| G00    | Movimiento Rápido         |
| G01    | Interpolación Lineal[1]   | 
| G02    | Interpolación Circular[2] | 
| G03    | Interpolación Circular[3] | 
| G21    | Coordenadas en Milímetros |
| G28    | Posición HOME             |
| G90    | Coordenadas Absoluto      |
| G91    | Coordenadas Relativas     |
| X###   | Movimiento en X           |
| Y###   | Movimiento en Z           |
| Z###   | Movimiento en Z           |
| F###   | Velocidad de Avence ###%  |


---
OBS:
1. Se le indica el punto de inicio y fin y el controlador realiza una interpolación lineal del movimiento.
2. Interpolación circular en sentido horario
3. Interpolación circular en sentido anti-horario

Ejemplos de Códigos
-------------------

Para visualizar como es un archivo real de código G, se generó un modelo en FreeCad y se exporto el modelo como .stl. Luego, se utilzó el programa cura para generar el archivo de código G

```
G0 F3600 X68.623 Y66.849 Z0.3
;TYPE:SKIRT
G1 F1500 E0
G1 F1800 X69.222 Y66.334 E0.03941
G1 X69.87 Y65.883 E0.0788
G1 X70.561 Y65.499 E0.11824
G1 X71.286 Y65.187 E0.15762
G1 X72.039 Y64.95 E0.197
G1 X72.813 Y64.791 E0.23642
G1 X73.598 Y64.71 E0.27579
G1 X126 Y64.7 E2.89014
G1 X126.789 Y64.74 E2.92955
G1 X127.569 Y64.859 E2.96892
G1 X128.334 Y65.057 E3.00834
G1 X129.074 Y65.331 E3.04771
G1 X129.783 Y65.679 E3.08711
G1 X130.454 Y66.097 E3.12655
G1 X131.078 Y66.58 E3.16592
G1 X131.651 Y67.123 E3.20531
```

El código de arriba es un ejemplo de código G generado por el programa Cura. Se pueden identificat los comandos G01 para movimiento linea, G00 para mvoimientop rápido y se especificó una velocidad

```
G0 FVelocidad Xxxx Yxxx Zxxx
G1 FVelocidad Xxxx Yxxx Zxxx
G1 Xxx Yxx Zxx
```
La velocidad se configura una vez. Las lineas están separadas por espacios. la velocidad se puede especificar en cualquier momento de la linea. Por lo visto los códigos pueden estar separados por espacios o no, es decir que tengo que leer el comando hasta la siguiente letra o hasta el `\n`.

[Mas Ejemplos](https://wiki.shapeoko.com/index.php/G-Code)
