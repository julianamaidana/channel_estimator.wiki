
El FI-DAC utiliza múltiples caminos analógicos que pueden presentar diferencias de ganancia, fase, retardo y respuesta en frecuencia.

Estas no idealidades modifican la señal reconstruida y pueden variar entre dispositivos o con las condiciones de operación, como tensión y temperatura.

Para estudiar su efecto conjunto se utiliza un **modelo de canal equivalente**, que representa matemáticamente la relación entre una señal de entrada y una señal de salida, sin necesidad de describir individualmente todos los componentes físicos.

El modelo debe permitir reproducir las características del comportamiento analógico que resultan relevantes para la estimación y posterior compensación.

En nuestro sistema se adopta una representación **SISO periódicamente variante en el tiempo (PTV)**, cuya respuesta depende de la fase del entrelazado.

El objetivo del Channel Estimator es identificar esas respuestas a partir de una referencia digital conocida y observaciones del camino analógico.

El funcionamiento físico de los distintos caminos y el origen de sus no idealidades se introducen en [Arquitectura FI-DAC](Arquitectura-FI-DAC).


## 2. Representación SISO

Para el desarrollo del Channel Estimator se adopta una representación **SISO (Single Input, Single Output)**.

Esto significa que el modelo relaciona una secuencia de entrada con una secuencia de salida:

```text
                  Canal equivalente
    x[n] ──────────── H ────────────► r[n]
```

donde:

- `x[n]`: referencia digital correspondiente a la salida del ecualizador.
- `r[n]`: representación discreta equivalente de la salida del canal.
- `H`: operador que describe el comportamiento del canal.

Aunque el FI-DAC contenga múltiples caminos físicos, el modelo busca representar su comportamiento mediante una relación equivalente entre una entrada y una salida.

**SISO no significa que exista un único DAC o un único camino analógico.** Describe la cantidad de señales consideradas en el modelo matemático.

La correspondencia entre esta representación secuencial y las señales de las distintas bandas debe conservarse al construir el modelo del sistema.

## 3. Respuesta al impulso y memoria del canal

### ¿Por qué no alcanza con representar una ganancia?

Si el canal solamente modificara la amplitud de la señal, podríamos representarlo mediante:

```math
r[n]=g\,x[n]
```

donde `g` es una ganancia constante.

Sin embargo, los componentes analógicos también presentan respuestas dependientes de la frecuencia y efectos de memoria.

Esto significa que una muestra de salida puede depender no solamente de la entrada actual, sino también de muestras anteriores.

Para un sistema lineal e invariante en el tiempo (LTI), podemos expresar:

```math
r[n]=\sum_{\ell=0}^{L-1}h[\ell]\,x[n-\ell]
```

donde:

- `h[ℓ]`: coeficientes que representan la respuesta al impulso del canal.
- `L`: longitud del filtro.
- `x[n-ℓ]`: muestra de entrada correspondiente al retardo `ℓ`.

Esta operación corresponde a la convolución con una respuesta al impulso de duración finita, es decir, un modelo **FIR (Finite Impulse Response)**.

### ¿Qué representa la respuesta al impulso?

La respuesta al impulso describe cómo responde un sistema ante una entrada impulsiva.

En un sistema LTI, conocer esta respuesta permite calcular la salida frente a cualquier secuencia de entrada mediante convolución.

Cada coeficiente indica cuánto contribuye una muestra anterior de la entrada a la salida actual.

Por ejemplo:

```math
r[n]=0.8x[n]+0.15x[n-1]+0.05x[n-2]
```

En este caso, la salida depende de tres muestras de entrada.

Una respuesta FIR permite representar, dentro de la precisión y longitud elegidas, efectos lineales como ganancia, filtrado y retardo.

La longitud `L` determina cuánta memoria puede representar el modelo. Su valor todavía debe seleccionarse y justificarse mediante simulaciones.

## 4. ¿Por qué el canal es periódicamente variante en el tiempo?

En un sistema LTI, la respuesta al impulso es siempre la misma, independientemente del instante considerado.

Sin embargo, nuestro FI-DAC utiliza sub-DACs y caminos analógicos que no necesariamente presentan respuestas idénticas.

Como estos caminos intervienen siguiendo un patrón de entrelazado, el comportamiento equivalente puede depender de la posición temporal de la muestra.

Esto motiva utilizar un modelo **periódicamente variante en el tiempo (PTV, Periodically Time-Varying)**.

La idea fundamental es:

- En un sistema LTI se utiliza siempre la misma respuesta al impulso.
- En un sistema PTV la respuesta depende de la posición dentro de un período.
- Al completarse el período, vuelve a utilizarse la misma secuencia de respuestas.

Es importante distinguir la variación periódica introducida por el entrelazado de las variaciones lentas debidas a las condiciones de operación.

La primera describe la estructura PTV del modelo. Las segundas pueden provocar que las respuestas del canal evolucionen con el tiempo, lo que motiva su estimación adaptativa.

## 5. Modelo equivalente de 16 fases

Para el sistema reducido se adoptó un modelo SISO PTV con **16 fases o kernels**, asociadas a la periodicidad equivalente de la arquitectura entrelazada.

Cada fase tiene una respuesta FIR formada por `L` coeficientes:

```math
\mathbf{h}_p=
\begin{bmatrix}
h_p[0] & h_p[1] & \cdots & h_p[L-1]
\end{bmatrix}^{T}
```

La salida del canal equivalente se representa mediante:

```math
r[n]=\sum_{\ell=0}^{L-1}h_p[\ell]\,x[n-\ell]
```

con:

```math
p=n\bmod16
```

Esta última relación supone que el origen de la secuencia se encuentra alineado con la fase 0. Si existe un desplazamiento inicial, debe considerarse en la selección de fase.

### ¿Qué significa la fase?

En este contexto, **fase no se refiere al ángulo de fase de una señal sinusoidal**.

La fase `p` identifica la posición dentro del período del modelo equivalente.

Por ejemplo:

| Índice `n` | Fase `p` | Kernel utilizado |
|---|---|---|
| 0 | 0 | `h₀` |
| 1 | 1 | `h₁` |
| 2 | 2 | `h₂` |
| ... | ... | ... |
| 15 | 15 | `h₁₅` |
| 16 | 0 | `h₀` |
| 17 | 1 | `h₁` |

El patrón se repite cada 16 posiciones de la secuencia equivalente.

Cada kernel contiene una respuesta completa, no solamente un coeficiente de ganancia.

Por lo tanto, el modelo tiene **16 conjuntos de `L` coeficientes**, es decir, `16 × L` coeficientes en total.

### ¿Qué ocurre si todos los kernels son iguales?

Si:

```math
h_0[\ell]=h_1[\ell]=\cdots=h_{15}[\ell]
```

para todos los coeficientes `ℓ`, la salida deja de depender de la fase.

En ese caso, el modelo se reduce a un sistema LTI.

Las diferencias entre kernels son las que permiten representar la dependencia periódica de la respuesta con la posición temporal.

## 6. Interpretación de la arquitectura de 16 FIR

Una manera de representar el canal equivalente consiste en utilizar un banco de 16 filtros FIR y un selector de fase.

```text
                       ┌── FIR 0  ──┐
                       ├── FIR 1  ──┤
                       ├── FIR 2  ──┤
                       │     ...    │
x[n] ──────────────────┤            ├── Selector ──► r[n]
                       │     ...    │      ▲
                       └── FIR 15 ──┘      │
                                         p[n]
```

Cada filtro representa la respuesta correspondiente a una fase.

En cada posición temporal se utiliza la salida asociada a la fase seleccionada.

**Este diagrama es una representación funcional del modelo, no una descripción de la implementación física del FI-DAC.**

En particular:

- El combinador analógico del FI-DAC reúne las contribuciones de las bandas.
- El selector del modelo identifica qué respuesta FIR corresponde a cada posición temporal.
- Los 16 FIR no implican necesariamente 16 filtros físicos independientes.
- La salida equivalente contiene una muestra por posición de su grilla temporal, no 16 muestras simultáneas.

El mismo comportamiento puede calcularse mediante un único motor FIR que seleccione los coeficientes correspondientes a cada fase.

Esta distinción será importante al estudiar la arquitectura de hardware del estimador.

El selector de fase del modelo PTV no debe confundirse con el *multiplexer* del FI-DAC.

El combinador analógico reúne simultáneamente las contribuciones de las bandas de frecuencia. En cambio, el selector del modelo identifica qué respuesta FIR corresponde a cada posición temporal de la secuencia equivalente.

Los 16 FIR representan respuestas posibles del canal, no componentes físicos adicionales. Por lo tanto, el modelo no requiere necesariamente implementar 16 filtros independientes.

El funcionamiento de los caminos físicos se explica en [Arquitectura FI-DAC](Arquitectura-FI-DAC).

## 7. Alcance y limitaciones del modelo

El modelo FIR PTV busca representar la **respuesta lineal equivalente** del sistema.

Puede capturar diferencias de ganancia, retardo y respuesta en frecuencia siempre que sus efectos puedan aproximarse adecuadamente mediante las respuestas FIR seleccionadas.

Sin embargo, no representa automáticamente todos los fenómenos físicos.

Por ejemplo:

- La saturación y otras distorsiones no lineales requieren modelos adicionales.
- Los offsets constantes necesitan un término específico si se desea representarlos explícitamente.
- Los errores de temporización y jitter pueden requerir un tratamiento adicional.
- Los efectos de los mezcladores y de la combinación de bandas deben evaluarse para verificar que la representación SISO PTV sea suficientemente precisa.

Por lo tanto, la adecuación del modelo debe comprobarse mediante simulaciones y comparación con el comportamiento del sistema de referencia.

## 8. Relación con el Channel Estimator

Hasta aquí, los kernels `h_p` representan las respuestas del canal que queremos identificar.

El **Channel Estimator** no conoce de antemano esos coeficientes. Su objetivo es obtener estimaciones:

```math
\hat{\mathbf{h}}_p
```

utilizando una referencia digital conocida y las observaciones provenientes del Cal ADC.

El estimador debe determinar qué muestras de referencia corresponden a cada observación y qué fase del canal debe actualizarse.

Esto requiere considerar la tasa de observación del Cal ADC, los retardos y la sincronización entre las señales.

Es importante distinguir las funciones:

- **Canal equivalente:** representa cómo el sistema modifica la señal.
- **Channel Estimator:** identifica las respuestas del canal.
- **Adaptation Engine / Ecualizador:** utilizan la información estimada para asistir la compensación de las no idealidades.

Por lo tanto, **estimar el canal no es lo mismo que calcular o aplicar directamente su inversa**.

La arquitectura del lazo de estimación se desarrolla en [Lazo de estimación](Lazo-de-estimacion).

## 9. Validación inicial del modelo

