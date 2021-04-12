# Componentes del diseño electrónico

Los componentes requeridos para el el módulo de la electrónica del producto y sus respectivas características se detallan a continuación:
* [NeoPíxels WS2812](#item1)
* [Microcontrolador PIC16F1717](#item2)
* [Interruptor pulsante](#item3)
* [MOSFET](#item4)
* [Termistor NTC](#item5)
* [Regulador 7805](#item6)
* [Adaptador de corriente AC/DC](#item7)

---
<a name="item1"></a>
## NeoPíxels WS2812

Los LEDs [WS2812](https://cdn-shop.adafruit.com/datasheets/WS2812.pdf) son de tipo RGB NeoPixel direccionables individualmente, por lo que cuentan con un circuito lógico integrado para controlar el color de cada LED en la secuencia con un único pin digital. Algunas de sus características son:   

* Voltajes de alimentación (Vcc y Vdd): 6.0 a 7.0 V
* Voltaje de alimentación: 3.5 a 5.3 V   
* Corriente de entrada máxima: &plusmn;1 &mu;A
* Frecuencia de operación típica: 800 KHz
* Tiempo de retardo de transmisión: 300 ns   
* Intensidad de iluminación para el color rojo: 550 a 700 mcd    
* Voltaje color rojo: 1.8 a 2.2 V  
* Corriente color rojo: 20 mA   
* Intensidad de iluminación para el color verde: 1100 a 1400 mcd    
* Voltaje color verde: 3.0 a 3.4 V   
* Corriente color verde: 20 mA   
* Intensidad de iluminación para el color azul: 200 a 400 mcd   
* Voltaje color azul: 3.0 a 3.4 V    
* Corriente color azul: 20 mA       
 

Son LEDs de bajo [costo](https://www.digikey.com/en/products/detail/sparkfun-electronics/COM-16347/11630204?utm_source=FindChips&utm_medium=buyNow), además de un bajo voltaje de conducción, baja potencia y larga vida útil, que lo convierte en un producto de bajo impacto al medio ambiente.  

<img src="https://media.digikey.com/Photos/Sparkfun%20Elec%20%20Photos/MFG_COM-16347.jpg" alt="drawing" width="200"/>        

[Subir](#top)        



---
<a name="item2"></a>
## Microcontrolador PIC16F1717

Fabricante: Microchip      
Modelo: PIC16F1717   
[Microcontrolador](https://www.microchip.com/wwwproducts/en/PIC16F1717)  de baja potencia con características:
* Dispone de tres PWM de 16bits con temporizadores independientes para iluminación LED y periféricos centrales independientes. 
* Cantidad de pines: 40
* Voltaje de operación: 1,80 a 5,50 V
* Memoria Flahs programable: 14 KB
* Tamaño de memoria no-volátil: 128B
* Velocidad del CPU: 8 MIPS/DMIPS
* Timers: cuatro de 8-bit o uno de 16-bit
* Conversor Analógico-Digital: 28 canales de 10-bit
* Periféricos de comunicación digital: UART, SPI, I2C
* Dos perífericos de PWM
* Cuatro periféricos de CLC
* Módulo de detección de cruce por cero
* Ambient Temperature Under Bias: -40 a +125 ºC
* Modo de suspensión: 20nA a 1,80V Typ.

<img src="https://www.microchip.com/_images/products/medium/601a865f81532dea0773f35c681d1814.png" alt="drawing" width="200"/>     

Para el proyecto desarrollado se requirió del uso del 18.9% del espacio de la memoria y el tamaño del código es del 10.9% de lo disponibles respectivamente. Además, es importante considerar la relación costo-pines no utilizados, en este caso, se seleccionó este microcontrolador debido a que dispone de la suficiente cantidad de pines con conversores Analógico-Digital, lo que permitió el desarrollo del producto con la cantidad de puertos y canales necesarios para adquirir toda la data.


[Subir](#top)        


---
<a name="item3"></a>
## Interruptor pulsante 

Fabricante: NKK Switches   
Modelo: HP0215AFKP2-S   
   
Interruptor táctil pulsante, de activación superior por orificio pasante y de funcionalidad apagado-mom, es decir, si no se presiona está en estado apagado o abierto, al presionarse entra en estado de encendido; con otras [características](https://www.digikey.com/es/products/detail/nkk-switches/HP0215AFKP2-S/1242036)  adicionales:    
* Fuerza de operacion: 160gf
* Capacidad de contactos según voltaje: 3VA a 28 VCC. 
* Duración mecánica: 500 000 ciclos.  

<img src="https://media.digikey.com/Photos/NKK%20Switches%20Photos/MFG_HP0215AFKP2-S.jpg" alt="drawing" width="200"/>        

La selección de este interruptor es producto de su alta duración mecánica, lo que hace que sea un producto de larga vida útil y que no requiera de reemplazo a corto o mediano plazo, Así como su precio asequible.     

[Subir](#top)        



---
<a name="item4"></a>
## MOSFET

Fabricante: Infineon Technologies
Modelo: BSL215PL6327 

Transistor de tipo FET de dos canales P (doble) de [características](https://www.digikey.com/es/products/detail/infineon-technologies/BSL215PL6327/12118400):
* Voltaje de drenaje a fuente (Vdss): 20 V.
* Corriente de consumo continuo a T=25ºC: 1.5 A.
* Rds On (máx) @ Id, Vgs: 150mOhm a 1.5 A, 4.5 V.
* Potencia máxima: 500 mW.
* Temperatura de operación: -55 a 150 ºC.


<img src="https://media.digikey.com/Photos/Rochester/MFG_SI3443DV.jpg" alt="drawing" width="200"/>         



[Subir](#top)        



---
<a name="item5"></a>
## Termistor NTC

Fabricante: TEWA Sensors LLC
Modelo: TT7-20KC3-1

Sensor de temperatura, tipo termistor NTC, de [características](https://www.digikey.com/es/products/detail/tewa-sensors-llc/TT7-20KC3-1/10264788): 
* Resistencia a temperatura ambiente (T=25ºC): 20 kOhms.
* Tolerancia: &plusmn;1%.
* Temperatura de operación: -40 a 125 ºC.
* Constante Beta 25/75: 3977K ± 1%

<img src="https://media.digikey.com/Photos/TEWA-Sensors-LLC/TT7-100KC3-3.JPG" alt="drawing" width="250"/>   


             
[Subir](#top)        



---
<a name="item6"></a>
## Regulador 7805

Fabricante: ON Semiconductor
Modelo: NCP7805ETG

Regulador de voltaje de [características](https://www.digikey.com/es/products/detail/on-semiconductor/NCP7805ETG/13466572):
* Voltaje de entrada máximo: 35 V. 
* Voltaje de salida: 5 V.
* Corriente de salida: 1 A.
* Caída de voltaje máxima: 2V a 1 A (típico).

<img src="https://media.digikey.com/Renders/On%20Semi%20Renders/TO-220-3.jpg" alt="drawing" width="200"/>                

Se seleccionó esté regulador de voltaje para poder asignar los voltajes requeridos para la alimentación del circuito de protección de temperatura (5 V) y el circuito de detección de frecuencias (9 V). 


[Subir](#top)          
       



---
<a name="item8"></a>
## Adaptador de corriente AC/DC
   

[Adaptador](https://www.cablepelado.es/alimentador-9v-1a-negro?gclid=Cj0KCQjw38-DBhDpARIsADJ3kjlwsJNt6a0-jNpe05F_2NxXRtOGdrKagCgCaM0sm4s0xvT0QWRpx8AaAghjEALw_wcB) de corriente AC-DC:

* Entrada: AC 100 – 240 V, 50 – 60 Hz.
* Salida: 9 V, 1000 mA

<img src="https://www.cablepelado.es/intranet/inventario/imagenes/alimentador-9v-1a.jpg" alt="drawing" width="200"/>     




       
[Subir](#top)              
    



---
Volver al [ReadMe](https://github.com/annacafaro/PG7232_Sprint3_Grupo3/blob/main/README.md)




