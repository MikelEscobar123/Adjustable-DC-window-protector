# Protector ajustable de ventana para alimentación DC

[![Licencia: CC BY 4.0](https://img.shields.io/badge/Licencia-CC%20BY%204.0-lightgrey.svg)](LICENSE)
![Estado: PCB rev. 2 diseñada](https://img.shields.io/badge/estado-PCB%20rev.%202%20dise%C3%B1ada-blue)
![KiCad 9](https://img.shields.io/badge/KiCad-9.0-314cb0)
![OrCAD PSpice 25.1](https://img.shields.io/badge/OrCAD%20PSpice-25.1-c8102e)

> *Adjustable DC window protector — under/over-voltage cut-off based on an LM324 window comparator, a Zener reference and an IRF540N low-side MOSFET switch.*

Circuito de protección para sistemas alimentados en corriente continua que **desconecta la carga cuando la tensión de alimentación sale de una ventana de trabajo** definida por un umbral mínimo (subtensión) y uno máximo (sobretensión). En su versión final, la ventana está centrada en **9 V**, la placa indica con un LED qué tipo de fallo se ha producido y los dos umbrales se pueden ajustar de forma independiente con trimmers.

<p align="center">
  <img src="docs/img/fase2-pcb-3d.png" alt="Vista 3D de la PCB final (revisión 2)" width="75%">
</p>

## Índice

- [Evolución del proyecto](#evolución-del-proyecto)
- [Características (diseño final)](#características-diseño-final)
- [Principio de funcionamiento](#principio-de-funcionamiento)
- [Cálculo de los umbrales](#cálculo-de-los-umbrales)
- [Fase 1 — Diseño inicial](#fase-1--diseño-inicial)
- [Fase 2 — Diseño final](#fase-2--diseño-final)
- [Lista de materiales](#lista-de-materiales)
- [Calibración y puesta en marcha](#calibración-y-puesta-en-marcha)
- [Estado del proyecto](#estado-del-proyecto)
- [Limitaciones y mejoras propuestas](#limitaciones-y-mejoras-propuestas)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Licencia](#licencia)

## Evolución del proyecto

El proyecto se ha desarrollado en dos fases. La primera validó el concepto en simulación y en protoboard y produjo una primera PCB; la segunda adapta el circuito a una batería de 9 V, corrige el error detectado en esa PCB e incorpora la señalización en la propia placa.

| | Fase 1 — Diseño inicial | Fase 2 — Diseño final |
| :--- | :--- | :--- |
| Aplicación | Batería de 12 V | Batería de 9 V |
| Ventana (simulación) | ≈ 10,0 V – 14,7 V | ≈ 8,1 V – 10,0 V |
| Divisores | R1 = R2 = 47 kΩ · R3 = 91 kΩ · R4 = 47 kΩ | R1 = 5,1 kΩ · R2 = 8,2 kΩ · R3 = R4 = 10 kΩ |
| Referencia del Zener en la PCB | Unida a GND por error: la placa no funciona | Red `VREF` independiente |
| Señalización | Solo en el prototipo de protoboard | LED de subtensión y sobretensión en la PCB |
| Hardware | Protoboard + PCB revisión 1 (fabricada) | PCB revisión 2 (diseñada, pendiente de fabricar) |

## Características (diseño final)

| Parámetro | Valor |
| :--- | :--- |
| Umbral de subtensión (simulación) | ≈ 8,1 V |
| Umbral de sobretensión (simulación) | ≈ 10,0 V |
| Ajuste de umbrales | Independiente, mediante dos trimmers de 20 kΩ (RV1 y RV2) |
| Referencia de tensión | Diodo Zener de 5,1 V |
| Comparador | LM324 (2 de sus 4 amplificadores) |
| Elemento de corte | MOSFET de canal N IRF540N, conmutación en el lado bajo |
| Señalización | LED amarillo de subtensión (D4) y LED rojo de sobretensión (D5) |
| Consumo propio | Del orden de 5 mA a 9 V, más 3–6 mA del LED encendido en caso de fallo |
| PCB | 2 capas, 64,9 × 45,1 mm, componentes de inserción |

## Principio de funcionamiento

<p align="center">
  <img src="docs/img/fase2-esquema-kicad.png" alt="Esquema eléctrico final del protector de ventana (KiCad)" width="100%">
</p>

El circuito se divide en cinco bloques. En la tabla, las referencias son las del esquema de KiCad; entre paréntesis, las del esquema de simulación cuando son distintas.

| Bloque | Componentes | Función |
| :--- | :--- | :--- |
| Referencia de tensión | Rz1 (1 kΩ), D1 (Zener 5,1 V) | Genera una tensión fija `Vref ≈ 5 V` común a los dos comparadores |
| Detector de subtensión | R1, RV1 (R2), U1A | Compara una fracción de la entrada con `Vref`; su salida pasa a nivel bajo si `Vin < Vmin` |
| Detector de sobretensión | R3, RV2 (R4), U1B | Compara `Vref` con otra fracción de la entrada; su salida pasa a nivel bajo si `Vin > Vmax` |
| Lógica y corte | D2, D3, Rpu1, Rpd1, Rg1, Q1 | Función AND cableada sobre la puerta del MOSFET, que conecta o desconecta la carga |
| Señalización | R5, D4, R6, D5 | LED que se encienden cuando el comparador correspondiente detecta un fallo |

**Detector de subtensión (U1A).** El divisor R1/RV1 lleva `Vin·RV1/(R1+RV1)` a la entrada no inversora y `Vref` a la inversora. Mientras esa fracción sea mayor que `Vref` la salida está a nivel alto; cuando la tensión cae por debajo del umbral, la salida pasa a nivel bajo.

**Detector de sobretensión (U1B).** Las entradas están intercambiadas: `Vref` en la no inversora y la fracción `Vin·RV2/(R3+RV2)` en la inversora. La salida está a nivel alto mientras la entrada sea inferior al umbral máximo y pasa a nivel bajo al superarlo.

**Lógica de corte.** Las salidas de ambos comparadores se conectan a la puerta del MOSFET a través de los diodos D2 y D3, con el cátodo hacia el operacional. Dentro de la ventana, ambas salidas están a nivel alto, los diodos quedan en inverso y Rpu1 fija la puerta en `Vin·Rpd1/(Rpu1+Rpd1) ≈ 0,91·Vin`, lo que satura el MOSFET y alimenta la carga. Si cualquiera de los dos comparadores pasa a nivel bajo, su diodo conduce y lleva la puerta a ≈ 0,6 V, por debajo de la tensión umbral del IRF540N (2–4 V), y la carga queda desconectada. Rg1 limita la corriente de carga y descarga de la puerta y Rpd1 garantiza el corte si la puerta queda flotante.

**Señalización.** Cada LED va en serie con una resistencia de 2 kΩ desde `VCC` hasta la salida de su comparador: D4 (amarillo) en la salida de U1A y D5 (rojo) en la de U1B. Mientras la salida está a nivel alto (≈ `VCC` − 1,5 V), la tensión no basta para encender el LED; cuando el comparador detecta un fallo y su salida pasa a nivel bajo, el LED se enciende con 3–6 mA. En simulación, la corriente de los LED no afecta al corte: la puerta del MOSFET se mantiene en ≈ 0,6 V durante el fallo.

| Tensión de entrada | U1A (subtensión) | U1B (sobretensión) | Puerta Q1 | Carga | LED encendido |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `Vin < Vmin` | Bajo | Alto | ≈ 0,6 V | Desconectada | D4 (amarillo) |
| `Vmin < Vin < Vmax` | Alto | Alto | ≈ 0,91·Vin | Conectada | Ninguno |
| `Vin > Vmax` | Alto | Bajo | ≈ 0,6 V | Desconectada | D5 (rojo) |

## Cálculo de los umbrales

Cada comparador conmuta cuando la tensión de su divisor iguala la referencia:

```
Vmin = Vref · (1 + R1/R2)
Vmax = Vref · (1 + R3/R4)
```

Con `Vref = 5,02 V` (valor obtenido en simulación):

| | R1 | R2 | R3 | R4 | Vmin | Vmax |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Fase 1 (12 V) | 47 kΩ | 47 kΩ | 91 kΩ | 47 kΩ | ≈ 10,0 V | ≈ 14,7 V |
| Fase 2 (9 V) | 5,1 kΩ | 8,2 kΩ | 10 kΩ | 10 kΩ | ≈ 8,14 V | ≈ 10,04 V |

Los valores de la fase 2 se eligieron entre resistencias comerciales disponibles, sin asociar resistencias en serie ni en paralelo, para que la ventana quedara centrada en ≈ 9 V (±1 V).

En la PCB, R2 y R4 se sustituyen por los trimmers RV1 y RV2 (20 kΩ), montados como resistencias variables. Con 20 kΩ, el umbral mínimo se puede bajar hasta ≈ 6,3 V y el máximo hasta ≈ 7,5 V. Para obtener un umbral concreto basta con despejar la resistencia inferior del divisor:

```
RV1 = R1 · Vref / (Vmin − Vref)
RV2 = R3 · Vref / (Vmax − Vref)
```

Por ejemplo, con R1 = 5,1 kΩ, un umbral de subtensión de 7,5 V requiere RV1 ≈ 10 kΩ.

## Fase 1 — Diseño inicial

### Esquema y simulación

El circuito se diseñó y simuló en OrCAD Capture / PSpice para una batería de 12 V. El análisis transitorio dura 20 s, con una alimentación `Vbat` en rampa 8 V → 16 V → 8 V que recorre las tres zonas de funcionamiento y una carga de 100 Ω.

<p align="center">
  <img src="docs/img/fase1-esquema-pspice.png" alt="Esquema de simulación de la fase 1 en OrCAD Capture" width="90%">
</p>

<p align="center">
  <img src="docs/img/fase1-simulacion-12v.png" alt="Simulación transitoria de la fase 1: ventana de 10 a 14,7 V" width="100%">
</p>

En azul, la tensión de alimentación `V(VCC)`; en rojo, la tensión en el drenador del MOSFET `V(M1:D)`, que es igual a `VCC` con la carga desconectada y ≈ 0 V con la carga conectada. La carga se conecta al superar ≈ 10,1 V y se desconecta al superar ≈ 14,9 V, en los mismos puntos en la rampa descendente. La pequeña diferencia respecto a los valores teóricos se debe a que la tensión del Zener aumenta ligeramente con la corriente.

Punto de trabajo con `Vin = 8 V` (subtensión): U2A a nivel bajo (6 mV), puerta del MOSFET a 0,6 V y carga desconectada.

<p align="center">
  <img src="docs/img/fase1-punto-de-trabajo.png" alt="Punto de trabajo con 8 V de entrada" width="90%">
</p>

### Prototipo en protoboard

El prototipo incluye, además del circuito simulado, tres LED de señalización: uno de estado correcto (tensión dentro de la ventana), uno amarillo de subtensión y uno rojo de sobretensión.

<p align="center">
  <img src="docs/img/fase1-protoboard-v2.jpg" alt="Prototipo en protoboard, versión 2" width="48%">
  <img src="docs/img/fase1-protoboard-v1.jpg" alt="Prototipo en protoboard, versión 1" width="36%">
</p>

### PCB revisión 1

Primera placa, diseñada en KiCad 9 y fabricada. No incluía los LED de señalización.

<p align="center">
  <img src="docs/img/fase1-pcb-render.png" alt="Render 3D de la PCB revisión 1" width="48%">
  <img src="docs/img/fase1-pcb-fabricada.jpg" alt="PCB revisión 1 fabricada, sin montar" width="48%">
</p>

> [!CAUTION]
> **Error en la revisión 1: la referencia del Zener está unida a GND.** En el esquemático de KiCad, el nodo de referencia (pin 2 de Rz1, cátodo de D1 y pines 2 y 5 del LM324) estaba conectado a la red GND en lugar de formar una red propia. Como consecuencia:
>
> - El ánodo y el cátodo de D1 quedan cortocircuitados y Rz1 queda conectada directamente entre VCC y GND (disipa `VCC²/1 kΩ`, ≈ 0,26 W a 16 V, por encima de lo que admite una resistencia de 1/4 W).
> - La entrada no inversora de U1B queda a 0 V, su salida está siempre a nivel bajo y **el MOSFET no llega a conducir nunca**.
>
> El ERC y el DRC de KiCad no detectan el error porque, eléctricamente, todas las conexiones son válidas. **Se corrige en la fase 2.** En una placa de la revisión 1 ya fabricada, como GND está rutada con pistas y no hay plano de masa, se pueden cortar las pistas que unen esos pads a GND y puentear el nodo de referencia con un cable.

## Fase 2 — Diseño final

### Cambios respecto a la fase 1

| Cambio | Motivo | Detalle |
| :--- | :--- | :--- |
| Nueva ventana de funcionamiento | Adaptar el protector a una batería de 9 V | R1 = 5,1 kΩ, R2 = 8,2 kΩ, R3 = R4 = 10 kΩ → ≈ 8,1–10,0 V |
| Corrección de la referencia | Error de la PCB revisión 1 | Red `VREF` propia que une Rz1, el cátodo de D1 y los pines 2 y 5 de U1; pistas de GND rehechas |
| LED de señalización en la PCB | Llevar a la placa la señalización del prototipo | D4 (amarillo, subtensión) y D5 (rojo, sobretensión) con R5 y R6 de 2 kΩ |
| Trimmers de 20 kΩ | Con 10 kΩ no se podría bajar el umbral de sobretensión | Rango de ajuste: `Vmin` desde ≈ 6,3 V y `Vmax` desde ≈ 7,5 V |
| Esquemático completo | La revisión 1 no especificaba valores | Todos los componentes con valor; huella de los trimmers igual a la de la placa (Bourns 3296W) |

### Simulación

Simulación transitoria en PSpice con el esquema de Capture actualizado a los valores de la fase 2. La rampa de alimentación se adapta a la nueva ventana: 6 V → 8 V → 12,5 V → 16 V → 12,5 V en los instantes 0, 5, 10, 15 y 20 s.

<p align="center">
  <img src="docs/img/fase2-simulacion-9v.png" alt="Simulación transitoria de la fase 2 en PSpice: ventana de 8,1 a 10 V" width="100%">
</p>

En verde, la tensión de alimentación `V(VCC)`; en rojo, la tensión en el drenador del MOSFET `V(M1:D)`. Por debajo de la ventana la carga está desconectada (`V(M1:D) = VCC`). La carga se conecta a los 5,17 s, cuando `VCC` alcanza ≈ 8,15 V, y se desconecta a los 7,32 s, al superar ≈ 10,09 V; a partir de ahí permanece desconectada, ya que la rampa no vuelve a bajar de 12,5 V. Los valores coinciden con los teóricos (8,14 V y 10,04 V) con la misma pequeña desviación debida al Zener que en la fase 1.

### PCB revisión 2

Misma placa de 2 capas y 64,9 × 45,1 mm. Los LED y sus resistencias ocupan la esquina inferior derecha, que estaba libre, con su función serigrafiada («SOBRETENSION» y «SUBTENSION»). El ERC, el DRC y la comprobación de paridad entre esquemático y PCB pasan sin errores.

<p align="center">
  <img src="docs/img/fase2-pcb-layout.png" alt="Trazado de la PCB revisión 2 en KiCad" width="48%">
  <img src="docs/img/fase2-pcb-3d.png" alt="Vista 3D de la PCB revisión 2" width="48%">
</p>

<p align="center"><sub>Izquierda: trazado (rojo, cara superior; azul, cara inferior). Derecha: vista 3D. El modelo 3D de KiCad muestra ambos LED en rojo; D4 es amarillo.</sub></p>

El diseño en KiCad, los Gerber de fabricación y la BOM están en [`hardware/`](hardware/).

## Lista de materiales

Diseño final (PCB revisión 2):

| Ref. PCB | Ref. simulación | Valor | Encapsulado | Función |
| :--- | :--- | :--- | :--- | :--- |
| U1 | U2A, U2B | LM324 | DIP-14 | Comparadores de ventana |
| D1 | D1 | Zener 5,1 V (1N4733A; 1N751 en simulación) | DO-41 | Referencia de tensión |
| Rz1 | Rz | 1 kΩ | Axial | Polarización del Zener |
| R1 | R1 | 5,1 kΩ | Axial | Divisor de subtensión (superior) |
| RV1 | R2 | Trimmer 20 kΩ (8,2 kΩ en simulación) | Bourns 3296W | Divisor de subtensión (inferior, ajuste) |
| R3 | R3 | 10 kΩ | Axial | Divisor de sobretensión (superior) |
| RV2 | R4 | Trimmer 20 kΩ (10 kΩ en simulación) | Bourns 3296W | Divisor de sobretensión (inferior, ajuste) |
| D2, D3 | D3, D2 | 1N4148 | DO-35 | AND cableada de las salidas |
| Rpu1 | Rpu | 10 kΩ | Axial | Pull-up de puerta |
| Rpd1 | Rpd | 100 kΩ | Axial | Pull-down de puerta |
| Rg1 | Rg | 100 Ω | Axial | Resistencia de puerta |
| Q1 | M1 | IRF540N | TO-220 | Interruptor de la carga |
| D4 | — | LED amarillo 5 mm | THT Ø5 mm | Indicador de subtensión |
| D5 | — | LED rojo 5 mm | THT Ø5 mm | Indicador de sobretensión |
| R5, R6 | — | 2 kΩ | Axial | Limitación de corriente de los LED |
| J1, J2 | — | Borna 2 polos, paso 5 mm | — | Entrada de alimentación y salida a la carga |

La BOM exportada desde KiCad está en [`hardware/bom-kicad.csv`](hardware/bom-kicad.csv).

## Calibración y puesta en marcha

Se necesita una fuente de laboratorio regulable y una carga de prueba (o un polímetro) en la salida J2.

1. Ajustar la fuente a la **tensión mínima** deseada y girar RV1 hasta el punto exacto en que la carga se desconecta y se enciende el LED amarillo (D4).
2. Ajustar la fuente a la **tensión máxima** deseada y girar RV2 hasta el punto en que la carga se desconecta y se enciende el LED rojo (D5).
3. Recorrer la franja intermedia y comprobar que la carga permanece conectada y ambos LED apagados en todo el rango.

> [!WARNING]
> La carga se conecta entre el positivo de la alimentación y el drenador del MOSFET (conmutación en el lado bajo). El negativo de la carga **no** está referido a la masa de la fuente: no se debe unir a masa.

## Estado del proyecto

**Fase 1 — Diseño inicial**

- [x] Diseño y cálculo del circuito
- [x] Simulación en PSpice
- [x] Prototipo funcional en protoboard
- [x] Diseño y fabricación de la PCB revisión 1

**Fase 2 — Diseño final**

- [x] Rediseño de la ventana para 9 V y simulación en PSpice
- [x] Corrección de la referencia del Zener
- [x] LED de señalización en la PCB
- [x] PCB revisión 2: ERC, DRC y paridad sin errores; Gerber generados
- [ ] Fabricación de la revisión 2
- [ ] Montaje y validación de la PCB

## Limitaciones y mejoras propuestas

Mejoras identificadas para una posible revisión 3, ordenadas por prioridad dentro de cada apartado.

### Circuito

1. **Histéresis en los comparadores.** Sin histéresis, cuando la tensión está justo en un umbral, el ruido o la caída de tensión que provoca la propia carga al conectarse pueden hacer que la salida conmute repetidamente. Se soluciona con una resistencia de realimentación positiva en cada comparador (de la salida a la entrada no inversora, del orden de 100 kΩ – 1 MΩ), que separa los puntos de conexión y desconexión unos cientos de mV. Es la mejora más importante y puede validarse primero en PSpice.
2. **Reducción del consumo propio.** Con ≈ 5 mA de consumo, una pila de 9 V de unos 500 mAh se descargaría en unas 100 h solo por el protector. La mayor parte se debe a la polarización del Zener con 1 kΩ. Propuestas:
   - Sustituir el Zener por una referencia de bajo consumo (TL431, LM385), que funciona con decenas de µA.
   - Aumentar el valor de los divisores (por ejemplo, a 100 kΩ).
   - Sustituir el LM324 por un comparador de bajo consumo (LM393, TLV3702), diseñado específicamente para esta función.
3. **MOSFET de nivel lógico.** El IRF540N está especificado con 10 V de puerta y, con una batería de 9 V, recibe ≈ 8 V o menos. Con la carga de 100 Ω funciona, pero con cargas mayores su resistencia en conducción aumentaría y se calentaría. Un MOSFET de nivel lógico en el mismo encapsulado TO-220 (IRLZ44N, IRLB8721) conduce plenamente con 4–5 V.
4. **Protección y robustez.**
   - Condensador de desacoplo de 100 nF junto a la alimentación del LM324.
   - Protección frente a inversión de polaridad (diodo en serie o, con menos pérdidas, un MOSFET de canal P) y frente a transitorios (diodo TVS).
   - Secciones C y D del LM324, que no se usan, configuradas como seguidores con la entrada no inversora a un potencial fijo, para evitar oscilaciones y consumo innecesario.
5. **LED de estado correcto.** La PCB solo indica los fallos; añadir el LED verde del prototipo permitiría ver a simple vista que la placa está alimentada y la carga conectada.

### PCB

- **Plano de masa** en la cara inferior en lugar de rutar GND con pistas: reduce el ruido y hace más difícil repetir un error de conexión como el de la referencia del Zener.
- **Agujeros de montaje y puntos de prueba** (VCC, GND, VREF y las salidas de los comparadores) para facilitar la fijación de la placa y las medidas durante la calibración.
- **Pistas más anchas en el camino de la carga** (J2, Q1 y GND) si se van a manejar corrientes superiores a unos cientos de mA.

### Documentación y repositorio

- **Validación experimental de la revisión 2:** fotos de la placa montada y una tabla con los umbrales medidos frente a los simulados.
- **Release en GitHub** con los Gerber comprimidos en un `.zip`, listos para enviar al fabricante.
- **Verificación automática con GitHub Actions:** ejecutar el ERC y el DRC de KiCad (`kicad-cli`) en cada cambio para detectar errores de diseño antes de fabricar.
- **Versión del README en inglés**, para ampliar el alcance del proyecto.

## Estructura del repositorio

```
.
├── docs/
│   ├── img/                      Imágenes del README (prefijo fase1- / fase2-)
│   ├── esquema-kicad.pdf         Esquemático final exportado desde KiCad
│   └── esquema-simulacion.pdf    Esquema de simulación de la fase 1 con el punto de trabajo
├── hardware/
│   ├── kicad/                    Proyecto KiCad 9 (esquemático y PCB, revisión 2)
│   ├── gerber/                   Archivos de fabricación de la revisión 2 (Gerber y taladros)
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
