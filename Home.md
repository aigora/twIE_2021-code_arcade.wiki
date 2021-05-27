Bienvenidos a la wiki de Code Arcade!
El objetivo principal del trabajo era crear un programa que divierta al usuario con algunos juegos clásicos del arcade.

Los juegos que iba a incluir el programa eran el pong, el ahorcado, el snake, el tres en ralla, hundir la flota y el buscaminas. Al final hemos decidido cambiar hundir la flota y el buscaminas por el piedra, papel o tijera.

El programa es muy sencillo de usar, al principio te muestra un menú como el que vemos a continuación:
![](https://github.com/aigora/twIE_2021-code_arcade/blob/master/imagenes/menu.png)

Al pulsar el número del juego al que deseas jugar, el programa te pregunta si quieres jugar, leer la instrucciones o salir al menú principal. Antes de comenzar un juego **se recomienda leer las instrucciones** para saber cómo se juega. A continuación se muestra un ejemplo de lo que te pide el programa al seleccionar un juego:
![](https://github.com/aigora/twIE_2021-code_arcade/blob/master/imagenes/menu1.png)



***Funciones principales***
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