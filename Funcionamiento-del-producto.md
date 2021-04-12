# Módulos de funcionamiento del producto

Para el desarrollo del Lighting Dancer se implementaron distintos módulos o etapas en el circuito electrónico que en operación conjunta con el microcontrolador garantizan la multifuncionalidad del producto bajo el completo control del usuario. 
 
## Índice de contenidos
* [Módulo de Feedback](#item1)
* [Módulo de detección de frecuencias](#item2)
* [Módulo de protección de temperatura](#item3)
* [Regulador de Voltaje](#item4)

--- 
<a name="item1"></a>
### Módulo de Feedback
 
Esta etapa consta de la implementación de una máquina de estados para alternar todas las posibilidades de control de la iluminación de los NeoPíxeles, que se seleccionan mediante un botón pulsante y para indicar la modalidad se procede al encendido de LEDs de 10mm, simbolizando en binario el número del estado correspondiente, como se muestra en la Fig. 1.

<img src="https://github.com/annacafaro/PG7232_Sprint3_Grupo3/blob/main/images/circuito_feedback.PNG" alt="drawing" width="500"/> <img src="https://github.com/annacafaro/PG7232_Sprint3_Grupo3/blob/main/images/estados_feedback.png" alt="drawing" width="500"/>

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
 
Con el objetivo de que los NeoPíxeles se enciendan y se apaguen al ritmo de la música es necesario diseñar una etapa de filtrado de la señal de audio, para ello se desarrolló un circuito analógico de tres etapas independientes que permiten detectar una frecuencia de cada banda (bajas, medias, altas). A partir de la siguiente ecuación, por convención de diseño se determinó el valor de los capacitores requeridos para cada uno de los circuitos en función de la frecuencia deseada. 

f = 1/(2&pi;RC) -> C = 1/(2&pi;Rf)

Las frecuencias seleccionadas fueron: 16 Hz para la banda de frecuencias bajas, 1 kHz para la banda de frecuencias medias y 3 kHz para la banda de frecuencias altas. Así, se obtuvieron los valores de los capacitores necesarios y se buscó el valor comercial más cercano para la implementación en la simulación, siendo: 10.000 pF, 150 pF y 50 pF, respectivamente. Así, de esta manera, el producto posee un selector de frecuencias. 

<img src="https://github.com/annacafaro/PG7232_Sprint3_Grupo3/blob/main/images/circuito_deteccion_frec.PNG" alt="drawing" width="800"/>

Figura 2: Circuito de detección de las bandas de frencuencia. 
 
[Subir](#top)
 

<a name="item3"></a>
### Módulo de protección de temperatura
 
Se requiere de la implementación de una etapa de protección del sistema por sobrecalentamiento, de esta manera, se desarrolló un circuito de protección de temperatura. Se compone por la detección de los cambios de temperatura por el termistor NTC de 20 kOhms, como se muestra en la Fig. 3.

<img src="https://github.com/annacafaro/PG7232_Sprint3_Grupo3/blob/main/images/circuito_protec_temp.png" alt="drawing" width="500"/> 
        
Figura 3: Circuito de protección de temperatura.
 
[Subir](#top)

 
<a name="item4"></a>
### Regulador de Voltaje
 
Los circuitos de protección de temperatura y de detección de frecuencias requieren de una alimentación de 5 V y 9 V, repectivamente. Además, considerando  que la alimentación del sistema es de 110 V/60 HZ AC, es necesario adaptar la corriente de entrada al sistema y regular los voltajes de alimentación para cada etapa; por lo que, se implementó el circuito mostrado en la Fig. 4. 

<img src="https://github.com/annacafaro/PG7232_Sprint3_Grupo3/blob/main/images/circuito_regulador.png" alt="drawing" width="800"/>     
 
Figura 4: Circuito de regulación de voltaje.
 
[Subir](#top)

---
Volver al [ReadMe](https://github.com/annacafaro/PG7232_Sprint3_Grupo3/blob/main/README.md)
