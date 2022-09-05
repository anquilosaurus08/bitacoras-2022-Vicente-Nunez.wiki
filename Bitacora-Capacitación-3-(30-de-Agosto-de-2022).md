Mapeamos los input del mando de xbox

El desafío de la capacitación 3 fue hacer que el duckiebot se pudiera controlar con el mando.

Para lograrlo, modificamos el archivo de la clase anterior, [Capacitación 2.py](https://github.com/anquilosaurus08/bitacoras-2022-Vicente-Nunez/blob/main/Capacitación%202.py), agregando una función publisher al programa. Tuvimos que importar nuevos tipos de mensaje, cuyos nombres pudimos encontrar en el ppt de la capacitación.

Una vez estuvo listo el programa, conectamos el duckiebot por wifi y lo empezamos a conducir por las calles de Duckietown. Al hacerlo, nos dimos cuenta que los valores de velocidad lineal y angular eran demasiados bajos, por lo que añadimos algunos factores de escaladdo al programa para ampliar ambas cantidades. 
