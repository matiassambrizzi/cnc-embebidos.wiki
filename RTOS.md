## Tiene sentido utilizar un sistema operativo de tiempo real

- Cual?

### [FreeRTOS]

Es un kernel o scheduler de tiempo real, arriba del cual aplicaciones embebidas se pueden construir. Permite que las aplicaciones se organicen como una colección de threads o hilos o procesos independientes. El kernel decide que thread se debe ejecutar examinando la prioridad asignada a cada uno por el que armó la aplicación. En FreeRTOS cada thread que se ejecuta se lama _task_ o tarea. 

#### Que ventajas da utilizar un kernel ?


1. El kernel es resopnsable de los tiempos de ejecucion y provee un API de tiempo relacionado a la aplicación
1. Las tareas son modulos independientes, cada una tiene que tener un proposito definido
1. Cada modulo o tarea se podrá testear de forma independiente
1. Es más eficiente, no hay necesidad de utilizar polling o ocupar la cpu sin sentido. Se usa la interrupción del timer y se switchea de tarea
1. Idle time


[FreeRTOS]: https://freertos.org/wp-content/uploads/2018/07/161204_Mastering_the_FreeRTOS_Real_Time_Kernel-A_Hands-On_Tutorial_Guide.pdf