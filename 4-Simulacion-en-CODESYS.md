# 4. Simulación en CODESYS

## 4.1 Procedimiento

Para validar la lógica sin un PLC físico se usó el modo de simulación integrado de CODESYS [1]:

1. *Online → Simulation* (activar).
2. *Build → Build* y verificar que haya 0 errores.
3. *Online → Login* para descargar el programa al controlador simulado.
4. *Debug → Start* (`F5`) para pasar el controlador a RUN.
5. Abrir la *Visualization* y cambiar B1, B2 y B3 con los botones.
6. Revisar el ladder en línea al mismo tiempo: los contactos cerrados y las bobinas activas se ven en verde, lo que permite confirmar que el HMI y la lógica coinciden.

## 4.2 Criterio de aceptación

Para cada una de las 8 combinaciones:

* Se enciende **solo** la lámpara esperada según la tabla de verdad.
* El tanque muestra el número correcto de rectángulos.
* En los casos de error aparece el aviso parpadeando y el tanque queda tapado.

## 4.3 Resultados

| # | B1 B2 B3 | Lámpara esperada | Tanque en el HMI | Resultado |
|:-:|:-:|:-:|---|:-:|
| 0 | 0 0 0 | H4 Vacío | Sin rectángulos | ✅ |
| 4 | 1 0 0 | H2 Bajo | 1 rectángulo | ✅ |
| 6 | 1 1 0 | H1 Correcto | 2 rectángulos | ✅ |
| 7 | 1 1 1 | H3 Alto | 3 rectángulos (lleno) | ✅ |
| 1 | 0 0 1 | H5 Error | Aviso de error | ✅ |
| 2 | 0 1 0 | H5 Error | Aviso de error | ✅ |
| 3 | 0 1 1 | H5 Error | Aviso de error | ✅ |
| 5 | 1 0 1 | H5 Error | Aviso de error | ✅ |

## 4.4 📷 Fotos de la simulación en CODESYS

| Caso | Foto |
|---|---|
| Vacío (000) | 📷 *Figura 4.1 — espacio para foto* |
| Bajo (100) | 📷 *Figura 4.2 — espacio para foto* |
| Correcto (110) | 📷 *Figura 4.3 — espacio para foto* |
| Alto (111) | 📷 *Figura 4.4 — espacio para foto* |
| Error (001) | 📷 *Figura 4.5 — espacio para foto* |
| Error (010) | 📷 *Figura 4.6 — espacio para foto* |
| Error (011) | 📷 *Figura 4.7 — espacio para foto* |
| Error (101) | 📷 *Figura 4.8 — espacio para foto* |
