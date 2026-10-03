# 3. Implementación en CODESYS

## 3.1 Ladder

El programa quedó en **5 redes (networks)**, cada una con su comentario:

| Red | Comentario | Lógica |
|:-:|---|---|
| 1 | Nivel de llenado muy alto (overflow) | `B1 · B2 · B3 → Alto` |
| 2 | Nivel de llenado correcto | `B1 · B2 · /B3 → Correcto` |
| 3 | Nivel de llenado muy bajo | `B1 · /B2 · /B3 → Bajo` |
| 4 | Nivel del tanque vacío | `/B1 · /B2 · /B3 → Vacío` |
| 5 | Casos de error | `(/B2 · B3) OR (/B1 · B2) → Error` |

En ladder: **AND** = contactos en serie, **OR** = contactos en paralelo, **NOT** = contacto normalmente cerrado.

<!-- IMAGEN 2: captura del ladder completo en CODESYS (las 5 redes) -->

**Tips que me sirvieron:**

* *Rama en paralelo (OR):* seleccionar el contacto donde debe nacer la rama → clic derecho → **Insert → Parallel Branch** → poner los contactos en la fila nueva. Las dos ramas se juntan solas antes de la bobina. Se usó en la red 5.
* *Comentarios de red:* **Tools → Options → FBD, LD and IL Editor → General** y activar **Show network comment**.

## 3.2 HMI / Visualización

El HMI tiene:

* **Botones B1, B2, B3** con `Input Configuration → Toggle Variable`, para simular los sensores con clic.
* **Lámparas H1 a H5** (elemento *Lamp* del grupo *Lamps/Switches/Bitmaps*), una por salida.
* **Dibujo del tanque** hecho con rectángulos que se muestran u ocultan según el nivel.
* **Aviso de Error** superpuesto cuando hay combinación inválida.

### Animación del nivel

Había dos opciones:

* **Método A (descartado):** una variable `nivel_pct` calculada con bloques MOVE y ligada a "Fill level". Obligaba a meter más ladder, así que no.
* **Método B (el que usé):** 3 rectángulos de distinta altura (Bajo = 1/3, Medio = 1/2, Lleno = completo) que se muestran de forma **acumulativa**, controlados desde *State variables → Invisible*, **sin tocar el ladder**:

| Rectángulo | Expresión en `Invisible` |
|---|---|
| Bajo | `NOT (.Bajo OR .Correcto OR .Alto)` |
| Medio | `NOT (.Correcto OR .Alto)` |
| Lleno | `NOT .Alto` |

> **Detalle importante:** hay que escribir la lógica de forma *positiva* (decir cuándo debe faltar el rectángulo). Si se hace en negativo y en cascada, en los casos de Error (donde los 4 estados normales son FALSE) los rectángulos quedan visibles por defecto en vez de ocultarse.

### Overlay de Error

Un elemento (rectángulo/texto de advertencia) en una capa superior con `Invisible = NOT .Error`. Tapa el tanque cuando hay error y se le puso *Blinking* ligado a la variable `Error` para que llame la atención.

### Imágenes de fondo

CODESYS no deja escoger una imagen del disco directamente en "Use image" de un `Rectangle`. Lo que hay que hacer:

1. Crear un **Image Pool** (clic derecho en Application → Add Object → Image Pool).
2. Importar la imagen y ponerle un ID.
3. En "Use image" escribir `.NombrePool.ID`.

Además, el *Rounded Rectangle* no tiene "Use image", solo color o gradiente; para eso se puede poner un elemento `Image` encima o usar un `Rectangle` normal.

### Apariencia de las lámparas

La apariencia de la *Lamp* (plana o con brillo) depende del **Visualization Style** del proyecto (*Visualization Manager → Settings → Style Settings*). Si se quiere algo más realista se puede importar un PNG por Image Pool y usar "Switch image".

<!-- IMAGEN 3: captura del HMI completo en CODESYS (modo edición) -->

---

⬅️ [[Diseño del sistema|2-Diseno-del-Sistema]] | ➡️ [[Simulación en CODESYS|4-Simulacion-en-CODESYS]]
