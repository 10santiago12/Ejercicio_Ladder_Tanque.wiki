# Monitoreo del nivel de un tanque químico con PLC (lenguaje Ladder)

**Autor:** Santiago Urrego — trabajo individual

Esta wiki documenta el diseño, la implementación y la validación de un sistema combinacional que monitorea el nivel de un tanque de líquido químico. La lógica se desarrolló en **Ladder Diagram (LD)** según IEC 61131-3 [4]. Primero se validó por simulación en **CODESYS**, con un HMI propio, y después en un prototipo físico con **OpenPLC** sobre una **ESP32**.

## Contenido

| # | Sección | Contenido |
|:-:|---|---|
| 1 | [Resumen](1-Resumen) | Contexto, abstract, objetivos, requisitos y herramientas |
| 2 | [Diseño del sistema](2-Diseno-del-Sistema) | E/S, tabla de verdad, mapa de Karnaugh, ecuaciones, arquitectura |
| 3 | [Implementación en CODESYS](3-Implementacion-en-CODESYS) | Variables, diagrama ladder documentado y diseño del HMI |
| 4 | [Simulación en CODESYS](4-Simulacion-en-CODESYS) | Procedimiento y resultados de los 8 casos |
| 5 | [Implementación en OpenPLC](5-Implementacion-en-OpenPLC) | Variables, ladder, pin mapping, compilación, montaje y simulación |
| 6 | [Hardware real](6-Hardware-Real) | Lista de materiales, cálculos eléctricos y cableado |
| 7 | [Pruebas y validación](7-Pruebas-y-Validacion) | Matriz de pruebas en hardware con los 8 casos |
| 8 | [Problemas y soluciones](8-Problemas-y-Soluciones) | Fallas encontradas, causa raíz y solución |
| 9 | [Conclusiones](9-Conclusiones) | Resultados y lecciones aprendidas |
| 10 | [Referencias](10-Referencias) | Bibliografía en formato IEEE |

## Vista general

```
 Sensores de nivel           Controlador (PLC)              Indicación
 B1, B2, B3   ──────────►   Lógica ladder (LD)   ──────────►   H1..H5 (LEDs / HMI)
 (entradas digitales)       ciclo de scan                    (salidas digitales)
```
