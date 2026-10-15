# Channel Estimator 

## Descripción general

Esta Wiki reúne la documentación técnica, los fundamentos teóricos y los resultados del desarrollo del **Estimador de Canal Adaptativo (Channel Estimator, CE)**, correspondiente al Proyecto Marco **FI-AFE**.

Su objetivo es centralizar la documentación, los fundamentos teóricos, las decisiones de diseño y los resultados obtenidos durante el desarrollo del proyecto, proporcionando un espacio de consulta y referencia para sus integrantes.

La documentación general del proyecto se encuentra en la [Wiki FI-AFE_2026](https://github.com/Fundacion-Fulgor/FI-AFE_2026/wiki).


## Índice de documentación

| Sección | Descripción |
|---|---|
| [Fundamentos teóricos](Fundamentos-teoricos) | Conceptos de procesamiento digital de señales, sistemas de comunicación y procesamiento adaptativo. |
| [Sistema de referencia](Sistema-de-referencia) | Arquitectura FI-DAC, señales, parámetros y características del sistema estudiado. |
| [Modelo y arquitectura](Modelo-y-arquitectura) | Modelo del canal equivalente y arquitectura general del sistema de estimación. |
| [Desarrollo por bloques](Desarrollo-por-bloques) | Investigación, alternativas, decisiones de diseño, implementación y validación de cada bloque. |
| [Integración y evaluación](Integracion-y-evaluacion) | Integración de los modelos, experimentos, resultados y evaluación del sistema completo. |
| [Seguimiento y referencias](Seguimiento-y-referencias) | Decisiones generales, cuestiones pendientes, planificación y bibliografía. |


## Alcance del trabajo

El trabajo se concentra en el desarrollo de un estimador adaptativo del canal equivalente asociado al camino analógico del FI-DAC.

Se consideran:

- **Channel Estimator:** estimación de la respuesta equivalente mediante 16 kernels asociados a las fases del sistema.
- **Correlador:** alineamiento temporal entre la referencia digital y las observaciones.
- **Entorno de simulación:** modelos de generación de señales, camino analógico y Cal ADC para validar el estimador.
- **Implementación digital:** modelado en punto fijo, arquitectura RTL, verificación y evaluación de recursos.

La integración con el motor de adaptación del ecualizador se documentará conforme se definan sus interfaces y el alcance correspondiente.


## Organización de la documentación

La documentación se organiza por temas y bloques funcionales, reuniendo en cada uno el proceso completo de investigación y desarrollo.

Cada bloque podrá incluir:

- **Fundamentos y antecedentes:** conceptos necesarios y publicaciones relacionadas.
- **Alternativas estudiadas:** propuestas consideradas y comparación de sus características.
- **Decisiones de diseño:** soluciones seleccionadas y justificación técnica.
- **Modelado e implementación:** ecuaciones, diagramas, parámetros y arquitectura desarrollada.
- **Validación y resultados:** pruebas, métricas, gráficos y conclusiones.
- **Pendientes:** limitaciones, hipótesis y aspectos por resolver.

Los resultados de la integración y las evaluaciones del sistema completo se documentarán por separado.

Se distinguirá entre información confirmada, hipótesis de trabajo y decisiones pendientes.


