# 7. Pruebas y validación

## 7.1 Pruebas en hardware (OpenPLC + ESP32)

Con el firmware de OpenPLC cargado en la ESP32, se recorrieron las combinaciones con el dip switch. El criterio de aceptación es el mismo que en simulación: para cada combinación debe encenderse **un solo LED**, el que indica la tabla de verdad.

En el protoboard los LEDs van, de izquierda a derecha: **azul (Vacío) · amarillo-verde (Bajo) · verde (Correcto) · amarillo (Alto) · rojo (Error)**.

| Escenario | B1 B2 B3 | LED esperado | Resultado | Figura |
|---|:-:|---|:-:|:-:|
| Vacío | 0 0 0 | H4 azul | ✅ | 7.1 |
| Bajo | 1 0 0 | H2 amarillo-verde | ✅ | 7.2 |
| Correcto | 1 1 0 | H1 verde | ✅ | 7.3 |
| Alto | 1 1 1 | H3 amarillo | ✅ | 7.4 |
| Error | combinaciones inválidas | H5 rojo | ✅ | 7.5 – 7.8 |

**Resultado:** el prototipo respondió igual que la simulación. En cada combinación se encendió un solo LED, el esperado, y los casos inválidos activaron la indicación de error.

## 7.2 Fotos de las pruebas en hardware real

<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/10santiago12/Ejercicio_Ladder_Tanque/main/images/Montaje_1.JPEG" width="400"><br><em>Figura 7.1. Vacío: LED azul (H4).</em></td>
    <td align="center"><img src="https://raw.githubusercontent.com/10santiago12/Ejercicio_Ladder_Tanque/main/images/Montaje_2.JPEG" width="400"><br><em>Figura 7.2. Bajo: LED amarillo-verde (H2).</em></td>
  </tr>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/10santiago12/Ejercicio_Ladder_Tanque/main/images/Montaje_3.JPEG" width="400"><br><em>Figura 7.3. Correcto: LED verde (H1).</em></td>
    <td align="center"><img src="https://raw.githubusercontent.com/10santiago12/Ejercicio_Ladder_Tanque/main/images/Montaje_4.JPEG" width="400"><br><em>Figura 7.4. Alto: LED amarillo (H3).</em></td>
  </tr>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/10santiago12/Ejercicio_Ladder_Tanque/main/images/Montaje_5.JPEG" width="400"><br><em>Figura 7.5. Error: LED rojo (H5).</em></td>
    <td align="center"><img src="https://raw.githubusercontent.com/10santiago12/Ejercicio_Ladder_Tanque/main/images/Montaje_6.JPEG" width="400"><br><em>Figura 7.6. Error: LED rojo (H5).</em></td>
  </tr>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/10santiago12/Ejercicio_Ladder_Tanque/main/images/Montaje_7.JPEG" width="400"><br><em>Figura 7.7. Error: LED rojo (H5).</em></td>
    <td align="center"><img src="https://raw.githubusercontent.com/10santiago12/Ejercicio_Ladder_Tanque/main/images/Montaje_8.JPEG" width="400"><br><em>Figura 7.8. Error: LED rojo (H5).</em></td>
  </tr>
</table>

## 7.3 Diagnóstico por aislamiento

Durante el montaje hubo lecturas erróneas. Para saber si el problema estaba en el hardware o en la lógica, se usaron pruebas por separado con sketches de Arduino:

| Prueba | Qué verifica | Cómo se interpreta |
|---|---|---|
| Barrido de LEDs (*chase*) | Cableado de las 5 salidas | Si un LED no enciende en la secuencia, el problema es de cableado o del LED |
| Switch → LED (1:1) | Cableado de las 3 entradas | Cada switch prende un LED fijo, sin usar la lógica del tanque |
| Lógica completa en Arduino | La tabla de verdad sin OpenPLC | Si funciona aquí y no en OpenPLC, el problema está en la configuración de OpenPLC |
| Puente GPIO → GND | El switch y su cableado | Si la lectura cambia en el monitor serie con el puente, el switch o su cableado fallan; si no cambia, el problema está en el código o en la carga |

Separar las pruebas así permitió encontrar la causa real de las fallas: entradas flotantes (ver [Problemas y soluciones](8-Problemas-y-Soluciones)).
