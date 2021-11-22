# Proyecto Final
## Juego usando LCD 16x2
 
## Descripción
Se diseñará un juego en el que a través de un potenciómetro se controla la posición de un objeto. El usuario lo puede mover entre las dos l´ıneas y el objetivo será interactuar con el escenario propuesto. A continuación se presentan algunos ejemplos:
 
Las condiciones del juego son las siguientes: 
* El juego se mantendrá en función por 1 minuto y 30 segundos
* Por cada segundo que transcurra del juego, el usuario gana 1 punto. 
* En caso de caer en un obstáculo sele resta 1 punto, por cada 15 segundos de juego, el movimiento del escenario incrementa su velocidad. 
* El factor multiplicativo con el que la velocidad del escenario se mueve, se muestra en la tabla 1 y es con respecto a la condicional incial en el juego:
> 
***
![image](https://user-images.githubusercontent.com/88679162/142470676-df6d118c-18c8-4cd8-9613-d3bd0ba21154.png)
> 
***

De igual forma, el factor multiplicativo de velocidad se usa para definir los puntos al jugador. Por ejemplo, para el tiempo de juego entre 15 y 29 segundos, los puntos al jugador por cada segundo son +2 y al caer en un obstáculo son -2; del tiempo entre los 30 y 44 segundos, los puntos por cada segundo de juego son +3 y al caer en un obstáculo son -3 y así sucesivamente.
Los puntos que va acumulando el jugador se muestran en la pantalla LCD y se mostrará en la extrema derecha inferior, el puntaje más alto obtenido
El potenciómetro para la manipulación del objeto en el juego, debe de ser capaz de girar los 270°
Al momento de comenzar el juego se reproduce una melodía. De igual manera que la velocidad del escenario, el factor multiplicativo de la tabla 1 se emplea para la velocidad de reproducción de la melodía.



## Funcionamiento código

Se inició configurando el timer 0, encargado de tocar la nota deseada durante un tiempo determinado 

![image](https://github.com/andreamgr/Proyecto_Final/blob/main/img/timer0.png)

Como se puede observar, timer 0 se configuró como temporizador de 8 bits (contando cada ciclo del reloj del microcontrolador tcy).
A continuación se observa la función tocar nota que recibe como parámetros la frecuencia de la nota y el tiempo deseado a tocar, además que permite la actualización de la variable k, que permite al personaje "saltar". 

![image](https://github.com/andreamgr/Proyecto_Final/blob/main/img/notas.png)


Configuración del ADC.
En esta configuración se habilitó el canal AN0, para la entrada del potenciómetro, el registro ADCON1 permite elegir que puertos se utilizarán del ADC. ADCON2, permite elegir los TAD, los cuales definen la velocidad de conversión, así como la selección de un preescalador para el reloj.

![image](https://github.com/andreamgr/Proyecto_Final/blob/main/img/ADC.png)

La función "leerADC" retorna un valor entero con la conversión hecha del canal seleccionado en su parámetro, este está dividido entre 64, puesto que al ser una conversión de 10 bits (1023), solamente son necesarios números del 0 al 16 para la ubicación del personaje en pantalla.

![image](https://github.com/andreamgr/Proyecto_Final/blob/main/img/int_ADC.png)

Posteriormente tenemos un array de flotantes que nos permite almacenar las notas de la partitura de la canción que suena de fondo:
![image](https://user-images.githubusercontent.com/88679162/142918065-73a1a805-cf25-471e-8ca3-45205ce6398d.png)

Y la función canción se encarga de tocar la canción, con ayuda de un contador temporal el cual nos ayuda a tomar en cuenta el puntaje del jugador y al mismo tiempo tocar las notas e ir recorriendo el array de flotantes. 

![image](https://user-images.githubusercontent.com/88679162/142918921-b5d3b1dc-987a-4cdc-9b5c-d88d56579947.png)

Ahora, como nuestro código se encarga de ejecutar de fondo las acciones a la par de la canción estas se ejecutan en esta función, también y no por ello menos importante, hay dos eventos simultáneos, que corresponde a la acción de nuestro personaje cuando llegan a la posición final e inical esto permite el loop jugable y dar la ilusión de progreso.

Primer evento que es el de la posición inicial del personaje

![image](https://user-images.githubusercontent.com/88679162/142919065-164379bc-5442-4e3c-9c13-2140d1ea2d04.png)

Segundo evento que es el de la posición "final" del personaje

![image](https://user-images.githubusercontent.com/88679162/142919199-26d07618-3590-4662-869c-de56ae3c1e3f.png)

También simulamos el juego en Proteus para asegurarnos que funcionara correctamente. 
![image](https://github.com/andreamgr/Proyecto_Final/blob/main/img/ProteusF.png?raw=true)

Por último, al ver que juego funcionaba correctamente en Proteus hicimos las conexiones necesarias para ´presentarlo de manera física lo cual nos llevo a modificar el código ya que no estábamos observando a los personajes en la pantalla LCD, se tuvieron que agregar varias líneas de "delays"  y "limpiar pantalla" para evitar que el buffer se llene, y no se muestren los personajes.  

## Video Final
En el siguiente video se muestra la demostración de forma física:
**https://youtube.com/shorts/Qeo_CwAC2z8?feature=share**


