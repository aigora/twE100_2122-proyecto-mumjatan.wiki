Proyecto Mumjatan

![](https://github.com/aigora/twE100_2122-proyecto-mumjatan/blob/master/logo.png?raw=true)

**1.Presentación del proyecto**

Este proyecto ha sido realizado por 4 estudiantes, consiste en realizar la programación de un código en C para el funcionamiento de un tablero de ajedrez. El programa permite jugar partidas de ajedrez, entre las opciones que presenta destacan: la capacidad de iniciar nuevas partidas, guardar el progreso de partidas anteriores, cargar las partidas guardadas, disputar enfrentamientos contra la AI, y explicar las normas básicas del ajedrez además del funcionamiento el programa. 

**2.Objetivos**

**Primeros objetivos:**

Al comienzo, el objetivo que queríamos alcanzar era que nuestro tablero de ajedrez pudiera tener un menú con el cual poder seleccionar varias opciones de las que estaban ya habilitadas en el programa, además de poder mantener partidas contra la AI, poder guardar partidas, cargar las partidas archivadas , y evitar fallos de interacción entre las fichas al realizar diferentes jugadas.

**Objetivos alcanzados:**

Después de muchos intentos conseguimos solucionar los problemas relacionados a la interacción entre fichas, sus movimientos, y la eliminación de piezas después que otras las quitaran del tablero al llegar a su posición. También pudimos solucionar los problemas relacionados a la AI, el guardado de partidas anteriores y la carga de estas ultimas desde los ficheros en los que estaban almacenadas.


**3.Competencias integradas**

**3.1 Diagrama de flujo**

![](https://github.com/aigora/twE100_2122-proyecto-mumjatan/blob/master/DiagramaFlujoAjedrez.png?raw=true)

**3.2 Código**

El código está escrito en lenguaje C, usando el programa Codeblocks para la realización del proyecto a medida que íbamos incorporando más código en el trabajo con cada aportación. El código del programa se compone de funciones, estructuras, bucles, librerías y ficheros, además del uso de la tabla ASCI. Ahora vamos a proceder a explicar cada parte de forma detallada:

**Librerías**

"functions.h": es una librería creada específicamente para almacenar las funciones relacionadas con el proyecto. En esta librería se pueden encontrar las funciones relacionadas con el movimiento de las piezas, el jaque al rey, el tamaño del tablero, las restricciones de cada pieza, etc.

<stdio.h>: significa "standard input-output header" (cabecera estándar E/S), es el archivo de cabecera que contiene las definiciones de las constantes, las macros, las declaraciones de funciones de la biblioteca estándar del lenguaje de programación C para hacer operaciones, estándar, de entrada y salida, así como la definición de tipos necesarias para dichas operaciones.

<stdlib.h>: significa "standard library", es el archivo de cabecera de la biblioteca estándar de propósito general del lenguaje de programación C. Contiene los prototipos de funciones de C para gestión de memoria dinámica, control de procesos y otras.

<math.h>: está diseñado para realizar operaciones matemáticas básicas.

<time.h>: está relacionado con el formato de hora y fecha, es un archivo de cabecera de la biblioteca estándar del leguaje de programación C que contiene funciones para manipular y formatear la fecha y hora del sistema.

**Funciones**

Dentro de los archivos del proyecto se encuentran los archivos "funciones.h" y "funciones.c", la principal tarea de estos es llevar a cabo todos los procesos del juego, también se encuentra el archivo "tablero.c" que es desde el cual el programa lleva a cabo la ejecución de estas funciones.

-**tablero.c**

Desde este archivo tiene lugar la ejecución del menú principal, donde el usuario interactuará con el programa.
El proceso consiste en un bucle que se repite siempre y cuando no se de la orden de salir desde el menú, si se da la orden de salida el programa se dejará de ejecutar. Al usuario se le pedirá introducir un número y en base a este número se realizarán determinadas acciones.

1-El primer caso es empezar una nueva partida, donde se llama a la función Nuevapartida() y comienza una partida desde cero.

2-El segundo caso es empezar una nueva partida contra la AI, donde se llama a la función NuevaPartidaAI() y comienza un duelo desde cero.

3-El tercer caso es cargar la última partida jugada, donde se llama a la función cargarPartida() que carga la última partida 1 vs 1 guardada. Esta no carga partidas contra la AI.

4-El cuarto caso es cargar el menú de normas, donde se llama a la función menuNormas() la cual carga el menú de normas y se le da a elegir al usuario entre distintos casos.

5-El quinto y último caso es cerrar el programa, donde lo que se hace es salir del bucle y dar un "return 0;".

**-Funciones.c**

Funciones.c consta de diversas funciones con las cuales facilita llevar a cabo todos los procesos del juego.

-_void tableroStart(int *tablero[8][8]_)

Esta función recibe la posición de memoria del tablero e inicializa las posiciones de todas las piezas del tablero, se emplea al inicio de cada nueva partida de cualquier tipo.

-_void tableroShow(int *tablero[8][8], int *turno)_

Mediante esta función se realiza el renderizado del tablero sobre la pantalla, para ello recibe la posición de memoria del tablero y el turno en el que se encuentra. En pantalla se mostrará una lista de comandos, el tablero de juego y el turno en el que se encuentra.

-_void posicion(mCoordenadas *mCoord, int *tablero[8][8], int *turno, int coordenada)_

La función posición recibe una estructura que contiene cuatro coordenadas, la fila inicial, la fila final, la columna inicial y la columna final, recibe el tablero, el turno y la coordenada a introducir, siendo "1"para coordenadas iniciales y "2" para coordenadas finales. Primero se solicitan los datos en función de si pertenecen a "1" o "2" para saber si son finales o iniciales. Para realizar alguna de las acciones de la lista de comandos se debe realizar desde este scanf.

-_void reconocerPieza(int pieza,int turno,int *num,int *piezaI)_

Mediante esta función se determina de que pieza se trata el primer scanf realizado con la función posición, a esta función se le da el numero en ascii de la pieza a la que se referenció con las coordenadas iniciales y el turno para saber si se tratan de las piezas de un jugador u otro, el *num es un valor auxiliar que ayuda a que se repita el bucle de pedir la primera coordenada hasta que la pieza introducida sea válida, tras identificar de que pieza se trata se modifica el "piezaI" que es un identificador de pieza para poder determinar al verificar su movimiento de que ficha se trata y poder comprobar si su movimiento es válido o no. Cada tipo de pieza tiene un identificador (por ejemplo: el peón es piezaI=1).

-_void verificarMovimiento(int *tablero[8][8], int piezaI, int *num2, int *num3, int filaInicial, int filaFinal, int columnaInicial, int columnaFinal, int *turno)_

Con esta función se pueden analizar los movimientos deseados por el jugador con las cuatro coordenadas introducidas previamente, el identificador de pieza y el turno en el que se encuentra. En general si el movimiento al ser analizado es correcto pasará a realizarse la función tableroShow() con los datos actualizados y se cambiará de turno si es un 1 vs 1. Si el movimiento resultase no ser válido simplemente se volvería a pedir los datos desde la primera coordenada y así hasta realizar un movimiento permitido, siempre y cuando haya movimientos disponibles.

-_void cambioTurno(int *turno)_

Su función es simplemente cambiar el valor de turno a su opuesto para intercalar los jugadores.

-_void Nuevapartida()_

Esta son las funciones principales, al crear una nueva partida se llama en primera instancia a tableroStart() y tableroShow() para crear un nuevo tablero sobre el que jugar, a continuación entra en un bucle que se repetirá hasta que el usuario introduzca uno de los comandos especiales para volver al menú principal donde se saldrá de la partida. Dentro de este bucle lo que se realiza es pedir la primero y segunda posición, que con la ayuda de funciones como vereficarMovimiento() se puede ver si es correcto ese movimiento y así usar la función cambioTurno() para pasar al siguiente jugador hasta que se detenga el juego.

_void NuevaPartidaAI()_

Su funcionamiento es muy similar a NuevaPartida() la única diferencia es que no hay un cambio de turno como tal, tras realizar un movimiento válido la AI realiza su movimiento que también debe ser analizado y de esta forma continua la partida hasta acabarla o introducir algún comando.

-_void movimientoAI(int *tablero[8][8])_

De la misma forma que hay una función para reconocer una pieza y verificar su movimiento, usamos esta función que realiza todo a la vez. El movimiento y selección de pieza es aleatorio.

-_void guardarPartida(int *tablero[8][8],int *turno)_

-_void tableroLoad(int *tablero[8][8],int *turno)_

-_void cargarPartida()_

**4.Tutorial**

El ajedrez es un juego mundialmente conocido cuyas reglas no son extremadamente complicadas, por lo que al ser nuestro proyecto una adaptación del juego  original no supone un gran reto aprender a usar el programa. Al iniciar el programa aparece el menú, en el cual podemos elegir varias opciones: 1)Nueva partida, 2)Nueva partida contra la AI, 3)Cargar última partida y 4)Menú de normas. Al presionar la opción numero uno se crea un tablero 8x8 en el que se generan las piezas del jugador 1 en la parte superior del tablero y las piezas del jugador 2 en la parte inferior del tablero. Si pulsamos 2 podremos empezar una nueva partida contra la AI cuyo nivel de dificultad es fácil (realiza movimientos aleatorios sin tener en cuenta las jugadas del rival). Al pulsar 3 podemos cargar una de las partidas jugadas previamente con el fin de retomar las jugadas que no llegaron a finalizarse, estas se encuentran guardadas en un fichero propio. Por último, si decidimos pulsar 4 tendremos acceso al menú de normas, dentro del cual podemos encontrar información acerca del movimiento de las piezas () , las normas básicas del ajedrez, además del funcionamiento del programa.




