# Protector ajustable de ventana para alimentación DC

[![Licencia: CC BY 4.0](https://img.shields.io/badge/Licencia-CC%20BY%204.0-lightgrey.svg)](LICENSE)

> *Adjustable DC window protector — under/over-voltage cut-off based on an LM324 window comparator, a Zener reference and an IRF540N low-side MOSFET switch.*

Circuito de protección para sistemas alimentados en corriente continua que **desconecta la carga cuando la tensión de alimentación sale de una ventana de trabajo** definida por un umbral mínimo (subtensión) y uno máximo (sobretensión). Con los valores actuales la ventana está centrada en torno a **9 V** (por ejemplo, una batería o pila de 9 V), y los umbrales se pueden desplazar cambiando las resistencias de los divisores o ajustando los trimmers.

<p align="center">
  <img src="docs/img/esquema.png" alt="Esquema eléctrico del protector de ventana" width="90%">
</p>

## Índice

- [Características](#características)
- [Principio de funcionamiento](#principio-de-funcionamiento)
- [Cálculo de los umbrales](#cálculo-de-los-umbrales)
- [Simulación](#simulación)
- [Lista de materiales](#lista-de-materiales)
- [Implementación](#implementación)
- [Calibración y puesta en marcha](#calibración-y-puesta-en-marcha)
- [Estado del proyecto y problemas conocidos](#estado-del-proyecto-y-problemas-conocidos)
- [Limitaciones y mejoras propuestas](#limitaciones-y-mejoras-propuestas)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Licencia](#licencia)

## Características

| Parámetro | Valor |
| :--- | :--- |
| Umbral de subtensión (valores de simulación) | ≈ 8,1 V |
| Umbral de sobretensión (valores de simulación) | ≈ 10,0 V |
| Ajuste de umbrales (PCB) | Independiente, mediante dos trimmers de 20 kΩ (RV1 y RV2) |
| Referencia de tensión | Diodo Zener de 5,1 V |
| Comparador | LM324 (2 de sus 4 amplificadores) |
| Elemento de corte | MOSFET de canal N IRF540N, conmutación en el lado bajo |
| Consumo propio | Del orden de 5 mA a 9 V, dominado por la polarización del Zener (más 3–6 mA del LED que esté encendido en caso de fallo) |
| Señalización | PCB (rev. 2): LED amarillo de subtensión y LED rojo de sobretensión. Prototipo de protoboard: además, LED de estado correcto |

## Principio de funcionamiento

El circuito se divide en cinco bloques:

| Bloque | Componentes | Función |
| :--- | :--- | :--- |
| Referencia de tensión | Rz (1 kΩ), D1 (Zener 5,1 V) | Genera una tensión fija `Vref ≈ 5 V` común a los dos comparadores |
| Detector de subtensión | R1, R2, U2A | Compara una fracción de la entrada con `Vref`; su salida pasa a nivel bajo si `Vin < Vmin` |
| Detector de sobretensión | R3, R4, U2B | Compara `Vref` con otra fracción de la entrada; su salida pasa a nivel bajo si `Vin > Vmax` |
| Lógica y corte | D2, D3, Rpu, Rpd, Rg, M1 | Función AND cableada sobre la puerta del MOSFET, que conecta o desconecta la carga |
| Señalización | R5, D4, R6, D5 | LED que se encienden cuando el comparador correspondiente detecta un fallo |

**Detector de subtensión (U2A).** El divisor R1/R2 lleva `Vin·R2/(R1+R2)` a la entrada no inversora y `Vref` a la inversora. Mientras esa fracción sea mayor que `Vref` la salida está a nivel alto; cuando la tensión cae por debajo del umbral, la salida pasa a nivel bajo.

**Detector de sobretensión (U2B).** Las entradas están intercambiadas: `Vref` en la no inversora y la fracción `Vin·R4/(R3+R4)` en la inversora. La salida está a nivel alto mientras la entrada sea inferior al umbral máximo y pasa a nivel bajo al superarlo.

**Lógica de corte.** Las salidas de ambos comparadores se conectan a la puerta del MOSFET a través de los diodos D2 y D3, con el cátodo hacia el operacional. Dentro de la ventana, ambas salidas están a nivel alto, los diodos quedan en inverso y Rpu fija la puerta en `Vin·Rpd/(Rpu+Rpd) ≈ 0,91·Vin`, lo que satura el MOSFET y alimenta la carga. Si cualquiera de los dos comparadores pasa a nivel bajo, su diodo conduce y lleva la puerta a ≈ 0,6 V, por debajo de la tensión umbral del IRF540N (2–4 V), y la carga queda desconectada. Rg limita la corriente de carga y descarga de la puerta y Rpd garantiza el corte si la puerta queda flotante.

**Señalización.** Cada LED va en serie con una resistencia de 2 kΩ desde `VCC` hasta la salida de su comparador: D4 (amarillo) en la salida de U2A y D5 (rojo) en la de U2B. Mientras la salida está a nivel alto (≈ `VCC` − 1,5 V) la tensión no basta para encender el LED; cuando el comparador detecta un fallo y su salida pasa a nivel bajo, el LED se enciende con 3–6 mA. Simulado en PSpice, la corriente de los LED no afecta al corte: la puerta del MOSFET sigue en ≈ 0,6 V durante el fallo.

| Tensión de entrada | U2A (subtensión) | U2B (sobretensión) | Puerta M1 | Carga |
| :--- | :---: | :---: | :---: | :---: |
| `Vin < Vmin` | Bajo | Alto | ≈ 0,6 V | Desconectada |
| `Vmin < Vin < Vmax` | Alto | Alto | ≈ 0,91·Vin | Conectada |
| `Vin > Vmax` | Alto | Bajo | ≈ 0,6 V | Desconectada |

## Cálculo de los umbrales

Cada comparador conmuta cuando la tensión de su divisor iguala la referencia:

```
Vmin = Vref · (1 + R1/R2)
Vmax = Vref · (1 + R3/R4)
```

Con los valores de la simulación (`Vref = 5,02 V`, R1 = 5,1 kΩ, R2 = 8,2 kΩ, R3 = R4 = 10 kΩ), elegidos entre valores comerciales sin asociar resistencias en serie ni en paralelo:

```
Vmin = 5,02 · (1 + 5,1/8,2) ≈ 8,14 V
Vmax = 5,02 · (1 + 10/10)  ≈ 10,04 V
```

La ventana queda centrada en ≈ 9 V (±1 V). En versiones anteriores se usaron R1 = R2 = 47 kΩ, R3 = 91 kΩ y R4 = 47 kΩ, que daban una ventana de ≈ 10,0–14,7 V para baterías de 12 V.

En la PCB, R2 y R4 se sustituyen por los trimmers RV1 y RV2 (20 kΩ), montados como resistencias variables. Con 20 kΩ, el umbral mínimo se puede bajar hasta ≈ 6,3 V y el máximo hasta ≈ 7,5 V. Para obtener un umbral concreto basta con despejar la resistencia inferior del divisor:

```
RV1 = R1 · Vref / (Vmin − Vref)
RV2 = R3 · Vref / (Vmax − Vref)
```

Por ejemplo, con R1 = 5,1 kΩ, un umbral de subtensión de 7,5 V requiere RV1 ≈ 10 kΩ.

## Simulación

El circuito se ha simulado en OrCAD Capture / PSpice con un análisis transitorio de 20 s. La alimentación `Vbat` es una rampa lineal 8 V → 16 V → 8 V que recorre las tres zonas de funcionamiento, y la carga es una resistencia de 100 Ω.

<p align="center">
  <img src="docs/img/simulacion-transitoria.png" alt="Simulación transitoria: tensión de alimentación y tensión en el drenador del MOSFET" width="100%">
</p>

En azul, la tensión de alimentación `V(VCC)`. En rojo, la tensión en el drenador del MOSFET `V(M1:D)`, que es igual a `VCC` cuando la carga está desconectada y ≈ 0 V cuando está conectada. La carga se conecta al superar ≈ 8,15 V, se desconecta al superar ≈ 10,09 V y vuelve a conectarse y desconectarse en los mismos puntos en la rampa descendente. La pequeña diferencia respecto a los valores teóricos se debe a que la tensión del Zener aumenta ligeramente con la corriente.

Punto de trabajo con `Vin = 8 V` (subtensión): U2A a nivel bajo, puerta del MOSFET a ≈ 0,6 V y carga desconectada. *La captura del esquema corresponde a los valores de resistencias anteriores; con los actuales 8 V sigue estando por debajo de `Vmin`, por lo que el estado es el mismo.*

<p align="center">
  <img src="docs/img/esquema-punto-de-trabajo.png" alt="Punto de trabajo con 8 V de entrada" width="90%">
</p>

Los archivos de la simulación y las instrucciones para reproducirla están en [`simulation/`](simulation/).

## Lista de materiales

| Ref. simulación | Ref. PCB | Valor | Encapsulado | Función |
| :--- | :--- | :--- | :--- | :--- |
| U2A, U2B | U1 | LM324 | DIP-14 | Comparadores de ventana |
| D1 | D1 | Zener 5,1 V (1N751 en simulación; 1N4733A en la PCB) | DO-35 / DO-41 | Referencia de tensión |
| Rz | Rz1 | 1 kΩ | Axial | Polarización del Zener |
| R1 | R1 | 5,1 kΩ | Axial | Divisor de subtensión (superior) |
| R2 | RV1 | 8,2 kΩ / trimmer 20 kΩ | Axial / Bourns 3296W | Divisor de subtensión (inferior, ajuste) |
| R3 | R3 | 10 kΩ | Axial | Divisor de sobretensión (superior) |
| R4 | RV2 | 10 kΩ / trimmer 20 kΩ | Axial / Bourns 3296W | Divisor de sobretensión (inferior, ajuste) |
| D2, D3 | D3, D2 | 1N4148 | DO-35 | AND cableada de las salidas |
| Rpu | Rpu1 | 10 kΩ | Axial | Pull-up de puerta |
| Rpd | Rpd1 | 100 kΩ | Axial | Pull-down de puerta |
| Rg | Rg1 | 100 Ω | Axial | Resistencia de puerta |
| M1 | Q1 | IRF540N | TO-220 | Interruptor de la carga |
| — | D4 | LED amarillo 5 mm | THT Ø5 mm | Indicador de subtensión |
| — | D5 | LED rojo 5 mm | THT Ø5 mm | Indicador de sobretensión |
| — | R5, R6 | 2 kΩ | Axial | Limitación de corriente de los LED |
| — | J1, J2 | Borna 2 polos, paso 5 mm | — | Entrada de alimentación y salida a la carga |

La BOM exportada desde KiCad está en [`hardware/bom-kicad.csv`](hardware/bom-kicad.csv).

## Implementación

### Prototipo en protoboard

Además del circuito simulado, el prototipo incluye tres LED de señalización: uno de estado correcto (tensión dentro de la ventana), uno amarillo de subtensión y uno rojo de sobretensión.

<p align="center">
  <img src="docs/img/prototipo-protoboard-v2.jpg" alt="Prototipo en protoboard, versión 2" width="48%">
  <img src="docs/img/prototipo-protoboard-v1.jpg" alt="Prototipo en protoboard, versión 1" width="36%">
</p>

### PCB

> [!NOTE]
> **Los archivos de `hardware/` corresponden a la revisión 2, que todavía no se ha fabricado ni probado.** Esta revisión corrige el error de la revisión 1 (ver [problemas conocidos](#estado-del-proyecto-y-problemas-conocidos)) y añade los LED de subtensión y sobretensión. La foto de la placa fabricada corresponde a la revisión 1.

Placa de 2 capas de 64,9 × 45,1 mm y 1,6 mm de espesor, diseñada en KiCad 9 con componentes de inserción. Incluye bornas para la entrada (J1) y la carga (J2), trimmers para el ajuste de los umbrales y, desde la revisión 2, los LED de subtensión (D4, amarillo) y sobretensión (D5, rojo), con su función serigrafiada en la placa.

<p align="center">
  <img src="docs/img/pcb-render.png" alt="Render 3D de la PCB, revisión 2" width="48%">
  <img src="docs/img/pcb-fabricada.jpg" alt="PCB fabricada (revisión 1), sin montar" width="48%">
</p>

El diseño en KiCad y los Gerber de fabricación están en [`hardware/`](hardware/).

## Calibración y puesta en marcha

Se necesita una fuente de laboratorio regulable y una carga de prueba (o un polímetro) en la salida J2.

1. Ajustar la fuente a la **tensión mínima** deseada y girar RV1 hasta el punto exacto en que la carga se desconecta y se enciende el LED amarillo (D4).
2. Ajustar la fuente a la **tensión máxima** deseada y girar RV2 hasta el punto en que la carga se desconecta y se enciende el LED rojo (D5).
3. Recorrer la franja intermedia y comprobar que la carga permanece conectada en todo el rango.

> [!WARNING]
> La carga se conecta entre el positivo de la alimentación y el drenador del MOSFET (conmutación en el lado bajo). El negativo de la carga **no** está referido a la masa de la fuente: no se debe unir a masa.

## Estado del proyecto y problemas conocidos

- [x] Diseño y cálculo del circuito
- [x] Simulación en PSpice
- [x] Prototipo funcional en protoboard
- [x] Diseño y fabricación de la PCB (revisión 1)
- [x] Diseño de la PCB revisión 2: corrección de la referencia del Zener y LED de señalización
- [ ] Fabricación de la revisión 2
- [ ] Montaje y validación de la PCB

> [!CAUTION]
> **Error en la PCB revisión 1 (corregido en la revisión 2): la referencia del Zener está unida a GND.** En el esquemático de KiCad, el nodo de referencia (pin 2 de Rz1, cátodo de D1 y pines 2 y 5 del LM324) está conectado a la red GND en lugar de formar una red propia. Como consecuencia:
>
> - El ánodo y el cátodo de D1 están cortocircuitados y Rz1 queda conectada directamente entre VCC y GND (disipa `VCC²/1 kΩ`, ≈ 0,26 W a 16 V, por encima de lo que admite una resistencia de 1/4 W).
> - La entrada no inversora de U1B queda a 0 V, su salida está siempre a nivel bajo y **el MOSFET no llega a conducir nunca**.
>
> **Corrección (aplicada en la revisión 2):** red `VREF` propia que une el pin 2 de Rz1, el cátodo de D1 y los pines 2 y 5 de U1, con el ánodo de D1 en GND. **En la placa de la revisión 1 ya fabricada:** como GND está rutada con pistas, sin plano de masa, se pueden cortar las pistas que unen esos pads a GND y puentear el nodo de referencia con un cable.

## Limitaciones y mejoras propuestas

- **Sin histéresis.** Cerca de los umbrales, el ruido o la caída de tensión que provoca la propia carga pueden hacer que la salida oscile. Se puede solucionar añadiendo una resistencia de realimentación positiva en cada comparador.
- **Amplificadores sin usar.** Las secciones C y D del LM324 tienen las entradas al aire. Es recomendable configurarlas como seguidores con la entrada no inversora a un potencial fijo.
- **LED de estado correcto.** La PCB solo indica los fallos; se podría añadir el LED de estado correcto del prototipo.
- **Protección de entrada.** Añadir protección frente a inversión de polaridad y transitorios (por ejemplo, un diodo TVS) y un condensador de desacoplo junto al LM324.

## Estructura del repositorio

```
.
├── docs/
│   ├── img/                      Esquemas, simulación, fotos y render de la PCB
│   ├── esquema-kicad.pdf         Esquemático de la PCB exportado desde KiCad
│   └── esquema-simulacion.pdf    Esquema de simulación con el punto de trabajo
├── hardware/
│   ├── kicad/                    Proyecto KiCad 9 (esquemático y PCB)
│   ├── gerber/                   Archivos de fabricación (Gerber y taladros)
│   └── bom-kicad.csv             Lista de materiales exportada desde KiCad
└── simulation/
    └── pspice/                   Proyecto OrCAD Capture / PSpice
```

## Herramientas

- [OrCAD Capture / PSpice](https://www.cadence.com/en_US/home/tools/pcb-design-and-analysis/orcad.html) 25.1: captura del esquema y simulación.
- [KiCad](https://www.kicad.org/) 9.0: esquemático, diseño de la PCB y generación de Gerber.

## Licencia

Este proyecto se distribuye bajo la licencia [Creative Commons Atribución 4.0 Internacional (CC BY 4.0)](LICENSE). Puedes copiarlo, modificarlo y usarlo con cualquier fin, incluso comercial, **siempre que menciones a los autores originales**, enlaces la licencia e indiques si has hecho cambios.

Forma de citarlo:

> Mikel Escobar y colaboradores, *Protector ajustable de ventana para alimentación DC*, 2026. https://github.com/MikelEscobar123/Adjustable-DC-window-protector — CC BY 4.0.

---

Proyecto académico de la asignatura *Tecnología Electrónica*.
