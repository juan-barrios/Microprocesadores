<div align="center" style="background-color: #1e1e1e; padding: 20px; border-radius: 8px; border: 1px solid #333;">
  <kbd>Microprocesadores</kbd>
  <h1 style="color: #00ff66; font-family: monospace; margin-top: 10px;">PUERTOS DIGITALES Y SECUENCIAS DE LEDS</h1>
  <p style="color: #888; font-family: monospace;">Práctica #1</p>
</div>

## Objetivo Principal

Configurar el puerto D del microcontrolador PIC16F887 como salida digital y controlar ocho LEDs desde C (XC8), usando el registro `TRISD` para la dirección de los pines, el registro `PORTD` para escribir los valores y `__delay_ms()` para marcar el ritmo de cada secuencia.

---

## Materiales Utilizados
* Microcontrolador PIC16F887
* 8 LEDs con resistencias limitadoras de corriente (puerto D, RD0 a RD7)
* Protoboard
* Fuente de alimentación de 5V

---

## Resultados

El programa incluye tres ejercicios en un solo `main.c`. Cada uno se activa dejando sin comentar su `#define` al inicio del archivo (por defecto está activo `PROB2`).

| Ejercicio | `#define` | Comportamiento |
| :--- | :---: | :--- |
| **Parpadeo** | `PROBOR` | Enciende y apaga los 8 LEDs del puerto D cada 100 ms invirtiendo el puerto con `~PORTD`. |
| **Escalera** | `PROB1` | Un solo LED recorre el puerto de RD0 a RD7 y regresa, multiplicando o dividiendo el valor entre 2 (desplazamiento de un bit) cada 100 ms. |
| **Contador binario** | `PROB2` | Muestra en RD0 a RD5 un contador binario de 6 bits que va de 0 a 63 y vuelve a empezar, con un paso cada 40 ms. |

<!-- TODO: agregar aquí una captura de la simulación en Proteus o una foto del armado. -->
