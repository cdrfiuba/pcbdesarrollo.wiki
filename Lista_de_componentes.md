Lista de componentes
====================

-   | 5-10K1 LDR
-   | C1 1uF
-   | C2 1uF
-   | C3 1uF
-   | C4 1uF
-   | C5 1uF
-   | C6 100nF
-   | C7 100nF
-   | C8 10uF
-   | C9 100nF
-   | C10 10uF
-   | C11 10uF
-   | C12 15p
-   | C13 15p
-   | C14 100nF
-   | C15 100nF
-   | C16 100nF
-   | CONN1 CONN\_14
-   | CONN2 CONN\_14
-   | D1 LED1
-   | D2 LED2
-   | D3 LED3
-   | D4 LED4
-   | D5 ON
-   | J1 DB9
-   | K1 I2C
-   | P1 CONN\_3X2
-   | P2 BATT
-   | P3 CONN\_3
-   | R1 220
-   | R2 220
-   | R3 220
-   | R4 220
-   | R5 1K
-   | R6 220
-   | R7 10k
-   | SW1 PULSADOR
-   | SW2 RESET
-   | U1 MAX232
-   | U2 AVR\_ATMEGA88
-   | U3 7805FIX
-   | U4 7133
-   | X1 18.432Mhz

&gt; | 5-10K1 LDR
Esto es una resistencia cuyo valor cambia en función de la luz que
recibe. En las casas de electronica se las pide como "LDR" (Light Dependent Resistor), el valor es poco seleccionable.

&gt; | CONN1 CONN\_14
&gt; | CONN2 CONN\_14
Estos dos son tiras de pines de 1x14. Comprando una tira de pines
1x40 alcanza para los dos.

&gt; | D5 ON
Es un led más, como los D1 a D4. Este va a estar prendido siempre que
haya tensión.

&gt; | J1 DB9
Este es el conector para el cable usb-serie, se pide como DB9
para impreso, hembra.

&gt; | K1 I2C
Esto es un conector para utilizar con cualquier equipo que trabaje con
I2C, que es un protocolo de comunicación. Esta conectado a los pines
del micro que corresponden al I2C. En este caso se uso una tira de pines de 1x3, que se
podrían sacar del sobrante de los CONN1 y 2.

&gt; | P1 CONN\_3X2
Es una tira de pines de 3x2, en una casa de electronica se pide como tira de pines de 2x40 (supuestamente existen
de 2x10 y 2x20, pero en general las casas no las trabajan).

&gt; | P2 BATT
Esto es un conector molex para enchufar una de las baterías del club.
Son difíciles de conseguir en casas de electrónica, pero se pueden pedir en el club de robotica.

&gt; | P3 CONN\_3
Esto es una tira de pines de 1x3, para seleccionar entre 3.3V y 5V.

&gt; | U2 AVR\_ATMEGA88
 Integrado ATMEGA88 y un zócalo dip28 para utilizarlo en la placa.

&gt; | U3 7805
Integrado 7805 encapsulado TO-220

&gt; | U4 7133
Esto es un regulador 3.3V encapsulado TO-92

&gt; | X1 18.432Mhz
Cristal de 18.432Mhz de bajo perfil.

&gt; Todas las R son de 1/4 W de carbón (5%)
C1 a C5, C8,C10,C11 son electrolíticos de 25V.
El resto de los capacitores son cerámicos.
Los Led D1 a D5 pueden ser de cualquier color (cuadrados o redondos), los de 5mm entran perfecto, y los de 8 no.
