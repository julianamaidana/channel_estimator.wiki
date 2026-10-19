

Un **Frequency-Interleaved Digital-to-Analog Converter (FI-DAC)** es una arquitectura que permite generar señales analógicas de gran ancho de banda mediante múltiples caminos de conversión que procesan distintas porciones del espectro.

Su principal motivación es superar las limitaciones de un único DAC, tanto en su **tasa de conversión** como en el **ancho de banda analógico** que puede reproducir con suficiente precisión.

Para ello, el sistema de referencia combina dos técnicas:

- **Entrelazado temporal (Time Interleaving):** distribuye las muestras entre varios sub-DACs, permitiendo alcanzar una mayor tasa de conversión equivalente.
- **Entrelazado en frecuencia (Frequency Interleaving):** distribuye el espectro entre distintos caminos analógicos, que posteriormente se combinan para reconstruir la señal completa.

Estas técnicas resuelven limitaciones diferentes y pueden utilizarse conjuntamente.

## 2. De las muestras digitales a una señal analógica

Antes de estudiar los entrelazados, es importante comprender qué hace un DAC.

Un **Digital-to-Analog Converter (DAC)** recibe valores digitales correspondientes a una secuencia de muestras y genera una señal analógica a partir de ellos.

Las muestras representan valores de una forma de onda en determinados instantes. Sin embargo, la salida del DAC no existe solamente en esos instantes: es una señal de tiempo continuo.

Por ejemplo, un DAC puede mantener el nivel correspondiente a cada muestra hasta la siguiente actualización. Este comportamiento se conoce como **retención de orden cero (Zero-Order Hold, ZOH)**.

La señal resultante presenta escalones, pero sigue siendo una señal analógica definida entre los instantes de actualización.

Otras arquitecturas pueden utilizar pulsos de salida diferentes. En todos los casos, la forma temporal de esos pulsos influye en el espectro generado.

Además, los filtros de reconstrucción permiten atenuar las imágenes espectrales introducidas por el proceso de conversión.

Por lo tanto, la respuesta analógica final depende tanto de las muestras digitales como del comportamiento del DAC y de los componentes posteriores.

## 3. Entrelazado temporal (Time Interleaving)

El entrelazado temporal permite aumentar la tasa de conversión utilizando varios DACs individuales de menor velocidad, denominados **sub-DACs**.

En lugar de que un único conversor procese todas las muestras, estas se distribuyen entre varios sub-DACs que realizan conversiones en instantes intercalados.

### Distribución de muestras

En el sistema reducido, cada banda utiliza ocho sub-DACs de 4,5 GS/s.

La tasa equivalente por banda es:

```math
F_{s,\mathrm{banda}}=8\times4.5=36\ \mathrm{GS/s}
```

Para una secuencia de muestras de una banda, la distribución puede representarse como:

| Sub-DAC | Índices de muestra |
|---|---|
| 0 | 0, 8, 16, 24, ... |
| 1 | 1, 9, 17, 25, ... |
| 2 | 2, 10, 18, 26, ... |
| ... | ... |
| 7 | 7, 15, 23, 31, ... |

Cada sub-DAC procesa una de cada ocho muestras.

Esto no significa que un sub-DAC se encienda mientras todos los demás permanecen apagados. Los instantes de conversión están intercalados, pero las contribuciones analógicas pueden mantenerse activas y superponerse dependiendo de la implementación.

### Reconstrucción de la señal de la banda

Los sub-DACs generan contribuciones analógicas que deben combinarse respetando la temporización de las muestras.

De esta manera se obtiene la señal analógica correspondiente a la banda, con una tasa equivalente mayor que la de cada conversor individual.

La forma exacta de combinar esas contribuciones depende de la arquitectura física utilizada.

### ¿Qué ocurre si los sub-DACs no son idénticos?

Idealmente, todos los sub-DACs deberían presentar el mismo comportamiento, salvo por sus instantes de conversión.

Sin embargo, los caminos reales pueden presentar diferencias de:

- **Ganancia:** amplificación o atenuación.
- **Retardo y skew:** desplazamientos temporales y diferencias de retardo entre caminos.
- **Respuesta en frecuencia:** variaciones en la amplitud y fase de las componentes espectrales.

Como cada sub-DAC procesa determinadas posiciones temporales, estas diferencias pueden introducir errores periódicos en la señal reconstruida.

## 4. Entrelazado en frecuencia (Frequency Interleaving)

El entrelazado en frecuencia permite generar una señal de mayor ancho de banda distribuyendo su contenido espectral entre distintos caminos de conversión.

El procedimiento general consiste en separar digitalmente las bandas, convertirlas a señales analógicas, trasladarlas espectralmente cuando sea necesario y combinarlas en una única salida.

### Separación digital de las bandas

El procesamiento digital genera las señales que corresponden a las diferentes porciones del espectro.

Esto puede involucrar filtrado digital, cambios de tasa y traslaciones espectrales, dependiendo de la arquitectura.

Cada camino procesa una banda de menor ancho de banda que la señal completa.

Es importante entender que **las bandas se distinguen por su contenido espectral**, no porque se transmitan una después de la otra.

### Traslación en frecuencia mediante mezcladores

Una banda puede generarse inicialmente a frecuencias menores y luego trasladarse a una región más alta del espectro mediante un **mezclador (mixer)** y un oscilador local (LO).

Un mezclador ideal basado en multiplicación combina la señal de entrada con una señal sinusoidal de frecuencia conocida.

Por ejemplo, si la entrada contiene un tono de 7 GHz y el LO opera a 18 GHz, aparecen componentes en:

```math
f_{\mathrm{LO}}+f=18+7=25\ \mathrm{GHz}
```

```math
f_{\mathrm{LO}}-f=18-7=11\ \mathrm{GHz}
```

Por lo tanto, un mezclador no genera únicamente la frecuencia deseada. Es necesario seleccionar espectralmente la componente correspondiente y rechazar las imágenes no deseadas.

Este mecanismo permite que un DAC genere una señal a frecuencias relativamente bajas que posteriormente se desplaza a una región más alta del espectro.

### Combinación analógica de las bandas

Una vez convertidas y ubicadas en sus regiones espectrales, las bandas se reúnen mediante un combinador analógico.

En el diagrama del Proyecto Marco, este bloque aparece denominado **Multiplexer**.

Su función debe distinguirse de la de un multiplexor digital convencional:

- Un multiplexor digital selecciona una entrada entre varias.
- El combinador analógico de bandas reúne simultáneamente las contribuciones de los distintos caminos.

Para comprenderlo, supongamos que:

- La banda baja contiene un tono de 5 GHz.
- La banda alta contiene un tono de 25 GHz.

Si ambas señales tienen amplitud unitaria, un combinador ideal produciría:

```math
r(t)=\cos(2\pi\,5\times10^9t)+\cos(2\pi\,25\times10^9t)
```

La salida es **una única señal analógica de tiempo continuo**, cuya forma de onda resulta de sumar ambas contribuciones.

No aparece primero el tono de 5 GHz y después el de 25 GHz: ambos están presentes simultáneamente.

Si observamos la salida en el dominio temporal, veremos una forma de onda compuesta. Si analizamos su espectro mediante Fourier, encontraremos las dos componentes de frecuencia.

Este es el principio del multiplexado en frecuencia: distintas bandas comparten una misma salida física, manteniendo sus contribuciones en regiones espectrales diferentes.

En una implementación real, el combinador puede incorporar redes de selección espectral, como un diplexor, y presentar pérdidas o respuestas en frecuencia no ideales.

## 5. Arquitectura combinada del sistema de referencia

El sistema reducido del Proyecto Marco combina entrelazado temporal y en frecuencia.

Sus principales características son:

- Dos bandas de frecuencia.
- Ocho sub-DACs por banda.
- Cada sub-DAC opera a 4,5 GS/s.
- Cada banda alcanza una tasa equivalente de 36 GS/s.
- Una de las bandas utiliza un mezclador con LO de 18 GHz.
- Las contribuciones de ambas bandas se combinan en una única salida analógica.

En términos generales, el recorrido de la señal es:

1. El procesamiento digital genera las señales correspondientes a las distintas bandas.
2. Las muestras de cada banda se distribuyen entre sus ocho sub-DACs.
3. Los sub-DACs generan las contribuciones analógicas de cada banda.
4. Los mezcladores y filtros realizan las operaciones espectrales necesarias.
5. El combinador reúne las contribuciones en la señal analógica de salida.

<!-- Insertar aquí el diagrama del FI-DAC del sistema de referencia -->

Las dos técnicas cumplen funciones diferentes:

| Técnica | Qué distribuye | Objetivo |
|---|---|---|
| Entrelazado temporal | Instantes de conversión | Aumentar la tasa equivalente por banda. |
| Entrelazado en frecuencia | Regiones del espectro | Extender el ancho de banda total generado. |

La tasa agregada de 72 GS/s utilizada en la representación equivalente no implica que exista un único DAC físico trabajando a esa frecuencia.

Tampoco debe confundirse la tasa de muestreo con el ancho de banda útil de la señal. Los límites espectrales efectivos dependen del procesamiento de bandas, los filtros y las especificaciones del sistema.

Los parámetros numéricos y las relaciones con el reloj DSP se desarrollan en [Sistema reducido](Sistema-reducido).

## 6. Relación con el modelo del canal

La arquitectura FI-DAC utiliza múltiples caminos analógicos que pueden presentar respuestas diferentes.

Estas diferencias pueden afectar la reconstrucción de la señal y motivan la necesidad de identificar el comportamiento equivalente del sistema.

Para el desarrollo del Channel Estimator se adoptó un modelo **SISO periódicamente variante en el tiempo (PTV)** con 16 fases o kernels.

Es importante distinguir tres mecanismos:

| Elemento | Función | Naturaleza |
|---|---|---|
| Sub-DACs entrelazados | Convierten muestras en instantes intercalados. | Arquitectura física |
| Multiplexer analógico | Combina simultáneamente las contribuciones de las bandas. | Arquitectura física |
| Selector de fase del modelo PTV | Determina qué respuesta FIR corresponde a cada posición temporal. | Representación matemática |

El selector de fase no es el combinador analógico del FI-DAC.

Los 16 kernels representan respuestas del canal equivalente; no son componentes físicos adicionales ni sirven para aumentar la velocidad de conversión.

La correspondencia precisa entre las señales de las distintas bandas, la referencia digital y las fases del modelo debe considerarse al validar la representación equivalente.

Estos conceptos se desarrollan en [Canal equivalente SISO PTV](Canal-equivalente-SISO-PTV).

## Ver también

- [Sistema reducido](Sistema-reducido)
- [Señales e interfaces](Senales-e-interfaces)
- [Generación de señales](Generacion-de-senales)
- [Canal equivalente SISO PTV](Canal-equivalente-SISO-PTV)
- [Camino analógico](Camino-analogico)
