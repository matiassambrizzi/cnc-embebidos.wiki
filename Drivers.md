Drivers de los motores paso a paso
==================================

Para el control de los motores se eligió el driver [DRV8825](http://www.ti.com/lit/ds/symlink/drv8825.pdf). Este driver es uno tipo _Chopper drive circuit_, tiene la particularidad de controlar la corriente de los motores utilizando una señal PWM de tensión.  Este tiene posibilidad de microstepping. Los puente H que lo integran están hecho con transistores N-MOS, maneja hasta 2.5A con disipador. Los pines de _modo_ te permiten ajustar la resolución de paso, puede ser desde full-step hasta 1/32 micro-step. Tiene una función de sleep para bajo consumo. 

![Modulo](https://github.com/matiassambrizzi/cnc-embebidos/blob/master/Doc/Img/drv8825_dirver.jpeg)

El modulo cuenta con los pines de _step_ y _dir_, que se encargan de los pasos y la dirección de giro respectivamente. En principio, la idea es utilizar el PWM de la _EDU-CIAA_ para comandar los pasos de los motores y contarlos en alguna interrupción. 

Configuración de corriente
--------------------------
De la [hoja de datos]((http://www.ti.com/lit/ds/symlink/drv8825.pdf)) se obtuvo la fórmula para limitar la corriente de los motores siempre y cuando se trabaja en full-step, si el modo se cambia entonces esta ecuación no será válida.  

> `I = Vref / (5*Rsense)`  

En este caso se está trabajando con el siguiente [módulo](https://reprapworld.com/datasheets/datasheet%20drv8825.pdf) que integra al driver DRV8825. Este viene con una resistencia de sensado de 0.1 Ohms, y Vref ajustable. En general se trabajara con corrientes que ronden los 2 Amps, se fijata Vref en la práctica con el cuidado de no sobrepasar esta corriente. 

Timing del step pin
-------------------

A continuación se muestra una imagen de la frecuencia máxima del *step pin* sacado de la datasheet del driver

![Modulo](https://github.com/matiassambrizzi/cnc-embebidos/blob/master/Doc/Img/timingDiagramDriver.png)



Otras configuraciónes
---------------------
- Decays modes, modos de descarga de los inductores:
   - Slow decay: LOW LOGIC
   - Fast Decay: HIGH LOGIC
   - Mixed Mode: PIN OPEN
- Full step: Se Los 3 pin de modo a 0v
