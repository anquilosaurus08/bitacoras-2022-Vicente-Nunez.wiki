El desafío de la capacitación 6 fue crear un script que detuviera el duckiebot cuando hay un pato cerca.
Para completar esta tarea, primero tuvimos que completar el detector de distancias que dejamos pendiente la semana pasada.

Para este fin, le pedimos a un auxiliar que nos ayudara a calibrar el rectificado de la cámara. El proceso fue muy similar al que hicimos por cuenta propia la semana pasada, sin embargo, esta vez el resultado fue una imagen rectificada.
Una vez rectificamos la cámara, usamos las fórmulas del ppt de la capacitación 5 para obtener la distancia entre la cámara y los objetos encerrados en cajas azules. Luego, publicamos esta distancia en un tópico llamado 'dist'. Estos comandos se pueden ver entre las lineas 64 a 71 del archivo ['Capacitación 6_Cam.py'](https://github.com/anquilosaurus08/bitacoras-2022-Vicente-Nunez/blob/main/Capacitacion%206_Cam.py#L64).

Luego, modificamos el archivo ['Capacitación 2.py'](https://github.com/anquilosaurus08/bitacoras-2022-Vicente-Nunez/blob/main/Capacitación%202.py) para que publicara en el tópico 'possible_cmd' en vez de en 'car_cmd'. Estos cambios no se ven reflejados en el archivo que está en GitHub.

Finalmente, creamos el archivo ['Capacitacion 6_Controller.py'](https://github.com/anquilosaurus08/bitacoras-2022-Vicente-Nunez/blob/main/Capacitacion%206_Controller.py), que está suscrito a los tópicos 'dist' y 'possible_cmd'. 
Primero, revisa el tópico 'Dist' para ver si hay un patito a una distancia menor a algún número. De haberlo, la variable Pato será True, de lo contrario, será False.
Luego, si la variable Pato es False, los datos de 'possible_cmd serán publicados a 'car_cmd' sin ninguna modificación. Pero si Pato es True, entonces el script dejará los valores de velocidad lineal en cero (Si es que estos son positivos) antes de publicarlos a 'car_cmd'.
Con esto, fuimos capaces de crear un script que no permite que el duckiebot avance hacia delante cuando tiene un duckiebot en frente, más si es capaz de retroceder en tal caso para rodear al patito.