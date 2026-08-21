# 2. Contexto Regional y Planteamiento del Problema

[![Volver al Inicio](https://img.shields.io/badge/Wiki-Home-blue.svg)](Home)

## 2.1. El Fenómeno de El Niño 2026 en la Sabana de Bogotá y Cundinamarca
Durante el año 2026, la confirmación oficial del inicio anticipado del **Fenómeno de El Niño (ENSO)** por parte del Gobierno Nacional de Colombia y el **Instituto de Hidrología, Meteorología y Estudios Ambientales (IDEAM)** [1] ha extremado drásticamente la vulnerabilidad ambiental, climática e hidrológica en el departamento de Cundinamarca y, de manera especial, en la provincia de **Sabana Centro**.

La disponibilidad, regulación y acceso al agua dulce en esta zona representa una amenaza crítica para:
1. **Seguridad Hídrica Poblacional**: Riesgo de racionamiento severo de agua potable para más de 500,000 habitantes en cabeceras municipales y sectores veredales dispersos.
2. **Desarrollo Agroindustrial y Floricultor**: Caída sustancial en los caudales concesionados para riego agrícola y actividades pecuarias intensivas.
3. **Salud Pública y Ecosistemas**: Reducción de los caudales ecológicos mínimos en los ríos Bogotá, Neusa, Frío y Chicú, elevando la concentración de contaminantes y propiciando incendios de cobertura vegetal.

---

## 2.2. Diagnóstico Institucional: Evaluación de Vulnerabilidad de la CAR
Los análisis técnicos de la **Corporación Autónoma Regional de Cundinamarca (CAR)** han identificado formalmente a **20 municipios** del departamento en nivel de riesgo extremo por desabastecimiento hídrico e incendios forestales debido al agotamiento físico de sus fuentes superficiales y reservorios locales [2].

```
+-----------------------------------------------------------------------------------+
|               FACTORES CONCURRENTES DE CRISIS HÍDRICA EN SABANA CENTRO            |
+-----------------------------------------------------------------------------------+
| 1. Disminución persistente de las precipitaciones en cuencas altas abastecedoras. |
| 2. Incremento acelerado de la evaporación potencial por radiación solar cenital.  |
| 3. Sobredemanda antrópica por distritos de riego e industrias manufactureras.     |
| 4. Caída crítica en los niveles de almacenamiento de embalses principales.        |
+-----------------------------------------------------------------------------------+
```

A nivel metropolitano, las autoridades distritales y departamentales han tipificado **16 escenarios de riesgo crítico** [3], [4], dentro de los cuales el desabastecimiento crónico de agua potable y la caída intempestiva en los niveles de embalses representan las amenazas de mayor impacto socioeconómico.

---

## 2.3. Limitaciones de las Redes Tradicionales y Justificación IoT
Frente a las contingencias climáticas, los planes sectoriales ordenan robustecer el monitoreo hidrometeorológico. Sin embargo:
- La topografía andina quebrada y la velocidad de mutación de los microclimas locales generan vacíos de información en zonas veredales.
- Las comunidades no cuentan con herramientas locales que **crucen en tiempo real variables atmosféricas (temperatura, humedad, presión, radiación) y variables hidráulicas (nivel de reservorio y caudal)**.
- La dependencia exclusiva de redes celulares o satelitales deja desprotegidas a las estaciones en momentos de corte de energía o caída de enlace de datos.

Por ello, se requiere una infraestructura de vigilancia distribuida basada en **Internet de las Cosas (IoT) con procesamiento en el borde (*Edge Computing*)**, capaz de emitir **alertas tempranas in situ** a operadores de acueductos comunitarios y autoridades locales sin el uso de redes de comunicación convencionales.

---

## 2.4. Definición del Reto y Pregunta Guía

### Reto Planteado:
> *Desarrollar un prototipo funcional de un sistema IoT de bajo costo para monitorear la disponibilidad y escasez de agua en puntos críticos de suministro y almacenamiento en la región Sabana Centro (Cundinamarca), y alertar rápidamente a la comunidad y autoridades locales ante niveles de desabastecimiento o sequía peligrosos.*

### Pregunta Guía de Ingeniería:
> *¿Cómo diseñar un sistema IoT que mida y analice en tiempo real el nivel y/o caudal del agua, la evaporación potencial y variables meteorológicas (radiación solar, temperatura, humedad y presión atmosférica) en la región Sabana Centro (Cundinamarca), que combine múltiples señales ambientales críticas mediante lógica de fusión para generar alertas válidas y emita alertas tempranas in situ a las autoridades locales de manera efectiva, sin el uso de redes de comunicación convencionales?*

---

## 2.5. Referencias del Contexto
- **[1]** Ministerio de Ambiente y Desarrollo Sostenible, "Gobierno confirma inicio del fenómeno de El Niño y alerta sobre su alcance," Minambiente, Bogotá, Colombia, Jun. 2026.
- **[2]** Caracol Radio, "Fenómeno del Niño: los municipios en Cundinamarca con mayor riesgo de desabastecimiento de agua," Caracol Radio Bogotá, Jun. 16, 2026.
- **[3]** Infobae, "Fenómeno de El Niño en Colombia: estos son los 16 escenarios de riesgo que podría vivir Bogotá," Infobae Colombia, Jul. 08, 2026.
- **[4]** Gobernación de Cundinamarca, "Plan de Contingencia para el Fenómeno de El Niño," UAEGRD, Bogotá, Colombia, Inf. Técnico, 2026.