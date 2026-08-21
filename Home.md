<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Challenge#1 — Sistema IoT de monitoreo hídrico y meteorológico para Sabana Centro</h1>

<hr>
<h2>1. Introducción</h2>
<p>El agua es uno de esos recursos que damos por sentado hasta que empieza a faltar. En 2026, el Gobierno Nacional y el IDEAM confirmaron el inicio anticipado del fenómeno de El Niño, y esa noticia dejó de ser un titular lejano para convertirse en un problema muy concreto para la Sabana de Bogotá y todo Cundinamarca: menos lluvia en las cuencas que abastecen los acueductos, más evaporación por la radiación solar, y una presión cada vez mayor sobre los pocos reservorios disponibles.</p>
<p>Frente a ese panorama, este proyecto busca responder una pregunta muy puntual: <strong>¿cómo podemos, con electrónica de bajo costo y sin depender de internet ni de redes de comunicación, vigilar en tiempo real el estado del agua en un punto crítico de suministro y avisar localmente cuando las condiciones se vuelven peligrosas?</strong></p>
<p>Nuestra respuesta es un prototipo funcional construido sobre un <strong>ESP32 DevKit V1</strong> que integra dos frentes de sensado que normalmente se miden por separado: el hidráulico (nivel de agua en un tanque o cuerpo de agua, y caudal de flujo) y el meteorológico (temperatura, humedad relativa, presión atmosférica y una estimación de radiación solar). El sistema no solo muestra estos datos en una pantalla local, sino que los combina mediante una lógica de fusión de señales para decidir cuándo activar una alarma física —visual y sonora— sin necesidad de WiFi, Bluetooth, LoRa ni ningún otro medio de comunicación externo.</p>
<p>A lo largo de esta wiki documentamos todo el proceso: desde el análisis del problema y las decisiones de diseño, pasando por la simulación en Wokwi y el montaje físico, hasta las pruebas de validación, los resultados obtenidos y las lecciones que nos deja el reto. También incluimos un modelo de negocio simple que explora cómo esta solución podría escalar más allá del aula, y documentamos honestamente el uso que le dimos a herramientas de inteligencia artificial durante el desarrollo.</p>
<hr>
<h2>2. Contexto y problemática</h2>
<h3>2.1 El fenómeno de El Niño 2026 en Cundinamarca</h3>
<p>Según el Ministerio de Ambiente y Desarrollo Sostenible, el Gobierno confirmó en junio de 2026 el inicio del fenómeno de El Niño y alertó sobre su alcance para el país [1]. Este fenómeno se traduce, en términos simples, en menos lluvia de la que estamos acostumbrados y más calor, lo que acelera la evaporación de los cuerpos de agua superficiales justo cuando más se necesitan.</p>
<p>La situación no es hipotética ni lejana: la Corporación Autónoma Regional de Cundinamarca (CAR) identificó <strong>20 municipios</strong> de la región en nivel de <strong>riesgo extremo</strong> por desabastecimiento hídrico e incendios forestales, debido al agotamiento físico de sus fuentes superficiales y reservorios locales [2]. A nivel metropolitano, las autoridades distritales tipificaron <strong>16 escenarios de riesgo crítico</strong>, y dentro de esa lista, el desabastecimiento crónico de agua potable y la caída en los niveles de los embalses principales aparecen como las amenazas de mayor impacto sistémico para la comunidad [3]. Como respuesta, la Gobernación de Cundinamarca ordenó la ejecución de planes de contingencia orientados a robustecer el monitoreo hidrometeorológico continuo [4].</p>
<h3>2.2 ¿Qué se está haciendo y qué falta?</h3>
<p>Las instituciones grandes (CAR, IDEAM, gobernación) tienen sus propias redes de monitoreo, pero esas redes están pensadas para una escala regional, no para el punto específico de una vereda, una finca o un acueducto comunitario pequeño. Ahí es donde aparece el vacío que buscamos resolver: <strong>la falta de herramientas comunitarias, locales y de bajo costo que crucen variables atmosféricas y niveles hidráulicos de forma simultánea</strong>, sin necesitar conectividad ni depender de que una entidad externa venga a instalar algo costoso.</p>
<p>Esto es clave porque el riesgo real casi nunca lo determina una sola variable. Un tanque con el nivel un poco bajo no es necesariamente una emergencia; pero un tanque con nivel bajo, temperatura alta, humedad relativa baja y mucha exposición solar sí es una combinación que anticipa un problema serio en las próximas horas. Medir solo el nivel del agua es quedarse corto: la idea de este proyecto es que el sistema <strong>razone con varias señales al mismo tiempo</strong>, tal como lo plantea la pregunta guía del reto.</p>
<h3>2.3 Caso de uso que nos guio el diseño</h3>
<p>Para no quedarnos en lo abstracto, pensamos el sistema para un escenario concreto: <strong>un tanque de almacenamiento de agua de una vereda o finca en Sabana Centro</strong>, alimentado por una fuente superficial o un pozo, donde la junta de acueducto o el mismo propietario necesita saber —sin pagar telemetría, sin necesitar señal de celular— cuándo el nivel de agua está bajando de forma peligrosa y cuándo las condiciones ambientales agravan ese riesgo (por ejemplo, más evaporación por radiación solar y calor).</p>
<hr>
<h2>3. Objetivos</h2>
<h3>3.1 Objetivo general</h3>
<p>Diseñar, simular e implementar un prototipo funcional de bajo costo basado en ESP32 que integre monitoreo hidráulico y meteorológico en tiempo real, con una lógica de fusión de señales que genere alertas tempranas de desabastecimiento hídrico, notificadas <em>in situ</em> mediante alarma física y visualización local, sin usar redes de comunicación.</p>
<h3>3.2 Objetivos específicos</h3>
<ol>
<li>Medir el nivel de agua en tiempo real mediante un sensor ultrasónico HC-SR04, con una resolución adecuada para detectar cambios relevantes en centímetros.</li>
<li>Estimar el caudal de agua mediante un sensor de pulsos tipo YF-S201 (implementado mediante un generador de pulsos como proxy de simulación), convirtiendo la frecuencia de pulso en litros por minuto.</li>
<li>Medir variables meteorológicas —temperatura, humedad relativa y presión atmosférica— mediante un sensor BME280 conectado por interfaz SPI.</li>
<li>Estimar la radiación solar/luminosidad, como proxy de la evaporación potencial, mediante un módulo de fotorresistencia (LDR).</li>
<li>Implementar una lógica de fusión que combine nivel, caudal, temperatura, humedad y luminosidad para clasificar el estado del sistema en niveles de alerta (normal, precaución, crítico).</li>
<li>Visualizar en tiempo real las variables medidas y el estado de alerta en una pantalla OLED SSD1306 conectada localmente.</li>
<li>Activar una alarma física —LEDs de severidad y buzzer— cuando el sistema detecte una condición crítica, sin depender de ningún medio de comunicación externo.</li>
</ol>
<hr>
<h2>4. Requerimientos y restricciones</h2>
<h3>4.1 Restricciones técnicas impuestas por el enunciado</h3>
<ul>
<li>El sistema debe implementarse sobre un microcontrolador embebido (ESP32, Arduino o similar); <strong>queda explícitamente prohibido usar Raspberry Pi</strong>, ya que el reto busca soluciones de bajo consumo y bajo costo típicas de sistemas embebidos, no de computadores de placa reducida.</li>
<li>La notificación debe ser <strong>in situ</strong>: el sistema debe tener una alarma física y una visualización de variables en tiempo real <strong>sin usar ninguna red ni tecnología física de comunicación</strong>. Esta restricción es la que justifica que, en nuestro diseño, la pantalla OLED y el par LEDs/buzzer sean el único canal de alerta, y no un servidor, una app móvil o una notificación push.</li>
</ul>
<h3>4.2 Requerimientos funcionales que definimos como equipo</h3>
<ul>
<li>El sistema debe tomar lecturas de todos los sensores en un ciclo regular (por ejemplo, cada 2–5 segundos), sin bloquear la actualización de pantalla ni la respuesta de la alarma.</li>
<li>Deben existir umbrales configurables por variable (nivel mínimo aceptable, temperatura máxima, humedad mínima, etc.) que determinen los estados de alerta.</li>
<li>El tiempo entre la detección de una condición crítica y la activación de la alarma debe ser de pocos segundos, no minutos, para que la notificación sea realmente útil en campo.</li>
</ul>
<h3>4.3 Requerimientos no funcionales</h3>
<ul>
<li><strong>Bajo costo:</strong> todos los componentes elegidos (HC-SR04, BME280, módulo LDR, LEDs, buzzer, ESP32) son de bajo costo y fácil consecución en el mercado local, lo cual es coherente con la idea de que comunidades rurales puedan replicar el sistema sin una inversión alta.</li>
<li><strong>Robustez ante campo:</strong> si el sistema se instalara en exterior, habría que considerar protección contra humedad y sol directo, especialmente para el módulo LDR y el HC-SR04.</li>
<li><strong>Consumo energético:</strong> aunque nuestro prototipo actual se alimenta de forma directa (USB/fuente), dejamos como trabajo futuro (sección 14) evaluar alimentación autónoma con batería y panel solar, que además tiene sentido narrativo porque el problema de fondo es, precisamente, radiación solar y evaporación.</li>
</ul>
<h3>4.4 Restricciones de diseño adicionales</h3>
<ul>
<li><strong>Económicas:</strong> el presupuesto total de componentes se mantuvo en un rango de bajo costo (ver sección 8, lista de materiales), evitando sensores de precisión industrial que encarecerían el sistema sin un beneficio proporcional para el caso de uso comunitario.</li>
<li><strong>De espacio:</strong> se buscó una disposición de cableado que evitara interferencia entre el bus SPI (BME280) y el bus I2C (OLED), dado que ambos comparten cercanía física en el ESP32.</li>
<li><strong>De escalabilidad:</strong> el diseño de un solo nodo es la base pensada para, en una fase posterior, replicarse en varios puntos de monitoreo dentro de una misma cuenca o vereda (ver sección 14).</li>
<li><strong>Temporales:</strong> el desarrollo completo del reto —diseño, simulación, montaje, pruebas y documentación— se realizó en un plazo corto de aproximadamente dos semanas, lo cual condicionó el alcance del prototipo (por ejemplo, el uso de proxies en lugar de sensores reales de caudal y radiación solar, ver sección 5).</li>
<li><strong>Regulatorias:</strong> no identificamos una normativa específica que restrinja el uso de este tipo de dispositivo en el contexto de un prototipo académico; en una fase de despliegue real en cuerpos de agua públicos, habría que revisar posibles permisos de instalación con la autoridad ambiental local (CAR).</li>
</ul>
<hr>
<h2>5. Solución propuesta</h2>
<h3>5.1 Visión general</h3>
<p>Proponemos un <strong>sistema embebido autónomo</strong> —sin backend, sin nube, sin necesidad de conectividad— que resuelve localmente todo el ciclo: <strong>sensado → fusión de señales → decisión → notificación</strong>. Todo el procesamiento y la lógica de alerta ocurren dentro del propio ESP32, y toda la interacción con el usuario ocurre en el mismo punto físico donde está instalado el sistema, a través de la pantalla OLED y la alarma física.</p>
<h3>5.2 Arquitectura en tres capas</h3>
<ol>
<li><strong>Capa de sensado:</strong> conjunto de sensores hidráulicos (HC-SR04, YF-S201) y meteorológicos (BME280, módulo LDR) que capturan el estado físico del sistema.</li>
<li><strong>Capa de procesamiento y fusión:</strong> el ESP32 procesa las lecturas, las normaliza, y aplica la lógica de fusión (ver sección 6.4) para determinar el estado de alerta.</li>
<li><strong>Capa de actuación y notificación:</strong> pantalla OLED (visualización continua de variables y estado) y alarma física (LEDs + buzzer) que comunican el resultado sin intermediarios.</li>
</ol>
<h3>5.3 Sobre el uso de sensores "proxy"</h3>
<p>Un punto que consideramos importante dejar explícito —y no esconder— es que dos de nuestros sensores están implementados como <strong>proxies</strong> en este prototipo:</p>
<ul>
<li><strong>YF-S201 (proxy: generador de pulsos).</strong> El sensor real de caudal YF-S201 funciona generando pulsos digitales proporcionales al flujo de agua que pasa por su turbina interna. En nuestro prototipo de mesa no es viable montar un circuito hidráulico real con flujo de agua controlado, así que reemplazamos la señal física por un <strong>generador de pulsos digitales</strong> que emula exactamente la salida eléctrica que produciría el sensor real ante distintos caudales. Esto nos permite validar toda la lógica de conteo de pulsos, cálculo de frecuencia y conversión a litros/minuto de forma idéntica a como se haría con el sensor físico, sin necesitar una instalación hidráulica.</li>
<li><strong>Módulo LDR (proxy de radiación solar / BH1750).</strong> La variable que realmente nos interesa para estimar evaporación potencial es la radiación solar, que idealmente se mediría con un sensor de luz calibrado como el BH1750 (que entrega lectura en lux con buena precisión). En esta fase usamos un módulo de fotorresistencia (LDR) con salida analógica y digital como aproximación de bajo costo: nos da una lectura relativa de luminosidad que sirve para las pruebas y la lógica de fusión, pero no una medición calibrada de radiación solar en W/m².</li>
</ul>
<p>Decidimos usar estos proxies de forma <strong>consciente y documentada</strong> por dos razones: primero, por las restricciones de tiempo y de montaje físico del reto (no era viable tener flujo de agua real ni un sensor BH1750 disponible a tiempo); segundo, porque nos permite validar toda la arquitectura de software —lectura, fusión, decisión, actuación— de forma independiente del sensor físico exacto, dejando el reemplazo por el sensor real como un paso de "última milla" que no afecta el resto del diseño (ver sección 14, trabajo futuro).</p>
<h3>5.4 Por qué elegimos cada sensor</h3>
<ul>
<li><strong>HC-SR04 en vez de un sensor de presión hidrostática:</strong> el ultrasónico permite una instalación no invasiva (se monta en la parte superior del tanque, sin contacto con el agua), lo que reduce riesgo de corrosión y facilita el mantenimiento, además de ser más económico.</li>
<li><strong>BME280 en vez de DHT22:</strong> el BME280 mide además presión atmosférica (el DHT22 no), y tiene mejor precisión en humedad y temperatura, lo cual es relevante porque la presión atmosférica es una variable útil para anticipar cambios de tiempo en un análisis de fusión más completo.</li>
<li><strong>ESP32 en vez de Arduino UNO:</strong> el ESP32 tiene más pines analógicos/digitales disponibles y mayor capacidad de procesamiento, lo cual facilita manejar simultáneamente los buses SPI e I2C, más las entradas digitales de pulsos, LEDs y buzzer, sin quedarse corto en pines.</li>
</ul>
<hr>
<h2>6. Diseño del sistema</h2>
<h3>6.1 Diagrama de bloques</h3>

<h3>6.2 Mapa de módulos y pines</h3>

Módulo | Función en el sistema | Interfaz | Pines ESP32
-- | -- | -- | --
YF-S201 (proxy pulsos) | Estimar caudal de agua | Pulso digital | D23
HC-SR04 | Medir nivel de agua (distancia) | Trigger / Echo digital | TRIG D5, ECHO D18
BME280 | Temperatura / Humedad / Presión | SPI | CS D4, SDI D2, SDO D13, SCK D15
SSD1306 OLED | Visualización en tiempo real | I2C | SDA D21, SCL D22
Módulo LDR | Proxy de radiación solar / evaporación potencial | Analógico + Digital | AO D34, DO D19
LEDs (verde/amarillo/rojo) | Alarma visual por nivel de severidad | Salida digital | D25, D26, D27
Buzzer | Alarma sonora | Salida digital | D32


<hr>
<h2>13. Conclusiones</h2>
<p>Retomando los objetivos planteados en la sección 3, logramos construir un prototipo que integra sensado hidráulico y meteorológico sobre un mismo ESP32, con una lógica de fusión que decide el estado de alerta combinando varias variables en vez de depender de una sola. Esto responde directamente a la pregunta guía del reto: es posible diseñar un sistema IoT de bajo costo que mida, analice y alerte localmente sobre riesgo de desabastecimiento hídrico, sin necesidad de redes de comunicación.</p>

<p>Este prototipo, aunque construido a pequeña escala y con algunas variables representadas mediante proxies, demuestra que la propuesta es técnicamente viable y coherente con la problemática real de la Sabana de Bogotá durante la crisis de El Niño 2026. El siguiente paso natural, que dejamos planteado en la sección 14, es acercar cada vez más el prototipo a un sensor real desplegado en campo.</p>
<hr>
<h2>14. Retos y trabajo futuro</h2>
<h3>14.1 Retos técnicos que enfrentamos</h3>
<ul>
<li>Coordinar el cableado del bus SPI (BME280) y el bus I2C (OLED) sin interferencia, dado que ambos comparten cercanía física en el ESP32.</li>
<li>Calibrar el umbral digital del módulo LDR para evitar falsos disparos por ruido en condiciones de luz intermedia.</li>
<li>Manejar el tiempo de respuesta del HC-SR04 sin bloquear el resto del sistema (uso de <code>millis()</code> en vez de <code>delay()</code>).</li>
<li>Trabajar bajo un plazo corto, lo que obligó a priorizar la validación de la lógica de fusión por encima de tener sensores 100% reales en todos los frentes.</li>
</ul>
<h3>14.2 Trabajo futuro</h3>
<ul>
<li>Reemplazar los proxies actuales por sensores reales: un <strong>BH1750</strong> para radiación solar/luminosidad calibrada, y un sensor <strong>YF-S201</strong> físico integrado a una instalación hidráulica real con flujo de agua controlado.</li>
<li>Añadir almacenamiento local (tarjeta SD) para mantener un histórico de lecturas, útil para análisis posteriores aunque el sistema siga funcionando sin conectividad externa.</li>
<li>Escalar el diseño de un solo nodo a <strong>múltiples nodos distribuidos</strong> en distintos puntos de una misma cuenca o vereda, permitiendo comparar condiciones entre puntos.</li>
<li>Incorporar una fuente de energía autónoma (panel solar + batería), lo cual tiene sentido no solo práctico sino narrativo: el mismo fenómeno de radiación solar que agrava la evaporación podría aprovecharse para alimentar el propio sistema de monitoreo.</li>
</ul>
<hr>
<h2>15. Uso de Inteligencia Artificial</h2>
<p>Durante el desarrollo de este reto, el equipo consultó a .....</strong> como apoyo técnico y de redacción.</p>
<ol>
<li><strong>Herramienta consultada:
<li><strong>Enlace de la conversación / preguntas exactas realizadas:
<li><strong>Validación de la respuesta y aplicación a la solución:
</ol>

<hr>
<h2>16. Anexos</h2>
<ul>
<li><strong>Código fuente completo y comentado:
<li><strong>Esquemático completo en alta resolución:
<li><strong>Hojas de datos (datasheets):
<li><strong>Video demostrativo (máx. 5 minutos):
<li><strong>Material adicional:
</ul>
<hr>
<h3>Referencias</h3>
<p>[1] Ministerio de Ambiente y Desarrollo Sostenible, "Gobierno confirma inicio del fenómeno de El Niño y alerta sobre su alcance," Minambiente, Bogotá, Colombia, jun. 2026.
[2] Caracol Radio, "Fenómeno del Niño: los municipios en Cundinamarca con mayor riesgo de desabastecimiento de agua," jun. 16, 2026.
[3] Infobae, "Fenómeno de El Niño en Colombia: estos son los 16 escenarios de riesgo que podría vivir Bogotá," jul. 8, 2026.
[4] Gobernación de Cundinamarca, "Plan de Contingencia para el Fenómeno de El Niño," Unidad Administrativa Especial para la Gestión del Riesgo de Desastres (UAEGRD), 2026.</p></body></html><!--EndFragment-->
</body>
</html>