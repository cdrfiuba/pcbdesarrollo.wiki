Usando Arduino
==============

En esta página se explica como configurar el software Arduino para utilizar la placa de desarrollo del Club.
Presume que uno ya conoce cómo instalar y utilizar Arduino y sólo se ocupa de cómo integrar la placa del Club a dicho software.

Instalar Arduino
----------------

Descargamos la última versión de Arduino \[1\] correspondiente a la plataforma que utilizamos (Windows, Linux) y luego instalamos siguiendo las pasos indicados.
LLamaremos @ ARDUINO\_PATH @ al directorio donde se ha instalado el programa. Las rutas indicadas en este tutorial tienen el formato de Linux, pero el mismo procedimiento tiene que andar en Windows.

Agregando la placa del Club
---------------------------

Se debe modificar el archivo @ ARDUINO\_PATH/hardware/arduino/boards.txt @ para agregar la placa del Club.
Se debe agregar el siguiente código al final del archivo:

    ##############################################################

    cdr.name=Placa Club de Robótica w/Atmega88PA

    cdr.upload.protocol=arduino
    cdr.upload.maximum_size=8192
    cdr.upload.speed=115200

    cdr.bootloader.low_fuses=0xef
    cdr.bootloader.high_fuses=0xdf
    cdr.bootloader.extended_fuses=0x00
    cdr.bootloader.path=atmega8
    cdr.bootloader.file=ATmegaBOOT-prod-firmware-2009-11-07.hex
    cdr.bootloader.unlock_bits=0x3F
    cdr.bootloader.lock_bits=0x0F

    cdr.build.mcu=atmega88pa
    cdr.build.f_cpu=8000000UL
    cdr.build.core=arduino
    cdr.build.variant=standard

    ##############################################################

La línea @ cdr.build.f\_cpu=8000000UL @ debe indicar la frecuencia de trabajo del microcontrolador. Si se está utilizando el cristal externo, debemos reemplazar dicho número por 18432000UL.

La línea @ cdr.build.mcu=atmega88pa @ debe indicar el microcontrolador utilizado. Las opciones, dentro de los microcontroladores utilizados en el club, son atmega8/88/88a/88p/88pa.

Definiendo el toolchain
-----------------------

El software Arduino trae todas las herramientas para compilar el programa. De cualquier forma, la versión que trae puede ser un poco antigua. Para hacer que Arduino use las herramientas ya preinstaladas en nuestra computadora, debemos borrar el directorio @ ARDUINO\_PATH/hardware/tools @ (sugerencia: cambiar el nombre del directorio `tools` en lugar de borrarlo).
Es importante recordar que debemos ya tener un toolchain para AVR. En linux esto se consigue instalando los paquetes @ avr-gcc `, ` avr-libc @ y @ avrdude @. En windows se obtiene instalando WinAVR \[2\]

Iniciando un proyecto
---------------------

Al abrir un sketch nuevo, debemos indicar que utilizaremos la placa del Club de Robótica.
Para esto vamos a @ Herramientas ~~&gt; Tarjeta~~&gt; Placa Club de Robótica w/atmega8/88 @

Definición de pines
-------------------

La definición de los pines coincide con la de un atmega8/88
En el archivo @ ARDUINO\_PATH/hardware/arduino/variants/standard/pins\_arduino.h @ se encuentra el siguiente diagrama (ASCIII) que muestra cómo está mapeado cada pin del microcontrolador

    ATMEL ATMEGA8 & 88 & 168 / ARDUINO

                     +-\/-+
               PC6  1|    |28  PC5 (AI 5) o (D 19)
         (D 0) PD0  2|    |27  PC4 (AI 4) o (D 18)
         (D 1) PD1  3|    |26  PC3 (AI 3) o (D 17)
         (D 2) PD2  4|    |25  PC2 (AI 2) o (D 16)
    PWM+ (D 3) PD3  5|    |24  PC1 (AI 1) o (D 15)
         (D 4) PD4  6|    |23  PC0 (AI 0) o (D 14)
               VCC  7|    |22  GND
               GND  8|    |21  AREF
               PB6  9|    |20  AVCC
               PB7 10|    |19  PB5 (D 13)
    PWM+ (D 5) PD5 11|    |18  PB4 (D 12)
    PWM+ (D 6) PD6 12|    |17  PB3 (D 11) PWM
         (D 7) PD7 13|    |16  PB2 (D 10) PWM
         (D 8) PB0 14|    |15  PB1 (D 9) PWM
                     +----+

Por ejemplo, el Led1 en la Placa de Desarrollo está conectado al pin 26 (PC3). Para encenderlo, debemos indicar que esta conectado al Pin 17 (digital).

Cargando el programa
--------------------

Una vez generado y compilado nuestro proyecto, para cargar el programa con el programador del club \[3\], debemos:
1) seleccionar el programador: @ Herramientas ~~&gt; Programador~~&gt; USBtinyISP @
2) usar la opción @ Archivo -&gt; Cargar usando el programador @ o @ Ctrl+Shift+U @

Problemas conocidos
===================

La versión de arduino que se encuentra en los repositorios de ubuntu está desactulizada. Es importante bajar la última versión del soft de la página de Arduino.

Si se intenta cargar el programa con el icono "Cargar" en la barra de herramientas de la interfaz de Arduino, no va a funcionar, ya que eso es para cargar utilizando el bootloader. Hay que elegir la opción de "Cargar utilizando el programador".
------------------------------------------------------------
\[1\] http://arduino.cc/en/Main/Software
\[2\] http://winavr.sourceforge.net/index.html
\[3\] https://labi.fi.uba.ar/proyectos/projects/programador
