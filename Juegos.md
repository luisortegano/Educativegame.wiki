los juegos representaran las distintas habilidades que el niño va a adquirir y poseerá niveles de juegos para esta habilidad que consisten en distintas configuraciones del mismo juego para que así adquiera mas destreza con la habilidad

tiene un nivel por encima de abstracción que son las categorías. distintos juegos pueden pertenecer a la misma categoría, quiere decir que van enfocados a un nivel de conocimiento general

un juego no es completado hasta que sus niveles no han sido completados


# Niveles

los niveles van a almacenar de alguna manera los valores de configuración. Aun no esta definido como vendrán, y como varían dependiendo del juego. podría ser usar xmls y alguna clase padre que se encargue de leer los xml y guardarlos en diccionarios, que cada juego sepa que debe leer y los solicita del diccionario

## Juegos desplegados

Son los juegos que se le muestran al usuario, las condiciones son:
-que sea un juego por defecto`game`
-que el usuario haya completado el nivel del juego indicado en la tabla 
-que este registrado en la tabla de juegos pasados


# Dependencia de juegos

La dependencia de juegos se representa en una tabla () en la cual se define que juego depende de cual y por lo tanto solo se deben mostrar los juegos por defecto y los que hayan sido habilitados tras ganar los juegos que depende

`CREATE TABLE `game_dependation` (
	`code`	INTEGER PRIMARY KEY AUTOINCREMENT,
	`id_game`	INTEGER NOT NULL,
	`id_dependent_game`	INTEGER NOT NULL
);`

`id_game` es el identificador del juego predecesor e `id_dependent_game` es el juego dependiente, el que se habilitara de superar el `id_game`

# Carga de Juegos
Los juegos van a disponer de una pila en la cual podran guardar sus configuraciones deseadas para que sean adquiridas por el juego cuando sea cargado. Esta pila va a aceptar cargar los valores de un xml que presente el formato Propiedad > Valor