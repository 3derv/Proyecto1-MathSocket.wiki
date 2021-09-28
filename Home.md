Bienvenidos a mi proyecto MAthSocket

Profesor:  Dr. Antonio González Torres

Curso: Algoritmos y estructuras de datos I

Estudiante
Eder Vega Suazo 
2021067844

II Semestre 2021

# Descripción del problema:
## Se debe programar en java el juego Math Socket, el cual es un juego de dos jugadores, estos jugarán por turnos, tendrán ventanas distintas para jugar y estas se comunicarán a través de sockets, el juego debe contar con una pantalla de inicio donde se deberá introducir el nombre, luego el tablero de la pantalla de juego tendrá una dimensión previamente definida, el tablero puede tener tres tipos de casillas: Trampa, túnel y reto, estos se deben generar de manera aleatoria con una proporción de mínimo el 50% de las casillas de reto, estas generan un reto al rival, las casillas de trampa y túnel desplazarán el jugador en el tablero un máximo de 3 casillas según corresponda, la pantalla de juego debe incluir un botón para “lanzar” el dado, y una entrada de texto donde introducir la respuesta de los retos ,el juego acabará cuando alguno de los jugadores llegue al final de tablero.

# Descripción de estructuras de dato utilizadas
## Jugador []
### En la clase juego se crea una lista de tipo Jugador donde se almacenan los jugadores que van a jugar la partida, a través de esta se permite saber el nombre de cada jugador, en qué turno y qué tipo de turno se encuentra cada jugador y pasar el turno.
## ListaDoblementeEnlazada
### Se crea una lista doblemente enlazada desde la clase juego, esta hace uso de la clase nodo para agregar nodos y la clase casilla para construir el tipo de casilla que habrá en dicho nodo, la razón de que la lista sea doblemente enlazada es porque en el juego, la posición de los jugadores puede tanto avanzar como retroceder, entonces se ocupa saber la posición tanto de la cabeza como de la cola, al construir la lista se almacenará en ella el tipo de casilla, y la información de la fila y columna donde se verá el nodo en el gridpane de la pantalla de juego.
## Int [] lista
### En la clase de ListaDoblementeEnlazada, se encuentra la función tirar Dado, que se encarga de avanzar por la lista la cantidad de veces que haya caído el dado, y depende de la casilla en a que caiga el jugador, moverlo en función de haber caído ya sea en una casilla de trampa o túnel, luego de esto devuelve una lista de enteros con el tipo de casilla y el desplazamiento del jugador.
## ClientHandler
Es una lista de los clientes conectados al servidor, este la pasa a ClientHandler, el cual cada vez que recibe un objeto Juego se encargará de enviarlo a todos los clientes.
## Char [] listaCaracteres
Lista creada con los caracteres del txtRespuesta en la función validar número, se recorren estos para verificar que sea un numero válido, de no ser así salta una alerta notificándolo.

# Descripción de algoritmos desarrollados

