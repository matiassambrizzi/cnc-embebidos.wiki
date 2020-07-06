Funcionamiento del Programa
===========================

Tareas que se deben realziar
----------------------------

La idea es tener dos estructuras
1. Contiene el estado actual de la máquina, como sus cofiguraciónes y posición
1. Contiene el estado futuro o el que se procesó en la lectura de la linea de código G recibida

1. Leer Linea del puerto Serie
2. Procesar la linea
    - Codigo G?
    - Comentario?
    - Vacía?
3. Si es código G, parear la linea y ejecutarla
    - `parsearLinea(const char *linea);`
    - me fijo que letra entro y actualizo la estrctura del estado futuro

Movimientos
-----------

Interpolación Lineal
--------------------

Para la interpolación lineal se necesita la siguiente información

- Punto Inicial 
- Punto Final
- Velocidad a la cual nose queremos mover, i.e, `v`
- Duración de cada paso, i.e, `delta_t`

Lo primero que hay que calcular son la cantidad de iteraciones que hay que realizar para moverse de un punto *A* a otro punto *B* a velocidad *v* sabiendo que la duración de cada paso en `delta_t`. Está cuenta hay que realizarla para el eje que más pasos tiene que dar.

```C
movimiento = max(B - A) //Me quedo con el máximo de los tres ejes
iteraciones = movimiento / (v*delta_t)
```

Luego tengo que calcular cuanto me tengo que mover por cada interación para cada eje

```C
dX = movimiento / iteraciones
dY = ...
dZ = ...
```
Después habrá que realizar el incremento de paso `posX = posX + deltaPaso`, y rotar a cada motor la cantidad de pasos correspondiente.

OBS: Ir actualizando el valor actual y el interpolado.
Encontre data en [esta página](https://www.marginallyclever.com/2013/08/how-to-build-an-2-axis-arduino-cnc-gcode-interpreter/) y en este [video](https://www.youtube.com/watch?v=BBanpDUTklk)

Movimiento rápido
-----------------

TODO

Movimiento Circular
-------------------

TODO

