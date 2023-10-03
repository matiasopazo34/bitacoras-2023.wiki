Bueno, primero vimos la noticia la cual trataba acerca de la regulación de robots usados cómo armas, esto ya que existen diversos vacíos legales en torno a esto por lo cual en USA en ciertos estados se planea regularlo. Aquí surgen dilemas éticos tal cómo que tan válido es que lo robots sirvan de armas o desde que grado un robot podría convertirse en un arma.

Luego de esto, continuamos con la capacitación la cual seguía la linea de la capacitación anterior con el tema de visión computacional 3D. En esta ocasión cómo desafío teníamos que lograr que el robot fuera capaz de detenerse por sí solo cuando viera un patito en el camino. Para lograr esto era necesario calcular la distancia del robot al pato, en dónde para cierto valor el robot tenga que detenerse, por lo mismo, desde el nodo de la cámara se debía de publicar en un tópico la distancia, para luego en el nodo de joy_controller suscribiéndonos al nodo anteriormente mencionado modificar la velocidad del robot para ciertas distancias.

Por lo anterior primero creamos todos los publisher necesarios, en este caso el que nos importa sería el de la distancia, el cual en código se ve así:
```python
                self.pub_dist = rospy.Publisher("/duckiebot/camera_note/image/distancia", Point, queue_size = 1)
		self.pub_image_out = rospy.Publisher("/duckiebot/camera_note/image/image_out", Image, queue_size = 1)
		self.my_point = Point()
```

Luego en base a la capacitación anterior se obtenía la distancia a la cual se encuentra un pato de la cámara, bajo esto se debía publicar dicha distancia en el tópico anteriormente mencionado, quedando de esta forma:
```python
                                x,y,w,h = cv2.boundingRect(cnt)
				cv2.rectangle(image_out_yellow, (x, y), (x + w, y + h), (0, 0, 255), 2)
                                p = h
                                f = 101.85916357881302
                                tr = 3.9 
                                dist_real = (tr*f)/p 
                                self.my_point.x = 0
                                self.my_point.y = 0
                                self.my_point.z = dist_real
                                self.pub_dist.publish(self.my_point)
```

En este momento, el código estaba bastante desordenado y al parecer se nos borraron algunas lineas de código por error, por esto los nodos y tópicos en un principio no estaban funcionando, entonces tuvimos que invertir tiempo solucionando esto lo cual nos retrasó en tiempo, luego de realizar los respectivos cambios y ajustes pudimos solucionar esto, sin embargo nos retrasó mucho.

Para este punto verificamos que todos los nodos, publisher y suscriber estuvieran funcionando, asegurándonos que el robot reconozca a los patos y calcule bien la distancia. 

Por último nos aseguramos que la distancia se publicara bien utilizando echo, lo cual fue así. Una vez hecho esto debíamos modificar el joy_controller, en este caso primero surgía un problema ya que debíamos suscribirnos al tópico del mando de xbox y además al de distancia, sin embargo ambos debían publicarse en un mismo call back, esto suponía un problema ya que no se pueden suscribir dos tópicos para un mismo callback, por esto tuvimos que aplicar otros paquetes y funciones, en este caso el paquete message_filters, de esta forma podemos tratar a los suscriber cómo variable dónde ambos se juntan en una sola y así tener un sólo callback, en código quedó de la siguiente forma:

```python
import message_filters
from sensor_msgs.msg import Point, Joy
```

```python
# dentro de la función init #
        mando = message_filters.Subscriber('/duckiebot/joy', Joy)
	distancia = message_filters.Subscriber('/duckiebot/camera_note/image/distancia', Point)
	ts = message_filters.TimeSynchronizer([mando, distancia], 10)
	ts.registerCallback(callback)
	rospy.spin()
```
Finalmente nos aseguramos de que pudieramos manipular la variable distancia dentro de joy_challenge lo cual pudimos lograr. Por último, no alcanzamos a realizar la última parte la cual era modificar la velocidad de acuerdo al valor de la distancia obtenida, sin embargo dejamos todo funcionando y lo más ordenado posible con tal de que en las capacitaciones futuras seamos más eficaces en tiempo y alcanzemos a terminar lo pendiente de esta capacitación. En este caso solamente nos faltó modificar la velocidad de acuerdo a la distancia publicada lo cual es un tanto más simple de realizar a diferencia de las demás tareas que tuvimos que hacer. En conclusión se nos presentaron problemas, los cuales si bien pudimos solucionar nos reatrasó en tiempo, por lo que dejamos todo el código bastante ordenado con tal de que no vuelva a ocurrir esto y para la próxima capacitación alcanzar a hacer todo, felizmente solo quedaba la parte más simple de la capacitación anterior y no perdemos mucho tiempo para la otra capacitación.
