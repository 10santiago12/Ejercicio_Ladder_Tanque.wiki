# 1. Resumen

En este proyecto se automatizó el monitoreo del nivel de un tanque de líquido químico usando **lógica ladder**. La idea es saber en todo momento si el tanque está vacío, bajo, correcto o alto (o si los sensores están dando datos que no tienen sentido), para así reducir el consumo de energía y el desperdicio de líquido.

El trabajo se hizo en dos partes:

* **CODESYS:** diseño del programa ladder y de un **HMI** que simula el proceso (control combinacional).
* **OpenPLC + hardware real:** el mismo programa se cargó en una **ESP32** con LEDs como salidas y un **dip switch** que simula los sensores.

## Objetivos

1. Diseñar la lógica combinacional a partir de una tabla de verdad.
2. Implementar la lógica en ladder y simularla con un HMI en CODESYS.
3. Validar el funcionamiento con un prototipo físico en OpenPLC.
4. Documentar el proceso, incluyendo los errores que fueron saliendo.

## Herramientas

| Herramienta | Para qué se usó |
|---|---|
| CODESYS | Ladder + HMI + simulación |
| OpenPLC Editor | Ladder para el hardware real |
| ESP32 WROOM (DevKit) | "PLC" físico |
| 32x8.com | Verificar y simplificar las ecuaciones |

---

⬅️ [[Inicio|Home]] | ➡️ [[Diseño del sistema|2-Diseno-del-Sistema]]
