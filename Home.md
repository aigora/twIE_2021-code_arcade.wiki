Bienvenidos a la wiki de Code Arcade!
El objetivo principal del trabajo era crear un programa que divierta al usuario con algunos juegos clásicos del arcade.

Los juegos que iba a incluir el programa eran el pong, el ahorcado, el snake, el tres en ralla, hundir la flota y el buscaminas. Al final hemos decidido cambiar hundir la flota y el buscaminas por el piedra, papel o tijera.

El programa es muy sencillo de usar, al principio te muestra un menú como el que vemos a continuación:
![](https://github.com/aigora/twIE_2021-code_arcade/blob/master/imagenes/menu.png)

Al pulsar el número del juego al que deseas jugar, el programa te pregunta si quieres jugar, leer la instrucciones o salir al menú principal. Antes de comenzar un juego **se recomienda leer las instrucciones** para saber cómo se juega. A continuación se muestra un ejemplo de lo que te pide el programa al seleccionar un juego:
![](https://github.com/aigora/twIE_2021-code_arcade/blob/master/imagenes/menu1.png)



***Funciones principales***

1. Pong:
```
void borde(char pantalla[V][H])
{
	int i, j;
	for(i=0;i<V;i++)
	{
		for(j=0;j<H;j++)
		{
			if(i==0||i==V-1)
			pantalla[i][j]='-';
			else if (j==0||j==H-1)
			pantalla[i][j]='|';
			else
			pantalla[i][j]=' ';
		
		}
	}
}
```
Esta función rellena una matriz que dibuja los bordes del juego.
```
void raquetaj(char pantalla[V][H], int inicioj, int finj)
{
	int i, j;
	for(i=inicioj;i<finj;i++)
	{
		for(j=1;j<=2;j++)
		{
			pantalla[i][j]='+'; //rellena la matriz con +
		}
	}
}

void raquetaia(char pantalla[V][H], int inicioia, int finia)
{
	int i, j;
	for(i=inicioia;i<=finia;i++)
	{
		for(j= H-3;j<=H-2;j++)
		{
			pantalla[i][j]='+'; //rellena la matriz con +
		}
	}
}

void pelota(char pantalla[V][H], int X, int Y)
{
	pantalla[Y][X]='O';
}
```
Estas tres funciones son idénticas y lo que hace es rellenar la matriz con la raqueta del jugador, la raqueta de la ia y la pelota.
```
void gameloopP(char pantalla[V][H], int X, int Y, int inicioj, int finj, int inicioia, int finia, int moverX, int moverY, int moveria)
{
	int gol;
	gol= 0;
	do
	{
		dibujar(pantalla);//dibuja en pantalla
		inputP(pantalla,&X,&Y,&inicioj,&finj,&inicioia,&finia,&moverX,&moverY,&moveria,&gol);//verificacion y modificacion de posiciones
		actualizarP(pantalla,X,Y,inicioj,finj,inicioia,finia);//actualiza la pantalla
	}while (gol==0);
}
```
Esta función es una de las más importantes ya que es un bucle que va a ir dibujando, cambiando los datos y actualizandolos.
```
void inputP(char pantalla[V][H], int *X, int *Y, int *inicioj, int *finj, int *inicioia, int *finia, int *moverX, int *moverY, int *moveria,int*gol)
{
	int i;
	char tecla;
	if(*Y==1 || *Y==V-2)//comprueba si la pelota choca arriba o abajo
	{
		*moverY *= -1;//cambia la direccion vertical
	}
	if(*X== 1 || *X== H-2)//comprueba si choca a los lados y no habia raqueta
	{
		*gol = 1;//modifica gol para salir del programa
	}
	if(*X==4)//comprueba que la pelota choca con la raqueta del jugador
	{
		for(i=(*inicioj);i<=(*finj);i++)
		{
			if(i==(*Y))
			{
				*moverX *= -1;//cambia la direccion horizontal de la pelota
			}
		}
	}
	if(*X == H-5)//comprueba que la pelota choca con la raqueta de la ia
	{
		for(i=(*inicioia);i<=(*finia);i++)
		{
			if(i==(*Y))
			{
				*moverX *= -1;//cambia la direccion horizontal de la pelota
			}
		}
	}
	if(*inicioia == 1 || *finia == V-1)
	{
		*moveria *= -1;
	}
	if(*gol==0)
	{
		*X += (*moverX);
		*Y += (*moverY);
		
		*inicioia += (*moveria);
		*finia +=(*moveria);
		
		if(kbhit()==1)
		{
			tecla=getch();//igual scanf pero sin pulsar intro
			if(tecla=='w')
			{
				if(*inicioj != 1)
				{
					*inicioj -= 1;
					*finj -= 1;
				}
			}
		}
		if(tecla =='x')
		{
			if(*finj !=V-2)
			{
				*inicioj += 1;
				*finj += 1;
			}
		}
	}
}
```
Esta función se encarga de comprobar y y cambiar las direcciones de todo. En todo momento comprueba si la pelota choca con los bordes o con las raquetas y cambia la dirección de la pelota según con que hayan chocado.
```
void actualizarP(char pantalla[V][H], int X, int Y, int inicioj, int finj, int inicioia, int finia)
{
	borde(pantalla);
	raquetaj(pantalla, inicioj,finj);
	raquetaia(pantalla, inicioia,finia);
	pelota(pantalla, X, Y);
}
```
Esta función actualiza la matriz borrandola para escribir de nuevo en ella

Las funciones utilizadas para el snake son similares a estas, ya que están basadas en las funciones del pong.

2. Tres en raya:

```
void print(char tablero[3][3])
{
    printf("\n");
    int y;
    int x;
    printf("| ");
    for (x = 0; x < 3; x++)
    {
        printf("|%d", x + 1);
    }
    printf("|\n");
    for (y = 0; y < 3; y++)
    {
        printf("|%d", y + 1);
        for (x = 0; x < 3; x++)
        {
            printf("|%c", tablero[y][x]);
        }
        printf("|\n");
    }
}
```
Esta función imprime en pantalla el tablero para el tres en raya, indicando las posiciones en coordenadas de x e y indicadas del 1 al 3.

```
void jugar(int y, int x, char pieza, char tablero[3][3])
{
    if (y < 0 || y >= 3)
    {
        printf("Casilla erronea, pierdes tu turno.");
        return;
    }

    if (x < 0 || x >= 3)
    {
        printf("Casilla erronea, pierdes tu turno");
        return;
    }
    if (!empty(y, x, tablero))
    {
        printf("Casilla ocupada, pierdes tu turno.");
        return;
    }
    tablero[y][x] = pieza;
}
```
Esta función recoge las coordenadas x e y introducidas por el usuario y pone la ficha en el tablero, si la casilla no es valida o ya esta
ocupada pasara al siguiente jugador sin dejarte oportunidad de elegir otra casilla por lo que hay que estar atento a los valores introducidos.

```
int verificarVictoria(char jugador, char tablero[3][3])
{
    int y;
    for (y = 0; y < 3; y++)
    {
        int x;
        for (x = 0; x < 3; x++)
        {
            if (
                up(x, y, jugador, tablero) >= verificar_ganador ||
                right(x, y, jugador, tablero) >= verificar_ganador ||
                upRight(x, y, jugador, tablero) >= verificar_ganador ||
                downRight(x, y, jugador, tablero) >= verificar_ganador)
            {
                return 1;
            }
        }
    }
    return 0;
}
```
Esta función verifica si existen tres fichas sobre el tablero que sean del mismo tipo y si están alienadas en cualquiera de las direcciones correspondientes devuelve un ganador. Para hacer esto llamamos a las 4 funciones de conteo.
```
int tie(char origMesa[3][3])
{
    int y;
    for (y = 0; y < 3; y++)
    {
        int x;
        for (x = 0; x < 3; x++)
        {
            if (origMesa[y][x] == ' ')
            {
                return 0;
            }
        }
    }
    return 1;
}
```
Esta función analiza si se han llenado todos los huecos del tablero y todavía no hay tres fichas alineadas (función previa) devuelve que el 
juego ha acabado en empate.
```
int contar(char jugador, char coipaMesa[3][3])
{
    int cont_tot = 0;
    int x, y;
    for (y = 0; y < 3; y++)
    {
        for (x = 0; x < 3; x++)
        {
            int cont_temp;
            cont_temp = up(x, y, jugador, coipaMesa);
            if (cont_temp > cont_tot)
            {
                cont_tot = cont_temp;
            }
            cont_temp = upRight(x, y, jugador, coipaMesa);
            if (cont_temp > cont_tot)
            {
                cont_tot = cont_temp;
            }

            cont_temp = right(x, y, jugador, coipaMesa);
            if (cont_temp > cont_tot)
            {
                cont_tot = cont_temp;
            }

            cont_temp = downRight(x, y, jugador, coipaMesa);
            if (cont_temp > cont_tot)
            {
                cont_tot = cont_temp;
            }
        }
    }
    return cont_tot;
}
```
Esta función cuenta y dice la mayor puntuación sin saber que casilla específicamente sera la mejor opción. Se complementa con la siguiente funcion.
```
void puntos_coordenadas(char jugador, char origMesa[3][3], int *yFin, int *xFin, int *conteo)
{

    char coipaMesa[3][3];
    int y, x;
    int cont_tot = 0,
        xcont_tot = -1,
        ycont_tot = -1;
    for (y = 0; y < 3; y++)
    {
        for (x = 0; x < 3; x++)
        {
            duplicarMatriz(origMesa, coipaMesa);
            if (!empty(y, x, coipaMesa))
            {
                continue;
            }
            // Colocamos y contamos el puntaje
            jugar(y, x, jugador, coipaMesa);
            int cont_temp = contar(jugador, coipaMesa);
            if (cont_temp > cont_tot)
            {
                cont_tot = cont_temp;
                ycont_tot = y;
                xcont_tot = x;
            }
        }
    }
    *conteo = cont_tot;
    *xFin = xcont_tot;
    *yFin = ycont_tot;
}
```
Esta función sí dice en qué coordenadas específicas obtendrá el mejor resultado el jugador si pone su pieza ahí.
```
void IA_coordenadas(char jugador, char tablero[3][3], int *yFin, int *xFin)
{
  
    int y, x, cont_Jug, cont_riv;
    char oponente = rival(jugador);
    ganar_coordenadas(jugador, tablero, &y, &x);
    if (y != -1 && x != -1)
    {
        imprimir_texto("Voy a ganar", jugador);
        *yFin = y;
        *xFin = x;
        return;
    }
    ganar_coordenadas(oponente, tablero, &y, &x);
    if (y != -1 && x != -1)
    {
        imprimir_texto("Impido que gane mi rival", jugador);
        *yFin = y;
        *xFin = x;
        return;
    }
    puntos_coordenadas(jugador, tablero, &y, &x, &cont_Jug);
    puntos_coordenadas(oponente, tablero, &y, &x, &cont_riv);
    if (cont_riv > cont_Jug)
    {
        imprimir_texto("Busco mi victoria", jugador);
        *yFin = y;
        *xFin = x;
        return;
    }
    else
    {
        imprimir_texto("Busco mi victoria", jugador);
        *yFin = y;
        *xFin = x;
        return;
    }
 if (empty(0, 0, tablero))
     {
         imprimir_texto("Me pongo arriba a la izquierda", jugador);
         *yFin = 0;
         *xFin = 0;
         return;
     }
     // 5
     imprimir_texto("Coordenadas al azar", jugador);
     random_coordenadas(jugador, tablero, yFin, xFin);
}
```
Esta función es lo que hace que, cuando juegas contra el programa, este sepa donde poner la ficha con el objetivo de ganar, o por lo menos de evitar que gane su oponente en lugar de que coloque fichas al azar sin ninguna estrategia, aunque esto ultimo lo hará si no tiene posibilidades de ganar o de evitar que gane su oponente.

**Ficheros**
Los ficheros que hemos usado han sido muy básicos y son todos de tipo .txt y cada uno contiene las instrucciones de cada juego.

**Estructuras**
Hemos usado tres estructuras, una llamada snake, otra comida y otra instr.
La estructura de snake contiene las posiciones del cuerpo, los movimientos del cuerpo y la imágen que queremos darle.
La estructura comida contiene las posiciones en la que sale la comida.
La estructura instr contiene una cadena de caracteres para luego crear un vector de estructuras, leer y mostrar los datos de los ficheros.

**Resultados**
Los resultados han sido los esperados salvo en algunas excepciones. Hemos cambiado y eliminado algún juego de los que estaban propuestos inicialmente. 
En cuanto al snake, nos ha costado mucho desarrollarlo y no hemos conseguido que funcione al 100%. Hemos dedicado mucho tiempo a estudiar el código e intentar resolver el problema pero no hemos sido capaces de encontrar el error, no sabemos si se debe a un problema de código o si se puede deber a algún bug del programa. También hay algún error en los bucles _do-while_ dentro de cada opción porque al pulsar para ver las instrucciones, el programa sale solo y no debería ser así, ya que en otra versión anterior al añadir los ficheros, si funcionaba y se volvía a repetir.