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




