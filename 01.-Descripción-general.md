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

* Seleccionar fácilmente (pulsadores Up/Down) el efecto que queremos. Habrá que sustituir los interruptores por un par de pulsadores de pie, y un circuito que genere secuencialmente las combinaciones necesarias para cada programa/efecto.
* Guardar los presets de cada efecto, es decir, poder guardar -y recuperar, evidentemente- los valores de los potenciómetros -que modulan el funcionamiento de los efectos- que queremos en cada momento. Obviamente, nos tendremos que olvidar de los potenciómetros y emularlos de alguna otra forma.
* Poder controlar el nivel de señal a la entrada del FV-1 y a su salida. También deberíamos poder guardar los ajustes de estos niveles junto con los otros presets y recuperarlos a nuestro gusto.
* Poder controlar el nivel de mezcla dry/wet de la señal. La señal "dry" es la señal original, sin procesar. La señar "wet" es la señal una vez procesada y modificada por el DSP. En muchos efectos interesa usar una señal que combine ambos tipos de señal (ni sólo la señal modificada, ni la original, sino una mezcla de ambas). Además de controlar el nivel de mezcla, éste deberá poder ser guardado y recuperado como un preset más.
* Poder ver en todo momento lo que estamos haciendo y el efecto que estamos usando, lo cual implica tener una pantalla que nos dé toda la información necesaria.
* Ya puestos a pedir, nos gustaría poder modificar fácilmente el contenido de la memoria externa del FV-1 para experimentar con nuevos efectos, poder guardar en una tarjeta de memoria nuestros presets y/o programas, etc...

Para todo lo anterior necesitaremos un circuito basado en microcontrolador. Arduino sería la primera opción en la que pensar, dado lo sencillo de su programación. Sin embargo, con todos los requisitos que nos hemos puesto es posible que un Arduino se nos quede pequeño (por líneas de entrada, por potencia de procesamiento, por cantidad de memoria, etc...), y por lo tanto dejaremos esta decisión abierta por el momento, hasta que tengamos claro todo lo que necesitamos. Sea cual sea la solución adoptada (Arduino, ESP, STM32, PIC ...) tendrá que ser algo accesible a un aficionado (nada de soluciones profesionales).
