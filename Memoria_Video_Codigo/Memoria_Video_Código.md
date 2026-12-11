<img src="https://www.fi.uba.ar/images/logo-fiuba.png" alt="Logo FIUBA" width="40%">

# Secuenciador MIDI de 8 pasos (8-Step Sequencer)

**Autores:** Joaquín Cárdenas, Tomás Duer  
**Padrones:** 112311, 112612  
**Fecha:** 2do cuatrimestre 2026 (avance Semana 17)

---

## Capítulo 1: Introducción general

En el presente informe se detalla el desarrollo del Trabajo Final para la materia Taller de Sistemas Embebidos, en el cual se implementó un secuenciador de 8 pasos (*8-Step Sequencer*) monofónico con salida MIDI utilizando como plataforma una placa de desarrollo Nucleo STM32F103RB [1].

### 1.1 Principio de funcionamiento

El dispositivo permite seleccionar la nota o silencio MIDI de cada paso mediante un menú de configuración visualizado en el display LCD, al cual se accede desde el encoder rotativo. Al navegar por la configuración, el paso actual se indica mediante el encendido del LED correspondiente (8 LEDs, uno por paso), pudiendo ajustar y confirmar la nota asignada a cada uno hasta completar los ocho pasos de la secuencia.

Una vez configuradas las notas y al salir del menú, el dispositivo guarda la secuencia en la memoria Flash interna del microcontrolador. En el modo principal se reproduce la secuencia en bucle al tempo configurado, encendiendo en tiempo real el LED correspondiente a cada paso activo y permitiendo ajustar los parámetros de reproducción (BPM y transposición tonal o *pitch*) mediante el encoder y el potenciómetro integrados en el equipo. La señal sale de forma digital empleando el protocolo MIDI hacia una interfaz externa MIDI-USB (práctica estándar en instrumentos compactos), lo que permite conectarla a una PC y disparar instrumentos virtuales en un DAW¹ como Ableton Live o Logic Pro, o bien controlar directamente un sintetizador externo.

¹ *DAW (Digital Audio Workstation): software utilizado para grabar, editar y procesar audio digital.*

### 1.2 Proyectos similares y selección del proyecto

Durante la etapa de propuesta se analizaron dos proyectos abiertos con objetivos similares:

1. *DIY Arduino 16-Step Sequencer* (16 pasos, LCD y 1 encoder) [2].
2. *Secuenciador 8x8* (pantalla OLED y 2 encoders) [3].

Para compararlos se evaluaron cinco aspectos: disponibilidad regional de hardware, cantidad de funciones, tiempo de implementación, costo del proyecto e interés personal. Se buscó priorizar componentes accesibles localmente, un costo sensiblemente menor al de los instrumentos comerciales y un tiempo de desarrollo acorde a los plazos de la cursada. En la tabla 1.1 se resume la ponderación realizada.

<p align="center"><em>Tabla 1.1: Comparación ponderada de proyectos similares.</em></p>

| **Criterio (peso)** | **Sequencer 16 pasos (LCD, 1 encoder)** | **Ponderado** | **Sequencer 8x8 (OLED, 2 encoders)** | **Ponderado** |
| :--- | :---: | :---: | :---: | :---: |
| Disponibilidad de hardware (10) | 10 | 100 | 10 | 100 |
| Funciones (5) | 5 | 25 | 8 | 40 |
| Tiempo de implementación (8) | 7 | 56 | 4 | 32 |
| Costo del proyecto (10) | 10 | 100 | 4 | 40 |
| Interés personal (8) | 8 | 64 | 7 | 56 |
| **Puntaje total** | **–** | **345** | **–** | **268** |

A partir de los resultados de la tabla 1.1 se eligió tomar como base la primera alternativa, reduciendo la longitud de la secuencia de 16 a 8 pasos para acotar la complejidad constructiva. En la figura 1.1 se muestra el diagrama en bloques planteado inicialmente para el sistema.

<p align="center">
  <img src="Diagrama_en_Bloques.png" alt="Diagrama en bloques del sistema" width="700">
</p>
<p align="center"><em>Figura 1.1: Diagrama en bloques inicial del sistema.</em></p>

---

## Capítulo 2: Introducción específica

### 2.1 Requisitos del sistema y cambios durante el desarrollo

En el mercado local existen secuenciadores y cajas de ritmos comerciales como el *Korg Volca Beats* o el *Behringer Crave*, que integran motores de sonido propios y más pasos pero a un costo elevado y sin una pantalla alfanumérica donde visualizar el nombre de la nota asignada a cada paso. El prototipo propuesto apunta a resolver las funciones esenciales de un secuenciador por pasos a bajo costo y con lectura directa de notas en el display.

En la tabla 2.1 se listan los requisitos funcionales planteados originalmente en la Propuesta.

<p align="center"><em>Tabla 2.1: Requisitos funcionales planteados en la propuesta.</em></p>

| **Grupo** | **ID** | **Descripción** |
| :--- | :---: | :--- |
| **Pantalla LCD** | 1.1 | El sistema contará con una pantalla LCD para mostrar información de estado. |
| | 1.2 | Al iniciar el sistema, se mostrará una pantalla de bienvenida durante unos segundos. |
| | 1.3 | Luego de la bienvenida, comenzará el modo "Loop principal", donde se mostrarán en pantalla el BPM y el *pitch*. |
| | 1.4 | Al entrar en modo "Set-up", se mostrará la nota del paso en el cual se está parado junto a la nueva nota seleccionada. |
| **Switch** | 2.1 | El sistema contará con un switch que funcionará como interruptor de *mute*. |
| | 2.2 | Con el switch en posición *mute*, el parlante no reproducirá sonido en ningún modo. |
| | 2.3 | Con el switch en posición *mute*, el resto del sistema seguirá funcionando normalmente para configurar cada paso guiándose por el LCD. |
| **Potenciómetro** | 3.1 | Al girar el potenciómetro, se modificará el *pitch* de la secuencia. |
| **Encoder** | 4.1 | Estando en modo "Loop principal", al accionar el pulsador del encoder el sistema pasará a modo "Set-up". |
| | 4.2 | Estando en modo "Set-up", al presionar el encoder se avanzará en la lista de pasos a configurar hasta llegar al octavo paso. |
| | 4.3 | Una vez superado el octavo paso, se guardará la configuración y el sistema volverá al modo "Loop principal". |
| | 4.4 | Estando en modo "Loop principal", al girar el encoder se modificará el BPM de la secuencia. |
| | 4.5 | Estando en modo "Set-up", al girar el encoder se modificará la nota del paso en el que se está parado. |
| **Interfaz LED** | 5.1 | El conjunto de 8 LEDs representará los 8 pasos de la secuencia. |
| | 5.2 | En modo "Set-up", solo se mantendrá encendido el LED asignado al paso que se esté modificando. |
| | 5.3 | En modo "Loop principal", se irán encendiendo los LEDs a medida que avanza la secuencia indicando el paso actual. |
| **Parlante** | 6.1 | En modo "Set-up", irán sonando las notas a medida que se gira el encoder. |
| | 6.2 | En modo "Loop principal", sonarán las notas a medida que avanza la secuencia. |
| **Almacenamiento** | 7.1 | La configuración de notas/silencios y el tempo se guardarán en la memoria Flash del microcontrolador. |
| | 7.2 | Al iniciar, el sistema recuperará la configuración guardada en la sesión anterior. |
| **Secuencia** | 8.1 | Cada uno de los 8 pasos almacenará una nota o un silencio. |
| | 8.2 | La secuencia se reproducirá en bucle, paso a paso, al tempo (BPM) configurado. |

Durante el avance del trabajo se introdujeron los siguientes cambios respecto al planteo inicial:

- **Reemplazo del parlante por salida MIDI (grupo 6):** se descartó la generación de audio por PWM sobre un parlante y se implementó una salida digital MIDI por UART a 31 250 bps, manteniendo la misma funcionalidad musical para el usuario tanto en reproducción como en configuración.
- **Eliminación del switch de mute (grupo 2):** al transmitirse las notas por MIDI hacia un DAW o sintetizador externo, el silenciamiento del audio se controla directamente en el equipo receptor, por lo que se prescindió del interruptor físico.
- **Incorporación de un decodificador 3 a 8 (grupo 5):** para comandar los 8 LEDs sin ocupar ocho salidas independientes del microcontrolador, se sumó un decodificador binario 74LS138.
- **Display LCD por I2C (grupo 1):** se optó por utilizar el LCD 16x2 con adaptador I2C en lugar de conexión paralela para simplificar el cableado en la placa experimental.

### 2.2 Casos de uso

En las tablas 2.2, 2.3 y 2.4 se presentan los tres casos de uso principales del sistema.

<p align="center"><em>Tabla 2.2: Caso de uso 1 — reproducción de la secuencia y ajuste de tempo y pitch.</em></p>

| **Elemento** | **Definición** |
| :--- | :--- |
| Disparador | El usuario quiere reproducir la secuencia y modificar su tempo y su *pitch*. |
| Precondiciones | El sistema está encendido, superó la pantalla de bienvenida, se encuentra en modo "Loop principal" y tiene una secuencia de 8 pasos cargada. |
| Flujo principal | El sistema reproduce la secuencia en bucle: en cada paso envía el mensaje MIDI de la nota configurada (o ningún mensaje si es silencio) y enciende el LED del paso actual. En el LCD se muestran el BPM y el *pitch* actuales. Al girar el encoder cambia el BPM y al girar el potenciómetro cambia el *pitch*, actualizándose ambos valores en pantalla. |
| Flujos alternativos | a. El usuario alcanza el límite del rango del control: el potenciómetro satura en el extremo permitido, mientras que el encoder recorre o acota su rango de ajuste.<br>b. El usuario acciona el pulsador del encoder para ingresar a modo "Set-up" (caso de uso 2). |

En la figura 2.1 se muestra el diseño de pantalla del display LCD para el modo "Loop principal".

<p align="center">
  <img src="LCD_Loop_Principal.png" alt="Pantalla LCD en modo Loop principal" width="420">
</p>
<p align="center"><em>Figura 2.1: Visualización del display en modo "Loop principal".</em></p>

<p align="center"><em>Tabla 2.3: Caso de uso 2 — configuración de las notas de la secuencia.</em></p>

| **Elemento** | **Definición** |
| :--- | :--- |
| Disparador | El usuario quiere modificar las notas o silencios de los pasos de la secuencia. |
| Precondiciones | El sistema está encendido y operando en modo "Loop principal". |
| Flujo principal | El usuario ingresa al modo "Set-up". Se mantiene encendido únicamente el LED del paso seleccionado y el LCD muestra la nota actual junto con la nueva nota elegida. Al girar el encoder se selecciona la nota deseada (enviando su previsualización por MIDI) y al presionar el pulsador se confirma y se avanza por los pasos. Al finalizar la edición, el sistema guarda la secuencia en memoria Flash y regresa al modo "Loop principal". |
| Flujos alternativos | a. El usuario selecciona "silencio" en un paso: al reproducirse la secuencia, el LED del paso se encenderá normalmente pero no se enviará nota MIDI. |

En la figura 2.2 se ilustra la disposición de información en el LCD durante el modo "Set-up".

<p align="center">
  <img src="LCD_Set_Up.jpeg" alt="Pantalla LCD en modo Set-up" width="420">
</p>
<p align="center"><em>Figura 2.2: Visualización del display en modo "Set-up".</em></p>

<p align="center"><em>Tabla 2.4: Caso de uso 3 — recuperación de la configuración al encender.</em></p>

| **Elemento** | **Definición** |
| :--- | :--- |
| Disparador | Se energiza el sistema luego de haber estado apagado. |
| Precondiciones | Existe una configuración guardada previamente en la memoria Flash. |
| Flujo principal | El sistema inicia, muestra la pantalla de bienvenida, lee de la memoria Flash las notas/silencios de los 8 pasos y el tempo, verifica que los datos sean válidos y pasa al modo "Loop principal" con la secuencia restaurada. |
| Flujos alternativos | a. Primer encendido o memoria Flash sin datos válidos: el sistema carga una secuencia por defecto y continúa normalmente hacia el modo "Loop principal". |

### 2.3 Componentes del dispositivo

El prototipo está conformado por los siguientes componentes:

- Placa de desarrollo Nucleo STM32F103RB (x1).
- Módulo encoder rotativo de 20 pasos con pulsador integrado KY-040 (x1).
- Display LCD 16x2 con módulo adaptador I2C PCF8574 (x1).
- Decodificador binario de 3 a 8 líneas 74LS138 (x1) [4].
- Diodos LED de 5 mm para indicación de pasos (x8).
- Potenciómetro lineal de 10 kΩ (x1).
- Conector de salida MIDI (módulo TRS estéreo de 3,5 mm / conector hembra MIDI DIN) (x1).

---

## Capítulo 3: Diseño e implementación

### 3.1 Hardware

#### 3.1.1 Asignación de pines

La distribución de pines en el microcontrolador se definió en STM32CubeMX en función de la ubicación física de los componentes sobre la placa experimental, quedando configurada como se detalla en la tabla 3.1.

<p align="center"><em>Tabla 3.1: Asignación de pines del microcontrolador por periférico.</em></p>

| **Componente** | **Señal** | **Pin STM32 (Conector Nucleo)** | **Observaciones** |
| :--- | :--- | :--- | :--- |
| **Encoder** | CLK | PB6 (D10) | Entrada con pull-up e interrupción externa |
| | DT | PC7 (D9) | Entrada con pull-up e interrupción externa |
| | SW | PA9 (D8) | Entrada digital con pull-up (pulsador) |
| **Display LCD** | SDA | PB9 (D14) | Bus I2C1 remapeado (400 kHz) |
| | SCL | PB8 (D15) | Bus I2C1 remapeado (400 kHz) |
| **Potenciómetro** | Cursor | PA0 (A0) | Entrada analógica (canal 0 del ADC1) |
| **Decodificador** | A, B, C | PB3 (D3), PB5 (D4), PB4 (D5) | Salidas digitales de selección (pines JTAG liberados) |
| | Enable | PA8 (D7) | Salida digital de habilitación de la barra de LEDs |
| **Salida MIDI** | TX | PB10 (D6) | Salida serie USART3 a 31 250 bps |

#### 3.1.2 Esquema eléctrico y vistas del cableado

- **Esquema eléctrico:** `[A COMPLETAR: Captura del esquema eléctrico definitivo]`
- **Vista del cableado (prototipo físico):** `[A COMPLETAR: Fotografías superior e inferior de la placa experimental soldada]`

---

### 3.2 Firmware

#### 3.2.1 Arquitectura implementada

El firmware se desarrolló en *bare-metal* utilizando como base el patrón *Cyclic Executive* visto en la materia [5], ejecutando tareas cíclicas no bloqueantes con un período de 1 ms generado por el SysTick. El código se organizó de manera modular bajo el esquema *Escrutar - Procesar - Actuar*, modelando cada bloque mediante máquinas de estado (*statecharts*) codificadas con estructuras `switch-case` y comunicadas a través de colas de eventos.

#### 3.2.2 Máquinas de estado

A continuación se presentan los diagramas de estado diseñados para los módulos principales del sistema.

En la figura 3.1 se observa la máquina de estados encargada del refresco del display LCD, reutilizada del Trabajo Práctico 3. Para no bloquear el ciclo de 1 ms con una escritura completa de pantalla por I2C, la tarea envía un único carácter (o posicionamiento de cursor) por cada *tick* desde un *buffer* en memoria.

<p align="center">
  <img src="task_display_Export_(1).png" alt="Diagrama de estados del display" width="720">
</p>
<p align="center"><em>Figura 3.1: Diagrama de estados del display (reutilizado de TP3).</em></p>

En la figura 3.2 se muestra el diagrama de estados diseñado para la lectura de giro de la perilla del encoder rotativo. Al detectarse el primer flanco en cualquiera de las dos líneas en cuadratura por interrupción externa, se deshabilita momentáneamente la interrupción para evitar rebotes y se confirma el sentido de giro (horario o antihorario) por conteo de *ticks* de 1 ms antes de encolar el evento correspondiente y rehabilitar la interrupción al llegar a la nueva posición estable.

<p align="center">
  <img src="task_encoder_Export_(1).png" alt="Diagrama de estados de la perilla del encoder" width="760">
</p>
<p align="center"><em>Figura 3.2: Diagrama de estados de la perilla del encoder con antirrebote y confirmación por tiempo.</em></p>

En la figura 3.3 se presenta la máquina de estados del pulsador integrado en el encoder, basada en el modelo de antirrebote por software del Trabajo Práctico 1 y extendida en el proyecto para distinguir entre pulsaciones cortas y pulsaciones largas sin bloquear el lazo principal.

<p align="center">
  <img src="Sensor_statechart_Export.png" alt="Diagrama de estados del botón del encoder" width="700">
</p>
<p align="center"><em>Figura 3.3: Diagrama de estados del pulsador del encoder con antirrebote (reutilizado de TP1).</em></p>

En la figura 3.4 se detalla el diagrama de estados correspondiente a la lógica de navegación entre la pantalla principal y el menú de configuración (*Set-Up*), donde se recorren los pasos del secuenciador, se ajusta la nota dentro de los límites permitidos y se almacena la configuración al finalizar.

<p align="center">
  <img src="menu_encoder_Export.png" alt="Diagrama de estados del menú Set-Up" width="700">
</p>
<p align="center"><em>Figura 3.4: Diagrama de estados del modo principal y menú Set-Up.</em></p>

#### 3.2.3 Bitácora de desarrollo del firmware (avance a Semana 17)

El estado actual de los módulos desarrollados en el proyecto de STM32CubeIDE es el siguiente:

- **Configuración base del microcontrolador:** completada en CubeMX (reloj del sistema, entradas con interrupción externa, salidas del decodificador liberando los pines JTAG, bus I2C1 remapeado, ADC1 y puerto serie USART3 a 31 250 bps).
- **Módulo de encoder y pulsador:** programado desde cero e integrado con el flujo de encolado de eventos hacia el sistema, verificando ausencia de bloqueos y tiempos de ejecución muy por debajo de 1 ms.
- **Librería de salida MIDI:** completada. Gestiona el envío de notas y apagado general a 31 250 bps de forma totalmente no bloqueante mediante una cola circular en RAM despachada por interrupción de fin de transmisión de la UART.
- **Librería de barra de LEDs con decodificador:** completada. Implementa una máquina de estados de 1 ms que maneja las tres líneas de dirección y el pin de habilitación del 74LS138, permitiendo encender un paso fijo durante la configuración o generar pulsos de duración proporcional al BPM durante la reproducción.
- **Librería de display LCD I2C:** adaptada a partir de la librería paralela del TP3 para operar con el módulo I2C PCF8574. Resta integrar las pantallas finales dentro del proyecto principal.
- **Pendientes de integración para la entrega final:** incorporar la lectura periódica no bloqueante del potenciómetro por ADC, el módulo de guardado/lectura en memoria Flash interna y vincular todas las salidas definitivas desde la máquina de estados central del sistema.

---

## Capítulo 4: Ensayos y resultados

### 4.1 Pruebas funcionales realizadas

Hasta la fecha se validaron en placa de forma individual y combinada los módulos ya codificados:

- Verificación de lectura en cuadratura del encoder rotativo y antirrebote del pulsador inspeccionando la cola de eventos en tiempo real desde el depurador.
- Ensayo de barrido secuencial sobre los 8 LEDs a través del decodificador 3 a 8, comprobando el encendido limpio de cada paso sin parpadeos intermedios al conmutar de salida.
- Ensayo de reproducción MIDI no bloqueante enviando en bucle una escala de 8 notas a 120 BPM sincronizada con la barra de LEDs y verificando la correcta recepción de los mensajes `Note On` y `Note Off`.

`[A COMPLETAR: Fotografías y resultados de los ensayos finales con placa experimental soldada, LCD I2C, ADC y persistencia en Flash]`

### 4.2 Pruebas de integración

En esta sección se presentará la validación conjunta de todos los subsistemas cumpliendo los casos de uso planteados junto con un DAW externo.

- **Link al video demostrativo:** `[A COMPLETAR: Enlace al video del Trabajo Final funcionando]`

### 4.3 Salida de compilación (Console & Build Analyzer)

Con los módulos integrados y compilados hasta la Semana 17, el consumo preliminar de memoria reportado sobre el binario generado es el siguiente:

- `text`: 35 456 bytes
- `data`: 172 bytes
- `bss`: 2 812 bytes
- **FLASH utilizada:** 35 628 bytes de 128 KB (27,18 %)
- **RAM utilizada:** 2 984 bytes de 20 KB (14,57 %)

`[A COMPLETAR: Actualizar valores finales y pegar captura de Console & Build Analyzer de la versión definitiva]`

### 4.4 Medición de tiempos de ejecución (WCET) y Factor de Uso (U)

El lazo principal registra en microsegundos el tiempo de ejecución de cada tarea mediante el contador de ciclos de hardware del microcontrolador, garantizando que cada vuelta del *super-loop* se complete en menos de 1 ms. En la tabla 4.1 se volcarán las mediciones finales con el sistema completo integrado.

<p align="center"><em>Tabla 4.1: Tiempos de ejecución medidos por tarea (WCET).</em></p>

| **Tarea / Módulo** | **Período [µs]** | **WCET [µs]** |
| :--- | :---: | :---: |
| Lectura de entradas (encoder y pulsador) | 1 000 | `[A COMPLETAR]` |
| Lectura analógica (potenciómetro ADC) | 1 000 | `[A COMPLETAR]` |
| Lógica principal del secuenciador y encolado MIDI | 1 000 | `[A COMPLETAR]` |
| Control del decodificador de 8 LEDs | 1 000 | `[A COMPLETAR]` |
| Actualización del display LCD I2C (1 carácter por tick) | 1 000 | `[A COMPLETAR]` |

El factor de uso ($U$) de la CPU se obtiene a partir de la relación entre el peor tiempo de ejecución ($C_i$) y el período ($T_i$) de cada tarea:

$$U = \sum_{i=1}^{n} \frac{C_i}{T_i}$$

- **Factor de Uso (U) calculado:** `[A COMPLETAR]` %

### 4.5 Medición y análisis de consumo

En la tabla 4.2 se registrarán las mediciones de corriente del prototipo alimentado en 3,3 V y 5 V, comparando la operación normal frente a la activación del modo *Sleep* entre *ticks* del sistema.

<p align="center"><em>Tabla 4.2: Mediciones de consumo eléctrico con y sin modo de bajo consumo.</em></p>

| **Alimentación** | **Modo de operación** | **Consumo medido [mA]** | **Observaciones** |
| :---: | :--- | :---: | :--- |
| 3,3 V | Normal (sin bajo consumo) | `[A COMPLETAR]` | Sistema activo sin entrar en *Sleep*. |
| 3,3 V | Bajo consumo (*Sleep*) | `[A COMPLETAR]` | CPU en *Sleep* esperando la próxima interrupción. |
| 5 V | Normal (sin bajo consumo) | `[A COMPLETAR]` | Consumo total alimentado desde 5 V. |
| 5 V | Bajo consumo (*Sleep*) | `[A COMPLETAR]` | Consumo total con modo *Sleep* habilitado. |

`[A COMPLETAR: Capturas de osciloscopio y fotografías de medición con miliamperímetro]`

### 4.6 Estado actual de requisitos

En la tabla 4.3 se resume el estado de avance actual de cada grupo de requisitos (`🟢` implementado, `🟡` en integración final, `🔴` descartado por cambio de diseño).

<p align="center"><em>Tabla 4.3: Estado de cumplimiento de requisitos a Semana 17.</em></p>

| **Grupo** | **Requisitos** | **Estado** | **Observaciones** |
| :--- | :---: | :---: | :--- |
| **Pantalla LCD I2C** | 1.1 a 1.4 | 🟡 | Librería adaptada a I2C lista; pendiente integrar pantallas en el lazo principal. |
| **Switch de mute** | 2.1 a 2.3 | 🔴 | Descartado al migrar de parlante interno a salida MIDI externa. |
| **Potenciómetro** | 3.1 | 🟡 | Canal ADC configurado; pendiente integrar ajuste en la lógica del sistema. |
| **Encoder** | 4.1 a 4.5 | 🟢 | Lectura de giro, pulsador y encolado de eventos implementados y probados. |
| **Interfaz LED** | 5.1 a 5.3 | 🟢 | Librería no bloqueante con decodificador 74LS138 implementada y probada. |
| **Salida MIDI (ex parlante)** | 6.1 y 6.2 | 🟢 | Reemplazado por salida MIDI UART a 31 250 bps por interrupciones; librería probada. |
| **Almacenamiento Flash** | 7.1 y 7.2 | 🟡 | Pendiente integrar grabación y lectura al inicio en memoria Flash interna. |
| **Secuencia** | 8.1 y 8.2 | 🟡 | Reproducción MIDI + LEDs verificada en prueba; en cierre de integración con menú. |

---

## Capítulo 5: Conclusiones

Hasta la presente instancia se logró resolver la arquitectura no bloqueante del secuenciador y validar en placa sus periféricos más críticos: la decodificación sin rebotes del encoder rotativo, el control multiplexado de los 8 LEDs sincronizado con el tempo y la transmisión MIDI por cola circular e interrupciones, manteniendo un consumo de memoria inferior al 28 % de Flash y 15 % de RAM.

Como próximos pasos inmediatos para completar la entrega final restan unificar en la máquina de estados central las pantallas del LCD I2C, la lectura del potenciómetro y el almacenamiento en Flash, terminar el montaje soldado en la placa experimental y realizar las mediciones finales de tiempos de ejecución y consumo eléctrico.

---

## Capítulo 6: Uso de herramientas de IA

Durante el trabajo se utilizaron herramientas de inteligencia artificial generativa como apoyo en las siguientes tareas:

- **Plan de implementación:** una vez definidos por el grupo los componentes, pines y diagramas de estado propios basados en los trabajos prácticos del cuatrimestre, se utilizó un LLM para ordenar el plan de integración paso a paso, optando por mantener los *statecharts* diseñados por el equipo.
- **Desarrollo y adaptación de librerías:** se empleó asistencia de IA para adaptar la librería del display LCD del TP3 de conexión paralela a I2C, y como soporte en la implementación de las librerías no bloqueantes de salida MIDI por cola circular y del decodificador 3 a 8 para los LEDs, validando luego su funcionamiento en STM32CubeIDE sobre la placa.
- **Documentación:** revisión de redacción y formato Markdown del informe.

---

## Capítulo 7: Bibliografía y referencias

[1] STMicroelectronics, *STM32 Nucleo-64 Boards (MB1136) — User Manual UM1724*. [En línea]. Disponible en: https://www.st.com/resource/en/user_manual/um1724-stm32-nucleo64-boards-mb1136-stmicroelectronics.pdf

[2] C. Lemon, *DIY Arduino 16-Step Sequencer*. GitHub. [En línea]. Disponible en: https://github.com/ChesterLemon/Arduino-Sequencer

[3] *Secuenciador 8x8 con OLED y 2 encoders* [Video en línea]. Disponible en: https://www.youtube.com/watch?v=jFXoq5d7DWc

[4] Texas Instruments, *SNx4LS138 / SNx4HC138 3-Line to 8-Line Decoders/Demultiplexers — Datasheet*. [En línea]. Disponible en: https://www.ti.com/lit/ds/symlink/sn74hc138.pdf

[5] A. Lutenberg, P. Gomez y E. Pernia, *A Beginner's Guide to Designing Embedded System Applications on Arm Cortex-M Microcontrollers*. ARM Education Media, 2022. [En línea]. Disponible en: https://www.arm.com/resources/education/books/designing-embedded-systems
