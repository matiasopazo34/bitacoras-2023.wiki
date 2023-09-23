Bueno, para empezar discutimos la noticia de la semana la cual se trataba de IA's aplicadas en la guerra, y cómo se están empezando a usar estas en diversos tipos de tecnologías como drones o vehículos autonónomos en el contexto anteriormente mencionado. También analizando sus riesgos y sus consecuencias éticas. 

Posterior a esto, comenzamos la capacitación la cual constaba de visión computacional pero esta vez en 3D, además se propusieron 3 desafíos. El primero era lograr calcular la distancia de un pato a la cámara, luego el segundo constaba de crear diferentes máscaras para diferentes colores usando opencv y por último el tercer objetivo consistía en calibrar la cámara, ya que las que usamos tienen lente ojo de pez, lo que altera la perspectiva de la misma. 

Para lograr el primer objetivo, primero vimos que los rectángulos y máscaras que teniamos configurados empezó a fallar ya que generaba muchos rectángulos y no lograba aislar al pato, por esto la primera parte de la capacitación tuvimos que dedicarnos a corregir esto ya que de lo contrario no era posible realizar lo siguiente. Después de media hora y con ayuda de auxiliares pudimos solucionar este problema logrando "encerrar" a los patos. 

Una vez hecho esto proseguimos con el primer desafío, por esto hicimos uso de el teorema de euclides, en este caso usando el tamaño en píxeles del rectángulo creado, el tamaño de un pato promedio y la distancia focal de la cámara. Para el primer parámetro, lo obteniamos de las variables w y h del rectángulo, en este caso usando h ya que es la altura. Luego, el tamaño del pato se midió con un pide de metro y por último la distancia focal de la cámara la logramos obtener accediendo a la información de esta en el respectivo tópico. Todo esto se visualizó en código de la siguiente manera:
```python
                for cnt in contours:
			AREA = cv2.contourArea(cnt)
			if AREA > self.min_area: #Filtrar por tamano de blobs
				x,y,w,h = cv2.boundingRect(cnt)
				cv2.rectangle(image, (x, y), (x + w, y + h), (0, 0, 255), 2)
                                p = y+h
                                f = 101.85916357881302
                                tr = 3.9 
                                dist_real = (tr*f)/p 
			else: 
				None
``` 
Luego tuvimos que crear distintas máscaras de colores para ir probando y familiarizarnos con filtros de colores, en este caso hicimos máscaras para el rojo y dorado (de los patodólares), para ello al igual que las capacitaciones anteriores primero creamos un filtro, luego la máscara y por último la publicamos en algún tópico, en código, para el color rojo específicamente, se ve algo así:
```python
         # Definir rangos para la mascara del color rojo
                lower_limit_red = np.array([0, 0, 150])
                upper_limit_red = np.array([10, 255, 255])
         #Mascara
                mask_red = cv2.inRange(image_out, lower_limit_red, upper_limit_red)
                image_out_red   = cv2.bitwise_and(image, image, mask=mask_red)

```
Por último, por temas de tiempo no alcanzamos a realizar el último desafío de calibrar la cámara y tampoco pudimos probar bien las máscaras, sólo las pudimos crear, sin embargo avanzamos todo lo demás. Por lo mismo la próxima capacitación probaremos las máscaras y calibraremos nuestra cámara con el fin de mejorar la precisión de calcular la distancia de cierto objeto.

Finalmente en general pudimos lograr casi todo lo que debíamos hacer y avanzamos de buena manera pese a las dificultades que se presentaron, ya estamos más familiarizados con los robots por lo que trabajar ya se hace más cómodo.







