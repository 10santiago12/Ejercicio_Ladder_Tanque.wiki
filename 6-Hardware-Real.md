# 6. Hardware real

El prototipo usa componentes de prototipado rápido: un **dip switch** que hace de sensores de nivel y **LEDs** que hacen de luces piloto. Así se pueden forzar las 8 combinaciones de entrada, incluidas las de falla, cosa difícil de lograr con sensores reales en un tanque.

## 6.1 Lista de materiales

| Cant. | Componente | Función |
|:-:|---|---|
| 1 | ESP32 WROOM-32 DevKit | Controlador (ejecuta el programa de OpenPLC) |
| 5 | LED de 5 mm (azul, amarillo-verde, verde, amarillo, rojo) | H4 Vacío, H2 Bajo, H1 Correcto, H3 Alto, H5 Error |
| 5 | Resistencia 220–330 Ω | Limitación de corriente de cada LED |
| 1 | Dip switch de 4 posiciones | Sensores B1, B2 y B3 (la 4.ª posición no se usa) |
| 3 | Resistencia 330 Ω | Protección en serie entre switch y GPIO |
| 3 | Resistencia 10 kΩ | Pull-down externo de cada entrada |
| 1 | Protoboard + jumpers | Montaje |

## 6.2 Circuito de salida (LEDs)

```
GPIO ──[ 220–330 Ω ]──►|── GND
                     ánodo  cátodo
```

La corriente de cada LED es aproximadamente `I = (3.3 V − Vf) / R`. Con un LED rojo (Vf ≈ 2.0 V):

| R | Corriente aprox. |
|---|---|
| 220 Ω | ≈ 5.9 mA |
| 330 Ω | ≈ 3.9 mA |

Ambos valores son suficientes para ver bien el LED y están muy por debajo de lo que puede entregar un GPIO de la ESP32 [5].

## 6.3 Circuito de entrada (dip switch con pull-down)

Cada posición del dip switch une dos patas opuestas (1↔8, 2↔7, 3↔6, 4↔5), lo que se confirmó con el multímetro en modo continuidad. Para cada entrada B1, B2 y B3:

```
3.3 V ──[ 330 Ω ]──/ ──┬──── GPIO (B1/B2/B3)
                switch │
                     [10 kΩ]
                       │
                      GND
```

| Estado del switch | Voltaje en el GPIO | Lectura |
|---|---|---|
| Abierto | 0 V (por el pull-down) | 0 |
| Cerrado | 3.3 × 10k / (10k + 330) ≈ **3.19 V** | 1 |

Con el switch cerrado, 3.19 V está por encima del umbral de nivel alto de la ESP32 (V<sub>IH</sub> = 0.75·VDD ≈ 2.48 V) [5], así que la lectura es confiable. Con el switch abierto, el pull-down asegura 0 V en lugar de dejar el pin flotando.

Con esta conexión, **switch encendido = 1 lógico = sensor detecta líquido**. Esto coincide con la convención del ladder, así que no hubo que invertir nada en el programa. La razón por la que se usó pull-down externo en lugar del pull-up interno está en [Problemas y soluciones](8-Problemas-y-Soluciones).

## 6.4 Tierra común

Todos los elementos (switches, LEDs y resistencias) comparten el mismo riel de GND del protoboard, y ese riel va a un pin GND de la ESP32. Un riel de GND sin puentear con el resto fue una de las causas de fallas intermitentes durante el montaje.

## 6.5 Montaje

La ESP32 está a la izquierda del protoboard. En el centro están el dip switch (B1–B3) y sus resistencias, y a la derecha la fila de 5 LEDs con sus resistencias limitadoras. La alimentación de 3.3 V y la tierra común se distribuyen por los rieles del protoboard.

<p align="center">
  <img src="https://raw.githubusercontent.com/10santiago12/Ejercicio_Ladder_Tanque/main/images/Montaje_1.JPEG" alt="Montaje general" width="700">
</p>
<p align="center"><em>Figura 6.1. Vista general del montaje: ESP32 WROOM-32, dip switch y LEDs indicadores en el protoboard.</em></p>

Las fotos de cada caso de prueba están en [Pruebas y validación](7-Pruebas-y-Validacion).
