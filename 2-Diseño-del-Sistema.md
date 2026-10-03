# 2. Diseño del sistema

El diseño siguió el flujo clásico de lógica combinacional: definir entradas y salidas, construir la tabla de verdad, simplificar con mapa de Karnaugh y pasar las ecuaciones a ladder.

## 2.1 Entradas y salidas

Se supone un tanque con tres sensores discretos de nivel instalados a diferentes alturas. Cada sensor entrega **1 lógico cuando detecta líquido**.

**Entradas:**

| Variable | Sensor | Ubicación / significado |
|---|---|---|
| `B1` | Sensor 1 | Parte baja: el tanque no está vacío |
| `B2` | Sensor 2 | Parte media: nivel mínimo de operación |
| `B3` | Sensor 3 | Parte alta: nivel máximo (overflow) |

**Salidas:**

| Luz | Variable | Estado indicado |
|:-:|---|---|
| `H1` | `Correcto` | Nivel dentro del rango de operación |
| `H2` | `Bajo` | Nivel por debajo del mínimo |
| `H3` | `Alto` | Nivel máximo / riesgo de rebose |
| `H4` | `Vacio` | Tanque vacío |
| `H5` | `Error` | Combinación de sensores inconsistente (falla de sensor) |

## 2.2 Tabla de verdad

Como el líquido llena el tanque de abajo hacia arriba, un sensor alto solo puede estar activo si los que están debajo también lo están. Las combinaciones que no cumplen esto no pueden ocurrir físicamente e indican que algún sensor falló, así que se asignan a `Error`.

| # | B1 | B2 | B3 | Estado | H1 | H2 | H3 | H4 | H5 |
|:-:|:-:|:-:|:-:|---|:-:|:-:|:-:|:-:|:-:|
| 0 | 0 | 0 | 0 | Vacío | 0 | 0 | 0 | **1** | 0 |
| 1 | 0 | 0 | 1 | Error | 0 | 0 | 0 | 0 | **1** |
| 2 | 0 | 1 | 0 | Error | 0 | 0 | 0 | 0 | **1** |
| 3 | 0 | 1 | 1 | Error | 0 | 0 | 0 | 0 | **1** |
| 4 | 1 | 0 | 0 | Bajo | 0 | **1** | 0 | 0 | 0 |
| 5 | 1 | 0 | 1 | Error | 0 | 0 | 0 | 0 | **1** |
| 6 | 1 | 1 | 0 | Correcto | **1** | 0 | 0 | 0 | 0 |
| 7 | 1 | 1 | 1 | Alto | 0 | 0 | **1** | 0 | 0 |

Cada fila activa **exactamente una salida**: las cinco salidas son mutuamente excluyentes y cubren las 8 combinaciones. Esto se usó después como criterio de validación: en ninguna prueba deben encenderse dos luces al mismo tiempo ni quedar todas apagadas.

## 2.3 Simplificación (mapa de Karnaugh)

`Vacio`, `Bajo`, `Correcto` y `Alto` tienen un solo minitérmino cada una, así que no se pueden simplificar. Para `Error = Σm(1, 2, 3, 5)` se usó el siguiente mapa:

| B1 \ B2B3 | 00 | 01 | 11 | 10 |
|:-:|:-:|:-:|:-:|:-:|
| **0** | 0 | 1 | 1 | 1 |
| **1** | 0 | 1 | 0 | 0 |

* Grupo vertical en la columna `01` (m1, m5) → `B2'·B3`
* Grupo horizontal en la fila `0`, columnas `11` y `10` (m3, m2) → `B1'·B2`

El resultado se verificó con 32x8.com.

<p align="center">
  <img src="https://raw.githubusercontent.com/10santiago12/Ejercicio_Ladder_Tanque/main/images/32x8%201.png" alt="Mapa de Karnaugh del Error en 32x8.com" height="420">
  &nbsp;&nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/10santiago12/Ejercicio_Ladder_Tanque/main/images/32x8%202.png" alt="Circuito y tabla de verdad del Error en 32x8.com" height="420">
</p>
<p align="center"><em>Figura 2.1. Simplificación de la salida Error en 32x8.com (A = B1, B = B2, C = B3): mapa, grupos (1,5) y (2,3), circuito de compuertas y tabla de verdad. Resultado: y = B'C + A'B.</em></p>

## 2.4 Ecuaciones finales

```
Alto     = B1 · B2 · B3
Correcto = B1 · B2 · B3'
Bajo     = B1 · B2' · B3'
Vacio    = B1' · B2' · B3'
Error    = (B2' · B3) + (B1' · B2)
```

Para pasarlas a ladder: **AND** = contactos en serie, **OR** = ramas en paralelo y **NOT** = contacto normalmente cerrado (`/`).

## 2.5 Arquitectura del sistema

```
 ┌──────────────┐     ┌───────────────────────────┐     ┌──────────────────┐
 │  Sensores    │     │   PLC (CODESYS / OpenPLC) │     │   Indicación     │
 │  B1, B2, B3  │ ──► │  1. Lee entradas          │ ──► │  H1..H5          │
 │  (DI)        │     │  2. Ejecuta lógica LD     │     │  LEDs / HMI      │
 └──────────────┘     │  3. Escribe salidas       │     └──────────────────┘
                      └───────────────────────────┘
```

El PLC trabaja por **ciclo de scan**: lee todas las entradas en una imagen de proceso, ejecuta las redes ladder de arriba hacia abajo y al final escribe las salidas. Como el sistema es puramente combinacional (no tiene memoria, temporizadores ni enclavamientos), la salida depende solo del estado actual de las entradas y responde en el siguiente ciclo de scan.
