# IoT-HydroAlert: Sistema IoT Embebido de Bajo Costo para Monitoreo Hidrometeorológico y Alerta Temprana In Situ en Sabana Centro

> **Proyecto:** Challenge #2 – Internet de las Cosas (IoT)  
> **Facultad de Ingeniería – Universidad de La Sabana (2026-2)**  
> **Docente:** Andrés Felipe Beltrán Pinzón  
> **Equipo de Trabajo:**
> - Andrés Felipe Azcona Gómez
> - Martín Polo Santini
> - Laura Sofía González Rodríguez

---

## Tabla de Contenido

1. [Resumen General](#1-resumen-general)
2. [Contexto y Problemática](#2-contexto-y-problemática)
3. [Objetivos](#3-objetivos)
4. [Requerimientos y Restricciones de Diseño](#4-requerimientos-y-restricciones-de-diseño)
5. [Solución Propuesta y Arquitectura Conceptual](#5-solución-propuesta-y-arquitectura-conceptual)
6. [Diseño Detallado del Sistema](#6-diseño-detallado-del-sistema)
7. [Implementación del Prototipo Físico](#7-implementación-del-prototipo-físico)
8. [Protocolo de Validación Funcional](#8-protocolo-de-validación-funcional)
9. [Resultados y Validación Funcional](#9-resultados-y-validación-funcional)
10. [Autoevaluación del Protocolo de Validación](#10-autoevaluación-del-protocolo-de-validación)
11. [Modelo de Negocio y Análisis Económico](#11-modelo-de-negocio-y-análisis-económico)
12. [Roles y Matriz de Contribuciones](#12-roles-y-matriz-de-contribuciones)
13. [Mejoras Respecto al Challenge #1](#13-mejoras-respecto-al-challenge-1)
14. [Conclusiones, Retos Técnicos y Trabajo Futuro](#14-conclusiones-retos-técnicos-y-trabajo-futuro)
15. [Declaración del Uso de Inteligencia Artificial](#15-declaración-del-uso-de-inteligencia-artificial)
16. [Anexos y Referencias](#16-anexos-y-referencias)
17. [Matriz Final de Cumplimiento del Challenge #2](#17-matriz-final-de-cumplimiento-del-challenge-2)

---

# 1. Resumen General

## 1.1 Descripción

El proyecto **IoT-HydroAlert** presenta el diseño, la implementación y la validación funcional de un prototipo embebido de bajo costo para el monitoreo hídrico y la generación de alertas tempranas *in situ* y en un tablero local, ante eventos de estrés y desabastecimiento de agua en **Sabana Centro (Cundinamarca, Colombia)**. Frente a la crisis hídrica asociada al Fenómeno de El Niño 2026 y a la reducción de los niveles en reservorios y cuencas, el trabajo implementa un nodo basado en el microcontrolador de doble núcleo **ESP32**. El nodo integra un sensor de nivel por ultrasonido (**HC-SR04**), un sensor de caudal de efecto Hall (**YF-S201**), un sensor de temperatura, humedad y presión (**BME280**) y un sensor de iluminancia (**BH1750**).

La medición se ejecuta en una tarea de FreeRTOS dedicada (sensingTask, en el núcleo 0), con una interrupción por hardware para contar los pulsos del caudalímetro, mientras el ciclo principal (núcleo 1) atiende el servidor web, los actuadores y la pantalla. Con las lecturas se calcula un índice heurístico de demanda evaporativa y un puntaje de riesgo (riskScore) que fusiona nivel, evaporación, caudal y estrés térmico para clasificar el estado como NORMAL, WARNING o CRITICAL, con histéresis y una confirmación temporal de unos 3 s para evitar falsas alarmas. La notificación *in situ* se realiza con una pantalla OLED SSD1306, LEDs verde y rojo y un buzzer, y funciona sin conexión a internet.

Además, el ESP32 crea su propia red WiFi (HydroAlert-WIFI) y aloja un tablero web con el estado actual, un histórico de aproximadamente 15 minutos (180 muestras cada 5 s), los últimos 20 eventos, la configuración de umbrales (guardada en memoria persistente), el silencio del buzzer y una prueba de actuadores. El sistema también detecta cuando el sensor de nivel deja de responder. La validación fue funcional e integradora sobre el prototipo físico; la calibración contra instrumentos de referencia, la medición de consumo y de latencia, la autenticación del tablero y la conexión a una WLAN institucional quedan como trabajo futuro. El costo estimado de materiales del prototipo es de $134.470 COP.

---

### Abstract (English)
The **IoT-HydroAlert** project presents the design, implementation and functional validation of a low-cost embedded prototype for water monitoring and early warning, both *in situ* and on a local dashboard, during water stress and shortage events in the **Sabana Centro region (Cundinamarca, Colombia)**. In response to the water crisis linked to the 2026 El Niño phenomenon and the drop in reservoir and watershed levels, this work implements a node built around the dual-core **ESP32** microcontroller. The node integrates an ultrasonic water level sensor (**HC-SR04**), a Hall-effect flow sensor (**YF-S201**), a temperature, humidity and pressure sensor (**BME280**) and an illuminance sensor (**BH1750**).

Measurement runs in a dedicated FreeRTOS task (sensingTask, on core 0), with a hardware interrupt counting the flow sensor pulses, while the main loop (core 1) handles the web server, the actuators and the display. From the readings, the node computes a heuristic evaporative demand index and a risk score (riskScore) that fuses water level, evaporation, flow and heat stress to classify the state as NORMAL, WARNING or CRITICAL, using hysteresis and a time confirmation of about 3 s to avoid false alarms. *In-situ* notification is provided by an SSD1306 OLED display, green and red LEDs and a buzzer, and it works without an internet connection.

In addition, the ESP32 creates its own WiFi network (HydroAlert-WIFI) and hosts a web dashboard showing the current status, a history of approximately 15 minutes (180 samples every 5 s), the last 20 events, threshold configuration stored in persistent memory, a buzzer mute option and an actuator test. The system also detects when the level sensor stops responding. The validation was functional and integrative on the physical prototype; calibration against reference instruments, energy and latency measurements, dashboard authentication and connection to an institutional WLAN are left as future work. The estimated bill of materials of the prototype is COP $134,470.


## 1.2 Funcionalidades Principales

- Medición de nivel mediante HC-SR04.
- Medición de caudal mediante YF-S201 e interrupción hardware.
- Medición de temperatura, humedad y presión mediante BME280.
- Medición de iluminancia mediante BH1750.
- Cálculo de un índice heurístico `evapPotential`.
- Fusión de variables mediante `riskScore`.
- Estados `NORMAL`, `WARNING` y `CRITICAL`.
- Alertas locales mediante LEDs y buzzer.
- Detección de pérdida de eco del sensor de nivel.
- Histórico de 180 muestras cada 5 segundos, equivalente a aproximadamente 15 minutos.
- Registro de hasta 20 eventos recientes.
- Configuración persistente mediante `Preferences`.
- Dashboard web con consulta de estado, histórico, configuración, silencio del buzzer y prueba de alarmas.

## 1.3 Arquitectura de Ejecución

La adquisición y evaluación se ejecutan en una tarea FreeRTOS denominada `sensingTask`, anclada al núcleo 0. El `loop()` principal de Arduino se ejecuta en el núcleo 1 y atiende el servidor web, los actuadores y la pantalla OLED.

El sensor YF-S201 utiliza adicionalmente una interrupción hardware para contar sus pulsos. De esta manera, la solución combina una ISR específica para el caudal con una tarea de procesamiento dedicada.

## 1.4 Comunicación

La comunicación actual se realiza mediante un **Access Point propio del ESP32**:

```text
SSID: HydroAlert-WIFI
IP:   192.168.4.1
HTTP: puerto 80
```

La versión final no implementa conexión del ESP32 como estación a una WLAN institucional o de autoridades externas.

## 1.5 Alcance

El resultado corresponde a un prototipo físico funcional. La implementación permite integrar sensores, procesamiento local, alertas y supervisión web.

Las mediciones del BH1750 corresponden a iluminancia en lux y se utilizan como variable proxy dentro del modelo ambiental. Asimismo, `evapPotential` corresponde a una heurística de demanda evaporativa y no a un cálculo físico formal de evapotranspiración.

---
# 2. Contexto y Problemática

## 2.1 Contexto

La disponibilidad y gestión del agua representan un desafío para diferentes actividades productivas y comunidades de la región de **Sabana Centro, Cundinamarca**. Las variaciones en el nivel de almacenamiento, el caudal y las condiciones ambientales pueden indicar situaciones que requieren atención.

En este contexto, una solución IoT permite adquirir diferentes variables de forma periódica, procesarlas localmente y presentar el estado del sistema mediante mecanismos de alerta y supervisión.

El Challenge #2 plantea una solución basada en un microcontrolador capaz de realizar adquisición, procesamiento y notificación, incorporando además una interfaz digital accesible desde una red local.

---

## 2.2 Problemática

Una medición aislada del nivel de agua no siempre proporciona suficiente información para interpretar el estado general de un sistema.

IoT-HydroAlert combina las siguientes variables:

| Variable | Fuente | Uso en el sistema |
|---|---|---|
| Nivel de agua | HC-SR04 | Evaluación principal del nivel |
| Caudal | YF-S201 | Componente opcional del `riskScore` |
| Temperatura | BME280 | `evapPotential` y estrés térmico |
| Humedad | BME280 | `evapPotential` y estrés térmico |
| Presión | BME280 | Supervisión |
| Iluminancia | BH1750 | Entrada de `evapPotential` |

Estas variables se combinan mediante un `riskScore`, que permite clasificar el estado como:

```text
NORMAL
WARNING
CRITICAL
```

---

## 2.3 Necesidades Identificadas

A partir del problema se identificaron las siguientes necesidades:

### Monitoreo

Adquirir las variables de forma periódica sin depender del ciclo principal del programa.

### Detección

Combinar las variables disponibles para generar una clasificación del estado del sistema.

### Alerta local

Proporcionar indicaciones mediante:

- OLED.
- LED verde.
- LED rojo.
- Buzzer.

### Supervisión digital

Permitir consultar el estado del sistema desde un computador o dispositivo móvil mediante un dashboard servido directamente por el ESP32.

---

## 2.4 Enfoque de la Solución

La solución utiliza **procesamiento local** en el ESP32.

La arquitectura general es:

```text
Sensores
   ↓
sensingTask
   ↓
Procesamiento y fusión
   ↓
Estado del sistema
   ├──► OLED / LEDs / Buzzer
   │
   └──► Servidor HTTP
              ↓
        WLAN local
              ↓
          Dashboard
```

El procesamiento del estado y las alertas físicas no dependen de Internet ni de un servidor externo.

---

## 2.5 Consideraciones de la Implementación

La versión final utiliza el ESP32 como **Access Point**, creando la WLAN:

```text
HydroAlert-WIFI
```

y proporcionando acceso al dashboard mediante:

```text
http://192.168.4.1
```

Esta implementación permite supervisión local, pero **no corresponde a una conexión con una WLAN institucional externa**.

También deben considerarse dos aproximaciones del sistema:

- El **BH1750 mide iluminancia en lux**, utilizada como variable proxy.
- `evapPotential` corresponde a un **índice heurístico de demanda evaporativa**, no a un cálculo completo de evapotranspiración.

Estas características delimitan el alcance técnico del prototipo.

> <img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/6dbf55ed-54ea-4612-b27c-13707f2afea6" />

---
# 3. Objetivos

## 3.1 Objetivo General

Diseñar e implementar un sistema IoT embebido basado en **ESP32** capaz de monitorear variables hidráulicas y ambientales relacionadas con la disponibilidad de agua, procesarlas localmente mediante una estrategia de fusión sensorial y generar alertas mediante una interfaz física y un dashboard web embebido.

---

## 3.2 Objetivos Específicos

- **Integrar sensores hidráulicos y ambientales** para obtener información sobre nivel de agua, caudal, temperatura, humedad relativa, presión atmosférica e iluminancia.

- **Implementar adquisición y procesamiento concurrente** mediante una tarea independiente de FreeRTOS.

- **Desarrollar una estrategia de fusión sensorial** basada en `riskScore` para clasificar el estado como `NORMAL`, `WARNING` o `CRITICAL`.

- **Implementar mecanismos de alerta local** mediante OLED, LEDs y buzzer.

- **Implementar un servidor HTTP embebido** y un dashboard accesible desde la WLAN local del ESP32.

- **Incorporar histórico y configuración persistente**, utilizando un buffer de mediciones y `Preferences`.

- **Implementar funciones de control de alarma**, incluyendo silenciamiento y prueba de actuadores.

- **Incorporar detección de fallos** para la pérdida prolongada de lecturas válidas del sensor de nivel.

- **Integrar los diferentes subsistemas en un prototipo físico funcional**.

- **Realizar una validación funcional** de la integración entre sensores, firmware, actuadores y dashboard.

---
# 4. Requerimientos y Restricciones de Diseño

## 4.1 Requerimientos Funcionales

| Requerimiento | Implementación |
|---|---|
| Medir nivel del tanque | HC-SR04 |
| Medir caudal | YF-S201 mediante interrupción |
| Medir condiciones ambientales | BME280 |
| Medir iluminancia | BH1750 |
| Procesar datos localmente | ESP32 |
| Ejecutar adquisición separada del `loop()` | `sensingTask` mediante FreeRTOS |
| Evaluar nivel y riesgo | `evaluateLevel()` + `riskScore` |
| Detectar fallos del sensor de nivel | Conteo de lecturas consecutivas sin eco |
| Generar alertas locales | LED verde, LED rojo y buzzer |
| Mostrar información local | OLED SSD1306 |
| Supervisar mediante interfaz web | Dashboard embebido |
| Mantener histórico | 180 muestras cada 5 s |
| Registrar eventos | Buffer de hasta 20 eventos |
| Configurar umbrales | `/api/config` |
| Silenciar buzzer | `/api/mute` |
| Probar actuadores | `/api/test` |

## 4.2 Requerimientos No Funcionales

| Requerimiento | Implementación |
|---|---|
| Procesamiento concurrente | FreeRTOS + `sensingTask` |
| Separación de funciones | Núcleo 0 para sensing y núcleo 1 para `loop()` |
| Sincronización | `dataMutex` |
| Persistencia de configuración | `Preferences` |
| Comunicación local | WiFi Access Point del ESP32 |
| Respuesta HTTP | Servidor `WebServer` en puerto 80 |
| Operación autónoma | Procesamiento local sin servidor externo |

## 4.3 Componentes Principales

| Componente | Función |
|---|---|
| ESP32 | Control y procesamiento |
| HC-SR04 | Nivel/distancia |
| YF-S201 | Caudal |
| BME280 | Temperatura, humedad y presión |
| BH1750 | Iluminancia |
| SSD1306 | Interfaz local |
| LED verde | Estado NORMAL |
| LED rojo | Estados WARNING/CRITICAL |
| Buzzer | Alerta sonora |

## 4.4 Distribución de Pines

| Componente | GPIO |
|---|---:|
| HC-SR04 TRIG | 19 |
| HC-SR04 ECHO | 18 |
| YF-S201 PULSE | 23 |
| BME280 CS | 17 |
| BME280 MOSI | 2 |
| BME280 MISO | 13 |
| BME280 SCK | 15 |
| OLED/BH1750 SDA | 5 |
| OLED/BH1750 SCL | 4 |
| OLED RESET | 16 |
| LED verde | 25 |
| LED rojo | 27 |
| Buzzer | 32 |

No se utiliza un LED amarillo en la implementación final.

## 4.5 Temporización

| Función | Periodo aproximado |
|---|---:|
| Ejecución de `sensingTask` | ciclo de 50 ms |
| Lectura y evaluación de sensores | 500 ms |
| Actualización de caudal | 1 s |
| Registro de histórico | 5 s |
| Confirmación de cambio de estado | 3 s |
| Prueba de actuadores | 4 s |

El periodo de 50 ms corresponde al `vTaskDelay()` de la tarea y no a la frecuencia real de adquisición de sensores.

## 4.6 API HTTP

| Endpoint | Método | Función |
|---|---|---|
| `/` | GET | Entrega el dashboard embebido |
| `/api/status` | GET | Estado actual y variables procesadas |
| `/api/history` | GET | Histórico y eventos recientes |
| `/api/config` | GET | Consulta de configuración |
| `/api/config` | POST | Actualización y persistencia de umbrales |
| `/api/mute` | POST | Silencia/reactiva el buzzer |
| `/api/test` | POST | Ejecuta una prueba de actuadores |

> No existe un endpoint independiente `/api/events`. Los eventos recientes se incluyen en la respuesta de `/api/history`.

## 4.7 Modelo de Riesgo

El sistema calcula un `riskScore` mediante la combinación de:

- nivel del tanque;
- evaporación potencial;
- caudal, cuando está habilitado;
- condición de estrés térmico.

Los pesos utilizados son:

| Condición | Puntos |
|---|---:|
| Nivel crítico | +3 |
| Nivel de advertencia | +1 |
| Evaporación alta | +2 |
| Evaporación media | +1 |
| Caudal crítico | +2 |
| Caudal de advertencia | +1 |
| Estrés térmico | +1 |

La clasificación es:

```text
riskScore < 2     → NORMAL
2 ≤ riskScore < 5 → WARNING
riskScore ≥ 5     → CRITICAL
```

El caudal solo participa en la fusión cuando `flowOn` está habilitado.

## 4.8 Restricciones

- La comunicación inalámbrica es local mediante el Access Point del ESP32.
- No existe autenticación de aplicación ni HTTPS.
- No se utiliza MQTT.
- El BH1750 proporciona lux y no irradiancia solar radiométrica.
- `evapPotential` es un índice heurístico.
- No se realizó calibración metrológica formal dentro del proyecto.

---

# 5. Solución Propuesta y Arquitectura Conceptual

## 5.1 Descripción

IoT-HydroAlert integra adquisición de variables físicas, procesamiento local, evaluación de riesgo, alertas y supervisión web en un único nodo basado en ESP32.

El sistema utiliza una arquitectura local en la que el dispositivo adquiere y procesa los datos sin depender de un servidor externo para realizar la decisión de alerta.

## 5.2 Arquitectura General

```text
                         ┌─────────────────────┐
                         │       ESP32         │
                         │  Procesamiento      │
                         └──────────┬──────────┘
                                    │
                 ┌──────────────────┴──────────────────┐
                 │                                     │
          Núcleo 0 / FreeRTOS                    Núcleo 1 / loop()
                 │                                     │
          sensingTask()                           HTTP Server
                 │                                Actuadores
       ┌─────────┼─────────┐                         OLED
       │         │         │
   Sensores    ISR       Evaluación
       │         │         │
       │     flow_pulses  riskScore
       │         │         │
       └─────────┴─────────┘
                 │
                 ▼
          Estado compartido
            + dataMutex
                 │
       ┌─────────┴─────────┐
       │                   │
    OLED/LEDs           Dashboard
       │                   │
     Alerta          HTTP local
```

## 5.3 Flujo de Información

```text
Sensores
   ↓
Adquisición
   ↓
Procesamiento individual
   ↓
Evaluación de nivel
   ↓
Fusión mediante riskScore
   ↓
NORMAL / WARNING / CRITICAL
   ↓
┌───────────────┬───────────────┬───────────────┐
│               │               │
OLED            LEDs            Buzzer
│
└────────────── Dashboard web ──────────────┘
```

## 5.4 Ejecución Concurrente

El firmware separa las principales responsabilidades:

### Núcleo 0

`sensingTask()` ejecuta:

- `updateFlow()`;
- `readSensors()`;
- `evaluateLevel()`;
- registro periódico del histórico.

### Núcleo 1

`loop()` ejecuta:

- `server.handleClient()`;
- `driveOutputs()`;
- `drawOled()`.

La ISR `pulseCounter()` atiende específicamente los pulsos generados por el YF-S201.

## 5.5 Sincronización

Las principales variables compartidas entre la tarea de medición y el resto del sistema se protegen mediante `dataMutex`.

La ISR del sensor de caudal utiliza un mecanismo separado sobre `flow_pulses`; al procesar los pulsos acumulados se deshabilitan temporalmente las interrupciones para realizar la copia y reinicio del contador.

## 5.6 Fusión Sensorial

La decisión final no depende de una sola variable. El firmware combina:

```text
Nivel
  +
EvapPotential
  +
Caudal opcional
  +
Estrés térmico
  ↓
riskScore
  ↓
Estado de riesgo
```

El sistema conserva la histéresis de los niveles de distancia y una confirmación temporal de aproximadamente 3 segundos para los cambios de estado.

## 5.7 Comunicación

El ESP32 funciona como Access Point:

```text
HydroAlert-WIFI
      ↓
192.168.4.1
      ↓
Dashboard HTTP
```

La versión final no implementa conexión a una WLAN institucional o externa.

---

# 6. Diseño Detallado del Sistema

## 6.1 Arquitectura del Firmware

El firmware está construido principalmente mediante funciones, variables globales, estructuras de datos, manejadores HTTP y una tarea FreeRTOS.

Las funciones principales son:

- `readSensors()`
- `updateFlow()`
- `evaluateLevel()`
- `estimateEvapPotential()`
- `sensingTask()`
- `driveOutputs()`
- `drawOled()`
- `setupServer()`

## 6.2 Adquisición de Sensores

`readSensors()` obtiene:

- temperatura;
- humedad;
- presión;
- iluminancia;
- distancia del tanque.

El HC-SR04 se activa mediante un pulso de `TRIG_PIN` y mide el tiempo de retorno mediante `pulseIn()`.

## 6.3 Adquisición del Caudal

El YF-S201 utiliza una interrupción de flanco de bajada:

```cpp
attachInterrupt(digitalPinToInterrupt(PULSE_PIN), pulseCounter, FALLING);
```

La ISR incrementa `flow_pulses`.

Posteriormente, `updateFlow()` toma los pulsos acumulados aproximadamente cada segundo y calcula el caudal.

## 6.4 Concurrencia

La adquisición y evaluación se ejecutan en `sensingTask`, ubicada en el núcleo 0.

```cpp
xTaskCreatePinnedToCore(
    sensingTask,
    "sensingTask",
    8192,
    NULL,
    1,
    NULL,
    0
);
```

Dentro de la tarea:

- lectura y evaluación: aproximadamente cada 500 ms;
- actualización del histórico: cada 5 s;
- `vTaskDelay(50 ms)` para ceder CPU.

El `loop()` del Arduino permanece dedicado a servidor web, OLED y actuadores.

## 6.5 Sincronización

`dataMutex` se utiliza para proteger el acceso a las principales variables compartidas entre la tarea de sensing y el resto del sistema.

Esto aplica especialmente a los accesos realizados desde:

- handlers HTTP;
- pantalla OLED;
- control de actuadores;
- procesamiento de estado.

El contador de pulsos del YF-S201 se maneja específicamente mediante la ISR y la sección crítica utilizada por `updateFlow()`.

## 6.6 Lógica de Nivel

La distancia se transforma en porcentaje mediante:

```cpp
levelPct(d) =
  constrain(
    (TANK_EMPTY_CM - d) /
    (TANK_EMPTY_CM - TANK_FULL_CM) * 100,
    0,
    100
  );
```

Los valores base son:

```text
TANK_EMPTY_CM = 12 cm
TANK_FULL_CM  = 3 cm
```

Una distancia mayor representa un menor nivel de agua.

Los umbrales configurables por defecto son:

```text
Advertencia: 6.6 cm
Crítico:     9.3 cm
```

La lógica incorpora histéresis para evitar cambios repetitivos de estado.

## 6.7 Detección de Fallo

Si la distancia medida es 0 durante seis evaluaciones consecutivas, el sistema establece:

```cpp
fault = true;
```

Se registra el evento `"Sensor nivel sin eco"`.

Mientras existe el fallo, el nivel de distancia se fuerza como condición de advertencia para la evaluación.

## 6.8 Evaporación Potencial

La función `estimateEvapPotential()` calcula:

```cpp
float lightNorm = constrain(luxRaw / 100000.0, 0.0, 1.0);
float humDeficit = (100.0 - humPct) / 100.0;
float evap = 0.5 * lightNorm * (tempC + 5.0) * humDeficit;
```

La interpretación es heurística:

- temperatura elevada aumenta el índice;
- menor humedad relativa aumenta el índice;
- mayor iluminancia aumenta el índice.

No corresponde a Penman-Monteith ni a una estimación física formal de evapotranspiración.

## 6.9 Condición de Estrés Térmico

El firmware considera una condición de estrés térmico cuando:

```text
temperatura > 25 °C
Y
humedad < 30 %
```

Esta condición añade un punto al `riskScore`.

En el código se denomina internamente `heatwave`, pero no representa una definición meteorológica formal de ola de calor.

## 6.10 Fusión Sensorial

El `riskScore` se calcula como:

```text
Nivel crítico       +3
Nivel advertencia   +1

Evap. alta          +2
Evap. media         +1

Caudal crítico      +2
Caudal advertencia  +1

Estrés térmico      +1
```

El caudal solo se considera cuando `flowOn == true`.

La clasificación es:

```text
< 2     → NORMAL
2–4     → WARNING
≥ 5     → CRITICAL
```

## 6.11 Transiciones de Estado

El cambio de estado no es inmediato. El nuevo estado debe mantenerse durante aproximadamente:

```text
CONFIRM_MS = 3000 ms
```

Antes de confirmar la transición se mantiene el estado anterior.

## 6.12 Histórico

El sistema conserva:

```text
HN = 180
HSTEP_MS = 5000 ms
```

Por tanto:

```text
180 × 5 s = 900 s ≈ 15 min
```

Cada muestra contiene:

- `t`: temperatura;
- `h`: humedad;
- `d`: distancia;
- `f`: caudal.

## 6.13 Eventos

El firmware mantiene un buffer circular de hasta:

```text
EN = 20 eventos
```

Entre los eventos posibles están:

- sistema iniciado;
- sensor de nivel sin eco;
- sensor recuperado;
- cambio de estado;
- umbrales actualizados;
- buzzer silenciado/reactivado;
- prueba de alarmas.

Estos eventos se entregan dentro de `/api/history` en el campo `ev`.

## 6.14 Configuración Persistente

`Preferences` almacena:

```text
dW   → distancia de advertencia
dC   → distancia crítica
fW   → caudal de advertencia
fC   → caudal crítico
fOn  → habilitación del caudal
```

Los valores enviados por el dashboard son validados antes de guardarse.

## 6.15 Interfaz HTTP

El firmware implementa:

```text
GET  /
GET  /api/status
GET  /api/history
GET  /api/config
POST /api/config
POST /api/mute
POST /api/test
```

No existe `/api/events`.

## 6.16 Salidas

### NORMAL

- LED verde encendido.
- LED rojo apagado.
- Buzzer apagado.

### WARNING

- LED rojo intermitente.
- Buzzer apagado.

### CRITICAL

- LED rojo encendido de forma continua.
- Buzzer intermitente.
- El buzzer puede silenciarse mediante `muted`.

### TEST

Durante aproximadamente 4 segundos:

- LED verde intermitente;
- LED rojo intermitente;
- buzzer intermitente.

## 6.17 Pantalla OLED

La pantalla presenta:

- estado del sistema;
- conexión WiFi y número de estaciones conectadas;
- distancia;
- porcentaje estimado del nivel;
- barra de nivel;
- umbrales;
- temperatura;
- humedad;
- presión;
- caudal;
- iluminancia;
- estado de silencio del buzzer.

En condición de fallo, el nivel se presenta como no disponible.
---

# 7. Implementación del Prototipo Físico

## 7.1 Integración del Prototipo

La implementación física integra el ESP32, los sensores, los actuadores y la pantalla OLED en un único sistema funcional.

El prototipo reúne:

- ESP32.
- HC-SR04.
- YF-S201.
- BME280.
- BH1750.
- OLED SSD1306.
- LED verde.
- LED rojo.
- Buzzer.

><img width="738" height="1600" alt="image" src="https://github.com/user-attachments/assets/e15a655f-cfaa-45ee-af2a-2d5ee03a742a" />
>

---

## 7.2 Integración de Sensores

Los sensores se conectaron de acuerdo con la distribución de GPIO definida en el diseño.

El **HC-SR04** se utiliza para medir la distancia hasta la superficie del agua y está conectado mediante `GPIO 19` y `GPIO 18`.

El **YF-S201** se conecta a `GPIO 23` y utiliza una interrupción para registrar sus pulsos.

El **BME280** utiliza SPI por software mediante los GPIO definidos para `CS`, `MOSI`, `MISO` y `SCK`.

El **BH1750** comparte el bus I²C con la OLED mediante `GPIO 5` y `GPIO 4`.

---

## 7.3 Interfaz Local

La interfaz física está compuesta por:

- OLED SSD1306.
- LED verde.
- LED rojo.
- Buzzer.

Estos elementos permiten representar el estado del sistema directamente en el prototipo.

---

## 7.4 Integración del Dashboard

El ESP32 proporciona una WLAN local y ejecuta el servidor HTTP directamente en el microcontrolador.

El acceso al dashboard se realiza mediante:

```text
HydroAlert-WIFI
http://192.168.4.1
```

La interfaz permite consultar el estado y el histórico, modificar parámetros de configuración, silenciar el buzzer y ejecutar una prueba de alarma.


---

## 7.5 Integración Física y Cableado

La integración final reúne los diferentes subsistemas:

```text
Sensores
   ↓
ESP32
   ├──► OLED
   ├──► LED verde
   ├──► LED rojo
   └──► Buzzer
```

El cableado y la distribución física fueron organizados para permitir el funcionamiento conjunto de los componentes y facilitar la demostración del prototipo.

> <img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/1ef6bb8a-8b89-46b5-96e2-bdf5db08520a" />
>

---

## 7.6 Encapsulamiento

El prototipo incorpora los elementos físicos disponibles para organizar y proteger los componentes.

La documentación no asigna una clasificación IP al dispositivo, ya que no se realizó una prueba formal que permita certificar un nivel específico de protección.

---

## 7.7 Implementación Final

La implementación física permite integrar en un único nodo:

```text
Percepción
    ↓
ESP32
    ↓
Procesamiento y fusión
    ↓
Alerta local
    +
Dashboard web
```

El prototipo constituye la plataforma física utilizada para la validación funcional de la solución.


---


# 8. Protocolo de Validación Funcional

## 8.1 Objetivo

La validación funcional tuvo como objetivo comprobar que la integración entre sensores, procesamiento, actuadores, interfaz local y dashboard funcionara de acuerdo con la implementación final.

## 8.2 Funcionalidades Verificadas

| Funcionalidad | Elemento asociado |
|---|---|
| Lectura de nivel | HC-SR04 |
| Lectura de caudal | YF-S201 + ISR |
| Variables ambientales | BME280 |
| Iluminancia | BH1750 |
| Procesamiento concurrente | `sensingTask` |
| Evaluación de riesgo | `riskScore` |
| Alertas visuales | LEDs |
| Alerta sonora | Buzzer |
| Interfaz local | OLED |
| Estado web | `/api/status` |
| Histórico | `/api/history` |
| Eventos | Campo `ev` de `/api/history` |
| Configuración | `/api/config` |
| Mute | `/api/mute` |
| Prueba de actuadores | `/api/test` |
| Detección de fallo | Ausencia de eco del HC-SR04 |

## 8.3 Flujo de Validación

```text
Sensores
   ↓
Adquisición
   ↓
Procesamiento
   ↓
riskScore
   ↓
Estado del sistema
   ↓
┌──────────┬──────────┬──────────┐
│          │          │
OLED       LEDs      Buzzer
   │
   └────── Dashboard HTTP
```

## 8.4 Validación de la Interfaz Web

Se verificó la disponibilidad del dashboard mediante la red creada por el ESP32:

```text
http://192.168.4.1
```

La interfaz permite consultar el estado actual, acceder al histórico, modificar la configuración, silenciar el buzzer y ejecutar la prueba de actuadores.

## 8.5 Alcance y Limitaciones

La validación realizada fue **funcional e integrativa**.

No se realizó una campaña formal de:

- calibración metrológica;
- comparación contra instrumentos patrón;
- análisis de exactitud o incertidumbre;
- caracterización energética;
- pruebas prolongadas;
- medición formal de latencia;
- emulación acelerada de condiciones ambientales.

El proyecto tampoco utilizó Wokwi como reemplazo del prototipo físico.

---

# 9. Resultados y Validación Funcional

## 9.1 Resultado General

El prototipo final permitió integrar en un único ESP32 la adquisición de variables físicas, procesamiento concurrente, evaluación de riesgo, alertas locales, almacenamiento temporal y supervisión mediante una interfaz web.

## 9.2 Adquisición y Procesamiento

El sistema obtiene:

- temperatura;
- humedad;
- presión;
- iluminancia;
- distancia;
- caudal.

A partir de estas variables calcula `evapPotential` y `riskScore`.

La adquisición principal se ejecuta en `sensingTask`, mientras el `loop()` atiende el servidor web, los actuadores y la pantalla OLED.

## 9.3 Estados de Riesgo

El procesamiento genera tres estados:

```text
NORMAL
WARNING
CRITICAL
```

La transición entre estados utiliza:

- histéresis para los umbrales de nivel;
- confirmación temporal de aproximadamente 3 segundos.

## 9.4 Alertas

La respuesta del sistema es:

| Estado | Respuesta |
|---|---|
| NORMAL | LED verde |
| WARNING | LED rojo intermitente |
| CRITICAL | LED rojo encendido + buzzer intermitente |
| TEST | Activación temporal de todos los actuadores |

El buzzer puede silenciarse sin cambiar el estado lógico del sistema.

## 9.5 Dashboard e Histórico

El dashboard permite:

- consultar el estado actual;
- consultar el histórico;
- consultar y modificar configuración;
- silenciar/reactivar el buzzer;
- ejecutar una prueba de actuadores.

El histórico contiene aproximadamente 15 minutos de datos de temperatura, humedad, distancia y caudal.

La respuesta de `/api/history` incluye además los eventos recientes almacenados por el firmware.

## 9.6 Detección de Fallos

La ausencia de eco del HC-SR04 durante seis evaluaciones consecutivas genera una condición de fallo y el evento:

```text
Sensor nivel sin eco
```

Cuando la medición se recupera, se registra el evento correspondiente.

## 9.7 Resultado de la Integración

La integración funcional demuestra la comunicación entre:

```text
Sensores
   ↓
ESP32
   ↓
Procesamiento
   ↓
Estado de riesgo
   ↓
OLED + LEDs + Buzzer
   ↓
Dashboard HTTP
```

## 9.8 Limitaciones

Los resultados deben interpretarse como una **validación funcional del prototipo** y no como una caracterización experimental de precisión, incertidumbre, consumo, latencia o desempeño metrológico.


---

# 10. Autoevaluación del Protocolo de Validación

## 10.1 Evaluación General

El protocolo permitió comprobar funcionalmente la integración de los principales componentes del sistema y verificar la operación conjunta del hardware y firmware.

## 10.2 Fortalezas

- Se validó la integración de múltiples sensores.
- Se verificó el procesamiento mediante FreeRTOS.
- Se incorporó una ISR específica para el sensor de caudal.
- Se verificó la generación de estados de riesgo.
- Se comprobó el funcionamiento de las alertas locales.
- Se integró el dashboard con el firmware.
- Se verificaron histórico, eventos y configuración persistente.
- Se incorporó detección de fallo del sensor de nivel.

## 10.3 Limitaciones

La principal limitación es que la validación fue funcional y no una campaña experimental cuantitativa.

No se dispone de resultados formales sobre:

- exactitud;
- precisión;
- incertidumbre;
- calibración;
- consumo energético;
- latencia;
- comportamiento durante operación prolongada.

Adicionalmente:

- la comunicación sigue siendo mediante Access Point propio;
- no existe autenticación de aplicación ni HTTPS;
- el BH1750 se utiliza como proxy de iluminancia;
- `evapPotential` es heurístico;
- el histórico está limitado a aproximadamente 15 minutos;
- los eventos recientes están limitados a 20 registros.

## 10.4 Mejoras para una Validación Posterior

Una siguiente fase debería incluir:

1. Calibración frente a instrumentos de referencia.
2. Medición de error y repetibilidad.
3. Pruebas prolongadas.
4. Caracterización energética.
5. Evaluación de latencia.
6. Comparación del modelo ambiental con datos de referencia.
7. Evaluación de seguridad y comunicación en una red de operación real.

---

# 11. Modelo de Negocio y Análisis Económico

## 11.1 Propuesta de Valor

IoT-HydroAlert propone un nodo IoT de bajo costo para monitoreo local de variables relacionadas con la disponibilidad de agua.

La solución integra:

- Sensores hidráulicos y ambientales.
- Procesamiento local en ESP32.
- Clasificación mediante `riskScore`.
- Alertas físicas.
- Histórico reciente.
- Dashboard web local.
- Configuración de parámetros.

La principal propuesta de valor es concentrar estas funciones en un único dispositivo sin depender de Internet para ejecutar la lógica de monitoreo y alerta.

---

## 11.2 Usuarios Objetivo

Como posibles usuarios se consideran:

- Productores agrícolas.
- Fincas y unidades productivas rurales.
- Administradores de depósitos de agua.
- Comunidades con sistemas locales de almacenamiento.
- Instituciones interesadas en monitoreo ambiental.

Estos corresponden a posibles escenarios de aplicación del prototipo y no a clientes actuales.

---

## 11.3 Modelo de Producto

El producto conceptual está compuesto por:

### Hardware

```text
ESP32
HC-SR04
YF-S201
BME280
BH1750
OLED
LEDs
Buzzer
```

### Software

```text
Firmware
+
FreeRTOS
+
Fusión sensorial
+
Histórico
+
Preferences
+
Servidor HTTP
+
Dashboard
```

La implementación actual corresponde a un **prototipo funcional**, no a un producto comercial certificado.

---

## 11.4 Estructura de Costos

| Componente | Cantidad | Costo unitario (COP) | Costo total (COP) |
|---|---:|---:|---:|
| ESP32 DevKit 38 pines | 1 | $39.500 | $39.500 |
| HC-SR04 | 1 | $6.900 | $6.900 |
| YF-S201 | 1 | $21.300 | $21.300 |
| BME280 | 1 | $21.300 | $21.300 |
| BH1750 | 1 | $11.300 | $11.300 |
| OLED SSD1306 0.96" | 1 | $23.000 | $23.000 |
| LED verde | 1 | $110 | $110 |
| LED rojo | 1 | $110 | $110 |
| Buzzer 5 V | 1 | $950 | $950 |
| Cableado y componentes adicionales | 1 | $10.000 | $10.000 |
| Carcasa / materiales | 1 | $0 | $0 |
| **Total estimado** | | | **$134.470** |

> Los valores corresponden a precios de referencia y no necesariamente representan el valor exacto pagado por el equipo. La carcasa y los materiales utilizados para su elaboración no generaron un costo adicional.
---

## 11.5 Modelo Comercial Propuesto

Una eventual evolución comercial podría considerar:

| Fuente | Descripción |
|---|---|
| Venta del dispositivo | Nodo IoT completo |
| Instalación | Montaje y configuración |
| Mantenimiento | Revisión y reemplazo de componentes |
| Calibración | Ajuste frente a instrumentos de referencia |
| Personalización | Adaptación a necesidades específicas |

Estas actividades forman parte de una propuesta de evolución y no están implementadas actualmente.

---

## 11.6 Limitaciones para un Despliegue Comercial

La versión actual requeriría mejoras antes de un despliegue productivo, principalmente en:

- Calibración de sensores.
- Seguridad del dashboard.
- Integración con infraestructura de red externa.
- Protección física.
- Almacenamiento de largo plazo.
- Caracterización energética.
- Validación en condiciones reales.
- Escalabilidad hacia múltiples nodos.

---

## 11.7 Escalabilidad

La arquitectura podría evolucionar desde un nodo individual hacia múltiples nodos:

```text
Nodo 01 ─┐
Nodo 02 ─┼──► Plataforma central
Nodo 03 ─┘
```

Esta funcionalidad no forma parte del firmware final y se plantea como trabajo futuro.

---

## 11.8 Conclusión

El prototipo demuestra la viabilidad técnica de integrar monitoreo, procesamiento local, alertas y supervisión web en un dispositivo basado en ESP32.

El análisis económico actual constituye una propuesta preliminar. La determinación de un modelo comercial definitivo requeriría incorporar costos reales de fabricación, instalación, mantenimiento y validación.

---

# 12. Roles y Matriz de Contribuciones

## 12.1 Organización del Equipo

El desarrollo de IoT-HydroAlert requirió integrar hardware, firmware, dashboard, montaje físico y documentación. Las responsabilidades se distribuyeron entre los integrantes y posteriormente se integraron en el prototipo final.

---

## 12.2 Roles

| Integrante | Responsabilidad principal |
|---|---|
| **Martín Polo Santini** | Documentación |
| **Andrés Felipe Azcona Gómez** | Montaje físico |
| **Laura Sofía González Rodríguez** | Documentación y montaje físico |

---

## 12.3 Áreas de Contribución

Las principales áreas de trabajo fueron:

| Área | Actividades |
|---|---|
| **Hardware** | Conexión de sensores y actuadores, GPIO, cableado y montaje |
| **Firmware** | Adquisición, FreeRTOS, ISR, fusión sensorial y control |
| **Dashboard** | Interfaz web, API y visualización |
| **Integración** | Unión de hardware, firmware y dashboard |
| **Documentación** | Wiki, diagramas, evidencias y presentación |

---

## 12.4 Matriz de Contribuciones

| Actividad | Andrés Felipe Azcona Gómez | Martín Polo Santini | Laura Sofía González Rodríguez |
|---|---|---|---|
| Investigación y requerimientos |  |  | X |
| Hardware y cableado | X | X |  |
| Firmware |  | X |  |
| FreeRTOS / `sensingTask` |  | X |  |
| Fusión sensorial | X |  |  |
| Dashboard / API | X |  |  |
| Integración | X | X |  |
| Documentación |  | X | X |
| Sustentación | X | X | X |

> Las marcas deben corresponder únicamente a las actividades realmente realizadas por cada integrante.

---

## 12.5 Contribución a la Implementación

La solución final fue desarrollada mediante la integración de:

```text
Hardware
    +
Firmware
    +
Dashboard
    +
Integración física
    +
Documentación
```

La matriz anterior permite identificar la participación individual dentro del desarrollo colectivo del prototipo.

---

## 12.6 Participación en la Sustentación

La presentación final debe distribuirse de acuerdo con la contribución real de cada integrante.

| Tema | Responsable |
|---|---|
| Problemática | Todos |
| Arquitectura | Todos |
| Hardware | Andrés Felipe Azcona Gómez |
| Firmware | Martín Polo Santini |
| Dashboard | Andrés Felipe Azcona Gómez |
| Demostración | Todos |
| Conclusiones | Todos |

---

# 13. Mejoras Respecto al Challenge #1

## 13.1 Evolución de la Solución

La versión correspondiente al Challenge #2 introduce una arquitectura con mayor separación entre adquisición, procesamiento, interfaz y actuación.

```text
Challenge #1
     ↓
Mayor separación de responsabilidades
     ↓
sensingTask + ISR
     ↓
Fusión de variables
     ↓
Alertas + Dashboard + Histórico
```

## 13.2 Comparación

| Aspecto | Evolución en Challenge #2 |
|---|---|
| Adquisición | Tarea FreeRTOS dedicada |
| Ejecución | `sensingTask` en núcleo 0 y `loop()` en núcleo 1 |
| Caudal | ISR para conteo de pulsos |
| Sincronización | `dataMutex` para el estado compartido principal |
| Evaluación | Fusión mediante `riskScore` |
| Variables | Nivel + caudal opcional + variables ambientales |
| Histórico | 180 muestras cada 5 s |
| Eventos | Buffer de hasta 20 eventos |
| Configuración | Persistencia mediante `Preferences` |
| Fallos | Detección de ausencia de eco |
| Supervisión | Dashboard HTTP embebido |
| Actuadores | Estados de alerta, mute y test |

## 13.3 Fusión Sensorial

Una mejora importante es que la decisión final ya no depende de una única variable.

El sistema considera:

```text
Nivel
   +
EvapPotential
   +
Caudal opcional
   +
Estrés térmico
   ↓
riskScore
   ↓
Estado de riesgo
```

Esto permite representar situaciones en las que varias condiciones ambientales contribuyen simultáneamente al riesgo.

## 13.4 Supervisión y Configuración

El dashboard permite consultar el estado actual, acceder al histórico, revisar eventos recientes, modificar umbrales, silenciar el buzzer y ejecutar una prueba de actuadores.

La configuración se almacena en memoria persistente mediante `Preferences`.

## 13.5 Resultado

La evolución principal respecto a la versión anterior consiste en pasar de un procesamiento más directo de variables a una solución con:

- ejecución concurrente;
- fusión sensorial;
- gestión de fallos;
- histórico;
- eventos;
- configuración persistente;
- supervisión web.

## 13.6 Retroalimentación del Challenge #1 y cómo la abordamos

En el Challenge #1 nos dijeron que el diseño no estaba pensado para el contexto real y que parecía más un proyecto de clase que una solución de ingeniería. En este reto intentamos acercarnos más a un producto que se pueda instalar. Esto es lo que hicimos y lo que todavía nos falta.

| Retroalimentación recibida | Qué hicimos en el Challenge #2 | Dónde se ve |
|---|---|---|
| El diseño parecía un proyecto de clase y no una solución pensada para un sitio real. | Armamos un prototipo físico completo en un solo nodo, que ya no depende del simulador: mide, decide, avisa en el sitio y publica un tablero propio, sin necesidad de internet. | Sección 7 |
| La medición y la interfaz corrían juntas. | Separamos la adquisición en una tarea de FreeRTOS (sensingTask) y dejamos el servidor web, la pantalla y las alarmas en el ciclo principal. El caudal se cuenta con una interrupción. | Secciones 6 y 13 |
| Faltaba una forma de supervisar el sistema de manera remota dentro de la zona. | Agregamos un dashboard web embebido con estado actual, histórico, eventos, configuración, silencio del buzzer y prueba de la alarma. | Secciones 7.4 y 9.5 |
| No se contemplaban las fallas del sensor. | El sistema detecta cuando el sensor de nivel deja de responder y registra el evento. | Sección 9.6 |
| Se debía ser claro con lo que realmente se probó. | Dejamos escritas las limitaciones: no hicimos calibración formal, ni medición de consumo o latencia, ni usuario y contraseña en el tablero. | Secciones 8.5, 10 y 17 |

Lo que todavía no logramos y dejamos como trabajo futuro: elegir y diseñar para un punto crítico concreto, una carcasa con protección contra agua y polvo, conectar el nodo a la WLAN de la Alcaldía y proteger el tablero con usuario y contraseña.
```

---

# 14. Conclusiones, Retos Técnicos y Trabajo Futuro

## 14.1 Conclusiones

IoT-HydroAlert evolucionó hacia un prototipo funcional de monitoreo y alerta para un sistema hídrico, integrando sensores de nivel, flujo y variables ambientales con procesamiento local en un ESP32.

La solución implementa adquisición mediante FreeRTOS, una ISR para el sensor de caudal, detección de fallos, fusión de variables mediante `riskScore`, alertas locales y un dashboard web accesible a través de la red creada por el dispositivo.

El sistema incorpora además almacenamiento temporal de datos, eventos recientes y configuración persistente de los principales umbrales.

La validación permitió comprobar funcionalmente la integración entre sensores, procesamiento, actuadores y dashboard. No corresponde, sin embargo, a una caracterización metrológica o experimental formal.

## 14.2 Retos Técnicos

Los principales retos fueron:

- integrar sensores con diferentes interfaces;
- separar la adquisición del procesamiento web;
- implementar la ISR del sensor de caudal;
- coordinar el acceso al estado compartido;
- diseñar la lógica de fusión y confirmación de estados;
- integrar la lógica de alertas con la interfaz OLED;
- conectar el firmware con el dashboard web;
- incorporar detección de fallos y persistencia.

## 14.3 Limitaciones Actuales

| Aspecto | Situación actual |
|---|---|
| Calibración | No se realizó una calibración metrológica formal |
| Validación | Funcional e integrativa, sin campaña cuantitativa |
| Iluminación | BH1750 entrega iluminancia en lux |
| Evaporación | `evapPotential` es un índice heurístico |
| Comunicación | WLAN local mediante Access Point del ESP32 |
| Seguridad | Sin autenticación de aplicación ni HTTPS |
| Energía | Sin caracterización formal de consumo |
| Histórico | Aproximadamente 15 minutos |
| Eventos | Hasta 20 eventos recientes |
| Escalabilidad | Prototipo de nodo único |

## 14.4 Trabajo Futuro

Como líneas de mejora se plantean:

1. Realizar calibración y validación cuantitativa de los sensores.
2. Utilizar medición radiométrica cuando se requiera irradiancia solar real.
3. Mejorar el modelo de demanda evaporativa mediante variables meteorológicas y modelos físicos.
4. Incorporar autenticación y comunicación segura.
5. Integrar el sistema con una WLAN institucional o infraestructura IoT dedicada.
6. Ampliar la capacidad histórica y soportar múltiples nodos.
7. Realizar caracterización energética y pruebas prolongadas.
8. Comparar los resultados del modelo con datos de referencia.

## 14.5 Cierre

IoT-HydroAlert cumple el objetivo de construir un prototipo integrado capaz de **adquirir información, procesarla localmente, evaluar condiciones de riesgo, generar alertas y presentar el estado del sistema mediante una interfaz web**.

El prototipo constituye una base para futuras etapas de calibración, validación experimental, seguridad y escalabilidad.

---

# 15. Declaración del Uso de Inteligencia Artificial

## 15.1 Herramientas Utilizadas

Durante el desarrollo de IoT-HydroAlert se utilizó **ChatGPT** como herramienta de apoyo para actividades de análisis, organización y documentación del proyecto.

Su utilización se mantuvo como apoyo al trabajo realizado por el equipo y no como sustituto de la implementación, integración física o verificación del prototipo.

---

## 15.2 Aplicaciones de la IA

La herramienta se utilizó principalmente para:

- Analizar y revisar decisiones de diseño.
- Apoyar la organización de la arquitectura del sistema.
- Revisar la consistencia entre firmware, hardware y documentación.
- Identificar posibles errores o inconsistencias en el código.
- Apoyar la elaboración de diagramas, tablas y documentación técnica.
- Mejorar la redacción de la Wiki y de los materiales de presentación.

---

## 15.3 Participación del Equipo

La implementación del prototipo, conexión de los componentes, integración del sistema, montaje físico y validación funcional fueron responsabilidad del equipo.

Las recomendaciones generadas con IA fueron revisadas antes de incorporarse al proyecto y contrastadas con la implementación final del firmware.


---

## 15.4 Transparencia y Verificación

La IA se utilizó como herramienta de apoyo y no como fuente única de decisiones técnicas.

En particular, la documentación final fue revisada frente al firmware implementado para evitar atribuir al prototipo funcionalidades que no se encuentran realmente disponibles.

---

# 16. Anexos y Referencias

## 16.1 Código Fuente

El código fuente principal corresponde al firmware utilizado para la implementación final. La credencial WiFi se omite en la versión pública del código por razones de seguridad. Este archivo integra la adquisición de sensores, procesamiento concurrente, fusión sensorial, gestión de alertas, histórico, eventos, configuración persistente y servidor HTTP.

### `Programa_Final.ino`

El firmware incluye:

- Configuración e inicialización del ESP32.
- Lectura del HC-SR04, YF-S201, BME280 y BH1750.
- Interrupción (`ISR`) para el conteo de pulsos del YF-S201.
- Tarea `sensingTask` mediante FreeRTOS.
- Sincronización mediante `dataMutex`.
- Cálculo de `evapPotential`.
- Fusión sensorial mediante `riskScore`.
- Gestión de estados `NORMAL`, `WARNING` y `CRITICAL`.
- Detección de fallos del sensor de nivel.
- Control de OLED, LEDs y buzzer.
- Histórico de mediciones y eventos recientes.
- Persistencia de configuración mediante `Preferences`.
- Servidor HTTP y API del sistema.

> El dashboard web se encuentra integrado al proyecto mediante `dashboard.h`, pero su código no se reproduce en esta Wiki para mantener la documentación enfocada en la implementación principal del firmware.


```cpp

#include <Wire.h>
#include <SPI.h>
#include <WiFi.h>
#include <WebServer.h>
#include <Preferences.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>
#include <Adafruit_BME280.h>
#include <BH1750.h>
#include "dashboard.h"

// --- Red WiFi
#define AP_SSID "HydroAlert-WIFI"
#define AP_PASS "XXXXXXXX"
WebServer server(80);

// --- Pantalla OLED ---
#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64
#define OLED_RESET    16
Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, OLED_RESET);

// --- BME280 (SPI por software) ---
#define BME_CS   17
#define BME_MOSI 2
#define BME_MISO 13
#define BME_SCK  15
Adafruit_BME280 bme(BME_CS, BME_MOSI, BME_MISO, BME_SCK);

BH1750 lightMeter;

// --- HC-SR04 ---
#define TRIG_PIN 19
#define ECHO_PIN 18

// --- YF-S201 ---
#define PULSE_PIN 23
volatile int flow_pulses = 0;
void IRAM_ATTR pulseCounter() { flow_pulses++; }

// ---LEDS---
#define LED_GREEN  25
#define LED_RED    27
#define BUZZER_PIN 32

enum Level { NORMAL, WARNING, CRITICAL };
const char* LEVEL_TXT[] = {"NORMAL", "ADVERTENCIA", "CRITICO"};

float temp = NAN, hum = NAN, pres = NAN, lux = 0, distance = 0, flowRate = 0;
float evapPotential = 0;
Level level = NORMAL, lastLevel = NORMAL;
int riskScore = 0;

#define TANK_EMPTY_CM 12.0
#define TANK_FULL_CM  3.0
float levelPct(float d) { return constrain((TANK_EMPTY_CM - d) / (TANK_EMPTY_CM - TANK_FULL_CM) * 100.0, 0, 100); }
struct Config { float dW = 6.6, dC = 9.3, fW = 2.0, fC = 0.5; bool flowOn = false; } cfg;
Preferences prefs;
#define CONFIRM_MS 3000
#define HYST_D 1.0
#define HYST_F 0.1
bool fault = false;
const char* why = "";

#define LUX_FULL_SUN     100000.0
#define EVAP_HIGH        6.0
#define EVAP_MED         3.0
#define TEMP_HEATWAVE_C  25.0
#define HUM_CRITICAL_PCT 30.0

bool muted = false;
unsigned long testUntil = 0;

#define HN 180
#define HSTEP_MS 5000
struct Sample { float t, h, d, f; };
Sample hist[HN];
int hHead = 0, hCount = 0;

#define EN 20
struct Event { unsigned long sec; char msg[32]; };
Event events[EN];
int eHead = 0, eCount = 0;

SemaphoreHandle_t dataMutex;

void addEvent(const char* m) {
  events[eHead].sec = millis() / 1000;
  strncpy(events[eHead].msg, m, 31); events[eHead].msg[31] = 0;
  eHead = (eHead + 1) % EN;
  if (eCount < EN) eCount++;
}

String num(float v, int dec = 1) { return isnan(v) ? "null" : String(v, dec); }

void sendJson(const String& s) {
  server.sendHeader("Cache-Control", "no-store");
  server.send(200, "application/json", s);
}

String statusJson() {
  String s;
  if (xSemaphoreTake(dataMutex, pdMS_TO_TICKS(200)) == pdTRUE) {
    bool testing = millis() < testUntil;
    s = "{\"temp\":" + num(temp) + ",\"hum\":" + num(hum) + ",\"pres\":" + num(pres, 0) +
        ",\"lux\":" + num(lux, 0) + ",\"dist\":" + num(distance) + ",\"pct\":" + (fault ? String("null") : String(levelPct(distance), 0)) + ",\"flow\":" + num(flowRate) +
        ",\"evap\":" + num(evapPotential, 2) + ",\"risk\":" + String(riskScore) +
        ",\"level\":" + String((int)level) + ",\"levelTxt\":\"" + LEVEL_TXT[level] + "\"" +
        ",\"fault\":" + (fault ? "true" : "false") + ",\"why\":\"" + why + "\"" +
        ",\"muted\":" + (muted ? "true" : "false") + ",\"test\":" + (testing ? "true" : "false") +
        ",\"up\":" + String(millis() / 1000) + "}";
    xSemaphoreGive(dataMutex);
  }
  return s;
}

String historyJson() {
  String t = "[", h = "[", d = "[", f = "[";
  String ev = "[";
  if (xSemaphoreTake(dataMutex, pdMS_TO_TICKS(200)) == pdTRUE) {
    for (int i = 0; i < hCount; i++) {
      Sample& x = hist[(hHead - hCount + i + HN) % HN];
      String c = i ? "," : "";
      t += c + num(x.t); h += c + num(x.h); d += c + num(x.d); f += c + num(x.f);
    }
    for (int i = 0; i < eCount; i++) {
      Event& e = events[(eHead - 1 - i + EN) % EN];
      ev += String(i ? "," : "") + "{\"u\":" + e.sec + ",\"m\":\"" + e.msg + "\"}";
    }
    xSemaphoreGive(dataMutex);
  }
  return "{\"step\":" + String(HSTEP_MS / 1000) + ",\"t\":" + t + "],\"h\":" + h + "],\"d\":" + d + "],\"f\":" + f + "],\"ev\":" + ev + "]}";
}

String configJson() {
  String s;
  if (xSemaphoreTake(dataMutex, pdMS_TO_TICKS(200)) == pdTRUE) {
    s = "{\"dw\":" + String(cfg.dW, 1) + ",\"dc\":" + String(cfg.dC, 1) + ",\"fw\":" + String(cfg.fW, 1) +
        ",\"fc\":" + String(cfg.fC, 1) + ",\"fon\":" + (cfg.flowOn ? "true" : "false") + "}";
    xSemaphoreGive(dataMutex);
  }
  return s;
}

void saveConfig() {
  prefs.putFloat("dW", cfg.dW); prefs.putFloat("dC", cfg.dC);
  prefs.putFloat("fW", cfg.fW); prefs.putFloat("fC", cfg.fC);
  prefs.putBool("fOn", cfg.flowOn);
}

void setupServer() {
  server.on("/api/config", HTTP_GET, []() { sendJson(configJson()); });
  server.on("/api/config", HTTP_POST, []() {
    float dw = server.arg("dw").toFloat(), dc = server.arg("dc").toFloat();
    float fw = server.arg("fw").toFloat(), fc = server.arg("fc").toFloat();
    bool ok = dw >= 2 && dc > dw && dc <= 400 && fc >= 0 && fw > fc && fw <= 100;
    if (!ok) { server.send(400, "application/json", "{\"error\":\"Valores invalidos: advertencia < critico en distancia, y critico < advertencia en caudal\"}"); return; }
    if (xSemaphoreTake(dataMutex, pdMS_TO_TICKS(200)) == pdTRUE) {
      cfg.dW = dw; cfg.dC = dc; cfg.fW = fw; cfg.fC = fc; cfg.flowOn = server.arg("fon") == "1";
      saveConfig();
      addEvent("Umbrales actualizados");
      xSemaphoreGive(dataMutex);
    }
    sendJson(configJson());
  });
  server.on("/", []() { server.send_P(200, "text/html", DASHBOARD_HTML); });
  server.on("/api/status", []() { sendJson(statusJson()); });
  server.on("/api/history", []() { sendJson(historyJson()); });
  server.on("/api/mute", HTTP_POST, []() {
    if (xSemaphoreTake(dataMutex, pdMS_TO_TICKS(200)) == pdTRUE) {
      muted = server.arg("on") == "1";
      addEvent(muted ? "Buzzer silenciado" : "Buzzer reactivado");
      xSemaphoreGive(dataMutex);
    }
    sendJson(statusJson());
  });
  server.on("/api/test", HTTP_POST, []() {
    if (xSemaphoreTake(dataMutex, pdMS_TO_TICKS(200)) == pdTRUE) {
      testUntil = millis() + 4000;
      addEvent("Prueba de alarmas");
      xSemaphoreGive(dataMutex);
    }
    sendJson(statusJson());
  });
  server.begin();
}

void readSensors() {
  temp = bme.readTemperature();
  hum = bme.readHumidity();
  pres = bme.readPressure() / 100.0F;
  if (lightMeter.measurementReady()) lux = lightMeter.readLightLevel();

  digitalWrite(TRIG_PIN, LOW);  delayMicroseconds(2);
  digitalWrite(TRIG_PIN, HIGH); delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);
  long dur = pulseIn(ECHO_PIN, HIGH, 25000);
  distance = dur ? dur * 0.034 / 2 : 0;
}

void updateFlow() {
  static unsigned long prev = 0;
  unsigned long now = millis();
  if (now - prev < 1000) return;
  noInterrupts(); int p = flow_pulses; flow_pulses = 0; interrupts();
  flowRate = (p * 1000.0 / (now - prev)) / 7.5;
  prev = now;
}


float estimateEvapPotential(float tempC, float humPct, float luxRaw) {
  if (isnan(tempC) || isnan(humPct)) return 0.0;
  float lightNorm = constrain(luxRaw / LUX_FULL_SUN, 0.0, 1.0);
  float humDeficit = (100.0 - humPct) / 100.0;
  float evap = 0.5 * lightNorm * (tempC + 5.0) * humDeficit;
  return max(evap, 0.0f);
}


void evaluateLevel() {
  static int dLvl = 0, fLvl = 0, noEcho = 0, pending = 0;
  static unsigned long since = 0;
  static bool lastFault = false;

  noEcho = distance > 0 ? 0 : noEcho + 1;
  fault = noEcho >= 6;
  if (fault != lastFault) { addEvent(fault ? "Sensor nivel sin eco" : "Sensor nivel recuperado"); lastFault = fault; }

  if (fault) dLvl = WARNING;
  else if (distance > 0) {
    float hw = dLvl >= 1 ? HYST_D : 0, hc = dLvl >= 2 ? HYST_D : 0;
    dLvl = distance > cfg.dC - hc ? 2 : distance > cfg.dW - hw ? 1 : 0;
  }

  if (cfg.flowOn) {
    float hw = fLvl >= 1 ? HYST_F : 0, hc = fLvl >= 2 ? HYST_F : 0;
    fLvl = flowRate < cfg.fC + hc ? 2 : flowRate < cfg.fW + hw ? 1 : 0;
  } else fLvl = 0;

  evapPotential = estimateEvapPotential(temp, hum, lux);
  int eLvl = evapPotential > EVAP_HIGH ? 2 : evapPotential > EVAP_MED ? 1 : 0;
  bool heatwave = !isnan(temp) && !isnan(hum) && temp > TEMP_HEATWAVE_C && hum < HUM_CRITICAL_PCT;

  riskScore = 0;
  if (dLvl == 2) riskScore += 3; else if (dLvl == 1) riskScore += 1;
  if (eLvl == 2) riskScore += 2; else if (eLvl == 1) riskScore += 1;
  if (cfg.flowOn) { if (fLvl == 2) riskScore += 2; else if (fLvl == 1) riskScore += 1; }
  if (heatwave) riskScore += 1;

  int raw = riskScore >= 5 ? CRITICAL : riskScore >= 2 ? WARNING : NORMAL;

  if (raw == level) pending = raw;
  else if (raw != pending) { pending = raw; since = millis(); }
  else if (millis() - since >= CONFIRM_MS) level = (Level)raw;

  if (level == NORMAL) why = "";
  else if (fault && dLvl >= 1) why = "Sensor de nivel sin eco";
  else if (dLvl == 2 || (dLvl == 1 && eLvl < 1 && fLvl < 1 && !heatwave)) why = "Nivel del tanque";
  else if (eLvl >= 1) why = "Evaporacion potencial";
  else if (cfg.flowOn && fLvl >= 1) why = "Caudal";
  else if (heatwave) why = "Ola de calor";
  else why = "Nivel del tanque";

  if (level != lastLevel) {
    char m[32]; snprintf(m, sizeof m, "%s: %s", LEVEL_TXT[level], why);
    addEvent(level == NORMAL ? LEVEL_TXT[level] : m);
    if (level != CRITICAL) muted = false;
    lastLevel = level;
  }
}

void sensingTask(void *pvParameters) {
  TickType_t lastRead = xTaskGetTickCount();
  TickType_t lastHist = xTaskGetTickCount();
  const TickType_t readPeriod = pdMS_TO_TICKS(500);
  const TickType_t histPeriod = pdMS_TO_TICKS(HSTEP_MS);

  for (;;) {
    updateFlow(); // internamente ya se autolimita a 1 muestra/segundo

    if (xTaskGetTickCount() - lastRead >= readPeriod) {
      lastRead = xTaskGetTickCount();
      if (xSemaphoreTake(dataMutex, pdMS_TO_TICKS(200)) == pdTRUE) {
        readSensors();
        evaluateLevel();
        xSemaphoreGive(dataMutex);
      }
    }

    if (xTaskGetTickCount() - lastHist >= histPeriod) {
      lastHist = xTaskGetTickCount();
      if (xSemaphoreTake(dataMutex, pdMS_TO_TICKS(200)) == pdTRUE) {
        hist[hHead] = {temp, hum, distance, flowRate};
        hHead = (hHead + 1) % HN;
        if (hCount < HN) hCount++;
        xSemaphoreGive(dataMutex);
      }
    }

    vTaskDelay(pdMS_TO_TICKS(50)); // cede CPU; la cadencia real la marcan los *Period de arriba
  }
}

void driveOutputs() {
  bool testing, blink = (millis() / 400) % 2;
  Level lvl; bool mut;
  if (xSemaphoreTake(dataMutex, pdMS_TO_TICKS(50)) == pdTRUE) {
    testing = millis() < testUntil; lvl = level; mut = muted;
    xSemaphoreGive(dataMutex);
  } else return;

  if (testing) {
    digitalWrite(LED_GREEN, blink); digitalWrite(LED_RED, blink);
    digitalWrite(BUZZER_PIN, blink);
    return;
  }
  digitalWrite(LED_GREEN, lvl == NORMAL);
  digitalWrite(LED_RED, lvl == CRITICAL ? HIGH : lvl == WARNING ? blink : LOW);
  digitalWrite(BUZZER_PIN, (lvl == CRITICAL && !mut) ? blink : LOW);
}

void drawOled() {
  char b[32];
  bool testing, flash = (millis() / 400) % 2;
  Level lvl; bool flt, mut; const char* whyLocal; float dist, t, h, p, l, fr;
  Config lcfg;
  if (xSemaphoreTake(dataMutex, pdMS_TO_TICKS(50)) == pdTRUE) {
    testing = millis() < testUntil; lvl = level; flt = fault; mut = muted; whyLocal = why;
    dist = distance; t = temp; h = hum; p = pres; l = lux; fr = flowRate; lcfg = cfg;
    xSemaphoreGive(dataMutex);
  } else return;

  const char* st = testing ? "PRUEBA" : flt ? "SENSOR?" : lvl == NORMAL ? "NORMAL" : lvl == WARNING ? "ADVERT." : "CRITICO";

  display.clearDisplay();
  bool inv = !(lvl == CRITICAL && !testing && flash);
  display.fillRect(0, 0, 128, 11, inv ? WHITE : BLACK);
  display.setTextColor(inv ? BLACK : WHITE);
  display.setCursor(2, 2); display.print(st);
  snprintf(b, sizeof b, "WiFi:%d", WiFi.softAPgetStationNum());
  display.setCursor(128 - 6 * strlen(b) - 2, 2); display.print(b);
  display.setTextColor(WHITE);

  display.setTextSize(2);
  display.setCursor(0, 15);
  if (flt) display.print("-- "); else display.print(dist, 1);
  display.setTextSize(1);
  display.setCursor(display.getCursorX() + 2, 22); display.print("cm");
  if (!flt) {
    snprintf(b, sizeof b, "%.0f%%", levelPct(dist));
    display.setCursor(128 - 6 * strlen(b), 15); display.print(b);
  }

  int fill = flt ? 0 : (int)(1.26 * levelPct(dist));
  display.drawRect(0, 33, 128, 7, WHITE);
  display.fillRect(1, 34, fill, 5, WHITE);
  int xw = 1 + (int)(1.26 * levelPct(lcfg.dW)), xc = 1 + (int)(1.26 * levelPct(lcfg.dC));
  display.drawFastVLine(xw, 31, 11, WHITE);
  display.drawFastVLine(xc, 31, 11, WHITE);

  display.setCursor(0, 45);
  snprintf(b, sizeof b, isnan(t) ? "--C" : "%.1fC", t); display.print(b);
  display.setCursor(48, 45);
  snprintf(b, sizeof b, isnan(h) ? "--%%" : "%.0f%%", h); display.print(b);
  display.setCursor(84, 45);
  snprintf(b, sizeof b, isnan(p) ? "--hPa" : "%.0fhPa", p); display.print(b);
  display.setCursor(0, 55);
  snprintf(b, sizeof b, "Q%.1fL/m Luz%.0f", fr, l); display.print(b);
  if (mut) { display.setCursor(84, 55); display.print("MUTE"); }
  display.display();
}

void setup() {
  Serial.begin(115200);
  Wire.begin(5, 4);

  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) Serial.println(F("Fallo al iniciar SSD1306 OLED"));
  display.clearDisplay();
  display.setTextColor(WHITE);
  display.setTextSize(1);
  display.setCursor(10, 25);
  display.println("Iniciando Sensores...");
  display.display();

  if (!bme.begin()) Serial.println(F("No se encontro un sensor BME280 valido!"));
  if (!lightMeter.begin()) Serial.println(F("Error al iniciar el sensor BH1750"));

  prefs.begin("hydro", false);
  cfg.dW = prefs.getFloat("dW", cfg.dW); cfg.dC = prefs.getFloat("dC", cfg.dC);
  cfg.fW = prefs.getFloat("fW", cfg.fW); cfg.fC = prefs.getFloat("fC", cfg.fC);
  cfg.flowOn = prefs.getBool("fOn", cfg.flowOn);

  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);
  pinMode(LED_GREEN, OUTPUT); pinMode(LED_RED, OUTPUT); pinMode(BUZZER_PIN, OUTPUT);
  pinMode(PULSE_PIN, INPUT_PULLUP);
  attachInterrupt(digitalPinToInterrupt(PULSE_PIN), pulseCounter, FALLING);

  dataMutex = xSemaphoreCreateMutex();

  WiFi.mode(WIFI_AP);
  WiFi.softAP(AP_SSID, AP_PASS);
  Serial.print("AP listo, dashboard en http://"); Serial.println(WiFi.softAPIP());
  setupServer();
  addEvent("Sistema iniciado");

  xTaskCreatePinnedToCore(sensingTask, "sensingTask", 8192, NULL, 1, NULL, 0);
}

void loop() {
  static unsigned long lastOled = 0;
  unsigned long now = millis();

  server.handleClient();
  driveOutputs();

  if (now - lastOled >= 200) { lastOled = now; drawOled(); }
}

```

## 16.2 Evidencias del Prototipo

<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/5ad3a241-f6e9-430a-b28f-cc4d71ae329b" />
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/d07d2d7d-26ae-441a-be8f-b7b99031ac0a" />
<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/49aceb63-080f-47e4-b07a-b3b017684fd2" />
<img width="738" height="1600" alt="image" src="https://github.com/user-attachments/assets/7daaf1ee-12dc-4d3d-8022-97f62a459dce" />

## 16.3 Parámetros Principales

| Parámetro | Valor |
|---|---:|
| Distancia de advertencia | 6.6 cm |
| Distancia crítica | 9.3 cm |
| Caudal de advertencia | 2.0 L/min |
| Caudal crítico | 0.5 L/min |
| Confirmación de estado | 3 s aprox. |
| Histórico | 180 muestras |
| Intervalo histórico | 5 s |
| Retención histórica | 15 min aprox. |
| Eventos recientes | Hasta 20 |
| Prueba de actuadores | 4 s aprox. |
| Umbral de evaporación media | 3.0 |
| Umbral de evaporación alta | 6.0 |
| Estrés térmico | >25 °C y <30 % HR |

## 16.4 Referencias Técnicas

- [Espressif Systems — Arduino ESP32 Documentation](https://docs.espressif.com/projects/arduino-esp32/en/latest/)
- [Espressif Systems — Wi-Fi API / SoftAP](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/wifi.html)
- [Bosch Sensortec — BME280 Datasheet](https://www.bosch-sensortec.com/media/boschsensortec/downloads/datasheets/bst-bme280-ds002.pdf)
- [Adafruit — BME280 Arduino Guide](https://learn.adafruit.com/adafruit-bme280-humidity-barometric-pressure-temperature-sensor-breakout/arduino-test)
- [ROHM — BH1750FVI](https://www.rohm.com/)
- [Solomon Systech — SSD1306](https://www.solomon-systech.com/zh-hant/product/ssd1306)
- [Adafruit — HC-SR04 Documentation](https://learn.adafruit.com/ultrasonic-sonar-distance-sensors/downloads)
- [YF-S201 — Technical Documentation](https://components101.com/sites/default/files/component_datasheet/YF-S201-Datasheet.pdf)
- [FreeRTOS — Official Documentation](https://docs.freertos.org/)

# 17. Matriz Final de Cumplimiento del Challenge #2

| Requisito | Estado | Evidencia / Observación |
|---|---|---|
| ESP32 como plataforma principal | Implementado | Firmware `Programa_Final.ino` |
| Adquisición de nivel | Implementado | HC-SR04 |
| Adquisición de caudal | Implementado | YF-S201 + ISR |
| Variables ambientales | Implementado | BME280 + BH1750 |
| Adquisición mediante tarea separada | Implementado | `sensingTask` con FreeRTOS |
| Fusión de variables | Implementado | `riskScore` |
| Histéresis y confirmación temporal | Implementado | `HYST_D`, `CONFIRM_MS` |
| Alertas locales | Implementado | OLED, LEDs y buzzer |
| Dashboard web | Implementado | Servidor HTTP embebido |
| Histórico de datos | Implementado | 180 muestras / 15 min aprox. |
| Registro de eventos | Implementado | Buffer de hasta 20 eventos |
| Configuración persistente | Implementado | `Preferences` |
| Detección de fallo de nivel | Implementado | Ausencia de eco durante 6 evaluaciones |
| WLAN institucional o externa | No implementado | Se utilizó Access Point propio del ESP32 |
| MQTT | No utilizado | No forma parte de la implementación final |
| Wokwi | No utilizado | Se trabajó con prototipo físico |
| Calibración metrológica formal | No realizada | Trabajo futuro |
| Caracterización energética | No realizada | Trabajo futuro |
| Validación cuantitativa formal | No realizada | Se realizó validación funcional |