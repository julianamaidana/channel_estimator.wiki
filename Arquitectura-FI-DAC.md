
# Arquitectura FI-DAC

Un **Frequency-Interleaved Digital-to-Analog Converter (FI-DAC)** es una arquitectura que permite generar señales analógicas de gran ancho de banda mediante varios caminos de conversión que procesan diferentes porciones del espectro.

Su principal motivación es superar las limitaciones de un único DAC, tanto en su **tasa de conversión** como en el **ancho de banda analógico** que puede reproducir con suficiente precisión.

Para abordar estas limitaciones se utilizan dos técnicas complementarias:

- **Entrelazado en frecuencia (Frequency Interleaving):** distribuye el espectro entre varios caminos de conversión.
- **Entrelazado temporal (Time Interleaving):** distribuye los instantes de conversión entre varios sub-DACs.

Ambas técnicas permiten aumentar las prestaciones equivalentes del sistema sin exigir que cada conversor individual trabaje a la tasa y con el ancho de banda totales.

## 2. Entrelazado en frecuencia (Frequency Interleaving)

El entrelazado en frecuencia consiste en dividir el contenido espectral de una señal en diferentes bandas, procesarlas mediante caminos independientes y combinarlas posteriormente en el dominio analógico.

### Separación de bandas

El procesamiento digital se encarga de generar las señales correspondientes a las distintas bandas del espectro.

Esta operación puede involucrar filtros digitales, cambios de tasa y traslaciones espectrales, según la arquitectura.

La idea es que cada DAC trabaje con una porción del espectro, en lugar de tener que generar toda la señal de banda ancha.

### Traslación en frecuencia mediante mezcladores

Una vez convertida a una señal analógica, una banda puede trasladarse a una región de frecuencias más alta mediante un **mezclador (mixer)** y un oscilador local (LO).

Por ejemplo, si tenemos una componente de 7 GHz y utilizamos un LO de 18 GHz, la mezcla genera componentes en:

$$
f_{\mathrm{LO}}+f=25\ \text{GHz}
$$

$$
f_{\mathrm{LO}}-f=11\ \text{GHz}
$$

Por lo tanto, el mezclador no genera únicamente la frecuencia deseada: también puede producir una componente imagen. La arquitectura debe incorporar la selección espectral necesaria para conservar la banda correspondiente.

De esta manera, un DAC puede generar una señal de menor frecuencia que posteriormente se traslada a su ubicación dentro del espectro total.

### Combinación de bandas

Una vez generadas y ubicadas espectralmente, las bandas se combinan para producir una única señal analógica de salida.

En el diagrama del Proyecto Marco aparece un bloque denominado **Multiplexer**, cuya función es reunir las contribuciones analógicas de las diferentes bandas.

Es importante distinguirlo de un multiplexor digital convencional:

- Un multiplexor digital selecciona una entre varias entradas.
- El combinador de bandas reúne simultáneamente las contribuciones de los distintos caminos.

Para un combinador ideal de dos bandas:

$$
r(t)=r_0(t)+r_1(t)
$$

Esto significa que las componentes de ambas bandas están presentes simultáneamente en la señal de salida, aunque ocupen regiones espectrales diferentes.

La salida es una señal continua que contiene la información reconstruida por todos los caminos.

---

## 3. Entrelazado temporal (Time Interleaving)

El entrelazado temporal permite alcanzar una mayor tasa de conversión utilizando varios DACs de menor velocidad, denominados **sub-DACs**.

En lugar de que un único conversor procese todas las muestras, estas se distribuyen entre varios sub-DACs que realizan conversiones en instantes intercalados.

### Ejemplo con ocho sub-DACs

Si cada sub-DAC trabaja a 4,5 GS/s y tenemos ocho conversores intercalados, obtenemos una tasa equivalente de:

$$
F_s=8\times4.5=36\ \text{GS/s}
$$

La distribución de muestras puede representarse de la siguiente manera:

| Sub-DAC | Posiciones de muestra |
|---|---|
| 0 | 0, 8, 16, 24, ... |
| 1 | 1, 9, 17, 25, ... |
| 2 | 2, 10, 18, 26, ... |
| ... | ... |
| 7 | 7, 15, 23, 31, ... |

Cada sub-DAC procesa una de cada ocho muestras de la secuencia de su banda.

**Esto no significa que solamente un sub-DAC esté físicamente activo en cada instante.** Las conversiones están intercaladas temporalmente, pero las salidas analógicas pueden mantenerse activas y superponerse, dependiendo de la implementación del conversor.

La combinación de estas contribuciones permite reconstruir una señal con mayor tasa equivalente.

### ¿Qué ocurre si los sub-DACs no son idénticos?

Idealmente, todos los sub-DACs deberían presentar el mismo comportamiento, salvo por sus instantes de conversión.

Sin embargo, pueden existir diferencias de ganancia, retardo y respuesta en frecuencia entre ellos.

Como cada sub-DAC procesa determinadas posiciones temporales, estas diferencias introducen errores que pueden repetirse periódicamente en la señal reconstruida.

Esta es una de las razones por las que el entrelazado temporal resulta importante para el modelado del canal equivalente.

---

## 4. Arquitectura combinada del FI-DAC

El sistema reducido del Proyecto Marco utiliza ambos tipos de entrelazado:

- **Dos bandas** procesadas mediante caminos de conversión diferentes.
- **Ocho sub-DACs por banda**, cada uno a 4,5 GS/s.
- **36 GS/s por banda**, obtenidos mediante entrelazado temporal.
- **72 GS/s de tasa equivalente agregada**, correspondientes a las dos bandas.
- Un **mezclador con LO de 18 GHz** en el camino de la banda que requiere traslación espectral.

En términos generales, la arquitectura realiza las siguientes operaciones:

1. El procesamiento digital genera las señales correspondientes a cada banda.
2. Cada banda distribuye sus muestras entre los sub-DACs intercalados temporalmente.
3. Las salidas de los sub-DACs conforman la señal analógica de cada banda.
4. Los mezcladores y filtros ubican las contribuciones en las regiones espectrales correspondientes.
5. Las bandas se combinan para generar la señal analógica de salida del FI-DAC.

El entrelazado temporal permite aumentar la tasa de conversión de cada banda, mientras que el entrelazado en frecuencia permite extender el espectro total generado.

Los parámetros del sistema y su relación con el reloj digital se desarrollan en [Sistema reducido](Sistema-reducido).

---

## 5. Relación con el canal equivalente

La utilización de múltiples caminos analógicos introduce diferencias entre sus respuestas que afectan la reconstrucción de la señal.

En el sistema reducido, el patrón de entrelazado utilizado para modelar el canal tiene **16 fases**, asociadas a la periodicidad de los sub-DACs en la grilla equivalente de 72 GS/s.

Esto no significa que los 16 sub-DACs trabajen uno después del otro como una única cadena de conversión. Físicamente existen dos bandas con ocho sub-DACs cada una.

Las 16 fases corresponden a la periodicidad del **modelo equivalente**, que representa el comportamiento combinado del sistema.

Para estudiar estas diferencias se utiliza un modelo SISO periódicamente variante en el tiempo (PTV), con una respuesta FIR asociada a cada fase.

El selector de fase que aparece en ese modelo es una representación matemática de la periodicidad, y no debe confundirse con el combinador analógico de bandas.

La justificación y formulación matemática del modelo se desarrollan en [Canal equivalente SISO PTV](Canal-equivalente-SISO-PTV).

## Ver también

- [Sistema reducido](Sistema-reducido)
- [Señales y parámetros](Senales-y-parametros)
- [Canal equivalente SISO PTV](Canal-equivalente-SISO-PTV)
- [Camino analógico](Camino-analogico)
