

El desarrollo del Channel Estimator (CE) requiere identificar las señales disponibles en el sistema, sus dominios de representación y las relaciones temporales entre ellas.

El estimador utiliza una **referencia digital conocida** y una **señal observada mediante el camino de realimentación** para identificar la respuesta equivalente del canal analógico.

Estas señales no necesariamente tienen la misma tasa de muestreo ni están alineadas temporalmente, por lo que es necesario establecer su correspondencia.

## 2. Señales principales

| Señal | Descripción | Dominio |
|---|---|---|
| $a[k]$ | Secuencia de símbolos PAM4 generada por el transmisor. | Discreto |
| $x[n]$ | Referencia digital utilizada por el CE, correspondiente a la salida del ecualizador. | Discreto |
| $r(t)$ | Señal analógica a la salida del camino de conversión. | Continuo |
| $r[n]$ | Representación discreta equivalente de la salida del canal, utilizada para el modelado y simulación. | Discreto |
| $y_{\mathrm{cal}}[m]$ | Secuencia de observaciones digitalizadas por el Cal ADC. | Discreto |

Los índices $k$, $n$ y $m$ corresponden a secuencias diferentes y no deben interpretarse como instantes equivalentes.

### Referencia digital

La señal $x[n]$ representa la secuencia de referencia conocida que utiliza el estimador para predecir la respuesta del canal.

En el sistema físico, el procesamiento digital trabaja con múltiples muestras en paralelo. Para el modelo equivalente se utiliza una representación secuencial $x[n]$.

La correspondencia entre ambas representaciones deberá conservar el orden temporal y la asociación con los caminos de conversión.

### Señal analógica

La señal $r(t)$ representa la salida analógica del camino de conversión, que reúne las contribuciones de las distintas bandas del FI-DAC.

Para las simulaciones de alto nivel se utiliza también una representación discreta $r[n]$, definida sobre la grilla temporal del modelo equivalente.

Es importante distinguir que **$r[n]$ es una representación matemática de la señal y no una secuencia obtenida directamente de un ADC físico**.

### Señal observada

El Cal ADC obtiene observaciones de la señal analógica en determinados instantes de tiempo.

De forma simplificada:

$$
y_{\mathrm{cal}}[m]
=
Q\left\{r_{\mathrm{obs}}(t_m)\right\}
$$

donde:

- $t_m$ es el instante de adquisición de la observación $m$.
- $r_{\mathrm{obs}}(t)$ es la señal analógica presente en la entrada del Cal ADC.
- $Q\{\cdot\}$ representa la cuantización.

Esta expresión considera un ADC ideal salvo por la cuantización. En el modelo completo podrán incorporarse efectos como ruido, jitter, offset, ganancia y ancho de banda limitado.

La señal $r_{\mathrm{obs}}(t)$ puede diferir de $r(t)$ si existen bloques adicionales en el camino de realimentación.

Las características y el modelo de observación se desarrollan en [Calibration ADC](Cal-ADC).

## 3. Correspondencia temporal entre referencia y observación

La referencia digital y las observaciones del Cal ADC pertenecen a secuencias con distintas tasas de muestreo.

Por lo tanto, **el índice $m$ de una observación no coincide necesariamente con el índice $n$ de la referencia digital**.

Para cada observación es necesario establecer su correspondencia temporal con la señal de referencia.

Podemos definir:

- $m$: índice de observación del Cal ADC.
- $t_m$: instante físico de esa observación.
- $n_m$: índice de referencia asociado a la observación, una vez establecida la alineación temporal.

La relación entre $m$ y $n_m$ dependerá del esquema de muestreo, los retardos del sistema y el mecanismo de sincronización.

Además, el estimador necesita acceder a un conjunto de muestras de referencia alineadas con cada observación para calcular la salida estimada.

Esta información permitirá identificar qué fase del canal corresponde a cada muestra y qué coeficientes deben actualizarse.

La determinación de la alineación temporal se desarrolla en [Correlador](Correlador).

## 4. Interfaces entre bloques

Las principales relaciones de información para el desarrollo del estimador son:

| Interfaz | Información intercambiada |
|---|---|
| EQ → CE | Referencia digital utilizada para la estimación. |
| Camino analógico → Cal ADC | Señal analógica observada mediante realimentación. |
| Cal ADC → CE | Muestras digitalizadas y su información temporal asociada. |
| Correlador → CE | Información necesaria para establecer la alineación temporal. |
| CE → Adaptation Engine | Estimación del canal para asistir la actualización del ecualizador. |

Esta tabla describe las **relaciones funcionales**, no las interfaces RTL definitivas.

Los formatos de datos, las señales de control, las memorias y los mecanismos de transferencia deberán definirse durante el diseño de la arquitectura digital.

## 5. Aspectos pendientes de definición

Para avanzar hacia la implementación es necesario precisar:

- La correspondencia entre la referencia secuencial $x[n]$ y los datos paralelos disponibles a la salida del EQ.
- Los bloques físicos incluidos en el canal equivalente y en el camino de observación.
- La información de temporización disponible para asociar cada muestra del Cal ADC con la referencia.
- El mecanismo de selección de fase y acceso al historial de muestras.
- El formato y la frecuencia de actualización de la información entregada por el CE al Adaptation Engine.

Estas definiciones permitirán establecer las interfaces del estimador sin introducir suposiciones sobre señales o mecanismos de hardware que todavía no estén especificados.

## Ver también

- [Arquitectura FI-DAC](Arquitectura-FI-DAC)
- [Sistema reducido](Sistema-reducido)
- [Canal equivalente SISO PTV](Canal-equivalente-SISO-PTV)
- [Calibration ADC](Cal-ADC)
- [Correlador](Correlador)
- [Arquitectura del CE](Arquitectura-del-CE)
