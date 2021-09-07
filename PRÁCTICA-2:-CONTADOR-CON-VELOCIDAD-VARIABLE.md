# **Resumen**

# **Conceptos básicos**
### _Lenguaje ensamblador_
Lenguaje de bajo nivel que constituye una representación directa del _código máquina_ legible para personas. Es un código escrito para ser utilizado en microprocesadores.

### _PIC18F4550_
Es un circuito integrado programable capaz de poder realizar y controlar tareas en repetidas veces. El MCU cuenta con 8 Bits, 48 MHz, 32 KB, 2 KB, 40 Pines y pertenece a la familia de microcontroladores PIC18 de _Microchip_.

### _MPLAB X IDE_
Editor IDE gratuito destinado para desarrollar, configurar, depurar y calificar diseños integrados para la mayoría de los microcontroladores, microprocesadores y controladores de señales digitales de Microchip.

### _Proteus Design Suite_
Software de captura de esquemas, simulación y auto-ruteado, capaz de simular en tiempo real sistemas completos basados en microcontrolador.

# **Materiales**
 1) Protoboard: tablero con orificios conectados eléctricamente entre sí en el interior, sirve para el armado de circuitos debido a que se pueden conectar componentes eléctricos y cables.

 2) PIC18F4550: circuito integrado programable capaz de realizar y controlar tareas programadas. 8 Bits, 48 MHz, 32 KB, 2 KB, 40 pines.

 3) 2 push button: componente eléctrico que realiza cierta función al presionarse, puesto que permite o evita el paso de corriente.

 4) Display de 7 segmentos: dispositivo electrónico de visualización, son utilizados para representar números o letras.

 5) Resistencias de 1k ohms: componente eléctrico utilizado para reducir la cantidad de corriente que pasa a través de un conductor.
 
 6) 5 LEDS: diodo emisor de luz.

# **Descripción**

### _¿Cómo lo hace?_


# **Resultados**

# **Conclusiones**
¿Generaste los retrasos de forma individual? ¿Qué harías si tuvieras que hacer 100 diferentes retrasos?
Menciona algún otro problema presentado y la forma de solucionarlo.

Consideramos que la mejor manera de trabajar los retrasos era a través de elegir una velocidad (retraso) 'base' que pudiéramos repetir un determinado número de veces para generar el resto de las velocidades, esto debido a: evitar generar cada retraso de forma individual ya que esto hubiera generado muchas líneas de código; y por otro lado intentamos implementar como 'base' para cada velocidad la velocidad que le antecedía, sin embargo esto generó un aumento en el nivel de complejidad del programa por lo que decidimos evitar este acercamiento.

Presentamos un poco de problemas con la exactitud de los tiempos, aunque el porcentaje de error no era demaisado alto y logramos encontrar soluciones simples para lidiar con esta problemática. También nos enfrentamos a la dificultad de ponerle un límite al rango de velocidades, esto fue resuelto de manera sencilla con un par de condiciones.
