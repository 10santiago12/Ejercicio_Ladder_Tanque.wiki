# 3. Implementación en CODESYS

## 3.1 Declaración de variables

Las 8 variables son de tipo `BOOL` y se declararon en una lista de variables globales (**GVL**) para que la lógica ladder (`PLC_PRG`) y la visualización accedan a ellas. Por eso tanto en el ladder como en el HMI se referencian con el operador de ámbito global (`.B1`, `.Alto`, etc.) [1]. Cada variable tiene un comentario que la relaciona con su sensor o con su luz H1–H5.

<p align="center">
  <img src="https://raw.githubusercontent.com/10santiago12/Ejercicio_Ladder_Tanque/main/images/codesys_variables.png" alt="GVL en CODESYS" width="450">
</p>
<p align="center"><em>Figura 3.1. Declaración de variables globales (GVL) en CODESYS.</em></p>

## 3.2 Diagrama ladder

El programa tiene **5 redes (networks)**, una por salida, y cada una tiene un comentario que explica su función:

| Red | Comentario en CODESYS | Contactos | Bobina |
|:-:|---|---|---|
| 1 | Nivel de llenado muy alto (overflow) | `B1` · `B2` · `B3` | `Alto` |
| 2 | Nivel de llenado correcto | `B1` · `B2` · `/B3` | `Correcto` |
| 3 | Nivel de llenado muy bajo | `B1` · `/B2` · `/B3` | `Bajo` |
| 4 | Nivel del tanque vacío | `/B1` · `/B2` · `/B3` | `Vacio` |
| 5 | Casos de Error | (`/B2` · `B3`) ∥ (`/B1` · `B2`) | `Error` |

La red 5 es la única con una **rama en paralelo**, porque implementa la suma (OR) de los dos términos de `Error`.

<p align="center">
  <img src="https://raw.githubusercontent.com/10santiago12/Ejercicio_Ladder_Tanque/main/images/codesys_ladder.png" alt="Diagrama ladder en CODESYS" width="740">
</p>
<p align="center"><em>Figura 3.2. Diagrama ladder completo en CODESYS (redes 1 a 5, con sus comentarios).</em></p>

### Notas de implementación

* **Rama en paralelo:** se selecciona el contacto donde empieza la rama → clic derecho → *Insert → Parallel Branch*. Luego se ponen los contactos en la fila nueva y ambas ramas se juntan antes de la bobina.
* **Comentarios de red:** se activan en *Tools → Options → FBD, LD and IL Editor → General → Show network comment*.

## 3.3 Diseño del HMI

El HMI (objeto *Visualization*) se hizo para que el operador pueda **cambiar las entradas** y **ver el estado del tanque** al mismo tiempo. Usa cambios de color, etiquetas de texto y objetos que aparecen y desaparecen según las variables del programa.

| Elemento | Tipo en CODESYS | Variable | Comportamiento |
|---|---|---|---|
| Pulsadores B1, B2, B3 | Button | `.B1`, `.B2`, `.B3` | *Input Configuration → Toggle Variable*: cada clic invierte la entrada. Cada pulsador tiene un indicador de estado (verde = activo, rojo = inactivo) |
| Panel "Estados del tanque" | Lamp (*Lamps/Switches/Bitmaps*) + Text | `.Alto`, `.Correcto`, `.Bajo`, `.Vacio`, `.Error` | Cada lámpara se ilumina con su color cuando la salida se activa |
| Nivel del tanque | 3 × Rectangle (azul) | `.Bajo`, `.Correcto`, `.Alto` | Aparecen y desaparecen para mostrar el nivel |
| Fondo | Rectangle + Image Pool | — | Imagen de una planta industrial como contexto del proceso |

### Código de colores de las lámparas

| Lámpara | Estado | Color encendida |
|---|---|---|
| H3 | Alto | Ámbar |
| H1 | Correcto | Verde |
| H2 | Bajo | Amarillo |
| H4 | Vacío | Azul claro |
| H5 | Error | Rojo |

### Animación del nivel

Se compararon dos opciones:

| | Método A: barra con *Fill level* | Método B: rectángulos acumulativos (elegido) |
|---|---|---|
| Idea | Variable `nivel_pct` (INT) ligada al relleno de un rectángulo | 3 rectángulos fijos de distinta altura con visibilidad condicionada |
| Cambios al ladder | Necesita redes extra con bloques `MOVE` por cada estado | Ninguno: solo usa expresiones en el HMI |
| Desventaja | Mezcla lógica de presentación con la de control | Nivel en pasos discretos (igual que los sensores) |

Se eligió el **método B** porque deja el programa de control limpio y porque los sensores ya son discretos, así que una barra continua no aportaría información real. La visibilidad se controla con *State variables → Invisible*:

| Rectángulo | Expresión `Invisible` | Visible en |
|---|---|---|
| Bajo | `NOT (.Bajo OR .Correcto OR .Alto)` | Bajo, Correcto, Alto |
| Medio | `NOT (.Correcto OR .Alto)` | Correcto, Alto |
| Lleno | `NOT .Alto` | Alto |

Las expresiones están escritas en **lógica positiva** (se dice explícitamente en qué estados el rectángulo debe estar visible). Al principio se intentó una lógica negada en cascada, pero fallaba en los casos de `Error`: ahí los cuatro estados normales valen `FALSE` y los rectángulos quedaban visibles. Con la lógica positiva, en `Error` el tanque se muestra vacío, porque con sensores inconsistentes el nivel no es confiable, y la única indicación activa es la lámpara roja H5.

### Imágenes y estilo

* **Image Pool:** el campo *Use image* de un `Rectangle` no acepta un archivo directamente. Hay que crear un *Image Pool* (*Application → Add Object → Image Pool*), importar la imagen, asignarle un ID y referenciarla como `.NombrePool.ID`. El *Rounded Rectangle* no tiene esta opción, solo color sólido o gradiente.
* **Estilo de las lámparas:** el aspecto de la *Lamp* depende del *Visualization Style* del proyecto (*Visualization Manager → Settings → Style Settings*).

El resultado del HMI funcionando en cada estado está en [Simulación en CODESYS](4-Simulacion-en-CODESYS).
