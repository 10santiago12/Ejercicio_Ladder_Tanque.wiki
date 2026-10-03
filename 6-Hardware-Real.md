# 6. Hardware real

## 6.1 Componentes

| Cant. | Componente |
|:-:|---|
| 1 | ESP32 WROOM (DevKit) |
| 5 | LEDs (Alto, Correcto, Bajo, Vacío, Error) |
| 5 | Resistencias 220–330 Ω (una por LED) |
| 1 | Dip switch de 4 posiciones (uso 3: B1, B2, B3) |
| 3 | Resistencias 330 Ω (protección entre switch y GPIO, opcional) |
| 3 | Resistencias 10 kΩ (pull-down externo, necesarias) |
| — | Protoboard y cables |

## 6.2 Conexión de LEDs

```
GPIO → resistencia 220-330 Ω → ánodo (pata larga) → cátodo (pata corta) → GND
```

## 6.3 Conexión del dip switch (versión final)

Cada interruptor conecta dos patas opuestas (1 con 8, 2 con 7, 3 con 6, 4 con 5; se puede confirmar con el multímetro en continuidad).

Para cada switch usado (B1, B2, B3):

* Una pata va a **3.3 V** de la ESP32 (por la resistencia de 330 Ω si se usa).
* En la misma fila va el GPIO correspondiente, que lee el nivel.
* Esa misma fila también va por una resistencia de **10 kΩ a GND** (pull-down).

Resultado: switch apagado = GPIO en **0**, switch encendido = GPIO en **1**. Eso coincide con el ladder (contactos sin negar esperan un 1), así que no hubo que invertir nada en el programa.

> ¿Por qué pull-down externo? Mira [[Problemas y soluciones|8-Problemas-y-Soluciones]].

## 6.4 GND común

Todo (switches, LEDs, resistencias) debe compartir la misma línea de GND del protoboard, y esa línea debe llegar a un pin GND de la ESP32. Un riel de GND que no está puenteado con el resto fue una causa de fallas "sin razón aparente".

## 6.5 Esquemático y montaje

<!-- IMAGEN 7: esquemático / foto del cableado real (vista general) -->

---

⬅️ [[Implementación en OpenPLC|5-Implementacion-en-OpenPLC]] | ➡️ [[Pruebas y validación|7-Pruebas-y-Validacion]]
