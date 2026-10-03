# 3. Implementación en CODESYS

## 3.1 Declaración de variables

Las 8 variables son de tipo `BOOL` y se declararon de forma global para que la lógica ladder y la visualización accedan a ellas. Por eso en el HMI se referencian con el operador de ámbito global (`.Alto`, `.Error`, etc.) [1].

```iecst
VAR_GLOBAL
    B1       : BOOL;  (* Sensor 1 - nivel bajo / tanque no vacío *)
    B2       : BOOL;  (* Sensor 2 - nivel mínimo de operación *)
    B3       : BOOL;  (* Sensor 3 - nivel máximo (overflow) *)
    Correcto : BOOL;  (* H1 *)
    Bajo     : BOOL;  (* H2 *)
    Alto     : BOOL;  (* H3 *)
    Vacio    : BOOL;  (* H4 *)
    Error    : BOOL;  (* H5 *)
END_VAR
```

> 📷 **Espacio para foto: Figura 3.1** — Declaración de variables en CODESYS.

## 3.2 Diagrama ladder

El programa tiene **5 redes (networks)**, una por salida, y cada una tiene un comentario que explica su función:

| Red | Comentario en CODESYS | Contactos | Bobina |
|:-:|---|---|---|
| 1 | Nivel de llenado muy alto (overflow) | `B1` · `B2` · `B3` | `Alto` |
| 2 | Nivel de llenado correcto | `B1` · `B2` · `/B3` | `Correcto` |
| 3 | Nivel de llenado muy bajo | `B1` · `/B2` · `/B3` | `Bajo` |
| 4 | Nivel del tanque vacío | `/B1` · `/B2` · `/B3` | `Vacio` |
| 5 | Casos de error | (`/B2` · `B3`) ∥ (`/B1` · `B2`) | `Error` |

La red 5 es la única con una **rama en paralelo**, porque implementa la suma (OR) de los dos términos de `Error`.

### 📷 Fotos del diagrama ladder

> 📷 **Espacio para foto: Figura 3.2** — Redes 1 a 3 del diagrama ladder.

> 📷 **Espacio para foto: Figura 3.3** — Redes 4 y 5 del diagrama ladder (rama en paralelo del Error).

### Notas de implementación

* **Rama en paralelo:** se selecciona el contacto donde empieza la rama → clic derecho → *Insert → Parallel Branch*. Luego se ponen los contactos en la fila nueva y ambas ramas se juntan antes de la bobina.
* **Comentarios de red:** se activan en *Tools → Options → FBD, LD and IL Editor → General → Show network comment*.

## 3.3 Diseño del HMI

El HMI (objeto *Visualization*) se hizo para que el operador pueda **cambiar las entradas** y **ver el estado del tanque** al mismo tiempo. Usa cambios de color, etiquetas de texto y objetos que aparecen y desaparecen según las variables del programa.

| Elemento | Tipo en CODESYS | Variable | Comportamiento |
|---|---|---|---|
| Botones B1, B2, B3 | Button | `.B1`, `.B2`, `.B3` | *Input Configuration → Toggle Variable*: cada clic invierte la entrada |
| Lámparas H1–H5 | Lamp (*Lamps/Switches/Bitmaps*) | `.Correcto` … `.Error` | Cambian de color cuando la salida se activa |
| Etiquetas | Text | — | Nombre de cada estado junto a su lámpara |
| Nivel del tanque | 3 × Rectangle | `.Bajo`, `.Correcto`, `.Alto` | Aparecen y desaparecen para mostrar el nivel |
| Aviso de error | Rectangle + texto | `.Error` | Aparece encima del tanque y parpadea |
| Fondo | Rectangle + Image Pool | — | Imagen de fondo del proceso |

### Animación del nivel

Se compararon dos opciones:

| | Método A: barra con *Fill level* | Método B: rectángulos acumulativos (elegido) |
|---|---|---|
| Idea | Variable `nivel_pct` (INT) ligada al relleno de un rectángulo | 3 rectángulos fijos (1/3, 1/2 y altura completa) con visibilidad condicionada |
| Cambios al ladder | Necesita redes extra con bloques `MOVE` por cada estado | Ninguno: solo usa expresiones en el HMI |
| Desventaja | Mezcla lógica de presentación con la de control | Nivel en pasos discretos (igual que los sensores) |

Se eligió el **método B** porque deja el programa de control limpio y porque los sensores ya son discretos, así que una barra continua no aportaría información real. La visibilidad se controla con *State variables → Invisible*:

| Rectángulo | Expresión `Invisible` | Visible en |
|---|---|---|
| Bajo (1/3) | `NOT (.Bajo OR .Correcto OR .Alto)` | Bajo, Correcto, Alto |
| Medio (1/2) | `NOT (.Correcto OR .Alto)` | Correcto, Alto |
| Lleno | `NOT .Alto` | Alto |

Las expresiones están escritas en **lógica positiva** (se dice explícitamente en qué estados el rectángulo debe estar visible). Al principio se intentó una lógica negada en cascada, pero fallaba en los casos de `Error`: ahí los cuatro estados normales valen `FALSE` y los rectángulos quedaban visibles cuando no deberían.

### Aviso de error

Es un rectángulo con texto de advertencia ubicado en una capa superior al tanque, con `Invisible = NOT .Error` y la animación *Blinking* ligada a `.Error`. Cuando hay una combinación imposible, tapa la animación del nivel (que en ese caso no es confiable) y llama la atención del operador.

### Imágenes y estilo

* **Image Pool:** el campo *Use image* de un `Rectangle` no acepta un archivo directamente. Hay que crear un *Image Pool* (*Application → Add Object → Image Pool*), importar la imagen, asignarle un ID y referenciarla como `.NombrePool.ID`. El *Rounded Rectangle* no tiene esta opción, solo color sólido o gradiente.
* **Estilo de las lámparas:** el aspecto de la *Lamp* depende del *Visualization Style* del proyecto (*Visualization Manager → Settings → Style Settings*).

### 📷 Fotos del HMI

> 📷 **Espacio para foto: Figura 3.4** — HMI completo en modo edición.

> 📷 **Espacio para foto: Figura 3.5** — Configuración de *Invisible* / *Toggle Variable* de un elemento (opcional).
