# 9. Conclusiones

* Partir de la tabla de verdad hizo que pasar al ladder fuera directo: cada salida es una red, y solo la de `Error` necesitó simplificarse con mapa de Karnaugh y usar una rama en paralelo. Que las cinco salidas sean mutuamente excluyentes dio un criterio de validación claro: en cada prueba debe encenderse exactamente una luz.
* Incluir `Error` hace el sistema más robusto, porque detecta combinaciones físicamente imposibles. Sin esa salida, una falla de sensor pasaría desapercibida o se mostraría como un nivel falso.
* En el HMI fue mejor separar presentación y control. Con los rectángulos acumulativos controlados por expresiones de visibilidad, el tanque se animó sin agregar redes al programa.
* Pasar de CODESYS a OpenPLC no fue copiar y pegar. Hubo que tener en cuenta diferencias de sintaxis (el punto de ámbito global), el direccionamiento IEC (`%IX` / `%QX`) y la configuración de pines de la placa.
* La lección más importante fue en el hardware: que algo funcione en un sketch de Arduino no garantiza que funcione igual con otro firmware. Las entradas deben tener un estado definido con resistencias externas, sin depender de las internas. Diagnosticar por partes (salidas, entradas, lógica, firmware) fue lo que permitió encontrar la causa.
* Con OpenPLC y una ESP32 se puede validar lógica IEC 61131-3 con hardware de bajo costo antes de pasar a un PLC industrial [2], [6].

> ⚠️ Pendiente: confirmar el último punto con los resultados finales en hardware de la [sección 7.1](7-Pruebas-y-Validacion).
