Bueno, para partir vimos la noticia semanal la cual trataba de las IA, el reconocimiento facial y sus diversas aplicaciones de las cuales muchas contienen dilemas éticos, que debatimos entre nosotros.

Luego de eso por primera vez "programamos" nuestro duckiebot para lograr que este se mueva. Por lo mismo, vimos conceptos como los nodos, qué es un publisher y suscriber y cómo operan entre sí para dar lugar a un robot. Durante la capacitación usamos el paquete training_pkg, con el cual mediante un template fuimos dando instrucciones al duckiebot realizando publishers para ciertos suscribers en este caso el mando de xbox y las ruedas del duckiebot respectivamente 

En este punto por ejemplo, para cada botón del mando de xbox existía una variable almacenada en una lista, esta variable cambiaba dependiendo del estado del botón en el mando. De esta manera dabamos lugar a la velocidad del duckiebot tanto lineal cómo angular en base a las variables del mando, en este caso, debíamos realizar ajustes en el código para ajustar dichas velocidades a las características del hardware, a veces distintas, por lo que es necesario ir ajustando todo, por ejemplo, usamos los botones "R2" y "L2" del mando de xbox para las velocidades, esto ya que sus valores oscilan entre -1 y 1 de manera continua, lo que permite que el duckiebot vaya más rápido o más lento dependiendo de cómo lo estime el usuario. Sin embargo, al oscilar entre -1 y 1, la velocidad cambiaría de signo, por lo que para "normalizarlo" era necesario restarle uno y de este manera oscila entre -2 y 0 y así no cambia de signo, permitiendo un sólo sentido, esto lo podemos ver en el siguiente fragmento:
```python
self.twist.v = (avanzar-1)*5*-1 - (retroceder-1)*5*-1
```
Además, de agregar un if para que los botones sólo se activen mientras está el botón A pulsado, lo cual se puede ver aquí:
```python
if a == 1:
            print(freno)
            self.twist.omega = giro*10
            self.twist.v = (avanzar-1)*5*-1 - (retroceder-1)*5*-1
```
Finalmente, luego de configurar los publishers y suscribers, logramos realizar todo lo propuesto con el equipo e incluso más, esto ya que desde la capacitación pasada, debido a los problemas que tuvimos con windows quedamos atrasados con respecto a los demás equipos, sin embargo dicha experiencia nos sirvió para venir mucho más preparados esta vez, logrando realizar todas las cosas que habían quedado pendientes y avanzando en lo propuesto de la clase, a tal punto, que incluso terminamos antes de la hora término, lo cual fue positivo ya que nos dió más tiempo para arreglar cierto tipo de cosas o ver mejorías en nuestro duckiebot. En conclusión esta capacitación fue exitosa, logrando todo aquello que quisimos hacer, y con un mayor dominio acerca de cómo usar ubuntu y ros, lo cual nos permitió ir de una manera mucho más rápida y eficiente en esta ocasión a diferencia de la anterior. 