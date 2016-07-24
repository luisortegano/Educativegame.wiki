# Menu de seleccion de Usuario

El menu de seleccion de usuario consiste de un carousel de imagenes correspondientes a los alumnos y al hacerles click entonces se selecciona el alumno para mostrar sus datos

# Botones para datos

Debajo de la lista de alumnos se encuentran tres botones que manejan el area inferior izquierda donde se muestran ciertos elementos

## 1. Jugador
Muestra los datos del jugador y es posible editar sus propiedades


## 2. Reporte
Los reportes son objetos pre-definidos que van a hacer consultas sobre una combinación de datos específicos almacenados en la base de datos del juego

Los reportes heredaran de <CLASE> los elementos mínimos que debe poseer:
* Nombre del reporte
* Descripción 

Y en ellos se debe incluir los atributos y procedimientos específicos para el manejo de las opciones del reporte que se usaran en las opciones.

### Implementación
Existirá una tabla que almacene los reportes y a través de ella se hará la carga de los prefabricados de unity que mantiene el comportamiento de los reportes en el modulo de estadísticas

La tabla de llamara `Reports` y tendrá los siguientes elemento
* `id`
* `name`
* `description`
* `prefab_name` (El nombre del prefabricado que representa el reporte para poder instanciarlo a través de los `Resources`)

## 3. Opciones

Las opciones se encuentran definidas en el mismo Prefab que define el Reporte del lado de Unity


