# Módulos de funcionamiento del producto

Para el desarrollo del Lighting Dancer se implementaron distintos módulos o etapas en el circuito electrónico que en operación conjunta con el microcontrolador garantizan la multifuncionalidad del producto bajo el completo control del usuario. 
 
## Índice de contenidos
* [Módulo de Feedback](#item1)
* [Módulo de detección de frecuencias](#item2)
* [Módulo de protección de temperatura](#item3)
* [Etapa de Feedback por consola](#item4)

--- 
<a name="item1"></a>
### Módulo de Feedback
 
Esta etapa consta de la implementación de una máquina de estados para alternar todas las posibilidades de control de la iluminación de los NeoPíxeles, que se seleccionan mediante un botón pulsante y para indicar la modalidad se procede al encendido de LEDs de 10mm, simbolizando en binario el número del estado correspondiente, como se muestra en la Fig. 1.

<img src="https://github.com/annacafaro/PG7232_Sprint3_Grupo3/blob/main/images/circuito_feedback.PNG" alt="drawing" width="450"/>
<img src="https://github.com/annacafaro/PG7232_Sprint3_Grupo3/blob/main/images/estados_feedback.png" alt="drawing" width="450"/>

Figura 1: Circuito y estados de Feedback

Los estados de iluminación de los LEDs NeoPíxeles son: 
* __Estado 0__: Los LEDs muestran los colores Red (rojo), Green (verde) y Blue (azul), respectivamente para cada tubo, de manera fija. 
* __Estado 1__: Los LEDs se encienden y apagan de manera intermitente a una velocidad baja.
* __Estado 2__: Los LEDs se encienden y apagan de manera intermitente a una velocidad alta.
* __Estado 3__: Los LEDs se encienden y se apagan mediante el control basado en las frecuencias del sonido, considerando las tres bandas (bajas, medias, altas).
* __Estado 4__: Los LEDs se encienden y se apagan mediante el control basado en las frecuencias del sonido bajas, para 16 a 256 Hz. 
* __Estado 5__: Los LEDs se encienden y se apagan mediante el control basado en las frecuencias del sonido medias, para 256 a 2k Hz.  
* __Estado 6__: Los LEDs se encienden y se apagan mediante el control basado en las frecuencias del sonido altas, para 2k a 16k Hz.
* __Estado 7__: La iluminación de los LEDs debende del control basado en el protocolo DMX. 


 
[Subir](#top)
 
<a name="item2"></a>
### Módulo de detección de frecuencias
 
.

<img src="https://github.com/annacafaro/PG7232_Sprint3_Grupo3/blob/main/images/circuito_deteccion_frec.PNG" alt="drawing" width="800"/>
 
[Subir](#top)
 
<a name="item3"></a>
### Módulo de protección de temperatura
 
.

<img src="" alt="drawing" width="200"/>
 
[Subir](#top)
 
<a name="item4"></a>
### Etapa de Feedback por consola
 
.

<img src="" alt="drawing" width="200"/>
 
[Subir](#top)