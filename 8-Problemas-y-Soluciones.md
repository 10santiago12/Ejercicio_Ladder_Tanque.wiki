# 8. Problemas encontrados y cómo se resolvieron

## 8.1 Punto inicial en los nombres de variable (OpenPLC)

En CODESYS los contactos llevan un punto al inicio (`.B1`, `.Alto`), pero en OpenPLC Editor ese punto se toma literal y rompe la compilación:

```
error: Expected `END_PROGRAM`, found `.`.
.Alto := .B3 AND .B2 AND .B1;
```

**Solución:** editar cada contacto y bobina y quitar el punto, dejando solo `B1`, `Alto`, etc.

## 8.2 Entradas flotantes (lecturas erráticas)

El sketch de Arduino funcionaba porque usaba `INPUT_PULLUP` por software. Pero el firmware que genera OpenPLC normalmente configura las entradas como `INPUT` simple, **sin pull-up**. Con el switch abierto el pin queda "flotando" y lee cualquier cosa: LEDs que parpadean o un LED fijo en un estado incorrecto (por ejemplo Error).

**Solución:** pull-down externo de 10 kΩ en cada entrada y cambiar el switch a 3.3 V en vez de GND.

## 8.3 Error de modo de arranque al subir el programa

Se resuelve con el procedimiento BOOT + EN. Ver [[Implementación en OpenPLC|5-Implementacion-en-OpenPLC]].

## 8.4 Rectángulos del tanque visibles en el Error

Se resuelve escribiendo la lógica de visibilidad de forma positiva. Ver [[Implementación en CODESYS|3-Implementacion-en-CODESYS]].

---

⬅️ [[Pruebas y validación|7-Pruebas-y-Validacion]] | ➡️ [[Conclusiones|9-Conclusiones]]
