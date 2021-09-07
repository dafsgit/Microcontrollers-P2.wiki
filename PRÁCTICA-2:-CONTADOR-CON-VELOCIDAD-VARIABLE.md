# **Resumen**
A lo largo de esta práctica se desarrolló un programa que permitía visualizar un contador de 9 a 0 en un display de 7 segmentos, basado en microcontrolador. Este contador permitía usar cinco distintas velocidades, las cuales (en segundos) serían de 0.1, 0.5, 1, 5 y 10. 

Además de esto, se debía incluir la presencia de 5 leds que ayudarían a indicar la velocidad seleccionada, de forma que, al tener ese led activo, este parpadearía a la misma velocidad a la que corresponde. La implementación de todo esto con el objetivo de familiarizarse y trabajar con la presencia de _delays_ que provocan retraso al ejecutar un sistema.

De acuerdo con nuestra implementación, al momento de conectar el circuito a la corriente, lo primero que visualizaríamos es el conteo en el estado (velocidad) default, es decir, a 1 segundo. Para cambiar entre velocidades nos apoyaríamos con 2 _push button_, el de la izquierda para decrementar la velocidad y el de la derecha para aumentarla. Al llegar a alguna de las velocidades de los extremos y querer “sobrepasar” el límite, la velocidad regresaría a Default. 

Para conseguir los tiempos esperados necesitábamos una base de tiempo, la cual fue de 100ms, considerando que era el común divisor más optimo para trabajar. Una de las instrucciones principales para obtener este tiempo fue _NOP_, con la cual se gastaban ciclos de reloj sin operar. A partir de esto, para los demás tiempos esta base fue útil de forma que ejecutando esta función determinado número de veces, nos daría el tiempo esperado. Por tomar un ejemplo, al determinar la velocidad default (1s), la función de velocidad ejecutaría 10 veces la función de la base de 100 ms. De esta forma, al probarlo en _Proteus_ comprobamos el correcto funcionamiento del contador de forma simulada. Posteriormente se implementó en el microcontrolador para realizar mediciones físicas con ayuda del osciloscopio. Al medir el periodo de la señal, comprobamos que a pesar de que sí tenía cierto _delay_ en cada velocidad, los tiempos eran bastante aproximados a lo esperado.


# **Conceptos básicos**

### _Señal de reloj_
Señal binaria que sirve para coordinar las acciones de un circuito, para el caso del microcontrolador PIC18f4550 contamos con ciclos de 4MHz.

### _Instrucción NOP_
Instrucción de _ensamblador_ que realiza un simple ciclo sin operar.

# **Materiales**
 1) Protoboard: tablero con orificios conectados eléctricamente entre sí en el interior, sirve para el armado de circuitos debido a que se pueden conectar componentes eléctricos y cables.

 2) PIC18F4550: circuito integrado programable capaz de realizar y controlar tareas programadas. 8 Bits, 48 MHz, 32 KB, 2 KB, 40 pines.

 3) 2 push button: componente eléctrico que realiza cierta función al presionarse, puesto que permite o evita el paso de corriente.

 4) Display de 7 segmentos: dispositivo electrónico de visualización, son utilizados para representar números o letras.

 5) Resistencias de 1k ohms: componente eléctrico utilizado para reducir la cantidad de corriente que pasa a través de un conductor.
 
 6) 5 LEDS: diodo emisor de luz.

# **Descripción**
El propósito es hacer un contador con 5 velocidades diferentes:
* Nivel 1: 0.1 segundos
* Nivel 2: 0.5 segundos
* Nivel 3: 1 segundo
* Nivel 4: 5 segundos
* Nivel 5: 10 segundos

Para llevar la cuenta descendiente y repetitiva de 9 a 0, se utilizó un display de 7 segmentos. Por este motivo, el puerto D del PIC18F4550 se asignó como salida, ya que por ahí sale el número correspondiente codificado al display. El contador se controla con dos push buttons, uno para subir de nivel y otro para bajar. Con el propósito de recibir la información de los botones, se usaron RB0 y RB1 como entradas.
Para indicar el nivel de velocidad, se utilizaron 5 LEDs que se encendían y apagaban siguiendo el intervalo de tiempo asignado por nivel, usando el resto del puerto B como salida, esto con el fin de observar en el osciloscopio si los tiempos son precisos.

### _¿Cómo lo hace?_
Primero, se crea una variable llamada `VEL`, que tendrá el número de velocidad actual. Se inicializa con el valor de 3, que es el nivel por default (1 segundo). Después, inicia la cuenta regresiva; esto se logra poniendo de manera secuencial las instrucciones en binario que indican qué segmentos queremos que se iluminen y mandándolos al puerto D. La única etiqueta no comentada es la del caso 9, ya que cuando se llegue a cero, habrá que volver a ella.
```
CASE9:    
    MOVLW b'01101111'
    MOVWF PORTD
    CALL TIMER
;CASE8:
    MOVLW b'01111111'
    MOVWF PORTD
    CALL TIMER    
;CASE7:
...
;CASE1:					
    MOVLW b'00000110'			
    MOVWF PORTD				
    CALL TIMER				
;CASE0:					
    MOVLW b'00111111'			
    MOVWF PORTD				
    CALL TIMER				
    GOTO CASE9				
```
Después de cada escritura al puerto D, hay una llamada a una etiqueta llamada `TIMER`, que primero lee los valores de los botones de incrementar o decrementar la velocidad.
```
BTFSC PORTB, 0
CALL DEC_BUTTON
BTFSC PORTB, 1
CALL INC_BUTTON
```
Si alguno de los dos botones está presionado, llama a etiquetas que contienen la operación correspondiente a la variable de la velocidad, seguido de poner ceros en todo el puerto B (los LEDs), para después llamar a la función `MILIS_100`, que espera 100ms a que se suelte el botón presionado.
```
DEC_BUTTON:
    DECF    VEL, F
    CLRF    PORTB
    CALL MILIS_100			
    RETURN
    
INC_BUTTON:
    INCF    VEL, F
    CLRF    PORTB
    CALL MILIS_100			
    RETURN
```
Cada una de las rutinas anteriores, de ejecutarse, regresan a `TIMER`, que procede a una especie de estructura switch formada con literales y restas para determinar en qué velocidad se encuentra.
```
    MOVF VEL, W			
    SUBLW 0x01				
    BZ	MILIS_100_LED			
    
    MOVF VEL, W			
    SUBLW 0x02				
    BZ 	MILIS_500			
    
    MOVF VEL, W			
    SUBLW 0x03
    BZ	SEG_1
    
    MOVF VEL, W
    SUBLW 0x04
    BZ	SEG_5
    
    MOVF VEL, W
    SUBLW 0x05
    BZ	SEG_10
    
    BRA DEFAULT	
```
Dependiendo del caso que sea verdad, el microcontrolador salta a una rutina específica de intervalo de tiempo. La primera y la base de todas es `MILIS_100`, que justo hace un retardo de 100ms con ayuda de un ciclo e instrucciones NOP (que dejan pasar un ciclo de instrucción sin hacer nada). La instrucción que va antes, se llama sólo en el nivel 1, pues le indica al LED que se cambie de valor en cada número.
```
MILIS_100_LED:
    BTG	PORTB, 3
MILIS_100:
    MOVLW 0xFA		        ; 250*(10+97+1+2)*0.5us	
    MOVWF RETARDO
LOOP:
    NOP
    NOP
...
    NOP
    DECFSZ RETARDO
    GOTO LOOP
    RETURN
```
En los otros niveles (del 2 al 5) se llaman a rutinas que repiten determinadas veces la rutina del nivel 1. El nivel 2, ya que deben ser 0.5s, llama 5 veces al retardo `MILIS_100`, el nivel 3 (1 segundo) lo llama 10 veces, el nivel 4 (5 segundos) lo llama 50 veces y el último nivel (10 segundos) lo llama 100 veces.
```
DEFAULT:
    MOVLW 0x03
    MOVWF VEL
    BRA SEG_1
    
MILIS_500:
    BTG	PORTB, 4
    MOVLW 0x05			; 5*100ms = 500ms
    MOVWF MULTIPLO
LOOP_2:
    CALL MILIS_100
    DECFSZ MULTIPLO
    GOTO LOOP_2
    RETURN

SEG_1:
    BTG	PORTB, 2
    MOVLW 0x10			; 10*100ms = 1s
    MOVWF MULTIPLO
LOOP_3:
    CALL MILIS_100
    DECFSZ MULTIPLO
    GOTO LOOP_3
    RETURN
    
SEG_5:
    BTG	PORTB, 6
    MOVLW 0x32			; 50*100ms = 5s
    MOVWF MULTIPLO
LOOP_4:
    CALL MILIS_100
    DECFSZ MULTIPLO
    GOTO LOOP_4
    RETURN
    
SEG_10:
    BTG	PORTB, 7
    MOVLW 0x64			; 100*100ms = 10s
    MOVWF MULTIPLO
LOOP_5:
    CALL MILIS_100
    DECFSZ MULTIPLO
    GOTO LOOP_5
    RETURN
```

# **Resultados**
El programa se editó en _MPLAB X IDE_ y se programó en lenguaje ensamblador. Sin embargo, se utilizó el software de simulación _Proteus 8 Professional_ para visualizarlo y comprobar su correcto funcionamiento antes de armarlo en físico. Esto gracias a que en _Proteus_ se puede añadir el microcontrolador a un circuito para simular su funcionamiento real.

Para armar el circuito completo se utilizó el PIC18F4550, 7 resistencias de 10K ohms, una de 50 ohms, 5 LEDs, 2 push buttons, un display de 7 segmentos y la representación de una fuente de voltaje de 5V para simular la señal en ALTO.

El esquemático del circuito se ve así:
![](https://github.com/dafsgit/Microcontrollers-P2/blob/main/images/circuito.png)

Una vez que se verificó que los tiempos fueran muy similares a la realidad, el circuito se armó en físico, programando el PIC18F4550 con ayuda del Pickit 3 y MPLAB X IPE. El vídeo del funcionamiento se puede encontrar dando clic [AQUÍ](https://youtu.be/0tVbBQjkvKE).

Por otro lado, en el osciloscopio se verificó la precisión de los tiempos, ya que los LEDs intercambian su estado en cada número. Esto significa que en un número se enciende el LED del nivel correspondiente y cuando cambie al siguiente, se apaga. Así que midiendo el periodo en el osciloscopio, debería dar el doble del intervalo de cada nivel:
* Nivel 1: debería dar 0.2 segundos. El valor real es 222ms, lo cual tiene un porcentaje de error del 11%.
![](https://github.com/dafsgit/Microcontrollers-P2/blob/main/images/n1.jpeg)
* Nivel 2: debería dar 1 segundo. El valor real es 880ms, lo cual tiene un porcentaje de error del 12%.
![](https://github.com/dafsgit/Microcontrollers-P2/blob/main/images/n2.jpeg)
* Nivel 3: debería dar 2 segundos. El valor real es 1.98s, lo cual tiene un porcentaje de error del 1%.
![](https://github.com/dafsgit/Microcontrollers-P2/blob/main/images/n3.jpeg)
* Nivel 4: debería dar 10 segundos. El valor real es 10.8ms, lo cual tiene un porcentaje de error del 8%.
![](https://github.com/dafsgit/Microcontrollers-P2/blob/main/images/n4.jpeg)
* Nivel 5: debería dar 20 segundos. El valor real es 21.6ms, lo cual tiene un porcentaje de error del 8%.
![](https://github.com/dafsgit/Microcontrollers-P2/blob/main/images/n5.jpeg)

Lo que podemos notar, es que el porcentaje de error es más grande en los tiempos menores, no obstante, el mejor tiempo fue el del nivel 3 (1 segundo), que es la velocidad default.

# **Conclusiones**
¿Generaste los retrasos de forma individual? ¿Qué harías si tuvieras que hacer 100 diferentes retrasos?
Menciona algún otro problema presentado y la forma de solucionarlo.

Consideramos que la mejor manera de trabajar los retrasos era a través de elegir una velocidad (retraso) 'base' que pudiéramos repetir un determinado número de veces para generar el resto de las velocidades, esto debido a: evitar generar cada retraso de forma individual ya que esto hubiera generado muchas líneas de código; y por otro lado intentamos implementar como 'base' para cada velocidad la velocidad que le antecedía, sin embargo esto generó un aumento en el nivel de complejidad del programa por lo que decidimos evitar este acercamiento.

Presentamos un poco de problemas con la exactitud de los tiempos, aunque el porcentaje de error no era demaisado alto y logramos encontrar soluciones simples para lidiar con esta problemática. También nos enfrentamos a la dificultad de ponerle un límite al rango de velocidades, esto fue resuelto de manera sencilla con un par de condiciones.
