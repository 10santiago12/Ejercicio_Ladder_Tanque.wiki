# 5. Implementación en OpenPLC

## 5.1 Variables

8 variables locales tipo BOOL: `B1`, `B2`, `B3`, `Alto`, `Correcto`, `Bajo`, `Vacio`, `Error`, cada una documentada con su sensor o luz (H1–H5).

<!-- IMAGEN 6: captura del ladder y la tabla de variables en OpenPLC Editor -->

## 5.2 Pin mapping (ESP32 WROOM)

| Función | Pin en la placa | GPIO | Dirección IEC |
|---|---|---|---|
| B1 | D4 | GPIO4 | `%IX0.0` |
| B2 | RX2 | GPIO16 | `%IX0.1` |
| B3 | TX2 | GPIO17 | `%IX0.2` |
| Alto | D22 | GPIO22 | `%QX0.?` |
| Correcto | D21 | GPIO21 | `%QX0.?` |
| Bajo | D19 | GPIO19 | `%QX0.?` |
| Vacío | D18 | GPIO18 | `%QX0.?` |
| Error | D23 | GPIO23 | `%QX0.?` |

> ⚠️ Pendiente: completar el `?` de las direcciones `%QX` con las que muestra OpenPLC en el pin mapping.

**Pines que evité:** D2, D15 y D5 (son *strapping pins*, pueden dar problemas al arrancar) y RX0/TX0 (los usa la comunicación serial para programar).

Al configurar el pin mapping, todos los pines salen por defecto como *Digital Input*, entonces hay que cambiar a mano los de salida a **Digital Output**.

Después hay que ir a la tabla de variables y llenar la columna **Location** de cada variable con su dirección (`%IX0.0`, `%QX0.0`, etc.). Sin esto el programa corre, pero no lee ni escribe el hardware.

## 5.3 Subida del programa (modo bootloader)

Si sale el error:

```
Wrong boot mode detected (0x13)! The chip needs to be in download mode
```

1. Mantener presionado **BOOT**.
2. Sin soltarlo, presionar y soltar **EN** (reset).
3. Lanzar la carga desde OpenPLC con BOOT aún presionado.
4. Soltar BOOT cuando empiece la transferencia.

Otras causas posibles: cable USB solo de carga (sin datos), puerto COM ocupado por otra ventana, o velocidad de carga muy alta para un clon de la placa.

---

⬅️ [[Simulación en CODESYS|4-Simulacion-en-CODESYS]] | ➡️ [[Hardware real|6-Hardware-Real]]
