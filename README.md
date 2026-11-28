# Protector Ajustable por Ventana de Tensión DC

Circuito de protección electrónica contra subtensión y sobretensión para sistemas de alimentación en corriente continua, basado en un **comparador de ventana con LM324** y corte de carga mediante **MOSFET IRF540N**.

## Características principales

* **Umbrales de corte regulables:** Los límites mínimo (subtensión) y máximo (sobretensión) se configuran de forma independiente mediante **potenciómetros** en los divisores de entrada.
* **Tensión de referencia estable:** Diodo Zener encargado de fijar el voltaje de comparación para ambos amplificadores operacionales.
* **Corte de potencia eficiente:** Desconexión rápida de la carga mediante MOSFET canal N (`IRF540N`) controlado por lógica de diodos desde las salidas del comparador.
* **Señalización visual de estado:**
  * **LED Azul:** Tensión dentro de la ventana de trabajo (carga activa).
  * **LED Amarillo (`OUT 1`):** Alerta de subtensión (carga desconectada).
  * **LED Rojo (`OUT 2`):** Alerta de sobretensión (carga desconectada).

## Arquitectura del circuito

| Bloque | Componente principal | Función |
| :--- | :--- | :--- |
| **Comparador de ventana** | `LM324` | Evalúa simultáneamente los umbrales mínimo y máximo |
| **Ajuste de umbrales** | Potenciómetros (x2) | Calibración fina de los puntos de disparo de subtensión y sobretensión |
| **Referencia de tensión** | Diodo Zener | Proporciona una referencia fija frente a variaciones de entrada |
| **Acoplamiento lógico** | Diodos `1N4007` (x2) | Aíslan ambas salidas del comparador hacia la puerta del MOSFET |
| **Etapa de corte** | MOSFET `IRF540N` | Habilita o interrumpe el paso de corriente hacia la carga |

## Calibración y puesta en marcha

1. Alimentar el circuito con una fuente de laboratorio regulable fijada en la **tensión mínima de corte deseada** y ajustar el potenciómetro de subtensión hasta que se apague el LED azul y se encienda el LED amarillo.
2. Subir la fuente hasta la **tensión máxima de corte deseada** y ajustar el potenciómetro de sobretensión hasta que se apague el LED azul y se encienda el LED rojo.
3. Verificar que en toda la franja intermedia permanece encendido únicamente el LED azul.
