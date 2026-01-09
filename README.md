# GPC Intelligence - Dashboard de Telemetría Avanzada 🚛

> **Plataforma de Auditoría Operativa y Análisis de Eficiencia de Flotas.**
> *Visualización de métricas críticas: Combustible, Ralentí y Geocercas.*

---

## 🎯 Propósito del Proyecto

El **GPC (Goratrack Performance Center)** es un tablero de control estratégico diseñado para transformar los datos crudos de telemetría GPS en inteligencia de negocios accionable. Este dashboard específico analiza el comportamiento operativo de unidades de carga pesada (Ej. Unidad HM-07), permitiendo a los gerentes de flota detectar fugas de capital, ineficiencias operativas y validar el cumplimiento de políticas de ruta.

### 🚀 Capacidades Técnicas

* **📊 Auditoría de Combustible:** Comparativa visual entre *Cargas Registradas* vs. *Consumo Real*, con validación de geolocalización en estaciones autorizadas.
* **🛑 Análisis de Ralentí (Idling):** Detección de tiempos muertos con motor encendido. Clasificación de eventos en "Bajo Impacto" o "Crítico" (ej. 33.8% de tiempo en ralentí).
* **🗺️ Mapeo Geoespacial:** Integración de **Leaflet.js** para visualizar la ruta crítica.
    * *Capa de Eventos:* Marcadores interactivos de paradas y cargas.
    * *Heatmaps:* Mapas de calor para identificar zonas de alta densidad de detención.
* **📉 Scoring Operativo:** Algoritmo de calificación (0-100) basado en la relación Eficiencia/Ralentí.

---

## 🛠️ Stack Tecnológico

Desarrollado con una arquitectura *Frontend-First* para garantizar velocidad de carga y visualización en tiempo real.

| Componente | Tecnología | Uso |
| :--- | :--- | :--- |
| **Visualización** | **Chart.js / ApexCharts** | Gráficos de dispersión y tendencias de consumo. |
| **Mapas** | **Leaflet + OpenStreetMap** | Cartografía interactiva y capas de calor. |
| **UI/UX** | **CSS Grid & Flexbox** | Diseño responsivo tipo "Cockpit" oscuro para baja fatiga visual. |
| **Data Binding** | **JSON / JS Puro** | Ingesta de datos estructurados de sensores telemétricos. |

---

## 📸 Vistazo al Dashboard

### 1. Panel de KPIs y Diagnóstico con IA
Resumen ejecutivo que califica la operación y utiliza algoritmos para sugerir acciones correctivas (ej. "Auditar tiempos de espera en Mundo Nuevo").
> *Visualiza consumo total, kilómetros recorridos y horas de motor.*

### 2. Mapa Interactivo de Eventos
Herramienta de investigación forense que permite al auditor hacer zoom en cada parada, ver la duración exacta y el motivo (Carga de combustible, Descanso, Tráfico).

---

## 🔒 Nota de Confidencialidad

Este repositorio contiene una **versión de demostración (Demo Build)** con datos anonimizados o históricos de la unidad *HM-07* para fines de portafolio técnico. Los algoritmos de conexión en tiempo real a la API de Goratrack y las credenciales de base de datos se mantienen en repositorios privados (Private Repos).

---
**Desarrollado por:**
**William Velázquez Valenzuela**
*Director de Tecnologías | Pixmedia Agency*
