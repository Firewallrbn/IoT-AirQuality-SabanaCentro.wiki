# 🌿 Documentación Técnica: Nodo Quetzal — Monitoreo Ambiental IoT para la Sabana Centro

Bienvenido a la wiki del proyecto **Nodo Quetzal**, un sistema IoT autónomo de monitoreo de calidad del aire y variables meteorológicas desplegado en la subregión de Sabana Centro, Cundinamarca (Colombia). El dispositivo integra sensores de bajo costo con algoritmos de **fusión de datos** (Data Fusion) y un **servidor web embebido** que permite la consulta remota desde cualquier navegador en la red local.


---

## Estructura de la Documentación

### 1. [Resumen General, Motivación y Justificación](1.-Resumen-General,-Motivación-y-Justificación)
Contextualización del problema ambiental de la Sabana Centro, objetivos del proyecto y justificación técnica del monitoreo descentralizado.

### 2. [Solución Propuesta: Arquitectura, Umbrales y Lógica de Fusión](2.-Solución-Propuesta)
Arquitectura modular del sistema, **diagramas UML**, definición científica de **umbrales para todas las variables**, sistema de **semaforización LED + Buzzer** y el motor de reglas de **Fusión de Datos** que combina múltiples señales ambientales.

### 2.5. [Montaje Físico, Diagrama de Cableado y Carcasa 3D](2.5.-Montaje-Físico-y-Guía-de-Replicabilidad)
Bill of Materials (BOM) actualizado, diagrama de conexiones pin a pin, gestión de energía con **LM2596**, integración del **PMS5003** y **módulo buzzer**, y documentación de la **carcasa impresa en 3D**.

### 3. [Código Fuente Explicado](3.-Código-Fuente-Explicado)
Walkthrough detallado del firmware (`main.cpp`), explicación bloque por bloque del servidor web embebido, la tarea FreeRTOS de sensores, la compensación κ-Köhler y el motor de reglas lógicas.

### 4. [Investigación Científica: Calibración y Fusión de Datos](4.-Investigación-Científica)
Documento de investigación completo que fundamenta las decisiones técnicas: marcos regulatorios (OMS 2021, Resolución 2254), fisicoquímica del MQ-135, corrección higroscópica del PMS5003 y detección de inversión térmica.

### 5. [Configuración Experimental, Resultados y Análisis](5.-Configuración-Experimental,-Resultados-y-Análisis)
Resultados de las pruebas con hardware real (PMS5003, LM2596), validación de sensores y análisis de datos atmosféricos de la Sabana Centro.

### 6. [Autoevaluación del Protocolo de Pruebas](6.-Autoevaluación-del-Protocolo-de-Pruebas)
Inyección de fallos, stress testing, validación del motor de reglas y efectividad de las alertas multimodales (LED + Buzzer + Dashboard).

### 7. [Protocolo de Replicabilidad](7.-Protocolo-de-Replicabilidad)
Guía paso a paso para que un tercero pueda **replicar, ensamblar, programar y validar** el Nodo Quetzal desde cero.

### 8. [Conclusiones, Retos, Trabajo Futuro y Referencias](8.-Conclusiones,-Retos,-Trabajo-Futuro-y-Referencias)
Lecciones aprendidas, bibliografía académica y propuestas de escalabilidad.

### 9. [Declaración del Uso de la IA](9.-Uso-de-la-IA)
Herramientas de Inteligencia Artificial utilizadas, prompts relevantes y proceso de validación.

### 10. [Video de Validación y Equipo de Trabajo](10.-Video-de-Validación-y-Equipo-de-Trabajo)
Demostración audiovisual y perfiles de los integrantes.

---

*Proyecto desarrollado para la subregión de Sabana Centro, Colombia (aprox. 2.600 msnm) — Universidad de la Sabana.*
