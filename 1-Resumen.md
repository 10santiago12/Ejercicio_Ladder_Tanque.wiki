# 1. Resumen

## 1.1 Contexto

En procesos con líquidos químicos, no saber el nivel real de un tanque produce dos problemas: sobrellenado (derrames, desperdicio y riesgo para la seguridad) y operación con el tanque vacío (bombas trabajando en seco y gasto de energía innecesario). Por eso el monitoreo de nivel es una de las aplicaciones más típicas de los PLC. Hoy además suele integrarse a sistemas de supervisión dentro de la Industria 4.0 y el Internet Industrial de las Cosas (IIoT) [7].

En este proyecto se automatizó ese monitoreo con **lógica combinacional en Ladder Diagram (LD)**, uno de los lenguajes gráficos definidos por IEC 61131-3 [4]. La solución se desarrolló en dos etapas:

1. **CODESYS:** programación ladder y diseño de un **HMI** que simula el proceso y permite probar todas las combinaciones de sensores sin hardware [1].
2. **OpenPLC + ESP32:** el mismo diseño se pasó a OpenPLC, un PLC de código abierto compatible con IEC 61131-3 [2], [3], y se cargó en una **ESP32**. Los sensores se simulan con un **dip switch** y las luces de señalización con **LEDs** [5]. Usar hardware de bajo costo con OpenPLC es una alternativa ya usada para prototipado y formación en automatización [6].

## 1.2 Abstract (English)

This project automates the level monitoring of a chemical liquid tank using combinational logic programmed in Ladder Diagram (IEC 61131-3). Three discrete level sensors (B1, B2, B3) are evaluated to drive five indicator outputs: *Empty*, *Low*, *Correct*, *High* and *Error*. The *Error* output flags physically impossible sensor combinations. The logic was first validated in CODESYS through a custom HMI that animates the tank level, and then deployed with OpenPLC on an ESP32 prototype, using a DIP switch as sensor emulator and LEDs as pilot lights. The project also documents the hardware issues found during deployment, mainly floating inputs, which were solved with external pull-down resistors.

## 1.3 Objetivos

**General:** diseñar, implementar y validar un sistema de monitoreo de nivel para un tanque químico usando programación ladder, tanto en simulación como en un prototipo físico.

**Específicos:**

1. Obtener la lógica de control a partir de una tabla de verdad y simplificarla.
2. Implementar la lógica en ladder en CODESYS y documentar cada red.
3. Diseñar un HMI que muestre el estado del tanque con animaciones, colores y mensajes.
4. Implementar el mismo programa en OpenPLC y validarlo en hardware real con una ESP32.
5. Documentar los problemas encontrados, su causa raíz y cómo se solucionaron.

## 1.4 Requisitos y cumplimiento

| Requisito | Cómo se cumple | Sección |
|---|---|---|
| Lógica ladder para monitorear el nivel | 5 redes documentadas (Alto, Correcto, Bajo, Vacío, Error) | [3](3-Implementacion-en-CODESYS), [5](5-Implementacion-en-OpenPLC) |
| HMI en CODESYS que simule el proceso | Botones de sensores, lámparas H1–H5 con código de colores y tanque animado | [3](3-Implementacion-en-CODESYS) |
| Validación por simulación | Estados Vacío, Bajo, Correcto, Alto y Error probados en modo simulación | [4](4-Simulacion-en-CODESYS) |
| Validación con hardware real (OpenPLC) | ESP32 + dip switch + LEDs, con los 8 casos probados | [6](6-Hardware-Real), [7](7-Pruebas-y-Validacion) |
| Detección de fallas de sensores | Salida `Error` para las 4 combinaciones físicamente imposibles | [2](2-Diseño-del-Sistema) |
| Documentación del proceso | Esta wiki | — |

## 1.5 Herramientas

| Herramienta | Uso en el proyecto |
|---|---|
| CODESYS V3 | Programación ladder, HMI (Visualization) y simulación [1] |
| OpenPLC Editor | Programación ladder y generación del firmware para la ESP32 [3] |
| ESP32 WROOM-32 (DevKit) | Controlador físico del prototipo [5] |
| 32x8.com | Verificación de la simplificación booleana |
| Multímetro | Continuidad del dip switch y verificación de niveles de voltaje |
