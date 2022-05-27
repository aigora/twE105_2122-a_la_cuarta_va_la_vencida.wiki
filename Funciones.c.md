En este archivo incluiremos el fichero "funciones.h" para poder usar todas las librerías, variables macro, estructuras y funciones que en ella hay declaradas. 

# Funciones
`void limpiarPantalla()`: función que sirve para, como su nombre bien indica, limpiar el contenido de la consola. 

`void iniciarSDL(App *app)`: función que sirve para crear la ventana del juego. Dentro de ella definimos la posibilidad de importar imágenes en formato png y/o jpg.

`void prepararEscena(App *app)`: función que define el color, en formato RGB, con el que se va a dibujar.

`void presentarEscena(App *app)`: dibuja y actualiza la escena, si corresponde. 

`Vector2D calcularCasillaClick(Vector2D tamano_casilla)`: función que nos permite obtener la casilla en la que hemos hecho click con el ratón. Esto se hace habiendo determinado previamente las coordenadas de la ventana en la que hemos hecho el click, y haciendo la conversión teniendo en cuenta el tamaño de la ventana y de las casillas. 

`_Bool clickCasillaInicial(char tipo1, char tipo2)`: valor booleano (verdadero o falso) que nos indica si el click final e inicial han sido realizados sobre dos casillas del mismo tipo(vacia, con pieza propia o con pieza del rival) o no.

`int clickPieza(char tipo_pieza, int turno)`: función que retorna el tipo de la casilla sobre la que hemos clickado. 

`_Bool clickCasillaLibre(char tipo_pieza)`: función que devuelve "true" si hemos clickado sobre una casilla vacía, y "false" si no. 

`void cambiarTurno(Partida *p)`: función que nos permite realizar el cambio de turno del juego. Si el turno es de las blancas, se cambiará a turno de negras, y viceversa.

`void moverPieza(Pieza *p_inicial, Pieza *p_final)`: función que codifica el movimiento de una pieza de una casilla a otra. Realmente lo que se hace es imprimir la textura en la casilla final y borrarla del inicial. 

`int calcularSentido(int dir, Vector2D desp)`: función que nos dice en que sentido del movimiento.

`int calcularDireccion(Vector2D desp)`: función que nos dice la dirección del movimiento.

`_Bool calcularMovimientoEnL(Vector2D desp)`: función que nos dice si el movimiento es en L o no (para el movimiento del caballo).

`Vector2D calcularDesplazamiento(Vector2D origen, Vector2D destino)`: función que calcular el desplazamiento realizado en función del tamaño de la ventana y las dimensiones de las casillas.

`int calcularMovimientoLegal(Casilla c[][N], Casilla c_origen, Casilla c_destino)`: función que determina si un movimiento intentado es legal o no. Está codificado para todos los tipos de piezas y sus movimientos posibles.

`void jugarTurno(Partida *p, int columna_casilla, int fila_casilla)`: función que realiza la acción correspondiente al turno del jugador, que es mover una pieza. En esta función llamamos a casi todas las funciones explicadas anteriormente. 

`void gestionarClick(Partida *p, int columna, int fila)`: gestiona los estados del juego. Los estados son situaciones del programa en el que nos encontramos y que sirven para establecer una salida y acciones que se realiza en cada instante del programa. 

`void gestionarEntradas(Partida *p)`: función que gestiona las acciones del programa según lo que nosotros le pasemos como entrada. 

`SDL_Texture *cargarTextura(App *app, char *nombre_fichero)`: función que carga una imagen.

`void dibujarTablero(SDL_Renderer *rend, SDL_Texture *textura, Vector2D pos)`: función que dibuja el tablero y ajusta su tamaño para que ocupe toda la ventana.

`void dibujarPiezaEnMovimiento(SDL_Renderer *rend, Casilla c)`: función que dibuja la pieza al hacer el click sobre ella y moverla. 

`void dibujarPieza(SDL_Renderer *rend, Casilla c)`: función que dibuja la pieza, ya sea en movimiento o en estático.

`void dibujarPiezas(SDL_Renderer *rend, Casilla casillas[N])`: función que dibuja todas las piezas en la situación actual de cada una de ellas (en la posición actual en la partida de cada una).

`void dibujar(SDL_Renderer *rend, Tablero tablero)`: función que dibuja el tablero y las piezas en la situación actual. Se llaman dentro de esta función a las funciones que se encargan del dibujo del tablero y del de todas las piezas.

`Vector2D calculoPosicionCasilla(int fila, int columna)`: función que calcula la posición de cada casilla, dada en coordenadas x e y.

`void inicializarTablero(App *app, Tablero *tablero)`: función que coloca las piezas en sus posiciones iniciales en la partida.

`void inicializarPartida(App *app, Partida *p, char nombre_1[], char nombre_2[])`: función que inicia la partida. 

`void humanoVShumano(char nombre_1[], char nombre_2[])`: función esencial que llama a todas las funciones fundamentales para poder llevar a cabo una partida. 





