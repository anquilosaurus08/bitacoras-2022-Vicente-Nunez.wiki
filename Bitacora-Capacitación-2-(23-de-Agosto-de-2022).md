El desafío de la capacitación 2 consistió en procesar la información proveniente del mando del duckiebot, haciendo un mapeo de un joystick a distintos intervalos, además de hacer que cese todo movimiento cuando se presione el botón 'B'.

Primero, conectamos el duckiebot al PC. El proceso fue bastante directo, no necesitamos ayuda de los auxiliares para realizarlo. Para lo que sí necesitamos ayuda fue para navegar dentro del duckiebot, tanto para saber que comandos usar como para saber que hacían dichos comandos. Eventualmente, logramos mostrar en pantalla la información del joystick. 

Luego, modificamos el archivo 'template.py' que estaba dentro del duckiebot, usando el ejemplo 'Subscripcion' que estaba en el Power de la capacitación. Dado que no entendíamos mucho que hacían los comandos, hicimos una copia casi textual del ejemplo, cambiando solo los nombres de variables pertinentes. Esto no funcionó, por lo que un auxiliar nos ayudó a como estructurar las funciones, y nos recomendó crear una función que fuera capaz de mapear desde el intervalo [-1,1] a cualquier otro intervalo sabiendo sólo su máximo y mínimo. Esta es la función 'mapeo' que del archivo ['Capacitación 2.py'](https://github.com/anquilosaurus08/bitacoras-2022-Vicente-Nunez/blob/main/Capacitación%202.py).
Una vez tuvimos estructurada la función y definida la función mapeo, solo tuvimos que pasar la información de 2 ejes del joystick por la función mapeo con distintos valores de maximo y mínimo, y modificar la función 'callback' para que printeara el resultado.

Para lograr que al apretar el botón 'B' cesara todo movimiento, simplemente tuvimos que añadir un condicional en la función 'callback' para que reemplazara los valores de los ejes con ceros cuando se presiona el botón 'B'.


