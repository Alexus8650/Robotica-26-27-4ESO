# PASOS PREVIOS
Este trabajo será sencillo, nos ayudará a recordar todo desde el verano. El objetivo final es programar una placa Arduino con la idea de hacer prácticas con muchos componentes compatibles con Arduino.

> Se organizará en "Retos", un reto es una práctica. Empecemos con el primero.
>
> Todo el contenido de este apartado tiene una licencia de dominio público.


# Reto 1: Doble intermitente
Este reto consistirá en hacer que dos diodos leds se enciendan y se apagen alternativamente cada segunodo.


## Montaje


### Componentes
Para este reto necesitamos hacer, primero de todo, el montaje. Para ello necesitaremos:
- Dos diodos led (Componente electrónico que permite pasar corriente solo en una dirección, y cuando suceded, emite luz)
- Una resistencia (Componente electrónico con la única función de aumentar los ohmios del circuito)
- Cables (Filamento normalmente metálico usado en electrónica para conectar camponentes a otros)
- Placa Arduino
- Protoboard (Placa punzada con plaquitas metálicas conectando líneas usada para sostener componentes electrónicos)

Aquí tenemos una imagen del montaje que he realizado.

<p align="center">
<img width="500" height="420" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/f391dc155fd1c09848fa7d05da4fc3f63b87ca45/Pasos%20Previos/Im%C3%A1genes/Reto1Montaje.png" />
</p>


### Funcionamiento/Explicación
Para que un circuito funcione necesitamos un polo positivo y otro negativo. El cable negativo siempre se representa con el negro, y el positivo normalmente con el rojo, pero en otros casos (como este) no es así. No es así ya que tenemos más de un positivo, entonces si se ponen los dos rojos no se diferenciarían tan bien.

Este circuito funciona así, empecemos por el polo negativo:
- El circuito empieza en el GND (GROUND) o negativo.
- Este transcurre por el cable negro hasta la protoboard.
- En la protoboard se encuentra una resistencia por la que tendrá que pasar sí o sí.
- De la resistencia se divide en dos.
- Por el cable verde, pasa por un diodo y de ahí un cable al pin 4.
- Y pot último, por el azul, pasa por otro diodo y de ahí al pin 2.

*Los pines son los puertos de comunicación de la placa con el propio circuito

<p align="center">
<img width="500" height="420" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/f391dc155fd1c09848fa7d05da4fc3f63b87ca45/Pasos%20Previos/Im%C3%A1genes/Reto1Montaje.png" />
</p>


## Programa
Este es el programa que se le implementa a la placa para el funcionamiento del circuito:

<p align="center">
<img width="350" height="350" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/9b8c2b577a78e330fa24e7df1841cb440a67d16d/Pasos%20Previos/Im%C3%A1genes/C%C3%B3digoReto1.PNG" />
</p>

Este programa hace que, con el montaje anterior, se vayan encendiéndose y apagándose alternativamente cada segundo los dos diodos leds.

Todos los programas tienen dos partes básicas:
- Void setup
- Void loop

### Void Setup
Todo "Void" se programa entre llaves, todo lo que esté entre ellas se consideran parte del programa. En este caso se llama "setup". Esto significa que se reproducirá una sola vez.

Este te sirve para preparar la placa de Arduino del montaje al que está conectada (Si no usas Arduino servirá para preparar el procesador que se esté usando).

En este caso se usará específicamente para preparar los pines 2 y 4, para ponerlos de dirección de salida. Esto es porque los pines dijitales (1-13) se pueden usar de entrada (Input) o salida (Output), en este caso de salida. De ahí la línea de código: "pinMode(2, OUTPUT);".

Lo primero que lee Arduino, después del "Void Setup" y procesar que todo lo que vendrá a continuación será para realizaarlo una vez, es el "pinMode". Este le dice a Arduino que la línea es para decirle el modo en el que estará ese pin. Después le dicen, entre paréntesis, el pin al que le pondrá el modo, en este caso el 2. Y por último, después de una coma de separación, le dice al modo al que se pondrá el pin, en este caso "OUTPUT", porque se usará para enviar información hacia afuera.

El "Void Setup" tiene dos líneas de código, en este caso con el mismo uso, pero una es para el pin2 y la segunda para el pin4. Los dos en "OUTPUT" porque enviarán información hacia fuera, en este caso a dos leds.


### Void Loop
Este "Void" es igual al anterior, solo que al llamarse "Loop" No se hace solo una vez. Se reproducirá continuamente sin descanso, cuando termina empieza por el principio sin parar.

Entre las llaves nos encontramos los siguientes comantos:

- digitalWrite();
- delay();

El "digitalWrite" le dice al procesador que escriba digitalmente en un pin el estado en el que debe estar, me explico. Al leer la línea, el procesador pone el pin digital indicado en el estado indicado. Ej.: "digitalWrite(2, HIGH);". Traducción: "Dale corriente al pin digital 2.

El "delay" sirve para hacer pausas de tiempo. Al leer este comando, Arduino espera tantos milisegundos como se diga entre los paréntesis. Ej.: "delay(1000);". Traducción: "Esperate 1000 milegundos (1 segundo) antes de leer la siguiente línea".


El resultado final de este void traducido a nuestro idioma sería:
- Dale corriente al pin 2
- Quítale corriente al pin 4
- Espera 1s
- Quítale corriente al pin 2
- Dale corriente al pin 4
- Espera 1s
- Repite todo


En el programa de verdad se pone HIGH o LOW (1 o 0) para dar o quitar corriente. Y por supuesto al final de cada línea un punto y coma ( ; ).

Un diagrama de flujo no deja de ser una forma visual y esquemática de representar un programa. De aquí en adelante, usaré los diagramas de flujo para representar el programa esquemáticamente antes de enseñar o explicar el programa en código para que os podáis hacer una idea de lo que puede ir y hacer. Aquí tenéis el de este reto, muy sencillo como podéis ver:

<p align="center">
<img alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/29d1190d585b26c62be0ca4db590b46484405a90/Pasos%20Previos/Im%C3%A1genes/DiagramaReto1.png" />
</p>

Estos diagramas de flujo tienen tres partes: las formas, el texto y las flechas.
- Las flechas: Guían la dirección de la ejecución del programa.
- El texto: Explica de manera abreviada y con palabras coloquiales la línea o líneas de código que esté explicando.
- Las formas: Depende de la forma en a que esté el texto significará una cosa u otra. Las que he usado en este diagrama son tres: Los Óvalos, se usan para iniciar el programa, en el cual se pone el nombre del programa. Los rectángulos, que se usan para un proceso interno, como denominar algo o leer algo. Y los Rectángulos con onda, estos tienen una onda en la parte inferior y se usan para un proceso externo como mover un motor, en general, para usar actuadores.

## Resultado
El resultado es el expuesto en el programa se van encendiendo y apagando alternativamente cada segundo los dos diodos leds.

| El Azul Encendido | El Verde Encendido |
|----------|----------|
| <img width="500" height="420" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/2e846fe006de81482aa3dcbec59a1d30e59dc0ac/Pasos%20Previos/Im%C3%A1genes/Reto1LedAzul.png" /> | <img width="500" height="420" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/2e846fe006de81482aa3dcbec59a1d30e59dc0ac/Pasos%20Previos/Im%C3%A1genes/Reto1LedVerde.png" />   |


# Reto 2: Pulsador
Este segundo reto tratará de usar un pulsador para hacer parpadear un diodo led. Este al pulsarse el LED deberá empezar a parpadear cada segundo.


## Montaje
En el montaje tenemos:
- Un diodo LED
- Un puldador
- Una resistencia
- Cables

El pulsador es un componente electrónico que permite abrir o cerrar el circuito depende del tipo que sea. En este caso es pull UP, asique se cierra el circuito cuando se pulsa. Y mientras no se pulse, un muelle abre el circuito evitando la corriente.

Empezando por el GND, hay un cable que pasa por el pulsador y luego llega al diodo LED, de aquí pasamos otro cable por una resistencia de seguridad y llegamos al pin 13.

<p align="center">
<img width="500" height="420" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/c842886291f8ab6005099c3550987b9d5b845433/Pasos%20Previos/Im%C3%A1genes/Retyo%202.PNG" />
</p>


## Programa
Diagrama de flujo explicativo:

<p align="center">
<img alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/29d1190d585b26c62be0ca4db590b46484405a90/Pasos%20Previos/Im%C3%A1genes/DiagramaReto2.png" />
</p>

Por la parte del programa, no hay mucho que explicar. es incluso más sencilla que en el anterior, ya que solo hay un diodo parpadeante.
El programa es tan sencillo porque no ha que detectar si el botón está siendo pulsado o no, el programa manda corriente al pin 13 aúnque el circuito esté abierto por el pulsador. Entonces, si está abierto no parpadea y si está cerrado sí.

<p align="center">
<img width="400" height="350" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/39a737180586bc4b83fd8f71a3e40919e9073065/Pasos%20Previos/Im%C3%A1genes/Reto%202%20Programa.PNG" />
</p>


## Resultado
| Botón sin pulsar | Botón pulsado encendido | Botón pulsado apagado |
|----------|----------|----------|
| <img width="400" height="420" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/7c76e6ae763164726cc4f45e3f218abe4520814d/Pasos%20Previos/Im%C3%A1genes/Reto%202%20Montaje.PNG" /> | <img width="200" height="420" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/1f65b21096d9aaa8350781168e00b0640730718c/Pasos%20Previos/Im%C3%A1genes/Reto%202%20a.PNG" /> | <img width="200" height="420" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/1f65b21096d9aaa8350781168e00b0640730718c/Pasos%20Previos/Im%C3%A1genes/reto%202%20b.PNG" />  |


# Reto 3: Potenciómetro Monitor Serie
En este reto se debe conectar el monitor serie con los valores de un potenciómetro para ver los valores en la pantalla


## Montaje
El montaje tiene solo un componente y cables para la conexión.

Este componente es nuevo, se llama potenciómetro, y este es una resistencia variable. Esto significa que puedes controlar los ohmios con los que actúe en el montaje girando una varilla.

Los potenciómetros tienen 3 patillas con las que puedes conectar en el montaje. La izquierda y derecha son para conectar el positivo y negativo del montaje, y la del medio sirve para detectar la diferencia de resistencia del potenciómetro, o con otras palabras, mide la posición del potenciómetro.

<p align="center">
<img width="360" height="420" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/eebaa16743cd4f2936c02f313a6f4a49b0935fc3/Pasos%20Previos/Im%C3%A1genes/montaje%20reto%203.PNG" />
</p>

Aquí tenemos el montaje en vida real:

| Desde el lado | Desde arriba |
|----------|----------|
|<img width="360" height="420" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/dfcf4259c1a4c0d49a0ec1fb235f6d8ab0694669/Pasos%20Previos/Im%C3%A1genes/IMG-20261021-WA0001.jpg" />|<img width="360" height="420" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/dfcf4259c1a4c0d49a0ec1fb235f6d8ab0694669/Pasos%20Previos/Im%C3%A1genes/IMG-20261021-WA0002.jpg" />|


## Programa
En este diagrama añadimos una forma de romboide, esta sirve para datos, como variables o para expresarlos. Aquí está en diagrama:

<p align="center">
<img alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/29d1190d585b26c62be0ca4db590b46484405a90/Pasos%20Previos/Im%C3%A1genes/DiagramaReto3.png" />
</p>

Este programa añade lo que son la variables, que es una manera de guardar un valor en una palabra. Es como si a un cajón lo llamas "calcetines" y metes dentro el valor de calcetines que tengas, para el ejemplo digamos que tenemos 5 calcetines; en programación es lo mismo, pero lo llamamos normalmente con algún sentido, en este caso "valor", porque dentro almmacenaremos el valor que recivimos del potenciómetro. Usa una variable de tipo "float" para conseguir decimales, cosa que con una variable de  tipo "int" es imposible ya que solo almacena números enteros.

En el "Setup" se introduce el puerto serie con la declaración: "Serial.begin". El valor que está entre los paréntesis representa los baudios a los que se procesa el puerto serie. Los baudios es una unidicad de cantidad de datos por segundo, en este caso he puesto 9600, tenemos de sobra para lo que queremos hacer.

En el "Loop" utilizamos la variable "valor" que hemos creado antes y le adjudicamos el valor de lo que está midiendo el pin A0, que es el pin en el que se encuentra el potenciómetro. Básicamente le estamos poniendo a la variable el valor del potenciómetro. Después el puerto serie imprime el valor de la variable con la línea de código "print.ln", me explico, esta línra hace que el puerto serie reciba la lo que quiere imprimir y en el monitor serie se escribe el valor de la variable "valor", ya que es lo que está entre paréntesis. Es decir que pone en la pantalla la posición del potenciómetro. Y por último le ponemos una espera para poder leer lo que escribe en el monitor serie, y listo.2


<p align="center">
<img width="360" height="420" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/e51300d40301ba4aaaa1255346212aa5e775ee5f/Pasos%20Previos/Im%C3%A1genes/Reto%20programa%203.PNG" />
</p>


## Resultado
En el monitor serie de arduino empieza a verse los datos que detecta del potenciómetro conforme lo mueves:

<p align="center">
<img width="360" height="420" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/75e6fc9a49a6c7fa3e97734861c939fe7442822f/Pasos%20Previos/Im%C3%A1genes/Monitor%20serie%20reto%204.PNG" />
</p>



# Reto 4: Mapeado de datos del potenciómetro
Este reto se basa en el anterior, solo se implementará la función del mapeado en el código para transformar los datos del potenciómetro (0-1023) a otros.

## Montaje
Es el mismo montaje que en el "Reto 3". Solo cambia el programa y la ejecución de los datos.

| Desde el lado | Desde arriba |
|----------|----------|
|<img width="360" height="420" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/dfcf4259c1a4c0d49a0ec1fb235f6d8ab0694669/Pasos%20Previos/Im%C3%A1genes/IMG-20261021-WA0001.jpg" />|<img width="360" height="420" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/dfcf4259c1a4c0d49a0ec1fb235f6d8ab0694669/Pasos%20Previos/Im%C3%A1genes/IMG-20261021-WA0002.jpg" />|


## Programa
El programa se basa en el anterior, pero tiene más complejidad.

Diagrama de flujo explicativo:

<p align="center">
<img alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/75e8fc0b15db4e400cd155a5a52d63ef71b2f6f0/Pasos%20Previos/Im%C3%A1genes/Diagrama%20Reto4.png" />
</p>

Para empezar tiene 3 variables:
1. Variable int. Esta variable sirve solamente para declarar el pin en el que se encuentra el potenciómetro, de ahí en nombre Pin-pot, "Pinpot".
2. Variable float. Esta servirá para guardar el valor que esté dando el potenciómetro, de ahí "valorpot".
3. Variable float. Esta será la variable que se imprimirá en el monitor serie ya que aquí guardaremos el valor del potenciómetro mapeado, de ahí "mapeopot".

En el "setup" tenemos la declaración del puerto serie a unos baudios más que suficientes.

El "loop" se usará básicamente para transformar el valor delpotenciómetro y ponerlo en el monitor serie, vamos línea por línea para que se entienda mejor:
1. Guardamos en la variable "valorpot" lo que se mida en el pin de la variable "Pinpot". Me explico, guarda la posiciñon del potenciómetro (que está conectado al pin A0) en la variable "valorpot".
2. Guardamos en la variable "mapeopot" el mapeo de 0-1023 a 0-100 del valor que hemos metido antes en la variable "valorpot". Mapear algo es básicamente convertir unos valores en otros, en este caso convertimos valores entre 0 y 1023 a 0 y 100. Si tenemos el valor 0 se convierte en 0, si tenemos el 1023 se convierte en el 100, y así con todos los números del medio.
3. Ahora solo imprimimos en pantalla el valor resultante del mapeo.
4. Hacemos un pequeño delay para que nos dé tiempo a leer lo que hay en pantalla.

<p align="center">
<img width="360" height="420" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/077234eef771a249c922b8302e44e7a84cbc8188/Pasos%20Previos/Im%C3%A1genes/c%C3%B3digo%20reto%204.PNG" />
</p>

## Resultado
El resultado de esto es que conforme giramos el potenciómetro, va a ir saliendo en la pantalla los números desde 0 hasta 100 en vez de 0 a 1023.


# Reto 5: PWM
Este reto es igual que el anterior solo que mapearemos desde 0 a 255 para hacer que un diodo led brille más o menos.


## Montaje
En este montaje solo hay que añadir un diodo led y una resistencia al circuito de antes.

| Desde arriba | Desde el lado |
|----------|----------|
| <img width="360" height="420" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/ae894c421a78f36938f3b33cbe189e15749efa7d/Pasos%20Previos/Im%C3%A1genes/montaje%20reto5.jpeg" /> | <img width="360" height="420" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/ae894c421a78f36938f3b33cbe189e15749efa7d/Pasos%20Previos/Im%C3%A1genes/montaje%20reto%205%20a.jpeg" /> |

## Programa
Diagrama de flujo explicativo:

<p align="center">
<img alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/29d1190d585b26c62be0ca4db590b46484405a90/Pasos%20Previos/Im%C3%A1genes/DiagramaReto5.png" />
</p>

Expliquémoslo línea por línea para entender más, empecemos por las vasriables:
1. int "Pinpot", esta declara, como en el programa anterior, el pin al que está conectado el potenciómetro.
2. int "Pinled", este, al igual que la anterior, declara el pin de un componente, pero en este caso es el de un led. Este led se debe encontrar en un pin digital especial, debe tener una virgulilla este pin, ya que estos pines tienen la característica de imitar pines analógicos. Y necesitamos esta función para poder modificar la intensidad de luz del diodo.
3. float "valorpot", esta tiene la misma función que en el reto anterior.
4. float "luminosidad", esta tiene la misma función que mapeopot en el reto anterior.

Ahora pasemos al "setup":
1. Esteblecemos el pin del led en OUTPUT.
2. Ejecutamos el puerto serie.

Terminemos con el "loop":
1. Empezamos igual que en el reto anterior, metemos en "valorpot" lo que mide el pin del potenciómetro.
2. Mapeamos el valor del potenciómetro desde los valores suyos a los valores de 0 a 255 (los valores del diodo), y esto lo metemos en la variable de luminosidad.
3. Imprimimos en la pantalla el valor mapeado.
4. Activamos el pin del diodo con la intensidad del mapeo.
5. Un breve delay para poder leer la pantalla.

<p align="center">
<img width="360" height="420" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/9a07e7efe379051478bfaa337ae09a4bddfca51a/Pasos%20Previos/Im%C3%A1genes/Programa%20reto%205.PNG" />
</p>


## Resultado
Conforme vas girando el potenciómetro pasan dos cosas:
1. Aumenta o disminuye el número del monitor serie (mín. 0 y máx 255).
2. Aumenta o disminuye la luminosidad del diodo led.

| Vídeo explicativo |
|----------|
| [![](https://img.youtube.com/vi/0cYxnLRgeP4/0.jpg)](https://www.youtube.com/watch?v=0cYxnLRgeP4) |


# Reto 6: Ultrasonidos-diodo
En este reto se usará un componente nuevo, los ultrasonidos. Este tendrá que comprobar cuando un objeto se acerque a menos de 15 cm y encender un diodo si se cumple.


## Montaje
En el montaje tenemos un componente nuevo, los ultrasonidos. Estos permiten medir distancia con unos sonidos tan agudos que no los podemos escuchar. Los ultrasonidos que usaremos tienen 2 orificios, por uno sale el sonido, rebota el la superficie que sea y vuelve hacia el otro. Según el tiempo que haya tardado el volver, la superficie estará más cerca o más lejos.

El montaje tiene dos circuitos, uno es el del ultrasonidos y el otro el del diodo.

Los ultrasonidos tiene 4 puertos: De positivo (5V), negativo (GND), trigger (Da la señal de emisión de sonido a los ultrasonidos) y echo (este pin habal con la placa y le dice el tiempo que ha tardado en volver los sonidos al componente). El trigger se conecta al pin 12 y el echo el el 13 (en este caso).

El diodo se conecta al pin nueve con una resistencia en serie.

<p align="center">
<img width="360" height="420" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/7addfb75d00a60eeddde1848069605382f852ce3/Pasos%20Previos/Im%C3%A1genes/Montaje%206.jpeg" />
</p>


## Programa
En este reto, como implementamos una pregunta, debemos añadir otra forma al diagrama de flujo, un rombo. Esta forma nos permite poner una pregunta dentro y responder con sí o no y seguir el programa a partir de ahí. Este es el diagrama de flujo resultante:

<p align="center">
<img alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/29d1190d585b26c62be0ca4db590b46484405a90/Pasos%20Previos/Im%C3%A1genes/DiagramaReto6.png" />
</p>

Los ultrasonidos son muy complicados de programar con solo Arduino. Pero existen lo que son las librerías, que son como ampliaciones que se le hace a Arduino, y con esto es muchísimo más sencillo trabajar con los ultrasonidos. Por eso al principio del programa tenemos un "#include <ultrasonic.h>", el "#include < .h>" es para añadir una librería y "Ultrasonic" es el nombre. Con esto podemos meter funcionen y ordenes que ates no existían, como la variable "Ultrasonic".

Después de la librería tenemos los pines del trigger y del echo en variables y usamos la variable "Ultrasonic" para denominar el ultrasonido al programa, en este caso se llama "OurModule" y denomina el pin del trigger y del echo, al igual de la distancia máxima a la que le dejarás los ultrasonidos llegar.

En el "setup" tenemos el serial begin y deniminamos el pin del led y del trigger como "OUTPUT" porque se usarán de salida y el echo como "INPUT" porque lo usaremos de entrada de datos.

En el "loop" imprimimos en el monitor serie la distancia que están midiendo los ultrasonidos en "cm" que lo ponemos después. Y luego de un delay de medio segundo usamos una condicional, el "if". Esto sirve para reproducir algo solo si ocurre otra cosa, en este caso: si los ultrasonidos miden menos de 15 cm haz lo siguiente. En este caso encendería el led que está en el pin 9. Y por último tenemos un "else" que significa "sino": si no mide menos de 15 cm (o dicho de otra manera, si mide más de 15) haz lo siguiente. En este caso apagar el diodo.

<p align="center">
<img width="300" height="420" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/3cbabff22dea87dd0844cd3d0c1cae56df7fc566/Pasos%20Previos/Im%C3%A1genes/C%C3%B3digo%20reto6.PNG" />
</p>


## Resultado
Cuando acercas un objeto lo suficientemente cerca se enciende el diodo y cuando lo alejas se apaga

| Vídeo explicativo |
|----------|
| [![](https://img.youtube.com/vi/9Uz1whs7GcA/0.jpg)](https://www.youtube.com/watch?v=9Uz1whs7GcA) |


# Reto 7: Ultrasonidos-distancia
Este reto debe de tener dos diodos que se vayan apagando y encendiendo según la distancia que marque el ultrasonido. Cuanto más cerca más luminosidad y cuanto más lejos menos luminosidad.


## Montaje
Este montaje es el mismo de antes solo que hemos añadido un diodo al circuito en el pin 10.

<p align="center">
<img width="300" height="420" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/7bae8ecf42b98c050ae1bfdcd334f86fdbedc277/Pasos%20Previos/Im%C3%A1genes/Montake%207.jpeg" />
</p>

## Programa
Este programa empieza similar al anterior, la biblioteca y las variables para el ultrasonidos, pero añadimos una más para controlar la luminosidad de los leds que la he llamade "led".

Diagrama de flujo explicativo:

<p align="center">
<img alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/29d1190d585b26c62be0ca4db590b46484405a90/Pasos%20Previos/Im%C3%A1genes/DiagramaReto7.png" />
</p>

En el "setup" denominamos los pines de los diodos y el trigger como "OUTPUT" y el echo como "INPUT", igual que en el reto anterior.

Y por último, en el "loop", mapeamos los datos de los ultrasonidos (de 0cm-250cm) a los de los diodos (de 0-255), y metemos lo obtenido en la variable led. En este caso podríamos quitar el mapeo y asumir el error de esos 5 valores de diferencia, pero para hacerlo más profesional lo hemos hecho así. Después le adjudicamos a los leds el valor del mapeo y ponemos un breve delay.

<p align="center">
<img width="300" height="420" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/2050e962dcdce6569861bf43aeb6c1295ea283a4/Pasos%20Previos/Im%C3%A1genes/C%C3%B3digo%207.PNG" />
</p>


## Resultado
Conforme más se acerca la mano más se ilumina y biceversa.

| Vídeo explicativo |
|----------|
| [![](https://img.youtube.com/vi/L941nMJFVLo/0.jpg)](https://www.youtube.com/watch?v=L941nMJFVLo) |


# Reto 8: Ultrasonido-potenciómetro
Este reto es el mismo que el reto 6, pero ahora el límite al que se enciende el diodo se controla con un potenciómetro, se puede aumentar y disminuir.


## Montaje
El montaje es el mismo que en el anterior, pero ahora se le añade una línea más que tiene un potenciómetro, con GND, 5V y la patilla del medio al pin A0 (en este caso).

<p align="center">
<img width="300" height="420" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/ac9f1b17eb352230986d8af4ece8cb7a40ba5113/Pasos%20Previos/Im%C3%A1genes/Montaje8.jpeg" />
</p>

## Programa
Este programa es similar al del reto 6, pero se hace un mapeo del potenciómetro al límite del diodo.

Diagrama de flujo explicativo:

<p align="center">
<img alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/29d1190d585b26c62be0ca4db590b46484405a90/Pasos%20Previos/Im%C3%A1genes/DiagramaReto8.png" />
</p>

Empezamos con la biblioteca de los ultrasonidos, la variable "Ultrasonic" y las variables trigger y echo. Añado una variable "pot" para medir el potenciómetro y "límite" para modificar el límite de los diodos.

En el "setup" tenemos lo mismo que en el reto anterior. Denominar "OUTPUT" o "INPUT" los diodos y el trigger y echo del ultrasonidos.

Y en el "loop" empezamos midiendo el potenciómetro, que está en el pin A0. Y con esto medido, mapeamos el valor de esta variable, con valores de 0 a 1023, y lo transformamos en valores de 0 a 50, que son los centímetros que está midiendo el ultrasonidos. Y le ponemos 50 en vez de 250 por comodidad y no tener que levantarse y alejarse dos metros para hacer una prueba. Ahora, le ponemos el nuevo límite adjudicado al "if" que he explicado en el reto 6 y hará que se enciendan los diodos cuando traspase el límite que se haya puesto y se apagarán cuando no lo supere. Lo hemos hecho con 2 diodos porque lo teníamos así del reto anterior, pero solo se necesitaba uno.

<p align="center">
<img width="300" height="420" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/ac9f1b17eb352230986d8af4ece8cb7a40ba5113/Pasos%20Previos/Im%C3%A1genes/codigo%208.PNG" />
</p>

## Resultado
En este vídeo podemos ver que juego con el límite moviendo el potenciómetro y luego voy hacercando la mano hasta que se encienden los diodos al altravesar el límite.

| Vídeo explicativo |
|----------|
| [![](https://img.youtube.com/vi/AflhOGCzDOw/0.jpg)](https://www.youtube.com/watch?v=AflhOGCzDOw) |


# Reto 9: Servomotor-Basics
Este es el primer reto con el servomotor. Este reto servirá para entrarnos en su funcionamiento, uso y programación.

Un servomotor es un componente que se parece mucho a un motor normal. Pero tiene una clara diferencia, el giro. Un motor tiene un giro 360º y continuo (Puede girar indefiinidamente). Sin embargo, un servomotor, tiene un tope hasta cierto grado, se puede mover hasta cierta amplitud, en el caso de los que usaremos es de 180º.
En la programación también es distinto. En un motor le dices que se mueva, ya sea para adelante o para atrás. En un servo motor le dices que se ponga en una posición, desde 0º a 180º en mi caso, y el servo va a esa posición y cuando está en ella se para hasta nueva orden.

En este reto tendremos que hacer que cada segundo cambie de posición el servomotor, que pase de 0º a 90º y después a 180º, con un segundo entre paso y paso.


## Montaje
El montaje es muy sencillo, solo tiene un servomotor. El cual tiene un positivo y negativo y un puerto de control que va a un pin digital con virgulilla, ya que tiene que (digitalmente) controlar varios números.

<p align="center">
<img width="300" height="420" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/071eef834de0ffed3ba143ed27f218a1bc929cd7/Pasos%20Previos/Im%C3%A1genes/Montaje%2010.PNG" />
</p>


## Programa
Diagrama explicativo:

<p align="center">
<img width="800" height="420" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/318713310ce8a5918ab2399254c46d197909cc31/Pasos%20Previos/Im%C3%A1genes/Sin%20t%C3%ADtulo.png" />
</p>

El programa empieza con una librería para poder controlar el servomotor mucho más sencillo y rápido. Después creamos la variable de un servo y la llamamos servo para no confundirnos. En el "void setup" unimos al servo al pin 10 (este pin tiene virgulilla). En el "void loop" le escribimos al servo para que se ponga en la posición 0º, después de un delay de dos segundos, que se ponga en la posición 90º, y después de otra pausa de dos segundos que se ponga en la posición 180º y vuelta a empezar, después claramente de esperar dos segundos más.

<p align="center">
<img width="300" height="420" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/6888ab03f3783ece9c3764ff19348259835d561b/Pasos%20Previos/Im%C3%A1genes/Codigo%20reto%209.png" />
</p>


## Resusltado
El resultado es que cada 2s cambia de posición a la siguiente:

| 0º | 90º | 180º |
|-----|-----|-----|
| <img width="300" height="500" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/d76ece21dc6149d8c0e7013e70545a00ec95ff49/Pasos%20Previos/Im%C3%A1genes/Servo%200%C2%BA.png" /> | <img width="300" height="420" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/d76ece21dc6149d8c0e7013e70545a00ec95ff49/Pasos%20Previos/Im%C3%A1genes/Servo%2090%20%C2%BA.png" /> | <img width="300" height="500" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/d76ece21dc6149d8c0e7013e70545a00ec95ff49/Pasos%20Previos/Im%C3%A1genes/Servo%20180%C2%BA.png" /> |


# Reto 10: Servomotor-Funcion"for"
En este reto tendremos que hacer que que un servo motor vaya girando grado a grado y cuando esté en su tope girar al otro lado y así sucesivamente. 


## Montaje
Es el mismo montaje que el reto anterior.

<p align="center">
<img width="300" height="420" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/071eef834de0ffed3ba143ed27f218a1bc929cd7/Pasos%20Previos/Im%C3%A1genes/Montaje%2010.PNG" />
</p>


## Programa
Diagrama explicativo:

<p align="center">
<img width="480" height="700" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/8e4d23686dbda55224fb8d924bfba55b93677865/Pasos%20Previos/Im%C3%A1genes/reto%2010%20diagrama.png" />
</p>

Añadimos la biblioteca del servomotor y creamos la variable Servo. También hacemos una variable al pin en el que ponemos el servo por si queremos cambiarlo y otra para controlar el grado en el que se ponga el servo. En el "void setup" declaramos el pin del servo al servo. Y en el "void loop" implementamos una función nueva: El "for". El for es una función que permite hacer lo que le digamos si se cumple una condición y lo podemos parar cuando pase otra cosa iniciando el for cuando suceda otra cosa. En este caso hago un for, le digo que empieze cuando el grado sea 0, mientras su grado sea menos de 180 le sumará 1 al grado, pondrá el servo en los grados que tiene la int "Grado" y espera 20 milésimas. Cuando sea 180 el grado, el for terminará porque el grado no será menos que 180. Entonces está otro for para hacer justo lo contrario, ir poco a poco quitandole uno hasta que sea 0, pero estavez con 10 milisegundos de espera entre cada grado para notar un cambiode velocidad y ver que funciona bien. Entonces volverá al primer for para subirlo a 180 y así constantemente.

<p align="center">
<img width="300" height="420" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/db3f24ae2a7ea1016e70a538b6173bf5295ac7ed/Pasos%20Previos/Im%C3%A1genes/Codigo%20reto%209.PNG" />
</p>


## Resultado

| Vídeo explicativo |
|----------|
| [![](https://img.youtube.com/vi/9JQs7IdC4Zs/0.jpg)](https://www.youtube.com/watch?v=9JQs7IdC4Zs) |


# Reto 11: Servomotor-potenciómetro
Este reto consistirá en controlar un servomotor con un potenciómetro.

## Montaje
El montaje es igual que el anterior solo que con un potenciómetro implementado para el control del servomotor.

<p align="center">
<img width="300" height="420" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/071eef834de0ffed3ba143ed27f218a1bc929cd7/Pasos%20Previos/Im%C3%A1genes/Montaje%20c%C3%B3digo%2011.PNG" />
</p>


## Programa
Diagrama explicativo:

<p align="center">
<img width="550" height="700" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/15b8674440f916cb01828a160c4f59651ba29b29/Pasos%20Previos/Im%C3%A1genes/reto%2011%20diagrama.png" />
</p>

El programa empieza como todos los anteriores: la librería y la variable servo. Después uso 4 variables:
- Pinpot: para cambiar el pin del potenciómetro.
- Pospot: Para identificar la posición del potenciómtro.
- Mappot: Para el mapeo de datos del potenciómetro al servomotor.
- Pinservo: Para cambiar el pin del servo
- También tengo la variable de "Grados" pero no la utilizo, se me olvidó borrarla del reto anterior.

En el void sutup adjudico el pin del servo al servo. En el void loop pongo el valor del potenciómetro en "Podpot" y a este valor le hago un mapeo, que lo pongo en la variable "Mapot". Y este valor se lo pongo al servo.

<p align="center">
<img width="300" height="420" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/071eef834de0ffed3ba143ed27f218a1bc929cd7/Pasos%20Previos/Im%C3%A1genes/C%C3%B3digo%20reto%2011.PNG" />
</p>


## Resultado
Conforme giro el potenciómetro el servomotor se gira a proporción. Pondría de ejemplo el reto, pero tengo un diseño hecho de 5 potenciómetros vinculados a 5 servomotores, tiene el mismo montaje y el mismo programa pero multiplicado por 5.

| Montaje | Programa | Vídeo explicativo |
|----------|----------|----------|
| <img width="500" height="420" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/623bb2dcccf7cc742594869d1f9ba9fcb6dbe4e6/Pasos%20Previos/Im%C3%A1genes/montaje%20reto%2011.png" /> | <img width="200" height="600" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/ab7e5c422bd629046de89d0f4e373b0a9c37a7eb/Pasos%20Previos/Im%C3%A1genes/Programa%20reto%20112.png" /> <img width="300" height="600" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/ab7e5c422bd629046de89d0f4e373b0a9c37a7eb/Pasos%20Previos/Im%C3%A1genes/Preograma%20dreto%20113.png" /> | [![](https://img.youtube.com/vi/vG9H3uKhWRg/0.jpg)](https://www.youtube.com/watch?v=vG9H3uKhWRg) |


# Reto 12: Servomotor-Ultrasonidos
Este reto convina lo más difícil de Arduino, los servomotores y el ultrasonidos. Tenemos que controlar un servomotor con un ultrasonido.


## Montaje
Este montaje es igual que el anterior solo que sustituyendo el potenciómetro con el ultrasonidos.

<p align="center">
<img width="500" height="300" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/80baac0d976208fe27f6e60f3010bd563bf9e1ca/Pasos%20Previos/Im%C3%A1genes/Montaje%20reto%2012.png" />
</p>


## Programa
Diagrama explicativo:

<p align="center">
<img width="500" height="800" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/d6afd7d3edfb99e31d6882ad301fc34792d4fd06/Pasos%20Previos/Im%C3%A1genes/reto%2012%20diagramaa%20(1).png" />
</p>

Este programa empieza con las dos bibliotecas, ultrasonidos y servomotor. Después todas las variables:
- Servo
- El pin del servo
- El pin del trigger del ultrasonidos
- El pin del echo del ultrasonidos
- El mapeo del ultrasonidos
- La distancia que mide el ultrasonidos
- La variable del Ultrasonidos en sí

Después, en el setup, asociamos el pin del servo al servo. Y en el loop, leemos el ultrasonidos, lo mapeamos a los valores del servo y le decimos al servo que se ponga ahí.

<p align="center">
<img width="500" height="500" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/6d1f594660b4655a572224bc40586d01c1202e7b/Pasos%20Previos/Im%C3%A1genes/C%C3%B1odigo%20reto%2012.png" />
</p>


## Resultado

| Vídeo explicativo |
|----------|
| [![](https://img.youtube.com/vi/tZlz0uRBQOA/0.jpg)](https://www.youtube.com/watch?v=tZlz0uRBQOA) |















