# Proyecto Final
## Juego usando LCD 16x4
 
## Descripción
Se diseñará un juego en el que a través de un potenciómetro se controla la posición de un objeto. El usuario lo puede mover entre las dos l´ıneas y el objetivo será interactuar con el escenario propuesto. A continuación se presentan algunos ejemplos:
 
Las condiciones del juego son las siguientes: 
* El juego se mantendrá en función por 1 minuto y 30 segundos
* Por cada segundo que transcurra del juego, el usuario gana 1 punto. 
* En caso de caer en un obstáculo sele resta 1 punto, por cada 15 segundos de juego, el movimiento del escenario incrementa su velocidad. 
* El factor multiplicativo con el que la velocidad del escenario se mueve, se muestra en la tabla 1:
> 
***
![image](https://user-images.githubusercontent.com/88679162/142470676-df6d118c-18c8-4cd8-9613-d3bd0ba21154.png)
> 
***
El factor multilplicativo es con respecto a la condicional incial en el juego

De igual forma, el factor multiplicativo de velocidad se usa para definir los puntos al jugador. Por ejemplo, para el tiempo de juego entre 15 y 29 segundos, los puntos al jugador por cada segundo son +2 y al caer en un obstáculo son -2; del tiempo entre los 30 y 44 segundos, los puntos por cada segundo de juego son +3 y al caer en un obstáculo son -3 y así sucesivamente.
Los puntos que va acumulando el jugador se muestran en la pantalla LCD y se mostrará en la extrema derecha inferior, el puntaje más alto obtenido
El potenciómetro para la manipulación del objeto en el juego, debe de ser capaz de girar los 270o
Al momento de comenzar el juego se reproduce una melodía. De igual manera que la velocidad del escenario, el factor multiplicativo de la tabla 1 se emplea para la velocidad de reproducción de la melodía.

## Adjuntos a reportar
1. Entregar un reporte en github con los detalles de cada una de las partes involucradas en el proyecto

