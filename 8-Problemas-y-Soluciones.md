# 8. Problemas y soluciones

| # | Problema | Causa raíz | Solución |
|:-:|---|---|---|
| 1 | Error de compilación en OpenPLC | Nombres de variable con punto inicial | Quitar el punto |
| 2 | LEDs que parpadean o estado incorrecto fijo | Entradas flotantes | Pull-down externo de 10 kΩ |
| 3 | Falla la carga a la ESP32 | La placa no entra en modo descarga | Secuencia BOOT + EN |
| 4 | Rectángulos visibles en estado de Error | Lógica de visibilidad negada en cascada | Expresiones en lógica positiva |

## 8.1 Punto inicial en los nombres de variable (OpenPLC)

**Síntoma:**

```
error: Expected `END_PROGRAM`, found `.`.
.Alto := .B3 AND .B2 AND .B1;
```

**Causa:** en CODESYS el punto inicial (`.B1`) es el operador de ámbito global [1]. Al pasar el diseño a OpenPLC se copiaron los nombres con el punto, pero en OpenPLC no tiene ese significado y el compilador de ST lo toma como un carácter inválido.

**Solución:** editar cada contacto y bobina y dejar solo el nombre (`B1`, `Alto`, …).

## 8.2 Entradas flotantes

**Síntoma:** con el programa de OpenPLC, los LEDs parpadeaban o se quedaba fijo un estado incorrecto (por ejemplo `Error`), aunque el mismo cableado funcionaba con el sketch de Arduino.

**Causa:** el sketch de prueba configuraba los pines con `INPUT_PULLUP` (pull-up interno) y el switch iba a GND. En cambio, en esta prueba el firmware de OpenPLC configuraba las entradas como `INPUT` sin resistencia interna. Con el switch abierto el pin quedaba **flotando** (alta impedancia) y leía ruido.

**Solución:** se agregó un **pull-down externo de 10 kΩ** en cada entrada y el switch se cambió para conectar a **3.3 V** en lugar de GND ([sección 6.3](6-Hardware-Real)). Así el estado del pin queda definido sin depender de cómo el firmware configure las resistencias internas. Además, se mantiene la convención activo-alto del ladder.

## 8.3 Modo de arranque de la ESP32

**Síntoma:** `Wrong boot mode detected (0x13)! The chip needs to be in download mode`.

**Causa:** la placa no entró automáticamente al bootloader serie.

**Solución:** mantener **BOOT**, pulsar y soltar **EN**, iniciar la carga y soltar **BOOT** cuando empiece la transferencia. Otras causas que se revisaron: cable USB solo de carga (sin líneas de datos), puerto COM ocupado por otra aplicación y velocidad de carga demasiado alta para una placa clon.

## 8.4 Visibilidad del tanque en estado de Error

**Síntoma:** en las combinaciones de error, los rectángulos de nivel seguían visibles.

**Causa:** las primeras expresiones de *Invisible* estaban en lógica negada en cascada. Como en los casos de error las cuatro salidas normales valen `FALSE`, ninguna condición ocultaba los rectángulos.

**Solución:** reescribir cada expresión en lógica positiva, indicando explícitamente en qué estados el rectángulo debe verse ([sección 3.3](3-Implementacion-en-CODESYS)).
