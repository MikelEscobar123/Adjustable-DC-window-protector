# Simulación (OrCAD Capture / PSpice)

Proyecto de simulación del protector de ventana, creado con OrCAD Capture y PSpice 25.1.

## Contenido

| Archivo | Descripción |
| :--- | :--- |
| `pspice/proyectoprotectorbaterias.opj` | Proyecto de OrCAD Capture (abrir este archivo) |
| `pspice/PROYECTOPROTECTORBATERIAS.DSN` | Esquema del circuito |
| `pspice/proyectoprotectorbaterias-PSpiceFiles/SCHEMATIC1/SCHEMATIC1.net` | Netlist SPICE del circuito |
| `pspice/proyectoprotectorbaterias-PSpiceFiles/SCHEMATIC1/sim1.sim` | Perfil de simulación `sim1` |
| `pspice/proyectoprotectorbaterias-PSpiceFiles/SCHEMATIC1/sim1/sim1.cir` | Archivo de entrada de PSpice generado a partir del perfil |

El esquema corresponde al diseño final (fase 2), con una ventana centrada en 9 V: R1 = 5,1 kΩ, R2 = 8,2 kΩ, R3 = R4 = 10 kΩ. En la fase 1 se usaron R1 = R2 = 47 kΩ, R3 = 91 kΩ y R4 = 47 kΩ, con una rampa de 8 V a 16 V; esa versión está en el historial del repositorio.

Los nombres de los archivos se mantienen tal y como los generó OrCAD, ya que el `.opj` hace referencia a ellos por su nombre.

## Perfil de simulación `sim1`

- **Análisis:** transitorio de 0 a 20 s con un paso máximo de 1 ms (`.TRAN 0 20s 0 0.001`).
- **Estímulo:** `Vbat` es una fuente PWL que describe una rampa 6 V → 8 V → 12,5 V → 16 V → 12,5 V en los instantes 0, 5, 10, 15 y 20 s (en la fase 1: 8 V → 12,5 V → 16 V → 12,5 V → 8 V).
- **Carga:** resistencia `RL` de 100 Ω entre `VCC` y el drenador del MOSFET.
- **Modelos:** `LM324`, `D1N751`, `D1N4148` e `IRF540` de las librerías estándar de PSpice (`nom.lib`).

## Cómo reproducirla

1. Abrir `pspice/proyectoprotectorbaterias.opj` con OrCAD Capture.
2. Seleccionar el perfil `SCHEMATIC1-sim1` y ejecutar la simulación (*PSpice → Run*).
3. En el visor, representar `V(VCC)` y `V(M1:D)` para obtener la gráfica de [`docs/img/fase2-simulacion-9v.png`](../docs/img/fase2-simulacion-9v.png). La gráfica de la fase 1 está en [`docs/img/fase1-simulacion-12v.png`](../docs/img/fase1-simulacion-12v.png).

Los archivos de resultados (`.dat`, `.out`, etc.) no se incluyen en el repositorio porque se regeneran en cada simulación.
