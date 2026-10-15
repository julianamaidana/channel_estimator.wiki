## Contexto del proyecto

El Proyecto Marco **FI-AFE** estudia arquitecturas de conversión digital-analógica y analógica-digital con **entrelazado en frecuencia** (FI-DAC y FI-ADC), orientadas a comunicaciones ópticas coherentes de alta velocidad.

<a href="https://github.com/user-attachments/assets/e0f0a8b1-dbca-492e-8724-0cc927a4bb77">
  <img width="100%" alt="image" src="https://github.com/user-attachments/assets/e0f0a8b1-dbca-492e-8724-0cc927a4bb77" />
</a>
*Figura 1. Arquitectura general del Proyecto Marco. El Channel Estimator (CE) se ubica en el lazo de calibración del transmisor.*

El proyecto contempla un sistema objetivo y una versión de velocidad reducida que se utiliza como referencia inicial para el desarrollo y la validación.

| Parámetro | Sistema objetivo | Sistema reducido |
|---|---|---|
| Modulación | DP-QAM16 | PAM4 |
| Tasa de datos especificada | 3,2 Tb/s | 100 Gb/s |
| Tasa de símbolos | 480 GBd | 60 GBd |
| Tasa de muestreo equivalente | 576 GS/s | 72 GS/s |
| Bandas | 4 | 2 |

Los valores de la tabla corresponden al **Proyecto Marco**. La tasa de datos especificada no debe confundirse automáticamente con el producto entre tasa de símbolos y bits por símbolo, que representa una tasa bruta y puede seguir otra convención.

El estudio inicial se realiza sobre el **sistema reducido**. Su arquitectura, parámetros y señales se documentan en [Sistema reducido](Sistema-reducido).

## Problema que aborda el trabajo

El camino analógico del FI-DAC incluye sub-DACs entrelazados temporalmente, mezcladores, amplificadores y elementos de combinación de bandas. Sus respuestas no son ideales ni necesariamente coincidentes.

Entre las no idealidades relevantes se encuentran:

- Diferencias de **ganancia** y **fase** entre caminos.
- Diferencias de **retardo** y de respuesta temporal.
- Diferencias en **ancho de banda** y **respuesta en frecuencia**.
- Errores lineales asociados a los **mezcladores** y otros bloques analógicos.

Estas diferencias afectan la reconstrucción de la señal. Sus características dependen del dispositivo y algunas pueden variar durante la operación, por ejemplo, con la tensión de alimentación o la temperatura (**PVT**: proceso, tensión y temperatura).

En lugar de identificar individualmente cada componente físico, se busca estimar la **respuesta lineal equivalente** del camino analógico, que incorpora el efecto combinado de esas no idealidades dentro de las limitaciones del modelo adoptado.

El **Channel Estimator (CE)** utiliza dos fuentes de información:

- **Referencia digital:** señal a la salida del ecualizador del transmisor (EQ LTX).
- **Observación:** muestras de baja tasa obtenidas de la salida analógica mediante el ADC de calibración (**Cal ADC**).

El estimador no compensa directamente el canal. Entrega información sobre su respuesta equivalente para asistir la adaptación del ecualizador, que realiza la compensación.

## Objetivos

### Objetivo general

Diseñar, implementar y verificar un **estimador adaptativo del canal equivalente del FI-DAC**, incluyendo los mecanismos de alineamiento temporal necesarios para relacionar las observaciones del Cal ADC con la referencia digital.

### Objetivos específicos

1. Definir el modelo equivalente del camino analógico y las señales disponibles para su estimación.
2. Construir un entorno de simulación con generación de señales, planta analógica equivalente y modelo comportamental del Cal ADC.
3. Estudiar el efecto de las no idealidades del Cal ADC sobre la calidad de la estimación y establecer criterios de tolerancia.
4. Desarrollar y validar el Channel Estimator en punto flotante, considerando su arquitectura SISO de 16 fases y adaptación LMS.
5. Desarrollar y validar el correlador y la estrategia de alineamiento temporal.
6. Evaluar precisión, convergencia, capacidad de seguimiento, robustez y complejidad computacional.
7. Desarrollar la representación en punto fijo, la arquitectura RTL, la verificación y la evaluación de recursos de hardware.

## Alcance

### Bloques que se diseñan

- **Channel Estimator:** estimador SISO con **16 kernels**, uno por fase del patrón de entrelazado. Los coeficientes se actualizan mediante LMS.
- **Correlador y alineamiento:** identificación del desplazamiento temporal entre referencia y observación, necesaria para seleccionar la ventana y la fase correctas.
- **Arquitectura digital:** representación numérica, almacenamiento de coeficientes, control, datapath, RTL y verificación.

Las interfaces exactas, la cantidad de taps y la organización interna del hardware se definirán durante el desarrollo.

### Bloques que se modelan para validar

- **Generación de señales:** PRBS, mapper PAM4 y conformado, inicialmente mediante modelos simplificados.
- **Camino analógico equivalente:** planta con respuestas conocidas; primero una respuesta FIR común a las 16 fases y luego respuestas diferenciadas por fase.
- **Cal ADC:** modelo comportamental del muestreo, cuantización y no idealidades relevantes para la observación.

Estos modelos permiten probar el estimador sin requerir inicialmente una implementación física completa del FI-DAC.


## Relación con otros desarrollos del Proyecto Marco

| Bloque o línea de trabajo | Relación con este desarrollo |
|---|---|
| PRBS, Mapper, Pulse Shaping and Inter-Channel Skew Compensator | Proporciona la cadena de generación de señales. Se utiliza inicialmente una versión simplificada para las pruebas. |
| FI Analog Calibration (Digital Logic) | Aborda funciones de calibración analógica complementarias. Deben precisarse sus interacciones con la estimación del canal. |
| Inter-Band Skew Correlator and Compensator | Alinea las bandas entre sí; es diferente del alineamiento entre la referencia del CE y el camino de observación. |
| Monitoring, Debug and Configuration (Register Map, RISC-V) | Define los mecanismos de configuración y acceso a parámetros del sistema. |
| Circuitos del submuestreador y de su reloj | Pueden utilizar los resultados del estudio de sensibilidad del CE para definir requisitos del camino de observación. |
| Simulador del FI-DAC | Permitirá contrastar o reemplazar la planta simplificada por un modelo de mayor fidelidad. |
| Ecualizador del transmisor y motor de adaptación | Utilizan la información estimada para asistir la compensación del camino analógico. |

