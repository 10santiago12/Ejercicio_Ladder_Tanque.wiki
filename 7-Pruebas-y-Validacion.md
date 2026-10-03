# 7. Pruebas y validación

## 7.1 Pruebas en hardware (OpenPLC + ESP32)

Con el firmware de OpenPLC cargado en la ESP32, se recorrieron las 8 combinaciones con el dip switch. El criterio de aceptación es el mismo que en simulación: para cada combinación debe encenderse **un solo LED**, el que indica la tabla de verdad.

| # | B1 B2 B3 | LED esperado | LED observado | Resultado |
|:-:|:-:|---|---|:-:|
| 0 | 0 0 0 | H4 Vacío | | ⬜ |
| 4 | 1 0 0 | H2 Bajo | | ⬜ |
| 6 | 1 1 0 | H1 Correcto | | ⬜ |
| 7 | 1 1 1 | H3 Alto | | ⬜ |
| 1 | 0 0 1 | H5 Error | | ⬜ |
| 2 | 0 1 0 | H5 Error | | ⬜ |
| 3 | 0 1 1 | H5 Error | | ⬜ |
| 5 | 1 0 1 | H5 Error | | ⬜ |

> ⚠️ Pendiente: llenar la columna "LED observado" y cambiar ⬜ por ✅ (o ❌) según lo observado con la versión final del circuito (con pull-down externo).

## 7.2 📷 Fotos de las pruebas en hardware real

| Caso | Foto |
|---|---|
| Vacío (000) | 📷 *Figura 7.1 — espacio para foto* |
| Bajo (100) | 📷 *Figura 7.2 — espacio para foto* |
| Correcto (110) | 📷 *Figura 7.3 — espacio para foto* |
| Alto (111) | 📷 *Figura 7.4 — espacio para foto* |
| Error (001) | 📷 *Figura 7.5 — espacio para foto* |
| Error (010) | 📷 *Figura 7.6 — espacio para foto* |
| Error (011) | 📷 *Figura 7.7 — espacio para foto* |
| Error (101) | 📷 *Figura 7.8 — espacio para foto* |

## 7.3 Diagnóstico por aislamiento

Durante el montaje hubo lecturas erróneas. Para saber si el problema estaba en el hardware o en la lógica, se usaron pruebas por separado con sketches de Arduino:

| Prueba | Qué verifica | Cómo se interpreta |
|---|---|---|
| Barrido de LEDs (*chase*) | Cableado de las 5 salidas | Si un LED no enciende en la secuencia, el problema es de cableado o del LED |
| Switch → LED (1:1) | Cableado de las 3 entradas | Cada switch prende un LED fijo, sin usar la lógica del tanque |
| Lógica completa en Arduino | La tabla de verdad sin OpenPLC | Si funciona aquí y no en OpenPLC, el problema está en la configuración de OpenPLC |
| Puente GPIO → GND | El switch y su cableado | Si la lectura cambia en el monitor serie con el puente, el switch o su cableado fallan; si no cambia, el problema está en el código o en la carga |

Separar las pruebas así permitió encontrar la causa real de las fallas: entradas flotantes (ver [Problemas y soluciones](8-Problemas-y-Soluciones)).
