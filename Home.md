# 🌿 Documentación Técnica: Nodo Quetzal — Sistema IoT de Monitoreo Ambiental para la Sabana Centro

Bienvenido a la wiki del proyecto **Nodo Quetzal**, un sistema IoT de tres capas (Edge → Gateway → Cloud) para el monitoreo en tiempo real de la calidad del aire y variables meteorológicas en la subregión de Sabana Centro, Cundinamarca (Colombia). El sistema integra un **ESP32** como nodo sensor, una **Raspberry Pi 5** como Gateway IoT con base de datos local y módulo de Inteligencia Artificial (**Gemini 2.0 Flash**), y un **Dashboard Global en Ubidots** accesible desde cualquier parte de Colombia. Toda la comunicación se realiza mediante el protocolo **MQTT** de extremo a extremo.


---

## Estructura de la Documentación

### 1. [Resumen General, Motivación y Justificación](1.-Resumen-General,-Motivación-y-Justificación)
Contextualización del problema ambiental de la Sabana Centro, objetivos del proyecto y justificación técnica del monitoreo descentralizado.

### 2. [Solución Propuesta: Arquitectura, Umbrales y Lógica de Fusión](2.-Solución-Propuesta)
Arquitectura de tres capas del sistema, **diagramas UML**, definición científica de **umbrales para todas las variables**, sistema de **semaforización LED + Buzzer**, motor de reglas de **Fusión de Datos** y comunicación **MQTT Edge-to-Cloud**.

### 2.5. [Montaje Físico, Diagrama de Cableado y Carcasa 3D](2.5.-Montaje-Físico-y-Guía-de-Replicabilidad)
Bill of Materials (BOM) actualizado, diagrama de conexiones pin a pin, gestión de energía con **LM2596**, integración del **PMS5003** y **módulo buzzer**, y documentación de la **carcasa impresa en 3D**.

### 3. [Código Fuente Explicado — Firmware ESP32](3.-Código-Fuente-Explicado)
Walkthrough detallado del firmware (`main.cpp`), incluyendo el servidor web embebido, la tarea FreeRTOS de sensores, la compensación κ-Köhler, el motor de reglas lógicas y el **cliente MQTT con PubSubClient** para transmisión al Gateway.

### 3.5. [Gateway IoT — Código del Gateway (Raspberry Pi)](3.5.-Gateway-IoT-y-Código-del-Gateway-(Raspberry-Pi))
Documentación completa del `gateway.py`: **doble cliente MQTT** (local + Ubidots), **base de datos SQLite** (`historial_aire.db`), **módulo de Inteligencia Artificial con Gemini 2.0 Flash**, sistema de hilos paralelos y tolerancia a fallos.

### 4. [Investigación Científica: Calibración y Fusión de Datos](4.-Investigación-Científica)
Documento de investigación completo que fundamenta las decisiones técnicas: marcos regulatorios (OMS 2021, Resolución 2254), fisicoquímica del MQ-135, corrección higroscópica del PMS5003 y detección de inversión térmica.

### 4.5. [Plataforma Cloud, Dashboard Global y Seguridad](4.5.-Plataforma-Cloud,-Dashboard-Global-y-Seguridad)
Documentación de la integración con **Ubidots** como plataforma IoT en la nube, configuración de widgets del dashboard, modelo de **Control de Acceso Basado en Roles (RBAC)** y arquitectura de acceso local + global.

### 5. [Configuración Experimental, Resultados y Análisis](5.-Configuración-Experimental,-Resultados-y-Análisis)
Resultados de las pruebas con hardware real (PMS5003, LM2596), validación de sensores y análisis de datos atmosféricos de la Sabana Centro.

### 6. [Autoevaluación del Protocolo de Pruebas](6.-Autoevaluación-del-Protocolo-de-Pruebas)
Inyección de fallos, stress testing, validación del motor de reglas y efectividad de las alertas multimodales (LED + Buzzer + Dashboard).

### 7. [Protocolo de Replicabilidad](7.-Protocolo-de-Replicabilidad)
Guía paso a paso para que un tercero pueda **replicar, ensamblar, programar y validar** el sistema completo de tres capas (ESP32 + Raspberry Pi + Ubidots) desde cero.

### 8. [Conclusiones, Retos, Trabajo Futuro y Referencias](8.-Conclusiones,-Retos,-Trabajo-Futuro-y-Referencias)
Lecciones aprendidas, bibliografía académica y propuestas de escalabilidad.

### 9. [Declaración del Uso de la IA](9.-Uso-de-la-IA)
Herramientas de Inteligencia Artificial utilizadas durante el desarrollo **y** como módulo funcional del sistema (Gemini 2.0 Flash).

### 10. [Video de Validación y Equipo de Trabajo](10.-Video-de-Validación-y-Equipo-de-Trabajo)
Demostración audiovisual y perfiles de los integrantes.

---

*Proyecto desarrollado para la subregión de Sabana Centro, Colombia (aprox. 2.600 msnm) — Universidad de la Sabana, 2026-1.*
