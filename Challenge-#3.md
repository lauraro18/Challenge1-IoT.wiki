<html>
<body>
<!--StartFragment--><html><head></head><body><h1>IoT-HydroAlert: Challenge #3</h1>
<p><strong>Universidad de La Sabana, Facultad de Ingeniería (2026-2)</strong><br>
<strong>Integrantes:</strong> Andrés Felipe Azcona Gómez, Martín Polo Santini, Laura Sofía Rodríguez González <br>
<strong>Docente:</strong> Andrés Felipe Beltrán Pinzón</p>
<h2>Tabla de Contenido</h2>
<ul>
<li><strong><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#1-resumen-general">1. Resumen General</a></strong>
<ul>
<li><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#11-descripci%C3%B3n">1.1 Descripción</a></li>
<li><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#12-abstract-english">1.2 Abstract (English)</a></li>
<li><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#13-motivaci%C3%B3n-y-justificaci%C3%B3n">1.3 Motivación y Justificación</a></li>
<li><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#14-estado-del-proyecto-y-organizaci%C3%B3n-de-la-wiki">1.4 Estado del Proyecto y Organización de la Wiki</a></li>
</ul>
</li>
<li><strong><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#2-contexto-problem%C3%A1tica-y-objetivos">2. Contexto, Problemática y Objetivos</a></strong>
<ul>
<li><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#21-contexto-y-problem%C3%A1tica">2.1 Contexto y Problemática</a></li>
<li><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#22-qu%C3%A9-pide-el-reto">2.2 Qué Pide el Reto</a></li>
<li><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#23-objetivos">2.3 Objetivos</a></li>
</ul>
</li>
<li><strong><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#3-requerimientos-y-restricciones-de-dise%C3%B1o">3. Requerimientos y Restricciones de Diseño</a></strong>
<ul>
<li><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#31-qu%C3%A9-tiene-que-cumplir-el-sistema">3.1 Qué Tiene que Cumplir el Sistema</a></li>
<li><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#32-restricciones-de-dise%C3%B1o">3.2 Restricciones de Diseño</a></li>
<li><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#33-riesgos-y-mitigaci%C3%B3n">3.3 Riesgos y Mitigación</a></li>
</ul>
</li>
<li><strong><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#4-soluci%C3%B3n-propuesta-y-arquitectura">4. Solución Propuesta y Arquitectura</a></strong>
<ul>
<li><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#41-la-idea-en-pocas-palabras">4.1 La Idea en Pocas Palabras</a></li>
<li><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#42-diagrama-de-bloques">4.2 Diagrama de Bloques</a></li>
<li><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#43-c%C3%B3mo-viajan-los-datos">4.3 Cómo Viajan los Datos</a></li>
<li><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#44-seguridad">4.4 Seguridad</a></li>
<li><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#45-por-qu%C3%A9-estas-herramientas">4.5 Por Qué Estas Herramientas</a></li>
</ul>
</li>
<li><strong><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#5-dise%C3%B1o-detallado-por-m%C3%B3dulos">5. Diseño Detallado por Módulos</a></strong>
<ul>
<li><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#51-m%C3%B3dulo-1-nodo-esp32">5.1 Módulo 1: Nodo ESP32</a></li>
<li><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#52-m%C3%B3dulo-2-gateway-raspberry-pi">5.2 Módulo 2: Gateway (Raspberry Pi)</a></li>
<li><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#53-m%C3%B3dulo-3-nube-ubidots">5.3 Módulo 3: Nube (Ubidots)</a></li>
<li><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#54-m%C3%B3dulo-4-inteligencia-artificial">5.4 Módulo 4: Inteligencia Artificial</a></li>
<li><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#55-fusi%C3%B3n-de-se%C3%B1ales">5.5 Fusión de Señales</a></li>
<li><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#56-diagramas-uml">5.6 Diagramas UML</a></li>
<li><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#57-esquem%C3%A1tico-y-distribuci%C3%B3n-de-pines">5.7 Esquemático y Distribución de Pines</a></li>
<li><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#58-est%C3%A1ndares-de-ingenier%C3%ADa-aplicados">5.8 Estándares de Ingeniería Aplicados</a></li>
</ul>
</li>
<li><strong><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#6-implementaci%C3%B3n-del-prototipo">6. Implementación del Prototipo</a></strong>
<ul>
<li><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#61-c%C3%B3mo-lo-armamos">6.1 Cómo lo Armamos</a></li>
<li><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#62-simulaci%C3%B3n-en-wokwi">6.2 Simulación en Wokwi</a></li>
<li><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#63-problemas-que-tuvimos-al-integrar">6.3 Problemas que Tuvimos al Integrar</a></li>
</ul>
</li>
<li><strong><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#7-pruebas-resultados-y-an%C3%A1lisis">7. Pruebas, Resultados y Análisis</a></strong>
<ul>
<li><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#71-qu%C3%A9-quisimos-comprobar-y-c%C3%B3mo">7.1 Qué Quisimos Comprobar y Cómo</a></li>
<li><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#72-resumen-de-resultados">7.2 Resumen de Resultados</a></li>
<li><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#73-las-pruebas-una-por-una">7.3 Las Pruebas una por una</a></li>
<li><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#74-an%C3%A1lisis-de-resultados">7.4 Análisis de Resultados</a></li>
</ul>
</li>
<li><strong><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#8-autoevaluaci%C3%B3n-del-protocolo-de-pruebas">8. Autoevaluación del Protocolo de Pruebas</a></strong></li>
<li><strong><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#9-modelo-de-negocio-y-an%C3%A1lisis-econ%C3%B3mico">9. Modelo de Negocio y Análisis Económico</a></strong>
<ul>
<li><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#91-propuesta-de-valor-y-clientes">9.1 Propuesta de Valor y Clientes</a></li>
<li><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#92-costos-del-prototipo">9.2 Costos del Prototipo</a></li>
<li><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#93-escalabilidad-y-l%C3%ADmites">9.3 Escalabilidad y Límites</a></li>
</ul>
</li>
<li><strong><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#10-roles-y-contribuciones">10. Roles y Contribuciones</a></strong></li>
<li><strong><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#11-conclusiones-retos-y-trabajo-futuro">11. Conclusiones, Retos y Trabajo Futuro</a></strong>
<ul>
<li><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#111-qu%C3%A9-cambi%C3%B3-respecto-al-challenge-2">11.1 Qué Cambió Respecto al Challenge #2</a></li>
<li><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#112-conclusiones">11.2 Conclusiones</a></li>
<li><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#113-retos-que-tuvimos">11.3 Retos que Tuvimos</a></li>
<li><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#114-trabajo-futuro">11.4 Trabajo Futuro</a></li>
</ul>
</li>
<li><strong><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#12-declaraci%C3%B3n-del-uso-de-inteligencia-artificial">12. Declaración del Uso de Inteligencia Artificial</a></strong>
<ul>
<li><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#121-ia-consultada-para-desarrollar-el-proyecto">12.1 IA Consultada para Desarrollar el Proyecto</a></li>
<li><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#122-qu%C3%A9-hizo-la-ia-y-qu%C3%A9-hicimos-nosotros">12.2 Qué Hizo la IA y Qué Hicimos Nosotros</a></li>
<li><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#123-c%C3%B3mo-validamos-lo-que-dijo-la-ia">12.3 Cómo Validamos lo que Dijo la IA</a></li>
<li><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#124-ia-generativa-dentro-del-producto">12.4 IA Generativa dentro del Producto</a></li>
</ul>
</li>
<li><strong><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#13-video-anexos-y-referencias">13. Video, Anexos y Referencias</a></strong>
<ul>
<li><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#131-video-de-validaci%C3%B3n">13.1 Video de Validación</a></li>
<li><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#132-anexos">13.2 Anexos</a></li>
<li><a href="https://claude.ai/chat/1ce1f464-4a59-8567-814f-23952e856daa#133-referencias">13.3 Referencias</a></li>
</ul>
</li>
</ul>
<hr>

# 1. Resumen General

## 1.1 Descripción

**IoT-HydroAlert** es un sistema de bajo costo para vigilar el agua de tanques y reservorios en Sabana Centro (Cundinamarca) y avisar a tiempo cuando hay riesgo de que se acabe. En el Challenge #2 armamos un nodo con ESP32 que mide el nivel y el caudal del agua, junto con la temperatura, la humedad, la presión y la luz, y que avisa en el sitio con una pantalla, unas luces y un buzzer, además de un tablero web propio.

En este Challenge #3 llevamos ese nodo a un sistema completo. Ahora el ESP32 manda sus datos por **MQTT** a un **Gateway** hecho con una **Raspberry Pi**, que los guarda en **SQLite**, calcula promedios, la rapidez con que baja el nivel y un estado de riesgo, y los reenvía por MQTT a **Ubidots**, una plataforma en la nube donde las autoridades ven un tablero global desde cualquier parte de Colombia. También sumamos un **módulo de Inteligencia Artificial** que lee el histórico y escribe una recomendación para quien tiene que decidir. Tanto el tablero local como el global piden usuario y contraseña.

Algo que tuvimos claro desde el diseño: la alarma del sitio tiene que sonar aunque se caigan el WiFi, el Gateway, internet o la IA. La nube y la IA ayudan a decidir, pero la alarma nunca depende de ellas.

## 1.2 Abstract (English)

**IoT-HydroAlert** is a low-cost IoT system for monitoring water reservoirs and issuing early warnings of water shortage in the Sabana Centro region (Cundinamarca, Colombia), an area strongly affected by the 2026 El Niño phenomenon. An ESP32 node measures water level, water flow, temperature, humidity, pressure and illuminance, and runs sensing and publishing in tasks independent from the main thread. Local alerts are provided by an OLED display, LEDs and a buzzer that can be silenced with a push button or from a login-protected embedded web dashboard.

The node publishes its data over MQTT to a Raspberry Pi gateway running a Mosquitto broker. The gateway stores every reading in a SQLite database, computes moving averages, the water level drop rate and a sensor-fusion risk state, and forwards the results over MQTT to the Ubidots cloud platform, where authorized users can reach a global dashboard from anywhere in Colombia. In addition, an Artificial Intelligence module queries the stored history and calls a generative AI API to produce a prediction and a recommendation for local authorities. The validation covers sensor accuracy, end-to-end latency, alert generation under a simulated drought, access control, recovery from Wi-Fi and broker failures, and the consistency of the AI recommendations.

## 1.3 Motivación y Justificación

En 2026 El Niño llegó antes de lo esperado. Según el Ministerio de Ambiente llueve menos y se evapora más agua [1], y la CAR identificó 20 municipios de Cundinamarca en riesgo extremo de desabastecimiento [2]. Las autoridades ya ordenaron planes de contingencia que necesitan monitoreo continuo [4], pero en muchas veredas el control del agua depende de que alguien vaya a mirar el tanque.

Un tanque bajo no es lo mismo que un tanque bajo con mucho calor y poca reposición. Cruzar el nivel y el caudal con el clima permite anticipar el problema en lugar de reaccionar cuando ya ocurrió. Y para que la información sirva tiene que llegar a quien decide: a la comunidad, en el sitio, y a las autoridades, a distancia. Por eso la solución tiene tres capas que se complementan: un nodo que avisa sin depender de nada, un Gateway que guarda y procesa los datos (y sigue funcionando sin internet) y una plataforma en la nube con una IA que ayuda a interpretar el histórico.

## 1.4 Estado del Proyecto y Organización de la Wiki

Esta tabla resume qué quedó funcionando al momento de la entrega, para que quede claro qué está probado y qué no.

| Componente | Estado |
|---|---|
| Nodo ESP32 con sensores, OLED, LEDs y buzzer (del Challenge #2) | |
| Medición y publicación en tareas independientes (FreeRTOS e ISR) | |
| Pulsador para silenciar la alarma y tablero local con login | |
| MQTT del ESP32 a Mosquitto, y almacenamiento en SQLite | |
| Procesamiento en el Gateway (promedios, tasa de descenso, fusión) | |
| Publicación a Ubidots, tablero global, notificaciones y acceso restringido | |
| Módulo de IA | |
| Pruebas y resultados | |

La wiki sigue el orden del diseño: primero el problema, los objetivos y los requerimientos (secciones 2 y 3), luego la solución y el diseño de cada módulo (4 y 5), después cómo lo construimos y lo probamos (6 y 7), y al final la autoevaluación, el modelo de negocio, los roles, las conclusiones, la declaración de uso de IA y los anexos (8 a 13).

---

# 2. Contexto, Problemática y Objetivos

## 2.1 Contexto y Problemática

El Gobierno Nacional y el IDEAM confirmaron este año el inicio anticipado de El Niño [1]. En la Sabana de Bogotá eso significa menos lluvia en las cuencas que abastecen el agua y más evaporación por la radiación solar. La CAR identificó 20 municipios en riesgo extremo de desabastecimiento e incendios forestales porque sus fuentes superficiales y reservorios se están agotando [2]. En Sabana Centro la situación se agrava porque la industria y los distritos de riego presionan los caudales de los ríos, y las autoridades de Bogotá identificaron 16 escenarios de riesgo crítico, entre ellos el desabastecimiento de agua potable y la caída de los niveles de los embalses [3]. Por eso se ordenaron planes de contingencia que dependen de un monitoreo hidrometeorológico continuo [4].

El problema que vemos es que faltan herramientas comunitarias que crucen al mismo tiempo variables del agua (nivel y caudal) con variables del clima (temperatura, humedad, presión y radiación). Sin ese cruce es difícil detectar, por ejemplo, un descenso muy rápido del nivel con calor extremo. Además, las autoridades necesitan dos cosas: saber en tiempo real qué pasa en cada punto crítico sin ir hasta allá, y tener ayuda para interpretar los datos y decidir cuántas horas de agua quedan o si hay que racionar ya.

## 2.2 Qué Pide el Reto

Con nuestras palabras, el reto pide un sistema que:

- mida nivel y/o caudal del agua, evaporación potencial y variables del clima, y las combine con lógica de fusión para generar alertas válidas;
- avise **en el sitio** con una alarma física y con las variables visibles en el mismo dispositivo;
- tenga un **tablero local** en un servidor web embebido, conectado a la WLAN de las autoridades, y un **tablero global** en una plataforma IoT en la nube, ambos solo para usuarios autorizados;
- muestre el valor actual, un histórico reciente y las alertas, y permita desactivar las alarmas físicas;
- envíe los datos por **MQTT** del dispositivo a un **Gateway** (Raspberry Pi), donde se guarden en una base de datos y se procesen, y luego por MQTT a la nube;
- incluya un **módulo de IA** que haga predicción, detección de anomalías o recomendación;
- ejecute la medición y la transmisión en ISR o hilos independientes del hilo principal.

La pregunta guía es: *¿cómo diseñar un sistema IoT que mida y analice en tiempo real el nivel y/o caudal del agua, la evaporación potencial y las variables meteorológicas en Sabana Centro, que combine varias señales críticas con lógica de fusión para generar alertas válidas y emita alertas tempranas en el sitio y en un tablero local y global para las autoridades?*

## 2.3 Objetivos

**Objetivo general.** Desarrollar un prototipo funcional de un sistema IoT de bajo costo que monitoree el nivel y el caudal del agua junto con variables del clima, genere alertas por fusión de señales y las publique en el sitio, en un tablero local y en un tablero global, con almacenamiento en un Gateway y un módulo de IA que apoye las decisiones de las autoridades de Sabana Centro.

| # | Objetivo específico | Meta que se puede medir | Dónde se valida |
|---|---|---|---|
| 1 | Medir nivel y caudal con un error aceptable | Error menor al 5 % frente a una referencia | Prueba P1 |
| 2 | Medir y publicar en tareas independientes del hilo principal | Tareas FreeRTOS e ISR funcionando | Secciones 5.1 y 7 |
| 3 | Transmitir por MQTT del ESP32 al Gateway y a la nube, y guardar en SQLite | Dato visible en Ubidots en menos de 10 s | Prueba P2 |
| 4 | Generar alertas por fusión de señales, en el sitio y de forma remota | Alarma y notificación ante una sequía simulada, sin falsos positivos ni negativos en la matriz | Pruebas P3 y P4 |
| 5 | Restringir el acceso de los tableros a usuarios autorizados | Rechazo de todo acceso sin credenciales | Prueba P5 |
| 6 | Seguir funcionando y sin perder datos ante caídas del WiFi o del broker | Recuperación automática sin pérdida de datos | Prueba P6 |
| 7 | Integrar un módulo de IA con recomendaciones coherentes | Recomendación coherente con los datos | Prueba P7 |
| 8 | Documentar diseño, pruebas y resultados con el rol de cada integrante | Wiki completa y video de validación | Secciones 10 a 13 |

---

# 3. Requerimientos y Restricciones de Diseño

## 3.1 Qué Tiene que Cumplir el Sistema

Armamos esta tabla con lo que exige el enunciado y dónde lo resolvemos. La última columna se completa al final con lo que de verdad quedó funcionando.

| # | Requisito | Cómo lo resolvemos | Sección | Estado |
|---|---|---|---|---|
| R1 | ESP32 como dispositivo y Raspberry Pi como Gateway | ESP32 DevKit en el nodo y Raspberry Pi como Gateway | 4 y 5 | |
| R2 | Medición y transmisión en ISR o hilos independientes | `sensingTask` (FreeRTOS, núcleo 0), ISR del caudalímetro y tarea de MQTT | 5.1 | |
| R3 | Nivel, caudal, evaporación potencial y variables del clima | HC-SR04, YF-S201, BME280 y BH1750 | 5.1 | |
| R4 | Fusión de señales para alertas válidas | `riskScore` en el ESP32 y fusión con tendencia en el Gateway | 5.5 | |
| R5 | Alarma física y variables visibles en el dispositivo | OLED, LED verde, LED rojo y buzzer | 5.1 | |
| R6 | Desactivar la alarma física | Pulsador en el nodo y botón en el tablero local | 5.1 | |
| R7 | Tablero local en servidor embebido, con acceso restringido | `WebServer` del ESP32 con usuario y contraseña, en la WLAN | 5.1 | |
| R8 | MQTT del dispositivo al Gateway | Mosquitto en la Raspberry Pi con usuario y contraseña | 4.3 y 5.2 | |
| R9 | Base de datos y procesamiento en el Gateway | SQLite, promedios, tasa de descenso y fusión | 5.2 | |
| R10 | MQTT del Gateway a la nube y tablero global restringido | Publicación a Ubidots y dashboard con usuarios | 5.3 | |
| R11 | Valor actual, histórico, alertas y notificaciones | Widgets de Ubidots, gráfica en el tablero local y eventos | 5.1 y 5.3 | |
| R12 | Módulo de IA justificado | Módulo en el Gateway que lee SQLite y llama a una API generativa | 5.4 | |
| R13 | Video de máximo 5 minutos con todos en cámara | Sección 13 | 13 | |
| R14 | Declaración de uso de IA con enlaces o prompts | Sección 12 | 12 | |

Además de lo que pide el enunciado, nos pusimos requisitos propios: error de nivel y caudal menor al 5 %, menos de 10 s entre la medición y Ubidots, alarma local que funcione sin red, reenvío de datos tras una caída (sin perderlos), ningún acceso sin credenciales, y claves y tokens fuera del repositorio.

## 3.2 Restricciones de Diseño

**Técnicas.** El ESP32 tiene poca memoria y trabaja a 3,3 V, así que no conviene cargarlo con el histórico largo ni con la IA; esas tareas las movimos al Gateway. El HC-SR04 entrega 5 V en el pin ECHO, y como los GPIO del ESP32 no toleran 5 V, hay que protegerlo con un divisor de tensión (algo que ya habíamos resuelto en el Challenge #1).. Además, el ultrasónico tiene ruido y el caudalímetro cuenta pulsos, así que ambas señales se filtran antes de decidir.

**Económicas.** Tiene que ser de bajo costo. El nodo del Challenge #2 costó cerca de $134.470 COP; ahora se suma el Gateway y se usan planes gratuitos o baratos de Ubidots y de la API de IA (sección 9).

**Regulatorias.** El sistema mide agua y clima, no datos de personas. Aun así, los usuarios de los tableros tienen correo y contraseña, y por eso aplica la Ley 1581 de 2012 de protección de datos personales [23]: solo guardamos lo necesario y no lo publicamos. Los equipos usan la banda libre de 2,4 GHz del WiFi. A la API de IA solo le mandamos números del tanque.

**De espacio y despliegue.** El nodo debe ir en una caja pequeña cerca del tanque, protegido de las salpicaduras y con WiFi y energía. Nuestra carcasa no tiene certificación IP; para un despliegue real habría que usar una caja con índice IP adecuado [9] y un sensor ultrasónico a prueba de agua, como el JSN-SR04T.

**De escalabilidad.** Los tópicos MQTT llevan el nombre del nodo (`hydroalert/{nodo}/...`), así que se pueden sumar nodos al mismo Gateway sin cambiar el código. En las pruebas usamos un solo nodo.

**De tiempo.** El plan tuvo cinco semanas, con el prototipo congelado el 13 de noviembre y la entrega el 16. Por eso priorizamos tener el flujo completo funcionando antes de pulir detalles como TLS.

**De seguridad.** Nadie que esté en la misma red WiFi debería poder ver ni comandar el sistema sin credenciales. Eso cubre el broker, el tablero local y Ubidots. El cifrado TLS es una mejora si alcanza el tiempo.

## 3.3 Riesgos y Mitigación

Estos riesgos los identificamos en el plan de trabajo y los fuimos revisando.

| Riesgo | Probabilidad | Mitigación | Qué pasó |
|---|---|---|---|
| Sensores no disponibles a tiempo | Media | Validar con el docente el 30/10, usar sustitutos (BH1750 como aproximación de la radiación) y simular en Wokwi | |
| Fallas de WiFi o del broker durante la demo | Media | Hotspot de respaldo, buffer local en el ESP32 y video de respaldo | |
| Límites del plan gratuito de Ubidots o de la API de IA | Media | Limitar la frecuencia, guardar respuestas de IA en caché y tener un modelo alterno | |
| Ruido en el ultrasónico y en el caudal | Alta | Filtro de mediana o media móvil y calibración documentada | |
| Retraso en la wiki | Alta | Documentar por fase y no al final; revisión cruzada el 15/11 | |
| Credenciales expuestas en el repositorio | Media | `.env` en `.gitignore` y no subir API keys | |

---

# 4. Solución Propuesta y Arquitectura

## 4.1 La Idea en Pocas Palabras

Repartimos el trabajo en capas para que cada una haga lo que mejor sabe hacer. El **nodo ESP32** mide, decide el estado de riesgo y avisa en el sitio; es lo único que tiene que funcionar para que suene la alarma. El **Gateway** (Raspberry Pi) guarda todos los datos y calcula lo que un microcontrolador pequeño no debería calcular, como las tendencias del histórico, y hace de puente hacia la nube. La **nube** (Ubidots) deja ver todo desde cualquier lugar, con usuarios y notificaciones. Y la **IA** convierte el histórico en una recomendación en lenguaje claro.

De esa idea salieron los criterios que usamos para decidir: lo crítico se decide en el borde, no se pierden datos si algo se cae, cada capa pide credenciales, y la IA aconseja pero nunca controla la alarma. Además preferimos herramientas gratuitas y bien documentadas (Mosquitto, SQLite y Python).

## 4.2 Diagrama de Bloques

```mermaid
flowchart LR
  subgraph NODO["Nodo IoT (ESP32)"]
    S1["HC-SR04\n(nivel)"]
    S2["YF-S201\n(caudal, ISR)"]
    S3["BME280\n(T, HR, presión)"]
    S4["BH1750\n(luz)"]
    ESP["ESP32\nsensingTask + riskScore"]
    ACT["OLED, LEDs, buzzer\ny pulsador"]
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
    PROC["Procesamiento:\npromedios, tasa de descenso,\nfusión"]
    IA["Módulo de IA"]
    PUB["Publicador a Ubidots"]
    MQ --> SUB --> DB
    DB --> PROC --> PUB
    DB --> IA --> PUB
  end
  subgraph CLOUD["Nube"]
    UB["Ubidots\n(tablero global, eventos)"]
    API["API de IA generativa"]
  end
  ESP -- "MQTT\nusuario y contraseña" --> MQ
  PUB -- "MQTT" --> UB
  IA -. "HTTPS" .-> API
  AUT(["Autoridades"]) --> WEB
  AUT --> UB
```

| Bloque | Qué hace | Qué pasa si falla |
|---|---|---|
| Nodo ESP32 | Mide, calcula el riesgo, activa la alarma, sirve el tablero local y publica por MQTT | Es el único que protege en el sitio; si falla, no hay alarma |
| Mosquitto (RPi) | Recibe los mensajes del nodo y los entrega al suscriptor | El nodo guarda las lecturas en un buffer y las reenvía al reconectar |
| Suscriptor y SQLite | Guarda cada lectura con su hora | No se guardan datos nuevos, pero la alarma local sigue |
| Procesamiento | Calcula promedios, tasa de descenso y fusión con tendencia | El nodo sigue calculando su propio estado |
| Publicador a Ubidots | Reenvía datos y estado a la nube | Los datos quedan en SQLite y se reenvían al volver internet |
| Ubidots | Tablero global, notificaciones y usuarios | Se pierde la vista remota, no la alarma local ni el histórico |
| Módulo de IA | Genera predicción y recomendación | Se muestra una recomendación por reglas fijas (plan B) |

## 4.3 Cómo Viajan los Datos

El nodo mide cada 500 ms, filtra y calcula su estado de riesgo. Cada 5 s publica una lectura por MQTT al Gateway, y publica de inmediato cuando cambia el estado. El suscriptor del Gateway recibe el mensaje, lo valida y lo guarda en SQLite. Con lo guardado se calculan los promedios, la tasa de descenso y el estado con tendencia, y el publicador envía las variables a Ubidots, junto con el estado y las alertas. Cada cierto tiempo el módulo de IA lee el histórico, arma un resumen de números, consulta la API generativa y guarda la recomendación. Al final, Ubidots muestra el tablero global y dispara las notificaciones, y el tablero local del ESP32 muestra su propio estado.

Usamos **MQTT** porque es un protocolo liviano pensado para dispositivos con pocos recursos, funciona con publicación y suscripción, y el reto lo pide en los dos tramos [5]. Usamos **Mosquitto** porque es el broker de código abierto más usado, corre bien en una Raspberry Pi y soporta usuarios, ACL y TLS [12].

Estos son los tópicos que definimos.

| Tópico | Quién publica | Contenido | QoS | Retain |
|---|---|---|---|---|
| `hydroalert/{nodo}/telemetria` | ESP32 | Lectura completa en JSON, cada 5 s | 1 | No |
| `hydroalert/{nodo}/estado` | ESP32 | `online` u `offline` (con *Last Will*) | 1 | Sí |
| `hydroalert/{nodo}/alerta` | ESP32 | Cambio de estado de riesgo y su causa | 1 | No |
| `hydroalert/{nodo}/cmd` | Gateway | Comandos al nodo (por ejemplo, silenciar) | 1 | No |
| `hydroalert/gateway/ia` | Gateway | Última recomendación de la IA | 1 | Sí |

Ejemplo de mensaje de telemetría:

```json
{
  "nodo": "tanque01",
  "ts": 1763000000,
  "nivel_cm": 7.4,
  "nivel_pct": 51.1,
  "caudal_lmin": 1.8,
  "flow_on": true,
  "temp_c": 27.3,
  "hr_pct": 24.0,
  "presion_hpa": 748.2,
  "lux": 52000,
  "evap": 4.6,
  "score": 3,
  "estado": "WARNING",
  "fallo_nivel": false,
  "silenciada": false
}
```

Las decisiones que tomamos con MQTT fueron estas. Usamos **QoS 1** en lo que no se debe perder: con QoS 0 se perderían lecturas cuando el WiFi falla, y QoS 2 es más pesado para un microcontrolador y no hace falta porque el Gateway descarta duplicados con una clave única (nodo y hora). Usamos **Last Will** para que el broker publique `offline` si el nodo se cae sin avisar, así el Gateway y Ubidots saben si está vivo. Usamos **retain** solo en el estado y en la recomendación de IA, para que quien se conecte vea el último valor de una vez. Para la hora, el ESP32 se sincroniza por NTP, y si no hay internet el Gateway pone su propia hora al recibir el mensaje. Por último, cada usuario tiene una ACL: el nodo solo puede publicar en `hydroalert/tanque01/#`, y el Gateway puede leer todo y publicar en `cmd` e `ia`.

## 4.4 Seguridad

| Capa | Mecanismo | Estado |
|---|---|---|
| Broker Mosquitto | `allow_anonymous false`, archivo de contraseñas y ACL por usuario | |
| Cifrado MQTT | TLS en el puerto 8883 con certificado autofirmado, si alcanza el tiempo [8] | |
| Tablero local (ESP32) | HTTP Basic [6]; sin credenciales no se entrega ni la página ni la API | |
| Ubidots | Usuarios de solo lectura para las autoridades; el token del dispositivo no se comparte | |
| Secretos | Claves y tokens en `.env` (Gateway) y `secrets.h` (ESP32), fuera del repositorio | |
| API de IA | La clave vive solo en el Gateway y al modelo solo le llegan números del tanque | |

Con HTTP Basic las credenciales viajan codificadas pero no cifradas, así que en una red real habría que usar HTTPS. Lo dejamos como limitación y trabajo futuro.

## 4.5 Por Qué Estas Herramientas

| Decisión | Alternativas que miramos | Por qué elegimos esta |
|---|---|---|
| Mosquitto en una Raspberry Pi | Broker en la nube, EMQX | Cumple el reto, funciona sin internet, es gratis y liviano |
| SQLite | MySQL, PostgreSQL, InfluxDB | No necesita servidor, es un solo archivo y el reto lo recomienda |
| Python en el Gateway | Node-RED, Node.js | Lo conocemos, tiene `paho-mqtt` y `sqlite3` y es fácil de documentar |
| Ubidots | ThingsBoard, Adafruit IO | El reto lo recomienda y soporta MQTT, notificaciones y usuarios |
| IA generativa por API | Modelo pequeño local | Da recomendaciones en lenguaje natural sin cargar la Raspberry Pi |
| Fusión en el nodo y en el Gateway | Solo en el Gateway | La alarma no depende de la red, y el Gateway suma la tendencia del histórico |

---

# 5. Diseño Detallado por Módulos

En esta sección separamos lo que ya teníamos y está probado del Challenge #2 (el nodo) de lo nuevo del Challenge #3. Lo nuevo está explicado como lo diseñamos.

## 5.1 Módulo 1: Nodo ESP32

**Lo que conservamos del Challenge #2.** El nodo sigue midiendo el nivel con el HC-SR04 [19], y lo pasa a porcentaje con la fórmula

$$ \text{nivel}\,\% = \frac{12 - d}{12 - 3}\times 100 $$

donde $d$ es la distancia en cm al agua, con el tanque vacío a 12 cm y lleno a 3 cm. El caudal lo mide el YF-S201 [18] con una ISR (`IRAM_ATTR`) que cuenta pulsos y se actualiza cada segundo. El BME280 [17] da temperatura, humedad y presión, y el BH1750 la iluminancia. Con eso se calcula un índice de evaporación potencial,

$$ E = 0{,}5 \cdot \min\!\left(\frac{lux}{100000},\,1\right)\cdot (T+5)\cdot \frac{100 - HR}{100} $$

que es una fórmula heurística nuestra, no Penman-Monteith. Para decidir el estado usamos el `riskScore` (sección 5.5) con histéresis de 1,0 cm y una confirmación de 3 s antes de cambiar de estado. Si el HC-SR04 no devuelve eco durante 6 evaluaciones seguidas, el nodo marca fallo del sensor y registra el evento. Todo corre sobre FreeRTOS [16] y el núcleo Arduino del ESP32 [15]: `sensingTask` en el núcleo 0 (lee cada 500 ms) y el `loop()` en el núcleo 1 atendiendo web, OLED y actuadores, con un mutex (`dataMutex`) para proteger las variables compartidas. Los umbrales se guardan en `Preferences`.

**Lo que cambia en el Challenge #3.**

| Aspecto | Challenge #2 | Challenge #3 |
|---|---|---|
| Red | Access Point propio (`HydroAlert-WIFI`) | Cliente de la WLAN, con reconexión automática |
| Comunicación | Solo HTTP local | HTTP local y MQTT al Gateway |
| Tablero | Sin autenticación | Usuario y contraseña (HTTP Basic) |
| Silenciar la alarma | Botón en el tablero (`/api/mute`) | Botón en el tablero y pulsador físico |
| Sin conexión | No aplica | Buffer local de lecturas para reenviar al reconectar |

```mermaid
flowchart TB
  subgraph C0["Núcleo 0"]
    ST["sensingTask\nlee sensores cada 500 ms\ncalcula riskScore"]
    MT["mqttTask\npublica telemetría cada 5 s\nbuffer y reconexión"]
  end
  subgraph C1["Núcleo 1"]
    LP["loop()\nservidor web con login\nOLED, LEDs y buzzer\npulsador"]
  end
  ISR["ISR del YF-S201\ncuenta pulsos"]
  ISR --> ST
  ST -- "dataMutex" --> MT
  ST -- "dataMutex" --> LP
```

La ISR solo suma un contador, lo más corto posible. `sensingTask` lee, filtra y calcula el estado, y ahí se decide toda la alarma sin depender de la red. La tarea de MQTT toma una copia de los datos (con el mutex) y los publica; si el broker no responde, guarda las lecturas en un buffer circular y reintenta con espera creciente, sin frenar la medición. El `loop()` atiende el servidor web, la pantalla, los actuadores y el pulsador.

**Pulsador.** Va entre un pin y GND con `INPUT_PULLUP` y un antirrebote de 50 ms. Hace lo mismo que el botón del tablero (la variable `muted` del firmware): silencia el buzzer, que solo suena en estado CRITICAL. Silenciar apaga solo el sonido; el LED rojo y la pantalla siguen mostrando el estado para que el aviso visual no se pierda.

**Tablero local con acceso restringido.** Es el servidor web del ESP32. Cada ruta (`/`, `/api/status`, `/api/history`, `/api/config`, `/api/mute`, `/api/test`) revisa las credenciales con la autenticación HTTP Basic de la librería, y si no llegan o son incorrectas responde `401 Unauthorized` sin entregar datos. El usuario y la contraseña están en `secrets.h`, que no se sube al repositorio. El tablero muestra el valor actual de cada variable, el estado, el histórico reciente (180 muestras, unos 15 min), los eventos y la última recomendación de la IA.

**Filtrado.** Para reducir el ruido del ultrasónico y del caudalímetro se promedian varias lecturas antes de decidir.

## 5.2 Módulo 2: Gateway (Raspberry Pi)

**Broker Mosquitto.** Lo configuramos sin acceso anónimo, con archivo de contraseñas, ACL y persistencia:

```conf
# Sin acceso anónimo: todo cliente se autentica
allow_anonymous false
password_file /etc/mosquitto/passwd
acl_file /etc/mosquitto/acl

# Listener sin cifrar (pruebas en la red local)
listener 1883

# Listener cifrado (si se logra configurar TLS)
# listener 8883
# cafile   /etc/mosquitto/certs/ca.crt
# certfile /etc/mosquitto/certs/server.crt
# keyfile  /etc/mosquitto/certs/server.key

# Persistencia de mensajes y sesiones
persistence true
persistence_location /var/lib/mosquitto/
```

Y los permisos por usuario:

```conf
user esp32_tanque01
topic write hydroalert/tanque01/#
topic read  hydroalert/tanque01/cmd

user gateway
topic readwrite hydroalert/#
```

Los usuarios se crean con `mosquitto_passwd`, que guarda la contraseña como hash.

**Software.** El Gateway son pocos archivos de Python: `config.py` lee la configuración y los secretos desde `.env`; `subscriber.py` se suscribe a los tópicos del nodo, valida el JSON y guarda en SQLite; `processor.py` calcula promedios, tasa de descenso, tiempo a nivel crítico y fusión; `ubidots_pub.py` publica a la nube; `ia_module.py` arma el resumen, llama a la API y valida la respuesta; y `db.py` crea las tablas y hace las consultas. Todo corre como servicios de `systemd` para que arranque solo y se reinicie si falla.

**Base de datos.** SQLite [13] tiene cuatro tablas: `lecturas` (cada mensaje del nodo), `eventos` (cambios de estado, fallos y caídas), `agregados` (promedios y tendencia) e `ia` (resúmenes y respuestas de la IA). La clave única de `lecturas` es el nodo más la hora, para que un mensaje repetido por el QoS 1 no se guarde dos veces.

```sql
CREATE TABLE IF NOT EXISTS lecturas (
  id            INTEGER PRIMARY KEY AUTOINCREMENT,
  nodo          TEXT    NOT NULL,
  ts            INTEGER NOT NULL,      -- segundos Unix de la medición
  recibido_ts   INTEGER NOT NULL,      -- cuándo llegó al Gateway
  nivel_cm      REAL, nivel_pct REAL,
  caudal_lmin   REAL, flow_on INTEGER,
  temp_c REAL, hr_pct REAL, presion_hpa REAL, lux REAL, evap REAL,
  score INTEGER, estado TEXT,
  fallo_nivel INTEGER, silenciada INTEGER,
  UNIQUE (nodo, ts)                    -- evita duplicados con QoS 1
);

CREATE TABLE IF NOT EXISTS eventos (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  nodo TEXT NOT NULL, ts INTEGER NOT NULL,
  tipo TEXT NOT NULL,                  -- CAMBIO_ESTADO, FALLO_SENSOR, NODO_OFFLINE...
  estado_anterior TEXT, estado_nuevo TEXT, detalle TEXT
);

CREATE TABLE IF NOT EXISTS agregados (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  nodo TEXT NOT NULL, ts INTEGER NOT NULL, ventana_min INTEGER NOT NULL,
  nivel_prom REAL, caudal_prom REAL, temp_prom REAL, hr_prom REAL, evap_prom REAL,
  tasa_descenso_pct_h REAL,            -- % de nivel por hora (positivo = baja)
  horas_a_critico REAL,                -- NULL si el nivel no baja
  score_gw INTEGER, estado_gw TEXT
);

CREATE TABLE IF NOT EXISTS ia (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  nodo TEXT NOT NULL, ts INTEGER NOT NULL,
  resumen_json TEXT, respuesta_json TEXT,
  valida INTEGER,                      -- 1 si pasó la validación
  fuente TEXT,                         -- 'LLM' o 'REGLAS'
  latencia_ms INTEGER
);

CREATE INDEX IF NOT EXISTS idx_lecturas_nodo_ts ON lecturas(nodo, ts);
```

Activamos el modo WAL (`PRAGMA journal_mode=WAL;`) para que el suscriptor pueda escribir mientras otros procesos leen.

**Procesamiento local.** Cada minuto se calcula el promedio de cada variable en ventanas de 1, 5 y 15 minutos, que sirven para suavizar el ruido antes de mandar datos a la nube. Para la **tasa de descenso** tomamos las lecturas de los últimos 30 minutos (nivel en porcentaje contra tiempo en horas) y ajustamos una recta por mínimos cuadrados. La pendiente, cambiada de signo, es la tasa en % por hora, y si es positiva el tanque se está vaciando:

$$ \text{tasa} = -\,\frac{\sum (t_i-\bar t)(n_i-\bar n)}{\sum (t_i-\bar t)^2}\ \ [\%/\text{h}] $$

Usamos una recta y no la diferencia entre dos puntos porque el ruido del ultrasónico puede dar una pendiente falsa con apenas dos lecturas. Con esa tasa estimamos cuánto falta para llegar al umbral crítico (9,3 cm, que equivale a 30 % de nivel):

$$ t_{crítico} = \frac{n_{actual} - 30\,\%}{\text{tasa}}\ \ [\text{h}] $$

Si la tasa es cero o negativa (el nivel sube o está estable) no se calcula. Esta estimación supone un consumo constante, así que es una aproximación y no una garantía. El código base es corto:

```python
def tasa_descenso(puntos):
    """puntos: lista de (t_horas, nivel_pct). Devuelve % por hora (positivo = baja)."""
    n = len(puntos)
    if n < 5:
        return None                      # pocos datos para ajustar
    t_med = sum(t for t, _ in puntos) / n
    y_med = sum(y for _, y in puntos) / n
    num = sum((t - t_med) * (y - y_med) for t, y in puntos)
    den = sum((t - t_med) ** 2 for t, _ in puntos)
    if den == 0:
        return None
    return -(num / den)
```

## 5.3 Módulo 3: Nube (Ubidots)

El Gateway se conecta al broker MQTT de Ubidots [14]:

| Parámetro | Valor |
|---|---|
| Servidor | `industrial.api.ubidots.com` |
| Puerto | 1883 (sin cifrar) o 8883 (TLS) |
| Usuario | El *token* de Ubidots |
| Contraseña | Vacía |
| Tópico | `/v1.6/devices/{etiqueta-del-dispositivo}` |

Ejemplo de lo que se envía a `/v1.6/devices/hydroalert-tanque01`:

```json
{
  "nivel-pct":   {"value": 51.1, "timestamp": 1763000000000},
  "caudal-lmin": {"value": 1.8},
  "tasa-descenso": {"value": 4.2},
  "estado": {"value": 1, "context": {"texto": "WARNING"}}
}
```

El token **nunca se sube al repositorio**; vive en el `.env` del Gateway. Las variables del dispositivo son: `nivel-pct` y `nivel-cm`, `caudal-lmin`, `temperatura`, `humedad`, `presion`, `luz`, `evaporacion`, `tasa-descenso`, `horas-a-critico`, `estado` (0 NORMAL, 1 WARNING, 2 CRITICAL, con el texto en el contexto), `estado-gw` (el estado calculado por el Gateway), `nodo-online`, `silenciada` e `ia-recomendacion` (el texto va en el contexto).

El tablero tiene el nivel actual, un indicador del estado, gráficas del histórico (nivel, caudal, temperatura y humedad), la tasa de descenso, el tiempo a nivel crítico, el estado del nodo y la recomendación de la IA. Las notificaciones salen de un *evento* de Ubidots que se dispara cuando `estado` pasa a 1 o a 2 y avisa por correo. El acceso se restringe compartiendo el tablero solo con usuarios autorizados de solo lectura. Como el plan gratuito limita la frecuencia de publicación, el Gateway envía cada cierto tiempo y también cuando cambia el estado. Y si Ubidots no está disponible, los datos siguen guardándose en SQLite y el tablero local sigue funcionando.

## 5.4 Módulo 4: Inteligencia Artificial

**Por qué IA.** La fusión por reglas dice en qué estado está el tanque, pero no responde lo que se preguntan las autoridades: ¿cuánto tiempo de agua queda?, ¿qué conviene hacer ahora? La IA convierte los números del histórico en una predicción y una recomendación en lenguaje claro, y combina varias variables a la vez (nivel, tasa de descenso, clima y evaporación) de una forma que no cabe en un umbral.

**Cómo funciona.** El diseño es híbrido. Los números importantes (tasa de descenso y tiempo a nivel crítico) los calcula el Gateway con las fórmulas de arriba, y no se le pide a la IA que los invente. La IA recibe esos números ya calculados y se encarga de interpretarlos y recomendar, lo que reduce el riesgo de que el modelo se equivoque en el cálculo.

```mermaid
flowchart TB
  A["Cada N minutos\no ante una alerta"] --> B["Leer SQLite:\núltima hora de datos"]
  B --> C["Armar resumen numérico\n(JSON)"]
  C --> D{"¿El resumen cambió\nrespecto al anterior?"}
  D -- "No" --> E["Reutilizar la\nrespuesta guardada"]
  D -- "Sí" --> F["Llamar a la API\ngenerativa"]
  F --> G{"¿Respuesta válida?\nJSON, campos, coherencia"}
  G -- "Sí" --> H["Guardar en tabla ia\n(fuente LLM)"]
  G -- "No o sin internet" --> I["Recomendación por reglas fijas\n(fuente REGLAS)"]
  I --> H
  E --> J["Publicar en Ubidots y\nen el tablero local"]
  H --> J
```

Al modelo le mandamos un resumen con solo números del tanque:

```json
{
  "nodo": "tanque01",
  "ventana_horas": 1,
  "nivel_pct_actual": 48.0,
  "tasa_descenso_pct_h": 4.2,
  "horas_a_critico": 4.3,
  "temp_prom_c": 27.0,
  "hr_prom_pct": 25.0,
  "evap_prom": 4.5,
  "estado_actual": "WARNING",
  "eventos_recientes": ["WARNING hace 22 min"]
}
```

Y le exigimos una respuesta en JSON con campos fijos:

```json
{
  "nivel_riesgo": "NORMAL | WARNING | CRITICAL",
  "prediccion": "texto breve",
  "horas_estimadas": 4.3,
  "recomendacion": "texto breve y accionable",
  "justificacion": "qué datos sustentan la recomendación"
}
```

El prompt tiene este esquema (la versión final debe quedar en el anexo 13.2):

```text
Eres un asistente técnico para autoridades locales de Sabana Centro (Colombia).
Recibirás datos numéricos de un tanque de agua monitoreado por un sistema IoT.
Reglas:
- Usa SOLO los datos que te doy. No inventes valores.
- No cambies los números de tasa de descenso ni de horas a nivel crítico.
- Responde únicamente con un JSON con los campos: nivel_riesgo, prediccion,
  horas_estimadas, recomendacion, justificacion.
- Sé breve, claro y accionable.
Datos: {resumen_json}
```

**Controles.** Validamos que la respuesta sea un JSON válido con todos los campos y que `nivel_riesgo` sea uno de los tres valores. También validamos la coherencia: las `horas_estimadas` deben coincidir (con una tolerancia pequeña) con las calculadas por el Gateway, y el riesgo no puede ser NORMAL si el estado actual es CRITICAL. Si algo falla o no hay internet, el Gateway genera una recomendación con reglas fijas y marca la fuente como `REGLAS` (plan B). Si el resumen no cambió, se reutiliza la respuesta anterior (caché), y la IA se consulta cada N minutos y ante un cambio de estado. A la API solo le llegan números del tanque, nunca datos de personas ni claves, y la IA **nunca** activa ni desactiva la alarma: solo recomienda.

## 5.5 Fusión de Señales

**En el nodo** se calcula el `riskScore` con la lógica del Challenge #2:

| Condición | Puntos |
|---|---:|
| Nivel crítico (distancia ≥ 9,3 cm) | +3 |
| Nivel de advertencia (distancia ≥ 6,6 cm) | +1 |
| Evaporación alta (> 6) | +2 |
| Evaporación media (> 3) | +1 |
| Caudal crítico (solo con `flowOn`) | +2 |
| Caudal de advertencia (solo con `flowOn`) | +1 |
| Estrés térmico (T > 25 °C y HR < 30 %) | +1 |

Con menos de 2 puntos el estado es NORMAL, de 2 a 4 es WARNING y de 5 en adelante es CRITICAL. El fallo del sensor de nivel suma un punto, y cualquier cambio de estado debe mantenerse unos 3 s antes de confirmarse.

**En el Gateway.** El plan de trabajo pide que la alerta combine la tasa de descenso con la temperatura y la humedad. El nodo no conoce la tendencia porque no guarda histórico largo, así que el Gateway suma **puntos por tendencia** al puntaje del nodo:

| Condición de tendencia | Puntos |
|---|---:|
| Tasa de descenso mayor a 10 %/h, o tiempo a nivel crítico menor a 2 h | +2 |
| Tasa de descenso mayor a 5 %/h, o tiempo a nivel crítico menor a 6 h | +1 |
| Tasa mayor a 5 %/h con T > 25 °C y HR < 30 % (sequía) | +1 adicional |

El puntaje del Gateway es el `riskScore` del nodo más los puntos de tendencia, y se clasifica con los mismos cortes.

**Nombres de los estados.** El plan habla de Normal, Precaución y Crítico, y el firmware usa NORMAL, WARNING y CRITICAL; son los mismos tres niveles.

| Plan de trabajo | Firmware y Gateway | Valor en Ubidots | LED y buzzer |
|---|---|---:|---|
| Normal | NORMAL | 0 | LED verde encendido, buzzer apagado |
| Precaución | WARNING | 1 | LED rojo intermitente, buzzer apagado |
| Crítico | CRITICAL | 2 | LED rojo continuo y buzzer intermitente (silenciable) |

**Quién manda.** La alarma física siempre la decide el nodo. El estado del Gateway se muestra en Ubidots y puede generar notificaciones; si ambos difieren, en la nube se ven los dos (`estado` y `estado-gw`) para que no haya confusión.

## 5.6 Diagramas UML

**Secuencia de una alerta de extremo a extremo.**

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
  E->>E: Filtra y calcula riskScore
  E->>E: Estado CRITICAL confirmado (3 s)
  E->>E: Enciende LED rojo, buzzer y OLED
  E->>M: PUBLISH hydroalert/tanque01/alerta (QoS 1)
  M->>G: Entrega el mensaje
  G->>D: INSERT en lecturas y eventos
  G->>G: Promedios, tasa de descenso, score_gw
  G->>U: PUBLISH /v1.6/devices/hydroalert-tanque01
  U->>A: Notificación (evento)
  A->>E: Silencia el buzzer (pulsador o tablero local)
```

**Estados del nodo** (cada cambio debe mantenerse unos 3 s):

```mermaid
stateDiagram-v2
  [*] --> NORMAL
  NORMAL --> WARNING: riskScore >= 2 - mantenido 3 s
  WARNING --> CRITICAL: riskScore >= 5 - mantenido 3 s
  CRITICAL --> WARNING: riskScore baja a 2-4 - mantenido 3 s
  WARNING --> NORMAL: riskScore < 2 - mantenido 3 s
  NORMAL --> CRITICAL: riskScore >= 5 - mantenido 3 s
  CRITICAL --> NORMAL: riskScore < 2 - mantenido 3 s
```

**Estados de la conexión del nodo:**

```mermaid
stateDiagram-v2
  [*] --> SinWiFi
  SinWiFi --> ConWiFi: WiFi conectado
  ConWiFi --> Conectado: Broker acepta credenciales
  Conectado --> ConWiFi: Se pierde el broker - (guarda en buffer)
  ConWiFi --> SinWiFi: Se pierde el WiFi - (guarda en buffer)
  Conectado --> SinWiFi: Se pierde el WiFi
  Conectado --> Conectado: Publica telemetría - y vacía el buffer
```

**Modelo de datos (SQLite):**

```mermaid
erDiagram
  LECTURAS {
    int id PK
    text nodo
    int ts
    int recibido_ts
    real nivel_cm
    real nivel_pct
    real caudal_lmin
    real temp_c
    real hr_pct
    real evap
    int score
    text estado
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
    +api_key_ia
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
    +fusion(score_nodo, tendencia)
  }
  class UbidotsPublisher {
    +publicar(variables)
  }
  class AIModule {
    +armar_resumen()
    +consultar_api(resumen)
    +validar(respuesta)
    +plan_b(resumen)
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

## 5.7 Esquemático y Distribución de Pines

| Componente | GPIO |
|---|---:|
| HC-SR04 TRIG | 19 |
| HC-SR04 ECHO | 18 |
| YF-S201 (pulsos) | 23 |
| BME280 CS | 17 |
| BME280 MOSI | 2 |
| BME280 MISO | 13 |
| BME280 SCK | 15 |
| OLED y BH1750 SDA | 5 |
| OLED y BH1750 SCL | 4 |
| OLED RESET | 16 |
| LED verde | 25 |
| LED rojo | 27 |
| Buzzer | 32 |
| Pulsador (silenciar) | |

La alimentación es así: el ESP32 va por USB a 5 V y su regulador interno da los 3,3 V para el BME280, el BH1750 y la OLED (estos dos últimos comparten el bus I²C en los GPIO 5 y 4). El HC-SR04, el YF-S201 y el buzzer van a 5 V, y como el ECHO del HC-SR04 sale a 5 V se protege con un divisor de tensión antes del GPIO 18. La señal de pulsos del YF-S201 también debe llegar al ESP32 a 3,3 V. La Raspberry Pi usa su propia fuente de 5 V.

## 5.8 Estándares de Ingeniería Aplicados

| Estándar | Dónde lo aplicamos |
|---|---|
| MQTT v3.1.1, OASIS e ISO/IEC 20922:2016 [5] | Mensajería ESP32 → Gateway y Gateway → Ubidots (QoS, retain y Last Will) |
| RFC 7617, autenticación HTTP Basic [6] | Acceso al tablero local |
| RFC 8259, formato JSON [7] | Telemetría, API y salida de la IA |
| RFC 8446, TLS 1.3 [8] | Cifrado de MQTT, si se activa el puerto 8883 |
| IEEE 802.11 [22] | Conexión WiFi del nodo |
| IEC 60529, grados de protección IP [9] | Criterio para la carcasa en un despliegue real |
| ISO/IEC/IEEE 29148 [20] | Forma de redactar y numerar los requerimientos |
| UML, ISO/IEC 19505 [21] | Diagramas de secuencia, estados, clases y datos |
| FAO-56 y Hargreaves-Samani [10], [11] | Marco de referencia de la evaporación potencial; nuestro índice es una simplificación heurística, no una implementación de esos métodos |

---

# 6. Implementación del Prototipo

## 6.1 Cómo lo Armamos

El prototipo tiene dos partes: el **nodo** (ESP32 con sus sensores y actuadores, armado desde el Challenge #2) y el **Gateway** (Raspberry Pi con Mosquitto, SQLite y los scripts de Python). Los dos se conectan a la misma WLAN, y el Gateway sale a internet para llegar a Ubidots y a la API de IA.

**El nodo.** Partimos del firmware del Challenge #2 (`Programa_Final.ino`) y le agregamos la conexión a la WLAN, el cliente MQTT, el login del tablero y el pulsador. Los datos de la red, del broker y del login quedaron en `secrets.h` (fuera del repositorio; en el repositorio va un `secrets.example.h`). Probamos cada sensor por separado en el monitor serie antes de juntarlos, y montamos el nodo en la carcasa del Challenge #2, con el ultrasónico sobre el tanque de prueba y el caudalímetro en la manguera.

**El Gateway.** Estos son los pasos que seguimos para dejarlo funcionando:

```bash
# 1. Actualizar el sistema e instalar el broker y las herramientas
sudo apt update && sudo apt upgrade -y
sudo apt install -y mosquitto mosquitto-clients python3-venv sqlite3

# 2. Crear usuarios del broker (la contraseña se guarda como hash)
sudo mosquitto_passwd -c /etc/mosquitto/passwd esp32_tanque01
sudo mosquitto_passwd    /etc/mosquitto/passwd gateway

# 3. Copiar la configuración (sección 5.2) y reiniciar
sudo systemctl enable --now mosquitto
sudo systemctl restart mosquitto

# 4. Entorno de Python del Gateway
python3 -m venv ~/hydroalert/venv
~/hydroalert/venv/bin/pip install paho-mqtt requests python-dotenv

# 5. Servicios que arrancan solos (systemd)
sudo systemctl enable --now hydroalert-subscriber hydroalert-processor hydroalert-ia
```

Para comprobar que el broker pide usuario, probamos desde otra máquina: publicar sin usuario debe ser rechazado, y con usuario y contraseña debe funcionar.

```bash
mosquitto_pub -h <IP_RPI> -t test -m hola                      # rechazado
mosquitto_pub -h <IP_RPI> -u gateway -P '<clave>' -t test -m hola   # funciona
```

**Ubidots.** Creamos el dispositivo `hydroalert-tanque01`, guardamos el token en el `.env` del Gateway, armamos el tablero de la sección 5.3 y configuramos el evento de notificación y los usuarios.

## 6.2 Simulación en Wokwi

El enunciado recomienda simular durante el diseño y la validación, y nuestro plan incluía una simulación del nodo en Wokwi para probar los sensores y la lógica de estados antes de armar el hardware.

## 6.3 Problemas que Tuvimos al Integrar

Durante la integración nos encontramos con varios problemas. Estos son los más importantes, con su causa y cómo los resolvimos.

| Problema | Causa | Solución |
|---|---|---|
| | | |
| | | |
| | | |
| | | |

---

# 7. Pruebas, Resultados y Análisis

## 7.1 Qué Quisimos Comprobar y Cómo

Queríamos comprobar con evidencia que el sistema cumple lo que prometimos en la sección 3: que mide con una exactitud aceptable, que el dato llega de extremo a extremo a tiempo, que la fusión da alertas válidas, que solo entran usuarios autorizados, que se recupera de las fallas y que la IA da recomendaciones coherentes.

El montaje de pruebas usó un recipiente transparente como tanque de prueba, con una regla pegada como referencia de nivel; un recipiente graduado (o balanza) con cronómetro como referencia de caudal; un secador o lámpara para subir la temperatura y bajar la humedad cerca del BME280; una linterna sobre el BH1750 para variar la luz; la WLAN con el nodo y la Raspberry Pi (con el hotspot del celular de respaldo); y como herramientas el monitor serie, `mosquitto_sub`, un cliente de SQLite y el tablero de Ubidots. Todo se probó con el firmware y los scripts congelados el 13 de noviembre.

Las métricas fueron estas: el **error relativo** `|medido − referencia| / referencia × 100`; la **desviación estándar** de las repeticiones para ver la repetibilidad; la **latencia** (promedio, percentil 95 y máximo); la **pérdida de datos** (lecturas esperadas menos recibidas, sobre las esperadas); y el **tiempo de recuperación** tras una falla.

## 7.2 Resumen de Resultados

El plan de trabajo tenía seis pruebas base. Separamos la fusión de la alerta de extremo a extremo y agregamos tres más (silenciar la alarma, persistencia de SQLite y estabilidad) porque el enunciado pide esos requisitos.

| ID | Prueba | Criterio de aceptación | Resultado | ¿Cumple? |
|---|---|---|---|---|
| P1 | Exactitud de nivel y de caudal | Error menor al 5 % | | |
| P2 | Latencia sensor → SQLite → Ubidots | Menor a 10 s | | |
| P3 | Fusión de señales (26 casos) | Estado observado igual al esperado en todos | | |
| P4 | Alerta de extremo a extremo (sequía simulada) | Alarma física y notificación remota | | |
| P5 | Acceso restringido (8 casos) | Rechazo sin credenciales | | |
| P6 | Pérdida de WiFi y del broker | Sin pérdida de datos | | |
| P7 | Módulo de IA (5 escenarios) | Recomendación coherente con los datos | | |
| P8 | Silenciar la alarma (pulsador y tablero) | Buzzer apagado y LED rojo sigue | | |
| P9 | Persistencia de SQLite | Los datos sobreviven a un reinicio | | |
| P10 | Estabilidad de 1 hora | Pérdida menor al 1 % | | |

## 7.3 Las Pruebas una por una

### P1: Exactitud de nivel y de caudal

Para el **nivel** llenamos el recipiente a cinco alturas medidas con la regla. En cada una tomamos 10 lecturas del nodo y sacamos el promedio para compararlo con la referencia. Como el HC-SR04 mide la distancia al agua y no la profundidad, convertimos la altura de agua de la regla en distancia al sensor (distancia = altura del sensor sobre el fondo − altura del agua). Además, la velocidad del sonido cambia un poco con la temperatura.

| Altura de agua (cm) | Distancia esperada (cm) | Lectura media (cm) | Desv. estándar (cm) | Error relativo (%) |
|---:|---:|---:|---:|---:|
| | | | | |
| | | | | |
| | | | | |
| | | | | |
| | | | | |

Para el **caudal** dejamos correr agua por el caudalímetro hacia un recipiente graduado durante un tiempo medido con cronómetro (por ejemplo 30 s), calculamos el caudal de referencia (volumen sobre tiempo) y lo comparamos con el del nodo. Lo hicimos con tres caudales distintos y tres veces cada uno. El firmware convierte los pulsos a L/min con un factor de \_\_\_\_ pulsos por litro.

| Repetición | Volumen (mL) | Tiempo (s) | Caudal de referencia (L/min) | Caudal del nodo (L/min) | Error relativo (%) |
|---:|---:|---:|---:|---:|---:|
| | | | | | |
| | | | | | |
| | | | | | |

### P2: Latencia de extremo a extremo

Provocamos un cambio de nivel y medimos el tiempo en cada etapa con tres marcas de hora: `ts` (el ESP32 al medir), `recibido_ts` (el Gateway al guardar) y el registro del publicador (cuando envió a Ubidots), que contrastamos con la hora que muestra Ubidots. Tomamos al menos 30 muestras. La primera etapa solo es confiable si el ESP32 y la Raspberry Pi tienen el reloj sincronizado por NTP; si el nodo no tiene hora, usamos solo `recibido_ts`.

| Etapa | Promedio (s) | Percentil 95 (s) | Máximo (s) |
|---|---:|---:|---:|
| Sensor → Mosquitto → SQLite | | | |
| SQLite → publicación en Ubidots | | | |
| Total sensor → Ubidots | | | |

### P3: Matriz de casos de fusión

Esta prueba verifica que el `riskScore` dé el estado correcto en casos normales, de borde y de fallo. Los valores esperados los calculamos aplicando las reglas del firmware (sección 5.5) a cada caso, y las dos últimas columnas se llenan durante la prueba. Cada caso se reproduce llevando las variables a los valores de la tabla (nivel con el recipiente, temperatura y humedad con la fuente de calor, luz con la lámpara, caudal con la llave) o, cuando es difícil reproducirlo físicamente, inyectando los valores con una función de simulación del firmware o con una prueba unitaria de la función de fusión.

| ID | Qué se prueba | Nivel | Caudal (L/min) | Temp. (°C) | HR (%) | Luz (lux) | Evap. potencial | Puntos: nivel + evaporación + caudal + calor | Estado esperado | Estado observado | Resultado |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **FT-01** | Condiciones normales: tanque alto, aire templado y húmedo | 4,0 cm (89 %) | 5,0 (inactivo) | 15,0 | 70,0 | 40.000 | 1,20 | 0 + 0 + 0 + 0 = **0** | **NORMAL** | | |
| **FT-02** | Solo nivel en advertencia (una señal sola no alerta) | 7,5 cm (50 %) | 5,0 (inactivo) | 15,0 | 70,0 | 40.000 | 1,20 | 1 + 0 + 0 + 0 = **1** | **NORMAL** | | |
| **FT-03** | Solo nivel crítico (3 puntos, no llega a CRITICAL) | 10,2 cm (20 %) | 5,0 (inactivo) | 15,0 | 70,0 | 40.000 | 1,20 | 3 + 0 + 0 + 0 = **3** | **WARNING** | | |
| **FT-04** | Nivel crítico + evaporación alta (mínimo para CRITICAL) | 10,2 cm (20 %) | 5,0 (inactivo) | 26,0 | 40,0 | 80.000 | 7,44 | 3 + 2 + 0 + 0 = **5** | **CRITICAL** | | |
| **FT-05** | Nivel en advertencia + evaporación alta | 7,5 cm (50 %) | 5,0 (inactivo) | 26,0 | 40,0 | 80.000 | 7,44 | 1 + 2 + 0 + 0 = **3** | **WARNING** | | |
| **FT-06** | Solo evaporación alta (tanque lleno) | 4,0 cm (89 %) | 5,0 (inactivo) | 26,0 | 40,0 | 80.000 | 7,44 | 0 + 2 + 0 + 0 = **2** | **WARNING** | | |
| **FT-07** | Solo evaporación media (tanque lleno) | 4,0 cm (89 %) | 5,0 (inactivo) | 22,0 | 45,0 | 60.000 | 4,46 | 0 + 1 + 0 + 0 = **1** | **NORMAL** | | |
| **FT-08** | Solo estrés térmico (calor y aire seco, casi sin luz) | 4,0 cm (89 %) | 5,0 (inactivo) | 28,0 | 25,0 | 5.000 | 0,62 | 0 + 0 + 0 + 1 = **1** | **NORMAL** | | |
| **FT-09** | Nivel crítico + evaporación media + estrés térmico | 10,2 cm (20 %) | 5,0 (inactivo) | 27,0 | 25,0 | 30.000 | 3,60 | 3 + 1 + 0 + 1 = **5** | **CRITICAL** | | |
| **FT-10** | Caudal activado y crítico con tanque lleno | 4,0 cm (89 %) | 0,3 (activo) | 15,0 | 70,0 | 40.000 | 1,20 | 0 + 0 + 2 + 0 = **2** | **WARNING** | | |
| **FT-11** | Caudal activado y crítico + nivel crítico | 10,2 cm (20 %) | 0,3 (activo) | 15,0 | 70,0 | 40.000 | 1,20 | 3 + 0 + 2 + 0 = **5** | **CRITICAL** | | |
| **FT-12** | Caudal bajo pero desactivado: se ignora | 10,2 cm (20 %) | 0,3 (inactivo) | 15,0 | 70,0 | 40.000 | 1,20 | 3 + 0 + 0 + 0 = **3** | **WARNING** | | |
| **FT-13** | Caudal activado, solo en advertencia, tanque lleno | 4,0 cm (89 %) | 1,5 (activo) | 15,0 | 70,0 | 40.000 | 1,20 | 0 + 0 + 1 + 0 = **1** | **NORMAL** | | |
| **FT-14** | Caudal en advertencia + nivel en advertencia | 7,5 cm (50 %) | 1,5 (activo) | 15,0 | 70,0 | 40.000 | 1,20 | 1 + 0 + 1 + 0 = **2** | **WARNING** | | |
| **FT-15** | Límite: distancia justo en 6,6 cm (no pasa la advertencia) | 6,6 cm (60 %) | 1,5 (activo) | 15,0 | 70,0 | 40.000 | 1,20 | 0 + 0 + 1 + 0 = **1** | **NORMAL** | | |
| **FT-16** | Límite: distancia justo sobre 6,6 cm (pasa la advertencia) | 6,7 cm (59 %) | 1,5 (activo) | 15,0 | 70,0 | 40.000 | 1,20 | 1 + 0 + 1 + 0 = **2** | **WARNING** | | |
| **FT-17** | Límite: distancia justo en 9,3 cm con evaporación alta (aún advertencia) | 9,3 cm (30 %) | 5,0 (inactivo) | 26,0 | 40,0 | 80.000 | 7,44 | 1 + 2 + 0 + 0 = **3** | **WARNING** | | |
| **FT-18** | Límite: distancia justo sobre 9,3 cm con evaporación alta (crítico) | 9,4 cm (29 %) | 5,0 (inactivo) | 26,0 | 40,0 | 80.000 | 7,44 | 3 + 2 + 0 + 0 = **5** | **CRITICAL** | | |
| **FT-19** | Límite: evaporación justo sobre 6 (da 2 puntos) | 10,2 cm (20 %) | 5,0 (inactivo) | 20,0 | 40,0 | 82.000 | 6,15 | 3 + 2 + 0 + 0 = **5** | **CRITICAL** | | |
| **FT-20** | Límite: evaporación justo bajo 6 (da 1 punto) | 10,2 cm (20 %) | 5,0 (inactivo) | 20,0 | 40,0 | 79.000 | 5,92 | 3 + 1 + 0 + 0 = **4** | **WARNING** | | |
| **FT-21** | Límite: T = 25,1 °C y HR = 29,9 % (hay estrés térmico) | 7,5 cm (50 %) | 5,0 (inactivo) | 25,1 | 29,9 | 0 | 0,00 | 1 + 0 + 0 + 1 = **2** | **WARNING** | | |
| **FT-22** | Límite: T justo en 25,0 °C (no hay estrés térmico) | 7,5 cm (50 %) | 5,0 (inactivo) | 25,0 | 29,9 | 0 | 0,00 | 1 + 0 + 0 + 0 = **1** | **NORMAL** | | |
| **FT-23** | Límite: HR justo en 30,0 % (no hay estrés térmico) | 7,5 cm (50 %) | 5,0 (inactivo) | 28,0 | 30,0 | 0 | 0,00 | 1 + 0 + 0 + 0 = **1** | **NORMAL** | | |
| **FT-24** | Sensor de nivel sin eco (6 evaluaciones): suma 1 punto | SIN ECO | 5,0 (inactivo) | 15,0 | 70,0 | 40.000 | 1,20 | 1 + 0 + 0 + 0 = **1** | **NORMAL** | | |
| **FT-25** | Sensor de nivel sin eco + evaporación alta | SIN ECO | 5,0 (inactivo) | 26,0 | 40,0 | 80.000 | 7,44 | 1 + 2 + 0 + 0 = **3** | **WARNING** | | |
| **FT-26** | BME280 sin lectura con nivel crítico: sin evaporación ni calor | 10,2 cm (20 %) | 5,0 (inactivo) | sin lectura | sin lectura | 80.000 | 0 (sin lectura) | 3 + 0 + 0 + 0 = **3** | **WARNING** | | |

Esperamos 9 casos NORMAL, 12 WARNING y 5 CRITICAL, con casos de borde en los umbrales de nivel (6,6 y 9,3 cm), evaporación (6), temperatura (25 °C), humedad (30 %), fallo de sensor y caudal con `flowOn` activo y desactivado.

| Totales | Cantidad |
|---|---:|
| Casos ejecutados | |
| Casos correctos | |
| Falsos positivos (alerta sin condición) | |
| Falsos negativos (condición sin alerta) | |

### P4: Alerta de extremo a extremo (sequía simulada)

Partimos de un estado NORMAL con buen nivel y clima normal, y anotamos la hora. Bajamos el nivel poco a poco sacando agua con una jeringa o manguera, subimos la temperatura y bajamos la humedad cerca del BME280 con el secador, e iluminamos el BH1750 con la lámpara. Observamos el paso a WARNING y luego a CRITICAL en la OLED, los LED, el buzzer, el tablero local, SQLite, Ubidots y la notificación remota, y anotamos la hora de cada evento. Al final subimos el nivel y comprobamos que volvía a NORMAL.

| Evento | Hora | Segundos desde el cambio de estado | Evidencia |
|---|---|---:|---|
| Estado confirmado en el nodo | | 0 | Video |
| LED rojo y buzzer activos | | | Video |
| Tablero local actualizado | | | Captura |
| Registro en SQLite | | | Consulta |
| Estado en Ubidots | | | Captura |
| Notificación recibida | | | Captura del correo o mensaje |
| Recomendación de la IA actualizada | | | Captura |

### P5: Acceso restringido

| # | Caso | Resultado esperado | Resultado observado |
|---|---|---|---|
| 5.1 | Publicar en Mosquitto sin usuario | Conexión rechazada | |
| 5.2 | Usuario correcto con contraseña incorrecta | Conexión rechazada | |
| 5.3 | El usuario del nodo publica en un tópico que no le corresponde | Mensaje no entregado (ACL) | |
| 5.4 | Abrir el tablero local sin credenciales | `401 Unauthorized` | |
| 5.5 | Consultar `/api/status` sin credenciales | `401 Unauthorized` | |
| 5.6 | Abrir el tablero local con credenciales correctas | Acceso permitido | |
| 5.7 | Abrir el tablero global en una ventana de incógnito | Pide inicio de sesión o no muestra datos | |
| 5.8 | Buscar claves, tokens y contraseñas en el repositorio | No aparece ninguno | |

### P6: Pérdida de WiFi y del broker

Provocamos cuatro fallas: apagar el WiFi 2 minutos (o alejar el nodo del router); detener Mosquitto con `systemctl stop mosquitto` 2 minutos; desconectar el internet del Gateway 5 minutos; y reiniciar la Raspberry Pi. En cada una verificamos que la alarma local siguiera funcionando, que el nodo guardara en el buffer y reenviara al volver, que el estado `offline` apareciera (Last Will), que la IA usara el plan B sin internet y que los servicios arrancaran solos tras el reinicio.

| Falla | Lecturas esperadas | Lecturas guardadas | Pérdida (%) | Recuperación (s) |
|---|---:|---:|---:|---:|
| WiFi apagado | | | | |
| Mosquitto detenido | | | | |
| Gateway sin internet | | | | |
| Reinicio de la Raspberry Pi | | | | |

El buffer del ESP32 aguanta \_\_\_\_ lecturas; cuando se llena, se descartan las más viejas.

### P7: Módulo de IA

Evaluamos cinco escenarios con datos guardados en SQLite: E1, tanque estable con clima templado (se espera riesgo NORMAL y seguir monitoreando); E2, descenso lento (NORMAL o WARNING con horas estimadas altas); E3, descenso rápido con calor y baja humedad (WARNING o CRITICAL y recomendación de actuar); E4, nivel crítico (CRITICAL con recomendación urgente); y E5, sin internet o respuesta inválida (se activa el plan B, fuente `REGLAS`). Cada respuesta se califica de 0 a 2 en cinco criterios: formato (JSON válido con los campos), coherencia del riesgo con el estado real, horas estimadas frente al cálculo del Gateway, que no invente datos y que la recomendación sea clara y útil.

| Escenario | Formato | Riesgo | Horas | Sin inventos | Útil | Total (de 10) |
|---|---:|---:|---:|---:|---:|---:|
| E1 | | | | | | |
| E2 | | | | | | |
| E3 | | | | | | |
| E4 | | | | | | |
| E5 | | | | | | |

### P8, P9 y P10

**P8 (silenciar la alarma).** Con el nodo en CRITICAL presionamos el pulsador y comprobamos que el buzzer se apaga, que el LED rojo y la pantalla siguen indicando el estado y que Ubidots recibe `silenciada`. Repetimos desde el botón del tablero local.

**P9 (persistencia).** Contamos las filas de `lecturas`, reiniciamos la Raspberry Pi y volvimos a contar: las anteriores deben seguir ahí y deben seguir llegando nuevas.

**P10 (estabilidad de 1 hora).** El nodo publica cada 5 s, así que en una hora esperamos 720 lecturas y las comparamos con las guardadas en SQLite.

## 7.4 Análisis de Resultados

Para comparar, en el Challenge #2  el tablero solo lo veía quien se conectaba al Access Point del nodo, el histórico eran 180 muestras en RAM (unos 15 minutos), la fusión era instantánea y no había autenticación.

---

# 8. Autoevaluación del Protocolo de Pruebas

Nos preguntamos qué cubren nuestras pruebas y qué no. Creemos que la **latencia** quedó bien cubierta porque la medimos con marcas de hora en cada etapa, y que la **fusión** también, porque la matriz tiene 26 casos con valores de borde, que es donde más fácil se equivocan los umbrales (aunque parte de las variables del clima las inyectamos o simulamos). La **tolerancia a fallas** quedó buena porque provocamos cuatro fallas y medimos la pérdida y la recuperación, y eso verifica la decisión central del diseño: que la alarma local no depende de la red.

Hay partes que cubrimos solo en parte. La **exactitud** se midió con un recipiente de laboratorio y no con un tanque real. La **seguridad** se probó con rechazo de accesos sin credenciales, pero no hicimos una prueba de intrusión y no usamos TLS. La **IA** se probó en cinco escenarios, y como la IA generativa no es determinista, otra ejecución puede dar un texto distinto. Y hay cosas que no cubrimos: no probamos en un tanque o reservorio real de Sabana Centro, ni evaluamos consumo, autonomía o pruebas de varios días.

También somos conscientes de otras limitaciones: el recipiente de prueba no reproduce la turbulencia, la espuma ni los obstáculos de un tanque real, que afectan al ultrasónico; la evaporación potencial es un índice heurístico que no calibramos contra FAO-56 o Hargreaves; el tiempo a nivel crítico supone un consumo constante; usamos una sola unidad de cada sensor, así que no medimos cuánto varían entre sí; y la IA depende de un servicio externo, aunque el plan B cubre ese caso con recomendaciones más simples.

Si tuviéramos más tiempo, mejoraríamos el protocolo así: probar en un tanque real varios días y compararlo con una medición manual diaria, calibrar el caudalímetro con varios caudales y reportar la curva, repetir la prueba de IA varias veces por escenario para ver la variabilidad, activar TLS en MQTT y medir el consumo del nodo.

---

# 9. Modelo de Negocio y Análisis Económico

## 9.1 Propuesta de Valor y Clientes

IoT-HydroAlert le permite a quien administra agua (autoridades, acueductos veredales, distritos de riego) **ver a distancia y a tiempo** qué pasa en un tanque o reservorio, y **recibir una alerta antes** de que el agua se acabe. A diferencia de un medidor aislado, cruza el nivel y el caudal con el clima y agrega una recomendación en lenguaje claro. Además, la alarma local no depende de internet y el Gateway guarda los datos aunque la nube falle.

Los clientes que pensamos son las alcaldías y oficinas de gestión del riesgo (que necesitan vigilar varios puntos críticos y decidir racionamientos), los acueductos veredales y juntas de acción comunal (que quieren saber el estado del tanque sin ir a mirarlo), los distritos de riego y agricultores, y autoridades ambientales como la CAR, que pueden usar datos de campo para complementar sus estaciones.

| Bloque del lienzo | Contenido |
|---|---|
| Propuesta de valor | Alerta temprana de desabastecimiento, tablero local y global, y recomendación apoyada en IA, a bajo costo |
| Canales | Convenios con alcaldías y acueductos, ferias de innovación y universidades |
| Relación con clientes | Instalación y capacitación inicial, soporte remoto y reportes periódicos |
| Fuentes de ingresos | Venta del kit (nodo y Gateway), suscripción mensual por la nube y la IA, y mantenimiento |
| Recursos y actividades clave | Diseño de hardware y software, plataforma en la nube, ensamble, instalación y soporte |
| Aliados clave | Proveedores de componentes, Ubidots, proveedor de la API de IA, la universidad y entidades locales |
| Estructura de costos | Componentes, ensamble, servicios en la nube, API de IA, instalación y soporte |

## 9.2 Costos del Prototipo

El nodo es el del Challenge #2:

| Componente | Cantidad | Costo unitario (COP) | Costo total (COP) |
|---|---:|---:|---:|
| ESP32 DevKit 38 pines | 1 | $39.500 | $39.500 |
| HC-SR04 | 1 | $6.900 | $6.900 |
| YF-S201 | 1 | $21.300 | $21.300 |
| BME280 | 1 | $21.300 | $21.300 |
| BH1750 | 1 | $11.300 | $11.300 |
| OLED SSD1306 0,96" | 1 | $23.000 | $23.000 |
| LED verde y LED rojo | 2 | $110 | $220 |
| Buzzer 5 V | 1 | $950 | $950 |
| Cableado y componentes adicionales | 1 | $10.000 | $10.000 |
| Carcasa y materiales | 1 | $0 | $0 |
| **Subtotal nodo (Challenge #2)** | | | **$134.470** |

Y estos son los componentes nuevos del Challenge #3:

| Componente | Cantidad | Costo unitario (COP) | Costo total (COP) |
|---|---:|---:|---:|
| Pulsador y resistencias | 1 | | |
| Raspberry Pi (Gateway) | 1 | | |
| Tarjeta microSD | 1 | | |
| Fuente de la Raspberry Pi | 1 | | |
| Otros (cables, protección, caja) | 1 | | |
| **Subtotal nuevo** | | | |
| **Total del prototipo** | | | |

Los valores son precios de referencia y no necesariamente lo que pagamos. A esto se suman los costos recurrentes: el plan de Ubidots que usamos (\_\_\_\_), la API de IA (\_\_\_\_) y el internet y la energía en el sitio.

## 9.3 Escalabilidad y Límites

Como un Gateway atiende a varios nodos, el costo por punto baja al agregar nodos:

$$ \text{Costo por punto}(N) = C_{nodo} + \frac{C_{gateway}}{N} + C_{recurrente} $$

donde $C_{nodo}$ es el costo de un nodo ($134.470 COP más el pulsador), $C_{gateway}$ es el de la Raspberry Pi con su fuente, $N$ es el número de nodos del Gateway y $C_{recurrente}$ es el costo mensual de los servicios por nodo.

| N (nodos por Gateway) | Costo por punto (COP) |
|---:|---:|
| 1 | |
| 5 | |
| 10 | |

Para un despliegue comercial todavía faltan una carcasa con protección IP y un ultrasónico resistente al agua, alimentación autónoma (batería y panel solar) para puntos sin energía, calibración y certificación de los sensores, otra tecnología de comunicación para las veredas sin WiFi, y no depender de planes de terceros (Ubidots y la API de IA) cuyos precios y límites pueden cambiar. Aun así, creemos que el sistema es viable como solución de bajo costo para comunidades que hoy no tienen ningún monitoreo, porque evita la visita presencial para revisar cada tanque y permite actuar antes de que haya desabastecimiento.

---

# 10. Roles y Contribuciones

El equipo trabajó en tres frentes que se juntaron al final: el nodo, el Gateway con la nube, y la IA con las pruebas y la documentación. Los roles siguieron el plan de trabajo del 29 de octubre.

| Integrante | Rol | Responsabilidades |
|---|---|---|
| **Andrés Felipe Azcona Gómez** | Hardware y firmware | Esquemático, montaje, sensores, ISR e hilos, OLED, alarma, servidor web con login y MQTT del ESP32 |
| **Martín Polo Santini** | Gateway y nube | Raspberry Pi, Mosquitto, SQLite, procesamiento y fusión, puente a Ubidots, seguridad y usuarios |
| **Laura Sofía González Rodríguez** | IA, pruebas y documentación | Módulo de IA, protocolo de pruebas, wiki, video, pitch, modelo de negocio y declaración de uso de IA |


---

# 11. Conclusiones, Retos y Trabajo Futuro

## 11.1 Qué Cambió Respecto al Challenge #2

Al cerrar el Challenge #2 el nodo ya medía, calculaba el riesgo y alertaba en el sitio, pero en la propia wiki dejamos claros sus límites: usaba un Access Point propio, no tenía MQTT ni autenticación, tenía solo 15 minutos de histórico y no había Gateway, nube ni IA. Esto es lo que cambió:

| Aspecto | Challenge #2 | Challenge #3 |
|---|---|---|
| Red del nodo | Access Point propio (`HydroAlert-WIFI`) | Cliente de la WLAN de las autoridades |
| Protocolo | HTTP local | HTTP local y MQTT |
| Gateway y nube | No existían | Raspberry Pi con Mosquitto y Ubidots |
| Almacenamiento | 180 muestras en RAM (unos 15 min) | SQLite con histórico completo |
| Autenticación | Ninguna | Tablero local, broker y Ubidots |
| Análisis | Fusión instantánea con `riskScore` | Fusión con tendencia y recomendación de IA |
| Silenciar la alarma | Botón en el tablero | Botón en el tablero y pulsador físico |
| Pruebas | Funcionales | Banco de pruebas P1 a P10 con casos de borde y mediciones |

De la base del Challenge #2 mantuvimos los sensores, los pines, `sensingTask`, la ISR, el mutex, las reglas de `riskScore`, la histéresis y la configuración persistente, y lo nuevo se sumó sin cambiar eso para no perder lo que ya estaba validado.

## 11.2 Conclusiones

## 11.3 Retos que Tuvimos

## 11.4 Trabajo Futuro

Lo primero sería **cifrar** todo con TLS en MQTT y HTTPS en el tablero local. Después, probar **varios nodos** en un mismo Gateway con un tablero comparativo en Ubidots, y **calibrar** el nivel y el caudal contra una referencia, con un método formal de evaporación (Hargreaves o FAO-56). Para los puntos sin WiFi habría que evaluar otra tecnología, como LoRa, y para los que no tienen energía, alimentar el nodo con batería y panel solar. También serían útiles las actualizaciones remotas del firmware (OTA) y una carcasa de campo con protección IP y un ultrasónico resistente al agua. En la IA, se podría entrenar un modelo de detección de anomalías con los datos reales acumulados en SQLite y compararlo con la recomendación de la API generativa.

---

# 12. Declaración del Uso de Inteligencia Artificial



# 13. Video, Anexos y Referencias

## 13.1 Video de Validación

El enunciado pide un video de **máximo 5 minutos** de la validación, con todos aportando y con la cámara encendida, que se pueda ver en Teams sin descargarlo. **Enlace:**

La distribución que planeamos es esta:

| Minuto | Contenido | Quién |
|---|---|---|
| 0:00 a 0:30 | Presentación del equipo y del problema | Todos |
| 0:30 a 1:15 | Arquitectura y prototipo | Andrés |
| 1:15 a 2:00 | Gateway: broker, SQLite y datos llegando | Martín |
| 2:00 a 3:15 | Sequía simulada de extremo a extremo (P4): alarma, tablero local, Ubidots y notificación | Todos |
| 3:15 a 3:45 | Acceso restringido y silenciar la alarma (P5 y P8) | Andrés y Martín |
| 3:45 a 4:15 | Falla de WiFi o del broker y recuperación (P6) | Martín |
| 4:15 a 4:45 | Módulo de IA y su recomendación (P7) | Laura |
| 4:45 a 5:00 | Resultados clave y cierre | Todos |

## 13.2 Anexos

**Repositorio.** Estructura del repositorio:

```text
IoT-HydroAlert/
├── firmware/        Programa_Final.ino, secrets.example.h
├── gateway/         config.py, subscriber.py, processor.py, ubidots_pub.py, ia_module.py, db.py, .env.example
├── mosquitto/       hydroalert.conf, acl.example
├── sql/             schema.sql
├── tests/           matriz_fusion.csv
├── docs/img/        capturas, fotos y esquemáticos
├── .gitignore
└── README.md
```

Los usuarios, contraseñas, tokens y claves **no** se publican; solo se sube un archivo de ejemplo. El `.gitignore` contiene `.env`, `secrets.h`, `*.db`, `*.pyc` y `venv/`, y el `.env.example` tiene `MQTT_HOST`, `MQTT_USER`, `MQTT_PASS`, `UBIDOTS_TOKEN` e `IA_API_KEY` con el valor `cambiar_esto`.

**Código y archivos adjuntos:** el firmware del ESP32 completamente comentado, los scripts del Gateway, el prompt final del módulo de IA, los prompts enviados a las IA de desarrollo y los esquemáticos y fotos del montaje.

**Parámetros principales:**

| Parámetro | Valor | Origen |
|---|---:|---|
| Distancia de advertencia y crítica | 6,6 cm y 9,3 cm | Challenge #2 |
| Tanque vacío y lleno | 12 cm y 3 cm | Challenge #2 |
| Caudal de advertencia y crítico | 2,0 L/min y 0,5 L/min | Challenge #2 |
| Evaporación media y alta | 3,0 y 6,0 | Challenge #2 |
| Estrés térmico | T > 25 °C y HR < 30 % | Challenge #2 |
| Histéresis de nivel y confirmación de estado | 1,0 cm y 3 s | Challenge #2 |
| Lectura de sensores | cada 500 ms | Challenge #2 |
| Histórico local | 180 muestras cada 5 s (unos 15 min) | Challenge #2 |
| Publicación de telemetría | cada 5 s | Challenge #3 |
| Ventana de la tasa de descenso | 30 min | Challenge #3 |
| Umbrales de tendencia | 5 y 10 %/h; 6 y 2 h | Challenge #3 |

## 13.3 Referencias

[1] Ministerio de Ambiente y Desarrollo Sostenible, "Gobierno confirma inicio del fenómeno de El Niño y alerta sobre su alcance," Minambiente, Bogotá, Colombia, Jun. 2026. [En línea]. Disponible: https://www.minambiente.gov.co/gobierno-confirma-inicio-del-fenomeno-de-el-nino-y-alerta-sobre-su-alcance/

[2] Caracol Radio, "Fenómeno del Niño: los municipios en Cundinamarca con mayor riesgo de desabastecimiento de agua," Caracol Radio Bogotá, Sección Nacional, Jun. 16, 2026. [En línea]. Disponible: https://caracol.com.co/2026/06/16/fenomeno-del-nino-los-municipios-en-cundinamarca-con-mayor-riesgo-de-desabastecimiento-de-agua/

[3] Infobae, "Fenómeno de El Niño en Colombia: estos son los 16 escenarios de riesgo que podría vivir Bogotá," Infobae Colombia, Sección Medio Ambiente, Jul. 08, 2026. [En línea]. Disponible: https://www.infobae.com/colombia/2026/07/08/fenomeno-de-el-nino-en-colombia-estos-son-los-16-escenarios-de-riesgo-que-podria-vivir-bogota/

[4] Gobernación de Cundinamarca, "Plan de Contingencia para el Fenómeno de El Niño," Unidad Administrativa Especial para la Gestión del Riesgo de Desastres (UAEGRD), Bogotá, Colombia, Inf. Técnico, 2026. [En línea]. Disponible: https://www.cundinamarca.gov.co/wcm/connect/107cf680-7a33-47d6-8f65-0d534e1de1e2/PLAN+DE+CONTIGENCIA+FEN%C3%93MENO+EL+NI%C3%91O.pdf

[5] OASIS, "MQTT Version 3.1.1," OASIS Standard, Oct. 2014 (también ISO/IEC 20922:2016). [En línea]. Disponible: https://docs.oasis-open.org/mqtt/mqtt/v3.1.1/mqtt-v3.1.1.html

[6] J. Reschke, "The 'Basic' HTTP Authentication Scheme," RFC 7617, IETF, Sep. 2015. [En línea]. Disponible: https://www.rfc-editor.org/rfc/rfc7617

[7] T. Bray, Ed., "The JavaScript Object Notation (JSON) Data Interchange Format," RFC 8259, IETF, Dic. 2017. [En línea]. Disponible: https://www.rfc-editor.org/rfc/rfc8259

[8] E. Rescorla, "The Transport Layer Security (TLS) Protocol Version 1.3," RFC 8446, IETF, Ago. 2018. [En línea]. Disponible: https://www.rfc-editor.org/rfc/rfc8446

[9] IEC, "Degrees of protection provided by enclosures (IP Code)," IEC 60529, 1989 (con enmiendas hasta 2013).

[10] R. G. Allen, L. S. Pereira, D. Raes y M. Smith, "Crop evapotranspiration: Guidelines for computing crop water requirements," FAO Irrigation and Drainage Paper 56, FAO, Roma, Italia, 1998.

[11] G. H. Hargreaves y Z. A. Samani, "Reference crop evapotranspiration from temperature," *Applied Engineering in Agriculture*, vol. 1, no. 2, pp. 96–99, 1985.

[12] Eclipse Foundation, "Eclipse Mosquitto: documentación (mosquitto.conf, mosquitto_passwd, ACL)." [En línea]. Disponible: https://mosquitto.org/documentation/

[13] SQLite Consortium, "SQLite documentation." [En línea]. Disponible: https://www.sqlite.org/docs.html

[14] Ubidots, "Ubidots MQTT API reference." [En línea]. Disponible: https://docs.ubidots.com/

[15] Espressif Systems, "Arduino-ESP32 documentation (WiFi, WebServer, Preferences)." [En línea]. Disponible: https://docs.espressif.com/projects/arduino-esp32/en/latest/

[16] FreeRTOS, "FreeRTOS documentation." [En línea]. Disponible: https://docs.freertos.org/

[17] Bosch Sensortec, "BME280 combined humidity and pressure sensor, datasheet." [En línea]. Disponible: https://www.bosch-sensortec.com/

[18] Components101, "YF-S201 water flow sensor datasheet." [En línea]. Disponible: https://components101.com/sensors/yf-s201-water-flow-sensor

[19] Adafruit, "Ultrasonic sonar distance sensors (HC-SR04)." [En línea]. Disponible: https://learn.adafruit.com/ultrasonic-sonar-distance-sensors

[20] ISO/IEC/IEEE, "Systems and software engineering: Life cycle processes: Requirements engineering," ISO/IEC/IEEE 29148:2018.

[21] ISO/IEC, "Information technology: Object Management Group Unified Modeling Language (OMG UML)," ISO/IEC 19505-2:2012.

[22] IEEE, "IEEE Standard for Information Technology: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications," IEEE 802.11.

[23] Congreso de la República de Colombia, "Ley Estatutaria 1581 de 2012: por la cual se dictan disposiciones generales para la protección de datos personales," Bogotá, Colombia, 2012.