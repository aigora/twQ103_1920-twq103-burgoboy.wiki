# _**BURGOBOY-WIKI**_

![](https://github.com/aigora/twQ103_1920-twq103-burgoboy/blob/master/logo.png)

### _¿QUÉ ES BURGOBOY DE CHINTENDO ZII?_

***
CHINTENDO ZII es lo último en tecnología de entretenimiento. Esta nueva consola virtual original de BURGOBOY nos devuelve los juegos clásicos de recreativas con nada menos que tres juegos que harán emocionar a los más nostálgicos amantes de los videojuegos. 


Su nuevo sistema de optimización del rendimiento y la jugabilidad junto a la magia de los mejores juegos clásicos remasterizados harán que desees tener una de estas maravillas en tu colección. 


### _¿POR QUÉ DESCARGAR BURGOBOY?_

***
¿Por qué necesitas a CHINTENDO ZII en tu vida? Esta nueva consola virtual revoluciona la forma de jugar a videojuegos convencional, ya que puedes llevarte nuestra consola a donde quieras debido a que está programada de forma que cualquier persona pueda usarla en cualquier plataforma, ya sea en tu ordenador o smartphone.


Revive esos maravillosos momentos de tu infancia junto a tu familia y déjate llevar por la diversión de una selección de los mejores juegos como el TIC TAC TOE, hecha por nuestros nuestros mayores expertos en el mundo de los videojuegos.



### _DIAGRAMA DE FLUJO DE LOS PROCESOS REALIZADOS POR EL PROGRAMA_


***
![](https://github.com/aigora/twQ103_1920-twq103-burgoboy/blob/master/Untitled%20Document%20(4).png)

### _FUNCIONAMIENTO DEL PROGRAMA_

***
![](https://github.com/aigora/twQ103_1920-twq103-burgoboy/blob/master/1.jpeg)

Al iniciar el programa, se nos presenta un panel introductorio realizado con una función de tipo void. Después, el programa pide que se introduzcan los nombres de los usuarios que van a jugar en las partidas mediante una estructura de nombre NUser, en la que se incluyen dos variables tipo char para el jugador 1 y el jugador 2. Estos nombres de usuarios serán guardados en un fichero de datos llamado partidas.txt, el cual abrimos en modo read al inicio del programa y que usamos en modo write cuando escojamos la opción 4 de salir y guardar datos.

![](https://github.com/aigora/twQ103_1920-twq103-burgoboy/blob/master/2.jpeg)

Tras haber pedido los nombres a los usuarios, aparece el menú del programa. Éste incluye un sistema switch-case en el que podemos observar que hay 4 casos distintos, 3 juegos y una opción de guardar y salir. Dicho menú del programa está incluido dentro de un bucle do-while para que, al terminar cada partida, se vuelva al menú principal sin tener que salir y volver a reiniciar el programa.

![](https://github.com/aigora/twQ103_1920-twq103-burgoboy/blob/master/3.jpeg)

Veamos el siguiente caso para el juego del TIC-TAC-TOE (tres en raya). Al escoger el juego, observamos que hay dos opciones, una versión multijugador que involucrará a ambos jugadores y una versión contra la CPU. Tanto el TIC-TAC-TOE como el PIEDRA-PAPEL-TIJERA poseen cada una dos funciones dedicadas respectivamente a abrir el juego en modo multijugador o en modo solitario contra la CPU. Tras abrirlo, se ejecutará la función correspondiente al modo del juego. La función del modo multijugador tiene los mismos elementos tanto para el jugador 1 como para el jugador 2, mientras que la función del modo CPU está realizada específicamente con dos elementos imprescindibles: la librería time.h y el comando srand(time(NULL)), el cual hace que los movimientos que haga la CPU sean aleatorios.

![](https://github.com/aigora/twQ103_1920-twq103-burgoboy/blob/master/4.jpeg)

El juego en sí está hecho partiendo de la base de que hay un tablero realizado con una matriz 3x3 al cual se le pasan los datos que recoge el teclado sobre los movimientos que haga el usuario. Para ello, se han creado también funciones específicas que indican los 8 posibles casos de hacer 3 en raya en el juego (realizado mediante bucles if que van recorriendo las posiciones de la matriz tablero y recogen los casos en los que hay 3 en raya). También hay funciones creadas para determinar si una ficha ya ha sido colocada en un lugar determinado para que el usuario pueda colocar correctamente la ficha (realizado con comparaciones de las posiciones de la matriz dentro de un bucle if). Tras realizar dichas comprobaciones en los distintos casos de victoria, si el juego detecta que se cumple en alguno de los casos, emitirá un mensaje de victoria o derrota asociado a la estructura con el nombre del usuario/s que hayan jugado la partida.

![](https://github.com/aigora/twQ103_1920-twq103-burgoboy/blob/master/5.jpeg)

Ahora vayamos al siguiente caso, el PIEDRA-PAPEL TIJERA. Al igual que en el juego anterior, presenta la doble opción multijugador o CPU, es decir, tendrá dos funciones distintas para cada modo de juego.También posee el comando srand(time(NULL)), el cual está destinado en este caso a hacer que la CPU escoja una opción determinada de las 3 que hay (piedra, papel o tijeras).

![](https://github.com/aigora/twQ103_1920-twq103-burgoboy/blob/master/6.jpeg)

En esencia, el juego consta de una serie de comparativas if-elseif-else que determinan los posibles casos de victoria o derrota dependiendo de lo que haya escogido el usuario/s y la CPU. También consta de un marcador que, tras reconocer un caso de victoria por parte de un jugador, incrementará su valor mediante un ++ y mostrando su valor actual por pantalla. Debido a que el juego se hace demasiado corto, se ha incluido un bucle do-while que pregunta al usuario si desea realizar otra partida. Cuando se reconoce un caso, el programa devuelve un valor entero que está asociado a victoria/empate/derrota respectivamente y, tras esto, se muestra por pantalla un mensaje de victoria/empate/derrota asociado, al igual que antes, a la estructura del nombre de el usuario/s que haya jugado la partida

![](https://github.com/aigora/twQ103_1920-twq103-burgoboy/blob/master/7.jpeg)

Ahora vayamos al último juego, ADIVINAR UN NÚMERO. En comparación a los dos anteriores, este juego sólo posee un modo de juego usuario Vs CPU, ya que sería demasiado complejo hacer una versión multijugador de este juego (además de que la probabilidad de acertar un número del 1 al 100 entre ambos usuarios disminuiría de manera considerable).

![](https://github.com/aigora/twQ103_1920-twq103-burgoboy/blob/master/8.jpeg)

Puede que el juego parezca muy difícil de realizar, pero en realidad son solamente 25 líneas de código. El juego se basa en que la CPU adivina un número del 1 al 100 que ha pensado el usuario. Para ello, el programa imprime por pantalla listas de números aleatorias que van del 1 al 100 (pone números distintos cada tanda) y, mientras el usuario va descartando listas de números, el programa va guardando en la memoria las listas en las que se incluye dicho número. Finalmente, tras observar los datos que ha guardado en la memoria, el programa observa cuál es el número estimado y lo imprime por pantalla.

![](https://github.com/aigora/twQ103_1920-twq103-burgoboy/blob/master/9.jpeg)

Por último, vamos a hablar de la última opción del menú, SALIR Y GUARDAR. 
Después de haber jugado a uno o varios juegos, el usuario tiene la opción de salir del programa y guardar los nombres que ha usado durante sus partidas. Para ello, al principio del todo (en las primeras líneas del int main) se llama a un puntero de tipo fichero de datos de la forma FILE *archivo. Después, se coloca en modo read el fichero nuevo que se va a generar para que se puedan leer los datos en él. Si no hubiera datos (o, en su defecto, no los reconociera), el programa vuelve al inicio, tal y como muestra el diagrama de flujo. Cuando reconoce los datos en modo read (y tras cerrar el archivo), se pasa un fscanf de las estructura con los nombres de los usuarios que se han pedido anteriormente. Después, en la opción salir, se vuelve a abrir el archivo. Sin embargo, esta vez se abre en modo write para que podamos escribir/sobreescribir los datos con los nombres de los usuarios que han jugado. Finalmente, tras escribir en el fichero de datos, se cierra éste para evitar posibles errores y pérdidas de datos.

***
