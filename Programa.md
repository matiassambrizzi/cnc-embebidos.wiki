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

Se calculará la variación en posición para cada eje como
```
Dx = Xf - Xi;
Dy = Yf - Yi;
Dz = Zf - Zi;
```
Luego se obtiene el máximo delta o pasos `step = max(Dx, Dy, Dz);` y se calculan los incrementos para todos los ejes utilizando esta máximo delta como `Xinc = Dx / step`
```
for(i < step) {
    Xmove(xinc);
    Ymove(yinc);
    Zmove(zinc);
    delay(Velocidad);
}
```
El problema de utilizar este algoritmo es que se trabaja con tipos de datos `float`. Una alternativa a este algoritmo es utilizar el algoritmo de *Bresenham*. Este algoritmo se lo puede pensar como que siempre se incremente el eje X en un paso y nos fijamos si tenemos o no que incrementar Y, hay que encontrar una métrica para tomar la decisión de aumentar Y o no hacerlo.

[VER1](https://www.geeksforgeeks.org/bresenhams-algorithm-for-3-d-line-drawing/)
[VER2](https://www.youtube.com/watch?v=RGB-wlatStc&t=2259s)
[VER3](https://www.getsetcg.com/2018/10/bresenham-line-drawing-derivation.html)

OBS: Ir actualizando el valor actual y el interpolado.
Encontre data en [esta página](https://www.marginallyclever.com/2013/08/how-to-build-an-2-axis-arduino-cnc-gcode-interpreter/) y en este [video](https://www.youtube.com/watch?v=BBanpDUTklk)

Movimiento rápido
-----------------

TODO

Movimiento Circular
-------------------

TODO

