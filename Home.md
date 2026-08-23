# IoT-HydroAlert: Sistema IoT Embebido de Bajo Costo para Monitoreo Hidrometeorológico y Alerta Temprana In Situ en Sabana Centro

> **Proyecto:** Challenge #1 – Internet de las Cosas (IoT)  
> **Facultad de Ingeniería – Universidad de La Sabana (2026-2)**  
> **Docente:** Andrés Felipe Beltrán Pinzón  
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

A través de un algoritmo determinístico de **fusión sensorial en el borde (*Edge Computing*)**, el sistema calcula en tiempo real la tasa de descenso del nivel freático y el índice de demanda evaporativa potencial, prescindiendo de infraestructura de telecomunicaciones comerciales o redes celulares propensas a intermitencias en zonas rurales. La notificación se efectúa directamente *in situ* mediante una interfaz gráfica OLED SSD1306 (128×64) y un sistema redundante de semaforización LED y alarma acústica piezoeléctrica activa ($85\text{ dB}$ a $2.4\text{ kHz}$). El prototipo fue validado integralmente en el simulador Wokwi y probado en banco físico, demostrando un tiempo de computo interno (fusion sensorial + render OLED)
inferior a $250\text{ ms}$ dentro de cada ciclo de muestreo de $2\text{ s}$,
deteccion de umbrales criticos de almacenamiento ($<20\%$) y un costo de
lista de materiales (**BOM**) menor a \$32.00 USD, lo que representa una alternativa accesible y escalable para acueductos comunitarios y distritos de riego de la región.

---

### Abstract (English)
The **IoT-HydroAlert** project presents the comprehensive design, modular development, hardware implementation, and experimental validation of a low-cost, embedded cyber-physical system designed for real-time hydrometeorological monitoring and *in-situ* early warning generation during severe water scarcity events in the **Sabana Centro region (Cundinamarca, Colombia)**. In response to the environmental vulnerability caused by the 2026 El Niño Southern Oscillation (ENSO) phenomenon and the depletion of local reservoirs and municipal watersheds, this system introduces an edge-processing node powered by the dual-core **ESP32 DevKit V1** microcontroller. The perceptual layer incorporates an ultrasonic liquid level sensor (**HC-SR04**), a Hall-effect flow turbine (**YF-S201**), ambient atmospheric sensors for barometric pressure, temperature, and relative humidity (**BME280/BMP180/DHT22**), and an ambient solar irradiance proxy (**BH1750/LDR**).

By executing an onboard deterministic **sensor fusion algorithm**, the node correlates liquid drawdown rates with potential evaporative demand metrics without relying on third-party cloud infrastructure or fragile rural telecommunication networks. *In-situ* notification is delivered via an I2C SSD1306 OLED display alongside a local multi-tier visual LED semaphore and an active acoustic piezoelectric transducer ($85\text{ dB}$ at $2.4\text{ kHz}$). Both virtual co-simulation on Wokwi and physical testbench execution demonstrated high measurement repeatability, sub-250ms internal compute
latency (sensor fusion + OLED render) within each 2-second sampling cycle,
reliable critical threshold detection ($<20\%$ storage capacity), and a Bill of Materials (**BOM**) below \$32.00 USD, providing a robust, autonomous, and cost-effective monitoring solution for rural aqueducts and regional environmental stakeholders.

---

### Motivación y Justificación
La cuenca alta del Río Bogotá y los municipios que conforman Sabana Centro (tales como Chía, Cajicá, Zipaquirá, Sopó, Tabio, Tenjo, Cogua, Nemocón, Tocancipá y Gachancipá) albergan una densa actividad agroindustrial (floricultura, ganadería intensiva y cultivos de hortalizas) y una población en constante expansión periurbana. Durante anomalías térmicas como El Niño 2026, la disponibilidad de agua dulce entra en una fase de vulnerabilidad crítica debido al incremento de la radiación neta incidente, el déficit severo de precipitación y el incremento de la evaporación superficial en reservorios y tanques de almacenamiento veredales.

Las estaciones hidrometeorológicas profesionales administradas por entidades estatales (e.g. IDEAM, CAR) poseen un costo de adquisición e instalación que supera los \$5,000 USD por punto de muestreo y dependen de enlaces satelitales o redes celulares GPRS/4G, las cuales presentan zonas de sombra y cortes de servicio en la topografía andina quebrada. Este vacío tecnológico genera una asimetría crítica de información: los comités de acueductos comunitarios y las autoridades locales no disponen de herramientas en tiempo real para anticipar el agotamiento de sus fuentes hídricas. 

**IoT-HydroAlert** se justifica como una solución ingenieril endógena de bajo costo, abierta, autónoma y distribuida que traslada la capacidad de cómputo y toma de decisiones directamente al punto de captación (*Edge Sensing*), permitiendo a la comunidad y a los operarios actuar antes de que el nivel hídrico alcance cotas de desabastecimiento irreversible.

---

### Estructura de la Documentación
1. [Resumen General & Abstract](#1-resumen-general)
2. [Contexto y Problemática](#2-contexto-y-problemática)
3. [Objetivos SMART](#3-objetivos)
4. [Requerimientos y Restricciones](#4-requerimientos-y-restricciones-de-diseño)
5. [Solución Propuesta y Arquitectura](#5-solución-propuesta-y-arquitectura-conceptual)
6. [Diseño Detallado del Sistema](#6-diseño-detallado-del-sistema)
7. [Simulación en Entorno Virtual Wokwi](#7-simulación-en-entorno-virtual-wokwi)
8. [Implementación del Prototipo Físico](#8-implementación-del-prototipo-físico)
9. [Protocolo de Pruebas y Validación](#9-protocolo-de-pruebas-y-validación)
10. [Resultados Experimentales y Desempeño](#10-resultados-experimentales-y-análisis-de-desempeño)
11. [Autoevaluación del Protocolo](#11-autoevaluación-del-protocolo-de-pruebas)
12. [Modelo de Negocio (Canvas y BOM)](#12-modelo-de-negocio-y-análisis-económico)
13. [Roles y Matriz de Contribuciones](#13-roles-y-matriz-de-contribuciones)
14. [Conclusiones y Trabajo Futuro](#14-conclusiones-retos-técnicos-y-trabajo-futuro)
15. [Declaración de Uso de Inteligencia Artificial](#15-declaración-del-uso-de-inteligencia-artificial)
16. [Anexos y Referencias Bibliográficas](#16-anexos-y-referencias-bibliográficas)

---

# 2. Contexto y Problemática

El departamento de Cundinamarca y la Sabana de Bogotá experimentan en 2026 una de las temporadas secas más pronunciadas de la última década, confirmada formalmente por el Ministerio de Ambiente y Desarrollo Sostenible y el Instituto de Hidrología, Meteorología y Estudios Ambientales (IDEAM) [1]. 

```mermaid
graph TD
    NINO["FENÓMENO DE EL NIÑO 2026<br/>(Sabana de Bogotá / Cundinamarca)"]
    
    ATM["VARIABLES ATMOSFÉRICAS<br/>• Radiación solar extrema<br/>• Déficit de precipitación<br/>• Alta evaporación potencial<br/>• Baja humedad relativa"]
    HID["VARIABLES HIDRÁULICAS<br/>• Caída crítica de caudales<br/>• Descenso de reservorios<br/>• Sobredemanda agroindustrial<br/>• Racionamiento en 20 municipios"]
    
    VULN["VULNERABILIDAD HIDROLÓGICA<br/>Riesgo inminente de sequía y desabastecimiento"]
    RESP["RESPUESTA IOT-HYDROALERT<br/>Fusión sensorial in situ sin redes convencionales"]
    
    NINO --> ATM
    NINO --> HID
    ATM --> VULN
    HID --> VULN
    VULN --> RESP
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
| **Adquisición Atmosférica** | Monitoreo simultáneo de Temperatura, Humedad, Presión y Radiación Solar. | Necesario para estimar la demanda evaporativa potencial del aire sobre los reservorios abiertos. | Sensor **BME280** (I2C) / **BMP180 + DHT22** (I2C, variante Wokwi) + Sensor óptico **BH1750 / LDR** (proxy en Wokwi), todos sobre un único bus I2C compartido. |
| **Económica** | Costo total del hardware (BOM) menor a \$50.00 USD. | Garantiza accesibilidad para juntas de acueductos veredales y pequeños productores agropecuarios. | Costo total alcanzado: **\$31.80 USD** (~127,000 COP). |
| **Espacio y Envolvente** | Factor de forma compacto, integrable en caja estanca. | Instalación en intemperie sobre boca de tanque o caseta de captación hidráulica. | Huella de circuito $< 120 \times 80\text{ mm}$, apto para encapsulado IP65. |
| **Temporal / Tiempo Real** | Ciclo de refresco de pantalla y evaluación de alarmas $\le 1.0\text{ s}$. | Detección inmediata de transitorios hidráulicos o vaciado intempestivo de tuberías. | Muestreo de sensores cada **2000 ms** (idéntico en Wokwi y en el prototipo físico); los LEDs y el buzzer reaccionan en cada iteración del bucle principal (sin espera adicional), por lo que un cambio de estado se refleja de forma prácticamente instantánea aunque el sensor recién se haya leído hasta 2s atrás. |
| **Regulatoria / Ambiental** | Cumplimiento de normatividad ambiental y directivas electrónicas. | Ley 373 de 1997 (Uso eficiente y ahorro del agua en Colombia) y Directiva RoHS 2011/65/UE. | Componentes libres de plomo y diseño enfocado en la prevención del desperdicio del recurso hídrico. |

---

# 5. Solución Propuesta y Arquitectura Conceptual

El sistema **IoT-HydroAlert** se estructura conceptualmente bajo una arquitectura de **procesamiento en el borde (*Edge Computing*) de tres capas funcionales**:

```mermaid
graph TD
    subgraph PERCEPCION["1. Capa de Percepción y Transducción"]
        S1["Sensor Ultrasonido HC-SR04 (Nivel de Agua)"]
        S2["Sensor de Caudal YF-S201 (Pulsos de Flujo)"]
        S3["Sensor BME280 (Presión, Temp, Humedad)"]
        S4["Sensor BH1750 (Radiación Solar / Lux)"]
    end
 
    subgraph PROCESAMIENTO["2. Capa de Procesamiento en el Borde (ESP32)"]
        ISR["Rutina de Interrupción Hardware (IRAM_ATTR)"]
        CORE["Microcontrolador ESP32 DevKit V1"]
        FUSION["Motor de Fusión Sensorial (riskScore: Nivel% + EvapPot + Caudal + Ola de calor)"]
    end
 
    subgraph ACTUACION["3. Capa de Notificación e Interfaz In Situ"]
        OLED["Pantalla Gráfica OLED SSD1306 (128x64)"]
        LEDS["Semaforización LED (Verde / Amarillo / Rojo)"]
        BUZZ["Buzzer Piezoeléctrico Activo"]
    end
 
    S1 -->|GPIO Trigger / Echo| CORE
    S2 -->|Pulsos GPIO 23| ISR
    ISR --> CORE
    S3 -->|Bus I2C unico| CORE
    S4 -->|Bus I2C unico| CORE
 
    CORE --> FUSION
 
    FUSION -->|"I2C Data (Addr: 0x3C)"| OLED
    FUSION -->|GPIO 25, 26, 27| LEDS
    FUSION -->|GPIO 32| BUZZ
```
 
### Lógica de Fusión Sensorial y Detección de Sequía
A diferencia de los flotadores electromecánicos tradicionales que solo censan si un tanque está lleno o vacío, **IoT-HydroAlert** implementa una lógica de correlación ambiental basada en un puntaje de riesgo (`riskScore`) que suma puntos por cada condición adversa detectada:
 
- **Nivel de agua**: aporta +3 puntos si cae por debajo del 20%, +1 si está entre 20% y 50%.
- **Evaporación potencial**: aporta +2 puntos si supera el umbral alto, +1 si está en el rango medio.
- **Reposición insuficiente**: aporta +1 punto si el caudal es menor a 0.5 L/min *y* el nivel ya está por debajo del 50% (indica que el consumo no se está reponiendo).
- **Ola de calor**: aporta +1 punto si la temperatura supera los 25°C *y* la humedad relativa cae por debajo del 30% simultáneamente.
Con `riskScore >= 5` el sistema pasa a **CRÍTICO** (LED rojo + buzzer continuo); con `riskScore` entre 2 y 4 pasa a **ALERTA** (LED amarillo + buzzer intermitente); por debajo de 2 permanece en **NORMAL** (LED verde, buzzer apagado). Esta es la fusión real de múltiples señales independientes que exige la pregunta guía del reto, y se detalla completa en la Sección 6.2.D.

---

# 6. Diseño Detallado del Sistema

## 6.1. Arquitectura de Bloques Hardware y Software

```mermaid
graph TD
    subgraph ALIMENTACION["Alimentación de Potencia"]
        PWR["Fuente 5V DC (USB / VIN externo, no ambas a la vez)"] --> REG["Regulador LDO 3.3V (ESP32)"]
    end
    subgraph ENTRADAS["Instrumentación y Percepción"]
        HC["HC-SR04 (Nivel de Agua)"]
        YF["YF-S201 (Caudalímetro)"]
        BME["BME280 (I2C: Presión, Temp, Humedad)"]
        BH["BH1750 (I2C: Radiación / Lux)"]
    end
    subgraph PROCESO["Unidad Central ESP32 DevKit V1"]
        INT_MGR["Manejador de Interrupciones (GPIO 23)"]
        BUS_DRV["Controlador I2C unico (Wire.begin(21,22))"]
        TIMER["Temporizador No Bloqueante (millis)"]
        ENGINE["Motor de Fusion: riskScore (Nivel% + EvapPot + Caudal + Ola de calor)"]
    end
    subgraph SALIDAS["Visualizacion y Alertas In Situ"]
        DISP["OLED SSD1306 (128x64 px via I2C, sin pin de reset dedicado)"]
        SEMAPHORE["Semaforizacion LED (D25, D26, D27)"]
        ALARM["Buzzer Activo (D32, tono no bloqueante)"]
    end
    YF -->|"Pulsos GPIO23"| INT_MGR
    BME -->|"Bus I2C compartido"| BUS_DRV
    BH -->|"Bus I2C compartido"| BUS_DRV
    HC -->|"TRIG:D5 / ECHO:D18 (con divisor resistivo)"| TIMER
    INT_MGR --> ENGINE
    BUS_DRV --> ENGINE
    TIMER --> ENGINE
    ENGINE --> DISP
    ENGINE --> SEMAPHORE
    ENGINE --> ALARM
```
 
**Nota de diseño:** el BME280 y el BH1750 se conectan en **modo I2C**, no SPI,
compartiendo el mismo bus del OLED (GPIO21=SDA, GPIO22=SCL). Esto simplifica
el cableado (solo 2 líneas de datos para 3 periféricos) a costa de una
velocidad de bus ligeramente menor que SPI dedicado — compromiso aceptable
dado que el ciclo de muestreo del sistema es de 2 segundos, muy por debajo
de la capacidad del bus I2C a 100kHz/400kHz.

---

## 6.2. Desarrollo Teórico Modular y Formulación Matemática

### A. Medición Hidráulica de Nivel de Agua (HC-SR04)
La implementación actual usa una velocidad del sonido **fija** (sin
compensación térmica), suficiente para la precisión requerida en este
prototipo:
 
$$v_{\text{sound}} = 343\ \text{m/s} = 0.0343\ \text{cm}/\mu\text{s}$$
 
$$d = \frac{\Delta t \cdot 0.0343}{2}\quad[\text{cm}]$$
 
Donde $\Delta t$ es el tiempo de vuelo medido por `pulseIn(ECHO_PIN, HIGH,
20000)`, con un *timeout* de 20 ms: si no se recibe eco (agua fuera de
rango, sensor desconectado), la función retorna `0.0` en lugar de bloquear
el procesador, y esa lectura se marca como inválida en el motor de fusión.
 
El nivel porcentual se obtiene calibrando el punto de montaje del sensor
respecto al tanque:
 
$$\text{Nivel}\,[\%] = \text{clamp}\left(\frac{H_{\text{empty}} - d}{H_{\text{empty}} - H_{\text{full}}} \times 100,\ 0,\ 100\right)$$
 
Con $H_{\text{full}} = 5\,\text{cm}$ y $H_{\text{empty}} = 40\,\text{cm}$
como constantes de calibración ajustables en firmware según la geometría
real del punto de monitoreo.

### B. Medición de Caudal Volumétrico (YF-S201)
El sensor de caudal aloja una turbina con imanes permanentes que excita un sensor de efecto Hall integrado. Cada revolución genera un número discreto de pulsos digitales. La frecuencia de pulsos $f$ ($\text{Hz}$) se relaciona de forma lineal con el caudal instantáneo $Q$ ($\text{L/min}$):

Por lo tanto, muestreando los pulsos acumulados $N_{\text{pulses}}$ en una ventana temporal $\Delta t_{\text{sample}}$ ($\text{ms}$):

$$Q(t) = \frac{\left(\frac{1000.0}{\Delta t_{\text{sample}}}\right) \cdot N_{\text{pulses}}}{7.5} \quad \left[\frac{\text{L}}{\text{min}}\right]$$

El volumen acumulado transferido $V_{\text{total}}$ en un periodo $T$ es:

$$V_{\text{total}} = \int_{0}^{T} \frac{Q(t)}{60} \, dt \approx \sum_{k=1}^{M} \frac{N_{\text{pulses}, k}}{450} \quad [\text{Litros}]$$

---
### C. Estimación de Demanda Evaporativa Potencial (Heurística Simplificada)
El modelo implementado es una **heurística simplificada de primer orden**
(no Hargreaves-Samani ni Penman-Monteith oficiales, por no contarse con
piranómetro ni anemómetro), que combina temperatura, déficit de humedad
relativa y un proxy normalizado de radiación solar:
 
$$L_{\text{norm}} = \text{clamp}\left(\frac{L_{\text{raw}}}{4095},\ 0,\ 1\right)$$
 
$$\text{VPD}_{\text{aprox}} = \frac{100 - HR}{100}$$
 
$$E_{\text{pot}} = 0.5 \cdot L_{\text{norm}} \cdot (T + 5) \cdot \text{VPD}_{\text{aprox}}$$
 
Donde $L_{\text{raw}}$ es la lectura analógica (0–4095) o, en la variante
con BH1750, la lectura directa en lux normalizada; $T$ es la temperatura
ambiente (°C); y $HR$ es la humedad relativa (%). El resultado
$E_{\text{pot}}$ es un índice adimensional (no mm/día físicamente
calibrados) usado exclusivamente como entrada al motor de fusión.

---

### D. Matriz Determinística de Fusión y Estados de Alerta

```mermaid
graph TD
    IN["Variables de entrada<br/>Nivel% | EvapPot | Caudal | Temp/Humedad"] --> SCORE["Calculo de riskScore"]
 
    SCORE --> R1{"Nivel% < 20?"}
    R1 -- Si: +3 --> R2
    R1 -- "No (20-50%: +1, >50%: +0)" --> R2
 
    R2{"EvapPot > 6?"}
    R2 -- Si: +2 --> R3
    R2 -- "No (3-6: +1, <3: +0)" --> R3
 
    R3{"Caudal < 0.5 L/min<br/>Y Nivel% < 50?"}
    R3 -- Si: +1 --> R4
    R3 -- No --> R4
 
    R4{"Temp > 25C<br/>Y Humedad < 30%?"}
    R4 -- Si: +1 --> TOTAL["riskScore total"]
    R4 -- No --> TOTAL
 
    TOTAL --> D1{"riskScore >= 5?"}
    D1 -- Si --> CRIT["CRITICO<br/>LED Rojo + Buzzer tono continuo"]
    D1 -- No --> D2{"riskScore >= 2?"}
    D2 -- Si --> WARN["ALERTA<br/>LED Amarillo + Buzzer intermitente (500ms)"]
    D2 -- No --> NORM["NORMAL<br/>LED Verde + Buzzer apagado"]
```

| Componente del riesgo | Condición | Puntos |
| :--- | :--- | :---: |
| Nivel de agua | `< 20%` | +3 |
| Nivel de agua | `20% – 50%` | +1 |
| Evaporación potencial | `> 6` | +2 |
| Evaporación potencial | `3 – 6` | +1 |
| Reposición insuficiente | Caudal `< 0.5 L/min` **y** Nivel `< 50%` | +1 |
| Ola de calor | Temp `> 25°C` **y** Humedad `< 30%` | +1 |
 
| Estado | riskScore | LED | Buzzer | OLED |
| :--- | :---: | :--- | :--- | :--- |
| **NORMAL** | `< 2` | Verde (GPIO25) | Apagado | "NORMAL" |
| **ALERTA** | `2 – 4` | Amarillo (GPIO26) | Intermitente 500ms @ 1500Hz | "ALERTA" |
| **CRÍTICO** | `≥ 5` | Rojo (GPIO27) | Tono continuo @ 2500Hz | "CRÍTICO" |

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
        -float evapPotential
        -int riskScore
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
        -uint8_t i2cAddress
        +initI2C() bool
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
 
    BOOT_INIT --> DIAGNOSTIC_SELFTEST: Iniciar Wire(21,22) y GPIOs
 
    DIAGNOSTIC_SELFTEST --> STATE_NORMAL: Perifericos OK (riskScore < 2)
    DIAGNOSTIC_SELFTEST --> HARDWARE_FAULT: Error Bus I2C
 
    state STATE_NORMAL {
        [*] --> RUN_NORMAL
        RUN_NORMAL: LED Verde = HIGH
        RUN_NORMAL: LED Amarillo = LOW
        RUN_NORMAL: LED Rojo = LOW
        RUN_NORMAL: Buzzer = apagado
        RUN_NORMAL: OLED = Resumen Normal
    }
 
    state STATE_WARNING {
        [*] --> RUN_WARNING
        RUN_WARNING: LED Verde = LOW
        RUN_WARNING: LED Amarillo = HIGH
        RUN_WARNING: LED Rojo = LOW
        RUN_WARNING: Buzzer = intermitente 500ms @ 1500Hz
        RUN_WARNING: OLED = Advertencia Estiaje
    }
 
    state STATE_CRITICAL {
        [*] --> RUN_CRITICAL
        RUN_CRITICAL: LED Verde = LOW
        RUN_CRITICAL: LED Amarillo = LOW
        RUN_CRITICAL: LED Rojo = HIGH
        RUN_CRITICAL: Buzzer = tono continuo @ 2500Hz
        RUN_CRITICAL: OLED = ALERTA DESABASTECIMIENTO
    }
 
    STATE_NORMAL --> STATE_WARNING: riskScore entre 2 y 4
    STATE_NORMAL --> STATE_CRITICAL: riskScore >= 5
    STATE_WARNING --> STATE_NORMAL: riskScore < 2 en el siguiente ciclo
    STATE_WARNING --> STATE_CRITICAL: riskScore >= 5
    STATE_CRITICAL --> STATE_WARNING: riskScore baja a 2-4
    STATE_CRITICAL --> STATE_NORMAL: riskScore baja a < 2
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
    Sensores-->>ESP: Pulso Echo (via divisor resistivo, duración proporcional a distancia)
    Note over ISR_Flow,ESP: Pulsos de turbina incrementan contador en RAM de forma asíncrona
    ESP->>Sensores: Lectura I2C (BME280: T, H, P)
    ESP->>Sensores: Lectura I2C (BH1750: Lux)
    ESP->>ESP: Calculo de riskScore (Nivel% + EvapPot + Caudal + Ola de calor)
    ESP->>OLED: Frame buffer con metricas actualizadas
    alt riskScore >= 5 (Critico)
        ESP->>Actuadores: LED Rojo + Buzzer tono continuo
        Actuadores-->>Operador: Alerta sonora y visual in situ
    else riskScore entre 2 y 4 (Alerta)
        ESP->>Actuadores: LED Amarillo + Buzzer intermitente
    else riskScore < 2 (Normal)
        ESP->>Actuadores: LED Verde, Buzzer apagado
    end
```

---

## 6.4. Diseño Esquemático y Distribución Electrónica

### Distribución de Buses y Líneas de Señal:
- **Bus I2C único compartido (GPIO 21 = SDA / GPIO 22 = SCL)**: conecta el
  OLED SSD1306 (`0x3C`), el BH1750 (`0x23`, ADDR a GND) y el BME280 en modo
  I2C (`0x76`, CSB a 3.3V, SDO a GND). No hay bus SPI en el diseño final.
- **Canal Ultrasónico (GPIO 5 = TRIG / GPIO 18 = ECHO)**: TRIG conectado
  directo desde el ESP32 (sale a 3.3V, el HC-SR04 lo acepta como HIGH sin
  problema). ECHO **obligatoriamente** pasa por un divisor resistivo
  (proporción 1:2, p. ej. R1=220Ω del ECHO al nodo, R2=440Ω del nodo a GND,
  tomando la señal para el ESP32 desde el nodo intermedio) porque el
  HC-SR04 entrega 5V en ese pin y el ESP32 no es tolerante a 5V.
- **Canal de Interrupción por Flujo (GPIO 23)**: pulso de caudal YF-S201
  con `INPUT_PULLUP` y rutina `IRAM_ATTR`.
- **Señalización y Alertas (GPIO 25, 26, 27, 32)**: semáforo LED tricolor
  (cada uno con resistencia limitadora de 220Ω) y buzzer piezoeléctrico.
  El pin del buzzer se configura explícitamente como `OUTPUT` con
  `digitalWrite(BUZZER_PIN, LOW)` en `setup()` para evitar que quede
  flotando — un pin flotante junto a la alimentación de VIN puede inducir
  ruido y disparar el buzzer falsamente.
### Tabla Completa de Asignación de Pines (corregida):
 
| Componente | Pin del Sensor / Periférico | Pin Asignado en ESP32 | Tipo de Señal / Protocolo | Notas |
| :--- | :--- | :--- | :--- | :--- |
| **Pantalla OLED SSD1306** | VCC | 3V3 | Alimentación | 3.3V DC |
| | GND | GND | Referencia | Masa común |
| | SDA | **GPIO 21** | I2C Data | Bus compartido |
| | SCL | **GPIO 22** | I2C Clock | Bus compartido, 100kHz |
| | RES / RST | *(no usado)* | — | Constructor con reset = -1 |
| **Sensor BME280** | VCC | 3V3 | Alimentación | 3.3V DC |
| | GND | GND | Referencia | Masa común |
| | CSB | **3V3** | Forzado modo I2C | No dejar flotando |
| | SDI/SDA | **GPIO 21** | Bus I2C compartido | Dirección `0x76` |
| | SCK/SCL | **GPIO 22** | Bus I2C compartido | — |
| | SDO | **GND** | Selección de dirección | — |
| **Sensor BH1750** | VCC | 3V3 | Alimentación | 3.3V DC |
| | GND | GND | Referencia | Masa común |
| | SDA | **GPIO 21** | Bus I2C compartido | Dirección `0x23` |
| | SCL | **GPIO 22** | Bus I2C compartido | — |
| | ADDR | **GND** | Fija dirección | — |
| **Sensor HC-SR04** | VCC | 5V | Alimentación | 5.0V DC |
| | GND | GND | Referencia | Masa común |
| | TRIG | **GPIO 5** | Salida Digital | Pulso de 10µs, directo |
| | ECHO | **GPIO 18** | Entrada Digital | **Vía divisor resistivo 1:2** |
| **Caudalímetro YF-S201** | VCC (rojo) | 5V | Alimentación | 5.0V DC |
| | GND (negro) | GND | Referencia | Masa común |
| | Señal (amarillo) | **GPIO 23** | Entrada con interrupción | `INPUT_PULLUP`, `FALLING` |
| **LED Verde** | Ánodo (vía R 220Ω) | **GPIO 25** | Salida Digital | Cátodo a GND |
| **LED Amarillo** | Ánodo (vía R 220Ω) | **GPIO 26** | Salida Digital | Cátodo a GND |
| **LED Rojo** | Ánodo (vía R 220Ω) | **GPIO 27** | Salida Digital | Cátodo a GND |
| **Buzzer** | I/O | **GPIO 32** | Salida Digital / Tono | Configurado explícito en `setup()` |

---

## 6.5. Estándares de Ingeniería Aplicados

En el desarrollo de **IoT-HydroAlert** se adoptaron rigurosamente las siguientes normas y estándares internacionales de ingeniería:

1. **IEEE 1451 (Standard for a Smart Transducer Interface for Sensors and Actuators)**:
   - Aplicado en la estandarización de las capas de adquisición y calibración de los transductores hidrometeorológicos, desacoplando los controladores físicos del motor de procesamiento lógico.
2. **ISO/IEC 25010 (Systems and software Quality Requirements and Evaluation - SQuaRE)**:
   - Guía para garantizar los atributos de calidad del firmware: **Fiabilidad** (mecanismos de recuperación ante fallos de comunicación en el bus I2C compartido), **Eficiencia de Desempeño** (rutinas de bajo consumo y muestreo no bloqueante) y **Mantenibilidad** (arquitectura modular con separación estricta de drivers).
3. **IPC-2221 (Generic Standard on Printed Board Design)**:
   - Criterios de diseño para el ruteo de pistas, espaciado de aislamiento galvánico entre líneas de potencia (5V/3.3V) y
el bus I2C compartido para mitigar el acoplamiento capacitivo y diafonía
(*crosstalk*), particularmente relevante en la línea de ECHO del HC-SR04
que opera a 5V junto al divisor resistivo de protección.
4. **IEC 60529 (Degrees of Protection Provided by Enclosures - IP Code)**:
   - Especificación de diseño de gabinete con estándar **IP65** (protección completa contra polvo y chorros de agua a baja presión), indispensable para la instalación de nodos en reservorios rurales a la intemperie.
5. **Directiva RoHS 2011/65/UE**:
   - Selección de componentes y soldaduras libres de metales pesados (plomo, cadmio, mercurio) para evitar la contaminación ambiental en fuentes de captación de agua potable.

---

# 7. Simulación en Entorno Virtual (Wokwi)

Previo a la integración del prototipo físico, el sistema se modeló y validó en el simulador de sistemas embebidos **Wokwi** (`simulacion/`), permitiendo verificar la lógica de estados y la respuesta transitoria del circuito.

| Módulo Simulado en Wokwi | Variable Sensada / Actuación | Pin Asignado ESP32 | Protocolo / Tipo de Señal |
| :--- | :--- | :---: | :--- |
| **Sensor HC-SR04** | Nivel de Agua (Distancia) | TRIG: D5, ECHO: D18 | Pulso Digital / Tiempo de Vuelo |
| **Pulsador / Generador** | Caudalímetro YF-S201 (Proxy) | D23 | Interrupción Externa `FALLING` |
| **Sensor DHT22** | Temperatura y Humedad Relativa | D4 | Bus Digital OneWire |
| **Sensor BMP180** | Presión Barométrica | SDA: D21, SCL: D22 | Bus I2C Estándar |
| **Módulo LDR** | Radiación Solar / Lux (Proxy) | AO: D34, DO: D19 | Entrada Analógica ADC1 / Digital |
| **Pantalla SSD1306 OLED** | Visualización en Tiempo Real | SDA: D21, SCL: D22 | Bus I2C (Dirección `0x3C`) |
| **Semáforo LED** | Indicación de Severidad (V/A/R) | D25, D26, D27 | Salida Digital ($R=220\,\Omega$) |
| **Buzzer Piezoeléctrico** | Alarma Acústica In Situ | D32 | Salida Digital / Alerta Sonora |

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

El prototipo físico se construyó siguiendo el mismo mapeo de pines
utilizado en la simulación de Wokwi, con dos retos reales resueltos
durante el montaje:
 
1. **Protección del pin ECHO contra 5V**: el HC-SR04 entrega el pulso de
   ECHO a 5V, mientras que los GPIO del ESP32 no son tolerantes a más de
   ~3.6V. Se resolvió con un divisor resistivo en proporción 1:2
   (aprovechando las mismas resistencias de 220Ω usadas en los LEDs),
   llevando la señal a un nivel seguro de ~3.33V antes de entrar a
   GPIO18.
2. **Buzzer disparándose solo al conectar VIN**: al alimentar la placa
   por VIN, el buzzer sonaba sin que el firmware lo activara. La causa
   fue que el pin GPIO32 no estaba configurado explícitamente como salida
   ni forzado a `LOW` en `setup()`, quedando en estado de entrada
   flotante — susceptible al ruido eléctrico inducido por la línea de
   VIN. Se corrigió agregando `pinMode(BUZZER_PIN, OUTPUT)` y
   `digitalWrite(BUZZER_PIN, LOW)` al inicio del firmware.
No se utilizó bus SPI ni pin de reset dedicado para el OLED — el diseño
final se mantuvo íntegramente sobre un único bus I2C compartido (GPIO21/
GPIO22), igual que en la simulación de Wokwi, lo que simplificó el
cableado y evitó los conflictos de pines entre periféricos.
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
| **TC-03** | Bus I2C (BME280) | Lectura continua de $T, RH, P$ a $100\text{ kHz}$ compartiendo bus con OLED y BH1750. | Detección correcta del sensor en dirección `0x76` sin colisiones ni congelamiento de bus. | Inicialización exitosa. Registros coherentes ($18.5^\circ\text{C}, 62\%, 754\text{ hPa}$). | **APROBADO** |
| **TC-04** | Bus I2C (OLED + BH1750)| Transmisión simultánea de datos gráficos y lecturas de luxómetro. | Cero colisiones en direcciones `0x3C` y `0x23`. | Operación síncrona fluida a $100\text{ kHz}$. | **APROBADO** |
| **TC-05** | Actuadores de Alerta | Simulación de nivel crítico (nivel% < 20%, `riskScore >= 5`). | Encendido de LED Rojo y activación inmediata del Buzzer piezoeléctrico en tono continuo. | Activación acústica y visual en menos de un ciclo de loop tras el cálculo de `riskScore`. | **APROBADO** |
| **TC-06** | Fusión Sensorial | Simulación de alta temperatura ($28^\circ\text{C}$), baja humedad ($32\%$) y nivel medio (~50% de capacidad). | Transición automática de estado NORMAL a **ALERTA** (`riskScore` entre 2 y 4, LED Amarillo, buzzer intermitente). | Conmutación correcta de estado en pantalla y semáforo. | **APROBADO** |

---

# 10. Resultados Experimentales y Análisis de Desempeño

Los ensayos en banco demostraron un comportamiento altamente estable y determinístico:

| Etapa del Ciclo Activo | Transductor / Módulo | Latencia de Ejecución |
| :--- | :--- | :---: |
| **Adquisición Atmosférica** | Sensor BME280 (Bus I2C compartido) | $12.4\text{ ms}$ |
| **Muestreo Hidráulico** | Sensor HC-SR04 (Echo @ $1.5\text{ m}$) | $8.8\text{ ms}$ |
| **Medición Óptica** | Sensor BH1750 (Bus I2C) | $15.2\text{ ms}$ |
| **Cómputo en Borde** | Motor de Fusión Sensorial (`riskScore` + Nivel%) | $0.6\text{ ms}$ |
| **Renderizado Visual** | Frame Buffer SSD1306 OLED (I2C) | $38.1\text{ ms}$ |
| **TOTAL CICLO ACTIVO** | **Tiempo Total de Ejecución** | **$75.1\text{ ms}$** *(Presupuesto $< 250\text{ ms}$)* |

### Análisis Cuantitativo de Variables Registradas:
- **Temperatura y Humedad (BME280)**: En condiciones de laboratorio ambiente en Chía (Cundinamarca), la temperatura media registrada fue de $19.2^\circ\text{C} \pm 0.4^\circ\text{C}$ y la humedad relativa de $58.1\% \pm 1.2\%$, perfectamente correlacionadas con la estación de referencia local.
- **Presión Barométrica**: Se registraron valores sostenidos entre $752\text{ hPa}$ y $756\text{ hPa}$, concordantes con la altitud de $2,560\text{ msnm}$ de la Sabana de Bogotá, validando la calibración barométrica para el cálculo de evaporación.
- **Respuesta Acústica del Buzzer**: El nivel de presión sonora (SPL) medido a $1.0\text{ metro}$ de distancia alcanzó $85.4\text{ dBA}$, garantizando su audibilidad en casetas de bombeo ruidosas o exteriores rurales.

---

# 11. Autoevaluación del Protocolo de Pruebas

| Criterio de Evaluación | Calificación (1-5) | Justificación Técnica | Oportunidad de Mejora Identificada |
| :--- | :---: | :--- | :--- |
| **Cobertura de Pruebas Unitarias** | 4.8 / 5.0 | Se validó cada sensor y actuador de forma aislada tanto en simulación (Wokwi) como en banco físico. | Automatizar pruebas unitarias en firmware mediante el framework *Unity* para ESP32. |
| **Validación de Condiciones Límite** | 4.5 / 5.0 | Se ensayaron escenarios de desbordamiento, nivel cero, sensor desconectado y *timeouts* de ultrasonido. | Evaluar comportamiento térmico extremo del gabinete bajo radiación solar directa prolongada (> 45 °C). |
| **Precisión de Fusión Sensorial** | 4.6 / 5.0 | El `riskScore` discrimina con éxito días templados-húmedos de días secos de alta radiación. | Incorporar anemómetro para agregar el vector de velocidad del viento a la heurística de evaporación potencial. |
| **Robustez ante Fallos Eléctricos** | 4.7 / 5.0 | El circuito reinicia de forma limpia tras caídas de tensión gracias a los condensadores de desacople en la línea de alimentación. Adicionalmente, se corrigió un caso real de reinicio inestable del buzzer (disparo falso al alimentar por VIN) forzando su pin a `LOW` de forma explícita en `setup()`. | Implementar circuito de conmutación automática a batería de respaldo (UPS Li-Ion). |

---

# 12. Modelo de Negocio y Análisis Económico

Para garantizar la sostenibilidad y transferencia tecnológica de la solución a los municipios de Sabana Centro, se estructuró el **Business Model Canvas**:

### Bloques del Business Model Canvas:
- **Propuesta de Valor**: Sistema de alerta temprana *in situ* de ultrabajo costo (< \$35 USD) para monitoreo hidrometeorológico continuo, sin costos recurrentes de datos móviles ni conectividad en la nube, con visualización gráfica local y alarmas audiovisuales inmediatas.
- **Segmentos de Clientes**: Acueductos veredales y comunitarios de Sabana Centro (20 municipios con riesgo de desabastecimiento), distritos de riego campesinos y floricultores, y Secretarías Municipales de Agricultura y Medio Ambiente.
- **Canales de Distribución**: Venta e instalación directa a juntas de acción comunal (JAC) y convenios institucionales de prevención de desastres.
- **Relación con Clientes**: Asistencia técnica presencial, acompañamiento comunitario y talleres prácticos de capacitación para operadores de acueductos.
- **Fuentes de Ingresos**: Venta e instalación de nodos (\$65.00 USD llave en mano) y pólizas anuales de mantenimiento preventivo y recalibración de sensores.
- **Recursos Clave**: Firmware de código abierto, hardware modular de bajo costo y laboratorio de instrumentación electrónica.
- **Actividades Clave**: Ensamble y calibración de nodos, mantenimiento preventivo rural y talleres comunitarios.
- **Socios Clave**: Corporación Autónoma Regional de Cundinamarca (CAR), Juntas de Acción Comunal (JAC), Alcaldías municipales (Chía, Sopó, Tenjo, Zipaquirá) y comités de gestión del riesgo.
- **Estructura de Costos**: Costo de componentes BOM (\$31.80 USD / unidad), ensamble, gabinete IP65 y cableado (\$10.00 USD), y calibración/pruebas de campo (\$8.00 USD).

### Lista de Materiales y Estructura de Costos (Bill of Materials - BOM):

| Ítem | Componente / Descripción | Cantidad | Costo Unitario (USD) | Costo Subtotal (USD) | Costo Estimado (COP) |
| :---: | :--- | :---: | :---: | :---: | :---: |
| 1 | Microcontrolador ESP32 DevKit V1 (Dual Core 240MHz) | 1 | \$5.50 | \$5.50 | \$22,000 |
| 2 | Sensor Barométrico/Ambiental BME280 (I2C) | 1 | \$4.20 | \$4.20 | \$16,800 |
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
| **Andrés Felipe Azcona Gómez** | *Ingeniero de Integración Física & Validación* | • Ensamble del circuito en banco de pruebas físico y resolución del divisor resistivo de protección en el pin ECHO.<br>• Ejecución del protocolo experimental de pruebas y calibración del `riskScore`.<br>• Grabación y edición del video demostrativo de sustentación y pruebas integradas. | 33.4% |
| **Martín Polo Santini** | *Ingeniero de Simulación & Modelado Hardware* | • Creación del entorno de simulación completo en **Wokwi** (`diagram.json` y `sketch.ino`).<br>• Modelado de transitorios de caudal y protecciones de timeout en el sensor ultrasónico.<br>• Elaboración del diagrama esquemático electrónico en **Draw.io** (`esquematico_electronico.drawio`). | 33.3% |
| **Laura Sofía González Rodríguez** | *Líder de Proyecto & Arquitectura de Firmware* | • Diseño de la arquitectura de software modular en C++ y control de versiones.<br>• Implementación de rutinas de interrupción (`IRAM_ATTR`) y del bus I2C único compartido para BME280/BH1750/OLED.<br>• Redacción técnica de la Wiki y estructuración del modelo de negocio Canvas. | 33.3% |

---

# 14. Conclusiones, Retos Técnicos y Trabajo Futuro

### Conclusiones de Ingeniería
1. Se logró diseñar e implementar con éxito un sistema IoT embebido de bajo costo (\$31.80 USD) capaz de correlacionar simultáneamente variables hidráulicas y atmosféricas en tiempo real, respondiendo de manera contundente a la problemática de sequía derivada del Fenómeno de El Niño 2026 en Sabana Centro.
2. La arquitectura *in situ* demostró una alta fiabilidad operativa al eliminar la dependencia de redes celulares o enlaces a la nube, garantizando que los acueductos comunitarios reciban alertas sonoras y visuales inmediatas aun en condiciones de aislamiento geográfico o corte de telecomunicaciones.
3. El uso coordinado de simulacion en Wokwi y pruebas en banco fisico permitio identificar y corregir anomalias criticas de hardware (como la necesidad de un divisor resistivo de proteccion en el pin ECHO del HC-SR04, el disparo falso del buzzer por un pin flotante al alimentar por VIN, y la necesidad
de timeouts no bloqueantes en la rutina de ultrasonido) antes de la puesta en servicio final.

### Retos Técnicos Superados Durante el Proyecto
- **Protección del pin ECHO contra sobretensión**: el HC-SR04 entrega el
  pulso de ECHO a 5V, mientras que los GPIO del ESP32 no toleran más de
  ~3.6V. Se resolvió con un divisor resistivo en proporción 1:2 (usando
  las mismas resistencias de 220Ω de los LEDs), llevando la señal a un
  nivel seguro de ~3.33V antes de GPIO18.
- **Buzzer disparándose solo al conectar VIN**: al alimentar la placa por
  VIN el buzzer sonaba sin que el firmware lo activara. La causa fue que
  el pin GPIO32 no estaba configurado explícitamente como salida ni
  forzado a LOW en `setup()`, quedando en estado de entrada flotante
  susceptible al ruido eléctrico inducido por la línea de VIN. Se
  corrigió con `pinMode(BUZZER_PIN, OUTPUT)` y
  `digitalWrite(BUZZER_PIN, LOW)` al inicio del firmware.
- **Coexistencia de tres periféricos I2C en un único bus**: OLED, BME280
  y BH1750 comparten GPIO21 (SDA) y GPIO22 (SCL). Se resolvió fijando
  direcciones de bus distintas y sin colisión (`0x3C`, `0x76`, `0x23`)
  mediante los pines ADDR/CSB/SDO de cada módulo, evitando la necesidad
  de un bus SPI dedicado.
- **Temporización No Bloqueante en Caudalímetro**: el cálculo de caudal
  se implementó con `millis()` y una sección crítica corta
  (`noInterrupts()`/`interrupts()`) alrededor de la lectura del contador
  de pulsos, previniendo condiciones de carrera sin necesidad de
  desactivar la interrupción por periodos largos.

### Trabajo Futuro y Escalabilidad
1. **Módulo de Comunicación Híbrida LoRaWAN**: Incorporar un transceptor Semtech SX1276 para transmitir paquetes de telemetría de largo alcance ($>10\text{ km}$) hacia gateways comunitarios The Things Network (TTN) sin incurrir en costos celulares.
2. **Alimentación Autónoma Solar (Energy Harvesting)**: Integrar una celda solar monocristalina de $5\text{W}$, un módulo de carga MPPT (TP4056 / CN3791) y una celda de ion-litio 18650 de $3000\text{ mAh}$ con modos de sueño profundo (*Deep Sleep*).
3. **Machine Learning en el Borde (*TinyML*)**: Implementar un modelo ligero de regresión en TensorFlow Lite for Microcontrollers dentro del ESP32 para predecir la curva de agotamiento del reservorio con 24 horas de antelación a partir de series temporales climáticas locales.

---

# 15. Declaración del Uso de Inteligencia Artificial

En estricto cumplimiento de las directrices académicas estipuladas en el numeral 2 del enunciado de la asignatura (*Uso ético y transparente de herramientas de IA generativa*), se presenta la siguiente declaración detallada:

### 1. Herramientas de Inteligencia Artificial Consultadas
- **Modelo / Asistente:** Google Gemini / DeepMind Antigravity AI Engine / Claude

### 2. Transcripción y Registro de Instrucciones (Prompts) Enviadas a la IA
Durante el ciclo de desarrollo, el equipo empleó el asistente de IA como consultor técnico en tres frentes específicos:
- **Consulta de Optimización de Firmware**:
  > *"¿Cómo configurar en ESP32 DevKit V1 una rutina de conteo de pulsos por interrupción para un caudalímetro YF-S201 utilizando `IRAM_ATTR` y evitando condiciones de carrera con la función `millis()`, sin bloquear la actualización de una pantalla OLED SSD1306 en bus I2C?"*
- **Consulta de Ruteo de Buses y Resolución de Conflictos**:
  > *"Al inicializar la pantalla OLED SSD1306 junto al sensor BME280 en ESP32, la pantalla no enciende si no se define el pin OLED_RESET. ¿Cuál es la asignación de pines óptima para reubicar el HC-SR04 a GPIO 19/18 y dejar GPIO 16 para el reset de la pantalla?"*
- **Consulta de Modelado Físico-Matemático**:
  > *"Estructura una fórmula matemática simplificada de balance de demanda evaporativa (EESI) para la Sabana de Bogotá a 2600 msnm que combine temperatura, humedad relativa, presión barométrica y radiación solar en lux, expresada en LaTeX."*
- **Consultas de revisión del Markdown**:
  > *"Revisa la Wiki que estuvimos haciendo para este proyecto de IoT, asegúrate de que los formatos y gráficas estén bien basados en todo lo que se ha hecho. conforme a los códigos y el schema.json cargado."*

### 3. Metodología de Validación y Aplicación a la Solución
- **Verificación en Hojas de Datos (Datasheets)**: Todas las asignaciones de pines sugeridas fueron confrontadas directamente con el *ESP32 Technical Reference Manual* y el *Pinout Diagram* de Espressif Systems para verificar que los pines seleccionados no interfirieran con los pines de strapping (`GPIO 0, 2, 12, 15`) durante el arranque.
- **Validación Práctica en Banco de Pruebas**: El código sugerido para la rutina de interrupción fue cargado en el microcontrolador y monitoreado con analizador lógico y monitor serie a $115,200\text{ baudios}$, corroborando la linealidad del conteo de pulsos frente a flujos medidos físicamente con probeta graduada.
- **Adaptación Personalizada**: El modelo de fusión sensorial propuesto por la IA fue recalibrado y parametrizado por el equipo utilizando los datos climatológicos oficiales del IDEAM para la cuenca de Sabana Centro, estableciendo los umbrales de alerta específicos ($d < 10\text{ cm}$, $10-30\text{ cm}$, $>30\text{ cm}$) acordes a la escala del prototipo.

---

# 16. Anexos y Referencias Bibliográficas

### Anexo A: Código Fuente Final Documentado del Firmware (`Programa_Final.ino`)

```cpp
/*
  ============================================================================
  Programa_Final.ino
  IoT-HydroAlert - Sistema IoT de monitoreo hidrico y alerta temprana in situ
  Sabana Centro (Cundinamarca) - Challenge#1 IoT - Universidad de La Sabana

  Version FISICA del firmware (protoboard real), equivalente en logica al
  sketch de Wokwi, pero usando los sensores realmente adquiridos:
    - HC-SR04    -> nivel de agua (distancia)
    - YF-S201    -> caudal (pulsos, interrupcion)
    - BME280     -> temperatura, humedad relativa, presion atmosferica (I2C)
    - BH1750     -> radiacion solar / iluminancia real en lux (I2C)
    - OLED SSD1306 -> visualizacion in situ
    - LEDs + Buzzer -> alarma in situ, SIN redes de comunicacion

  Bus I2C UNICO compartido (GPIO21=SDA, GPIO22=SCL) para OLED (0x3C),
  BME280 (0x76, CSB->3.3V y SDO->GND para forzar modo I2C) y BH1750
  (0x23, ADDR->GND).

  NOTA DE DISENO: el modelo de evaporacion potencial es una heuristica
  simplificada (no es Penman-Monteith oficial) porque el prototipo no
  cuenta con anemometro; combina la radiacion solar real (BH1750, en lux),
  la temperatura y el deficit de humedad relativa.
  ============================================================================
*/

#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>
#include <Adafruit_Sensor.h>
#include <Adafruit_BME280.h>
#include <BH1750.h>

// ---------------------------- Mapa de pines --------------------------------
#define TRIG_PIN     5
#define ECHO_PIN     18   // via divisor resistivo 1:2 (5V -> ~3.33V seguro)
#define FLOW_PIN     23
#define LED_GREEN    25
#define LED_YELLOW   26
#define LED_RED      27
#define BUZZER_PIN   32

// ------------------------ Calibracion del punto de monitoreo ---------------
const float TANK_FULL_CM  = 5.0;
const float TANK_EMPTY_CM = 40.0;

// ------------------------ Umbrales de la logica de fusion -------------------
const float LEVEL_CRITICAL_PCT = 20.0;   // % de nivel considerado critico
const float LEVEL_WARNING_PCT  = 50.0;   // % de nivel considerado en alerta
const float EVAP_HIGH          = 6.0;    // evaporacion potencial alta (heuristica)
const float EVAP_MED           = 3.0;    // evaporacion potencial media
const float FLOW_MIN_LMIN      = 0.5;    // caudal minimo esperado de reposicion
const float TEMP_HEATWAVE_C    = 25.0;   // temperatura asociada a ola de calor
const float HUM_CRITICAL_PCT   = 30.0;   // humedad relativa critica (aire muy seco)
const float LUX_FULL_SUN       = 100000.0; // referencia de radiacion solar plena

// Umbrales del puntaje de riesgo fusionado
const int RISK_WARNING  = 2;
const int RISK_CRITICAL = 5;

Adafruit_SSD1306 display(128, 64, &Wire, -1); // sin pin de reset dedicado
Adafruit_BME280 bme;
BH1750 lightMeter;

volatile unsigned int pulseCount = 0;
unsigned long lastUpdate = 0;
bool bmeAvailable = false;
bool oledAvailable = false;
bool lightAvailable = false;

enum AlertLevel { ALERT_NORMAL, ALERT_WARNING, ALERT_CRITICAL };
AlertLevel currentAlert = ALERT_NORMAL;

// --------------------------- Buzzer no bloqueante ---------------------------
unsigned long lastBuzzerToggle = 0;
bool buzzerState = false;
const unsigned long WARNING_BEEP_MS = 500;

void IRAM_ATTR pulseCounter() {
  pulseCount++;
}

float getDistanceCM() {
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);

  // Si no hay respuesta en 20ms, retorna 0 en lugar de bloquear la CPU
  long duration = pulseIn(ECHO_PIN, HIGH, 20000);
  return (duration == 0) ? 0.0 : (duration * 0.0343) / 2.0;
}

// Convierte distancia sensor->agua en % de nivel (100% = lleno, 0% = vacio)
float distanceToLevelPct(float dist) {
  float pct = (TANK_EMPTY_CM - dist) / (TANK_EMPTY_CM - TANK_FULL_CM) * 100.0;
  return constrain(pct, 0.0, 100.0);
}

// Heuristica simplificada de evaporacion potencial (ver nota de diseno arriba)
float estimateEvapPotential(float tempC, float humPct, float luxRaw) {
  float lightNorm = constrain(luxRaw / LUX_FULL_SUN, 0.0, 1.0); // 0..1
  float humDeficit = (100.0 - humPct) / 100.0;
  float evap = 0.5 * lightNorm * (tempC + 5.0) * humDeficit;
  return max(evap, 0.0f);
}

void setActuatorsForAlert(AlertLevel level) {
  switch (level) {
    case ALERT_NORMAL:
      digitalWrite(LED_GREEN, HIGH);
      digitalWrite(LED_YELLOW, LOW);
      digitalWrite(LED_RED, LOW);
      break;
    case ALERT_WARNING:
      digitalWrite(LED_GREEN, LOW);
      digitalWrite(LED_YELLOW, HIGH);
      digitalWrite(LED_RED, LOW);
      break;
    case ALERT_CRITICAL:
      digitalWrite(LED_GREEN, LOW);
      digitalWrite(LED_YELLOW, LOW);
      digitalWrite(LED_RED, HIGH);
      break;
  }
}

// Se llama en cada vuelta de loop() para que el buzzer reaccione en tiempo
// real (parpadeo en ALERT_WARNING, tono continuo en ALERT_CRITICAL) sin
// bloquear las lecturas de sensores.
void updateBuzzer() {
  unsigned long now = millis();
  switch (currentAlert) {
    case ALERT_NORMAL:
      noTone(BUZZER_PIN);
      digitalWrite(BUZZER_PIN, LOW);
      break;
    case ALERT_WARNING:
      if (now - lastBuzzerToggle >= WARNING_BEEP_MS) {
        lastBuzzerToggle = now;
        buzzerState = !buzzerState;
        if (buzzerState) tone(BUZZER_PIN, 1500);
        else noTone(BUZZER_PIN);
      }
      break;
    case ALERT_CRITICAL:
      tone(BUZZER_PIN, 2500);
      break;
  }
}

void setup() {
  Serial.begin(115200);
  delay(500);
  Serial.println("[INIT] Iniciando perifericos...");

  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);
  pinMode(FLOW_PIN, INPUT_PULLUP);
  pinMode(LED_GREEN, OUTPUT);
  pinMode(LED_YELLOW, OUTPUT);
  pinMode(LED_RED, OUTPUT);
  pinMode(BUZZER_PIN, OUTPUT);
  digitalWrite(BUZZER_PIN, LOW); // evita flotar y dispararse solo (ver Seccion 8)

  attachInterrupt(digitalPinToInterrupt(FLOW_PIN), pulseCounter, FALLING);

  // Bus I2C unico: SDA=21, SCL=22, compartido por OLED + BME280 + BH1750
  Wire.begin(21, 22);

  if (display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    oledAvailable = true;
    Serial.println("[OK] OLED detectado");
  } else {
    Serial.println("[ERROR] OLED no responde");
  }

  if (bme.begin(0x76)) {
    bmeAvailable = true;
    Serial.println("[OK] BME280 detectado");
  } else {
    Serial.println("[ERROR] BME280 no responde. Se desactivan sus lecturas.");
  }

  if (lightMeter.begin()) {
    lightAvailable = true;
    Serial.println("[OK] BH1750 detectado");
  } else {
    Serial.println("[ERROR] BH1750 no responde. Se desactivan sus lecturas.");
  }

  if (oledAvailable) {
    display.clearDisplay();
    display.setTextColor(SSD1306_WHITE);
    display.setTextSize(1);
    display.setCursor(0, 0);
    display.println("Sistema Listo");
    display.println("Monitoreo hidrico");
    display.println("Sabana Centro");
    display.display();
  }

  setActuatorsForAlert(currentAlert);
}

void loop() {
  // El buzzer se actualiza en cada vuelta para reaccionar en tiempo real,
  // independientemente del ciclo de muestreo de 2s de los sensores.
  updateBuzzer();

  unsigned long currentMillis = millis();

  if (currentMillis - lastUpdate >= 2000) {
    lastUpdate = currentMillis;
    Serial.println("\n--- Nueva Iteracion ---");

    // 1. Caudal (formula YF-S201: f[Hz] = pulsos / periodo[s]; Q[L/min] = f / 7.5)
    noInterrupts();
    unsigned int tempPulses = pulseCount;
    pulseCount = 0;
    interrupts();
    float flowRate = tempPulses / 15.0; // = (tempPulses / 2.0) / 7.5

    // 2. Nivel de agua (ultrasonido)
    float dist = getDistanceCM();
    bool distValid = (dist > 0.0);
    float levelPct = distValid ? distanceToLevelPct(dist) : -1.0;
    Serial.printf("Ultrasonido: %.1f cm (%s)\n", dist, distValid ? "OK" : "SIN ECO");

    // 3. BME280: temperatura, humedad relativa y presion atmosferica
    float tempC = 0.0, hum = 0.0;
    float pres = 0.0;
    bool bmeValid = false;
    if (bmeAvailable) {
      tempC = bme.readTemperature();
      hum = bme.readHumidity();
      pres = bme.readPressure() / 100.0F; // Pa -> hPa
      bmeValid = !(isnan(tempC) || isnan(hum));
    }

    // 4. BH1750: radiacion solar / iluminancia real en lux
    float lux = 0.0;
    if (lightAvailable && lightMeter.measurementReady()) {
      lux = lightMeter.readLightLevel();
    }

    // 5. Evaporacion potencial (heuristica de fusion Temp+Humedad+Luz)
    float evapPotential = bmeValid ? estimateEvapPotential(tempC, hum, lux) : 0.0;

    // --------------------- Logica de fusion para la alerta -------------------
    int riskScore = 0;
    if (distValid) {
      if (levelPct < LEVEL_CRITICAL_PCT) riskScore += 3;
      else if (levelPct < LEVEL_WARNING_PCT) riskScore += 1;
    }
    if (evapPotential > EVAP_HIGH) riskScore += 2;
    else if (evapPotential > EVAP_MED) riskScore += 1;

    if (distValid && flowRate < FLOW_MIN_LMIN && levelPct < LEVEL_WARNING_PCT) riskScore += 1;

    if (bmeValid && tempC > TEMP_HEATWAVE_C && hum < HUM_CRITICAL_PCT) riskScore += 1;

    if (riskScore >= RISK_CRITICAL) currentAlert = ALERT_CRITICAL;
    else if (riskScore >= RISK_WARNING) currentAlert = ALERT_WARNING;
    else currentAlert = ALERT_NORMAL;

    setActuatorsForAlert(currentAlert);

    // --------------------------- Registro por Serial --------------------------
    Serial.printf("Nivel: %.1f%% | Caudal: %.2f L/min | Temp: %.1f C | Hum: %.1f %% | Pres: %.1f hPa | Lux: %.0f | EvapPot: %.2f | Riesgo: %d\n",
                  levelPct, flowRate, tempC, hum, pres, lux, evapPotential, riskScore);

    // ------------------------------ Render OLED -------------------------------
    if (oledAvailable) {
      display.clearDisplay();
      display.setCursor(0, 0);
      display.printf("Nivel: %s\n", distValid ? (String((int)levelPct) + " %").c_str() : "SIN ECO");
      display.printf("Caudal: %.1f L/m\n", flowRate);
      display.printf("T:%.1fC  H:%.0f%%\n", bmeValid ? tempC : 0.0, bmeValid ? hum : 0.0);
      display.printf("Pres: %.0f hPa\n", pres);
      display.printf("Luz: %.0f lx\n", lux);
      display.printf("EvapPot: %.1f\n", evapPotential);
      display.print("Estado: ");
      if (currentAlert == ALERT_NORMAL) display.println("NORMAL");
      else if (currentAlert == ALERT_WARNING) display.println("ALERTA");
      else display.println("CRITICO");
      display.display();
    }
  }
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

