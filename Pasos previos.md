# Reto 1: Encendido alternativo de dos diodos led

Esta practica se dedica a conseguir que **dos diodos led** se **enciendan alternativamente**, uno **encendido** y otro **apagado**, y despues de un tiempo asignado estos dos hagan lo **opuesto**, y asi **sucesivamente.**

## Prueba en tinkercad:
<p align="center">
<img src="Imágenes/Placa.PNG" width="400" height="400" />
</p>

La **placa Arduino** es el **cerebro** del circuito y controla los Leds.

La **Protoboard** sirve para **montar** y **conectar** los componentes sin soldar.

Los **diodos leds** se **encienden** cuando reciben corriente y se apagan cuando no.

La **resistencia limita** la corriente para proteger los Leds.

Los **cables conectan** en el Arduino con los diferentes componentes.

El **cable USB alimenta** el Arduino y permite cargar el programa desde el ordenador.

El **circuito** tiene un **Arduino** conectado a dos **diodos led** mediante cables en una **protoboard**. El programa hace que los dos **diodos led** se enciendan y apaguen alternativamente cada 400 milisegundos.

## Video del reto:

[![Ver vídeo](https://img.youtube.com/vi/5W0l83RhQ5U/0.jpg)](https://www.youtube.com/watch?v=5W0l83RhQ5U)

(Video hecho por Enrique Diego Noguera)

## Imagen del codigo :
<p align="center">
<img src="Imágenes/Codigo.PNG" width="400" height="400" />
</p>


El **void setup** es donde se declaran las variables y solo se ejecuta una sola vez. Los **pines 2 y 3** están marcados como output.

El **void loop** es donde se **ejecuta el código**, se repite de forma infinita en un loop.

El **digitalWrite** sirve para enviar una señal de nivel **alto (HIGH)** **o bajo (LOW)** a un pin digital de la placa.

El **pin 3** se **enciende (HIGH)** mientras que el **pin 2** se **apaga (LOW).**

El **delay** hace una **espera** antes de seguir, en este caso la espera es de **400 milisegundos.**

El **pin 3** ahora se **apaga (LOW)**, mientras que el **pin 2** ahora es el que está **encendido (HIGH)**

Otro **delay** de **400 milisegundos**, y el **loop** se **repite.**

## Explicación del codigo

Después de marcar el pin 2 y 3 como salida en el void setup, uno de los diodos led que se aplicaron en la placa se **encenderá** mientras que el otro se **apagara**, y cada 400 milisegundos estos permutan de estados.

<p align="center">
<img src="Imágenes/diagrama1.png" width="200" height="600" />
</p>

# Reto 2 : Pulsador

Este **segundo reto** se trata de un **diodo led** encendido siendo **apagado** al presionar un **pulsador NC (normalmente cerrado)**. 

## Imagen en tinkercad
<p align="center">
<img src="Imágenes/placa_pulsador.PNG" width="400" height="400" />
</p>

El pulsador NC (normalmente cerrado) en reposo deja pasar corriente, pero al ser pulsado este lo interrumpe.

## Imagen del programa

<p align="center">
<img src="Imágenes/codigo_pulsador.PNG" width="400" height="400" />
</p>

**int** son variables cuyos **datos numericos** enteros **sin decimales.**

El **digitalRead** es una función que **lee** el estado de un pin digital. 

El **If** es un **condicional** que permite ejecutar codigo dependiendo si una condición es **verdadera o falsa.**

## Explicación del codigo

El codigo lee el estado de **estadoPULSADOR.** Si el estado de **estadoPULSADOR** es **alto (HIGH)**, este apagara el diodo led. Si el estado de estadoPULSADOR es **bajo (LOW)** este se encendera el diodo.

<p align="center">
<img src="Imágenes/diagrama2.png" width="400" height="1000" />
</p>

# Reto 3 : Potenciómetro y monitor serie

Este reto se trata de sacar el valor de un **potenciómetro** y revisarlo en el monitor serie.

Este reto nos tomo a mi y a Ramón mas tiempo de lo esperado por cierto tema que no entendíamos en su momento, como por ejemplo que no podíamos recibir el valor del potenciómetro, frenando nuestro progreso y haciendo incapaz el avance. Por la ausencia del profesor no pudimos pedir ayuda, y aunque intentamos cambiar todos los materiales no pudimos resolverlo por nuestra cuenta. Despues de su regreso, finalmente pudimos resolver nuestro problema.

## Imagen del programa

<p align="center">
<img src="Imágenes/POTENCIOMETRO.PNG" width="400" height="400" />
</p>

Un **potenciómetro** es una resistencia variable, en este caso valores entre el numero 0-1023.

Un **float** es un tipo de dato que almacenan numeros **con decimales.**

Un **Serial.begin()** inicia la **comunicación serie** y establece la velocidad de transmisión en **baudios**.

El **analogRead** es una función que **lee** el estado de un pin de entrada analogico. 

**Serial.PrintIn( )** escribe un mensaje o valor en el **monitor serie.**

## Explicación del codigo

En este programa solo se busca el valor del potenciometro, leyendolo con un **analogRead** y asignar ese valor a la variable tipo **float** "valor", y luego escribir este valor en el monitor serie con un **Serial.PrintIn()** cada 500 milisegundos.

<p align="center">
<img src="Imágenes/diagrama3.png" width="400" height="400" />
</p>

## Video del reto:

[![Ver vídeo](https://img.youtube.com/vi/yua4PBHdlDI/0.jpg)](https://youtu.be/yua4PBHdlDI)

(Video hecho por Enrique Diego Noguera)

# Reto 4 : Mapeado de datos del potenciometro

Ahora con el valor del potenciometro que hemos conseguido anteriormente en el anterior reto vamos a **mapearlo**.

## Imagen del programa

<p align="center">
<img src="Imágenes/MAP.PNG" width="400" height="400" />
</p>

El **mapeo** es una tecnica para transformar un valor numerico en un rango principal a otro rango de forma proporcional. En vez de mandar el valor del potenciometro que hemos sacado principalmente mandamos el valor mapeado al monitor serie.

## Explicación del codigo

En este programa solo se busca el valor del potenciómetro, leyendolo con un **analogRead** y asignar ese valor a la variable tipo **float** "valor", luego mapear el valor que hemos conseguido del potenciómetro entre **0 y 1023** a valores entre **0 y 255,** el resultado recibido se declara como "DutyCycle" y luego escribirlo en el monitor serie con un **Serial.PrintIn()** cada 500 milisegundos. 

<p align="center">
<img src="Imágenes/diagrama4.png" width="400" height="400" />
</p>

## Video del reto:

[![Ver vídeo](https://img.youtube.com/vi/J4irpsk0bVs/0.jpg)](https://youtu.be/J4irpsk0bVs)

(Video hecho por Enrique Diego Noguera)

# Reto 5 : PWM

Finalmente, vamos a hacer que un diodo led se encienda progresivamente asignandole el valor que hemos mapeado anteriormente. El valor mapeado que habiamos declarado previamente era entre el 0 y 255, el rango de luminosidad que podemos ponerle a un diodo led.

## Imagen del programa

<p align="center">
<img src="Imágenes/hhhhhhhhhhh.PNG" width="400" height="400" />
</p>

Un **#define** es una directiva del preprocesador que se utiliza para crear constantes antes de que el código empiece.

## Explicación del codigo

Primero asignamos el pin 9 como "LED9", ya que este será el diodo led que vamos a cambiarle el brillo gracias al **potenciometro.** Despues de integrar las siguientes variables tipo **int** en el **void setup** marcamos LED9 como output.

Hacemos que "entrada" sea el valor que obtengamos de el potenciómetro, cual valor obtenemos con el **analogRead** del "P2". Asignamos que "DutyCycle" obtenga el numero que podemos conseguir mapeando los valores del potenciómetro a un rango de **0 a 255**, el rango que necesita el diodo. Después de hacer esto, con un **analogWrite** le asignamos el valor de "DutyCycle" a el diodo, y tambien escribir el valor en el monitor serie para comprobar si la información es correcta. El loop se va a repetir cada 500 milisegundos gracias a el **delay** que hemos puesto. 

<p align="center">
<img src="Imágenes/diagrama5.png" width="500" height="500" />
</p>

## Video del reto:

[![Ver vídeo](https://img.youtube.com/vi/6E-QWJ9XPSI/0.jpg)](https://youtu.be/6E-QWJ9XPSI)

(Video hecho por Ramón Ruiz)

# Reto 6 : Ultrasonido

En esta practica usaremos un sensor ultrasónico, con este, si detecta algo a 15 centímetros o mas cerca del sensor este encenderá un diodo led.

Un **sensor ultrasónico** es un dispositivo que puede medir la distancia que hay entre un objeto hasta el sensor mediante de ondas sonoras que son imposibles de escuchar por su alta frecuencia. El **trigger** es el pin de entrada, recibe la información que le enviemos, mientras que el **echo** es el que recibe las ondas.

## Imagen del programa

<p align="center">
<img src="Imágenes/Captura (1).png" width="400" height="400" />
</p>

El **#include** permite importar bibliotecas externas o archivos para poder manejarlas en el programa. En este caso, el **#include** nos deja importar la biblioteca que nos permitirá usar un **sensor ultrasónico.**

## Explicación del codigo

Lo primero de todo que hay en este programa es incluir la libreria del **sensor ultrasónico**, y a continuación definir las variables "TRIG_PIN** en el pin 12 y "ECHO_PIN" al 11, respectivamente a como cada uno este conectado en la placa. En el **void setup** establecemos la velocidad de el monitor serie a 9600 baudios, escribimos un mensaje opcional para el monitor serie "Aviso a 15 cm" y establecemos el **pin 13** como output, cual será el diodo.

Al empezar el **void loop** escribimos la distancia que recibimos en un rango de centimetros, y a continuación añadir un mensaje opcional " cm" para aclararlo cuando leamos manualmente el monitor serie. Después de un **delay** de 100 milisegundos hay un condicional **if**, si la distancia que hemos obtenido en centímetros es menor que 15 el diodo led se encenderá, en lo contrario, si la distancia es mayor a 15 centímetros este se apagara.

<p align="center">
<img src="Imágenes/diagrama6.png" width="600" height="600" />
</p>

## Video del reto:

[![Ver video](Imágenes/videocaptura.jpg)](https://youtube.com/shorts/65MpVmByAck)

(Video hecho por Enrique Diego Noguera)


## Cabe aclarar:

**Los siguientes retos no dirigidos no fueron creados por mi, fueron creados por Lorenzo Manuel Latorre Martínez.**

# 6.1 Reto no dirigido numero 2

En este reto debemos de diseñar, montar y programar sistema que permita controlar la luminosidad de dos ledes según la distancia que obtengamos con un sensor ultrasónico.

## Imagen del programa

<p align="center">
<img src="Imágenes/programa1.jpg" width="500" height="500" />
</p>
(codigo creado por Lorenzo Manuel Latorre Martínez)

## Explicación del programa

Lo primero se definen los pines del **sensor ultrasónico** y el **diodo led** además de las variables necesarias para almacenar valores.

En el **void setup** se inicia la comunicación serie a 9600 baudios y se configura el **diodo led** como salida.

Al empezar el **void loop** agarramos la distancia que recibimos con el **sensor ultrasónico** en un rango de centímetros y se mapean los valores a una distancia **0 a 40 cm** a un valor desde el **255 al 0**, haciendo que el diodo led brille más cuanto más cerca esté el objeto. Le asignamos el valor mapeado a el **diodo** para su brillo, y también escribir el valor en el monitor serie para comprobar si la información es correcta manualmente, y finalmente esperamos 100 milisegundos.

**Cabe aclarar que a este código le falta el segundo diodo que pedía el enunciado del reto no dirigido en la tarea de classroom**

# 6.2 Reto no dirigido numero 3

El objetivo de este reto es añadir un potenciómetro para elegir la distancia a la que se activa el LED. Al girarlo, se cambia el límite de proximidad que recibe el sensor ultrasonico.

## Imagen del programa

<p align="center">
<img src="Imágenes/programa2.jpg" width="600" height="600" />
</p>
(codigo creado por Lorenzo Manuel Latorre Martínez)

## Explicación del programa

Lo primero se definen los pines del **sensor ultrasónico**, el **diodo led** y el **potenciometro** además de las variables necesarias para almacenar valores

En el **void setup** se inicia la comunicación serie a 9600 baudios y se configura el **diodo led** como salida.

Al empezar el **void loop** leemos el valor del **potenciómetro** mediante **analogRead** y se mide la distancia que recibe el **sensor ultrasónico**. Mapeamos el valor recibimos del potenciómetro desde el **0 al 1023** a un rango entre **0 y 40** que será la cantidad en centímetros que también mandaremos al monitor serie. Con un condicional **if** detectamos si la distancia es menor a el limite que hemos establecido nosotros mismos con el potenciómetro, si es menor este encenderá el diodo led, si es mayor este se apagara. 

# 7. Servomotor

En este reto trata sobre hacer que un **servomotor** se mueva poco a poco. En este caso, este primero se establece a **0** grados, después a **90** y después a **180** con una separación de **delay** de **1000** milisegundos, y al acabar el **loop** este vuelva a hacerlo.

Un **servomotor** es un actuador que cambia su posicion en un movimiento rotorio.
**<Servo.h>** Es la librería del servomotor.

## Código

<p align="center">
<img width="610" height="506" alt="image" src="https://github.com/user-attachments/assets/8052eafb-aee4-49bc-91c0-5fc55b373732" />
</p>

**#include <Servo.h>** Incluye la librería necesaria para controlar el servomotor.

**Servo hombro** Crea la variante que permitirá controlar el servomotor llamado hombro.

**int pinhombro = 3** Indica que el servomotor está conectado al **pin 3**.

**int grados** Declara una variable para guardar los grados de giro del servomotor.

En el **void setup()** se inicia la comunicación serie a **9600 baudios** y se configura el **pin 3** como salida.

**hombro.attach(pinhombro)** Conecta el servomotor al pin indicado para poder controlarlo.

En el **void loop()** El servomotor gira primero a **0°**, después a **90°** y finalmente a **180°**, esperando 1000 milisegundos entre cada movimiento.

Este proceso se repite continuamente, haciendo que el servomotor se mueva entre esas tres posiciones.

## Diagrama

<p align="center">
<img width="370" height="1643" alt="Sin título (1)" src="https://github.com/user-attachments/assets/b8bcba17-54f7-4e8f-9a34-884f3b1e6d95" />
</p>

## Montaje en Tinkercad

<img width="749" height="504" alt="image" src="https://github.com/user-attachments/assets/d489497f-9d7a-4ce4-9055-c20d52e6e073" />

[![Ver vídeo](https://img.youtube.com/vi/-4svZsZGNGY/0.jpg)](https://www.youtube.com/watch?v=-4svZsZGNGY)

# 7.1 Reto no dirigido 4

El objetivo es igual que en el 7, donde se trata sobre hacer que un **servomotor** se mueva poco a poco, pero en este caso se debe de mover mediante un **for**.

El **for** es una estructura de repetición que permite ejecutar un bloque de código varias veces. Se utiliza indicando una condición y y cómo va cambiando la variable en cada repetición.

## Codigo

<img width="419" height="416" alt="image" src="https://github.com/user-attachments/assets/833897e6-e690-4d36-a55a-cbcf056e059f" />

**#include <Servo.h>** Incluye la librería necesaria para controlar el servomotor.

**Servo hombro** Crea una variable llamado hombro para manejar el servomotor.

**int pinhombro = 3** Indica que el servomotor está conectado al **pin 3** de Arduino.

**int grados** Declara una variable que almacena los grados de giro.

En **void setup()** se inicia la comunicación serie a 9600 baudios y se conecta el servomotor al pin 3.

El primer bucle **for** hace que el servomotor gire progresivamente desde **0°** hasta **180°**, aumentando un grado cada vez.

El segundo bucle for hace que vuelva desde **180°** hasta **0°**, disminuyendo un grado cada vez.

**delay(20)** establece una pausa de 20 milisegundos entre cada movimiento, haciendo que el giro sea más suave. Todo el proceso se repite continuamente.

## Diagrama

<img width="891" height="722" alt="Sin título (2)" src="https://github.com/user-attachments/assets/4efde25c-c505-45bf-b7a8-04f5c844124e" />

## Montaje en Tinkercad

<img width="784" height="539" alt="image" src="https://github.com/user-attachments/assets/02cd0aed-7565-4dbc-9b1d-9a2c9de97df7" />

[![Ver vídeo](https://img.youtube.com/vi/Rgc8uHjP4hA/0.jpg)](https://www.youtube.com/watch?v=Rgc8uHjP4hA)

# 7.2 Reto no dirigido 5

En este reto el objetivo era hacer girar un **servomotor** gracias a un **potenciómetro**, cada vez que girabas el **potenciómetro** el valor recibido seria mapeado a valores entre **0 y 180** para aplicarlo a el **servomotor** indicado.

## Codigo

<img width="407" height="416" alt="image" src="https://github.com/user-attachments/assets/ae18eecb-8e80-4438-a735-8d3154cdcd50" />

**#include <Servo.h>** Incluye la librería necesaria para controlar el servomotor.

**Servo Servo** Crea un objeto llamado Servo para manejar el servomotor.

**int potenciometro = A0** Indica que el potenciómetro está conectado a la entrada analógica A0.

int **valor y int rotacion** Declaran variables para guardar el valor del potenciómetro y los grados de giro.

En **void setup()**, se conecta el servomotor al **pin 3** y se inicia la comunicación serie a **9000** baudios.

**analogRead(potenciometro)** Lee el valor que envía el potenciómetro, entre **0 y 1023.**

**map(valor, 0, 1023, 0, 180)** Convierte ese valor en un ángulo de giro entre **0° y 180°.**

**Servo.write(rotacion)** Hace que el servomotor gire según la posición del potenciómetro.

## Diagrama

<img width="493" height="879" alt="Sin título (3)" src="https://github.com/user-attachments/assets/b5725505-7b9a-491e-984c-69e4e7cffa3f" />

## Montaje en tinkercad

<img width="813" height="500" alt="montaje servo potenciometro" src="https://github.com/user-attachments/assets/a0e4b2d9-9a64-4d55-91e7-70d2b1288e5c" />

[![Ver vídeo](https://img.youtube.com/vi/0fXt_40QbUA/0.jpg)](https://www.youtube.com/watch?v=0fXt_40QbUA)

# 7.3 Reto no dirigido 6

En este reto el objetivo era hacer girar un **servomotor** gracias a un **motor ultrasónico**, donde este calcularia la distancia recibida y mapear esos valores aun rango de **0 a 180** que se podría aplicar a este **servomotor** ya mencionado.

## Codigo

<img width="320" height="485" alt="image" src="https://github.com/user-attachments/assets/260bfbbb-ff74-424e-862f-34c0920f0d89" />

Se incluyen las librerías **Servo.h** y **Ultrasonic.h.**

Se crea la variable **Servo** para el **servomotor**.

Se definen los pines **TRIG** para el **12** y **ECHO** para el **11** del sensor ultrasónico.

Se declaran las variables para guardar la distancia y el valor.

Se configura el sensor ultrasónico con los pines indicados.

En **void setup()**, se conecta el servomotor al pin 3 y se inicia la comunicación serie a **9600 baudios**.

En el **void loop()** se mide la distancia con el **sensor ultrasónico.**

La distancia se convierte en un valor de **0 a 180** mediante mapeado y se muestra en el monitor serie.

Finalmente, el **servomotor** gira según el valor calculado y el proceso se repite continuamente.

## Diagrama 

<img width="493" height="939" alt="Sin título (4)" src="https://github.com/user-attachments/assets/2664bcaf-6ee1-4669-a67c-9538fde26628" />

## Video

[![Ver vídeo](https://img.youtube.com/vi/p1TEmQbbqbo/0.jpg)](https://www.youtube.com/watch?v=p1TEmQbbqbo)
