# 4. Simulación en CODESYS

Como no se usó PLC físico en esta parte, se usó el **modo simulación**:

1. **Online → Simulation** (marcar el check).
2. **Build → Build** y revisar que no haya errores.
3. **Online → Login**.
4. Iniciar la ejecución (**Debug → Start** o `Ctrl+F5`).
5. Abrir la Visualization y probar con los botones B1, B2, B3.
6. Opcional: abrir el ladder en línea; los contactos y bobinas activos se ven en verde, lo cual ayuda a depurar.

## Resultados de la simulación

<!-- IMAGEN 4: CODESYS - simulación casos Vacío / Bajo / Correcto / Alto -->
<!-- IMAGEN 5: CODESYS - simulación caso Error -->

| Caso | B1 B2 B3 | Resultado en el HMI |
|---|:-:|---|
| Vacío | 0 0 0 | Se enciende H4, tanque sin líquido |
| Bajo | 1 0 0 | Se enciende H2, un rectángulo |
| Correcto | 1 1 0 | Se enciende H1, dos rectángulos |
| Alto | 1 1 1 | Se enciende H3, tanque lleno |
| Error | cualquier otra | Se enciende H5, aviso parpadeando |

---

⬅️ [[Implementación en CODESYS|3-Implementacion-en-CODESYS]] | ➡️ [[Implementación en OpenPLC|5-Implementacion-en-OpenPLC]]
