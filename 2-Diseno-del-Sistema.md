# 2. Diseño del sistema

## 2.1 Entradas y salidas

**Entradas (sensores de nivel).** Valen 1 cuando detectan líquido:

| Sensor | Significado |
|---|---|
| `B1` | Sensor 1: hay algo de líquido (tanque no vacío) |
| `B2` | Sensor 2: nivel normal / mínimo |
| `B3` | Sensor 3: nivel máximo (overflow) |

**Salidas (luces indicadoras):**

| Luz | Variable | Estado |
|---|---|---|
| `H1` | `Correcto` | Nivel correcto |
| `H2` | `Bajo` | Nivel bajo |
| `H3` | `Alto` | Nivel alto / overflow |
| `H4` | `Vacio` | Tanque vacío |
| `H5` | `Error` | Combinación de sensores inválida |

## 2.2 Tabla de verdad

Las 8 combinaciones posibles de los sensores:

| B1 | B2 | B3 | Estado | Luz |
|:-:|:-:|:-:|---|:-:|
| 0 | 0 | 0 | Vacío | H4 |
| 1 | 0 | 0 | Bajo | H2 |
| 1 | 1 | 0 | Correcto | H1 |
| 1 | 1 | 1 | Alto | H3 |
| 0 | 0 | 1 | Error | H5 |
| 0 | 1 | 0 | Error | H5 |
| 0 | 1 | 1 | Error | H5 |
| 1 | 0 | 1 | Error | H5 |

La lógica es que el líquido sube de abajo hacia arriba: si el sensor de arriba detecta líquido, los de abajo también deberían. Si no pasa eso (por ejemplo B3 = 1 pero B2 = 0), algún sensor está fallando y se prende el **Error**.

## 2.3 Ecuaciones lógicas

* `Alto = B1 · B2 · B3`
* `Correcto = B1 · B2 · B3'`
* `Bajo = B1 · B2' · B3'`
* `Vacio = B1' · B2' · B3'`
* `Error = (B2' · B3) + (B1' · B2)`

Para el Error se verificó con [32x8.com](http://32x8.com/index.html) que esta expresión cubre justo los 4 casos inválidos de la tabla y ninguno más.

<!-- IMAGEN 1 (opcional): captura de 32x8.com con la simplificación del Error -->

## 2.4 Arquitectura general

El sistema tiene tres bloques:

```
 Sensores (B1,B2,B3)  -->  PLC con lógica ladder  -->  Salidas (H1..H5) / HMI
```

1. **Sensores:** detectan hasta dónde llega el líquido.
2. **PLC:** procesa las entradas con la lógica ladder.
3. **Salidas / HMI:** muestran el estado con luces (LEDs en el hardware, lámparas en el HMI) y un dibujo del tanque.

---

⬅️ [[Resumen|1-Resumen]] | ➡️ [[Implementación en CODESYS|3-Implementacion-en-CODESYS]]
