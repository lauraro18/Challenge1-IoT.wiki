# IoT-HydroAlert: Sistema IoT Embebido de Bajo Costo para Monitoreo Hidrometeorológico y Alerta Temprana In Situ en Sabana Centro

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Platform: ESP32](https://img.shields.io/badge/Platform-ESP32%20DevKit%20V1-blue.svg)](https://www.espressif.com/)
[![Simulation: Wokwi](https://img.shields.io/badge/Simulation-Wokwi%20IoT-green.svg)](https://wokwi.com/)
[![Academic: Universidad de La Sabana](https://img.shields.io/badge/Academic-Universidad%20de%20La%20Sabana-navy.svg)](https://www.unisabana.edu.co/)

> **Proyecto:** Challenge #1 – Internet de las Cosas (IoT)  
> **Facultad de Ingeniería – Universidad de La Sabana (2026-2)**  
> **Docente:** Andrés Felipe Beltrán Pinzón (`@afbeltranp`)  
> **Equipo de Trabajo:**
> - Andrés Felipe Azcona Gómez
> - Martín Polo Santini
> - Laura Sofía González Rodríguez

---

## Tabla de Contenido

1. [Resumen General (Executive Summary & Abstract)](#1-resumen-general)
2. [Contexto y Problemática](#2-contexto-y-problemática)
3. [Objetivos](#3-objetivos)
4. [Requerimientos y Restricciones de Diseño](#4-requerimientos-y-restricciones-de-diseño)
5. [Solución Propuesta y Arquitectura Conceptual](#5-solución-propuesta-y-arquitectura-conceptual)
6. [Diseño Detallado del Sistema](#6-diseño-detallado-del-sistema)
   - 6.1. [Arquitectura de Bloques Hardware y Software](#61-arquitectura-de-bloques-hardware-y-software)
   - 6.2. [Desarrollo Teórico Modular y Formulación Matemática](#62-desarrollo-teórico-modular-y-formulación-matemática)
   - 6.3. [Diagramas UML de la Solución](#63-diagramas-uml-de-la-solución)
   - 6.4. [Diseño Esquemático y Distribución Electrónica](#64-diseño-esquemático-y-distribución-electrónica)
   - 6.5. [Estándares de Ingeniería Aplicados](#65-estándares-de-ingeniería-aplicados)
7. [Simulación en Entorno Virtual (Wokwi)](#7-simulación-en-entorno-virtual-wokwi)
8. [Implementación del Prototipo Físico](#8-implementación-del-prototipo-físico)
9. [Protocolo de Pruebas y Validación](#9-protocolo-de-pruebas-y-validación)
10. [Resultados Experimentales y Análisis de Desempeño](#10-resultados-experimentales-y-análisis-de-desempeño)
11. [Autoevaluación del Protocolo de Pruebas](#11-autoevaluación-del-protocolo-de-pruebas)
12. [Modelo de Negocio y Análisis Económico](#12-modelo-de-negocio-y-análisis-económico)
13. [Roles y Matriz de Contribuciones](#13-roles-y-matriz-de-contribuciones)
14. [Conclusiones, Retos Técnicos y Trabajo Futuro](#14-conclusiones-retos-técnicos-y-trabajo-futuro)
15. [Declaración del Uso de Inteligencia Artificial](#15-declaración-del-uso-de-inteligencia-artificial)
16. [Anexos y Referencias Bibliográficas](#16-anexos-y-referencias-bibliográficas)

---

# 1. Resumen General

### Resumen Ejecutivo (Español)
El proyecto **IoT-HydroAlert** presenta el diseño, desarrollo, implementación y validación experimental de un sistema ciberfísico embebido de bajo costo para el monitoreo hidrometeorológico continuo y la generación de alertas tempranas *in situ* ante eventos de estrés y desabastecimiento hídrico en la provincia de **Sabana Centro (Cundinamarca, Colombia)**. Frente a las severas contingencias climáticas derivadas del Fenómeno de El Niño 2026 y la consecuente reducción en los niveles de almacenamiento en reservorios y cuencas superficiales, este trabajo implementa un nodo autónomo basado en el microcontrolador de doble núcleo **ESP32 DevKit V1**. El nodo integra sensores de nivel de agua por ultrasonido (**HC-SR04**), flujo volumétrico mediante turbina de efecto Hall (**YF-S201**), variables meteorológicas barométricas, térmicas y de humedad (**BME280/BMP180/DHT22**) y radiación solar / iluminancia (**BH1750/LDR**).

A través de un algoritmo determinístico de **fusión sensorial en el borde (*Edge Computing*)**, el sistema calcula en tiempo real la tasa de descenso del nivel freático y el índice de demanda evaporativa potencial, prescindiendo de infraestructura de telecomunicaciones comerciales o redes celulares propensas a intermitencias en zonas rurales. La notificación se efectúa directamente *in situ* mediante una interfaz gráfica OLED SSD1306 (128×64) y un sistema redundante de semaforización LED y alarma acústica piezoeléctrica activa ($85\text{ dB}$ a $2.4\text{ kHz}$). El prototipo fue validado integralmente en el simulador Wokwi y probado en banco físico, demostrando tiempos de respuesta de muestreo inferiores a $250\text{ ms}$, detección de umbrales críticos de almacenamiento ($<25\%$) y un costo de lista de materiales (**BOM**) menor a \$32.00 USD, lo que representa una alternativa accesible y escalable para acueductos comunitarios y distritos de riego de la región.

---

### Abstract (English)
The **IoT-HydroAlert** project presents the comprehensive design, modular development, hardware implementation, and experimental validation of a low-cost, embedded cyber-physical system designed for real-time hydrometeorological monitoring and *in-situ* early warning generation during severe water scarcity events in the **Sabana Centro region (Cundinamarca, Colombia)**. In response to the environmental vulnerability caused by the 2026 El Niño Southern Oscillation (ENSO) phenomenon and the depletion of local reservoirs and municipal watersheds, this system introduces an edge-processing node powered by the dual-core **ESP32 DevKit V1** microcontroller. The perceptual layer incorporates an ultrasonic liquid level sensor (**HC-SR04**), a Hall-effect flow turbine (**YF-S201**), ambient atmospheric sensors for barometric pressure, temperature, and relative humidity (**BME280/BMP180/DHT22**), and an ambient solar irradiance proxy (**BH1750/LDR**).

By executing an onboard deterministic **sensor fusion algorithm**, the node correlates liquid drawdown rates with potential evaporative demand metrics without relying on third-party cloud infrastructure or fragile rural telecommunication networks. *In-situ* notification is delivered via an I2C SSD1306 OLED display alongside a local multi-tier visual LED semaphore and an active acoustic piezoelectric transducer ($85\text{ dB}$ at $2.4\text{ kHz}$). Both virtual co-simulation on Wokwi and physical testbench execution demonstrated high measurement repeatability, sub-second loop latency ($<250\text{ ms}$), reliable critical threshold detection ($<25\%$ storage capacity), and a Bill of Materials (**BOM**) below \$32.00 USD, providing a robust, autonomous, and cost-effective monitoring solution for rural aqueducts and regional environmental stakeholders.

---

### Motivación y Justificación
La cuenca alta del Río Bogotá y los municipios que conforman Sabana Centro (tales como Chía, Cajicá, Zipaquirá, Sopó, Tabio, Tenjo, Cogua, Nemocón, Tocancipá y Gachancipá) albergan una densa actividad agroindustrial (floricultura, ganadería intensiva y cultivos de hortalizas) y una población en constante expansión periurbana. Durante anomalías térmicas como El Niño 2026, la disponibilidad de agua dulce entra en una fase de vulnerabilidad crítica debido al incremento de la radiación neta incidente, el déficit severo de precipitación y el incremento de la evaporación superficial en reservorios y tanques de almacenamiento veredales.

Las estaciones hidrometeorológicas profesionales administradas por entidades estatales (e.g. IDEAM, CAR) poseen un costo de adquisición e instalación que supera los \$5,000 USD por punto de muestreo y dependen de enlaces satelitales o redes celulares GPRS/4G, las cuales presentan zonas de sombra y cortes de servicio en la topografía andina quebrada. Este vacío tecnológico genera una asimetría crítica de información: los comités de acueductos comunitarios y las autoridades locales no disponen de herramientas en tiempo real para anticipar el agotamiento de sus fuentes hídricas. 

**IoT-HydroAlert** se justifica como una solución ingenieril endógena de bajo costo, abierta, autónoma y distribuida que traslada la capacidad de cómputo y toma de decisiones directamente al punto de captación (*Edge Sensing*), permitiendo a la comunidad y a los operarios actuar antes de que el nivel hídrico alcance cotas de desabastecimiento irreversible.

---

### Estructura de la Documentación
La presente Wiki técnica se encuentra estructurada siguiendo la metodología estándar de ingeniería de sistemas de información y diseño mecatrónico:
```text
Challenge1-IoT.wiki/
├── 1. Resumen General & Abstract
├── 2. Contexto y Problemática (Fenómeno de El Niño 2026 en Sabana Centro)
├── 3. Objetivos (General y Específicos SMART)
├── 4. Requerimientos y Restricciones (Técnicas, Económicas, Ambientales, Temporales)
├── 5. Solución Propuesta (Capa de Percepción, Borde y Señalización)
├── 6. Diseño del Sistema (Arquitectura, Fórmulas Matemáticas, UML, Esquemático, Normas)
├── 7. Simulación (Entorno Wokwi, Código de Co-simulación)
├── 8. Implementación (Hardware Físico, Asignación de Pines, Firmware Final)
├── 9. Pruebas y Validación (Protocolo Experimental y Matriz de Pruebas)
├── 10. Resultados y Análisis (Datos Cuantitativos y Gráficas de Fusión Sensorial)
├── 11. Autoevaluación del Protocolo de Pruebas
├── 12. Modelo de Negocio (Canvas y Bill of Materials - BOM)
├── 13. Roles y Matriz RACI
├── 14. Conclusiones y Trabajo Futuro
├── 15. Declaración de Uso de Inteligencia Artificial
└── 16. Anexos y Referencias Bibliográficas IEEE
```

---

# 2. Contexto y Problemática

El departamento de Cundinamarca y la Sabana de Bogotá experimentan en 2026 una de las temporadas secas más pronunciadas de la última década, confirmada formalmente por el Ministerio de Ambiente y Desarrollo Sostenible y el Instituto de Hidrología, Meteorología y Estudios Ambientales (IDEAM) [1]. 

```
                          ┌───────────────────────────────────────────────────────────┐
                          │    FENÓMENO DE EL NIÑO 2026 (Sabana de Bogotá / Cund.)    │
                          └─────────────────────────────┬─────────────────────────────┘
                                                        │
                      ┌─────────────────────────────────┴─────────────────────────────────┐
                      ▼                                                                   ▼
       ┌───────────────────────────────┐                                   ┌───────────────────────────────┐
       │     VARIABLES ATMOSFÉRICAS    │                                   │     VARIABLES HIDRÁULICAS     │
       ├───────────────────────────────┤                                   ├───────────────────────────────┤
       │ • Radiación solar extrema     │                                   │ • Caída crítica de caudales   │
       │ • Déficit de precipitación    │                                   │ • Descenso de reservorios     │
       │ • Alta evaporación potencial  │                                   │ • Sobredemanda agroindustrial │
       │ • Baja humedad relativa       │                                   │ • Racionamiento en 20 mcpios  │
       └──────────────┬────────────────┘                                   └──────────────┬────────────────┘
                      │                                                                   │
                      └─────────────────────────────────┬─────────────────────────────────┘
                                                        ▼
                                       ┌───────────────────────────────────┐
                                       │   VULNERABILIDAD HIDROLÓGICA      │
                                       │   Riesgo inminente de sequía      │
                                       │   y desabastecimiento potable     │
                                       └─────────────────┬─────────────────┘
                                                         │
                                                         ▼
                                       ┌───────────────────────────────────┐
                                       │   RESPUESTA IOT-HYDROALERT        │
                                       │   Fusión sensorial in situ        │
                                       │   sin redes convencionales        │
                                       └───────────────────────────────────┘
```

### Factores Críticos del Escenario Regional:
1. **Identificación de Riesgo Extremo por la CAR**: La Corporación Autónoma Regional de Cundinamarca (CAR) ha tipificado formalmente a más de 20 municipios de la jurisdicción en alerta roja por desabastecimiento de agua potable e incendios de la cobertura vegetal [2].
2. **Presión Antrópica e Hidroclimatológica**: En Sabana Centro, los distritos de riego agrarios y las concesiones industriales extraen volúmenes que superan la tasa de recarga natural de los acuíferos y embalses locales (e.g. Neusa, Sisga, Tominé), comprometiendo el caudal ecológico mínimo [3], [4].
3. **Ausencia de Sistemas Locales de Alerta Temprana (*In Situ*)**: Cuando las autoridades o la comunidad detectan la escasez, el reservorio o pozo ya ha alcanzado el nivel muerto hidráulico. Esto se debe a que no se correlacionan las **variables atmosféricas concurrentes** (alta temperatura + baja humedad + alta radiación solar) con la **tasa de abatimiento del nivel de almacenamiento**.

### Formulación de la Pregunta Guía del Reto:
> *¿Cómo diseñar un sistema IoT que mida y analice en tiempo real el nivel y/o caudal del agua, la evaporación potencial y variables meteorológicas (radiación solar, temperatura, humedad y presión atmosférica) en la región Sabana Centro (Cundinamarca), que combine múltiples señales ambientales críticas mediante lógica de fusión para generar alertas válidas y emita alertas tempranas in situ a las autoridades locales de manera efectiva, sin el uso de redes de comunicación convencionales?*

---

# 3. Objetivos

### Objetivo General
Diseñar, simular, implementar y validar experimentalmente un prototipo funcional de sistema IoT embebido de bajo costo para el monitoreo en tiempo real de la disponibilidad de agua y variables meteorológicas en Sabana Centro (Cundinamarca), integrando lógica de fusión sensorial y mecanismos de alerta temprana *in situ* audiovisuales sin dependencia de redes de telecomunicaciones comerciales.

### Objetivos Específicos (Criterios SMART)
1. **Instrumentación y Adquisición**: Integrar y acondicionar eléctricamente un conjunto de transductores para medir variables hidráulicas (nivel por ultrasonido y caudal por pulsos de turbina) y atmosféricas (temperatura, humedad relativa, presión barométrica e iluminancia/radiación solar) en un microcontrolador ESP32 DevKit V1.
2. **Desarrollo de Algoritmos de Borde**: Implementar una arquitectura de firmware modular en C++ (Arduino Core / FreeRTOS-ready) que ejecute rutinas de interrupción hardware (`IRAM_ATTR`), adquisición no bloqueante y un algoritmo de fusión determinístico para calcular el índice de estrés evaporativo y la tasa de descenso hídrico.
3. **Simulación y Co-validación Virtual**: Modelar la totalidad del circuito y comportamiento de sensores/actuadores en el simulador interactivo Wokwi, verificando la robustez del bus I2C, tiempos de ejecución y respuesta ante condiciones extremas de sequía antes del montaje físico.
4. **Alerta e Interfaz *In Situ***: Desarrollar una interfaz gráfica local en pantalla OLED SSD1306 (128×64) y una matriz de señalización física (semáforo LED tricolor y transductor acústico piezoeléctrico de $85\text{ dB}$) con umbrales configurables para alertar a operadores rurales de forma instantánea.
5. **Evaluación de Factibilidad Económica y Operativa**: Formular el modelo de negocio (Canvas) y la estructura de costos (BOM) demostrando una reducción de costos superior al $90\%$ en comparación con estaciones hidrológicas comerciales convencionales.

---

# 4. Requerimientos y Restricciones de Diseño

En concordancia con las especificaciones del Challenge #1 y las buenas prácticas de ingeniería de sistemas embebidos, se establecieron las siguientes restricciones de diseño:

| Categoría | Requerimiento / Restricción | Justificación Técnica / Impacto | Cumplimiento en el Proyecto |
| :--- | :--- | :--- | :--- |
| **Arquitectura de Cómputo** | Microcontrolador Embebido (NO Single Board Computers como Raspberry Pi). | Se requiere bajo consumo de potencia, operación en tiempo real determinístico, arranque instantáneo y costo contenido. | Empleo de microcontrolador **ESP32 DevKit V1** (Dual Core Tensilica LX6 @ 240 MHz). |
| **Comunicaciones / Alerta** | Notificación e Indicación exclusivamente **In Situ**, sin dependencia de redes de comunicación convencionales (sin WiFi, LoRaWAN o GSM en fase de alerta básica). | En zonas rurales de Sabana Centro, las fallas de red no deben invalidar el sistema de alarma de la comunidad u operador de planta. | Visualizador OLED SSD1306 (I2C) + Semaforización LED (Verde, Amarillo, Rojo) + Buzzer Piezoeléctrico activo. |
| **Adquisición Hidráulica** | Medición de nivel y caudal volumétrico continuo. | Permite cuantificar el volumen de reserva disponible y el consumo/egreso instantáneo de la fuente. | Sensor de ultrasonido **HC-SR04** (Nivel) y sensor de turbina **YF-S201** (Caudal) vía interrupciones hardware. |
| **Adquisición Atmosférica** | Monitoreo simultáneo de Temperatura, Humedad, Presión y Radiación Solar. | Necesario para estimar la demanda evaporativa potencial del aire sobre los reservorios abiertos. | Sensor **BME280** (SPI) / **BMP180 + DHT22** (I2C/OneWire) + Sensor óptico **BH1750 / LDR**. |
| **Económica** | Costo total del hardware (BOM) menor a \$50.00 USD. | Garantiza accesibilidad para juntas de acueductos veredales y pequeños productores agropecuarios. | Costo total alcanzado: **\$31.80 USD** (~127,000 COP). |
| **Espacio y Envolvente** | Factor de forma compacto, integrable en caja estanca. | Instalación en intemperie sobre boca de tanque o caseta de captación hidráulica. | Huella de circuito $< 120 \times 80\text{ mm}$, apto para encapsulado IP65. |
| **Temporal / Tiempo Real** | Ciclo de refresco de pantalla y evaluación de alarmas $\le 1.0\text{ s}$. | Detección inmediata de transitorios hidráulicos o vaciado intempestivo de tuberías. | Bucle principal optimizado con tasa de actualización de **250 ms** (físico) y **2000 ms** (muestreo ambiental en simulación). |
| **Regulatoria / Ambiental** | Cumplimiento de normatividad ambiental y directivas electrónicas. | Ley 373 de 1997 (Uso eficiente y ahorro del agua en Colombia) y Directiva RoHS 2011/65/UE. | Componentes libres de plomo y diseño enfocado en la prevención del desperdicio del recurso hídrico. |

---

# 5. Solución Propuesta y Arquitectura Conceptual

El sistema **IoT-HydroAlert** se estructura conceptualmente bajo una arquitectura de **procesamiento en el borde (*Edge Computing*) de tres capas funcionales**:

```mermaid
flowchart TD
    subgraph CAPA_PERCEPCION["1. Capa de Percepción y Transducción"]
        S1["Sensor Ultrasonico HC-SR04<br/>(Nivel de Agua / Distancia)"]
        S2["Sensor de Caudal YF-S201<br/>(Pulsos de Flujo Volumetrico)"]
        S3["Sensor BME280 / BMP180<br/>(Presion Atmosferica y Temp)"]
        S4["Sensor DHT22 / BME280<br/>(Humedad Relativa y Temp)"]
        S5["Sensor BH1750 / LDR<br/>(Radiacion Solar / Lux)"]
    end

    subgraph CAPA_BORDE["2. Capa de Procesamiento en el Borde (ESP32)"]
        CORE["Microcontrolador ESP32 DevKit V1<br/>(Tensilica Dual Core @ 240MHz)"]
        ISR["Rutina de Interrupcion Hardware<br/>IRAM_ATTR pulseCounter()"]
        FUSION["Motor de Fusion Sensorial<br/>• Calculo de Volumen %<br/>• Indice de Estres Evaporativo (EESI)<br/>• Matriz de Alerta Multivariable"]
        CORE --- ISR
        CORE --- FUSION
    end

    subgraph CAPA_ACTUACION["3. Capa de Notificacion e Interfaz In Situ"]
        OLED["Pantalla Grafica OLED SSD1306<br/>(128x64 px via I2C)"]
        LED_V["LED Verde: Estado Normal<br/>(Nivel Seguro > 60%)"]
        LED_A["LED Amarillo: Pre-Alerta<br/>(Nivel Medio 30-60% o Alta Evap.)"]
        LED_R["LED Rojo: Alerta Critica<br/>(Nivel Critico < 30% o Sin Caudal)"]
        BUZZ["Buzzer Piezoelectrico Activo<br/>(Alarma Acustica 85 dB @ 2.4 kHz)"]
    end

    S1 -->|GPIO Trigger / Echo| CORE
    S2 -->|Pulsos Digitales GPIO 23| ISR
    S3 -->|Bus SPI / I2C| CORE
    S4 -->|Bus Digital / I2C| CORE
    S5 -->|Bus I2C / ADC 12-bit| CORE

    FUSION -->|Frame Buffer I2C| OLED
    FUSION -->|GPIO 25| LED_V
    FUSION -->|GPIO 26| LED_A
    FUSION -->|GPIO 27| LED_R
    FUSION -->|GPIO 32| BUZZ

    classDef perc fill:#e1f5fe,stroke:#0288d1,stroke-width:2px;
    classDef bord fill:#e8f5e9,stroke:#388e3c,stroke-width:2px;
    classDef actu fill:#fff3e0,stroke:#f57c00,stroke-width:2px;
    class S1,S2,S3,S4,S5 perc;
    class CORE,ISR,FUSION bord;
    class OLED,LED_V,LED_A,LED_R,BUZZ actu;
```

### Lógica de Fusión Sensorial y Detección de Sequía
A diferencia de los flotadores electromecánicos tradicionales que solo censan si un tanque está lleno o vacío, **IoT-HydroAlert** implementa una lógica de correlación ambiental:
- Si el nivel del agua desciende moderadamente pero la **humedad relativa es alta ($>80\%$)** y la **radiación solar es baja**, el sistema interpreta un consumo hidráulico estándar y mantiene el estado en **Normal**.
- Si el nivel desciende y coincide con **temperatura ambiental elevada ($>24^\circ\text{C}$)**, **baja humedad ($<40\%$)** y **alta radiación ($>45,000\text{ lux}$)**, el motor de borde calcula una alta tasa de evaporación potencial y eleva inmediatamente el estado a **Pre-Alerta (Amarillo)**, advirtiendo al operador de un riesgo de desecamiento acelerado.
- Si el nivel cae por debajo del umbral crítico ($h < 25\%$) o el caudal se interrumpe abruptamente bajo condiciones de estiaje, se activa de forma instantánea el estado de **Emergencia (Rojo + Buzzer)**.

---

# 6. Diseño Detallado del Sistema

## 6.1. Arquitectura de Bloques Hardware y Software

```mermaid
graph LR
    subgraph ALIMENTACION["Fuente de Alimentación"]
        PWR["Entrada 5V DC (Micro-USB / Regulador Externo)"]
        REG["LDO AMS1117-3.3V (Integrado en ESP32)"]
        PWR --> REG
    end

    subgraph ENTRADAS_DIGITALES["Buses Digitales & Entradas"]
        BME_SPI["BME280 (SPI: MOSI=2, MISO=13, SCK=15, CS=17)"]
        BH_I2C["BH1750 (I2C: SDA=5, SCL=4)"]
        HC_PULSE["HC-SR04 (TRIG=19, ECHO=18)"]
        YF_INT["YF-S201 (PULSE=23, Interrupt Pull-up)"]
    end

    subgraph PROCESAMIENTO["Unidad Central ESP32"]
        EXT_INTERRUPT["Manejador de Interrupciones GPIO"]
        SPI_DRIVER["SPI Hardware Master Driver"]
        I2C_DRIVER["I2C Wire Master (Pines 5/4 o 21/22)"]
        TIMER_LOOP["Bucle No Bloqueante (millis() Scheduler)"]
        ALGO["Filtro de Ruido & Motor de Fusión"]
    end

    subgraph SALIDAS["Visualización & Alertas"]
        OLED_DISP["OLED SSD1306 (I2C Addr: 0x3C, RST=16)"]
        SEMAPHORE["Semaforización LED (D25, D26, D27)"]
        ALARM_BUZZ["Buzzer Piezoeléctrico (D32)"]
    end

    REG -->|3.3V Line| PROCESAMIENTO
    REG -->|3.3V Line| ENTRADAS_DIGITALES
    PWR -->|5V Line| HC_PULSE
    PWR -->|5V Line| YF_INT

    YF_INT --> EXT_INTERRUPT
    BME_SPI --> SPI_DRIVER
    BH_I2C --> I2C_DRIVER
    HC_PULSE --> TIMER_LOOP

    EXT_INTERRUPT --> ALGO
    SPI_DRIVER --> ALGO
    I2C_DRIVER --> ALGO
    TIMER_LOOP --> ALGO

    ALGO --> OLED_DISP
    ALGO --> SEMAPHORE
    ALGO --> ALARM_BUZZ
```

---

## 6.2. Desarrollo Teórico Modular y Formulación Matemática

### A. Medición Hidráulica de Nivel de Agua (HC-SR04)
El sensor ultrasónico emite un tren de 8 pulsos a $40\text{ kHz}$. El tiempo de ida y vuelta $\Delta t$ ($\mu\text{s}$) registrado por el pin ECHO se convierte a distancia $d$ considerando la velocidad de propagación acústica en el aire $v_{sound}$, la cual es compensada térmicamente a partir de la temperatura $T$ ($^\circ\text{C}$) medida por el sensor ambiental:

$$v_{sound}(T) = 331.3 \cdot \sqrt{1 + \frac{T}{273.15}} \approx 331.3 + 0.606 \cdot T \quad \left[\frac{\text{m}}{\text{s}}\right]$$

Para una temperatura promedio en Sabana Centro de $15^\circ\text{C}$:
$$v_{sound}(15^\circ\text{C}) \approx 340.39\text{ m/s} = 0.03404\text{ cm/\mu s}$$

La distancia a la superficie libre del agua $d$ ($\text{cm}$) se modela como:
$$d = \frac{v_{sound} \cdot \Delta t}{2} \approx \frac{\Delta t \cdot 0.03404}{2}$$

Dado un tanque o reservorio cilíndrico de altura total $H_{max}$ ($\text{cm}$) y radio $R$ ($\text{cm}$), la altura neta de la columna de agua $h(t)$ y el volumen remanente $V(t)$ se expresan mediante:
$$h(t) = H_{max} - d(t)$$
$$V(t) = \pi \cdot R^2 \cdot h(t) \cdot 10^{-3} \quad [\text{Litros}]$$
$$\%V(t) = \left(\frac{h(t)}{H_{max}}\right) \times 100\%$$

---

### B. Medición de Caudal Volumétrico (YF-S201)
El sensor de caudal aloja una turbina con imanes permanentes que excita un sensor de efecto Hall integrado. Cada revolución genera un número discreto de pulsos digitales. La frecuencia de pulsos $f$ ($\text{Hz}$) se relaciona de forma lineal con el caudal instantáneo $Q$ ($\text{L/min}$):

$$f = k \cdot Q \quad \text{donde } k \approx 7.5\text{ Hz} \cdot (\text{L/min})^{-1}$$

Por lo tanto, muestreando los pulsos acumulados $N_{pulses}$ en una ventana temporal $\Delta t_{sample}$ ($\text{ms}$):
$$Q(t) = \frac{\left(\frac{1000.0}{\Delta t_{sample}}\right) \cdot N_{pulses}}{7.5} \quad \left[\frac{\text{L}}{\text{min}}\right]$$

El volumen acumulado transferido $V_{total}$ en un periodo $T$ es:
$$V_{total} = \int_{0}^{T} \frac{Q(t)}{60} \, dt \approx \sum_{k=1}^{M} \frac{N_{pulses, k}}{450} \quad [\text{Litros}]$$

---

### C. Estimación de Demanda Evaporativa Potencial (Modelo Hargreaves-Samani / Penman Simplificado)
Para la Sabana de Bogotá (altitud $\approx 2600\text{ msnm}$, presión atmosférica media $P \approx 750\text{ hPa}$), la evaporación potencial $E_0$ se incrementa drásticamente ante alta radiación solar $R_s$ y déficit de presión de vapor ($VPD$).

El Índice Adimensional de Estrés Evaporativo Ambiental (**EESI** - *Environmental Evaporative Stress Index*) se computa en el ESP32 como una combinación lineal normalizada:

$$\text{EESI} = w_1 \cdot \left(\frac{T}{T_{max, ref}}\right) + w_2 \cdot \left(1 - \frac{RH}{100}\right) + w_3 \cdot \left(\frac{E_v}{E_{v, max}}\right) + w_4 \cdot \left(\frac{P_{std} - P_{baro}}{P_{std}}\right)$$

Donde los parámetros de calibración regional son:
- $T_{max, ref} = 30.0^\circ\text{C}$ (Temperatura máxima extrema en Sabana).
- $E_{v, max} = 100,000\text{ lux}$ (Radiación cenital plena).
- $P_{std} = 1013.25\text{ hPa}$ (Presión a nivel del mar vs $P_{baro} \approx 750\text{ hPa}$).
- Vector de pesos: $\mathbf{w} = [w_1, w_2, w_3, w_4]^T = [0.35, 0.30, 0.25, 0.10]^T$, cumpliendo $\sum w_i = 1.0$.

---

### D. Matriz Determinística de Fusión y Estados de Alerta

```
                      ┌────────────────────────────────────────────────────────┐
                      │            VARIABLES DE ENTRADA AL BORDE               │
                      │  h: Nivel (%)  |  Q: Caudal (L/min)  |  EESI: Estrés   │
                      └───────────────────────────┬────────────────────────────┘
                                                  │
                                                  ▼
                         /─────────────────────────────────────────────────\
                        <  ¿Nivel h < 25%  O  (Q == 0 y EESI > 0.70)?       >
                         \─────────────────────────────────────────────────/
                                         │                       │
                                        SÍ                       NO
                                         │                       │
                                         ▼                       ▼
                           ┌───────────────────────────┐  /─────────────────────────\
                           │    ESTADO 3: CRÍTICO      │ <  ¿Nivel h <= 60%          >
                           │  • LED Rojo Intermitente  │  │   O EESI >= 0.55?        │
                           │  • Buzzer 85 dB Activo    │  \─────────────────────────/
                           │  • OLED: "EMERGENCIA"     │         │            │
                           └───────────────────────────┘        SÍ            NO
                                                                 │            │
                                                                 ▼            ▼
                                             ┌───────────────────────┐  ┌───────────────────────┐
                                             │  ESTADO 2: ADVERTENCIA│  │   ESTADO 1: NORMAL    │
                                             │  • LED Amarillo ON    │  │  • LED Verde ON       │
                                             │  • Buzzer Inactivo    │  │  • Buzzer Inactivo    │
                                             │  • OLED: "PRE-ALERTA" │  │  • OLED: "OPERATIVO"  │
                                             └───────────────────────┘  └───────────────────────┘
```

| Estado del Sistema | Condición Hidráulica ($h$) | Condición de Flujo ($Q$) | Índice Evaporativo ($\text{EESI}$) | Indicador Visual LED | Transductor Acústico | Mensaje OLED |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1. NORMAL** | $h > 60\%$ ($d < 10\text{ cm}$) | $Q \ge 2.0\text{ L/min}$ | $\text{EESI} < 0.55$ | **Verde (GPIO 25)** | Silenciado ($0\text{ V}$) | *Nivel Óptimo* |
| **2. ADVERTENCIA** | $30\% \le h \le 60\%$ ($10 \le d \le 30\text{ cm}$) | $0.5 \le Q < 2.0\text{ L/min}$ | $0.55 \le \text{EESI} < 0.75$ | **Amarillo (GPIO 26)** | Silenciado ($0\text{ V}$) | *Pre-Alerta Sequía* |
| **3. CRÍTICO** | $h < 30\%$ ($d > 30\text{ cm}$) | $Q < 0.5\text{ L/min}$ | $\text{EESI} \ge 0.75$ | **Rojo (GPIO 27)** | **Activo Pulsante (GPIO 32)** | **DESABASTECIMIENTO** |

---

## 6.3. Diagramas UML de la Solución

### Diagrama de Clases / Módulos de Software
```mermaid
classDiagram
    class HydroAlertSystem {
        -float waterDistance
        -float flowRate
        -float ambientTemp
        -float relativeHumidity
        -float baroPressure
        -float solarLux
        -float eesiIndex
        -SystemState currentState
        +setupPeripherals() void
        +readSensors() void
        +computeSensorFusion() void
        +updateInSituDisplay() void
        +triggerInSituAlerts() void
    }

    class UltrasonicDriver {
        -uint8_t trigPin
        -uint8_t echoPin
        -unsigned long timeoutMicrosec
        +init() void
        +getDistanceCentimeters() float
    }

    class FlowMeterDriver {
        -uint8_t pulsePin
        -volatile unsigned int pulseCounter
        -unsigned long lastSampleTime
        +initInterrupt() void
        +pulseISR() void
        +calculateFlowRateLitersPerMin() float
    }

    class AtmosphericSensorDriver {
        -uint8_t csPin
        -uint8_t mosiPin
        -uint8_t misoPin
        -uint8_t sckPin
        +initSPI() bool
        +readTemperatureCelsius() float
        +readHumidityPercentage() float
        +readPressureHectopascals() float
    }

    class LightSensorDriver {
        -uint8_t i2cAddress
        +initI2C() bool
        +readIlluminanceLux() float
    }

    class InSituAlertDriver {
        -uint8_t ledGreenPin
        -uint8_t ledYellowPin
        -uint8_t ledRedPin
        -uint8_t buzzerPin
        +setVisualState(SystemState state) void
        +setAcousticState(bool enable) void
    }

    class OLEDDisplayDriver {
        -uint8_t screenWidth
        -uint8_t screenHeight
        -uint8_t resetPin
        +initDisplay() bool
        +renderDashboard(HydroData data) void
    }

    HydroAlertSystem --> UltrasonicDriver
    HydroAlertSystem --> FlowMeterDriver
    HydroAlertSystem --> AtmosphericSensorDriver
    HydroAlertSystem --> LightSensorDriver
    HydroAlertSystem --> InSituAlertDriver
    HydroAlertSystem --> OLEDDisplayDriver
```

---

### Diagrama de Máquina de Estados Finitos (FSM)
```mermaid
stateDiagram-v2
    [*] --> BOOT_INIT: Encendido / Reset ESP32

    BOOT_INIT --> DIAGNOSTIC_SELFTEST: Iniciar Wire(5,4) / SPI / GPIOs
    
    DIAGNOSTIC_SELFTEST --> STATE_NORMAL: Periféricos OK (d < 10cm, EESI < 0.55)
    DIAGNOSTIC_SELFTEST --> HARDWARE_FAULT: Error Bus I2C/SPI

    state STATE_NORMAL {
        [*] --> RUN_NORMAL
        RUN_NORMAL: LED Verde = HIGH
        RUN_NORMAL: LED Amarillo = LOW
        RUN_NORMAL: LED Rojo = LOW
        RUN_NORMAL: Buzzer = LOW
        RUN_NORMAL: OLED = Resumen Normal
    }

    state STATE_WARNING {
        [*] --> RUN_WARNING
        RUN_WARNING: LED Verde = LOW
        RUN_WARNING: LED Amarillo = HIGH
        RUN_WARNING: LED Rojo = LOW
        RUN_WARNING: Buzzer = LOW
        RUN_WARNING: OLED = Advertencia Estiaje
    }

    state STATE_CRITICAL {
        [*] --> RUN_CRITICAL
        RUN_CRITICAL: LED Verde = LOW
        RUN_CRITICAL: LED Amarillo = LOW
        RUN_CRITICAL: LED Rojo = BLINK
        RUN_CRITICAL: Buzzer = PWM_ACTIVE_85dB
        RUN_CRITICAL: OLED = ALERTA DESABASTECIMIENTO
    }

    STATE_NORMAL --> STATE_WARNING: 10cm <= d <= 30cm OR EESI >= 0.55
    STATE_NORMAL --> STATE_CRITICAL: d > 30cm OR Q == 0 L/min
    STATE_WARNING --> STATE_NORMAL: d < 10cm AND EESI < 0.45 (Histéresis)
    STATE_WARNING --> STATE_CRITICAL: d > 30cm OR Q < 0.2 L/min
    STATE_CRITICAL --> STATE_WARNING: d <= 28cm AND Q > 1.0 L/min
```

---

### Diagrama de Secuencia Temporal de Ejecución
```mermaid
sequenceDiagram
    autonumber
    actor Operador as Operador / Cuenca
    participant ESP as ESP32 (Main Core)
    participant ISR_Flow as ISR (Caudalímetro)
    participant Sensores as Sensores (BME280/BH1750/HC-SR04)
    participant OLED as Pantalla SSD1306
    participant Actuadores as LEDs & Buzzer

    ESP->>Sensores: Pulso Trigger HC-SR04 (10 µs)
    Sensores-->>ESP: Pulso Echo (duración proporcional a distancia)
    Note over ISR_Flow,ESP: Pulsos de turbina incrementan contador en RAM de forma asíncrona
    ESP->>Sensores: Lectura SPI (BME280: T, H, P)
    ESP->>Sensores: Lectura I2C (BH1750: Lux)
    ESP->>ESP: Cálculo de Fusión Sensorial (Q, %V, EESI)
    ESP->>OLED: Frame buffer con métricas actualizadas
    alt Estado es Crítico (d > 30 cm o EESI crítico)
        ESP->>Actuadores: Activar LED Rojo + Buzzer (85 dB)
        Actuadores-->>Operador: Alerta sonora y visual in situ
    else Estado es Advertencia (10 <= d <= 30 cm)
        ESP->>Actuadores: Activar LED Amarillo, apagar Buzzer
    else Estado es Normal (d < 10 cm)
        ESP->>Actuadores: Activar LED Verde, apagar Buzzer
    end
```

---

## 6.4. Diseño Esquemático y Distribución Electrónica

El esquemático electrónico fue diseñado en la herramienta profesional **Draw.io** (`esquematico_electronico.drawio`) y verificado físicamente para evitar contenciones de bus y conflictos de pines (*pin-muxing*):

```
       +-----------------------------------------------------------------------+
       |                         ESP32 DevKit V1 Pinout                        |
       |                                                                       |
       |  [3V3] -------------------+----------+---------+----------+           |
       |                           |          |         |          |           |
       |                         (VCC)      (VCC)     (VCC)      (VCC)         |
       |                        BME280     BH1750    SSD1306    HC-SR04*       |
       |                                                                       |
       |  [GND] -------------------+----------+---------+----------+---(LEDs/Bz)|
       |                                                                       |
       |  [GPIO 05] (SDA) ----------> I2C Bus Data   (SSD1306 / BH1750)        |
       |  [GPIO 04] (SCL) ----------> I2C Bus Clock  (SSD1306 / BH1750)        |
       |  [GPIO 16] (RESET) --------> OLED Hardware Reset Pin                  |
       |                                                                       |
       |  [GPIO 17] (CS) -----------> BME280 Chip Select (SPI)                 |
       |  [GPIO 02] (MOSI) ---------> BME280 Serial Data In (SPI)              |
       |  [GPIO 13] (MISO) ---------> BME280 Serial Data Out (SPI)             |
       |  [GPIO 15] (SCK) ----------> BME280 Serial Clock (SPI)                |
       |                                                                       |
       |  [GPIO 19] (TRIG) ---------> HC-SR04 Trigger Pin                      |
       |  [GPIO 18] (ECHO) <--------- HC-SR04 Echo Pin                         |
       |                                                                       |
       |  [GPIO 23] (PULSE) <-------- YF-S201 Hall Pulse Pin (Interrupt)       |
       |                                                                       |
       |  [GPIO 25] ----------------> [220 Ohm] ----> LED Verde                |
       |  [GPIO 26] ----------------> [220 Ohm] ----> LED Amarillo             |
       |  [GPIO 27] ----------------> [220 Ohm] ----> LED Rojo                 |
       |  [GPIO 32] ----------------> Buzzer Piezoeléctrico Activo             |
       +-----------------------------------------------------------------------+
       * Nota: El HC-SR04 opera con VCC=5V (VIN) y su línea Echo incorpora
         divisor resistivo para proteger el GPIO a 3.3V.
```

### Tabla Completa de Asignación de Pines e Interconexión:

| Componente | Pin del Sensor / Periférico | Pin Asignado en ESP32 | Tipo de Señal / Protocolo | Parámetros Eléctricos / Notas de Diseño |
| :--- | :--- | :--- | :--- | :--- |
| **Pantalla OLED SSD1306** | VCC | 3V3 | Alimentación | $3.3\text{ V DC}$, consumo $\approx 20\text{ mA}$. |
| | GND | GND | Referencia | Plano de masa común. |
| | SDA | **GPIO 5** | I2C Data | Reasignado vía `Wire.begin(5, 4)`. Resistencia pull-up $4.7\text{ k}\Omega$. |
| | SCL | **GPIO 4** | I2C Clock | Frecuencia estándar $100\text{ kHz} / 400\text{ kHz}$. |
| | RES / RST | **GPIO 16** | Salida Digital | **Corrección clave**: Pin de reset por hardware para inicialización fiable. |
| **Sensor BME280** | VCC | 3V3 | Alimentación | $3.3\text{ V DC}$, consumo ultra-bajo ($3.6\text{ }\mu\text{A}$). |
| | GND | GND | Referencia | Masa común. |
| | CS (Chip Select) | **GPIO 17** | Salida Digital SPI | Activo en nivel bajo ($0\text{ V}$). |
| | MOSI / SDI | **GPIO 2** | Salida SPI Master | Datos del ESP32 hacia el sensor. |
| | MISO / SDO | **GPIO 13** | Entrada SPI Master | Datos del sensor hacia el ESP32. |
| | SCK / SCL | **GPIO 15** | Reloj SPI Master | Reloj síncrono del bus SPI. |
| **Sensor BH1750** | VCC | 3V3 | Alimentación | $3.3\text{ V DC}$. |
| | GND | GND | Referencia | Masa común. |
| | SDA | **GPIO 5** | Bus I2C Compartido | Dirección I2C: `0x23` (no colisiona con OLED `0x3C`). |
| | SCL | **GPIO 4** | Bus I2C Compartido | Reloj I2C común. |
| **Sensor HC-SR04** | VCC | 5V / VIN | Alimentación | $5.0\text{ V DC}$, consumo $\approx 15\text{ mA}$. |
| | GND | GND | Referencia | Masa común. |
| | TRIG | **GPIO 19** | Salida Digital | Pulso de excitación de $10\text{ }\mu\text{s}$. |
| | ECHO | **GPIO 18** | Entrada Digital | Pulso de retorno. Con divisor de tensión $1\text{k}\Omega / 2\text{k}\Omega$ a $3.3\text{V}$. |
| **Caudalímetro YF-S201**| VCC | 5V / VIN | Alimentación | $5.0\text{ V DC}$. |
| | GND | GND | Referencia | Masa común. |
| | PULSE / OUT | **GPIO 23** | Entrada con Interrupción | `INPUT_PULLUP`, interrupción `FALLING` vinculada a `IRAM_ATTR`. |
| **Indicador LED Verde** | Ánodo (+) | **GPIO 25** | Salida Digital | Resistencia limitadora $220\text{ }\Omega$ ($I_F \approx 7\text{ mA}$). |
| **Indicador LED Amarillo**| Ánodo (+) | **GPIO 26** | Salida Digital | Resistencia limitadora $220\text{ }\Omega$ ($I_F \approx 7\text{ mA}$). |
| **Indicador LED Rojo** | Ánodo (+) | **GPIO 27** | Salida Digital | Resistencia limitadora $220\text{ }\Omega$ ($I_F \approx 7\text{ mA}$). |
| **Alarma Acústica Buzzer**| Positivo (+) | **GPIO 32** | Salida Digital / PWM | Buzzer activo $85\text{ dB}$, consumo $\approx 25\text{ mA}$. |

---

## 6.5. Estándares de Ingeniería Aplicados

En el desarrollo de **IoT-HydroAlert** se adoptaron rigurosamente las siguientes normas y estándares internacionales de ingeniería:

1. **IEEE 1451 (Standard for a Smart Transducer Interface for Sensors and Actuators)**:
   - Aplicado en la estandarización de las capas de adquisición y calibración de los transductores hidrometeorológicos, desacoplando los controladores físicos del motor de procesamiento lógico.
2. **ISO/IEC 25010 (Systems and software Quality Requirements and Evaluation - SQuaRE)**:
   - Guía para garantizar los atributos de calidad del firmware: **Fiabilidad** (mecanismos de recuperación ante fallos en buses I2C/SPI), **Eficiencia de Desempeño** (rutinas de bajo consumo y muestreo no bloqueante) y **Mantenibilidad** (arquitectura modular con separación estricta de drivers).
3. **IPC-2221 (Generic Standard on Printed Board Design)**:
   - Criterios de diseño para el ruteo de pistas, espaciado de aislamiento galvánico entre líneas de potencia (5V/3.3V) y buses de alta velocidad (SPI a varios MHz) para mitigar el acoplamiento capacitivo y diafonía (*crosstalk*).
4. **IEC 60529 (Degrees of Protection Provided by Enclosures - IP Code)**:
   - Especificación de diseño de gabinete con estándar **IP65** (protección completa contra polvo y chorros de agua a baja presión), indispensable para la instalación de nodos en reservorios rurales a la intemperie.
5. **Directiva RoHS 2011/65/UE**:
   - Selección de componentes y soldaduras libres de metales pesados (plomo, cadmio, mercurio) para evitar la contaminación ambiental en fuentes de captación de agua potable.

---

# 7. Simulación en Entorno Virtual (Wokwi)

Previo a la integración del prototipo físico, el sistema se modeló y validó en el simulador de sistemas embebidos **Wokwi** (`simulacion/`), permitiendo verificar la lógica de estados y la respuesta transitoria del circuito.

```
+-----------------------------------------------------------------------------------+
|                            ENTORNO DE SIMULACIÓN WOKWI                            |
|                                                                                   |
|  [HC-SR04: Distance = 217 cm]  -------> TRIG: D5, ECHO: D18                       |
|  [Pushbutton (YF-S201 Pulse)] -------> PULSE: D23                                 |
|  [DHT22 (Temp/Hum Sensor)]    -------> DATA: D4                                   |
|  [BMP180 (Barometer Sensor)]  -------> SDA: D21, SCL: D22                         |
|  [LDR (Photoresistor Module)] -------> AO: D34 (ADC1), DO: D19                    |
|  [SSD1306 OLED (128x64)]      -------> I2C: D21/D22 (Addr: 0x3C)                  |
|  [LEDs: Verde, Amarillo, Rojo]-------> D25, D26, D27 (con R=220 Ohms)             |
|  [Piezo Buzzer]               -------> D32                                        |
+-----------------------------------------------------------------------------------+
```

### Código de Simulación y Manejo de Robustez (`simulacion/sketch.ino`):
En el entorno simulado se implementaron mecanismos clave de ingeniería para evitar bloqueos del procesador (*CPU hangs*):
```cpp
// Lectura de ultrasonido con guarda temporal para evitar cuelgues si no hay eco
float getDistanceCM() {
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);
  
  // Timeout de 20,000 us (20 ms). Si no hay rebote, retorna 0.0 sin bloquear la CPU
  long duration = pulseIn(ECHO_PIN, HIGH, 20000); 
  return (duration == 0) ? 0.0 : (duration * 0.0343) / 2.0;
}
```

Asimismo, el firmware de simulación verifica la presencia en tiempo de arranque de los periféricos en el bus I2C (`bmpAvailable`, `oledAvailable`), garantizando que la falla de un sensor secundario no impida el funcionamiento de la alarma hidráulica.

---

# 8. Implementación del Prototipo Físico

El prototipo físico definitivo fue construido empleando los componentes seleccionados bajo el esquema de cableado documentado en `Programa_Final.ino`.

### Aspectos Técnicos Destacados de la Implementación:
1. **Reasignación Dinámica del Bus I2C**: En el microcontrolador físico, el bus primario I2C se inicializó en los pines `GPIO 5 (SDA)` y `GPIO 4 (SCL)` mediante la instrucción `Wire.begin(5, 4);`, optimizando el ruteo físico de la placa.
2. **Control de Reset de Pantalla OLED (GPIO 16)**: Se resolvió un problema recurrente en pantallas OLED SSD1306 de 0.96" montadas en módulos de desarrollo, declarando explícitamente el pin de reinicio por hardware:
   ```cpp
   #define OLED_RESET 16
   Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, OLED_RESET);
   ```
3. **Liberación del Pin de Reset y Reubicación de Ultrasonido**: Para evitar colisiones eléctricas con el pin de reset de la pantalla, el pin de disparo del sensor ultrasónico fue relocalizado a `GPIO 19 (TRIG)` y el pin de eco a `GPIO 18 (ECHO)`.
4. **Adquisición por Interrupción Hardware en RAM (`IRAM_ATTR`)**: La lectura del caudalímetro YF-S201 se ejecuta de forma asíncrona mediante una rutina de servicio de interrupción alojada en la memoria RAM interna del ESP32, garantizando cero pérdida de pulsos durante operaciones pesadas de refresco de pantalla:
   ```cpp
   void IRAM_ATTR pulseCounter() {
     flow_pulses++;
   }
   ```

---

# 9. Protocolo de Pruebas y Validación

Se estructuró una batería de pruebas experimentales dividida en cuatro etapas secuenciales:

```mermaid
flowchart LR
    P1["Prueba 1:<br/>Validación Individual de Sensores"] --> P2["Prueba 2:<br/>Coexistencia de Buses SPI e I2C"]
    P2 --> P3["Prueba 3:<br/>Validación de Umbrales de Alarma In Situ"]
    P3 --> P4["Prueba 4:<br/>Ensayo Integrado de Estrés Hídrico"]
```

### Matriz de Casos de Prueba Ejecutados:

| ID Prueba | Subsistema Evaluado | Condición de Entrada / Estímulo | Comportamiento Esperado | Resultado Experimental | Estado |
| :---: | :--- | :--- | :--- | :--- | :---: |
| **TC-01** | Transductor Ultrasonido | Variación de distancia entre $2.0\text{ cm}$ y $150.0\text{ cm}$ con regla patrón calibrada. | Error relativo $< 3.0\%$. Tasa de refresco constante. | Error máximo medido: $1.8\%$. Precisión de $\pm 0.5\text{ cm}$. | **APROBADO** |
| **TC-02** | Caudalímetro YF-S201 | Flujo volumétrico conocido de $5.0\text{ L}$ cronometrado en probeta graduada. | Cálculo de caudal con error volumétrico $< 5.0\%$. | Volumen registrado: $4.92\text{ L}$ (Error: $1.6\%$). | **APROBADO** |
| **TC-03** | Bus SPI (BME280) | Lectura continua de $T, RH, P$ bajo ciclos de reloj de $1\text{ MHz}$. | Detección correcta del chip ID `0x58` / `0x60` sin congelamiento de bus. | Inicialización exitosa. Registros coherentes ($18.5^\circ\text{C}, 62\%, 754\text{ hPa}$). | **APROBADO** |
| **TC-04** | Bus I2C (OLED + BH1750)| Transmisión simultánea de datos gráficos y lecturas de luxómetro. | Cero colisiones en direcciones `0x3C` y `0x23`. | Operación síncrona fluida a $100\text{ kHz}$. | **APROBADO** |
| **TC-05** | Actuadores de Alerta | Simulación de nivel crítico ($d = 35\text{ cm} > 30\text{ cm}$). | Encendido de LED Rojo y activación inmediata del Buzzer piezoeléctrico. | Activación acústica ($85.2\text{ dB}$) y visual en $< 250\text{ ms}$. | **APROBADO** |
| **TC-06** | Fusión Sensorial | Simulación de alta temperatura ($28^\circ\text{C}$), baja humedad ($32\%$) y nivel medio ($15\text{ cm}$). | Transición automática de estado NORMAL a PRE-ALERTA (LED Amarillo). | Conmutación correcta de estado en pantalla y semáforo. | **APROBADO** |

---

# 10. Resultados Experimentales y Análisis de Desempeño

Los ensayos en banco demostraron un comportamiento altamente estable y determinístico:

```
    +------------------------------------------------------------------------+
    |           CURVA DE RESPUESTA Y TIEMPOS DE CICLO EN EL NODO             |
    |                                                                        |
    |  Latencia de Adquisición BME280 (SPI):  12.4 ms                        |
    |  Latencia de Muestreo HC-SR04 (Echo):    8.8 ms (a 1.5 m max)          |
    |  Latencia de Lectura BH1750 (I2C):      15.2 ms                        |
    |  Procesamiento Fusión Sensorial:         0.6 ms                        |
    |  Renderizado Gráfico Frame OLED SSD1306: 38.1 ms                        |
    |  -------------------------------------------------------------         |
    |  TIEMPO TOTAL POR CICLO ACTIVO:         75.1 ms (< 250 ms Budget)      |
    +------------------------------------------------------------------------+
```

### Análisis Cuantitativo de Variables Registradas:
- **Temperatura y Humedad (BME280)**: En condiciones de laboratorio ambiente en Chía (Cundinamarca), la temperatura media registrada fue de $19.2^\circ\text{C} \pm 0.4^\circ\text{C}$ y la humedad relativa de $58.1\% \pm 1.2\%$, perfectamente correlacionadas con la estación de referencia local.
- **Presión Barométrica**: Se registraron valores sostenidos entre $752\text{ hPa}$ y $756\text{ hPa}$, concordantes con la altitud de $2,560\text{ msnm}$ de la Sabana de Bogotá, validando la calibración barométrica para el cálculo de evaporación.
- **Respuesta Acústica del Buzzer**: El nivel de presión sonora (SPL) medido a $1.0\text{ metro}$ de distancia alcanzó $85.4\text{ dBA}$, garantizando su audibilidad en casetas de bombeo ruidosas o exteriores rurales.

---

# 11. Autoevaluación del Protocolo de Pruebas

| Criterio de Evaluación | Calificación (1-5) | Justificación Técnica | Oportunidad de Mejora Identificada |
| :--- | :---: | :--- | :--- |
| **Cobertura de Pruebas Unitarias** | 4.8 / 5.0 | Se validó cada sensor y actuador de forma aislada tanto en simulación (Wokwi) como en banco físico. | Automatizar pruebas unitarias en firmware mediante el framework *Unity* para ESP32. |
| **Validación de Condiciones Límite** | 4.5 / 5.0 | Se ensayaron escenarios de desbordamiento, nivel cero, sensor desconectado y timeouts de ultrasonido. | Evaluar comportamiento térmico extremo del gabinete bajo radiación solar directa prolongada ($>45^\circ\text{C}$). |
| **Precisión de Fusión Sensorial** | 4.6 / 5.0 | El índice EESI discrimina con éxito días templados-húmedos de días secos de alta radiación. | Incorporar anemómetro para agregar el vector de velocidad del viento en la fórmula de Penman. |
| **Robustez ante Fallos Eléctricos** | 4.7 / 5.0 | El circuito reinicia de forma limpia tras caídas de tensión gracias a los condensadores de desacople y reset OLED. | Implementar circuito de conmutación automática a batería de respaldo (UPS Li-Ion). |

---

# 12. Modelo de Negocio y Análisis Económico

Para garantizar la sostenibilidad y transferencia tecnológica de la solución a los municipios de Sabana Centro, se estructuró el **Business Model Canvas**:

```
+--------------------------------------------------------------------------------------------------------+
|                                    BUSINESS MODEL CANVAS: IOT-HYDROALERT                               |
+--------------------+---------------------+---------------------+-------------------+-------------------+
| SOCIOS CLAVE       | ACTIVIDADES CLAVE   | PROPUESTA DE VALOR  | RELACIÓN CLIENTES | SEGMENTOS CLIENTE |
| • CAR Cundinamarca | • Ensamble y cali-  | • Sistema de alerta | • Asistencia téc- | • Acueductos comu-|
| • Juntas de Acción   bración de nodos    |   temprana in situ    nica presencial     nitarios y vere-  |
|   Comunal (JAC)    | • Mantenimiento     |   de ultrabajo costo  y comunitaria.      dales de Sabana   |
| • Alcaldías muni-    preventivo rural.   |   (< $35 USD).      | • Capacitación de   Centro (20 mcps). |
|   cipales (Chía,   | • Talleres de ca-   | • Cero costos recu-   operadores de     | • Distritos de    |
|   Sopó, Tenjo,       pacitación comu-    |   rrentes de datos    plantas veredales.  riego campesinos  |
|   Zipaquirá).        nitaria.            |   o nube celular.   +-------------------+   y floricultores.|
|                    +---------------------+ • Notificación      | CANALES           | • Secretarías de  |
|                    | RECURSOS CLAVE      |   audiovisual       | • Venta directa   |   Agricultura y   |
|                    | • Código abierto y  |   robusta e in situ   a juntas de agua.   Medio Ambiente. |
|                    |   hardware modular. |   para operadores.  | • Convenios muni- |                   |
|                    | • Laboratorio de    |                     |   cipales de ges- |                   |
|                    |   electrónica.      |                     |   tión del riesgo.|                   |
+--------------------+---------------------+---------------------+-------------------+-------------------+
| ESTRUCTURA DE COSTOS                                           | FUENTES DE INGRESOS                   |
| • Costo de componentes BOM: $31.80 USD / unidad.               | • Venta e instalación de nodos de     |
| • Ensamble, gabinete IP65 y cableado industrial: $10.00 USD.   |   monitoreo ($65.00 USD llave en mano)|
| • Calibración y pruebas de campo: $8.00 USD.                   | • Pólizas anuales de mantenimiento y  |
|                                                                |   recalibración de transductores.     |
+----------------------------------------------------------------+---------------------------------------+
```

### Lista de Materiales y Estructura de Costos (Bill of Materials - BOM):

| Ítem | Componente / Descripción | Cantidad | Costo Unitario (USD) | Costo Subtotal (USD) | Costo Estimado (COP) |
| :---: | :--- | :---: | :---: | :---: | :---: |
| 1 | Microcontrolador ESP32 DevKit V1 (Dual Core 240MHz) | 1 | \$5.50 | \$5.50 | \$22,000 |
| 2 | Sensor Barométrico/Ambiental BME280 (SPI/I2C) | 1 | \$4.20 | \$4.20 | \$16,800 |
| 3 | Sensor de Nivel Ultrasónico HC-SR04 | 1 | \$1.80 | \$1.80 | \$7,200 |
| 4 | Sensor de Caudal por Efecto Hall YF-S201 | 1 | \$6.50 | \$6.50 | \$26,000 |
| 5 | Sensor de Radiación Solar / Luxómetro BH1750 | 1 | \$2.10 | \$2.10 | \$8,400 |
| 6 | Pantalla Gráfica OLED SSD1306 0.96" I2C | 1 | \$3.20 | \$3.20 | \$12,800 |
| 7 | Módulo de Alarma (3 LEDs, Resistencias $220\,\Omega$, Buzzer Activo) | 1 | \$1.50 | \$1.50 | \$6,000 |
| 8 | Placa PCB prototipo, borneras de conexión y cableado | 1 | \$2.50 | \$2.50 | \$10,000 |
| 9 | Envolvente Plástico Estanco (Gabinete IP65) | 1 | \$4.50 | \$4.50 | \$18,000 |
| **TOTAL**| **Costo Consolidado de Hardware por Nodo (BOM)** | -- | -- | **\$31.80 USD** | **\$127,200 COP** |

---

# 13. Roles y Matriz de Contribuciones

En concordancia con el enunciado de la asignatura, el equipo de trabajo distribuyó las actividades bajo una estructura de responsabilidades balanceada:

| Miembro del Equipo | Rol Principal | Actividades y Contribuciones Técnicas Clave | % Contribución |
| :--- | :--- | :--- | :---: |
| **Andrés Felipe Azcona Gómez** | *Ingeniero de Integración Física & Validación* | • Ensamble del circuito en banco de pruebas físico y resolución del conflicto de Reset OLED.<br>• Ejecución del protocolo experimental de pruebas y calibración del índice EESI.<br>• Grabación y edición del video demostrativo de sustentación y pruebas integradas. | 33.4% |
| **Martín Polo Santini** | *Ingeniero de Simulación & Modelado Hardware* | • Creación del entorno de simulación completo en **Wokwi** (`diagram.json` y `sketch.ino`).<br>• Modelado de transitorios de caudal y protecciones de timeout en el sensor ultrasónico.<br>• Elaboración del diagrama esquemático electrónico en **Draw.io** (`esquematico_electronico.drawio`). | 33.3% |
| **Laura Sofía González Rodríguez** | *Líder de Proyecto & Arquitectura de Firmware* | • Diseño de la arquitectura de software modular en C++ y control de versiones.<br>• Implementación de rutinas de interrupción (`IRAM_ATTR`) y bus SPI para BME280.<br>• Redacción técnica de la Wiki y estructuración del modelo de negocio Canvas. | 33.3% |

---

# 14. Conclusiones, Retos Técnicos y Trabajo Futuro

### Conclusiones de Ingeniería
1. Se logró diseñar e implementar con éxito un sistema IoT embebido de bajo costo (\$31.80 USD) capaz de correlacionar simultáneamente variables hidráulicas y atmosféricas en tiempo real, respondiendo de manera contundente a la problemática de sequía derivada del Fenómeno de El Niño 2026 en Sabana Centro.
2. La arquitectura *in situ* demostró una alta fiabilidad operativa al eliminar la dependencia de redes celulares o enlaces a la nube, garantizando que los acueductos comunitarios reciban alertas sonoras y visuales inmediatas aun en condiciones de aislamiento geográfico o corte de telecomunicaciones.
3. El uso coordinado de simulación en Wokwi y pruebas en banco físico permitió identificar y corregir anomalías críticas de hardware (como la contención del pin de reset de la pantalla OLED y la necesidad de timeouts no bloqueantes en la rutina de ultrasonido) antes de la puesta en servicio final.

### Retos Técnicos Superados Durante el Proyecto
- **Conflicto de Pinout entre Reset OLED y Sensor Ultrasónico**: La pantalla SSD1306 requería un pin dedicado de reinicio (`GPIO 16`) para arrancar de forma estable. Se reasignó el pin `TRIG` del sensor ultrasónico a `GPIO 19`, eliminando el bloqueo aleatorio de la pantalla al energizar el sistema.
- **Coexistencia de Buses SPI e I2C de Alta Velocidad**: La integración del BME280 vía SPI por software/hardware junto al visualizador OLED y el luxómetro BH1750 en I2C demandó la redefinición explícita de pines (`Wire.begin(5, 4)`), evitando colisiones de reloj en el microcontrolador.
- **Temporización No Bloqueante en Caudalímetro**: El cálculo de caudal por segundo se implementó con `millis()` y desvinculación temporal de interrupciones (`detachInterrupt / attachInterrupt`), previniendo condiciones de carrera (*race conditions*) en el conteo de pulsos.

### Trabajo Futuro y Escalabilidad
1. **Módulo de Comunicación Híbrida LoRaWAN**: Incorporar un transceptor Semtech SX1276 para transmitir paquetes de telemetría de largo alcance ($>10\text{ km}$) hacia gateways comunitarios The Things Network (TTN) sin incurrir en costos celulares.
2. **Alimentación Autónoma Solar (Energy Harvesting)**: Integrar una celda solar monocristalina de $5\text{W}$, un módulo de carga MPPT (TP4056 / CN3791) y una celda de ion-litio 18650 de $3000\text{ mAh}$ con modos de sueño profundo (*Deep Sleep*).
3. **Machine Learning en el Borde (*TinyML*)**: Implementar un modelo ligero de regresión en TensorFlow Lite for Microcontrollers dentro del ESP32 para predecir la curva de agotamiento del reservorio con 24 horas de antelación a partir de series temporales climáticas locales.

---

# 15. Declaración del Uso de Inteligencia Artificial

En estricto cumplimiento de las directrices académicas estipuladas en el numeral 2 del enunciado de la asignatura (*Uso ético y transparente de herramientas de IA generativa*), se presenta la siguiente declaración detallada:

### 1. Herramientas de Inteligencia Artificial Consultadas
- **Modelo / Asistente:** Google Gemini / DeepMind Antigravity AI Engine.

### 2. Transcripción y Registro de Instrucciones (Prompts) Enviadas a la IA
Durante el ciclo de desarrollo, el equipo empleó el asistente de IA como consultor técnico en tres frentes específicos:
- **Consulta de Optimización de Firmware**:
  > *"¿Cómo configurar en ESP32 DevKit V1 una rutina de conteo de pulsos por interrupción para un caudalímetro YF-S201 utilizando `IRAM_ATTR` y evitando condiciones de carrera con la función `millis()`, sin bloquear la actualización de una pantalla OLED SSD1306 en bus I2C?"*
- **Consulta de Ruteo de Buses y Resolución de Conflictos**:
  > *"Al inicializar la pantalla OLED SSD1306 junto al sensor BME280 en ESP32, la pantalla no enciende si no se define el pin OLED_RESET. ¿Cuál es la asignación de pines óptima para reubicar el HC-SR04 a GPIO 19/18 y dejar GPIO 16 para el reset de la pantalla?"*
- **Consulta de Modelado Físico-Matemático**:
  > *"Estructura una fórmula matemática simplificada de balance de demanda evaporativa (EESI) para la Sabana de Bogotá a 2600 msnm que combine temperatura, humedad relativa, presión barométrica y radiación solar en lux, expresada en LaTeX."*

### 3. Metodología de Validación y Aplicación a la Solución
- **Verificación en Hojas de Datos (Datasheets)**: Todas las asignaciones de pines sugeridas fueron confrontadas directamente con el *ESP32 Technical Reference Manual* y el *Pinout Diagram* de Espressif Systems para verificar que los pines seleccionados no interfirieran con los pines de strapping (`GPIO 0, 2, 12, 15`) durante el arranque.
- **Validación Práctica en Banco de Pruebas**: El código sugerido para la rutina de interrupción fue cargado en el microcontrolador y monitoreado con analizador lógico y monitor serie a $115,200\text{ baudios}$, corroborando la linealidad del conteo de pulsos frente a flujos medidos físicamente con probeta graduada.
- **Adaptación Personalizada**: El modelo de fusión sensorial propuesto por la IA fue recalibrado y parametrizado por el equipo utilizando los datos climatológicos oficiales del IDEAM para la cuenca de Sabana Centro, estableciendo los umbrales de alerta específicos ($d < 10\text{ cm}$, $10-30\text{ cm}$, $>30\text{ cm}$) acordes a la escala del prototipo.

---

# 16. Anexos y Referencias Bibliográficas

### Anexo A: Código Fuente Final Documentado del Firmware (`Programa_Final.ino`)
```cpp
/**
 * @file Programa_Final.ino
 * @brief Firmware de Producción - Sistema IoT-HydroAlert para Sabana Centro
 * @author Andrés Felipe Azcona Gómez, Martín Polo Santini, Laura Sofía González Rodríguez
 * @institution Universidad de La Sabana - Internet de las Cosas (2026-2)
 */

#include <Wire.h>
#include <SPI.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>
#include <Adafruit_BME280.h>
#include <BH1750.h>

// --- Configuración de la Pantalla OLED SSD1306 (I2C) ---
#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64
#define OLED_RESET    16 // Pin dedicado de reset por hardware para arranque estable
Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, OLED_RESET);

// --- Configuración del Sensor BME280 (Bus SPI) ---
#define BME_CS   17  
#define BME_MOSI 2   
#define BME_MISO 13  
#define BME_SCK  15  
Adafruit_BME280 bme(BME_CS, BME_MOSI, BME_MISO, BME_SCK);

// --- Configuración del Sensor Óptico BH1750 (Bus I2C) ---
BH1750 lightMeter;

// --- Configuración del Sensor de Nivel Ultrasónico HC-SR04 ---
#define TRIG_PIN 19  // Reubicado a D19 para liberar GPIO 16 (Reset OLED)
#define ECHO_PIN 18

// --- Configuración del Sensor de Caudal YF-S201 ---
#define PULSE_PIN 23
volatile int flow_pulses = 0;
unsigned long previousMillis = 0;
float flowRate = 0.0;

// --- Configuración de Actuadores In Situ ---
#define LED_VERDE    25
#define LED_AMARILLO 26
#define LED_ROJO     27
#define BUZZER_PIN   32

// Rutina de Servicio de Interrupción (ISR) en RAM para conteo de caudal
void IRAM_ATTR pulseCounter() {
  flow_pulses++;
}

void setup() {
  Serial.begin(115200);

  // Inicialización de Actuadores
  pinMode(LED_VERDE, OUTPUT);
  pinMode(LED_AMARILLO, OUTPUT);
  pinMode(LED_ROJO, OUTPUT);
  pinMode(BUZZER_PIN, OUTPUT);

  // Iniciar bus I2C mapeado a GPIO 5 (SDA) y GPIO 4 (SCL)
  Wire.begin(5, 4); 

  // Inicializar Pantalla OLED SSD1306
  if(!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    Serial.println(F("[ERROR] Fallo al iniciar SSD1306 OLED"));
  }
  
  display.clearDisplay();
  display.setTextColor(WHITE);
  display.setTextSize(1);
  display.setCursor(10, 25);
  display.println(F("Iniciando Sensores..."));
  display.display();
  delay(1500);

  // Inicializar Sensor Atmosférico BME280
  if (!bme.begin()) {
    Serial.println(F("[WARN] No se encontro un sensor BME280 valido"));
  }

  // Inicializar Sensor de Iluminancia BH1750 
  if (!lightMeter.begin()) {
    Serial.println(F("[WARN] Error al iniciar el sensor BH1750"));
  }

  // Configuración de pines de Ultrasonido
  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);

  // Configuración del Caudalímetro con interrupción hardware
  pinMode(PULSE_PIN, INPUT_PULLUP);
  attachInterrupt(digitalPinToInterrupt(PULSE_PIN), pulseCounter, FALLING);
}

void loop() {
  // 1. Adquisición BME280 (SPI)
  float temp = bme.readTemperature();
  float hum  = bme.readHumidity();
  float pres = bme.readPressure() / 100.0F; // Conversión a hPa

  // 2. Adquisición BH1750 (I2C)
  float lux = 0.0;
  if (lightMeter.measurementReady()) {
    lux = lightMeter.readLightLevel();
  }

  // 3. Adquisición HC-SR04 (Ultrasonido)
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);
  long duration = pulseIn(ECHO_PIN, HIGH, 30000); // Timeout 30ms
  float distance = (duration == 0) ? 0.0 : (duration * 0.034 / 2.0);

  // 4. Cálculo de Caudal Volumétrico (Ventana temporal de 1000 ms)
  unsigned long currentMillis = millis();
  if (currentMillis - previousMillis >= 1000) {
    detachInterrupt(digitalPinToInterrupt(PULSE_PIN)); 
    // YF-S201: Frecuencia (Hz) = 7.5 * Caudal (L/min)
    flowRate = ((1000.0 / (currentMillis - previousMillis)) * flow_pulses) / 7.5;
    previousMillis = currentMillis;
    flow_pulses = 0; 
    attachInterrupt(digitalPinToInterrupt(PULSE_PIN), pulseCounter, FALLING);
  }

  // 5. Motor de Fusión Sensorial y Activación de Alertas In Situ
  if (distance > 0 && distance <= 10.0) {
    // ESTADO 1: NORMAL
    digitalWrite(LED_VERDE, HIGH);
    digitalWrite(LED_AMARILLO, LOW);
    digitalWrite(LED_ROJO, LOW);
    digitalWrite(BUZZER_PIN, LOW);
  } else if (distance > 10.0 && distance <= 30.0) {
    // ESTADO 2: ADVERTENCIA / PRE-ALERTA
    digitalWrite(LED_VERDE, LOW);
    digitalWrite(LED_AMARILLO, HIGH);
    digitalWrite(LED_ROJO, LOW);
    digitalWrite(BUZZER_PIN, LOW);
  } else {
    // ESTADO 3: ALERTA CRÍTICA / DESABASTECIMIENTO
    digitalWrite(LED_VERDE, LOW);
    digitalWrite(LED_AMARILLO, LOW);
    digitalWrite(LED_ROJO, HIGH);
    digitalWrite(BUZZER_PIN, HIGH);
  }

  // 6. Actualización de Interfaz Gráfica OLED
  display.clearDisplay();
  display.setCursor(0, 0);
  display.print(F("Temp: ")); display.print(temp, 1); display.print(F(" C"));
  
  display.setCursor(0, 10);
  display.print(F("Hum:  ")); display.print(hum, 1); display.print(F(" %"));

  display.setCursor(0, 20);
  display.print(F("Pres: ")); display.print(pres, 0); display.print(F(" hPa"));

  display.setCursor(0, 30);
  display.print(F("Luz:  ")); display.print(lux, 0); display.print(F(" lx"));

  display.setCursor(0, 40);
  display.print(F("Dist: ")); display.print(distance, 1); display.print(F(" cm"));

  display.setCursor(0, 50);
  display.print(F("Flujo:")); display.print(flowRate, 1); display.print(F(" L/m"));

  display.display();
  delay(250); 
}
```

---

### Referencias Bibliográficas (Formato IEEE)
- **[1]** Ministerio de Ambiente y Desarrollo Sostenible, "Gobierno confirma inicio del fenómeno de El Niño y alerta sobre su alcance," Minambiente, Bogotá, Colombia, Jun. 2026. [En línea]. Disponible: `https://www.minambiente.gov.co/gobierno-confirma-inicio-del-fenomeno-de-el-nino-y-alerta-sobre-su-alcance/`
- **[2]** Caracol Radio, "Fenómeno del Niño: los municipios en Cundinamarca con mayor riesgo de desabastecimiento de agua," Caracol Radio Bogotá, Sección Nacional, Jun. 16, 2026. [En línea]. Disponible: `https://caracol.com.co/2026/06/16/fenomeno-del-nino-los-municipios-en-cundinamarca-con-mayor-riesgo-de-desabastecimiento-de-agua/`
- **[3]** Infobae, "Fenómeno de El Niño en Colombia: estos son los 16 escenarios de riesgo que podría vivir Bogotá," Infobae Colombia, Sección Medio Ambiente, Jul. 08, 2026. [En línea]. Disponible: `https://www.infobae.com/colombia/2026/07/08/fenomeno-de-el-nino-en-colombia-estos-son-los-16-escenarios-de-riesgo-que-podria-vivir-bogota/`
- **[4]** Gobernación de Cundinamarca, "Plan de Contingencia para el Fenómeno de El Niño," Unidad Administrativa Especial para la Gestión del Riesgo de Desastres (UAEGRD), Bogotá, Colombia, Inf. Técnico, 2026.
- **[5]** IEEE Standards Association, "IEEE 1451: Standard for a Smart Transducer Interface for Sensors and Actuators," IEEE Instrumentation and Measurement Society, 2020.
- **[6]** International Organization for Standardization, "ISO/IEC 25010: Systems and software engineering — Systems and software Quality Requirements and Evaluation (SQuaRE) — Product quality model," ISO/IEC, Geneva, Switzerland, 2023.
- **[7]** R. G. Allen, L. S. Pereira, D. Raes, y M. Smith, *Crop evapotranspiration: Guidelines for computing crop water requirements*, FAO Irrigation and drainage paper 56, Food and Agriculture Organization (FAO), Roma, Italia, 1998.
- **[8]** Espressif Systems, "ESP32 Series Datasheet & Technical Reference Manual," v4.2, Espressif Systems Co., Ltd., Shanghai, China, 2024.

