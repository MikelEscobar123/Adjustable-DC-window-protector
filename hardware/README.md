# Hardware (KiCad)

Diseño de la PCB del protector de ventana, realizado con KiCad 9.0.

> [!NOTE]
> **Diseño en proceso.** Esta es la revisión 1 de la PCB y no es el diseño final: tiene un error conocido (ver más abajo) y todavía no incluye los LED de señalización del prototipo. Los archivos de esta carpeta cambiarán en próximas revisiones.

## Contenido

| Ruta | Descripción |
| :--- | :--- |
| `kicad/adjustable-dc-window-protector.kicad_pro` | Proyecto de KiCad (abrir este archivo) |
| `kicad/adjustable-dc-window-protector.kicad_sch` | Esquemático |
| `kicad/adjustable-dc-window-protector.kicad_pcb` | Diseño de la placa |
| `gerber/` | Gerber RS-274X, taladros Excellon y archivo de trabajo `.gbrjob` |
| `bom-kicad.csv` | Lista de materiales exportada desde KiCad |

## Características de la placa

| Parámetro | Valor |
| :--- | :--- |
| Dimensiones | 64,85 × 45,05 mm |
| Capas | 2 (sin plano de masa; GND rutada con pistas) |
| Espesor | 1,6 mm |
| Tecnología | Inserción (THT) |
| Conectores | J1: entrada de alimentación (VCC, GND) · J2: carga (VCC, drenador de Q1) |

## Revisión 1: problema conocido

El esquemático une el nodo de referencia del Zener a GND, por lo que el circuito no funciona tal y como está fabricado. El ERC y el DRC de KiCad no detectan el error porque, eléctricamente, todas las conexiones son válidas. La descripción completa y la corrección están en el [README principal](../README.md#estado-del-proyecto-y-problemas-conocidos).

## Fabricación

No se recomienda fabricar esta revisión sin aplicar antes la corrección descrita arriba. Para encargar la placa, comprimir el contenido de `gerber/` en un `.zip` y subirlo al fabricante. Los archivos se generaron con la configuración por defecto de KiCad 9.
