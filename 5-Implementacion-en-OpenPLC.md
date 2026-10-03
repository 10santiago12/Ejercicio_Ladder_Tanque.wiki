# 5. Implementación en OpenPLC

OpenPLC es un PLC de código abierto compatible con IEC 61131-3. Su editor compila el programa y genera el firmware para distintas placas, entre ellas la ESP32 [2], [3]. La lógica es la misma de CODESYS. Lo que cambia es la forma de declarar las variables y de asociarlas al hardware.

## 5.1 Variables y direccionamiento

En OpenPLC cada variable que va al hardware necesita una **dirección IEC** en la columna *Location*: `%IX` para entradas digitales y `%QX` para salidas digitales [4]. Si este campo queda vacío, el programa se ejecuta, pero no lee ni escribe los pines físicos.

| Variable | Tipo | Clase | Location | Descripción |
|---|---|---|---|---|
| `B1` | BOOL | Local | `%IX0.0` | Sensor 1 (bajo) |
| `B2` | BOOL | Local | `%IX0.1` | Sensor 2 (medio) |
| `B3` | BOOL | Local | `%IX0.2` | Sensor 3 (alto) |
| `Alto` | BOOL | Local | `%QX0.?` | H3 |
| `Correcto` | BOOL | Local | `%QX0.?` | H1 |
| `Bajo` | BOOL | Local | `%QX0.?` | H2 |
| `Vacio` | BOOL | Local | `%QX0.?` | H4 |
| `Error` | BOOL | Local | `%QX0.?` | H5 |

> ⚠️ Pendiente: completar los `%QX0.?` con las direcciones que asigna el pin mapping de OpenPLC.

## 5.2 Diagrama ladder

Se replicaron las mismas 5 redes de CODESYS ([sección 3.2](3-Implementacion-en-CODESYS)). Al compilar, OpenPLC Editor traduce el ladder a texto estructurado (ST). Las redes equivalen a:

```iecst
Alto     := B1 AND B2 AND B3;
Correcto := B1 AND B2 AND NOT B3;
Bajo     := B1 AND NOT B2 AND NOT B3;
Vacio    := NOT B1 AND NOT B2 AND NOT B3;
Error    := (NOT B2 AND B3) OR (NOT B1 AND B2);
```

Una diferencia con CODESYS: aquí las variables **no llevan punto inicial** (`.B1`). En OpenPLC ese punto se toma como parte del nombre y la compilación falla (ver [Problemas y soluciones](8-Problemas-y-Soluciones)).

## 5.3 Pin mapping (ESP32 WROOM-32)

| Función | Pin en la placa | GPIO | Dirección |
|---|---|---|---|
| B1 | D4 | GPIO4 | Entrada |
| B2 | RX2 | GPIO16 | Entrada |
| B3 | TX2 | GPIO17 | Entrada |
| Alto | D22 | GPIO22 | Salida |
| Correcto | D21 | GPIO21 | Salida |
| Bajo | D19 | GPIO19 | Salida |
| Vacío | D18 | GPIO18 | Salida |
| Error | D23 | GPIO23 | Salida |

Criterios para escoger los pines [5]:

* Se evitaron **GPIO2, GPIO5 y GPIO15** porque son *strapping pins*: su nivel lógico al arrancar define el modo de boot, y conectarles un switch o un LED puede impedir que la placa arranque bien.
* Se evitaron **RX0/TX0 (GPIO3/GPIO1)** porque los usa el puerto serie USB para programar y para el monitor serie.
* Por defecto, en la configuración de la placa todos los pines aparecían como *Digital Input*, así que se cambiaron a mano a *Digital Output* los de las salidas.

## 5.4 Compilación y carga

1. Compilar en OpenPLC Editor y revisar que no haya errores.
2. Seleccionar la placa ESP32 y el puerto COM.
3. Cargar el firmware. Si aparece `Wrong boot mode detected (0x13)`, poner la placa en modo descarga: mantener **BOOT**, pulsar y soltar **EN**, iniciar la carga y soltar **BOOT** cuando empiece la transferencia.

## 5.5 📷 Fotos del montaje y la simulación en OpenPLC

> 📷 **Espacio para foto: Figura 5.1** — Diagrama ladder en OpenPLC Editor.

> 📷 **Espacio para foto: Figura 5.2** — Tabla de variables con la columna *Location*.

> 📷 **Espacio para foto: Figura 5.3** — Configuración de pines (pin mapping) de la ESP32.

> 📷 **Espacio para foto: Figura 5.4** — Compilación y carga exitosa del programa.

**Simulación en OpenPLC Editor:**

| Caso | Foto |
|---|---|
| Vacío (000) | 📷 *Figura 5.5 — espacio para foto* |
| Bajo (100) | 📷 *Figura 5.6 — espacio para foto* |
| Correcto (110) | 📷 *Figura 5.7 — espacio para foto* |
| Alto (111) | 📷 *Figura 5.8 — espacio para foto* |
| Error (001) | 📷 *Figura 5.9 — espacio para foto* |
| Error (010) | 📷 *Figura 5.10 — espacio para foto* |
| Error (011) | 📷 *Figura 5.11 — espacio para foto* |
| Error (101) | 📷 *Figura 5.12 — espacio para foto* |
