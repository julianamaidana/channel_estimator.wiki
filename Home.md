# Channel Estimator 

## Descripción general

Esta Wiki reúne la documentación técnica, los fundamentos teóricos y los resultados del desarrollo del **Estimador de Canal Adaptativo (Channel Estimator, CE)**, correspondiente al Proyecto Marco **FI-AFE**.

Su objetivo es centralizar la documentación, los fundamentos teóricos, las decisiones de diseño y los resultados obtenidos durante el desarrollo del proyecto, proporcionando un espacio de consulta y referencia para sus integrantes.

La documentación general del proyecto se encuentra en la [Wiki FI-AFE_2026](https://github.com/Fundacion-Fulgor/FI-AFE_2026/wiki).

## Índice de documentación

| Sección | Descripción |
|---|---|
| [Fundamentos teóricos](Muestreo-tasas-y-paralelismo) | Conceptos de procesamiento digital de señales, sistemas de comunicación y estimación adaptativa. |
| [Sistema de referencia](Sistema-de-referencia) | Arquitectura FI-DAC, señales, parámetros y alcance del sistema estudiado. |
| [Modelo y arquitectura](Canal-equivalente-SISO-PTV) | Canal equivalente, Channel Estimator, correlador y Cal ADC. |
| [Estado del arte](Estado-del-arte) | Análisis de publicaciones, comparación de alternativas y referencias bibliográficas. |
| [Desarrollo y validación](Modelado-y-simulacion) | Modelos de alto nivel, experimentos, resultados y desarrollo digital. |
| [Decisiones y pendientes](Decisiones-y-pendientes) | Decisiones arquitectónicas, hipótesis, preguntas abiertas y próximos pasos. |

## Alcance del trabajo

El trabajo se concentra en el desarrollo de un estimador adaptativo del canal equivalente asociado al camino analógico del FI-DAC.

Se consideran:

- **Channel Estimator:** estimación de la respuesta equivalente mediante 16 kernels asociados a las fases del sistema.
- **Correlador:** alineamiento temporal entre la referencia digital y las observaciones.
- **Entorno de simulación:** modelos de generación de señales, camino analógico y Cal ADC para validar el estimador.
- **Implementación digital:** modelado en punto fijo, arquitectura RTL, verificación y evaluación de recursos.

La integración con el motor de adaptación del ecualizador se documentará conforme se definan sus interfaces y el alcance correspondiente.

## Organización de la documentación

Las páginas podrán incluir:

- Explicaciones conceptuales y ejemplos.
- Definiciones matemáticas y referencias bibliográficas.
- Diagramas y descripciones arquitectónicas.
- Análisis de alternativas y decisiones de diseño.
- Experimentos, resultados y conclusiones.

Se distinguirá entre **información confirmada, hipótesis de trabajo y decisiones pendientes**, para mantener la documentación consistente con el avance de la investigación.

