El desafío de la capacitación 4 fue procesar la información de la cámara del duckiebot, de forma que la imagen mostrada solo incluyera las cosas de color amarillo.

Primero, usamos el archivo 'template.py' como base para crear un script que se suscribe al tópico de la cámara del duckiebot y publica la imagen al tópico POV. En primera instancia, hicimos correr este script sin que procesara la imagen de ninguna manera, sólo para saber si el programa funcionaba correctamente. 
Una vez corroboramos que el programa funcionaba como se esperaba, introdujimos pasos intermedios al algoritmo para procesar la imagen.
El primero de estos pasos intermedios pasaba la imagen del espacio RBG al espacio HSV a través del comando 'cv2.COLOR_RBG2HSV'.
El siguiente paso intermedio creaba una máscara, 'cv2.inRange()'usando el comando  que filtraba los colores en la imagen entre dos rangos de Hue, Saturation y Value (Por eso pasamos la imagen al espacio HSV), de modo que la imagen final solo muestra los colores dentro del filtro. Estos limites debían ser arrays de numpy en donde la primera coordenada es el Hue, la segunda la Saturation y el tercero el Value. Estas 3 variables se tuvieron que ajustar extensivamente para lograr filtrar solo los colores amarillos.
El tercer paso intermedio aplicaba la máscara a la imagen original, usando el comando 'cv2.bitwise_and()'.
El último paso intermedio pasaba la imagen enmascarada del espacio HSV de vuelta al espacio RBG, usando esta vez el comando 'cv2.COLOR_HSV2RBG'.
El resultado final fue un script que nos permitía mostrar lo que veía la cámara del duckiebot, pero solo las cosa que eran amarillas, como los patos.

