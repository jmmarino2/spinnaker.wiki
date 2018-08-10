Como ya hemos comentado en la introducción, el corazón de este pedal multiefectos será el circuito integrado FV-1 de Spin Semiconductor.

Este integrado es lo que podríamos llamar un DSP-on-a-chip. Es un circuito que incluye todo lo necesario para poder recibir una señal analógica de entrada (en realidad dos, ya que es estéreo), muestrearla, procesarla y modificarla a nuestro gusto, y volver a generar la señal analógica (estéreo, recordemos) resultante de todo lo anterior.

La gran ventaja y sencillez de este integrado es que no tenemos que diseñar cada parte del procesamiento (conversión -ADC-, procesado -DSP- y reconstrucción -DAC-) porque ya viene todo incluido. Tan solo tenemos que poner un cristal de cuarzo, unos cuantos condensadores a la entrada y a la salida para eliminar niveles de continua, y poco más.

De hecho, podríamos hacer un pedal multiefectos con sólo el FV-1, porque además de todo lo anterior, la forma de interactuar con él es muy sencilla:

* La selección del efecto a aplicar se realiza mediante 3 líneas de entrada que permiten escoger entre 8 efectos posibles.
* El propio circuito integrado viene ya con 8 programas (efectos) grabados de fábrica.
* Usando una línea de entrada más, podemos hacer que el FV-1 utilice, en lugar de los programas de fábrica, programas diseñados por el usuario (nosotros) y cargados en memorias externas. El FV-1 utiliza como lenguaje de programación un ensamblador pensado para el procesamiento de señal y adaptado a la arquitectura interna del integrado. Spin Semiconductor nos proporciona el compilador para que podamos traducir ese lenguaje en las instrucciones que finalmente cargará el chip.
* El FV-1 tiene además tres entradas analógicas que se utilizan como parámetros de entrada para poder modular el funcionamieto de los efectos y poder así, por ejemplo, cambiar la frecuencia de un vibrato, el tiempo de retardo de un delay, etc...

Es decir, que con el FV-1, tres interruptores (cuatro, si queremos usar memorias externas), y tres potenciómetros, ya podríamos montarnos un circuito usable con el que probar nuestros primeros efectos.

Pero claro, lo que nos gusta es complicarnos la vida, así que no puede quedarse ahí la cosa. No podemos estar retocando tres potenciómetros y controlando cuatro interruptores en medio de una pieza. Lo que queremos es un pedal que sea usable, y eso supone que debemos ser capaces de cambiar de efectos con el pie, guardar y recuperar configuraciones, etc...

Por lo tanto hay que añadir una parte de control que nos permita:

Seleccionar fácilmente (pulsadores Up/Down) el efecto que queremos.
Guardar presets de cada efecto, es decir, poder guardar -y recuperar, evidentemente- los valores de los potenciómetros que queremos en cada momento. Obviamente, nos tendremos que olvidar de los potenciómetros y emularlos de alguna otra forma.
