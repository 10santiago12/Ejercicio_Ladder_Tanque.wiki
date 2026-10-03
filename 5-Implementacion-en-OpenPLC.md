# 5. Implementación en OpenPLC

OpenPLC es un PLC de código abierto compatible con IEC 61131-3. Su editor compila el programa y genera el firmware para distintas placas, entre ellas la ESP32 [2], [3]. La lógica es la misma de CODESYS. Lo que cambia es la forma de declarar las variables y de asociarlas al hardware.

## 5.1 Variables y direccionamiento

En OpenPLC cada variable que va al hardware necesita una **dirección IEC** en la columna *Location*: `%IX` para entradas digitales y `%QX` para salidas digitales [4]. Si este campo queda vacío, el programa se ejecuta, pero no lee ni escribe los pines físicos.

| Variable | Tipo | Clase | Location | Documentación |
|---|---|---|---|---|
| `B1` | BOOL | Local | `%IX0.0` | Sensor 1 (Vacío) |
| `B2` | BOOL | Local | `%IX0.1` | Sensor 2 (Normal) |
| `B3` | BOOL | Local | `%IX0.2` | Sensor 3 (OverFlow) |
| `Alto` | BOOL | Local | `%QX0.0` | H3 Nivel muy alto |
| `Correcto` | BOOL | Local | `%QX0.1` | H1 Nivel correcto |
| `Bajo` | BOOL | Local | `%QX0.2` | H2 Nivel muy bajo |
| `Vacio` | BOOL | Local | `%QX0.3` | H4 Nivel vacío |
| `Error` | BOOL | Local | `%QX0.4` | H5 Error |

<p align="center">
  <img src="https://raw.githubusercontent.com/10santiago12/Ejercicio_Ladder_Tanque/main/images/Open_PLC_Variables.png" alt="Tabla de variables en OpenPLC" width="800">
</p>
<p align="center"><em>Figura 5.1. Tabla de variables en OpenPLC Editor con sus direcciones IEC (columna Location).</em></p>

## 5.2 Diagrama ladder

Se replicaron las mismas 5 redes de CODESYS ([sección 3.2](3-Implementacion-en-CODESYS)), con los mismos comentarios. Al compilar, OpenPLC Editor traduce el ladder a texto estructurado (ST). Las redes equivalen a:

```iecst
Alto     := B1 AND B2 AND B3;
Correcto := B1 AND B2 AND NOT B3;
Bajo     := B1 AND NOT B2 AND NOT B3;
Vacio    := NOT B1 AND NOT B2 AND NOT B3;
Error    := (NOT B2 AND B3) OR (NOT B1 AND B2);
```

Una diferencia con CODESYS: aquí las variables **no llevan punto inicial** (`.B1`). En OpenPLC ese punto se toma como parte del nombre y la compilación falla (ver [Problemas y soluciones](8-Problemas-y-Soluciones)).

<p align="center">
  <img src="https://raw.githubusercontent.com/10santiago12/Ejercicio_Ladder_Tanque/main/images/Open_PLC_Ladder1.png" alt="Redes 1 y 2 en OpenPLC" width="560">
</p>
<p align="center"><em>Figura 5.2. Redes 1 (nivel muy alto) y 2 (nivel correcto) en OpenPLC Editor.</em></p>

<p align="center">
  <img src="https://raw.githubusercontent.com/10santiago12/Ejercicio_Ladder_Tanque/main/images/Open_PLC_Ladder2.png" alt="Redes 3 y 4 en OpenPLC" width="560">
</p>
<p align="center"><em>Figura 5.3. Redes 3 (nivel muy bajo) y 4 (tanque vacío) en OpenPLC Editor.</em></p>

<p align="center">
  <img src="https://raw.githubusercontent.com/10santiago12/Ejercicio_Ladder_Tanque/main/images/Open_PLC_Ladder3.png" alt="Red 5 en OpenPLC" width="560">
</p>
<p align="center"><em>Figura 5.4. Red 5 (casos de error) con la rama en paralelo en OpenPLC Editor.</em></p>

## 5.3 Configuración de la placa y pin mapping

En *Board Settings* se escogió el dispositivo **ESP32 WROOM** (ESP32-D0WDQ6, 4 MB de flash, 520 KB de RAM) y el puerto de comunicación por el que se carga el programa.

<p align="center">
  <img src="https://raw.githubusercontent.com/10santiago12/Ejercicio_Ladder_Tanque/main/images/Open_PLC_ESP.png" alt="Board Settings ESP32 en OpenPLC" width="700">
</p>
<p align="center"><em>Figura 5.5. Configuración de la placa ESP32 WROOM en OpenPLC Editor.</em></p>

Asignación de pines usada en el montaje:

| Función | Pin en la placa | GPIO | Dirección IEC |
|---|---|---|---|
| B1 | D4 | GPIO4 | `%IX0.0` |
| B2 | RX2 | GPIO16 | `%IX0.1` |
| B3 | TX2 | GPIO17 | `%IX0.2` |
| Alto | D22 | GPIO22 | `%QX0.0` |
| Correcto | D21 | GPIO21 | `%QX0.1` |
| Bajo | D19 | GPIO19 | `%QX0.2` |
| Vacío | D18 | GPIO18 | `%QX0.3` |
| Error | D23 | GPIO23 | `%QX0.4` |

Criterios para escoger los pines [5]:

* Se evitaron **GPIO2, GPIO5 y GPIO15** porque son *strapping pins*: su nivel lógico al arrancar define el modo de boot, y conectarles un switch o un LED puede impedir que la placa arranque bien.
* Se evitaron **RX0/TX0 (GPIO3/GPIO1)** porque los usa el puerto serie USB para programar y para el monitor serie.
* Por defecto todos los pines aparecían como *Digital Input*, así que se cambiaron a mano a *Digital Output* los de las salidas.

## 5.4 Compilación y carga

1. Compilar en OpenPLC Editor y revisar que no haya errores.
2. Seleccionar la placa ESP32 WROOM y el puerto COM.
3. Cargar el firmware. Si aparece `Wrong boot mode detected (0x13)`, poner la placa en modo descarga: mantener **BOOT**, pulsar y soltar **EN**, iniciar la carga y soltar **BOOT** cuando empiece la transferencia.

Las pruebas con el programa cargado en la placa están en [Pruebas y validación](7-Pruebas-y-Validacion).
