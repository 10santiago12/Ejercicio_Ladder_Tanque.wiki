# Ejercicio Ladder: Monitoreo del nivel de un tanque químico

**Autor:** Santiago — trabajo individual

Bienvenido a la wiki del proyecto. Aquí está documentado todo el proceso para automatizar el monitoreo del nivel de un tanque de líquido químico con **lógica ladder**: desde la tabla de verdad hasta las pruebas con hardware real.

## Contenido

| # | Sección | Qué encuentras |
|:-:|---|---|
| 1 | [[Resumen\|1-Resumen]] | Qué se hizo, objetivos y herramientas |
| 2 | [[Diseño del sistema\|2-Diseno-del-Sistema]] | Entradas/salidas, tabla de verdad, ecuaciones |
| 3 | [[Implementación en CODESYS\|3-Implementacion-en-CODESYS]] | Ladder y HMI |
| 4 | [[Simulación en CODESYS\|4-Simulacion-en-CODESYS]] | Cómo se simuló y resultados |
| 5 | [[Implementación en OpenPLC\|5-Implementacion-en-OpenPLC]] | Variables y pin mapping de la ESP32 |
| 6 | [[Hardware real\|6-Hardware-Real]] | Componentes, cableado y montaje |
| 7 | [[Pruebas y validación\|7-Pruebas-y-Validacion]] | Casos probados en hardware |
| 8 | [[Problemas y soluciones\|8-Problemas-y-Soluciones]] | Errores que salieron y cómo se arreglaron |
| 9 | [[Conclusiones\|9-Conclusiones]] | Lo que aprendí |
| 10 | [[Referencias\|10-Referencias]] | Bibliografía en formato IEEE |

## Vista rápida del sistema

```
 Sensores (B1,B2,B3)  -->  PLC con lógica ladder  -->  Salidas (H1..H5) / HMI
```
