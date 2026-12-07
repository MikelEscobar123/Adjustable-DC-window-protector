# Hardware (KiCad)

Diseño de la PCB del protector de ventana, realizado con KiCad 9.0.

> [!NOTE]
> **Revisión 2, pendiente de fabricar y probar.** Corrige el error de la revisión 1 (ver más abajo) y añade los LED de subtensión (D4, amarillo) y sobretensión (D5, rojo) con sus resistencias de 2 kΩ (R5, R6). El ERC, el DRC y la comprobación de paridad entre esquemático y PCB pasan sin errores.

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

## Cambios de la revisión 2

- **Referencia del Zener corregida.** En la revisión 1 el esquemático unía el nodo de referencia del Zener a GND, por lo que el circuito no funcionaba tal y como se fabricó (el ERC y el DRC no lo detectan porque eléctricamente las conexiones son válidas). Ahora existe una red `VREF` propia (Rz1 pin 2, cátodo de D1, U1 pines 2 y 5) y se han rehecho las pistas de GND afectadas. Detalles en el [README principal](../README.md#estado-del-proyecto-y-problemas-conocidos).
- **LED de señalización.** D4 (amarillo, subtensión) y D5 (rojo, sobretensión), alimentados desde `VCC` a través de R5 y R6 (2 kΩ) y conectados a las salidas de U1A y U1B. Están en la esquina inferior derecha, con su función serigrafiada.
- **Valores en el esquemático.** Todas las resistencias tienen valor (ventana centrada en 9 V) y la huella de los trimmers coincide con la de la placa (Bourns 3296W, 20 kΩ).

## Fabricación

Los Gerber de `gerber/` corresponden a la revisión 2. Para encargar la placa, comprimir el contenido de `gerber/` en un `.zip` y subirlo al fabricante. Los archivos se generaron con la configuración por defecto de KiCad 9.
