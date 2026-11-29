<div align="center">

# PANEL 16×16 WS2812B

### Matriz LED RGB de 256 píxeles con ESP32-S3

Diseño electrónico en KiCad · Animaciones · Pixel art · Juegos retro

![ESP32-S3](https://img.shields.io/badge/ESP32--S3-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![KiCad](https://img.shields.io/badge/KiCad-314CB0?style=for-the-badge&logo=kicad&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00878F?style=for-the-badge&logo=arduino&logoColor=white)
![Matrix](https://img.shields.io/badge/RGB-256%20LEDs-6E40C9?style=for-the-badge)

<img src="./Aniversario-PCBWAY.png" alt="Diseño del panel WS2812B, vista 1" width="800" />

[Descargar proyecto](https://github.com/ctayupanta/PANEL-16X16-WS2812B/archive/refs/heads/main.zip) · [Hardware](#hardware) · [Ejemplos](#ejemplos-de-código) · [Fabricación](#archivos-de-fabricación)

</div>

## Sobre el proyecto

Este proyecto reúne el diseño de una matriz de 16 × 16 LEDs RGB direccionables WS2812B-2020 y ejemplos de programación con ESP32-S3. Permite experimentar con animaciones, mensajes desplazables, gráficos de píxeles y videojuegos controlados mediante pulsadores.

El repositorio contiene archivos editables de KiCad, archivos de fabricación, lista de materiales y siete sketches para Arduino IDE. Es un recurso para estudiantes, makers y desarrolladores interesados en electrónica, diseño de PCB y sistemas embebidos.

## Galería del proyecto

<div align="center">
  <img src="./Aniversario-PCBWAY2.png" alt="Diseño del panel WS2812B, vista 2" width="800" />
</div>

<table>
  <tr>
    <td align="center" width="50%"><a href="./WORKING%20FILES/EXTRAS%20FILES/TOP.png"><img src="./WORKING%20FILES/EXTRAS%20FILES/TOP.png" alt="Vista superior del diseño" width="400" /></a><br/><b>Vista superior</b></td>
    <td align="center" width="50%"><a href="./WORKING%20FILES/EXTRAS%20FILES/BOT.png"><img src="./WORKING%20FILES/EXTRAS%20FILES/BOT.png" alt="Vista inferior del diseño" width="400" /></a><br/><b>Vista inferior</b></td>
  </tr>
</table>

<div align="center">
  <a href="./WORKING%20FILES/EXTRAS%20FILES/1.png"><img src="./WORKING%20FILES/EXTRAS%20FILES/1.png" alt="Vista adicional del proyecto" width="650" /></a>
  <p><i>Vista adicional del proyecto</i></p>
</div>

## Hardware

| Característica | Especificación |
| --- | --- |
| Microcontrolador | ESP32-S3-WROOM-1 |
| Matriz | 16 × 16 (256 píxeles) |
| LEDs | WS2812B-2020 RGB direccionables |
| Encapsulado LED | SMD 2020 |
| Orden de color en firmware | GRB |
| Frecuencia de datos | 800 kHz |
| Distribución lógica | Filas en zigzag, origen superior izquierdo |
| Pin de datos en ejemplos | GPIO 18 |
| Interfaz USB | USB-C y puente USB-UART CP2102N |
| Entorno de diseño | KiCad |
| Entorno de programación | Arduino IDE |

### Archivos de diseño

| Archivo | Descripción |
| --- | --- |
| [MATRIX-WS2812B.kicad_pro](./MATRIX-WS2812B.kicad_pro) | Proyecto principal de KiCad |
| [MATRIX-WS2812B.kicad_pcb](./MATRIX-WS2812B.kicad_pcb) | Diseño PCB editable |
| [MATRIX-WS2812B.kicad_sch](./MATRIX-WS2812B.kicad_sch) | Esquemático principal |
| [panel-16x16.kicad_sch](./panel-16x16.kicad_sch) | Esquemático adicional del panel |
| [LED-RGB-2MM.kicad_sym](./LED-RGB-2MM.kicad_sym) | Símbolo personalizado |
| [led-WS2812B-2020.pretty](./led-WS2812B-2020.pretty) | Librería de footprint LED |
| [WS2812B-2020.step](./WS2812B-2020.step) | Modelo 3D del LED |

> **Nota de KiCad:** `fp-lib-table` contiene una ruta local del footprint CP2102N-A02 y `sym-lib-table` contiene una referencia de librería sin ruta. Si KiCad muestra avisos, configura las librerías necesarias en tu equipo. Revisa el diseño, la asignación de footprints y las comprobaciones ERC/DRC antes de fabricar.

## Ejemplos de código

Cada archivo es un programa independiente. Selecciona el ejemplo que quieras ejecutar desde la carpeta [`CODE`](./CODE).

| Ejemplo | Función |
| --- | --- |
| [Código básico](./CODE/CODIGO-EJEMPLO-WS2812B.ino) | Enciende la matriz completa en rojo |
| [Animación simple](./CODE/ANIMACION-SIMPLE-WS2812B.ino) | Animación de una figura humana |
| [Texto RGB](./CODE/TEXTO-RGB-WS2812B.ino) | Texto desplazable multicolor |
| [Texto verde](./CODE/TEXTO-VERDE-WS2812B.ino) | Texto desplazable en verde |
| [YouTube / Suscríbete](./CODE/YT-SUSCRIBETE-WS2812B.ino) | Animación del logo de YouTube y mensaje |
| [Snake](./CODE/JUEGO-SERPIENTE-WS2812B.ino) | Juego clásico de la serpiente |
| [Nave espacial](./CODE/JUEGO-NAVE-WS2812B.ino) | Juego de disparos con enemigos y niveles |

### Instalación y programación

1. Descarga el repositorio o clónalo:

   ```bash
   git clone https://github.com/ctayupanta/PANEL-16X16-WS2812B.git
   ```

2. Instala [Arduino IDE](https://www.arduino.cc/en/software) y el paquete de placas **esp32 by Espressif Systems** desde el gestor de placas.
3. Desde el gestor de bibliotecas instala:
   - [Adafruit GFX Library](https://github.com/adafruit/Adafruit-GFX-Library)
   - [Adafruit NeoMatrix](https://github.com/adafruit/Adafruit_NeoMatrix)
   - [Adafruit NeoPixel](https://github.com/adafruit/Adafruit_NeoPixel)
4. Copia el archivo `.ino` elegido a una carpeta individual con el mismo nombre (sin la extensión `.ino`) y ábrelo en Arduino IDE. No compiles todos los ejemplos juntos.
5. Selecciona una placa compatible con tu ESP32-S3 (por ejemplo, ESP32S3 Dev Module), configura el puerto y carga el programa.
6. Verifica primero el funcionamiento con el ejemplo básico y un nivel de brillo bajo.

### Configuración de la matriz

```cpp
#include <Adafruit_GFX.h>
#include <Adafruit_NeoMatrix.h>
#include <Adafruit_NeoPixel.h>

#define PIN 18

Adafruit_NeoMatrix matrix(16, 16, PIN,
  NEO_MATRIX_TOP + NEO_MATRIX_LEFT +
  NEO_MATRIX_ROWS + NEO_MATRIX_ZIGZAG,
  NEO_GRB + NEO_KHZ800);

void setup() {
  matrix.begin();
  matrix.setBrightness(40);
  matrix.fillScreen(matrix.Color(255, 0, 0));
  matrix.show();
}

void loop() {}
```

### Controles de los juegos

Los sketches de la nave y la serpiente utilizan estos GPIO y entradas `INPUT_PULLUP` (activas en nivel bajo):

| Control | GPIO |
| --- | --- |
| Arriba | 16 |
| Abajo | 5 |
| Izquierda | 12 |
| Derecha | 17 |

Comprueba los pines en el esquemático y en tu montaje. Si usas pulsadores externos, conecta cada pulsador entre el GPIO correspondiente y GND.

### Personalización de mensajes

En los ejemplos de texto RGB y verde, abre el monitor serie a **115200 baudios** y configura el envío con salto de línea. Puedes escribir un nuevo mensaje o modificar su posición mediante comandos como `X=8` y `Y=4`.

### Alimentación

Dimensiona la alimentación de los LEDs según su tensión, consumo real, brillo y número de píxeles encendidos. Una matriz de 256 LEDs puede requerir varios amperios: no asumas que el puerto USB de una computadora ni el regulador de 3,3 V del ESP32 pueden alimentar toda la matriz. Comprueba las conexiones de alimentación en el esquemático y comparte GND entre el controlador y los LEDs. Si es necesario, usa adaptación de nivel lógico para la señal de datos.

## Archivos de fabricación

Los recursos de fabricación se encuentran en [`WORKING FILES`](./WORKING%20FILES).

| Recurso | Descarga |
| --- | --- |
| Paquete de archivos de trabajo | [WORKING FILES.zip](./WORKING%20FILES.zip) |
| Gerber y perforaciones | [GERBER FILES.zip](./WORKING%20FILES/GERBER%20FILES.zip) |
| BOM (lista de materiales) | [BOM CSV](./WORKING%20FILES/BOM-Aniversario-PCBWAY.csv) |
| BOM con enlaces | [BOM LINKS CSV](./WORKING%20FILES/BOM-Aniversario-PCBWAY-LINKS.csv) |
| Coordenadas de componentes | [XY FILES.zip](./WORKING%20FILES/XY%20FILES.zip) |
| Archivos de stencil | [STENCIL](./WORKING%20FILES/GERBER%20FILES/STENCIL) |
| Imágenes y extras | [EXTRAS FILES.zip](./WORKING%20FILES/EXTRAS%20FILES.zip) |

Antes de realizar un pedido de PCB o ensamblaje, comprueba que el Gerber, la BOM y las coordenadas XY correspondan a la misma revisión de la placa.

## Aplicaciones

- Pantallas RGB personalizadas y pixel art.
- Letreros electrónicos y mensajes desplazables.
- Videojuegos retro y proyectos interactivos.
- Prácticas de programación de ESP32 y diseño electrónico.
- Prototipos y proyectos educativos de electrónica.

## Autor y contribuciones

Desarrollado por **[Christian Tayupanta](https://github.com/ctayupanta)**.

Si tienes ideas, detectas un error o quieres compartir una mejora, puedes abrir un [Issue](https://github.com/ctayupanta/PANEL-16X16-WS2812B/issues) o proponer un Pull Request.

## Licencia

Este repositorio no contiene un archivo de licencia explícito. Consulta con el autor las condiciones de reproducción, modificación y distribución del hardware y el firmware antes de reutilizarlos.

---

<div align="center">
  <b>Del diseño electrónico al pixel art.</b><br/>
  Si te interesa este proyecto, puedes apoyarlo con una ⭐ en GitHub.
</div>
