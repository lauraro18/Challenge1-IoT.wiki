# IoT-HydroAlert: Challenge #3
 
**Universidad de La Sabana, Facultad de Ingeniería (2026-2)**  
**Integrantes:** Andrés Felipe Azcona Gómez, Martín Polo Santini, Laura Sofía González Rodríguez  
**Docente:** Andrés Felipe Beltrán Pinzón
 
## Tabla de Contenido
 
- **[1. Resumen, Contexto y Objetivos](#1-resumen-contexto-y-objetivos)**
  - [1.1 ¿Qué es IoT-HydroAlert?](#11-qué-es-iot-hydroalert)
  - [1.2 Abstract](#12-abstract)
  - [1.3 Problema y Motivación](#13-problema-y-motivación)
  - [1.4 Objetivos](#14-objetivos)
- **[2. Requerimientos y Restricciones](#2-requerimientos-y-restricciones)**
  - [2.1 Qué Tiene que Cumplir el Sistema](#21-qué-tiene-que-cumplir-el-sistema)
  - [2.2 Restricciones de Diseño](#22-restricciones-de-diseño)
- **[3. Arquitectura](#3-arquitectura)**
  - [3.1 Idea General](#31-idea-general)
  - [3.2 Diagrama de Bloques](#32-diagrama-de-bloques)
  - [3.3 Cómo Viajan los Datos](#33-cómo-viajan-los-datos)
  - [3.4 Seguridad](#34-seguridad)
- **[4. Diseño por Módulos](#4-diseño-por-módulos)**
  - [4.1 Nodo ESP32](#41-nodo-esp32)
  - [4.2 Gateway (Raspberry Pi)](#42-gateway-raspberry-pi)
  - [4.3 Ubidots](#43-ubidots)
  - [4.4 Módulo de Inteligencia Artificial](#44-módulo-de-inteligencia-artificial)
  - [4.5 Fusión de Señales](#45-fusión-de-señales)
  - [4.6 Diagramas UML](#46-diagramas-uml)
  - [4.7 Esquemático y Pines](#47-esquemático-y-pines)
  - [4.8 Estándares de Ingeniería](#48-estándares-de-ingeniería)
- **[5. Pruebas, Resultados y Análisis](#5-pruebas-resultados-y-análisis)**
  - [5.1 Pruebas Realizadas](#51-pruebas-realizadas)
  - [5.2 Análisis de Resultados](#52-análisis-de-resultados)
- **[6. Modelo de Negocio y Costos](#6-modelo-de-negocio-y-costos)**
  - [6.1 Propuesta de Valor y Clientes](#61-propuesta-de-valor-y-clientes)
  - [6.2 Costos del Prototipo](#62-costos-del-prototipo)
  - [6.3 Escalabilidad](#63-escalabilidad)
- **[7. Roles y Contribuciones](#7-roles-y-contribuciones)**
- **[8. Conclusiones, Retos y Trabajo Futuro](#8-conclusiones-retos-y-trabajo-futuro)**
  - [8.1 Qué Cambió Respecto al Challenge #2](#81-qué-cambió-respecto-al-challenge-2)
  - [8.2 Conclusiones](#82-conclusiones)
  - [8.3 Retos que Tuvimos](#83-retos-que-tuvimos)
  - [8.4 Trabajo Futuro](#84-trabajo-futuro)
- **[9. Declaración del Uso de Inteligencia Artificial](#9-declaración-del-uso-de-inteligencia-artificial)**
  - [9.1 IA Consultada para Desarrollar el Proyecto](#91-ia-consultada-para-desarrollar-el-proyecto)
  - [9.2 Qué Hizo la IA y Qué Hicimos Nosotros](#92-qué-hizo-la-ia-y-qué-hicimos-nosotros)
  - [9.3 Cómo Validamos lo que Dijo la IA](#93-cómo-validamos-lo-que-dijo-la-ia)
  - [9.4 IA Dentro del Producto](#94-ia-dentro-del-producto)
- **[10. Video, Anexos y Referencias](#10-video-anexos-y-referencias)**
  - [10.1 Video de Validación](#101-video-de-validación)
  - [10.2 Anexos](#102-anexos)
  - [10.3 Referencias](#103-referencias)
---
 
# 1. Resumen, Contexto y Objetivos
 
## 1.1 ¿Qué es IoT-HydroAlert?
 
**IoT-HydroAlert** es un sistema de bajo costo para vigilar el agua de tanques y reservorios en Sabana Centro (Cundinamarca) y avisar cuando hay riesgo de que se acabe. En el Challenge #2 armamos un nodo con ESP32 que mide el nivel y el caudal del agua, y también la temperatura, la humedad, la presión y la luz. Ese nodo avisa en el sitio con una pantalla, unas luces y una alarma sonora con parlante.
 
En este Challenge #3 lo convertimos en un sistema completo. El ESP32 manda sus datos por **MQTT** a un **Gateway** (una Raspberry Pi) que los guarda en una base de datos **SQLite**, hace cálculos con ellos y los reenvía a **Ubidots**, una plataforma en la nube donde las autoridades ven un tablero desde cualquier parte de Colombia. También agregamos un **módulo de Inteligencia Artificial** que lee el histórico y escribe una recomendación. El tablero local y el de la nube piden usuario y contraseña.
 
Algo que tuvimos claro desde el principio: la alarma del sitio tiene que sonar aunque se caigan el WiFi, el Gateway, internet o la IA. La nube y la IA ayudan a decidir, pero la alarma nunca depende de ellas.
 
## 1.2 Abstract
 
**IoT-HydroAlert** is a low-cost IoT system that monitors water tanks and reservoirs in the Sabana Centro region (Cundinamarca, Colombia) and issues early warnings of water shortage. An ESP32 node measures water level, flow, temperature, humidity, pressure and light, and raises local alarms with an OLED display, LEDs and a speaker that can be silenced from a password-protected web dashboard or remotely. The node sends its data over MQTT to a Raspberry Pi gateway, which stores it in SQLite, computes averages, the level drop rate and a risk state, and forwards the results over MQTT to the Ubidots cloud, where authorized users can see a global dashboard. An Artificial Intelligence module uses the stored history to produce recommendations for local authorities. The prototype was tested to check the alerts, the access control and the recovery from network failures.
 
## 1.3 Problema y Motivación
 
En 2026 El Niño llegó antes de lo esperado. Hay menos lluvia y más evaporación [1], y la CAR identificó 20 municipios de Cundinamarca en riesgo extremo de desabastecimiento [2]. Bogotá identificó 16 escenarios de riesgo crítico, entre ellos que falte agua potable y que bajen los embalses [3], y por eso se ordenaron planes de contingencia que necesitan monitoreo continuo [4].
 
El problema es que casi no hay herramientas comunitarias que crucen el agua (nivel y caudal) con el clima (temperatura, humedad, presión y radiación). Un tanque bajo no es lo mismo que un tanque bajo con mucho calor y poca reposición: si se cruzan los datos se puede avisar antes y no cuando ya es tarde. Además, las autoridades necesitan ver qué pasa sin ir hasta el sitio, y que alguien les ayude a interpretar los datos.
 
En resumen, el reto pide un sistema que mida nivel y/o caudal y variables del clima, genere alertas con fusión de señales y las muestre en el sitio, en un tablero local y en uno global, ambos con acceso restringido. Los datos deben ir por MQTT del dispositivo a un Gateway (Raspberry Pi) y de ahí a la nube, y se debe integrar un módulo de IA.
 
## 1.4 Objetivos
 
**Objetivo general.** Desarrollar un prototipo de sistema IoT de bajo costo que mida el nivel y el caudal del agua junto con el clima, genere alertas por fusión de señales y las muestre en el sitio y en tableros local y global, con un Gateway que guarda los datos y un módulo de IA que apoye las decisiones de las autoridades.
 
**Objetivos específicos:**
 
1. Medir nivel y caudal con un error menor al 5 % frente a una referencia.
2. Medir y publicar en tareas independientes del hilo principal, con FreeRTOS e ISR.
3. Llevar los datos por MQTT hasta Ubidots, pasando por SQLite, en menos de 10 segundos.
4. Generar alertas por fusión de señales en el sitio y a distancia.
5. Dejar entrar solo a usuarios autorizados en la red del Gateway, el tablero local y el tablero global.
6. Seguir funcionando con la alarma local, reconectarse solo y medir cuántas lecturas se pierden si se cae el WiFi o el broker.
7. Integrar una IA con recomendaciones coherentes con los datos.
---
 
# 2. Requerimientos y Restricciones
 
## 2.1 Qué Tiene que Cumplir el Sistema
 
| Lo que pide el reto | Cómo lo resolvemos |
|---|---|
| ESP32 como dispositivo y Raspberry Pi como Gateway | Nodo con ESP32 DevKit y Gateway con Raspberry Pi |
| Medir y transmitir en ISR o hilos independientes | `sensorTask` de FreeRTOS, ISR para el caudalímetro, tarea de audio y cliente MQTT en su propia tarea |
| Nivel, caudal y clima | HC-SR04, YF-S201, BME280 y BH1750 |
| Fusión de señales para generar alertas válidas | Nivel y caudal en el nodo (el peor de los dos) y tendencia con clima en el Gateway |
| Alarma física y variables visibles en el dispositivo | OLED, LED verde, LED rojo y parlante con amplificador PAM8403 |
| Poder desactivar la alarma física | Botón del tablero local y comando remoto desde el Gateway o Ubidots |
| Tablero local con acceso restringido | Servidor web del ESP32 con usuario y contraseña |
| MQTT del dispositivo al Gateway, con base de datos y procesamiento | Mosquitto y SQLite en la Raspberry Pi, con cálculos en Python |
| MQTT del Gateway a la nube y tablero global restringido | Publicación a Ubidots y dashboard con usuarios |
| Valor actual, histórico, alertas y notificaciones | Tableros con gráficas y eventos de Ubidots |
| Módulo de IA justificado | Módulo de IA en el Gateway que usa el histórico guardado |
 
Además nos pusimos requisitos propios: error menor al 5 %, menos de 10 s hasta Ubidots, que la alarma local funcione sin red, que el nodo se reconecte solo tras una caída, que SQLite conserve los datos tras un reinicio, que nadie entre sin credenciales y que las claves no queden en el repositorio.
 
## 2.2 Restricciones de Diseño
 
- **Técnicas.** El ESP32 tiene poca memoria y trabaja a 3,3 V, así que el histórico largo y la IA los movimos al Gateway. El pin ECHO del HC-SR04 sale a 5 V y hay que protegerlo con un divisor de tensión, como aprendimos en el Challenge #1. Los sensores tienen ruido y por eso se filtran las lecturas.
- **Económicas.** Tiene que ser barato. El nodo del Challenge #2 costó unos $134.470 COP y ahora se suma el Gateway y los planes de Ubidots y de la IA (sección 6).
- **Regulatorias.** El sistema mide agua y clima, no datos de personas, pero los usuarios de los tableros tienen correo y contraseña, y por eso aplica la Ley 1581 de 2012 de datos personales [14]. A la API de IA solo le mandamos números del tanque.
- **De espacio.** El nodo va en una caja pequeña junto al tanque. Nuestra carcasa no tiene certificación IP; para instalarlo en campo habría que usar una con protección adecuada [8] y un ultrasónico a prueba de agua.
- **De escalabilidad.** Cada nodo tiene un identificador único (por ejemplo `esp32-01`) que va en el mensaje y en los tópicos de estado, configuración y comandos, así que se pueden sumar más nodos al mismo Gateway. En las pruebas usamos uno.
- **De tiempo.** Tuvimos cinco semanas, con el prototipo congelado el 13 de noviembre. Por eso nos enfocamos en que el flujo completo funcionara antes de pulir cosas como el cifrado TLS.
- **De seguridad.** Nadie en la misma red WiFi debería poder ver ni mandar nada sin credenciales.
---
 
# 3. Arquitectura
 
## 3.1 Idea General
 
Dividimos el trabajo en capas para que cada una haga lo que mejor sabe. El **nodo ESP32** mide, decide el estado de riesgo y avisa en el sitio; es lo único que tiene que funcionar para que suene la alarma. El **Gateway** guarda los datos, calcula lo que un microcontrolador pequeño no debería calcular (como tendencias) y hace de puente con la nube. **Ubidots** permite ver todo desde cualquier lugar. Y la **IA** convierte el histórico en una recomendación fácil de leer.
 
## 3.2 Diagrama de Bloques
 
```mermaid
flowchart LR
  subgraph NODO["Nodo IoT (ESP32)"]
    S1["HC-SR04\n(nivel)"]
    S2["YF-S201\n(caudal, ISR)"]
    S3["BME280\n(T, HR, presión)"]
    S4["BH1750\n(luz)"]
    ESP["ESP32\nsensorTask + estado"]
    ACT["OLED, LEDs\ny parlante (PAM8403)"]
    WEB["Tablero local\n(login)"]
    S1 --> ESP
    S2 --> ESP
    S3 --> ESP
    S4 --> ESP
    ESP --> ACT
    ESP --> WEB
  end
  subgraph GW["Gateway (Raspberry Pi)"]
    MQ["Mosquitto\n(broker local)"]
    SUB["Suscriptor Python"]
    DB[("SQLite")]
    PROC["Procesamiento:\npromedios, tasa de descenso,\ntendencia"]
    IA["Módulo de IA"]
    PUB["Publicador a Ubidots"]
    MQ --> SUB --> DB
    DB --> PROC --> PUB
    DB --> IA --> PUB
  end
  subgraph CLOUD["Nube"]
    UB["Ubidots\n(tablero global, eventos)"]
    API["Servicio de IA"]
  end
  ESP -- "MQTT\n(red HydroAlert-NET)" --> MQ
  MQ -- "comandos y config" --> ESP
  PUB -- "MQTT" --> UB
  IA -.-> API
  AUT(["Autoridades"]) --> WEB
  AUT --> UB
```
 
## 3.3 Cómo Viajan los Datos
 
1. El nodo mide cada 500 ms y calcula su estado (NORMAL, ADVERTENCIA o CRÍTICO) con el nivel y el caudal.
2. Cada 5 s (el intervalo se puede cambiar desde el Gateway) publica una lectura por MQTT al Mosquitto de la Raspberry Pi.
3. El Gateway recibe el mensaje, lo valida y lo guarda en SQLite.
4. Con lo guardado calcula promedios, tasa de descenso y el estado con tendencia.
5. Envía las variables y el estado a Ubidots por MQTT.
6. El módulo de IA usa el histórico para generar una recomendación.
7. Ubidots muestra el tablero global y manda las notificaciones. El tablero local muestra el estado del nodo, y el Gateway tiene su propio tablero donde se ven los nodos.
Usamos **MQTT** porque es liviano y pensado para dispositivos con pocos recursos [5], y **Mosquitto** como broker porque es gratis, funciona bien en una Raspberry Pi y soporta usuarios y permisos [9]. Estos son los tópicos que usa el nodo:
 
| Tópico | Quién publica | Para qué |
|---|---|---|
| `hydroalert/esp32/sensores` | ESP32 | Lectura completa en JSON, cada 5 s (QoS 1) |
| `hydroalert/esp32/estado/{nodo}` | ESP32 | `online` u `offline` (Last Will, retenido) |
| `hydroalert/esp32/comandos` | Gateway | Silenciar la alarma de todos los nodos |
| `hydroalert/esp32/comandos/{nodo}` | Gateway | Silenciar la alarma de un solo nodo |
| `hydroalert/esp32/config/{nodo}` | Gateway | Umbrales de nivel, caudal mínimo e intervalo de publicación (retenido) |
 
Ejemplo de mensaje de telemetría (el nivel va en porcentaje y la radiación se estima a partir de la luz):
 
```json
{
  "nodo": "esp32-01",
  "timestamp": 1763000000,
  "nivel_agua": 51.2,
  "caudal": 1.8,
  "temperatura": 22.4,
  "humedad": 55.0,
  "presion": 748,
  "radiacion": 316.0
}
```
 
Usamos QoS 1 para que el broker confirme la recepción de cada lectura (QoS 0 no confirma y QoS 2 es más pesado para un microcontrolador). El *Last Will* hace que el broker avise `offline` si el nodo se cae sin despedirse, y así sabemos si está vivo. El nodo toma la hora por NTP a través del Gateway; si todavía no la tiene, omite el `timestamp` y el Gateway usa la suya. Si el sensor de nivel no responde, el nivel se envía como `null`.
 
## 3.4 Seguridad
 
- **Red:** el Gateway crea su propia red WiFi (`HydroAlert-NET`) protegida con contraseña WPA2, y el nodo y el broker trabajan dentro de esa red. Por eso no hay que exponer el broker a internet.
- **Broker:** el nodo se conecta al Mosquitto de la Raspberry sin enviar usuario ni contraseña, así que la protección del broker es que solo se puede llegar a él desde esa red privada. Para una red real habría que agregarle usuario, contraseña y permisos por tópico.
- **Tablero local:** autenticación HTTP Basic [6]. Sin credenciales no se entrega ni la página ni los datos.
- **Ubidots:** usuarios de solo lectura para las autoridades, y el token del dispositivo no se comparte.
- **Claves y tokens:** en el firmware las contraseñas están definidas al inicio del archivo; para el repositorio las cambiamos por valores de ejemplo.
El HTTP Basic no cifra las credenciales y el broker usa el puerto 1883 sin TLS, así que en una red real habría que usar HTTPS y MQTT cifrado. Lo dejamos como mejora futura.
 
---
 
# 4. Diseño por Módulos
 
## 4.1 Nodo ESP32
 
El nodo es el del Challenge #2 con varias mejoras. Mide el nivel con el HC-SR04 [18] y lo pasa a porcentaje así:
 
$$ \text{nivel}\,\% = \frac{7 - d}{7 - 3}\times 100 $$
 
donde $d$ es la distancia al agua en cm. En nuestra maqueta el tanque vacío queda a 7 cm del sensor y el lleno a 3 cm. El caudal lo mide el YF-S201 [17] con una ISR que cuenta pulsos (el sensor entrega 7,5 Hz por cada L/min), y el BME280 [16] y el BH1750 dan temperatura, humedad, presión y luz. La luz se convierte a una radiación aproximada multiplicándola por 0,0079.
 
El estado del nodo sale de dos señales: la distancia al agua y el caudal (esta última solo si se activa "vigilar caudal"). Se toma **el peor de los dos**. Por defecto avisa ADVERTENCIA cuando el nivel baja de 60 % (distancia mayor a 4,6 cm) y CRÍTICO cuando baja de 30 % (distancia mayor a 5,8 cm), y los umbrales se pueden cambiar desde el tablero o desde el Gateway. Para que el estado no parpadee, un cambio debe sostenerse 3 s y se usa una histéresis de 1 cm (y de 0,1 L/min en el caudal). Si el HC-SR04 no responde seis veces seguidas (unos 3 s), el nodo marca fallo del sensor y pasa a ADVERTENCIA, nunca a CRÍTICO por sí solo.
 
El código corre con FreeRTOS [13] y el núcleo Arduino del ESP32 [12] y está repartido en tareas: `sensorTask` lee los sensores, evalúa el estado y publica; `audioTask` reproduce el audio de la alarma; el cliente MQTT corre en su propia tarea (esp-mqtt); y el `loop()` atiende el servidor web, la pantalla y las salidas. La ISR cuenta los pulsos del caudalímetro, y una sección crítica protege la lista de eventos que escriben varias tareas.
 
Lo nuevo de este reto es que el nodo ya no depende solo de su Access Point: se conecta como cliente a la red del Gateway, publica por MQTT y se reconecta solo si se cae el WiFi o la Raspberry. Mantiene su Access Point (`HydroAlert-WIFI`) como respaldo, pide usuario y contraseña en el tablero local, y puede cambiar sus umbrales y su intervalo de publicación con los mensajes de configuración del Gateway. La alarma sonora ahora es un audio guardado en la memoria del ESP32 que sale por el DAC al amplificador PAM8403 y un parlante, y se silencia desde el tablero local o con un comando remoto: el audio se apaga, pero el LED rojo y la pantalla siguen mostrando el estado. El silencio solo dura mientras haya emergencia. El tablero local también tiene un botón para probar las alarmas.
 
## 4.2 Gateway (Raspberry Pi)
 
Tiene cuatro piezas. **Mosquitto** recibe los mensajes del nodo. Un **suscriptor en Python** los valida y los guarda en **SQLite** [10], donde quedan las lecturas, los eventos, los promedios y las respuestas de la IA. Un **procesador** calcula los promedios y la tendencia. Y un **publicador** reenvía todo a Ubidots. Los programas corren como servicios para que arranquen solos. El Gateway también tiene un tablero propio, donde se ven los nodos y desde el cual se cambian los umbrales de nivel y de caudal y el intervalo de publicación de cada nodo. Esos cambios le llegan al nodo por el tópico de configuración.
 
El Gateway calcula la tasa de descenso comparando el nivel actual con el de hace aproximadamente una hora. Con esa tasa estima cuántas horas faltan para llegar al nivel crítico, suponiendo que el consumo se mantiene igual. También calcula un índice de riesgo de 0 a 10 que combina el nivel, el caudal, la evaporación, las olas de calor y la tasa de descenso. Si el nodo deja de enviar datos por 60 segundos, el Gateway lo registra como fallo, y si Ubidots no responde, guarda los datos y los reenvía después.
 
## 4.3 Ubidots
 
El Gateway se conecta por MQTT al broker de Ubidots [11] (`industrial.api.ubidots.com`, puerto 1883, con el token como usuario) y publica en `/v1.6/devices/{etiqueta del dispositivo}`:
 
```json
{
  "nivel_agua":  {"value": 51.2, "timestamp": 1763000000000},
  "caudal":      {"value": 1.8},
  "temperatura": {"value": 22.4},
  "tasa_descenso": {"value": 4.2},
  "estado": {"value": 1, "context": {"texto": "ADVERTENCIA"}}
}
```
 
Las variables son nivel (`nivel_agua`), caudal, temperatura, humedad, presión, radiación, tasa de descenso, horas a nivel crítico, estado (0 NORMAL, 1 ADVERTENCIA, 2 CRÍTICO), estado del nodo (online u offline) y la recomendación de la IA. El tablero muestra el valor actual, gráficas del histórico y las alertas, y un evento de Ubidots manda la notificación cuando el estado pasa a ADVERTENCIA o CRÍTICO. El tablero solo se comparte con usuarios autorizados de solo lectura.

El Gateway publica en tres dispositivos de Ubidots: sabana-hidro-01 (nivel, caudal y tasa de descenso), sabana-meteo-01 (temperatura, humedad, presión, radiación y evaporación) y sabana-intel-01 (índice de riesgo, predicción a 24 horas, anomalía y recomendación). Desde Ubidots también se puede silenciar la alarma, y la orden llega al nodo por MQTT.
 
## 4.4 Módulo de Inteligencia Artificial

La fusión por reglas dice en qué estado está el tanque, pero no responde preguntas como cuánta agua habrá mañana, cuántas horas faltan para quedarse sin agua o si la captación está fallando. Por eso el Gateway incluye un módulo de IA que, con las mismas variables que ya recibe del nodo, entrega tres predicciones:

| Pregunta | Qué entrega el modelo | Variable en Ubidots |
|---|---|---|
| ¿Cómo estará el tanque dentro de 24 horas? | Nivel esperado en % (regresión) | `pred_nivel_24h` |
| ¿Cuántas horas faltan para el nivel crítico? | Horas, con un tope de 72 (regresión) | `tiempo_critico` |
| ¿La captación está fallando? | Probabilidad de falla; si pasa de 0,5 se marca anomalía (clasificación) | `anomalia` |

### 4.4.1 Datos para entrenar

Un modelo de este tipo necesita meses de historia y nuestro prototipo lleva pocos días funcionando. Además, no tenemos un río cerca para instalar el nodo. También revisamos los datos abiertos del IDEAM en datos.gov.co (conjunto *Nivel Instantáneo del Río* [22]): las estaciones de nivel más cercanas a Cajicá (Universidad de La Sabana en Chía, Zipaquirá y Suesca) dejaron de reportar en julio de 2026. Por eso armamos la base de entrenamiento en dos partes.

**1. Datos reales de Cajicá (4,918° N, 74,028° O, 2.560 m):**

- **Clima horario** del 24/09/2025 al 15/11/2026: temperatura, humedad relativa, presión, radiación solar, lluvia y evapotranspiración de referencia (ET0 FAO). Viene del reanálisis ERA5 de Copernicus/ECMWF, consultado con la API de Open-Meteo [19]. Son 10.032 horas.
- **Caudal diario del río** en el punto de captación, del sistema global de alertas de inundación GloFAS de Copernicus [20]. Son 418 días, entre 0,86 y 16,1 m³/s, con un promedio de 3,0 m³/s.
- **Medidas del prototipo:** el ultrasónico queda a 102 cm del fondo con el tanque vacío, y el nivel es normal mientras el sensor mida 90 cm o menos.

**2. Ampliación con un modelo físico del tanque.** Con esos datos reales calculamos el nivel cada 10 minutos con un balance de masa:

$$ V_{t+\Delta t} = V_t + \big(Q_{entrada} - Q_{consumo}\big)\,\Delta t + \big(P - ET_0\big)\,A\,\Delta t $$

donde:

- $V$ es el volumen del tanque (1 m³) y $A$ su área.
- $P$ es la lluvia real y $ET_0$ la evaporación real.
- $Q_{entrada}$ es lo que entra por la captación. Toma su capacidad (7 L/min) mientras el río trae al menos 2 m³/s, y menos cuando baja: $Q_{entrada} = 7\cdot\min(1,\ Q_{río}/2)^{1{,}5}$.
- $Q_{consumo}$ es el consumo comunitario. Tiene picos en la mañana (6 a 9 h) y en la tarde (18 a 21 h), y sube 3 % por cada grado sobre 16 °C.

También incluimos **fallas de captación**: taponamientos parciales que dejan pasar entre 0 y 60 % del caudal durante 1 a 8 horas, unas dos veces por semana. Son los eventos que el detector de anomalías aprende a reconocer. A cada lectura le agregamos el ruido de los sensores (±0,3 cm en el HC-SR04, ±0,15 °C en el BME280). El caudalímetro no registra flujos menores a 1 L/min, igual que el YF-S201 real.

El resultado son **60.000 registros cada 10 minutos** (del 25/09/2025 al 15/11/2026), con las mismas columnas que el Gateway guarda en SQLite. La tasa de descenso, el índice de riesgo y el nivel de alerta se calcularon con el mismo `fusion.py` del Gateway. El tanque estuvo 85 % del tiempo en estado normal, 3 % en advertencia y 12 % en crítico, y 5,8 % de los registros tienen falla de captación.

![Clima real de Cajicá](https://raw.githubusercontent.com/wiki/lauraro18/Challenge1-IoT/images/ia/fig1_clima_real.png)

*Figura 1. Clima real de Cajicá usado para entrenar. La temperatura tiene su mínimo hacia las 6 h y su máximo hacia las 13 h, y la humedad hace lo contrario. La lluvia tiene dos temporadas: abril-mayo y octubre-noviembre.*

### 4.4.2 Variables de entrada

Solo usamos variables que el Gateway tiene en tiempo real. Así el modelo funciona igual en el entrenamiento y en la Raspberry:

| Variable | Origen |
|---|---|
| Nivel de agua (%) | HC-SR04 del nodo |
| Caudal de entrada (L/min) | YF-S201 del nodo |
| Temperatura, humedad, presión | BME280 del nodo |
| Radiación (W/m²) | BH1750 del nodo |
| Tasa de descenso (%/h) | Calculada por el Gateway (sección 4.2) |
| Hora del día | Reloj del Gateway (hora de Colombia) |
| Fenómeno de El Niño (0/1) | Configuración del Gateway (activo en 2026) |

Dejamos por fuera dos cosas a propósito:

- **El caudal del río y la lluvia:** el prototipo no los mide, aunque estén en la base.
- **El mes:** con solo 14 meses de datos, cada mes aparece una o dos veces, y el modelo terminaba aprendiendo "lo que pasó ese mes" en lugar de patrones generales. Al quitarlo, el error en meses no vistos bajó.

### 4.4.3 Modelo elegido y por qué

Usamos **Gradient Boosting con histogramas** (`HistGradientBoostingRegressor` y `HistGradientBoostingClassifier` de scikit-learn [21]): un conjunto de árboles de decisión pequeños, donde cada árbol corrige el error de los anteriores. Lo escogimos por cuatro razones:

1. **Funciona bien con datos de tabla** como los nuestros, donde importan combinaciones como "caudal bajo a la hora en que normalmente entra agua".
2. **Entrena en segundos** en un computador común sin tarjeta gráfica, y predice en milisegundos en la Raspberry Pi 5.
3. **Se puede explicar:** se puede medir qué variable pesa más en cada predicción (Figura 5).
4. Una red recurrente (LSTM) necesitaría mucha más historia y capacidad de cómputo, y sería más difícil de defender con 60.000 registros.

Tomamos tres decisiones de diseño a partir de las pruebas:

- **Predecir el cambio y no el nivel.** El modelo estima cuánto va a subir o bajar el tanque en 24 h y se lo sumamos al nivel actual. Además, aplicamos solo la mitad del cambio predicho:

$$ \hat n_{t+24h} = n_t + 0{,}5\cdot \widehat{\Delta n}_{24h} $$

Este factor hace la predicción más conservadora cuando el clima no se parece al del entrenamiento, que fue justo lo que pasó con El Niño.
- **Pérdida de error absoluto y árboles conservadores:** profundidad máxima 4, al menos 200 registros por hoja y regularización L2. Con árboles más grandes el modelo memorizaba el entrenamiento y empeoraba en meses nuevos.
- **Clases balanceadas en el detector de fallas.** Solo el 5,8 % de los registros son fallas. Sin balancear, el modelo aprendería a decir siempre "no hay falla".

### 4.4.4 Cómo lo evaluamos

Separamos los datos **por fecha**, no al azar:

- **Entrenamiento:** del 25/09/2025 al 14/09/2026 (51.072 registros).
- **Prueba:** del 15/09/2026 al 15/11/2026 (8.928 registros), periodo que el modelo nunca vio.

Si se separa al azar, horas vecinas casi idénticas quedan en los dos grupos y el modelo parece mejor de lo que es. Para saber si el modelo aporta algo, lo comparamos con reglas simples que cualquiera podría usar:

| Predicción | Modelo IA | Comparación 1 | Comparación 2 |
|---|---|---|---|
| Nivel a 24 h (error absoluto medio, puntos de %) | **12,4** | 13,4 (suponer que no cambia) | 27,7 (extrapolar la tasa de descenso) |
| Horas hasta nivel crítico (error absoluto medio) | **7,5 h** | 14,9 h (regla anterior: (nivel − 30) / tasa) | 35,6 h (valor fijo) |
| Falla de captación | **F1 = 0,79** (recall 0,93, precisión 0,68) | — | — |

![Errores del modelo frente a las reglas simples](https://raw.githubusercontent.com/wiki/lauraro18/Challenge1-IoT/images/ia/fig3_errores.png)

*Figura 2. Error de las predicciones en el periodo de prueba. Más bajo es mejor.*

El nivel a 24 h es lo más difícil, porque depende de cuánta gente use agua mañana y de si la captación se tapa. Por eso "suponer que no cambia" es una comparación exigente. Para comprobar que la mejora no era suerte de una sola fecha de corte, repetimos el entrenamiento con cuatro fechas distintas. El modelo fue mejor en las cuatro:

| Entrena hasta | Modelo IA | Suponer que no cambia |
|---|---|---|
| 15/03/2026 | 10,4 | 11,0 |
| 15/05/2026 | 12,1 | 12,8 |
| 15/07/2026 | 15,4 | 15,7 |
| 15/09/2026 | 12,4 | 13,4 |

![Predicción frente al nivel real](https://raw.githubusercontent.com/wiki/lauraro18/Challenge1-IoT/images/ia/fig2_prediccion_vs_real.png)

*Figura 3. Semana del periodo de prueba. La línea punteada es lo que el modelo predijo 24 horas antes para cada momento; las franjas rojas son fallas de captación.*

En la detección de fallas, el modelo encontró 93 % de las fallas del periodo de prueba (recall). A cambio, de cada 10 alertas unas 3 son falsas (precisión 0,68). Preferimos ese balance: para un acueducto comunitario es peor no enterarse de una captación tapada que revisar una que estaba bien.

![Matriz de confusión del detector de fallas](https://raw.githubusercontent.com/wiki/lauraro18/Challenge1-IoT/images/ia/fig4_confusion_fallas.png)

*Figura 4. Matriz de confusión del detector de fallas de captación en el periodo de prueba.*

Para entender en qué se fija cada modelo, desordenamos una variable a la vez y medimos cuánto empeora (importancia por permutación):

- **El nivel a 24 h** depende sobre todo del nivel actual, del caudal de entrada y de la humedad. La humedad funciona como señal de lluvia: con el aire húmedo hay menos consumo y más agua.
- **El detector de fallas** se fija en el caudal de entrada, el nivel y la tasa de descenso. Tiene sentido físico: una captación tapada deja entrar menos agua y el tanque empieza a bajar.

![Importancia de las variables](https://raw.githubusercontent.com/wiki/lauraro18/Challenge1-IoT/images/ia/fig5_importancia.png)

*Figura 5. Importancia de cada variable en los modelos de nivel y de fallas.*

### 4.4.5 Cómo lo integramos en el Gateway

Entrenamos en un computador y a la Raspberry solo le llevamos los **pesos**. Exportamos los árboles de los tres modelos a un archivo JSON (`modelos/hydroalert_modelo.json`, 718 KB) que guarda, para cada nodo de cada árbol, la variable, el umbral, los hijos y el valor de la hoja. En la Raspberry, `modelo_ia.py` recorre esos árboles con Python puro. Así:

- **La Raspberry no entrena ni necesita scikit-learn.** Un modelo guardado con `joblib` solo abre con la misma versión de la librería con la que se entrenó, y eso es una fuente común de fallas.
- **Comprobamos que el predictor exportado da exactamente el mismo resultado que scikit-learn**, en 300 registros de prueba (diferencia 0).

```mermaid
flowchart LR
    A[ESP32<br/>nivel, caudal, clima] -->|MQTT| B[Mosquitto]
    B --> C[main.py<br/>guarda en SQLite]
    C --> D[fusion.py<br/>tasa de descenso, riesgo]
    D --> E[ia_module.py]
    F[(modelos/<br/>hydroalert_modelo.json)] --> E
    E --> G[pred_nivel_24h<br/>tiempo_critico<br/>anomalia]
    G --> H[SQLite y tablero local]
    G -->|MQTT| I[Ubidots]
```

Con cada lectura del nodo, `ia_module.py` hace lo siguiente:

1. Arma las variables de entrada. La hora se toma en horario de Colombia, porque la Raspberry puede estar en UTC.
2. Ejecuta los tres modelos y guarda sus resultados en SQLite junto con la lectura.
3. Los publica en Ubidots (`pred_nivel_24h`, `tiempo_critico`, `anomalia`).

La recomendación al operador usa las horas a nivel crítico que predice el modelo. Si el archivo de pesos falta o algo falla, el Gateway sigue funcionando con las reglas anteriores: el módulo de IA nunca detiene la operación ni controla la alarma física.

En el **tablero del Gateway**, la gráfica de cada nodo muestra:

- el nivel real;
- la predicción de la IA, dibujada 24 horas adelante (se ve hacia dónde va el tanque y, después, si acertó);
- las anomalías detectadas;
- un resumen del modelo y sus métricas.

En **Ubidots**, el widget *Tendencia de Nivel vs Predicción* muestra `nivel_agua` y `pred_nivel_24h` en la misma gráfica.

### 4.4.6 Limitaciones

- **El nivel del tanque viene del modelo físico, no de mediciones.** El clima y el caudal del río son reales, pero el nivel y las fallas salen del modelo del tanque. Cuando el prototipo acumule semanas de mediciones propias, el siguiente paso es volver a entrenar con ellas y comparar.
- **La mejora en el nivel a 24 h es modesta**, de 7 % frente a suponer que no cambia, porque el consumo de mañana es difícil de prever. Donde el modelo aporta más es en las horas a nivel crítico (la mitad del error de la regla anterior) y en la detección de fallas.
- **Hay fallas que el detector no ve.** Si la captación se tapa parcialmente con el tanque lleno, el flotador ya está limitando la entrada y el caudal se ve normal.
- **El Niño casi no influye en el modelo**, porque en los datos reales de Cajicá de estos meses el río no bajó tanto como esperábamos.

## 4.5 Fusión de Señales
 
En el nodo la fusión es de **nivel y caudal**: se evalúa cada señal por separado y el estado final es el peor de las dos (si el caudalímetro está activado). Esto lo hace útil para detectar dos problemas distintos: un tanque que baja, y un llenado que se cortó aunque el tanque todavía tenga agua.
 
| Señal | ADVERTENCIA | CRÍTICO |
|---|---|---|
| Nivel (distancia al agua) | mayor a 4,6 cm (menos de 60 %) | mayor a 5,8 cm (menos de 30 %) |
| Caudal (solo si se vigila) | menor a 2,0 L/min | menor a 0,5 L/min |
| Sensor de nivel sin eco | ADVERTENCIA | no pasa a CRÍTICO por sí solo |
 
En NORMAL se enciende el LED verde; en ADVERTENCIA el LED rojo parpadea; y en CRÍTICO el LED rojo queda fijo y suena la alarma (que se puede silenciar). El plan de trabajo habla de Normal, Precaución y Crítico, que son estos mismos tres niveles.
 
El clima (temperatura, humedad, presión y radiación) no cambia el estado del nodo: se publica y se guarda para que el Gateway y la IA lo usen al interpretar el riesgo, por ejemplo, un descenso con mucho calor y poca humedad es más preocupante. Además, el nodo no sabe qué tan rápido está bajando el tanque, así que el Gateway agrega la **tendencia**: sube el estado a ADVERTENCIA si el nivel baja más de 5 % por hora (o faltan menos de 6 horas para el nivel crítico) y a CRÍTICO si baja más de 10 % por hora (o faltan menos de 2 horas). La alarma física siempre la decide el nodo; el estado del Gateway se ve en Ubidots junto al del nodo.
 
## 4.6 Diagramas UML
 
**Secuencia de una alerta de extremo a extremo:**
 
```mermaid
sequenceDiagram
  autonumber
  participant S as Sensores
  participant E as ESP32
  participant M as Mosquitto (RPi)
  participant G as Gateway (Python)
  participant D as SQLite
  participant U as Ubidots
  participant A as Autoridad
  S->>E: Lecturas (cada 500 ms)
  E->>E: Evalúa nivel y caudal
  E->>E: Estado CRÍTICO confirmado (3 s)
  E->>E: Enciende LED rojo, audio y OLED
  E->>M: PUBLISH hydroalert/esp32/sensores (QoS 1)
  M->>G: Entrega el mensaje
  G->>D: INSERT en lecturas y eventos
  G->>G: Promedios, tasa de descenso, tendencia
  G->>U: PUBLISH /v1.6/devices/{dispositivo}
  U->>A: Notificación (evento)
  A->>M: Comando silenciar (tablero o Ubidots)
  M->>E: hydroalert/esp32/comandos
  E->>E: Apaga el audio, LED rojo sigue
```
 
**Estados del nodo:**
 
```mermaid
stateDiagram-v2
  [*] --> NORMAL
  NORMAL --> ADVERTENCIA: nivel < 60 % o caudal < 2,0 - mantenido 3 s
  ADVERTENCIA --> CRITICO: nivel < 30 % o caudal < 0,5 - mantenido 3 s
  CRITICO --> ADVERTENCIA: mejora a advertencia - mantenido 3 s
  ADVERTENCIA --> NORMAL: mejora a normal - mantenido 3 s
  NORMAL --> CRITICO: nivel < 30 % o caudal < 0,5 - mantenido 3 s
  CRITICO --> NORMAL: mejora a normal - mantenido 3 s
```
 
**Modelo de datos:**
 
```mermaid
erDiagram
  LECTURAS {
    int id PK
    text nodo
    int ts
    int recibido_ts
    real nivel_pct
    real caudal
    real temperatura
    real humedad
    real presion
    real radiacion
  }
  EVENTOS {
    int id PK
    text nodo
    int ts
    text tipo
    text estado_anterior
    text estado_nuevo
  }
  AGREGADOS {
    int id PK
    text nodo
    int ts
    int ventana_min
    real tasa_descenso_pct_h
    real horas_a_critico
    int score_gw
    text estado_gw
  }
  IA {
    int id PK
    text nodo
    int ts
    text resumen_json
    text respuesta_json
    int valida
    text fuente
  }
  LECTURAS ||--o{ EVENTOS : "genera"
  LECTURAS ||--o{ AGREGADOS : "se resume en"
  AGREGADOS ||--o{ IA : "alimenta"
```
 
**Clases del Gateway:**
 
```mermaid
classDiagram
  class Config {
    +broker_host
    +ubidots_token
    +clave_ia
    +cargar_env()
  }
  class Database {
    +crear_tablas()
    +guardar_lectura(lectura)
    +guardar_evento(evento)
    +ultimas_lecturas(nodo, minutos)
  }
  class Subscriber {
    +on_message(msg)
    +validar(json)
  }
  class Processor {
    +promedios(ventana)
    +tasa_descenso(puntos)
    +horas_a_critico(nivel, tasa)
    +estado_con_tendencia(nivel, tasa)
  }
  class UbidotsPublisher {
    +publicar(variables)
  }
  class AIModule {
    +generar_recomendacion()
    +validar(respuesta)
  }
  Subscriber --> Database
  Processor --> Database
  AIModule --> Database
  Processor --> UbidotsPublisher
  AIModule --> UbidotsPublisher
  Subscriber --> Config
  UbidotsPublisher --> Config
  AIModule --> Config
```
 
## 4.7 Esquemático y Pines
 
| Componente | GPIO |
|---|---:|
| HC-SR04 TRIG | 21 |
| HC-SR04 ECHO (con divisor 1 kΩ / 2 kΩ) | 19 |
| YF-S201 (pulsos) | 23 |
| BME280 CS / MOSI / MISO / SCK | 17 / 2 / 13 / 15 |
| OLED y BH1750 SDA / SCL | 5 / 4 |
| OLED RESET | 16 |
| LED verde | 32 |
| LED rojo | 27 |
| Audio (DAC) hacia el PAM8403 | 25 |
 
El ESP32 va por USB a 5 V. El BME280, el BH1750 y la OLED usan los 3,3 V del regulador interno, y el HC-SR04, el YF-S201 y el amplificador PAM8403 van a 5 V. Como el ECHO del HC-SR04 sale a 5 V, se protege con un divisor de tensión de 1 kΩ y 2 kΩ antes del GPIO 19. La salida de audio del DAC (GPIO 25) entra al PAM8403, que mueve el parlante. La Raspberry Pi tiene su propia fuente.
 
## 4.8 Estándares de Ingeniería
 
| Estándar | Dónde lo usamos |
|---|---|
| MQTT v3.1.1, OASIS e ISO/IEC 20922 [5] | Mensajes entre nodo, Gateway y nube |
| RFC 7617, HTTP Basic [6] | Login del tablero local |
| RFC 8259, JSON [7] | Telemetría y mensajes entre módulos |
| IEEE 802.11 [15] | Conexión WiFi |
| IEC 60529, código IP [8] | Criterio para la carcasa en campo |
 
---
 
# 5. Pruebas y Resultados 

Video adjunto en teams

Para validar el prototipo hicimos una demostración del sistema completo, que está grabada en el video y adjunta en Teams. En ella conectamos el nodo a la Raspberry Pi, comprobamos que los sensores funcionaban y explicamos cómo se ven los datos en Ubidots. No tomamos mediciones exactas de precisión, por lo que la validación fue cualitativa y no cuantitativa.
 
---
 
# 6. Modelo de Negocio y Costos
 
## 6.1 Propuesta de Valor y Clientes
 
IoT-HydroAlert le permite a quien administra agua **ver a distancia qué pasa en un tanque** y **recibir una alerta antes** de que el agua se acabe. A diferencia de un medidor aislado, cruza el agua con el clima y agrega una recomendación en lenguaje claro. Además, la alarma local no depende de internet.
 
Los clientes que pensamos son las alcaldías y oficinas de gestión del riesgo, los acueductos veredales y juntas de acción comunal, los distritos de riego y agricultores, y autoridades ambientales como la CAR.
 
| Bloque del lienzo | Contenido |
|---|---|
| Propuesta de valor | Alerta temprana de desabastecimiento, tablero local y global, y recomendación con IA, a bajo costo |
| Clientes | Alcaldías, acueductos veredales, distritos de riego y autoridades ambientales |
| Canales | Convenios con alcaldías y acueductos, ferias de innovación y universidades |
| Ingresos | Venta del kit (nodo y Gateway), suscripción mensual por la nube y la IA, y mantenimiento |
| Actividades y aliados clave | Diseño de hardware y software, instalación y soporte; proveedores de componentes, Ubidots, proveedor de la IA y la universidad |
| Costos | Componentes, ensamble, servicios en la nube, IA, instalación y soporte |
 
## 6.2 Costos del Prototipo
 
El nodo del Challenge #2 costó **$134.470 COP** (ESP32, HC-SR04, YF-S201, BME280, BH1750, pantalla OLED, LED, buzzer y cableado). En este reto el buzzer se reemplazó por un amplificador con parlante. Esto es lo que se suma ahora:
 
| Componente | Cantidad | Costo unitario (COP) | Costo total (COP) |
|---|---:|---:|---:|
| Raspberry Pi 5 (Gateway) | 1 | 0 | 0 |
| Fuente de la Raspberry Pi | 1 | 0 | 0  |
| Tarjeta microSD | 1 | 0 | 0  |
| Amplificador PAM8403 | 1 | 8000 | 8000 |
| Otros (cables, caja) | 1 | 100000 | 108000 |
| **Subtotal nuevo** | | | 108000 |
| **Total del prototipo** | | | 108000 |
 
A esto se suman los costos mensuales: el plan de Ubidots ($0 COP), la IA ($0 COP) y el internet y la energía en el sitio.
 
## 6.3 Escalabilidad
 
Como un Gateway atiende a varios nodos, el costo por punto baja al agregar nodos:
 
$$ \text{Costo por punto}(N) = C_{nodo} + \frac{C_{gateway}}{N} + C_{mensual} $$
 
donde $C_{nodo}$ es el costo de un nodo (el del nodo, con el amplificador y el parlante en lugar del buzzer), $C_{gateway}$ el de la Raspberry Pi con su fuente y su microSD, $N$ el número de nodos por Gateway y $C_{mensual}$ el costo mensual de los servicios por nodo.
 
Para llevarlo a un uso real todavía faltan una carcasa con protección IP y un ultrasónico resistente al agua, alimentación con batería y panel solar, calibración de los sensores y otra tecnología para las veredas sin WiFi. Aun así, creemos que puede servir como solución de bajo costo para comunidades que hoy no tienen ningún monitoreo, porque evita ir a revisar cada tanque y permite actuar antes de que haya desabastecimiento.
 
---
 
# 7. Roles y Contribuciones
 
**Andrés Felipe Azcona Gómez** se encargó del hardware y del firmware: el montaje del nodo, la programación del ESP32 (sensores, alarma, tablero local con login y MQTT) y las pruebas del nodo.
 
**Martín Polo Santini** se encargó del Gateway y la nube: la Raspberry Pi con Mosquitto y SQLite, el procesamiento de los datos y la conexión con Ubidots.
 
**Laura Sofía González Rodríguez** se encargó de la documentación y las pruebas: la wiki, el protocolo de pruebas, el modelo de negocio y la declaración de uso de IA, además de la parte de IA del proyecto.
 
Entre los tres hicimos el video de validación y la sustentación.
 
---
 
# 8. Conclusiones, Retos y Trabajo Futuro
 
## 8.1 Qué Cambió Respecto al Challenge #2
 
| Aspecto | Challenge #2 | Challenge #3 |
|---|---|---|
| Red del nodo | Access Point propio (`HydroAlert-WIFI`) | Cliente de la red del Gateway (`HydroAlert-NET`), con el Access Point como respaldo |
| Comunicación | HTTP local | HTTP local y MQTT |
| Gateway y nube | No existían | Raspberry Pi con Mosquitto y Ubidots |
| Almacenamiento | 180 muestras en RAM (unos 15 min) | SQLite con histórico completo |
| Autenticación | Ninguna | Tablero local, red del Gateway y Ubidots |
| Estado del nodo | Índice de riesgo con evaporación y clima | Nivel y caudal con umbrales ajustables; clima y tendencia en el Gateway |
| Alarma sonora | Buzzer | Audio por parlante con amplificador PAM8403 |
| Silenciar la alarma | Botón en el tablero | Botón en el tablero y comando remoto |
 
Mantuvimos los sensores, la ISR, FreeRTOS, la histéresis, la confirmación de 3 s y la configuración guardada en la memoria. Cambiamos algunos pines (el HC-SR04 pasó a los GPIO 21 y 19 y el LED verde al 32), la maqueta del tanque (7 cm vacío y 3 cm lleno) y simplificamos el estado del nodo a nivel y caudal, porque el cruce con el clima lo hacen ahora el Gateway y la IA.
 
## 8.2 Conclusiones

Logramos un sistema que mide el nivel de agua y el clima, avisa en el sitio con luces y alarma sonora, y envía los datos a un Gateway y a Ubidots para que las autoridades los vean a distancia. La alarma del nodo funciona aunque se caiga el WiFi o internet. El módulo de IA solo recomienda y no controla la alarma. Quedó pendiente calibrar los sensores en un tanque real y probar varios nodos en un mismo Gateway.
 
## 8.3 Retos que Tuvimos
 
Estos fueron los problemas que tuvimos al armar el nodo y cómo los resolvimos:
 
- **El ESP32 no llegaba al broker.** El nodo tiene su propio Access Point de respaldo y, al principio, usaba la misma subred que la red de la Raspberry Pi. Al coincidir, el ESP32 no encontraba el camino al broker. Lo resolvimos poniendo el Access Point en otra subred (192.168.5.x) y dejando la 192.168.4.x solo para la Raspberry.
- **El broker desconectaba al nodo.** Si dos clientes MQTT tienen el mismo identificador, el broker saca a uno. Por eso cada nodo tiene un identificador único (`esp32-01`, `esp32-02`...), tanto en el nombre del cliente como en los tópicos.
- **El audio de la alarma bloqueaba todo lo demás.** Reproducir el sonido en el hilo principal frenaba la web, los sensores y MQTT. Lo pasamos a una tarea aparte que usa el DAC con DMA, y como ese modo necesita una frecuencia alta, convertimos los audios a 22.050 Hz.
- **El servidor se quedaba esperando al ultrasónico.** Cuando el HC-SR04 no recibía eco, la lectura se quedaba esperando y bloqueaba el servidor web. Le pusimos un tiempo máximo de espera y, si hay seis lecturas seguidas sin eco, el nodo marca fallo del sensor.
- **Se nos acabó un pin.** El GPIO 25 era del LED verde y se necesitaba para sacar el audio hacia el amplificador, así que movimos el LED verde al GPIO 32.
## 8.4 Trabajo Futuro
 
Lo primero sería **cifrar** la comunicación con TLS en MQTT y HTTPS en el tablero local. Después, probar **varios nodos** en un mismo Gateway, **calibrar** el nivel y el caudal contra una referencia y medir la radiación solar con un sensor en vez de estimarla. Para los puntos sin WiFi se podría evaluar LoRa, y para los que no tienen energía, batería con panel solar. También serían útiles las actualizaciones remotas del firmware (OTA) y una carcasa de campo con protección IP. En la IA, se podría entrenar un modelo de detección de anomalías con los datos acumulados en SQLite.
 
---
 
# 9. Declaración del Uso de Inteligencia Artificial
 
## 9.1 IA Consultada para Desarrollar el Proyecto
 
| # | IA | Integrante | Para qué la usamos | 
|---|---|---|---|
| 1 | ChatGPT (OpenAI) | Martín | |Apoyo con el Gateway y el módulo de IA |
| 2 | Claude (Anthropic) | Laura | Entender y documentar el firmware y redactar el borrador de esta wiki | 
| 3 | | | | 
 
 
## 9.2 Qué Hizo la IA y Qué Hicimos Nosotros
 
El diseño, el montaje, el cableado y las pruebas los hicimos nosotros. La wiki tuvo un borrador hecho con ayuda de IA que luego revisamos y completamos con los datos reales de las pruebas.
 
## 9.3 Cómo Validamos lo que Dijo la IA

Revisamos lo que sugirió la IA contra el código real del nodo y del Gateway, y corregimos el texto cuando no coincidía. Probamos el prototipo en laboratorio y comparamos las cifras del modelo de IA con los resultados guardados del entrenamiento.

## 9.4 IA Dentro del Producto

El módulo de IA del Gateway usa tres modelos de **Gradient Boosting** (scikit-learn), entrenados con 60.000 registros construidos a partir de datos reales de clima y caudal de Cajicá y de un modelo físico del tanque (sección 4.4). La Raspberry solo carga los pesos exportados y los evalúa con Python puro. Predice el nivel a 24 horas, las horas que faltan para el nivel crítico y si hay una falla en la captación. Los resultados se guardan en SQLite y se ven en el tablero local y en Ubidots. **La IA no controla la alarma física:** la alarma la decide el nodo con sus umbrales, y la IA solo informa y recomienda. Si el modelo falla, el Gateway vuelve a las reglas de la sección 4.2.

---
 
# 10. Video, Anexos y Referencias
 
## 10.1 Video de Validación
 
El video dura máximo 5 minutos, todos aportamos y salimos con la cámara encendida. **Enlace:**
 
## 10.2 Anexos
 
En el repositorio de la wiki están estos archivos. Las claves del código se cambiaron por valores de ejemplo.
 
**Anexo A. Firmware del nodo ESP32** (`ESP32_HydroAlert_Pi.ino`): mide los sensores, calcula el estado, maneja la alarma, el tablero local, el MQTT con el Gateway y la configuración remota.
 
<details>
<summary>Ver código del firmware</summary>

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
#include <time.h>
#include "mqtt_client.h"   // esp-mqtt nativo del core ESP32 3.x: corre en su propia tarea FreeRTOS
#include "dashboard.h"
#include "audios.h"                   // ALARMA.mp3 y silencioalarma.mp3 en PCM 8 bit 22050 Hz
#include "driver/dac_continuous.h"    // DAC por DMA: el audio no bloquea web, sensores ni MQTT
 
// --- WLAN de las autoridades = red del Gateway (Raspberry Pi 5) ---
#define NET_SSID "HydroAlert-NET"
#define NET_PASS "clave_de_la_red"
#define MQTT_URI "mqtt://192.168.4.1:1883"   // Mosquitto en la Pi
// Identificador unico de ESTE nodo: cambiarlo en cada ESP32 (esp32-02, esp32-03...).
// Solo "esp32-01" sube a Ubidots; los demas se ven en el tablero de la Pi.
#define NODE_ID "esp32-01"
#define T_SENS     "hydroalert/esp32/sensores"
#define T_CMD      "hydroalert/esp32/comandos"                 // silenciar todos (Ubidots / tablero)
#define T_CMD_NODO "hydroalert/esp32/comandos/" NODE_ID        // silenciar solo este nodo
#define T_CFG_NODO "hydroalert/esp32/config/" NODE_ID          // umbrales de este nodo (retenido)
#define T_EST_NODO "hydroalert/esp32/estado/" NODE_ID          // LWT online/offline (retenido)
esp_mqtt_client_handle_t mqtt;
volatile bool mqttOk = false;
unsigned long pubEveryMs = 5000;           // lo cambia el tablero del Gateway (intervalo_s)
 
// --- Red WiFi propia de respaldo (Access Point) ---
// OJO: 192.168.5.x, NO 192.168.4.x (esa es la red de la Pi; si coinciden el ESP32 no llega al broker)
#define AP_SSID "HydroAlert-WIFI"
#define AP_PASS "iot12345"        // WPA2 exige minimo 8 caracteres. IP: http://192.168.5.1
WebServer server(80);
 
// --- Acceso restringido al tablero local (requisito del reto) ---
#define WEB_USER "admin"
#define WEB_PASS "clave_del_tablero"     // cambiar antes de la sustentacion
bool auth() {
  if (server.authenticate(WEB_USER, WEB_PASS)) return true;
  server.requestAuthentication(BASIC_AUTH, "HydroAlert");
  return false;
}
 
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
#define TRIG_PIN 21   // baquela: TRIG soldado al GPIO21
#define ECHO_PIN 19   // baquela: ECHO al GPIO19 (con divisor 1k/2k)
 
// --- YF-S201 ---
#define PULSE_PIN 23
volatile int flow_pulses = 0;
void IRAM_ATTR pulseCounter() { flow_pulses++; }
 
// --- Semaforo LED + buzzer (mismos pines que la simulacion/wiki) ---
#define LED_GREEN  32   // LED verde externo: encendido = NORMAL (paso de GPIO25 a GPIO32: el 25 ahora es audio)
#define LED_RED    27   // LED rojo externo: parpadea = ADVERTENCIA, fijo = CRITICO
// Audio (reemplaza al buzzer): DAC canal 0 = GPIO25 -> entrada L del PAM8403
#define VOLUMEN    1.0  // 0.0 a 1.0
 
// --- Estado ---
enum Level { NORMAL, WARNING, CRITICAL };
const char* LEVEL_TXT[] = {"NORMAL", "ADVERTENCIA", "CRITICO"};
 
float temp = NAN, hum = NAN, pres = NAN, lux = 0, distance = 0, flowRate = 0;
Level level = NORMAL, lastLevel = NORMAL;
 
// --- Umbrales (editables desde el dashboard, se guardan en flash) ---
// Distancia al agua: mayor distancia = menos nivel. Caudal: menor = peor.
// Maqueta: tanque vacio = 7 cm al sensor, lleno = 3 cm. Defaults: advertencia <60 %, critico <30 % (wiki).
#define TANK_EMPTY_CM 7.0
#define TANK_FULL_CM  3.0
float levelPct(float d) { return constrain((TANK_EMPTY_CM - d) / (TANK_EMPTY_CM - TANK_FULL_CM) * 100.0, 0, 100); }
struct Config { float dW = 4.6, dC = 5.8, fW = 2.0, fC = 0.5; bool flowOn = false; } cfg;
Preferences prefs;
#define CONFIRM_MS 3000   // el estado nuevo debe sostenerse este tiempo antes de cambiar
#define HYST_D 1.0        // histeresis distancia (cm)
#define HYST_F 0.1        // histeresis caudal (L/min)
bool fault = false;       // ultrasonico sin eco
const char* why = "";     // que variable causa el nivel actual
 
bool muted = false;                // silencia solo el audio de alarma (LEDs siguen)
unsigned long testUntil = 0;        // prueba de alarmas activa hasta este millis
volatile bool sonarSilencio = false;  // pide al hilo de audio tocar silencioalarma una vez
 
// Unico punto para silenciar/reactivar (web local, Gateway, Ubidots): al silenciar suena el aviso
void setMuted(bool m, const char* origen) {
  if (m && !muted) sonarSilencio = true;
  muted = m;
  char e[32]; snprintf(e, sizeof e, "%s %s", m ? "Silencio" : "Reactivada", origen);
  addEvent(e);
}
 
// --- Historial: 180 muestras cada 5 s = 15 min ---
#define HN 180
#define HSTEP_MS 5000
struct Sample { float t, h, d, f; };
Sample hist[HN];
int hHead = 0, hCount = 0;
 
// --- Eventos recientes ---
#define EN 20
struct Event { unsigned long sec; char msg[32]; };
Event events[EN];
int eHead = 0, eCount = 0;
 
portMUX_TYPE evMux = portMUX_INITIALIZER_UNLOCKED;   // lo llaman 3 tareas: loop, sensores y MQTT
void addEvent(const char* m) {
  portENTER_CRITICAL(&evMux);
  events[eHead].sec = millis() / 1000;
  strncpy(events[eHead].msg, m, 31); events[eHead].msg[31] = 0;
  eHead = (eHead + 1) % EN;
  if (eCount < EN) eCount++;
  portEXIT_CRITICAL(&evMux);
}
 
String num(float v, int dec = 1) { return isnan(v) ? "null" : String(v, dec); }
 
// ---------- HTTP ----------
void sendJson(const String& s) {
  server.sendHeader("Cache-Control", "no-store");
  server.send(200, "application/json", s);
}
 
String statusJson() {
  bool testing = millis() < testUntil;
  String s = "{\"temp\":" + num(temp) + ",\"hum\":" + num(hum) + ",\"pres\":" + num(pres, 0) +
             ",\"lux\":" + num(lux, 0) + ",\"dist\":" + num(distance) + ",\"pct\":" + (fault ? String("null") : String(levelPct(distance), 0)) + ",\"flow\":" + num(flowRate) +
             ",\"level\":" + String((int)level) + ",\"levelTxt\":\"" + LEVEL_TXT[level] + "\"" +
             ",\"fault\":" + (fault ? "true" : "false") + ",\"why\":\"" + why + "\"" +
             ",\"muted\":" + (muted ? "true" : "false") + ",\"test\":" + (testing ? "true" : "false") +
             ",\"up\":" + String(millis() / 1000) + "}";
  return s;
}
 
String historyJson() {
  String t = "[", h = "[", d = "[", f = "[";
  for (int i = 0; i < hCount; i++) {
    Sample& x = hist[(hHead - hCount + i + HN) % HN];
    String c = i ? "," : "";
    t += c + num(x.t); h += c + num(x.h); d += c + num(x.d); f += c + num(x.f);
  }
  String ev = "[";
  for (int i = 0; i < eCount; i++) {   // mas reciente primero
    Event& e = events[(eHead - 1 - i + EN) % EN];
    ev += String(i ? "," : "") + "{\"u\":" + e.sec + ",\"m\":\"" + e.msg + "\"}";
  }
  return "{\"step\":" + String(HSTEP_MS / 1000) + ",\"t\":" + t + "],\"h\":" + h + "],\"d\":" + d + "],\"f\":" + f + "],\"ev\":" + ev + "]}";
}
 
String configJson() {
  return "{\"dw\":" + String(cfg.dW, 1) + ",\"dc\":" + String(cfg.dC, 1) + ",\"fw\":" + String(cfg.fW, 1) +
         ",\"fc\":" + String(cfg.fC, 1) + ",\"fon\":" + (cfg.flowOn ? "true" : "false") + "}";
}
 
void saveConfig() {
  prefs.putFloat("dW", cfg.dW); prefs.putFloat("dC", cfg.dC);
  prefs.putFloat("fW", cfg.fW); prefs.putFloat("fC", cfg.fC);
  prefs.putBool("fOn", cfg.flowOn);
}
 
void setupServer() {
  server.on("/api/config", HTTP_GET, []() { if (auth()) sendJson(configJson()); });
  server.on("/api/config", HTTP_POST, []() {
    if (!auth()) return;
    float dw = server.arg("dw").toFloat(), dc = server.arg("dc").toFloat();
    float fw = server.arg("fw").toFloat(), fc = server.arg("fc").toFloat();
    bool ok = dw >= 2 && dc > dw && dc <= 400 && fc >= 0 && fw > fc && fw <= 100;
    if (!ok) { server.send(400, "application/json", "{\"error\":\"Valores invalidos: advertencia < critico en distancia, y critico < advertencia en caudal\"}"); return; }
    cfg.dW = dw; cfg.dC = dc; cfg.fW = fw; cfg.fC = fc; cfg.flowOn = server.arg("fon") == "1";
    saveConfig();
    addEvent("Umbrales actualizados");
    sendJson(configJson());
  });
  server.on("/", []() { if (auth()) server.send_P(200, "text/html", DASHBOARD_HTML); });
  server.on("/api/status", []() { if (auth()) sendJson(statusJson()); });
  server.on("/api/history", []() { if (auth()) sendJson(historyJson()); });
  server.on("/api/mute", HTTP_POST, []() {
    if (!auth()) return;
    setMuted(server.arg("on") == "1", "local");
    sendJson(statusJson());
  });
  server.on("/api/test", HTTP_POST, []() {
    if (!auth()) return;
    testUntil = millis() + 4000;
    addEvent("Prueba de alarmas");
    sendJson(statusJson());
  });
  server.begin();
}
 
// ---------- Sensores ----------
void readSensors() {
  temp = bme.readTemperature();
  hum = bme.readHumidity();
  pres = bme.readPressure() / 100.0F;
  if (lightMeter.measurementReady()) lux = lightMeter.readLightLevel();
 
  digitalWrite(TRIG_PIN, LOW);  delayMicroseconds(2);
  digitalWrite(TRIG_PIN, HIGH); delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);
  long dur = pulseIn(ECHO_PIN, HIGH, 25000);   // timeout: sin eco no bloquea el servidor
  distance = dur ? dur * 0.034 / 2 : 0;
}
 
void updateFlow() {
  static unsigned long prev = 0;
  unsigned long now = millis();
  if (now - prev < 1000) return;
  noInterrupts(); int p = flow_pulses; flow_pulses = 0; interrupts();
  flowRate = (p * 1000.0 / (now - prev)) / 7.5;   // YF-S201: Hz = 7.5 * L/min
  prev = now;
}
 
// Nivel = el peor entre distancia y caudal. Con histeresis y confirmacion de CONFIRM_MS.
// Sin eco del ultrasonico: falla de sensor (advertencia, nunca critico por si solo).
void evaluateLevel() {
  static int dLvl = 0, fLvl = 0, noEcho = 0, pending = 0;
  static unsigned long since = 0;
  static bool lastFault = false;
 
  noEcho = distance > 0 ? 0 : noEcho + 1;
  fault = noEcho >= 6;                       // ~3 s seguidos sin eco
  if (fault != lastFault) { addEvent(fault ? "Sensor nivel sin eco" : "Sensor nivel recuperado"); lastFault = fault; }
 
  if (fault) dLvl = WARNING;
  else if (distance > 0) {                   // la histeresis retiene el nivel actual cerca del umbral
    float hw = dLvl >= 1 ? HYST_D : 0, hc = dLvl >= 2 ? HYST_D : 0;
    dLvl = distance > cfg.dC - hc ? 2 : distance > cfg.dW - hw ? 1 : 0;
  }
 
  if (cfg.flowOn) {
    float hw = fLvl >= 1 ? HYST_F : 0, hc = fLvl >= 2 ? HYST_F : 0;
    fLvl = flowRate < cfg.fC + hc ? 2 : flowRate < cfg.fW + hw ? 1 : 0;
  } else fLvl = 0;
 
  int raw = max(dLvl, fLvl);
  if (raw == level) pending = raw;
  else if (raw != pending) { pending = raw; since = millis(); }
  else if (millis() - since >= CONFIRM_MS) level = (Level)raw;
 
  why = level == NORMAL ? "" : fault && dLvl >= fLvl ? "Sensor de nivel sin eco" : dLvl >= fLvl ? "Nivel del tanque" : "Caudal";
 
  if (level != lastLevel) {
    char m[32]; snprintf(m, sizeof m, "%s: %s", LEVEL_TXT[level], why);
    addEvent(level == NORMAL ? LEVEL_TXT[level] : m);
    if (level != CRITICAL) muted = false;    // el silencio solo dura la emergencia
    lastLevel = level;
  }
}
 
void driveOutputs() {
  bool testing = millis() < testUntil;
  bool blink = (millis() / 400) % 2;
  if (testing) {
    digitalWrite(LED_GREEN, blink); digitalWrite(LED_RED, blink);
    return;
  }
  digitalWrite(LED_GREEN, level == NORMAL);
  digitalWrite(LED_RED, level == CRITICAL ? HIGH : level == WARNING ? blink : LOW);
}
 
// ---------- Audio (PAM8403) ----------
dac_continuous_handle_t dacH;
#define AUDIO_CHUNK 1024
 
bool alarmaSonando() { return millis() < testUntil || (level == CRITICAL && !muted); }
bool siempre() { return true; }
 
// Copia por bloques desde flash aplicando volumen; dac_continuous_write bloquea solo este hilo
void tocar(const uint8_t* d, uint32_t len, bool (*seguir)()) {
  static uint8_t b[AUDIO_CHUNK];
  for (uint32_t i = 0; i < len && seguir(); i += AUDIO_CHUNK) {
    uint32_t n = min<uint32_t>(AUDIO_CHUNK, len - i);
    for (uint32_t k = 0; k < n; k++) b[k] = 128 + (int)((d[i + k] - 128) * VOLUMEN);
    dac_continuous_write(dacH, b, n, nullptr, -1);
  }
}
 
// Hilo de audio: alarma en bucle mientras haya emergencia sin silenciar; aviso una vez al silenciar.
// En reposo manda silencio (128) para que el DMA nunca repita audio viejo ni haga "pop".
void audioTask(void*) {
  static uint8_t calla[AUDIO_CHUNK];
  memset(calla, 128, sizeof calla);
  for (;;) {
    if (sonarSilencio) { sonarSilencio = false; tocar(AUDIO_SILENCIO, AUDIO_SILENCIO_LEN, siempre); }
    else if (alarmaSonando()) tocar(AUDIO_ALARMA, AUDIO_ALARMA_LEN, alarmaSonando);
    else dac_continuous_write(dacH, calla, sizeof calla, nullptr, -1);
  }
}
 
void setupAudio() {
  dac_continuous_config_t c = {};
  c.chan_mask = DAC_CHANNEL_MASK_CH0;          // GPIO25
  c.desc_num = 4;
  c.buf_size = AUDIO_CHUNK;
  c.freq_hz = AUDIO_RATE;
  c.offset = 0;
  c.clk_src = DAC_DIGI_CLK_SRC_DEFAULT;        // soporta >= ~20 kHz (por eso los audios van a 22050 Hz)
  c.chan_mode = DAC_CHANNEL_MODE_SIMUL;
  if (dac_continuous_new_channels(&c, &dacH) != ESP_OK || dac_continuous_enable(dacH) != ESP_OK) {
    Serial.println("Error iniciando DAC de audio");
    return;
  }
  xTaskCreatePinnedToCore(audioTask, "audio", 4096, nullptr, 2, nullptr, 1);
}
 
// Layout 128x64: barra de estado, distancia grande, barra de nivel con marcas de umbral, 2 filas de datos
void drawOled() {
  char b[32];
  bool testing = millis() < testUntil;
  bool flash = (millis() / 400) % 2;
  const char* st = testing ? "PRUEBA" : fault ? "SENSOR?" : level == NORMAL ? "NORMAL" : level == WARNING ? "ADVERT." : "CRITICO";
 
  display.clearDisplay();
  // barra superior: invertida; en critico parpadea
  bool inv = !(level == CRITICAL && !testing && flash);
  display.fillRect(0, 0, 128, 11, inv ? WHITE : BLACK);
  display.setTextColor(inv ? BLACK : WHITE);
  display.setCursor(2, 2); display.print(st);
  snprintf(b, sizeof b, "W%c M%c", WiFi.status() == WL_CONNECTED ? '+' : '-', mqttOk ? '+' : '-');  // WiFi Pi / MQTT
  display.setCursor(128 - 6 * strlen(b) - 2, 2); display.print(b);
  display.setTextColor(WHITE);
 
  // distancia grande
  display.setTextSize(2);
  display.setCursor(0, 15);
  if (fault) display.print("-- "); else display.print(distance, 1);
  display.setTextSize(1);
  display.setCursor(display.getCursorX() + 2, 22); display.print("cm");
  if (!fault) {                                     // porcentaje de nivel arriba a la derecha
    snprintf(b, sizeof b, "%.0f%%", levelPct(distance));
    display.setCursor(128 - 6 * strlen(b), 15); display.print(b);
  }
 
  // barra de nivel: mas lleno = agua mas cerca; marcas en advertencia y critico
  int fill = fault ? 0 : (int)(1.26 * levelPct(distance));
  display.drawRect(0, 33, 128, 7, WHITE);
  display.fillRect(1, 34, fill, 5, WHITE);
  int xw = 1 + (int)(1.26 * levelPct(cfg.dW)), xc = 1 + (int)(1.26 * levelPct(cfg.dC));
  display.drawFastVLine(xw, 31, 11, WHITE);
  display.drawFastVLine(xc, 31, 11, WHITE);
 
  // datos ambientales
  display.setCursor(0, 45);
  snprintf(b, sizeof b, isnan(temp) ? "--C" : "%.1fC", temp); display.print(b);
  display.setCursor(48, 45);
  snprintf(b, sizeof b, isnan(hum) ? "--%%" : "%.0f%%", hum); display.print(b);
  display.setCursor(84, 45);
  snprintf(b, sizeof b, isnan(pres) ? "--hPa" : "%.0fhPa", pres); display.print(b);
  display.setCursor(0, 55);
  snprintf(b, sizeof b, "Q%.1fL/m Luz%.0f", flowRate, lux); display.print(b);
  if (muted) { display.setCursor(84, 55); display.print("MUTE"); }
  display.display();
}
 
// ---------- MQTT con el Gateway ----------
// JSON plano del Gateway: basta con buscar la clave (evita meter ArduinoJson)
float jnum(const String& s, const char* key, float def) {
  int i = s.indexOf(String("\"") + key + "\"");
  if (i < 0) return def;
  i = s.indexOf(':', i);
  return i < 0 ? def : s.substring(i + 1).toFloat();
}
 
float pctToDist(float p) { return TANK_EMPTY_CM - p / 100.0 * (TANK_EMPTY_CM - TANK_FULL_CM); }
 
// Config del tablero del Gateway (retenida en hydroalert/esp32/config): umbrales en % y L/min
void applyRemoteConfig(const String& s) {
  float iv = jnum(s, "intervalo_s", NAN);
  float adv = jnum(s, "nivel_advertencia_pct", NAN), crit = jnum(s, "nivel_critico_pct", NAN);
  float qmin = jnum(s, "caudal_minimo_lmin", NAN);
  if (iv >= 1 && iv <= 3600) { pubEveryMs = iv * 1000; prefs.putULong("pubMs", pubEveryMs); }
  if (!isnan(adv) && !isnan(crit) && crit < adv && adv <= 100 && crit >= 0) {
    cfg.dW = pctToDist(adv); cfg.dC = pctToDist(crit);
  }
  if (!isnan(qmin) && qmin >= 0 && qmin < 100) { cfg.fC = qmin; if (cfg.fW <= qmin) cfg.fW = qmin + 0.5; }
  saveConfig();
  addEvent("Config desde Gateway");
}
 
// Corre en la tarea de esp-mqtt (hilo independiente del loop)
void onMqtt(void*, esp_event_base_t, int32_t id, void* data) {
  esp_mqtt_event_handle_t e = (esp_mqtt_event_handle_t)data;
  if (id == MQTT_EVENT_CONNECTED) {
    mqttOk = true;
    esp_mqtt_client_publish(mqtt, T_EST_NODO, "{\"estado\":\"online\"}", 0, 1, 1);
    esp_mqtt_client_subscribe_single(mqtt, T_CMD, 1);
    esp_mqtt_client_subscribe_single(mqtt, T_CMD_NODO, 1);
    esp_mqtt_client_subscribe_single(mqtt, T_CFG_NODO, 1);
    addEvent("MQTT conectado");
  } else if (id == MQTT_EVENT_DISCONNECTED) {
    if (mqttOk) addEvent("MQTT desconectado");
    mqttOk = false;
  } else if (id == MQTT_EVENT_DATA && e->topic_len > 0) {
    String t, p;                                    // topic/data no terminan en \0
    t.concat(e->topic, e->topic_len);
    p.concat(e->data, e->data_len);
    if (t == T_CMD || t == T_CMD_NODO) {
      float v = jnum(p, "silenciar_alarma", -1);
      if (v >= 0) setMuted(v >= 1, "remoto");
    } else if (t == T_CFG_NODO) applyRemoteConfig(p);
  }
}
 
// 7 claves que espera el Gateway. Sin hora NTP se omite timestamp y el Gateway usa la suya.
void publishReading() {
  time_t ts = time(nullptr);
  String s = "{\"nodo\":\"" NODE_ID "\",";
  if (ts > 1700000000) s += "\"timestamp\":" + String((unsigned long)ts) + ",";
  s += "\"nivel_agua\":" + (fault ? String("null") : String(levelPct(distance), 1)) +
       ",\"caudal\":" + num(flowRate) + ",\"temperatura\":" + num(temp) + ",\"humedad\":" + num(hum) +
       ",\"presion\":" + num(pres) + ",\"radiacion\":" + num(lux * 0.0079, 1) + "}";  // ~W/m2 de luz solar
  esp_mqtt_client_publish(mqtt, T_SENS, s.c_str(), 0, 1, 0);
}
 
// Medicion + transmision en su propia tarea FreeRTOS (el loop solo atiende web, OLED y salidas)
void sensorTask(void*) {
  unsigned long lastHist = 0, lastPub = 0;
  for (;;) {
    updateFlow();
    readSensors();
    evaluateLevel();
    unsigned long now = millis();
    if (now - lastHist >= HSTEP_MS) {
      lastHist = now;
      hist[hHead] = {temp, hum, distance, flowRate};
      hHead = (hHead + 1) % HN;
      if (hCount < HN) hCount++;
    }
    if (mqttOk && now - lastPub >= pubEveryMs) { lastPub = now; publishReading(); }
    static unsigned long lastLog = 0;
    if (now - lastLog >= 5000) {   // diagnostico por USB: sensores + red (nan = sensor no responde)
      lastLog = now;
      Serial.printf("[SENS] T=%.1fC H=%.1f%% P=%.1fhPa Luz=%.0flx Dist=%.1fcm Nivel=%s Q=%.2fL/min Pulsos? %s | %s | WiFi=%d IP=%s MQTT=%s\n",
                    temp, hum, pres, lux, distance, fault ? "SIN-ECO" : String(levelPct(distance), 0).c_str(), flowRate,
                    flowRate > 0 ? "si" : "no", LEVEL_TXT[level], WiFi.status(), WiFi.localIP().toString().c_str(), mqttOk ? "OK" : "--");
    }
    vTaskDelay(pdMS_TO_TICKS(500));
  }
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
  pubEveryMs = prefs.getULong("pubMs", pubEveryMs);
 
  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);
  pinMode(LED_GREEN, OUTPUT); pinMode(LED_RED, OUTPUT);
  setupAudio();                                    // PAM8403 en GPIO25 (reemplaza al buzzer)
  pinMode(PULSE_PIN, INPUT_PULLUP);
  attachInterrupt(digitalPinToInterrupt(PULSE_PIN), pulseCounter, FALLING);
 
  // STA a la red del Gateway + AP propio de respaldo en otra subred
  WiFi.mode(WIFI_AP_STA);
  WiFi.softAPConfig(IPAddress(192, 168, 5, 1), IPAddress(192, 168, 5, 1), IPAddress(255, 255, 255, 0));
  WiFi.softAP(AP_SSID, AP_PASS);
  WiFi.setAutoReconnect(true);
  WiFi.begin(NET_SSID, NET_PASS);
  configTime(-5 * 3600, 0, "pool.ntp.org", "time.google.com");   // Colombia UTC-5 (la Pi da salida a internet)
  Serial.print("AP respaldo: http://"); Serial.println(WiFi.softAPIP());
  setupServer();
  addEvent("Sistema iniciado");
 
  esp_mqtt_client_config_t mc = {};
  mc.broker.address.uri = MQTT_URI;
  mc.credentials.client_id = "hydroalert-" NODE_ID;   // unico por nodo (si se repite, el broker los desconecta)
  mc.session.last_will.topic = T_EST_NODO;          // el Gateway ve "offline" si el nodo se cae
  mc.session.last_will.msg = "{\"estado\":\"offline\"}";
  mc.session.last_will.qos = 1;
  mc.session.last_will.retain = 1;
  mqtt = esp_mqtt_client_init(&mc);
  esp_mqtt_client_register_event(mqtt, MQTT_EVENT_ANY, onMqtt, nullptr);
  esp_mqtt_client_start(mqtt);                      // reconecta solo si cae WiFi o la Pi
 
  xTaskCreatePinnedToCore(sensorTask, "sensores", 6144, nullptr, 1, nullptr, 1);
}
 
void loop() {
  static unsigned long lastOled = 0, lastIp = 0;
  unsigned long now = millis();
 
  server.handleClient();
  if (now - lastOled >= 200) { lastOled = now; drawOled(); }
  if (WiFi.status() == WL_CONNECTED && now - lastIp >= 30000) {   // IP del tablero en la red de la Pi
    lastIp = now; Serial.print("Tablero en http://"); Serial.println(WiFi.localIP());
  }
 
  driveOutputs();
}
```

</details>

**Anexo B. Tablero local del nodo** (`dashboard.h`): la página web del tablero con login, que se guarda dentro del ESP32.
 
<details>
<summary>Ver código del tablero</summary>

```cpp
#pragma once
// Dashboard embebido (sin dependencias externas: el AP no tiene internet)
const char DASHBOARD_HTML[] PROGMEM = R"rawliteral(<!doctype html>
<html lang="es"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>HydroAlert</title>
<style>
:root{--bg:#0b1220;--card:#131c2f;--bd:#1f2b45;--tx:#e6edf7;--mu:#8aa0c2;--ok:#22c55e;--wa:#f59e0b;--cr:#ef4444;--ac:#38bdf8;--st:var(--ok)}
*{box-sizing:border-box}
body{margin:0;background:radial-gradient(1200px 600px at 10% -10%,#16264a 0,var(--bg) 60%) fixed;color:var(--tx);font:15px/1.4 system-ui,Segoe UI,Roboto,sans-serif}
.w{max-width:1100px;margin:0 auto;padding:16px}
header{display:flex;align-items:center;justify-content:space-between;gap:12px;flex-wrap:wrap;margin-bottom:16px}
h1{margin:0;font-size:22px;letter-spacing:.5px}h1 span{color:var(--ac)}
.pill{display:inline-flex;align-items:center;gap:8px;padding:6px 12px;border-radius:99px;background:var(--card);border:1px solid var(--bd);color:var(--mu);font-size:13px}
.dot{width:9px;height:9px;border-radius:50%;background:var(--cr)}.on .dot{background:var(--ok);box-shadow:0 0 8px var(--ok)}
.hero{display:flex;align-items:center;gap:18px;padding:20px;border-radius:18px;background:linear-gradient(135deg,color-mix(in srgb,var(--st) 22%,var(--card)),var(--card));border:1px solid color-mix(in srgb,var(--st) 55%,var(--bd));margin-bottom:16px;flex-wrap:wrap}
.lamp{width:64px;height:64px;border-radius:50%;background:var(--st);box-shadow:0 0 28px var(--st);flex:none}
.crit .lamp{animation:bl .8s infinite}@keyframes bl{50%{opacity:.25}}
.hero h2{margin:0;font-size:28px}.hero p{margin:2px 0 0;color:var(--mu)}
.grow{flex:1;min-width:160px}
.btns{display:flex;gap:10px;flex-wrap:wrap}
button{cursor:pointer;border:1px solid var(--bd);background:#1a2640;color:var(--tx);padding:11px 18px;border-radius:12px;font:600 14px inherit;transition:.15s}
button:hover{border-color:var(--ac)}button:active{transform:scale(.97)}
button.hl{background:var(--wa);color:#111;border-color:var(--wa)}
button.dn{background:var(--cr);border-color:var(--cr)}
button:disabled{opacity:.5}
.g{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:12px;margin-bottom:16px}
.c{background:var(--card);border:1px solid var(--bd);border-radius:14px;padding:14px}
.c small{color:var(--mu);text-transform:uppercase;letter-spacing:.8px;font-size:11px}
.c b{display:block;font-size:28px;margin-top:4px}.c b i{font-size:13px;color:var(--mu);font-style:normal;margin-left:3px}
.cg{display:grid;grid-template-columns:repeat(auto-fit,minmax(300px,1fr));gap:12px;margin-bottom:16px}
.ch svg{width:100%;height:110px;display:block;margin-top:6px}
.ch .h{display:flex;justify-content:space-between;align-items:baseline}
.ch .h span{color:var(--mu);font-size:12px}
.ev{max-height:230px;overflow:auto}
.ev div{display:flex;gap:12px;padding:7px 0;border-bottom:1px solid var(--bd);font-size:14px}.ev div:last-child{border:0}
.ev time{color:var(--mu);min-width:70px;font-variant-numeric:tabular-nums}
.cf{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:12px;margin-top:8px}
.cf label{display:block;color:var(--mu);font-size:12px}
.cf input[type=number]{width:100%;margin-top:4px;padding:9px;border-radius:10px;border:1px solid var(--bd);background:#0e1627;color:var(--tx);font:inherit}
.chk{display:flex;align-items:center;gap:8px;margin-top:12px;color:var(--tx)}
.msg{margin-left:12px;font-size:13px;color:var(--mu)}.msg.er{color:var(--cr)}.msg.ok{color:var(--ok)}
.sec{margin-bottom:16px}
h3{margin:0 0 8px;font-size:15px;color:var(--mu);font-weight:600}
</style></head><body><div class="w">
<header><h1>Hydro<span>Alert</span></h1><div class="pill" id="conn"><i class="dot"></i><span id="up">conectando…</span></div></header>
 
<div class="hero" id="hero"><div class="lamp"></div>
 <div class="grow"><h2 id="lv">—</h2><p id="lvs">Esperando datos del sensor</p></div>
 <div class="btns"><button id="bt">Probar alarmas</button><button id="bm">Silenciar buzzer</button></div></div>
 
<div class="g">
 <div class="c"><small>Temperatura</small><b id="v_temp">–<i>°C</i></b></div>
 <div class="c"><small>Humedad</small><b id="v_hum">–<i>%</i></b></div>
 <div class="c"><small>Presión</small><b id="v_pres">–<i>hPa</i></b></div>
 <div class="c"><small>Luz</small><b id="v_lux">–<i>lx</i></b></div>
 <div class="c"><small>Nivel del tanque</small><b id="v_pct">–<i>%</i></b></div>
 <div class="c"><small>Distancia al agua</small><b id="v_dist">–<i>cm</i></b></div>
 <div class="c"><small>Caudal</small><b id="v_flow">–<i>L/min</i></b></div>
</div>
 
<div class="cg">
 <div class="c ch"><div class="h"><h3>Distancia / nivel (cm)</h3><span id="r_d"></span></div><svg id="s_d" viewBox="0 0 300 100" preserveAspectRatio="none"></svg></div>
 <div class="c ch"><div class="h"><h3>Caudal (L/min)</h3><span id="r_f"></span></div><svg id="s_f" viewBox="0 0 300 100" preserveAspectRatio="none"></svg></div>
 <div class="c ch"><div class="h"><h3>Temperatura (°C)</h3><span id="r_t"></span></div><svg id="s_t" viewBox="0 0 300 100" preserveAspectRatio="none"></svg></div>
 <div class="c ch"><div class="h"><h3>Humedad (%)</h3><span id="r_h"></span></div><svg id="s_h" viewBox="0 0 300 100" preserveAspectRatio="none"></svg></div>
</div>
 
<div class="c sec"><h3>Umbrales de alarma</h3>
 <div class="cf">
  <div><label>Distancia advertencia (cm)<input type="number" id="c_dw" step="0.5" min="2"></label></div>
  <div><label>Distancia crítico (cm)<input type="number" id="c_dc" step="0.5"></label></div>
  <div><label>Caudal advertencia (L/min)<input type="number" id="c_fw" step="0.1" min="0"></label></div>
  <div><label>Caudal crítico (L/min)<input type="number" id="c_fc" step="0.1" min="0"></label></div>
 </div>
 <label class="chk"><input type="checkbox" id="c_fon"> Vigilar caudal (si es bajo, sube el nivel de alarma)</label>
 <p style="color:var(--mu);font-size:13px;margin:10px 0">Mayor distancia al agua significa menos nivel. El nivel final es el peor entre distancia y caudal, y un cambio debe sostenerse 3 s para activarse.</p>
 <button id="bs">Guardar umbrales</button><span class="msg" id="cm"></span></div>
 
<div class="c"><h3>Eventos recientes</h3><div class="ev" id="ev"></div></div>
</div>
<script>
const $=id=>document.getElementById(id);
const COL=['var(--ok)','var(--wa)','var(--cr)'];
const TXT=['Nivel óptimo. Todo en orden.','Pre-alerta: nivel en descenso.','Emergencia: posible desabastecimiento.'];
let S={};
const fmt=s=>{const m=Math.floor(s/60),h=Math.floor(m/60);return h?h+'h '+m%60+'m':m+'m '+s%60+'s'};
const f1=(v,d=1)=>v==null?'–':v.toFixed(d);
 
async function api(p,post){const r=await fetch(p,{method:post?'POST':'GET'});if(!r.ok)throw 0;return r.json()}
 
function draw(id,a,rid){
 const v=a.filter(x=>x!=null),el=$(id);
 if(v.length<2){el.innerHTML='';return}
 let lo=Math.min(...v),hi=Math.max(...v);if(hi-lo<1e-6){lo-=1;hi+=1}
 const pad=(hi-lo)*.1;lo-=pad;hi+=pad;
 const pts=a.map((x,i)=>x==null?null:[i/(a.length-1)*300,100-(x-lo)/(hi-lo)*100]).filter(Boolean);
 const l=pts.map(p=>p[0].toFixed(1)+','+p[1].toFixed(1)).join(' ');
 el.innerHTML=`<defs><linearGradient id="g${id}" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#38bdf8" stop-opacity=".35"/><stop offset="1" stop-color="#38bdf8" stop-opacity="0"/></linearGradient></defs>
 <polygon points="0,100 ${l} 300,100" fill="url(#g${id})"/><polyline points="${l}" fill="none" stroke="#38bdf8" stroke-width="2" vector-effect="non-scaling-stroke"/>`;
 $(rid).textContent=f1(Math.min(...v))+' – '+f1(Math.max(...v));
}
 
async function status(){
 try{
  S=await api('/api/status');
  $('conn').classList.add('on');$('up').textContent='En línea · '+fmt(S.up);
  $('hero').style.setProperty('--st',COL[S.level]);$('hero').classList.toggle('crit',S.level==2);
  $('lv').textContent=S.test?'PRUEBA EN CURSO':S.levelTxt;
  $('lvs').textContent=S.test?'LEDs y buzzer activados durante 4 s':TXT[S.level]+(S.why?' Causa: '+S.why+'.':'');
  [['temp',1],['hum',1],['pres',0],['lux',0],['pct',0],['dist',1],['flow',1]].forEach(([k,d])=>$('v_'+k).firstChild.nodeValue=f1(S[k],d));
  const bm=$('bm');bm.textContent=S.muted?'Reactivar buzzer':'Silenciar buzzer';
  bm.classList.toggle('hl',S.muted);bm.disabled=S.level!=2&&!S.muted;
 }catch(e){$('conn').classList.remove('on');$('up').textContent='Sin conexión'}
}
async function hist(){
 try{
  const h=await api('/api/history');
  draw('s_d',h.d,'r_d');draw('s_f',h.f,'r_f');draw('s_t',h.t,'r_t');draw('s_h',h.h,'r_h');
  $('ev').innerHTML=h.ev.map(e=>`<div><time>${fmt(e.u)}</time><span>${e.m}</span></div>`).join('')||'<div>Sin eventos</div>';
 }catch(e){}
}
async function loadCfg(){try{const c=await api('/api/config');$('c_dw').value=c.dw;$('c_dc').value=c.dc;$('c_fw').value=c.fw;$('c_fc').value=c.fc;$('c_fon').checked=c.fon}catch(e){}}
$('bs').onclick=async()=>{
 const q=`dw=${$('c_dw').value}&dc=${$('c_dc').value}&fw=${$('c_fw').value}&fc=${$('c_fc').value}&fon=${$('c_fon').checked?1:0}`;
 const m=$('cm');
 try{const r=await fetch('/api/config?'+q,{method:'POST'});const j=await r.json();
  if(!r.ok){m.className='msg er';m.textContent=j.error}else{m.className='msg ok';m.textContent='Guardado';loadCfg();hist()}
 }catch(e){m.className='msg er';m.textContent='Sin conexión'}
 setTimeout(()=>m.textContent='',4000)};
$('bt').onclick=async()=>{await api('/api/test',1);status();setTimeout(status,4200);hist()};
$('bm').onclick=async()=>{await api('/api/mute?on='+(S.muted?0:1),1);status();hist()};
loadCfg();status();hist();setInterval(status,1000);setInterval(hist,5000);
</script></body></html>)rawliteral";
```

</details>

**Anexo C. Audios de la alarma** (`audios.h`): archivo con los audios de la alarma y del aviso de silencio, convertidos a PCM de 8 bits a 22.050 Hz. Es un archivo de datos de unos 3,9 MB, por eso no se copia aquí y está en el repositorio.
 
**Anexo D. Programa de recolección de datos** (`ESP32_Recoleccion_Ubidots.ino`): programa aparte que sube promedios de los sensores directo a Ubidots, sin Gateway, y guarda muestras en memoria si se cae internet.
 
<details>
<summary>Ver código del programa de recolección</summary>

```cpp
// HydroAlert - Recoleccion de datos directo a Ubidots (sin Raspberry / Gateway)
// Mismo hardware y pines que Programa_Final.ino. Se conecta a la WiFi "APD" y sube
// promedios de los sensores al device "sabana-recoleccion-01" por MQTT.
// Si se cae internet, guarda hasta BUF_N muestras en RAM (con su hora NTP) y las sube al volver.
#include <Wire.h>
#include <SPI.h>
#include <WiFi.h>
#include <time.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>
#include <Adafruit_BME280.h>
#include <BH1750.h>
#include "mqtt_client.h"   // esp-mqtt nativo del core ESP32 3.x
 
// ---------- Configuracion ----------
#define WIFI_SSID     "APD"
#define WIFI_PASS     "clave_del_wifi"
#define UBIDOTS_TOKEN "BBUS-token_de_ubidots"        // Ubidots -> API Credentials -> Default token (BBUS-...)
#define DEVICE_LABEL  "sabana-recoleccion-01"
#define PUBLISH_MS    60000   // 1 muestra/min (promedio de ~60 lecturas). Mas seguido = mas dots/dia en Ubidots
#define SAMPLE_MS     1000    // lectura de sensores
#define BUF_N         180     // muestras guardadas sin internet (3 h a 1/min)
 
// ---------- Pines (iguales a Programa_Final) ----------
#define OLED_RESET 16
#define BME_CS 17
#define BME_MOSI 2
#define BME_MISO 13
#define BME_SCK 15
#define TRIG_PIN 21   // baquela: TRIG soldado al GPIO21
#define ECHO_PIN 19   // baquela: ECHO al GPIO19 (con divisor 1k/2k)
#define PULSE_PIN 23
#define LED_GREEN 32   // baquela: verde en D32 (D25 es la entrada del PAM8403)
#define LED_RED 27
 
// Maqueta: tanque vacio = 7 cm al sensor, lleno = 3 cm (calibrar con el tanque real)
#define TANK_EMPTY_CM 7.0
#define TANK_FULL_CM  3.0
 
Adafruit_SSD1306 display(128, 64, &Wire, OLED_RESET);
Adafruit_BME280 bme(BME_CS, BME_MOSI, BME_MISO, BME_SCK);
BH1750 lightMeter;
bool bmeOk = false, luxOk = false;
 
volatile uint32_t flowPulses = 0;
void IRAM_ATTR pulseCounter() { flowPulses++; }
 
// Acumuladores del periodo actual (se promedian al publicar)
struct Acc { double s = 0; int n = 0; void add(float v) { if (!isnan(v)) { s += v; n++; } } float avg() { return n ? s / n : NAN; } };
Acc aTemp, aHum, aPres, aLux, aDist;
uint32_t periodPulses = 0;
unsigned long periodStart = 0;
float lastTemp = NAN, lastHum = NAN, lastDist = NAN, lastLux = NAN, lastFlow = 0;
 
// Cola de payloads pendientes
String buf[BUF_N];
int bHead = 0, bCount = 0;
unsigned long sent = 0, dropped = 0;
 
esp_mqtt_client_handle_t mqtt;
volatile bool mqttOk = false;
char clientId[40];
 
float levelPct(float d) { return constrain((TANK_EMPTY_CM - d) / (TANK_EMPTY_CM - TANK_FULL_CM) * 100.0, 0, 100); }
 
float readDistance() {
  digitalWrite(TRIG_PIN, LOW);  delayMicroseconds(2);
  digitalWrite(TRIG_PIN, HIGH); delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);
  long dur = pulseIn(ECHO_PIN, HIGH, 25000);
  return dur ? dur * 0.034 / 2 : NAN;   // sin eco = sin dato (no cuenta en el promedio)
}
 
void sample() {
  if (bmeOk) {
    lastTemp = bme.readTemperature(); lastHum = bme.readHumidity();
    aTemp.add(lastTemp); aHum.add(lastHum); aPres.add(bme.readPressure() / 100.0F);
  }
  if (luxOk && lightMeter.measurementReady()) { lastLux = lightMeter.readLightLevel(); if (lastLux >= 0) aLux.add(lastLux); }
  lastDist = readDistance(); aDist.add(lastDist);
}
 
void addVar(String& s, const char* label, float v, uint64_t tsMs, int dec = 2) {
  if (isnan(v)) return;
  s += (s.length() > 1 ? "," : "");
  s += "\"" + String(label) + "\":{\"value\":" + String(v, dec);
  if (tsMs) s += ",\"timestamp\":" + String(tsMs);
  s += "}";
}
 
void closePeriod() {
  unsigned long now = millis();
  noInterrupts(); uint32_t p = flowPulses; flowPulses = 0; interrupts();
  float secs = (now - periodStart) / 1000.0;
  periodStart = now;
  float flow = secs > 0 ? (p / secs) / 7.5 : NAN;   // YF-S201: Hz = 7.5 * L/min
  lastFlow = flow;
 
  time_t t = time(nullptr);
  uint64_t tsMs = t > 1700000000 ? (uint64_t)t * 1000ULL : 0;   // sin NTP: Ubidots pone su hora
  float d = aDist.avg(), lux = aLux.avg();
  String s = "{";
  addVar(s, "nivel_agua", isnan(d) ? NAN : levelPct(d), tsMs, 1);
  addVar(s, "distancia_cm", d, tsMs);
  addVar(s, "caudal", flow, tsMs);
  addVar(s, "temperatura", aTemp.avg(), tsMs);
  addVar(s, "humedad", aHum.avg(), tsMs);
  addVar(s, "presion", aPres.avg(), tsMs);
  addVar(s, "luz_lux", lux, tsMs, 1);
  addVar(s, "radiacion", isnan(lux) ? NAN : lux * 0.0079, tsMs);   // ~W/m2 de luz solar
  addVar(s, "lecturas_validas_nivel", aDist.n, tsMs, 0);           // calidad del dato
  s += "}";
  aTemp = Acc(); aHum = Acc(); aPres = Acc(); aLux = Acc(); aDist = Acc();
 
  if (!tsMs) { Serial.println("Sin hora NTP todavia: muestra descartada (se subiria con hora falsa)"); return; }
  if (bCount == BUF_N) { bHead = (bHead + 1) % BUF_N; bCount--; dropped++; }   // cola llena: se pierde la mas vieja
  buf[(bHead + bCount) % BUF_N] = s;
  bCount++;
  Serial.println(s);
}
 
void flush() {
  static unsigned long last = 0;
  if (!mqttOk || !bCount || millis() - last < 1200) return;   // max ~1 msg/s hacia Ubidots
  last = millis();
  if (esp_mqtt_client_publish(mqtt, "/v1.6/devices/" DEVICE_LABEL, buf[bHead].c_str(), 0, 1, 0) < 0) return;
  buf[bHead] = String();
  bHead = (bHead + 1) % BUF_N; bCount--; sent++;
}
 
void onMqtt(void*, esp_event_base_t, int32_t id, void*) {
  if (id == MQTT_EVENT_CONNECTED) { mqttOk = true; Serial.println("Ubidots conectado"); }
  else if (id == MQTT_EVENT_DISCONNECTED) { mqttOk = false; Serial.println("Ubidots desconectado"); }
}
 
void drawOled() {
  char b[32];
  display.clearDisplay();
  display.fillRect(0, 0, 128, 11, WHITE);
  display.setTextColor(BLACK);
  display.setCursor(2, 2); display.print("RECOLECCION");
  snprintf(b, sizeof b, "W%c U%c", WiFi.status() == WL_CONNECTED ? '+' : '-', mqttOk ? '+' : '-');
  display.setCursor(128 - 6 * strlen(b) - 2, 2); display.print(b);
  display.setTextColor(WHITE);
  display.setCursor(0, 15);
  snprintf(b, sizeof b, isnan(lastDist) ? "Nivel: sin eco" : "Nivel: %.0f%% %.1fcm", levelPct(lastDist), lastDist); display.print(b);
  display.setCursor(0, 26);
  snprintf(b, sizeof b, "%.1fC %.0f%% Q%.1f", lastTemp, lastHum, lastFlow); display.print(b);
  display.setCursor(0, 37);
  snprintf(b, sizeof b, "Luz %.0f lx", lastLux); display.print(b);
  display.setCursor(0, 48);
  snprintf(b, sizeof b, "Env %lu Cola %d", sent, bCount); display.print(b);
  display.setCursor(0, 57);
  int left = (PUBLISH_MS - (millis() - periodStart)) / 1000;
  snprintf(b, sizeof b, "Prox. envio %ds", left < 0 ? 0 : left); display.print(b);
  display.display();
}
 
void setup() {
  Serial.begin(115200);
  Wire.begin(5, 4);
  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) Serial.println("OLED no encontrada");
  display.clearDisplay(); display.setTextSize(1); display.setTextColor(WHITE);
  display.setCursor(0, 25); display.print("Recoleccion..."); display.display();
 
  bmeOk = bme.begin();
  luxOk = lightMeter.begin();
  if (!bmeOk) Serial.println("BME280 no encontrado");
  if (!luxOk) Serial.println("BH1750 no encontrado");
 
  pinMode(TRIG_PIN, OUTPUT); pinMode(ECHO_PIN, INPUT);
  pinMode(LED_GREEN, OUTPUT); pinMode(LED_RED, OUTPUT);
  dacWrite(25, 128);   // PAM8403 en D25: punto medio = silencio (este programa no reproduce audio)
  pinMode(PULSE_PIN, INPUT_PULLUP);
  attachInterrupt(digitalPinToInterrupt(PULSE_PIN), pulseCounter, FALLING);
 
  WiFi.mode(WIFI_STA);
  int n = WiFi.scanNetworks();   // diagnostico: que redes 2.4 GHz ve el ESP32
  Serial.printf("Redes visibles (%d):\n", n);
  for (int i = 0; i < n; i++) Serial.printf("  %s  canal %d  %d dBm\n", WiFi.SSID(i).c_str(), WiFi.channel(i), WiFi.RSSI(i));
  WiFi.scanDelete();
  WiFi.setAutoReconnect(true);
  WiFi.begin(WIFI_SSID, WIFI_PASS);
  configTime(-5 * 3600, 0, "pool.ntp.org", "time.google.com");
 
  snprintf(clientId, sizeof clientId, "hydroalert-rec-%llx", ESP.getEfuseMac());
  esp_mqtt_client_config_t mc = {};
  mc.broker.address.uri = "mqtt://industrial.api.ubidots.com:1883";
  mc.credentials.username = UBIDOTS_TOKEN;
  mc.credentials.authentication.password = "";
  mc.credentials.client_id = clientId;
  mqtt = esp_mqtt_client_init(&mc);
  esp_mqtt_client_register_event(mqtt, MQTT_EVENT_ANY, onMqtt, nullptr);
  esp_mqtt_client_start(mqtt);   // reconecta solo
 
  periodStart = millis();
  if (String(UBIDOTS_TOKEN).startsWith("PEGA_AQUI")) Serial.println("FALTA EL TOKEN DE UBIDOTS en UBIDOTS_TOKEN");
}
 
void loop() {
  static unsigned long lastSample = 0, lastOled = 0;
  unsigned long now = millis();
  if (now - lastSample >= SAMPLE_MS) { lastSample = now; sample(); }
  if (now - periodStart >= PUBLISH_MS) closePeriod();
  flush();
  if (now - lastOled >= 500) { lastOled = now; drawOled(); }
  static unsigned long lastNet = 0;
  if (now - lastNet >= 10000) {   // estado de red por serial (1=sin SSID, 3=conectado, 4=fallo, 6=desconectado)
    lastNet = now;
    Serial.printf("WiFi %s estado=%d ip=%s rssi=%d | Ubidots %s | cola %d\n", WIFI_SSID, WiFi.status(),
                  WiFi.localIP().toString().c_str(), WiFi.RSSI(), mqttOk ? "OK" : "--", bCount);
  }
  digitalWrite(LED_GREEN, mqttOk);
  digitalWrite(LED_RED, !mqttOk && (now / 500) % 2);   // rojo parpadea: sin Ubidots (datos quedan en cola)
}
```

</details>

**Anexo E. Código y configuración del Gateway** (Raspberry Pi): \_\_\_\_
```
#include <Wire.h>
#include <SPI.h>
#include <WiFi.h>
#include <WebServer.h>
#include <Preferences.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>
#include <Adafruit_BME280.h>
#include <BH1750.h>
#include <time.h>
#include "mqtt_client.h"   // esp-mqtt nativo del core ESP32 3.x: corre en su propia tarea FreeRTOS
#include "dashboard.h"
#include "audios.h"                   // ALARMA.mp3 y silencioalarma.mp3 en PCM 8 bit 22050 Hz
#include "driver/dac_continuous.h"    // DAC por DMA: el audio no bloquea web, sensores ni MQTT

// --- WLAN de las autoridades = red del Gateway (Raspberry Pi 5) ---
#define NET_SSID "HydroAlert-NET"
#define NET_PASS "hydroalert2026"
#define MQTT_URI "mqtt://192.168.4.1:1883"   // Mosquitto en la Pi
// Identificador unico de ESTE nodo: cambiarlo en cada ESP32 (esp32-02, esp32-03...).
// Solo "esp32-01" sube a Ubidots; los demas se ven en el tablero de la Pi.
#define NODE_ID "esp32-01"
#define T_SENS     "hydroalert/esp32/sensores"
#define T_CMD      "hydroalert/esp32/comandos"                 // silenciar todos (Ubidots / tablero)
#define T_CMD_NODO "hydroalert/esp32/comandos/" NODE_ID        // silenciar solo este nodo
#define T_CFG_NODO "hydroalert/esp32/config/" NODE_ID          // umbrales de este nodo (retenido)
#define T_EST_NODO "hydroalert/esp32/estado/" NODE_ID          // LWT online/offline (retenido)
esp_mqtt_client_handle_t mqtt;
volatile bool mqttOk = false;
unsigned long pubEveryMs = 5000;           // lo cambia el tablero del Gateway (intervalo_s)

// --- Red WiFi propia de respaldo (Access Point) ---
// OJO: 192.168.5.x, NO 192.168.4.x (esa es la red de la Pi; si coinciden el ESP32 no llega al broker)
#define AP_SSID "HydroAlert-WIFI"
#define AP_PASS "iot12345"        // WPA2 exige minimo 8 caracteres. IP: http://192.168.5.1
WebServer server(80);

// --- Acceso restringido al tablero local (requisito del reto) ---
#define WEB_USER "admin"
#define WEB_PASS "hydroalert"     // cambiar antes de la sustentacion
bool auth() {
  if (server.authenticate(WEB_USER, WEB_PASS)) return true;
  server.requestAuthentication(BASIC_AUTH, "HydroAlert");
  return false;
}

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
#define TRIG_PIN 21   // baquela: TRIG soldado al GPIO21
#define ECHO_PIN 19   // baquela: ECHO al GPIO19 (con divisor 1k/2k)

// --- YF-S201 ---
#define PULSE_PIN 23
volatile int flow_pulses = 0;
void IRAM_ATTR pulseCounter() { flow_pulses++; }

// --- Semaforo LED + buzzer (mismos pines que la simulacion/wiki) ---
#define LED_GREEN  32   // LED verde externo: encendido = NORMAL (paso de GPIO25 a GPIO32: el 25 ahora es audio)
#define LED_RED    27   // LED rojo externo: parpadea = ADVERTENCIA, fijo = CRITICO
// Audio (reemplaza al buzzer): DAC canal 0 = GPIO25 -> entrada L del PAM8403
#define VOLUMEN    1.0  // 0.0 a 1.0

// --- Estado ---
enum Level { NORMAL, WARNING, CRITICAL };
const char* LEVEL_TXT[] = {"NORMAL", "ADVERTENCIA", "CRITICO"};

float temp = NAN, hum = NAN, pres = NAN, lux = 0, distance = 0, flowRate = 0;
Level level = NORMAL, lastLevel = NORMAL;

// --- Umbrales (editables desde el dashboard, se guardan en flash) ---
// Distancia al agua: mayor distancia = menos nivel. Caudal: menor = peor.
// Maqueta: tanque vacio = 7 cm al sensor, lleno = 3 cm. Defaults: advertencia <60 %, critico <30 % (wiki).
#define TANK_EMPTY_CM 7.0
#define TANK_FULL_CM  3.0
float levelPct(float d) { return constrain((TANK_EMPTY_CM - d) / (TANK_EMPTY_CM - TANK_FULL_CM) * 100.0, 0, 100); }
struct Config { float dW = 4.6, dC = 5.8, fW = 2.0, fC = 0.5; bool flowOn = false; } cfg;
Preferences prefs;
#define CONFIRM_MS 3000   // el estado nuevo debe sostenerse este tiempo antes de cambiar
#define HYST_D 1.0        // histeresis distancia (cm)
#define HYST_F 0.1        // histeresis caudal (L/min)
bool fault = false;       // ultrasonico sin eco
const char* why = "";     // que variable causa el nivel actual

bool muted = false;                // silencia solo el audio de alarma (LEDs siguen)
unsigned long testUntil = 0;        // prueba de alarmas activa hasta este millis
volatile bool sonarSilencio = false;  // pide al hilo de audio tocar silencioalarma una vez

// Unico punto para silenciar/reactivar (web local, Gateway, Ubidots): al silenciar suena el aviso
void setMuted(bool m, const char* origen) {
  if (m && !muted) sonarSilencio = true;
  muted = m;
  char e[32]; snprintf(e, sizeof e, "%s %s", m ? "Silencio" : "Reactivada", origen);
  addEvent(e);
}

// --- Historial: 180 muestras cada 5 s = 15 min ---
#define HN 180
#define HSTEP_MS 5000
struct Sample { float t, h, d, f; };
Sample hist[HN];
int hHead = 0, hCount = 0;

// --- Eventos recientes ---
#define EN 20
struct Event { unsigned long sec; char msg[32]; };
Event events[EN];
int eHead = 0, eCount = 0;

portMUX_TYPE evMux = portMUX_INITIALIZER_UNLOCKED;   // lo llaman 3 tareas: loop, sensores y MQTT
void addEvent(const char* m) {
  portENTER_CRITICAL(&evMux);
  events[eHead].sec = millis() / 1000;
  strncpy(events[eHead].msg, m, 31); events[eHead].msg[31] = 0;
  eHead = (eHead + 1) % EN;
  if (eCount < EN) eCount++;
  portEXIT_CRITICAL(&evMux);
}

String num(float v, int dec = 1) { return isnan(v) ? "null" : String(v, dec); }

// ---------- HTTP ----------
void sendJson(const String& s) {
  server.sendHeader("Cache-Control", "no-store");
  server.send(200, "application/json", s);
}

String statusJson() {
  bool testing = millis() < testUntil;
  String s = "{\"temp\":" + num(temp) + ",\"hum\":" + num(hum) + ",\"pres\":" + num(pres, 0) +
             ",\"lux\":" + num(lux, 0) + ",\"dist\":" + num(distance) + ",\"pct\":" + (fault ? String("null") : String(levelPct(distance), 0)) + ",\"flow\":" + num(flowRate) +
             ",\"level\":" + String((int)level) + ",\"levelTxt\":\"" + LEVEL_TXT[level] + "\"" +
             ",\"fault\":" + (fault ? "true" : "false") + ",\"why\":\"" + why + "\"" +
             ",\"muted\":" + (muted ? "true" : "false") + ",\"test\":" + (testing ? "true" : "false") +
             ",\"up\":" + String(millis() / 1000) + "}";
  return s;
}

String historyJson() {
  String t = "[", h = "[", d = "[", f = "[";
  for (int i = 0; i < hCount; i++) {
    Sample& x = hist[(hHead - hCount + i + HN) % HN];
    String c = i ? "," : "";
    t += c + num(x.t); h += c + num(x.h); d += c + num(x.d); f += c + num(x.f);
  }
  String ev = "[";
  for (int i = 0; i < eCount; i++) {   // mas reciente primero
    Event& e = events[(eHead - 1 - i + EN) % EN];
    ev += String(i ? "," : "") + "{\"u\":" + e.sec + ",\"m\":\"" + e.msg + "\"}";
  }
  return "{\"step\":" + String(HSTEP_MS / 1000) + ",\"t\":" + t + "],\"h\":" + h + "],\"d\":" + d + "],\"f\":" + f + "],\"ev\":" + ev + "]}";
}

String configJson() {
  return "{\"dw\":" + String(cfg.dW, 1) + ",\"dc\":" + String(cfg.dC, 1) + ",\"fw\":" + String(cfg.fW, 1) +
         ",\"fc\":" + String(cfg.fC, 1) + ",\"fon\":" + (cfg.flowOn ? "true" : "false") + "}";
}

void saveConfig() {
  prefs.putFloat("dW", cfg.dW); prefs.putFloat("dC", cfg.dC);
  prefs.putFloat("fW", cfg.fW); prefs.putFloat("fC", cfg.fC);
  prefs.putBool("fOn", cfg.flowOn);
}

void setupServer() {
  server.on("/api/config", HTTP_GET, []() { if (auth()) sendJson(configJson()); });
  server.on("/api/config", HTTP_POST, []() {
    if (!auth()) return;
    float dw = server.arg("dw").toFloat(), dc = server.arg("dc").toFloat();
    float fw = server.arg("fw").toFloat(), fc = server.arg("fc").toFloat();
    bool ok = dw >= 2 && dc > dw && dc <= 400 && fc >= 0 && fw > fc && fw <= 100;
    if (!ok) { server.send(400, "application/json", "{\"error\":\"Valores invalidos: advertencia < critico en distancia, y critico < advertencia en caudal\"}"); return; }
    cfg.dW = dw; cfg.dC = dc; cfg.fW = fw; cfg.fC = fc; cfg.flowOn = server.arg("fon") == "1";
    saveConfig();
    addEvent("Umbrales actualizados");
    sendJson(configJson());
  });
  server.on("/", []() { if (auth()) server.send_P(200, "text/html", DASHBOARD_HTML); });
  server.on("/api/status", []() { if (auth()) sendJson(statusJson()); });
  server.on("/api/history", []() { if (auth()) sendJson(historyJson()); });
  server.on("/api/mute", HTTP_POST, []() {
    if (!auth()) return;
    setMuted(server.arg("on") == "1", "local");
    sendJson(statusJson());
  });
  server.on("/api/test", HTTP_POST, []() {
    if (!auth()) return;
    testUntil = millis() + 4000;
    addEvent("Prueba de alarmas");
    sendJson(statusJson());
  });
  server.begin();
}

// ---------- Sensores ----------
void readSensors() {
  temp = bme.readTemperature();
  hum = bme.readHumidity();
  pres = bme.readPressure() / 100.0F;
  if (lightMeter.measurementReady()) lux = lightMeter.readLightLevel();

  digitalWrite(TRIG_PIN, LOW);  delayMicroseconds(2);
  digitalWrite(TRIG_PIN, HIGH); delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);
  long dur = pulseIn(ECHO_PIN, HIGH, 25000);   // timeout: sin eco no bloquea el servidor
  distance = dur ? dur * 0.034 / 2 : 0;
}

void updateFlow() {
  static unsigned long prev = 0;
  unsigned long now = millis();
  if (now - prev < 1000) return;
  noInterrupts(); int p = flow_pulses; flow_pulses = 0; interrupts();
  flowRate = (p * 1000.0 / (now - prev)) / 7.5;   // YF-S201: Hz = 7.5 * L/min
  prev = now;
}

// Nivel = el peor entre distancia y caudal. Con histeresis y confirmacion de CONFIRM_MS.
// Sin eco del ultrasonico: falla de sensor (advertencia, nunca critico por si solo).
void evaluateLevel() {
  static int dLvl = 0, fLvl = 0, noEcho = 0, pending = 0;
  static unsigned long since = 0;
  static bool lastFault = false;

  noEcho = distance > 0 ? 0 : noEcho + 1;
  fault = noEcho >= 6;                       // ~3 s seguidos sin eco
  if (fault != lastFault) { addEvent(fault ? "Sensor nivel sin eco" : "Sensor nivel recuperado"); lastFault = fault; }

  if (fault) dLvl = WARNING;
  else if (distance > 0) {                   // la histeresis retiene el nivel actual cerca del umbral
    float hw = dLvl >= 1 ? HYST_D : 0, hc = dLvl >= 2 ? HYST_D : 0;
    dLvl = distance > cfg.dC - hc ? 2 : distance > cfg.dW - hw ? 1 : 0;
  }

  if (cfg.flowOn) {
    float hw = fLvl >= 1 ? HYST_F : 0, hc = fLvl >= 2 ? HYST_F : 0;
    fLvl = flowRate < cfg.fC + hc ? 2 : flowRate < cfg.fW + hw ? 1 : 0;
  } else fLvl = 0;

  int raw = max(dLvl, fLvl);
  if (raw == level) pending = raw;
  else if (raw != pending) { pending = raw; since = millis(); }
  else if (millis() - since >= CONFIRM_MS) level = (Level)raw;

  why = level == NORMAL ? "" : fault && dLvl >= fLvl ? "Sensor de nivel sin eco" : dLvl >= fLvl ? "Nivel del tanque" : "Caudal";

  if (level != lastLevel) {
    char m[32]; snprintf(m, sizeof m, "%s: %s", LEVEL_TXT[level], why);
    addEvent(level == NORMAL ? LEVEL_TXT[level] : m);
    if (level != CRITICAL) muted = false;    // el silencio solo dura la emergencia
    lastLevel = level;
  }
}

void driveOutputs() {
  bool testing = millis() < testUntil;
  bool blink = (millis() / 400) % 2;
  if (testing) {
    digitalWrite(LED_GREEN, blink); digitalWrite(LED_RED, blink);
    return;
  }
  digitalWrite(LED_GREEN, level == NORMAL);
  digitalWrite(LED_RED, level == CRITICAL ? HIGH : level == WARNING ? blink : LOW);
}

// ---------- Audio (PAM8403) ----------
dac_continuous_handle_t dacH;
#define AUDIO_CHUNK 1024

bool alarmaSonando() { return millis() < testUntil || (level == CRITICAL && !muted); }
bool siempre() { return true; }

// Copia por bloques desde flash aplicando volumen; dac_continuous_write bloquea solo este hilo
void tocar(const uint8_t* d, uint32_t len, bool (*seguir)()) {
  static uint8_t b[AUDIO_CHUNK];
  for (uint32_t i = 0; i < len && seguir(); i += AUDIO_CHUNK) {
    uint32_t n = min<uint32_t>(AUDIO_CHUNK, len - i);
    for (uint32_t k = 0; k < n; k++) b[k] = 128 + (int)((d[i + k] - 128) * VOLUMEN);
    dac_continuous_write(dacH, b, n, nullptr, -1);
  }
}

// Hilo de audio: alarma en bucle mientras haya emergencia sin silenciar; aviso una vez al silenciar.
// En reposo manda silencio (128) para que el DMA nunca repita audio viejo ni haga "pop".
void audioTask(void*) {
  static uint8_t calla[AUDIO_CHUNK];
  memset(calla, 128, sizeof calla);
  for (;;) {
    if (sonarSilencio) { sonarSilencio = false; tocar(AUDIO_SILENCIO, AUDIO_SILENCIO_LEN, siempre); }
    else if (alarmaSonando()) tocar(AUDIO_ALARMA, AUDIO_ALARMA_LEN, alarmaSonando);
    else dac_continuous_write(dacH, calla, sizeof calla, nullptr, -1);
  }
}

void setupAudio() {
  dac_continuous_config_t c = {};
  c.chan_mask = DAC_CHANNEL_MASK_CH0;          // GPIO25
  c.desc_num = 4;
  c.buf_size = AUDIO_CHUNK;
  c.freq_hz = AUDIO_RATE;
  c.offset = 0;
  c.clk_src = DAC_DIGI_CLK_SRC_DEFAULT;        // soporta >= ~20 kHz (por eso los audios van a 22050 Hz)
  c.chan_mode = DAC_CHANNEL_MODE_SIMUL;
  if (dac_continuous_new_channels(&c, &dacH) != ESP_OK || dac_continuous_enable(dacH) != ESP_OK) {
    Serial.println("Error iniciando DAC de audio");
    return;
  }
  xTaskCreatePinnedToCore(audioTask, "audio", 4096, nullptr, 2, nullptr, 1);
}

// Layout 128x64: barra de estado, distancia grande, barra de nivel con marcas de umbral, 2 filas de datos
void drawOled() {
  char b[32];
  bool testing = millis() < testUntil;
  bool flash = (millis() / 400) % 2;
  const char* st = testing ? "PRUEBA" : fault ? "SENSOR?" : level == NORMAL ? "NORMAL" : level == WARNING ? "ADVERT." : "CRITICO";

  display.clearDisplay();
  // barra superior: invertida; en critico parpadea
  bool inv = !(level == CRITICAL && !testing && flash);
  display.fillRect(0, 0, 128, 11, inv ? WHITE : BLACK);
  display.setTextColor(inv ? BLACK : WHITE);
  display.setCursor(2, 2); display.print(st);
  snprintf(b, sizeof b, "W%c M%c", WiFi.status() == WL_CONNECTED ? '+' : '-', mqttOk ? '+' : '-');  // WiFi Pi / MQTT
  display.setCursor(128 - 6 * strlen(b) - 2, 2); display.print(b);
  display.setTextColor(WHITE);

  // distancia grande
  display.setTextSize(2);
  display.setCursor(0, 15);
  if (fault) display.print("-- "); else display.print(distance, 1);
  display.setTextSize(1);
  display.setCursor(display.getCursorX() + 2, 22); display.print("cm");
  if (!fault) {                                     // porcentaje de nivel arriba a la derecha
    snprintf(b, sizeof b, "%.0f%%", levelPct(distance));
    display.setCursor(128 - 6 * strlen(b), 15); display.print(b);
  }

  // barra de nivel: mas lleno = agua mas cerca; marcas en advertencia y critico
  int fill = fault ? 0 : (int)(1.26 * levelPct(distance));
  display.drawRect(0, 33, 128, 7, WHITE);
  display.fillRect(1, 34, fill, 5, WHITE);
  int xw = 1 + (int)(1.26 * levelPct(cfg.dW)), xc = 1 + (int)(1.26 * levelPct(cfg.dC));
  display.drawFastVLine(xw, 31, 11, WHITE);
  display.drawFastVLine(xc, 31, 11, WHITE);

  // datos ambientales
  display.setCursor(0, 45);
  snprintf(b, sizeof b, isnan(temp) ? "--C" : "%.1fC", temp); display.print(b);
  display.setCursor(48, 45);
  snprintf(b, sizeof b, isnan(hum) ? "--%%" : "%.0f%%", hum); display.print(b);
  display.setCursor(84, 45);
  snprintf(b, sizeof b, isnan(pres) ? "--hPa" : "%.0fhPa", pres); display.print(b);
  display.setCursor(0, 55);
  snprintf(b, sizeof b, "Q%.1fL/m Luz%.0f", flowRate, lux); display.print(b);
  if (muted) { display.setCursor(84, 55); display.print("MUTE"); }
  display.display();
}

// ---------- MQTT con el Gateway ----------
// JSON plano del Gateway: basta con buscar la clave (evita meter ArduinoJson)
float jnum(const String& s, const char* key, float def) {
  int i = s.indexOf(String("\"") + key + "\"");
  if (i < 0) return def;
  i = s.indexOf(':', i);
  return i < 0 ? def : s.substring(i + 1).toFloat();
}

float pctToDist(float p) { return TANK_EMPTY_CM - p / 100.0 * (TANK_EMPTY_CM - TANK_FULL_CM); }

// Config del tablero del Gateway (retenida en hydroalert/esp32/config): umbrales en % y L/min
void applyRemoteConfig(const String& s) {
  float iv = jnum(s, "intervalo_s", NAN);
  float adv = jnum(s, "nivel_advertencia_pct", NAN), crit = jnum(s, "nivel_critico_pct", NAN);
  float qmin = jnum(s, "caudal_minimo_lmin", NAN);
  if (iv >= 1 && iv <= 3600) { pubEveryMs = iv * 1000; prefs.putULong("pubMs", pubEveryMs); }
  if (!isnan(adv) && !isnan(crit) && crit < adv && adv <= 100 && crit >= 0) {
    cfg.dW = pctToDist(adv); cfg.dC = pctToDist(crit);
  }
  if (!isnan(qmin) && qmin >= 0 && qmin < 100) { cfg.fC = qmin; if (cfg.fW <= qmin) cfg.fW = qmin + 0.5; }
  saveConfig();
  addEvent("Config desde Gateway");
}

// Corre en la tarea de esp-mqtt (hilo independiente del loop)
void onMqtt(void*, esp_event_base_t, int32_t id, void* data) {
  esp_mqtt_event_handle_t e = (esp_mqtt_event_handle_t)data;
  if (id == MQTT_EVENT_CONNECTED) {
    mqttOk = true;
    esp_mqtt_client_publish(mqtt, T_EST_NODO, "{\"estado\":\"online\"}", 0, 1, 1);
    esp_mqtt_client_subscribe_single(mqtt, T_CMD, 1);
    esp_mqtt_client_subscribe_single(mqtt, T_CMD_NODO, 1);
    esp_mqtt_client_subscribe_single(mqtt, T_CFG_NODO, 1);
    addEvent("MQTT conectado");
  } else if (id == MQTT_EVENT_DISCONNECTED) {
    if (mqttOk) addEvent("MQTT desconectado");
    mqttOk = false;
  } else if (id == MQTT_EVENT_DATA && e->topic_len > 0) {
    String t, p;                                    // topic/data no terminan en \0
    t.concat(e->topic, e->topic_len);
    p.concat(e->data, e->data_len);
    if (t == T_CMD || t == T_CMD_NODO) {
      float v = jnum(p, "silenciar_alarma", -1);
      if (v >= 0) setMuted(v >= 1, "remoto");
    } else if (t == T_CFG_NODO) applyRemoteConfig(p);
  }
}

// 7 claves que espera el Gateway. Sin hora NTP se omite timestamp y el Gateway usa la suya.
void publishReading() {
  time_t ts = time(nullptr);
  String s = "{\"nodo\":\"" NODE_ID "\",";
  if (ts > 1700000000) s += "\"timestamp\":" + String((unsigned long)ts) + ",";
  s += "\"nivel_agua\":" + (fault ? String("null") : String(levelPct(distance), 1)) +
       ",\"caudal\":" + num(flowRate) + ",\"temperatura\":" + num(temp) + ",\"humedad\":" + num(hum) +
       ",\"presion\":" + num(pres) + ",\"radiacion\":" + num(lux * 0.0079, 1) + "}";  // ~W/m2 de luz solar
  esp_mqtt_client_publish(mqtt, T_SENS, s.c_str(), 0, 1, 0);
}

// Medicion + transmision en su propia tarea FreeRTOS (el loop solo atiende web, OLED y salidas)
void sensorTask(void*) {
  unsigned long lastHist = 0, lastPub = 0;
  for (;;) {
    updateFlow();
    readSensors();
    evaluateLevel();
    unsigned long now = millis();
    if (now - lastHist >= HSTEP_MS) {
      lastHist = now;
      hist[hHead] = {temp, hum, distance, flowRate};
      hHead = (hHead + 1) % HN;
      if (hCount < HN) hCount++;
    }
    if (mqttOk && now - lastPub >= pubEveryMs) { lastPub = now; publishReading(); }
    static unsigned long lastLog = 0;
    if (now - lastLog >= 5000) {   // diagnostico por USB: sensores + red (nan = sensor no responde)
      lastLog = now;
      Serial.printf("[SENS] T=%.1fC H=%.1f%% P=%.1fhPa Luz=%.0flx Dist=%.1fcm Nivel=%s Q=%.2fL/min Pulsos? %s | %s | WiFi=%d IP=%s MQTT=%s\n",
                    temp, hum, pres, lux, distance, fault ? "SIN-ECO" : String(levelPct(distance), 0).c_str(), flowRate,
                    flowRate > 0 ? "si" : "no", LEVEL_TXT[level], WiFi.status(), WiFi.localIP().toString().c_str(), mqttOk ? "OK" : "--");
    }
    vTaskDelay(pdMS_TO_TICKS(500));
  }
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
  pubEveryMs = prefs.getULong("pubMs", pubEveryMs);

  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);
  pinMode(LED_GREEN, OUTPUT); pinMode(LED_RED, OUTPUT);
  setupAudio();                                    // PAM8403 en GPIO25 (reemplaza al buzzer)
  pinMode(PULSE_PIN, INPUT_PULLUP);
  attachInterrupt(digitalPinToInterrupt(PULSE_PIN), pulseCounter, FALLING);

  // STA a la red del Gateway + AP propio de respaldo en otra subred
  WiFi.mode(WIFI_AP_STA);
  WiFi.softAPConfig(IPAddress(192, 168, 5, 1), IPAddress(192, 168, 5, 1), IPAddress(255, 255, 255, 0));
  WiFi.softAP(AP_SSID, AP_PASS);
  WiFi.setAutoReconnect(true);
  WiFi.begin(NET_SSID, NET_PASS);
  configTime(-5 * 3600, 0, "pool.ntp.org", "time.google.com");   // Colombia UTC-5 (la Pi da salida a internet)
  Serial.print("AP respaldo: http://"); Serial.println(WiFi.softAPIP());
  setupServer();
  addEvent("Sistema iniciado");

  esp_mqtt_client_config_t mc = {};
  mc.broker.address.uri = MQTT_URI;
  mc.credentials.client_id = "hydroalert-" NODE_ID;   // unico por nodo (si se repite, el broker los desconecta)
  mc.session.last_will.topic = T_EST_NODO;          // el Gateway ve "offline" si el nodo se cae
  mc.session.last_will.msg = "{\"estado\":\"offline\"}";
  mc.session.last_will.qos = 1;
  mc.session.last_will.retain = 1;
  mqtt = esp_mqtt_client_init(&mc);
  esp_mqtt_client_register_event(mqtt, MQTT_EVENT_ANY, onMqtt, nullptr);
  esp_mqtt_client_start(mqtt);                      // reconecta solo si cae WiFi o la Pi

  xTaskCreatePinnedToCore(sensorTask, "sensores", 6144, nullptr, 1, nullptr, 1);
}

void loop() {
  static unsigned long lastOled = 0, lastIp = 0;
  unsigned long now = millis();

  server.handleClient();
  if (now - lastOled >= 200) { lastOled = now; drawOled(); }
  if (WiFi.status() == WL_CONNECTED && now - lastIp >= 30000) {   // IP del tablero en la red de la Pi
    lastIp = now; Serial.print("Tablero en http://"); Serial.println(WiFi.localIP());
  }

  driveOutputs();
}
```
 
**Anexo F. Esquemático y fotos del montaje:** \_\_\_\_
<img width="899" height="1599" alt="image" src="https://github.com/user-attachments/assets/f76f893d-d03d-4a39-8e55-08c0a264f215" />

 
**Anexo G. Prompts o conversaciones de las IA:**
- "Necesitamos ayuda en el cableado y generación del código para la conexión con la Raspberry Pi y Ubidots"
-"Ayúdanos a estandarizar los payloads para que la información llegue bien a Ubidots"
 
## 10.3 Referencias
 
[1] Ministerio de Ambiente y Desarrollo Sostenible, "Gobierno confirma inicio del fenómeno de El Niño y alerta sobre su alcance," Minambiente, Bogotá, Colombia, Jun. 2026. [En línea]. Disponible: https://www.minambiente.gov.co/gobierno-confirma-inicio-del-fenomeno-de-el-nino-y-alerta-sobre-su-alcance/
 
[2] Caracol Radio, "Fenómeno del Niño: los municipios en Cundinamarca con mayor riesgo de desabastecimiento de agua," Caracol Radio Bogotá, Sección Nacional, Jun. 16, 2026. [En línea]. Disponible: https://caracol.com.co/2026/06/16/fenomeno-del-nino-los-municipios-en-cundinamarca-con-mayor-riesgo-de-desabastecimiento-de-agua/
 
[3] Infobae, "Fenómeno de El Niño en Colombia: estos son los 16 escenarios de riesgo que podría vivir Bogotá," Infobae Colombia, Sección Medio Ambiente, Jul. 08, 2026. [En línea]. Disponible: https://www.infobae.com/colombia/2026/07/08/fenomeno-de-el-nino-en-colombia-estos-son-los-16-escenarios-de-riesgo-que-podria-vivir-bogota/
 
[4] Gobernación de Cundinamarca, "Plan de Contingencia para el Fenómeno de El Niño," Unidad Administrativa Especial para la Gestión del Riesgo de Desastres (UAEGRD), Bogotá, Colombia, Inf. Técnico, 2026. [En línea]. Disponible: https://www.cundinamarca.gov.co/wcm/connect/107cf680-7a33-47d6-8f65-0d534e1de1e2/PLAN+DE+CONTIGENCIA+FEN%C3%93MENO+EL+NI%C3%91O.pdf
 
[5] OASIS, "MQTT Version 3.1.1," OASIS Standard, Oct. 2014 (también ISO/IEC 20922:2016). [En línea]. Disponible: https://docs.oasis-open.org/mqtt/mqtt/v3.1.1/mqtt-v3.1.1.html
 
[6] J. Reschke, "The 'Basic' HTTP Authentication Scheme," RFC 7617, IETF, Sep. 2015. [En línea]. Disponible: https://www.rfc-editor.org/rfc/rfc7617
 
[7] T. Bray, Ed., "The JavaScript Object Notation (JSON) Data Interchange Format," RFC 8259, IETF, Dic. 2017. [En línea]. Disponible: https://www.rfc-editor.org/rfc/rfc8259
 
[8] IEC, "Degrees of protection provided by enclosures (IP Code)," IEC 60529, 1989 (con enmiendas hasta 2013).
 
[9] Eclipse Foundation, "Eclipse Mosquitto: documentación (mosquitto.conf, mosquitto_passwd, ACL)." [En línea]. Disponible: https://mosquitto.org/documentation/
 
[10] SQLite Consortium, "SQLite documentation." [En línea]. Disponible: https://www.sqlite.org/docs.html
 
[11] Ubidots, "Ubidots MQTT API reference." [En línea]. Disponible: https://docs.ubidots.com/
 
[12] Espressif Systems, "Arduino-ESP32 documentation (WiFi, WebServer, Preferences)." [En línea]. Disponible: https://docs.espressif.com/projects/arduino-esp32/en/latest/
 
[13] FreeRTOS, "FreeRTOS documentation." [En línea]. Disponible: https://docs.freertos.org/
 
[14] Congreso de la República de Colombia, "Ley Estatutaria 1581 de 2012: por la cual se dictan disposiciones generales para la protección de datos personales," Bogotá, Colombia, 2012.
 
[15] IEEE, "IEEE Standard for Information Technology: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications," IEEE 802.11.
 
[16] Bosch Sensortec, "BME280 combined humidity and pressure sensor, datasheet." [En línea]. Disponible: https://www.bosch-sensortec.com/
 
[17] Components101, "YF-S201 water flow sensor datasheet." [En línea]. Disponible: https://components101.com/sensors/yf-s201-water-flow-sensor
 
[18] Adafruit, "Ultrasonic sonar distance sensors (HC-SR04)." [En línea]. Disponible: https://learn.adafruit.com/ultrasonic-sonar-distance-sensors

[19] H. Hersbach et al., "The ERA5 global reanalysis," *Quarterly Journal of the Royal Meteorological Society*, vol. 146, no. 730, pp. 1999-2049, 2020. Datos consultados con Open-Meteo Historical Weather API. [En línea]. Disponible: https://open-meteo.com/en/docs/historical-weather-api
 
[20] Copernicus Emergency Management Service, "GloFAS: Global Flood Awareness System." Datos consultados con Open-Meteo Flood API. [En línea]. Disponible: https://open-meteo.com/en/docs/flood-api
 
[21] F. Pedregosa et al., "Scikit-learn: Machine Learning in Python," *Journal of Machine Learning Research*, vol. 12, pp. 2825-2830, 2011.
 
[22] IDEAM, "Nivel Instantáneo del Río," Datos Abiertos Colombia. [En línea]. Disponible: https://www.datos.gov.co/d/bdmn-sqnh
 