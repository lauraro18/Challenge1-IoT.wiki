# 1. Introducción y Marco General

[![Volver al Inicio](https://img.shields.io/badge/Wiki-Home-blue.svg)](Home)

> **Universidad de La Sabana | Facultad de Ingeniería (2026-2)**  
> **Integrantes:** Andrés Felipe Azcona Gómez, Martín Polo Santini, Laura Sofía González Rodríguez  
> **Docente:** Andrés Felipe Beltrán Pinzón (`@afbeltranp`)

---

## 1.1. Resumen Ejecutivo
El proyecto **IoT-HydroAlert** constituye una solución de ingeniería ciberfísica embebida diseñada para mitigar el impacto del **desabastecimiento hídrico** en la provincia de **Sabana Centro (Cundinamarca, Colombia)** durante eventos hidrometeorológicos extremos, tales como el Fenómeno de El Niño 2026. 

El sistema implementa un nodo autónomo de adquisición y procesamiento en el borde (*Edge Computing*) basado en el microcontrolador **ESP32 DevKit V1**, integrando transductores de nivel por ultrasonido (**HC-SR04**), flujo volumétrico (**YF-S201**), variables termodinámicas de la atmósfera (**BME280/BMP180/DHT22**) y radiación solar / iluminancia (**BH1750/LDR**).

A través de un motor determinístico de **fusión sensorial**, el sistema correlaciona el ritmo de extracción y vaciado de los reservorios con la demanda evaporativa potencial del aire, generando alertas tempranas **in situ** (mediante visualización OLED SSD1306, semaforización LED y alarma acústica activa de $85\text{ dB}$) sin requerir cobertura celular ni infraestructura de red comercial.

---

## 1.2. Motivación
La región de Sabana Centro concentra uno de los clústeres agroindustriales y floricultores más intensivos de Colombia, al tiempo que sostiene una creciente población urbana en municipios como Chía, Cajicá, Zipaquirá, Sopó, Tabio, Tenjo, Cogua, Nemocón, Tocancipá y Gachancipá. Durante los periodos de sequía severa:
- Las precipitaciones en las cuencas altas abastecedoras sufren caídas superiores al $60\%$.
- La radiación solar y las temperaturas diurnas alcanzan picos que aceleran la evaporación directa en reservorios y canales a cielo abierto.
- Los acueductos comunitarios veredales carecen de sistemas automáticos de monitoreo continuo, enterándose del agotamiento de la fuente cuando las redes de distribución entran en succión de aire y los tanques alcanzan su nivel muerto.

Este proyecto nace de la necesidad de dotar a las comunidades rurales y operadores locales de una herramienta tecnológica accesible, confiable y de respuesta inmediata que empodere la toma de decisiones preventivas de racionamiento.

---

## 1.3. Justificación Ingenieril y Social
1. **Factibilidad Económica**: Las estaciones hidrometeorológicas comerciales con telemetría satelital o celular poseen costos de adquisición que oscilan entre \$3,000 y \$10,000 USD, inalcanzables para una junta de acción comunal o un pequeño distrito de riego. **IoT-HydroAlert** se consolida con un costo de lista de materiales (**BOM**) inferior a **\$32.00 USD**.
2. **Independencia de Redes de Telecomunicaciones**: En la topografía andina quebrada, las comunicaciones celulares sufren intermitencias y puntos ciegos. El sistema de notificación **in situ** garantiza que la alarma acústica y visual opere de forma ininterrumpida y en tiempo real ($<250\text{ ms}$ de latencia de refresco).
3. **Fusión Sensorial en el Borde (*Edge Perception*)**: La integración simultánea de nivel, caudal, temperatura, humedad, presión y radiación permite discernir entre un vaciado por consumo regulado y un agotamiento crítico agravado por demanda evaporativa extrema.

---

## 1.4. Mapa de Navegación de la Documentación
- **[Home - Documento Maestro Integral](Home)**
- **[2. Contexto y Problemática](Contexto-y-problemática)**
- **[3. Objetivos y Alcance](Home#3-objetivos)**
- **[4. Requerimientos y Restricciones](Home#4-requerimientos-y-restricciones-de-diseño)**
- **[5. Solución Propuesta](Home#5-solución-propuesta-y-arquitectura-conceptual)**
- **[6. Diseño del Sistema (UML, Fórmulas y Esquemático)](Home#6-diseño-detallado-del-sistema)**
- **[7. Simulación Virtual en Wokwi](Home#7-simulación-en-entorno-virtual-wokwi)**
- **[8. Implementación del Hardware Físico](Home#8-implementación-del-prototipo-físico)**
- **[9. Pruebas y Validación Experimental](Home#9-protocolo-de-pruebas-y-validación)**
- **[10. Resultados y Análisis](Home#10-resultados-experimentales-y-análisis-de-desempeño)**
- **[11. Autoevaluación del Protocolo de Pruebas](Home#11-autoevaluación-del-protocolo-de-pruebas)**
- **[12. Modelo de Negocio (Canvas y BOM)](Home#12-modelo-de-negocio-y-análisis-económico)**
- **[13. Roles y Matriz de Contribuciones](Home#13-roles-y-matriz-de-contribuciones)**
- **[14. Conclusiones y Trabajo Futuro](Home#14-conclusiones-retos-técnicos-y-trabajo-futuro)**
- **[15. Declaración de Uso de Inteligencia Artificial](Home#15-declaración-del-uso-de-inteligencia-artificial)**
- **[16. Anexos y Referencias IEEE](Home#16-anexos-y-referencias-bibliográficas)**