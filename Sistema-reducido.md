
## 1. Descripción general

El Proyecto Marco FI-AFE contempla un sistema de comunicaciones ópticas coherentes de gran ancho de banda. Para el desarrollo y validación inicial de los distintos bloques se utiliza una configuración reducida que conserva las características principales de la arquitectura.

Este sistema constituye la referencia para el desarrollo del **Channel Estimator (CE)**.

En particular, se utiliza un FI-DAC de dos bandas, cada una implementada mediante ocho sub-DACs entrelazados temporalmente.

<!-- Insertar aquí el diagrama del sistema reducido -->

## 2. Parámetros principales

| Parámetro | Valor |
|---|---|
| Modulación | PAM4 |
| Tasa de símbolos | 60 GBd |
| Relación de muestras por símbolo | 6/5 |
| Tasa de muestreo equivalente | 72 GS/s |
| Ancho de banda especificado | 30 GHz |
| Cantidad de bandas | 2 |
| Tasa equivalente por banda | 36 GS/s |
| Sub-DACs por banda | 8 |
| Tasa de cada sub-DAC | 4,5 GS/s |
| Frecuencia del reloj DSP | 375 MHz |
| Frecuencia del LO | 18 GHz |
| Resolución nominal del DAC | 8 bits |
| ENOB de referencia | 7 bits |

## 3. Relación entre tasa de símbolos y tasa de muestreo

La **tasa de símbolos** indica cuántos símbolos de modulación se generan por segundo. En PAM4, cada símbolo representa uno de cuatro niveles de amplitud.

Para transmitirlos, se construye una forma de onda mediante un filtro de conformación de pulsos (*pulse shaping*). Esta señal se representa digitalmente mediante muestras que describen su evolución temporal.

Por lo tanto, es importante distinguir:

- **Símbolos:** contienen la información modulada.
- **Muestras:** representan los valores de la forma de onda en determinados instantes.

En el sistema reducido, la tasa de símbolos es de 60 GBd y se utiliza una relación de 6/5 muestras por símbolo:

$$
F_s=60\ \text{GBd}\times\frac65
=72\ \text{GS/s}
$$

Esto significa que, por cada cinco períodos de símbolo, transcurren seis períodos de muestreo.

El procesamiento digital permite obtener las muestras de la forma de onda a la tasa deseada, sin necesidad de que cada muestra coincida con el instante de un símbolo.

Los fundamentos de PAM4, *pulse shaping* y Raised Cosine se desarrollan en [Generación de señales](Generacion-de-senales).

## 4. Distribución entre bandas y sub-DACs

La arquitectura utiliza dos bandas, cada una con una tasa equivalente de 36 GS/s.

Cada banda contiene ocho sub-DACs de 4,5 GS/s:

$$
F_{s,\mathrm{banda}}=8\times4.5
=36\ \text{GS/s}
$$

Considerando las dos bandas:

$$
F_{s,\mathrm{eq}}=2\times36
=72\ \text{GS/s}
$$

Esta última relación expresa la tasa agregada asociada a la representación equivalente del sistema.

Es importante distinguir los dos mecanismos:

- **Entrelazado temporal:** permite alcanzar 36 GS/s por banda mediante ocho sub-DACs.
- **Entrelazado en frecuencia:** permite generar la señal de mayor ancho de banda combinando dos regiones espectrales.

Por lo tanto, los 72 GS/s no corresponden a un único DAC físico operando a esa frecuencia.

La tasa de muestreo equivalente tampoco debe confundirse con el ancho de banda ocupado por la señal, que depende de su contenido espectral y del procesamiento aplicado.

## 5. Relación con el reloj del DSP

La tasa equivalente de 72 GS/s es mucho mayor que la frecuencia de reloj del procesamiento digital, que es de 375 MHz.

Para manejar esa cantidad de información, el DSP utiliza procesamiento paralelo.

La cantidad de posiciones de muestra equivalentes por ciclo de reloj es:

$$
N_{\mathrm{DSP}}=
\frac{72\times10^9\ \text{muestras/s}}
{375\times10^6\ \text{ciclos/s}}
=192\ \text{muestras/ciclo}
$$

La distribución correspondiente es:

| Nivel | Posiciones de muestra por ciclo DSP |
|---|---:|
| Sistema completo | 192 |
| Cada banda | 96 |
| Cada sub-DAC | 12 |

Para cada banda:

$$
\frac{36\ \text{GS/s}}{375\ \text{MHz}}
=96\ \text{muestras/ciclo}
$$

Para cada sub-DAC:

$$
\frac{4.5\ \text{GS/s}}{375\ \text{MHz}}
=12\ \text{muestras/ciclo}
$$

Esto permite distinguir tres conceptos:

- **Tasa de muestreo equivalente:** cantidad de posiciones temporales representadas por segundo.
- **Frecuencia del DSP:** cantidad de ciclos de procesamiento por segundo.
- **Paralelismo:** cantidad de valores que deben procesarse por ciclo para sostener la tasa requerida.

Las 192 posiciones representan el paralelismo equivalente del sistema. La organización física de los datos entre los bloques digitales depende de la arquitectura implementada.

## 6. Relación con el Channel Estimator

El modelo de canal utilizado para el sistema reducido contempla **16 fases o kernels**, asociadas al patrón de entrelazado de los sub-DACs.

Es importante no confundir:

- **192 posiciones de muestra por ciclo DSP:** están relacionadas con la tasa de procesamiento y el paralelismo.
- **16 fases del canal:** corresponden a las respuestas diferenciadas que representa el modelo equivalente.

Por lo tanto, las 192 posiciones no implican que existan 192 filtros distintos.

El Channel Estimator utiliza la referencia digital y las observaciones obtenidas mediante el Cal ADC para identificar las respuestas del canal.

Dado que el Cal ADC observa la señal a una tasa menor que la representación equivalente de 72 GS/s, es necesario establecer:

- Qué instante de la señal corresponde a cada observación.
- Qué muestras de referencia se necesitan para estimar la salida correspondiente.
- A qué fase del canal pertenece la observación.

Estos aspectos se relacionan con la sincronización, la selección de fase y la actualización de los coeficientes del estimador.

La formulación matemática del modelo de 16 fases se desarrolla en [Canal equivalente SISO PTV](Canal-equivalente-SISO-PTV).

## Ver también

- [Arquitectura FI-DAC](Arquitectura-FI-DAC)
- [Generación de señales](Generacion-de-senales)
- [Señales y parámetros](Senales-y-parametros)
- [Canal equivalente SISO PTV](Canal-equivalente-SISO-PTV)
- [Calibration ADC](Cal-ADC)
