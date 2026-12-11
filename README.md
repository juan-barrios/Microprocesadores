# Microprocesadores — PIC16F887 · C (XC8) · MPLAB X · Proteus

![C](https://img.shields.io/badge/lenguaje-C%20(XC8%203.10)-A8B9CC?logo=c&logoColor=white)
![PIC16F887](https://img.shields.io/badge/MCU-PIC16F887-E31937?logo=microchip&logoColor=white)
![MPLAB X](https://img.shields.io/badge/IDE-MPLAB%20X-E31937)
![Proteus](https://img.shields.io/badge/simulación-Proteus-1F6FB2)
![Índice automático](https://img.shields.io/badge/índice-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)

**15 prácticas y 2 proyectos de sistemas embebidos en C sobre el microcontrolador PIC16F887: desde encender un LED hasta un elevador de 6 pisos controlado por una máquina de estados con interrupciones de temporizador.**

- **Periféricos del microcontrolador:** puertos digitales, interrupciones externas, ADC de varios canales, Timer0, Timer1, Timer2, PWM por hardware (CCP) y por software, y comunicación serial EUSART entre dos PIC.
- **Dispositivos externos:** LEDs, matriz LED 8×8, displays de 7 segmentos multiplexados, LCD 16×2 con caracteres propios, teclado matricial 4×4, joystick, motor DC con puente H y servomotor.
- **Cada trabajo** se simuló en Proteus y se armó en protoboard; su README incluye el objetivo, los materiales, capturas de la simulación, fotos del circuito real y conclusiones.

<p align="center">
  <img src="https://github.com/user-attachments/assets/922bf021-ac84-4967-9720-e630e9259300" alt="Diagrama en Proteus del simulador de elevador: PIC16F887 con LCD 16x2, teclado matricial 4x4 y seis LEDs de piso" width="760">
  <br>
  <sub>Simulación en Proteus del proyecto final: un PIC16F887 controla un LCD 16×2, un teclado matricial 4×4 y seis LEDs que indican el piso actual.</sub>
</p>

> Prácticas y proyectos del curso **Microprocesadores** · Ingeniería Biomédica. Trabajo en equipo de dos personas; cada README incluye las conclusiones de ambos.

## Contenido

- [En funcionamiento](#en-funcionamiento)
- [Proyecto destacado: simulador de elevador](#proyecto-destacado-simulador-de-elevador)
- [Qué demuestra cada trabajo](#qué-demuestra-cada-trabajo)
- [Aspectos técnicos destacados](#aspectos-técnicos-destacados)
- [Índice de prácticas y proyectos](#índice-de-prácticas-y-proyectos)
- [Herramientas y hardware](#herramientas-y-hardware)
- [Cómo compilar](#cómo-compilar)
- [Cómo simular en Proteus](#cómo-simular-en-proteus)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Índice automático con GitHub Actions](#índice-automático-con-github-actions)

## En funcionamiento

Algunas de las prácticas y proyectos en funcionamiento. El README de cada trabajo tiene más capturas de Proteus, fotos del armado y animaciones.

<table>
  <tr>
    <td align="center" width="33%">
      <img src="https://github.com/user-attachments/assets/69f6201c-55f5-4e3b-8850-a72897ec1db1" alt="Personaje en un LCD 16x2 que se mueve con un joystick, cruza los bordes y salta al presionar un botón" height="300"><br>
      <a href="proyectos/01-videojuego-joystick.X"><b>Videojuego con joystick</b></a><br>
      <sub>ADC de dos canales, velocidad según la posición del joystick</sub>
    </td>
    <td align="center" width="33%">
      <img src="https://github.com/user-attachments/assets/8800e6ac-6984-4d57-827a-7902bc2cbcd0" alt="Calculadora en un LCD 16x2 que muestra una operación escrita con el teclado matricial y su resultado con dos decimales" height="300"><br>
      <a href="practicas/12-teclado-matricial-calculadora.X"><b>Calculadora con teclado 4×4</b></a><br>
      <sub>Escaneo de filas y columnas, resultado con dos decimales</sub>
    </td>
    <td align="center" width="33%">
      <img src="https://github.com/user-attachments/assets/45d36a7d-80c1-472a-8745-acc8b8512908" alt="Motor DC que cambia de velocidad con un potenciómetro e invierte su giro al presionar un botón" height="300"><br>
      <a href="practicas/13-motor-dc-puente-h.X"><b>Motor DC con puente H</b></a><br>
      <sub>Velocidad por PWM y cambio de sentido con un botón</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/5eb48d91-3346-4129-91ae-f6bf353d5ca0" alt="Servomotor cuyo eje sigue en tiempo real el giro de un potenciómetro" width="260"><br>
      <a href="practicas/14-servomotor.X"><b>Servomotor</b></a><br>
      <sub>Pulsos generados con Timer1, ángulo controlado por potenciómetro</sub>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/64c40358-8773-4d52-8c5b-7c89ae03c43b" alt="Dos LEDs que cambian de brillo de forma independiente, uno con PWM por hardware y otro por software" width="260"><br>
      <a href="practicas/11-pwm-hardware-y-software.X"><b>PWM por hardware y software</b></a><br>
      <sub>CCP1 + Timer2 contra interrupciones de Timer1</sub>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/5747922b-3a9c-4893-b9b2-df6767607993" alt="Dos PIC16F887 comunicados por EUSART: un botón en el emisor enciende un LED en el receptor" width="260"><br>
      <a href="practicas/15-comunicacion-eusart.X"><b>Comunicación entre dos PIC</b></a><br>
      <sub>EUSART a 9600 baudios, emisor y receptor</sub>
    </td>
  </tr>
</table>

---

## Proyecto destacado: simulador de elevador

📁 [`proyectos/02-simulador-elevador.X`](proyectos/02-simulador-elevador.X)

Simula un elevador de **6 pisos**. El usuario pide pisos con un teclado matricial 4×4; el LCD muestra el piso actual, el piso objetivo y el estado (con flechas ↑ ↓ dibujadas como caracteres propios del LCD), y un LED por piso indica dónde está la cabina.

<p align="center">
  <img src="https://github.com/user-attachments/assets/c51abb94-2463-4321-a420-dad0d53d1283" alt="Simulador de elevador funcionando: el LCD muestra piso actual, piso objetivo y estado mientras los LEDs indican el piso" width="480">
</p>

El programa está organizado como una **máquina de estados finitos dirigida por eventos**:

```mermaid
stateDiagram-v2
    [*] --> EnEspera
    EnEspera --> Procesando: petición de piso
    Procesando --> Subiendo: objetivo arriba
    Procesando --> Bajando: objetivo abajo
    Procesando --> AbriendoPuertas: objetivo = piso actual
    Subiendo --> AbriendoPuertas: llega al objetivo o a un piso pedido
    Bajando --> AbriendoPuertas: llega al objetivo o a un piso pedido
    AbriendoPuertas --> PuertaAbierta: 0.5 s
    PuertaAbierta --> CerrandoPuertas: 2 s
    CerrandoPuertas --> Procesando: quedan peticiones
    CerrandoPuertas --> EnEspera: sin peticiones
```

- **Base de tiempo con Timer1:** con F<sub>osc</sub> = 8 MHz y preescalador 1:8, Timer1 cuenta cada 4 µs; una precarga de 40 536 produce una interrupción cada **100 ms**. Los tiempos del elevador (1 s entre pisos, 0.5 s abriendo, 2 s abierta, 0.5 s cerrando) se expresan en esos ticks.
- **Interrupción corta:** la rutina de interrupción solo recarga el temporizador y suma un tick pendiente; toda la lógica corre en el lazo principal, que convierte teclas y ticks en eventos (`EVENT_FLOOR_REQUEST`, `EVENT_TIMER_TICK`).
- **Cola de peticiones:** un arreglo guarda los pisos pedidos; mientras se mueve, el elevador se detiene en cualquier piso pedido que encuentre en el camino.
- **Teclado sin rebotes repetidos:** el escaneo pone una fila en bajo a la vez, lee las columnas con las resistencias pull-up internas del puerto B y solo reporta una tecla cuando cambia de suelta a presionada.
- **LCD eficiente:** la pantalla se redibuja solo cuando cambia el estado o el piso, no en cada vuelta del lazo.

## Qué demuestra cada trabajo

| Tema | Trabajos |
|---|---|
| Puertos digitales y lógica de E/S | [P1 LEDs](practicas/01-puertos-digitales-leds.X), [P3 7 segmentos](practicas/03-display-7-segmentos.X), [P4 contador con botones](practicas/04-contador-con-botones.X) |
| Multiplexación de displays | [P2 matriz LED 8×8](practicas/02-matriz-led-8x8.X), [P5 display de 4 dígitos](practicas/05-interrupciones-externas.X) |
| Interrupciones externas (INT/RB0) | [P5](practicas/05-interrupciones-externas.X), [P6](practicas/06-display-lcd.X), [P7](practicas/07-convertidor-adc.X), [P8](practicas/08-adc-multicanal.X) |
| LCD 16×2 y caracteres propios | [P6](practicas/06-display-lcd.X) y todos los trabajos con LCD |
| Convertidor analógico-digital (ADC) | [P7 un canal](practicas/07-convertidor-adc.X), [P8 dos canales](practicas/08-adc-multicanal.X), [Proyecto 1 joystick](proyectos/01-videojuego-joystick.X) |
| Temporizadores sin retardos bloqueantes | [P9 reloj con Timer0](practicas/09-timer0-reloj.X), [P10 reloj con Timer1](practicas/10-timer1-reloj.X), [Proyecto final](proyectos/02-simulador-elevador.X) |
| PWM por hardware (CCP + Timer2) y por software | [P11 brillo de LEDs](practicas/11-pwm-hardware-y-software.X), [P13 motor DC](practicas/13-motor-dc-puente-h.X) |
| Control de actuadores | [P13 motor DC con puente H](practicas/13-motor-dc-puente-h.X), [P14 servomotor](practicas/14-servomotor.X) |
| Lectura de teclado matricial | [P12 calculadora](practicas/12-teclado-matricial-calculadora.X), [Proyecto final](proyectos/02-simulador-elevador.X) |
| Comunicación serial (EUSART) | [P15 dos PIC16F887](practicas/15-comunicacion-eusart.X) |
| Máquina de estados dirigida por eventos | [Proyecto final elevador](proyectos/02-simulador-elevador.X) |

## Aspectos técnicos destacados

- **Configuración de registros a partir de la hoja de datos.** Los periféricos se configuran directamente en sus registros (`TRISx`, `ANSEL`, `ADCON0/1`, `OPTION_REG`, `T1CON`, `T2CON`, `CCP1CON`, `TXSTA`, `RCSTA`, `BAUDCTL`), con el cálculo de cada valor documentado en comentarios.
- **PWM por hardware y por software en el mismo programa** ([P11](practicas/11-pwm-hardware-y-software.X)): un LED usa el módulo CCP1 con Timer2 (PR2 = 255, ≈ 1.95 kHz) y el otro un PWM generado con interrupciones de Timer1; un potenciómetro distinto, leído por el ADC, controla cada ciclo de trabajo.
- **Motor DC con puente H L298N** ([P13](practicas/13-motor-dc-puente-h.X)): PWM a 2 kHz (PR2 = 249, 1000 niveles de ciclo de trabajo) para la velocidad, cambio de sentido por interrupción externa y una pausa con el motor apagado antes de invertir el giro.
- **Servomotor por interrupciones** ([P14](practicas/14-servomotor.X)): Timer1 genera el periodo de 20 ms y pulsos de 0.6 a 3 ms con resolución de 0.5 µs, primero en un barrido automático de 0° a 180° y después controlado por un potenciómetro.
- **EUSART a 9600 baudios** ([P15](practicas/15-comunicacion-eusart.X)): generador de baudios de 16 bits (BRG16 = 1, BRGH = 1, SPBRG = 207, error ≈ 0.16 % con 8 MHz) y una sola base de código que se compila como emisor o receptor cambiando un `#define`.
- **Relojes sin `__delay_ms()`** ([P9](practicas/09-timer0-reloj.X), [P10](practicas/10-timer1-reloj.X)): la hora de 12 horas avanza con interrupciones de temporizador mientras el programa sigue leyendo el ADC y actualizando el LCD.

---

## Índice de prácticas y proyectos

<!-- AUTO-GENERATED-PRACTICES:START -->
<!-- Esta tabla se genera automáticamente con scripts/update_main_readme.py. -->
**Total de trabajos documentados:** 17

| Trabajo | Resumen | Temas detectados |
|---|---|---|
| [Práctica #1 - PUERTOS DIGITALES Y SECUENCIAS DE LEDS](practicas/01-puertos-digitales-leds.X/README.md) | Configurar el puerto D del microcontrolador PIC16F887 como salida digital y controlar ocho LEDs desde C (XC8), usando el registro TRISD para la dirección de... | PIC16F887, Proteus, XC8, LED |
| [Práctica #2 - MATRIZ LED 8X8](practicas/02-matriz-led-8x8.X/README.md) | El objetivo principal de esta práctica es diseñar, programar e implementar el control de una matriz LED de 8x8 utilizando el microcontrolador PIC16F887. A tr... | PIC16F887, Proteus, Matriz LED, LED |
| [Práctica #3 - DISPLAY 7 SEGMENTOS](practicas/03-display-7-segmentos.X/README.md) | Programar y comprender el funcionamiento de un display de 7 segmentos en configuración de cátodo común, utilizando el microcontrolador PIC16F887 para visuali... | PIC16F887, 7 segmentos, Display |
| [Práctica #4 - CONVERSIÓN DE PUERTOS DE ANALÓGICO A DIGITAL](practicas/04-contador-con-botones.X/README.md) | Diseñar e implementar un sistema de control y conteo utilizando el microcontrolador PIC16F887 mediante la lectura de entradas digitales (botones) y la salida... | PIC16F887, Proteus, 7 segmentos, Display, LED |
| [Práctica #5 - INTERRUPCIONES EXTERNAS](practicas/05-interrupciones-externas.X/README.md) | Implementar y comprender el manejo de interrupciones externas y la técnica de multiplexación utilizando el microcontrolador PIC16F887. El proyecto busca desa... | PIC16F887, Proteus, 7 segmentos, Display, LED |
| [Práctica #6 - USO DE DISPLAYS LCD](practicas/06-display-lcd.X/README.md) | Diseñar, programar e implementar el control de un display LCD de 16x2 utilizando el microcontrolador PIC16F887. A través de este proyecto, se busca dominar l... | PIC16F887, Display, Interrupciones |
| [Práctica #7 - USO DE PUERTOS ANALÓGICOS](practicas/07-convertidor-adc.X/README.md) | Comprender e implementar el uso del convertidor analógico a digital (ADC) del microcontrolador PIC16F887. Se busca medir el voltaje de entrada analógico medi... | PIC16F887, Display, ADC, Interrupciones |
| [Práctica #8 - MÚLTIPLES ENTRADAS ANALÓGICAS](practicas/08-adc-multicanal.X/README.md) | Diseñar e implementar un sistema de adquisición de datos para múltiples canales utilizando el convertidor analógico a digital (ADC) del microcontrolador PIC1... | PIC16F887, Display, ADC, Interrupciones |
| [Práctica #9 - INTERRUPCIONES INTERNAS (TIMER0)](practicas/09-timer0-reloj.X/README.md) | Comprender e implementar el uso de las interrupciones internas del microcontrolador PIC16F887 mediante el módulo **Timer0**. Se busca generar una base de tie... | PIC16F887, Display, ADC, Timers, Interrupciones |
| [Práctica #10 - INTERRUPCIONES INTERNAS (TIMER1)](practicas/10-timer1-reloj.X/README.md) | Diseñar e implementar un sistema concurrente utilizando las interrupciones por hardware del microcontrolador PIC16F887, específicamente mediante el módulo **... | PIC16F887, Display, ADC, Timers, Interrupciones |
| [Práctica #11 - MODULACIÓN DE BRILLO (TIMER1 Y TIMER2)](practicas/11-pwm-hardware-y-software.X/README.md) | Implementar y comparar dos técnicas de modulación por ancho de pulsos (PWM) para el control de la intensidad luminosa de dos LEDs de manera independiente, ut... | PIC16F887, LED, PWM, Timers, Interrupciones |
| [Práctica #12 - TECLADO MATRICIAL](practicas/12-teclado-matricial-calculadora.X/README.md) | Implementar la lectura y decodificación de un teclado matricial de 4x4 utilizando los puertos digitales del microcontrolador PIC16F887. Se busca dominar la t... | PIC16F887, Proteus, Display |
| [Práctica #13 - CONTROL DE UN MOTOR DC](practicas/13-motor-dc-puente-h.X/README.md) | Diseñar, programar e implementar un sistema de control de velocidad y sentido de giro para un motor de corriente directa (DC) utilizando el microcontrolador... | PIC16F887, Proteus |
| [Práctica #14 - CONTROL DE UN SERVOMOTOR](practicas/14-servomotor.X/README.md) | Controlar la posición angular de un servomotor estándar utilizando el microcontrolador PIC16F887. Se busca comprender y aplicar la generación de señales de c... | PIC16F887, ADC, Timers, Interrupciones |
| [Práctica #15 - COMUNICACIÓN ENTRE MICROPROCESADORES](practicas/15-comunicacion-eusart.X/README.md) | Establecer y comprender la comunicación bidireccional o unidireccional entre dos microcontroladores PIC16F887 utilizando sus módulos de transmisión y recepci... | PIC16F887, Proteus, LED, USART, EUSART |
| [Proyecto #1 - PROYECTO PRIMER PARCIAL: VIDEOJUEGO CON JOYSTICK](proyectos/01-videojuego-joystick.X/README.md) | Diseñar e implementar un sistema interactivo tipo "videojuego" utilizando el microcontrolador PIC16F887 y un display LCD de 16x2. El proyecto tiene como prop... | PIC16F887, Display, Matriz LED |
| [Proyecto final - SIMULADOR DE ELEVADOR](proyectos/02-simulador-elevador.X/README.md) | Diseñar, programar e implementar un sistema embebido que simule el funcionamiento lógico y visual de un elevador multi-piso utilizando el microcontrolador PI... | PIC16F887, Proteus, LED |
<!-- AUTO-GENERATED-PRACTICES:END -->

---

## Herramientas y hardware

| | |
|---|---|
| Microcontrolador | PIC16F887 (Microchip), cristal de 8 MHz en modo HS |
| Lenguaje y compilador | C con MPLAB XC8 (los proyectos se crearon con XC8 3.10) |
| IDE | MPLAB X IDE |
| Simulación | Proteus |
| Armado | Protoboard y fuente regulada de 5 V |

## Cómo compilar

**Con MPLAB X IDE**

1. Instala [MPLAB X IDE](https://www.microchip.com/mplab/mplab-x-ide) y el compilador [MPLAB XC8](https://www.microchip.com/mplab/compilers).
2. Clona el repositorio y abre la carpeta del trabajo con **File → Open Project** (cada carpeta `.X` es un proyecto de MPLAB X).
3. Si MPLAB X lo pide, elige tu versión instalada de XC8 en **Project Properties → Compiler Toolchain**.
4. Compila con **Production → Build Main Project** (F11). El archivo para el microcontrolador queda en `dist/default/production/<carpeta>.production.hex`.

**Desde la terminal (opcional)**

MPLAB X incluye un generador de makefiles. Desde la carpeta del proyecto:

```bash
cd proyectos/02-simulador-elevador.X
<ruta de MPLAB X>/mplab_platform/bin/prjMakefilesGenerator.sh .   # en Windows: prjMakefilesGenerator.bat
make
```

Las carpetas `build/` y `dist/` se generan al compilar y están en `.gitignore`.

## Cómo simular en Proteus

1. Coloca un **PIC16F887** y arma el circuito descrito en la sección *Materiales* del README de la práctica (sus capturas de Proteus muestran las conexiones).
2. En las propiedades del PIC, en **Program File**, selecciona el `.hex` que generó MPLAB X.
3. Ajusta **Processor Clock Frequency** a **8 MHz**, el valor que usan todos los programas (`_XTAL_FREQ 8000000`).
4. Inicia la simulación.

<!-- TODO: agregar los archivos de Proteus (.pdsprj) de cada práctica para que la simulación se pueda abrir directamente. -->

## Estructura del repositorio

```text
Microprocesadores/
├── practicas/
│   ├── 01-puertos-digitales-leds.X/      # cada carpeta es un proyecto de MPLAB X
│   │   ├── README.md                     # objetivo, materiales, resultados y conclusiones
│   │   ├── main.c
│   │   ├── Makefile
│   │   └── nbproject/                    # configuración del proyecto (configurations.xml, project.xml)
│   ├── 02-matriz-led-8x8.X/
│   ├── ...
│   └── 15-comunicacion-eusart.X/         # incluye eusart.c / eusart.h
├── proyectos/
│   ├── 01-videojuego-joystick.X/
│   └── 02-simulador-elevador.X/
├── scripts/
│   └── update_main_readme.py             # genera el índice de este README
└── .github/workflows/
    └── update-main-readme.yml            # ejecuta el script en GitHub Actions
```

Los trabajos con LCD incluyen su propia copia de `lcd.c` / `lcd.h`. La biblioteca fue creciendo práctica a práctica (por ejemplo, los caracteres propios), así que cada proyecto conserva la versión con la que se compiló.

## Índice automático con GitHub Actions

La tabla del [índice](#índice-de-prácticas-y-proyectos) no se escribe a mano. El script [`scripts/update_main_readme.py`](scripts/update_main_readme.py) recorre los README de cada trabajo, toma el título, el número de práctica o proyecto y el primer párrafo, detecta los temas (ADC, PWM, Timers, EUSART…) y reescribe solo el bloque entre los marcadores `AUTO-GENERATED-PRACTICES`.

El flujo [`update-main-readme.yml`](.github/workflows/update-main-readme.yml) lo ejecuta en cada push a `master` que modifique un README, todas las noches y a mano desde la pestaña *Actions*. Si la tabla cambió, el bot hace commit del README actualizado.

Para agregar un trabajo nuevo:

1. Crea su carpeta en `practicas/` o `proyectos/` con un `README.md`.
2. Pon el título en un `<h1>` (o `#`) y `Práctica #N` o `Proyecto #N` en el encabezado.
3. Haz push a `master`; el índice se actualiza solo.
