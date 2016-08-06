# Configurador de juego


Los juegos deben contar con un objeto que se encarga de inicializar/instanciar el juego, este se le configura un tag en Unity para ser identificado fácilmente `GameConfiguratorTag`, ademas este objeto debe tener un script que implemente la interfaz `GameConfigurationInterface`


## `GameConfigurationInterface`

Esta interfaz define un método que va a recibir los parámetros de configuración de la instancia del juego