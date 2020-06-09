### ¿Qué motores se utilizarán?
Para el movimiento y posicionamiento de la máquina se utilizarán *motores paso a paso*. La particularidad de estos motores es que el control de posición es a lazo abierto, únicamente contando la cantidad de pasos que realiza cada motor se puede conocer el posicionamiento, asumiendo que este conteo de pasos es correcto. Por esto, el control funcionará mientras las velocidades y las fuerzas no sobre pasen las capacidad del motor, porque se corre el riesgo de perder pasos y con esto la ubicación en el plano.

En este caso se eligió el [modelo](https://www.tinycontrols.com/datasheets/T42H47-1684.pdf) _MKP T42H47-1684_. A continuación se mencionan algunas de sus principales características 

> Torque: 4,4 kg/cm  
> Angulo de paso: 1.8°  
> Tipo Bipolar  
> Diámetro del eje: 5 mm  
> Largo del cuerpo: 48 mm  
> Peso del motor: 350 g  



