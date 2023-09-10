Bueno, en primera instancia partimos por la noticia la cual trataba acerca de los robots y su uso cada vez mayor en áreas industriales. Aquí vimos que estos pueden automatizar y minimizar los costos de producción, sin embargo, el dilema ético consta de el reemplazo de personas por máquinas, produciendo desempleo.

Luego de ello procedimos al desafío de la jornada, en este caso lograr que la cámara de los duckiebots reconozca un patito y lo encierre en un rectángulo. Para poder llevar a cabo esto se utilizó procesamiento de imágenes mediante OpenCV, python, entre otros lenguajes y programas. Primero se debía crear una máscara la cual sea capaz de "aislar" al patito del fondo, para ello se debía aplicar un filtro de colores en formato BGR_HSV, una vez aislado el patito, este se encerraba en un rectángulo y por último se publicaba la imagen de entrada junto con el rectángulo resultante, de esta forma se muestra el rectángulo encerrando al patito en la imágen final.

Ya modificando el código, nos dirigimos al cv_template para ver la información acerca de la cámara. En este caso, lo primero que hicimos fue suscribirnos al tópico de /camera/raw y crear un publisher el cual lo llamamos /ojo_Mcqueen, luego de eso procedimos a realizar las demás funciones. En un principio el código no nos arrojaba ningúna imagen de ningún tipo, por lo cual estuvimos entendiendo el template, hasta que vimos que el fallo estaba en la imágen que queriamos publicar, ya que no había nada en este campo. Luego de eso, procedimos a realizar un filtro, lo probamos sin embargo en el publisher de la cámara no se reconocía nada, aquí terminó la clase por lo que no pudimos seguir avanzando.

Por la misma razón, acordamos con mi grupo reunirnos al día siguiente en el fablab para terminar lo que no pudimos realizar. En este caso, ya sabíamos manipular la imagen de salida del publisher, por lo que sólo publicamos la máscara para comprobar si estaba bien, esto en el siguiente código:
'''python
# Publicar imagen final
		msg = bridge.cv2_to_imgmsg(image_out, "bgr8") #imágen de la máscara
		self.pub_img.publish(msg)
'''

Primero nos ocurrió que seguía todo exactamente igual y no entendíamos por qué, luego vimos que Visual Studio nunca guardó los cambios que realizábamos, por lo que tuvimos que reiniciarlo, una vez hecho eso nos mostró en pantalla la máscara. Aquí nos dimos cuenta que nuestro filtro estaba erróneo, y dejaba sólo los verdes, por lo que tuvimos que cambiarlo y finalmente funcionó, ya que la máscara lograba aislar al patito. Seguido de esto, procedimos a configurar el erode y dilate, a los cuales les asignamos 10 iteraciones con un kernel de (3,3) píxeles. Hasta este punto la máscara estaba bien ajustada y hecha, por lo que restaba sólo  programar el rectángulo.

En este caso definimos ciertas coordenadas para trabajar, primero la coordenada "y" estaba invertida, por lo que tuvimos que hacerla negativa, después de ello, nos dimos cuenta que el rectángulo si bien se ponía sobre un pato, este se colocaba en una esquina, por lo que no encerraba al pato cómo se pretendía, para ello tuvimos que sumar y/o restar las coordenadas divididas en dos, con tal de que el rectángulo se centre en el pato, de manera que el código quedó de la siguiente manera:
'''python
if AREA>10: #Filtrar por tamanho de blobs
				x,y,w,h = cv2.boundingRect(cnt)
				cv2.rectangle(image, (x+x/2,-y-y/2), (w,h), (0,0,255), 2)
'''


Finalmente, con todo esto realizado logramos cumplir el desafío con el grupo, quizá podríamos realizar ciertos ajustes a los parámetros para que el reconocimiento de los patos sea aún mejor, pero el programa ya es capaz de aislarlos y encerrarlos en un rectángulo. 


