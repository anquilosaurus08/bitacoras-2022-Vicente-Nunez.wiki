El desafío de la capacitación 7 fue implementar un sistema de detección de patos basado en machine learning.

Para lograrlo usamos como base el archivo ['Capacitación 4.py'](https://github.com/anquilosaurus08/bitacoras-2022-Vicente-Nunez/blob/main/Capacitación%204.py), eliminando todas las líneas que se usaban para crear la máscara.
Luego, creamos una variable interna 'self.detector = cv2.CascadeClassifier()' que usaba el archivo 'cascade3_LBP.xml' entregado por el cuerpo docente.
Después usamos el comando 'cv2.cvtColor' para pasar la imagen entrante desde BGR a MONO (Blanco y Negro), con lo que pudimos crear 'dets = self.detector.detectMultiScale()'.
Finalmente, usamos la recurrencia entre las líneas 33 y 36 del archivo ['Capacitación 7.py'](https://github.com/anquilosaurus08/bitacoras-2022-Vicente-Nunez/blob/main/Capacitacion%207.py) para crear los rectangulos alrededor de los patitos.

Sin embargo, cuando lanzamos el script, nos lanzó un error que decía que la imagen estaba vacía. Luego de recibir ayuda del cuerpo docente, se llegó a la conclusión de que el problema era el archivo 'cascade3_LBP.xml'. 
El cuerpo docente entregó un nuevo archivo que debería funcionar, sin embargo, se probará en la clase del 11 de Octubre.