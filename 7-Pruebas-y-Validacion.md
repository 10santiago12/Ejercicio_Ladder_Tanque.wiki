# 7. Pruebas y validación

## 7.1 Pruebas en hardware (OpenPLC + ESP32)

Se probaron los 5 casos moviendo el dip switch:

| Escenario | B1 B2 B3 | Salida esperada | ¿Cumple? |
|---|:-:|---|:-:|
| Vacío | 0 0 0 | H4 | ✅ |
| Bajo | 1 0 0 | H2 | ✅ |
| Correcto | 1 1 0 | H1 | ✅ |
| Alto | 1 1 1 | H3 | ✅ |
| Error | 0 0 1 / 0 1 0 / 0 1 1 / 1 0 1 | H5 | ✅ |

<!-- IMAGEN 8: foto del hardware, caso Vacío -->
<!-- (completar con las fotos de cada caso: Bajo, Correcto, Alto, Error) -->

> ⚠️ Pendiente: confirmar el comportamiento final con el pull-down externo y marcar la columna "¿Cumple?" con lo que realmente se observó.

## 7.2 Sketches de prueba (Arduino) para aislar fallas

Cuando algo fallaba, usé sketches simples para saber si el problema era de hardware o de lógica:

1. **Chase de LEDs + prueba 1:1 de switches:** enciende los LEDs en secuencia al arrancar (confirma el cableado de salidas) y luego cada switch prende un LED sin relación con la lógica real.
2. **Lógica real standalone (sin OpenPLC):** implementa la tabla de verdad directo en Arduino con pull-up interno y switches a GND, para validar la lógica antes de depender de OpenPLC.
3. **Diagnóstico con puente directo:** un jumper de GPIO a GND (saltándose el switch). Si la variable cambia en el Monitor Serie, el problema está en el switch o el cableado; si no cambia, está en el código o en la subida.

---

⬅️ [[Hardware real|6-Hardware-Real]] | ➡️ [[Problemas y soluciones|8-Problemas-y-Soluciones]]
