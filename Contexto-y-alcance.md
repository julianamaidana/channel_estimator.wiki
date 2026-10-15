
# Contexto y alcance

## Contexto del proyecto

El Proyecto Marco **FI-AFE** está orientado al desarrollo de un front-end analógico basado en arquitecturas de conversión digital-analógica y analógica-digital con **entrelazado en frecuencia** (FI-DAC y FI-ADC), para aplicaciones en comunicaciones ópticas coherentes de alta velocidad.

<a href="https://github.com/user-attachments/assets/e0f0a8b1-dbca-492e-8724-0cc927a4bb77">
  <img width="100%" alt="Arquitectura general del Proyecto Marco FI-AFE" src="https://github.com/user-attachments/assets/e0f0a8b1-dbca-492e-8724-0cc927a4bb77" />
</a>

El sistema utiliza múltiples bandas de frecuencia y caminos de conversión para alcanzar tasas de muestreo y anchos de banda superiores a los que puede proporcionar un único conversor.

Se consideran dos configuraciones:

| Parámetro | Sistema objetivo | Sistema reducido |
|---|---|---|
| Modulación | DP-QAM16 | PAM4 |
| Tasa de datos especificada | 3,2 Tb/s | 100 Gb/s |
| Tasa de símbolos | 480 GBd | 60 GBd |
| Tasa de muestreo equivalente | 576 GS/s | 72 GS/s |
| Bandas | 4 | 2 |

El desarrollo inicial se realiza sobre el **sistema reducido**, que permite estudiar y validar los distintos bloques antes de abordar una configuración de mayor velocidad.

Su arquitectura, parámetros y señales se detallan en [Sistema reducido](Sistema-reducido).

## Problema que aborda el trabajo

En el FI-DAC, la señal digital se distribuye entre distintos caminos de conversión que incluyen sub-DACs entrelazados temporalmente, mezcladores, amplificadores y elementos de combinación de bandas.

Estos caminos presentan diferencias de **ganancia, fase, retardo y respuesta en frecuencia**, que afectan la reconstrucción de la señal analógica. Además, algunas de estas características pueden variar durante el funcionamiento del sistema debido a cambios en la tensión de alimentación y la temperatura.

Para compensar estas no idealidades, es necesario conocer la respuesta equivalente del camino analógico. Sin embargo, esta respuesta no se conoce exactamente y puede cambiar con las condiciones de operación.

El **Channel Estimator (CE)** busca identificarla a partir de dos señales:

- **Referencia digital:** señal a la salida del ecualizador del transmisor (EQ LTX).
- **Señal observada:** muestras obtenidas mediante un ADC de calibración (Cal ADC) que observa la salida del camino analógico a baja tasa.

El canal se representa mediante un **modelo SISO periódicamente variante en el tiempo (PTV)**, con 16 fases asociadas al patrón de entrelazado de los sub-DACs. Cada fase se caracteriza mediante un conjunto de coeficientes FIR (*kernel*) que representa su respuesta equivalente.

Uno de los principales desafíos es que el Cal ADC proporciona observaciones a una tasa mucho menor que la tasa de muestreo equivalente del sistema. Por lo tanto, es necesario determinar qué fase y qué muestras de referencia corresponden a cada observación antes de actualizar los coeficientes.

El CE utiliza esta información para **estimar y seguir las variaciones de la respuesta lineal equivalente**. La estimación obtenida se entrega al motor de adaptación del ecualizador, encargado de utilizarla para asistir la compensación de las no idealidades.

## Objetivos

### Objetivo general

Desarrollar y verificar un **estimador de canal adaptativo para el FI-DAC**, capaz de identificar la respuesta equivalente de sus caminos analógicos a partir de una referencia digital y de observaciones de baja tasa.

### Objetivos específicos

1. **Modelar el canal equivalente:** definir su representación SISO PTV y las respuestas FIR asociadas a las 16 fases.
2. **Desarrollar un entorno de simulación:** integrar la generación de señales, el camino analógico equivalente y un modelo comportamental del Cal ADC.
3. **Desarrollar el Channel Estimator:** implementar la estimación adaptativa mediante LMS y evaluar su precisión, convergencia y capacidad de seguimiento.
4. **Resolver el alineamiento temporal:** desarrollar un correlador que permita asociar las observaciones del Cal ADC con las muestras de referencia correspondientes.
5. **Evaluar las no idealidades del Cal ADC:** analizar su impacto sobre el desempeño del estimador y determinar requisitos y tolerancias.
6. **Desarrollar la implementación digital:** convertir los modelos a punto fijo, definir la arquitectura RTL, verificar su funcionamiento y evaluar los recursos de hardware.

## Alcance

El trabajo comprende el desarrollo del **Channel Estimator y del correlador**, junto con los modelos necesarios para evaluar su funcionamiento dentro del sistema FI-DAC.

### Bloques que se diseñan

- **Channel Estimator:** arquitectura SISO con 16 kernels adaptativos, uno por fase. Se utiliza LMS para actualizar los coeficientes a partir del error entre la salida estimada y la observación del Cal ADC.

- **Correlador:** determina el alineamiento temporal entre la referencia y las observaciones, permitiendo seleccionar correctamente la fase y la ventana de muestras utilizadas por el estimador.

- **Arquitectura digital:** desarrollo de la representación en punto fijo, organización de memorias y operaciones, control, implementación RTL y verificación funcional.

La cantidad de coeficientes por kernel, las interfaces y los detalles de implementación se definirán y evaluarán durante el desarrollo.

### Bloques que se modelan para validar

Para desarrollar y verificar el estimador se construirá un entorno de simulación en Python que represente los bloques necesarios del sistema.

- **Generación de señales:** PRBS, mapper PAM4 y conformado de pulsos, para producir señales de prueba representativas del sistema de comunicaciones.

- **Camino analógico equivalente:** inicialmente se utilizará un modelo FIR con coeficientes fijos e iguales para las 16 fases. Posteriormente se incorporarán diferencias entre fases para representar las no idealidades de los caminos analógicos.

- **Cal ADC:** modelo comportamental que permita simular el muestreo de baja tasa, la cuantización y los efectos de no idealidades como ruido, jitter, errores de ganancia, offset y limitaciones de ancho de banda.

Estos modelos permiten conocer las características de la planta y las condiciones de observación, de manera que puedan compararse los resultados del estimador con los valores de referencia y analizar su desempeño.

El objetivo no es implementar físicamente estos bloques, sino contar con un entorno de validación que pueda evolucionar e integrarse posteriormente con modelos de mayor fidelidad desarrollados dentro del Proyecto Marco.

### Límites del alcance

No se contempla el diseño a nivel de circuito del Cal ADC y su T&H, la implementación definitiva del generador de señales, ni el desarrollo del simulador físico completo del FI-DAC.

Tampoco se incluyen el diseño del mapa de registros, la interfaz con el procesador ni la implementación del compensador de skew entre bandas, ya que corresponden a otros desarrollos del proyecto.

La implementación del **Adaptation Engine** del ecualizador permanece pendiente de definición. Se estudiará su integración con el CE para establecer qué información necesita y cómo se utilizarán los coeficientes estimados.

## Relación con otros desarrollos del Proyecto Marco

El desarrollo del estimador se relaciona con otros bloques del sistema, tanto por las señales que utiliza como por la información que proporciona.

| Bloque o línea de trabajo | Relación con este desarrollo |
|---|---|
| **PRBS, Mapper, Pulse Shaping and Inter-Channel Skew Compensator** | Generación y procesamiento de la señal digital. Se utiliza inicialmente una versión simplificada para las simulaciones. |
| **FI Analog Calibration (Digital Logic)** | Desarrolla mecanismos de calibración complementarios. Se deberá estudiar su interacción con las no idealidades consideradas por el estimador. |
| **Inter-Band Skew Correlator and Compensator** | Compensa diferencias temporales entre bandas. Es distinto del correlador que alinea la referencia digital con la observación del Cal ADC. |
| **Monitoring, Debug and Configuration (Register Map, RISC-V)** | Proporciona mecanismos para configurar y supervisar los bloques digitales. |
| **Circuitos del submuestreador y de su reloj** | El estudio de las no idealidades del Cal ADC permitirá aportar requisitos para el diseño del camino de observación. |
| **Simulador del FI-DAC** | Permitirá evaluar el estimador utilizando una representación más completa de los caminos analógicos. |
| **Ecualizador del transmisor y Adaptation Engine** | Utilizan la respuesta estimada del canal para asistir la compensación mediante la actualización del ecualizador. |
