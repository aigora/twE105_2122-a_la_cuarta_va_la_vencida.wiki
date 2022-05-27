El archivo funciones.h es el de encabezado y sirve para almacenar las declaraciones de las funciones que se van a usar en el programa, así como las estructuras que también serán usadas. 

Al principio del archivo tenemos la inclusión de varias librerias estándar. También se ha incluido la posibilidad de elegir si incluir la librería **windows.h**, dependiendo de si el cliente está ejecutando el programa desde un ordenador con sistema operativo Windows o no. Aparte, están definidas algunas variables macro que serán usadas en las funciones. 

# Estructuras
## Vector2D
Es una estructura que nos servirá para establecer las coordenadas de las piezas, o ver las casillas que se ha movido una pieza. 

## Movimiento
Estructura que contiene información acerca del movimiento que puede realizar una pieza.

## Pieza
Estructura que guarda información sobre una pieza de cualquier tipo. Como podemos ver, tenemos una variable SDL_Texture que servirá para imprimir en pantalla la imagen asignada a la pieza. 

## Casilla
Estructura que sirve como cuerpo para cada casilla del tablero. Tiene una variable de tipo Vector2D que servirá para guardar las coordenadas de la casiila, y una variable de tipo Pieza que servirá para asignarle a una casilla una pieza, si tocara.

## Jugador
Estructura que almacena información sobre los jugadores de la partida. 

## Tablero
Estructura que sirve para codificar el tablero sobre el que se va a jugar. Tiene una posición en el plano de la ventana emergente, una textura (imagen), un número de casillas determinado, que tendrán un tamaño asignado. 

## App
Estructura que sirve para guardar la información de la ventana creada.

## Partida
Estructura que sirve para almacenar la información de la partida a medida que se va avanzando en el juego. 

# Funciones
Tendremos solamente la declaración de la función humanoVShumano, ya que dicha función llamará a todas (o las que llama, llaman a las demás) las demás que se codifican en el archivo "funciones.c"

