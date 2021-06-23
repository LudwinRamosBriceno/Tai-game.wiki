# Introducción
Como parte del desarrollo de un nuevo producto en una organización para la cual usted trabaja, se le encomendó a usted la creación de una aplicación prueba de concepto que permita comprobar las capacidades del producto. Mientras usted desarrolla dicha aplicación, la organización decide que sería conveniente realizar otra aplicación similar. Las pruebas a realizar tienen el propósito de evaluar el desempeño en escenarios en que la cantidad de elementos en pantalla es mayor, y no saben si esto puede tener un efecto significativo sobre el desempeño en comparación a otros computadores similares.
**Para el momento en que los requisitos para esta nueva aplicación de prueba son definidos,usted ya ha terminado la primera aplicación. Se considera que su experiencia le permitiría completar la nueva aplicación más rápidamente que otro de los trabajadores disponibles.

## Secciones de Código Importantes

### Movimiento del vehículo del usuario:
Mediante una función "event", "def mover1(event)" el cual se implementa como método para poder dar lugar a las entradas del teclado, se utilizan una serie de comandos "coords" que dan como resultado las coordenadas del vehículo, tomando como entrada las teclas de direcciones del teclado "if event.keysym=='Left' " que dan lugar al movimiento del vehículo del usuario tanto en el "eje X" como en el "eje Y" y que por medio de condiciones se restringe el desplazamiento si este llegase a superar o igualar las dimensiones de la pantalla de juego.  

### Movimiento de los proyectiles
Utilizando programación orientada a objetos, una serie de bucles y funciones se determina la cantidad y el movimiento aleatorio de los diferentes proyectiles, que mediante distintas condiciones se logra que los objetos o proyectiles cambien su dirección constantemente al superar o igualar las dimensiones de la pantalla de juego.
![](https://github.com/LudwinRamosBriceno/Tai-game/blob/398ca3010f362cf95ede50fc73452767a335a57b/Assets/screenshot%20-%20movimiento%20de%20proyectiles.png)

### Implementación del algoritmo Quicksort
Para la aplicación del algoritmo Quicksort se utiliza una función, el cual dentro se crea una variable length que toma el largo de la lista (length = len(lista)), además se implementan dos condiciones donde, si el length es igual a uno este retorna la lista, pero si es diferente de uno se ejecuta otra condición donde una variable (pivote), que se le ubica en la mitad de lista implementando el método round(length/2) y el método .pop(), se efectúa el ordenamiento según como trabaja el algoritmo (divide y conquistarás), tomando los valores numéricos de tipo entero, el cual serían los puntajes de los diferentes jugadores.
Se implementa el algoritmo Quicksort concretamente para el ordenamiento de una lista con datos que provienen de un archivo de texto el cual contiene datos de tipo entero y cadena de caracteres, el cual representan el nombre del usuario que ha jugado y su respectivo puntaje obtenido. Al perder el usuario o ganar en un nivel su nombre y su puntaje se registra en un archivo de texto, que luego este será leído y ordenado utilizando Quicksort, el cual compara los diferentes puntajes y los ordena de forma descendiente, que luego serán mostrados en la pantalla de mejores puntajes.     

![](https://github.com/LudwinRamosBriceno/Tai-game/blob/156bd742ead812d358ea80c721577c0b45a0ef70/Assets/Screenshot_quicksort.png)

## Resultados

![](https://github.com/LudwinRamosBriceno/Tai-game/blob/38f1fedd8d61fe188b26e4c66cab4341240ff62f/Screenshot_project/Screenshot_panatalla%20principal.png)

![](https://github.com/LudwinRamosBriceno/Tai-game/blob/38f1fedd8d61fe188b26e4c66cab4341240ff62f/Screenshot_project/Screenshot_puntuaci%C3%B3n.png)

Las imágenes anteriores se observa un "entry" donde se recibe como entrada el nombre del usuario, que se muestra en pantalla, que al ser derrotado o haber ganado, su nombre y su puntaje es obtenido mediante un "archivo txt", que en pantalla de mejores puntajes se muestra de forma ordenada según el puntaje obtenido en el juego.

![](https://github.com/LudwinRamosBriceno/Tai-game/blob/2b7e8439dd017b514812f9fd61e5f2d698832fbb/Screenshot_project/Screenshot_modo%20de%20juego.png)

La imagen anterior se observa la pantalla de juego donde los objetos o proyectiles toman diferentes direcciones aleatorias, el usuario podrá mover su personaje tanto en el "eje X" como en el "eje Y", siempre y cuando no supere las dimensiones de la pantalla. Por otra parte se utilizan diferentes lienzos con "Canvas" el cual es en este caso utilizado para los diferentes fondos de los niveles y pantallas, "Labels" el cual se utilizan para el muestreo de las variables constantes de la pantalla de juego, como lo son los marcadores de nombre del usuario, tiempo, vida y puntaje. Por otro lado se poseen dos botones opcionales el cual cumplen la función para que el usuario pueda detener el juego o pueda regresar o salir de la pantalla de juego a la pantalla principal cuando quiera.
