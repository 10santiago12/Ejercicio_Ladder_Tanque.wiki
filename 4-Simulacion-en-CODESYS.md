# 4. Simulación en CODESYS

## 4.1 Procedimiento

Para validar la lógica sin un PLC físico se usó el modo de simulación integrado de CODESYS [1]:

1. *Online → Simulation* (activar).
2. *Build → Build* y verificar que haya 0 errores.
3. *Online → Login* para descargar el programa al controlador simulado.
4. *Debug → Start* (`F5`) para pasar el controlador a RUN.
5. Abrir la *Visualization* y cambiar B1, B2 y B3 con los pulsadores.
6. Revisar el ladder en línea al mismo tiempo: los contactos cerrados y las bobinas activas se ven en verde, lo que permite confirmar que el HMI y la lógica coinciden.

## 4.2 Criterio de aceptación

Para cada combinación de entradas:

* Se enciende **solo** la lámpara esperada según la tabla de verdad.
* El tanque muestra el número correcto de rectángulos.
* Los indicadores de los pulsadores coinciden con el estado de B1, B2 y B3.

## 4.3 Resultados

| B1 B2 B3 | Lámpara esperada | Tanque en el HMI | Resultado | Figura |
|:-:|:-:|---|:-:|:-:|
| 0 0 0 | H4 Vacío | Vacío (gris) | ✅ | 4.1 |
| 1 0 0 | H2 Bajo | 1 rectángulo (nivel bajo) | ✅ | 4.2 |
| 1 1 0 | H1 Correcto | 2 rectángulos (nivel de operación) | ✅ | 4.3 |
| 1 1 1 | H3 Alto | 3 rectángulos (lleno) | ✅ | 4.4 |
| 0 1 0 | H5 Error | Vacío (nivel no confiable) | ✅ | 4.5 |
| 0 0 1 / 0 1 1 / 1 0 1 | H5 Error | Vacío (nivel no confiable) | ✅ | — |

Para no repetir capturas casi iguales, de los casos de error se muestra una sola combinación (0 1 0). Las otras tres dan el mismo resultado en el HMI.

## 4.4 Capturas de la simulación

<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/10santiago12/Ejercicio_Ladder_Tanque/main/images/HMI_1.png" width="400"><br><em>Figura 4.1. Vacío (B1=0, B2=0, B3=0): H4 encendida.</em></td>
    <td align="center"><img src="https://raw.githubusercontent.com/10santiago12/Ejercicio_Ladder_Tanque/main/images/HMI_2.png" width="400"><br><em>Figura 4.2. Bajo (1, 0, 0): H2 encendida, un rectángulo.</em></td>
  </tr>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/10santiago12/Ejercicio_Ladder_Tanque/main/images/HMI_3.png" width="400"><br><em>Figura 4.3. Correcto (1, 1, 0): H1 encendida, dos rectángulos.</em></td>
    <td align="center"><img src="https://raw.githubusercontent.com/10santiago12/Ejercicio_Ladder_Tanque/main/images/HMI_4.png" width="400"><br><em>Figura 4.4. Alto (1, 1, 1): H3 encendida, tanque lleno.</em></td>
  </tr>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/10santiago12/Ejercicio_Ladder_Tanque/main/images/HMI_5.png" width="400"><br><em>Figura 4.5. Error (0, 1, 0): H5 encendida, tanque oculto.</em></td>
    <td></td>
  </tr>
</table>

**Resultado:** el HMI y la lógica ladder respondieron correctamente en todos los casos. En cada uno se encendió una sola lámpara, la esperada.
