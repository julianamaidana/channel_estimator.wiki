

El Channel Estimator (CE) busca identificar el comportamiento del canal analógico a partir de dos señales:

- **Referencia digital:** señal conocida que se envía hacia el FI-DAC.
- **Observación:** señal obtenida mediante el camino de realimentación y digitalizada por el Cal ADC.

El estimador utiliza un modelo matemático del canal para predecir qué señal debería observarse. Luego compara esa predicción con la observación real y utiliza la diferencia para corregir los coeficientes estimados.

Este procedimiento se realiza de manera adaptativa, permitiendo actualizar la estimación cuando cambia el comportamiento del canal.

Es importante distinguir que el **CE estima el canal, pero no realiza directamente su compensación**. La información estimada se entrega al mecanismo encargado de asistir la actualización del ecualizador.

## 2. Funcionamiento general del lazo

El lazo de estimación involucra dos recorridos que parten de la misma referencia digital.

**Camino de observación:**

La señal digital atraviesa el FI-DAC y los componentes analógicos correspondientes. Una parte de la señal resultante se obtiene mediante el camino de realimentación y se digitaliza con el Cal ADC.

**Camino de predicción:**

El CE utiliza la referencia digital y los coeficientes estimados del canal para calcular una salida esperada.

Ambos caminos deben referirse a los mismos instantes de observación para que sus resultados puedan compararse.

```text
                       ┌──────────────────────────┐
                       │ FI-DAC + camino analógico│
                       └────────────┬─────────────┘
                                    │
                                    ▼
                             Realimentación
                                    │
                                    ▼
                                Cal ADC
                                    │
                                    ▼
                              y_cal[m]
                                    │
                                    ▼
x[n] ───────────────────────► Alineación temporal
  │                                 │
  │                                 │
  ▼                                 ▼
Modelo del canal            Observación alineada
con kernels estimados                 │
  │                                   │
  ▼                                   │
Predicción ŷ[m]                       │
  │                                   │
  └───────────────┬───────────────────┘
                  ▼
              Error e[m]
                  │
                  ▼
          Actualización del CE
                  │
                  ▼
          Kernels estimados
```

El diagrama representa las relaciones funcionales del lazo. La distribución de estas operaciones entre bloques y memorias dependerá de la arquitectura digital seleccionada.

## 3. Alineación temporal y selección de fase

La referencia digital y las observaciones del Cal ADC no necesariamente tienen la misma tasa de muestreo.

Por lo tanto, no podemos comparar directamente una muestra de referencia con una observación utilizando sus índices.

Para cada observación necesitamos determinar:

1. El instante al que corresponde la muestra del Cal ADC.
2. Las muestras de referencia asociadas a ese instante.
3. La fase del canal que corresponde utilizar.

Definimos:

- $m$: índice de observación del Cal ADC.
- $n_m$: índice de referencia asociado a la observación, una vez establecida la alineación.
- $p_m$: fase del canal correspondiente.

Para observaciones alineadas con la grilla discreta del modelo, y tomando la fase 0 como origen:

```math
p_m=n_m\bmod16
```

De esta manera, cada observación puede asociarse con uno de los 16 kernels.

El **correlador** contribuye a establecer la alineación temporal entre la referencia y la observación. Su funcionamiento se desarrolla en [Correlador](Correlador).

Si los instantes de adquisición del Cal ADC no coinciden con la grilla equivalente, debe incorporarse esa diferencia temporal al modelo de observación.

## 4. Predicción de la salida

El CE mantiene una estimación de los coeficientes correspondientes a cada fase del canal.

Para una fase $p$, el kernel estimado es:

```math
\hat{\mathbf{h}}_p =
\begin{bmatrix}
\hat h_p[0] & \hat h_p[1] & \cdots & \hat h_p[L-1]
\end{bmatrix}^{T}
```

A partir de las muestras de referencia alineadas, el estimador calcula una predicción de la salida del canal.

Para una observación que coincide con la grilla discreta y bajo un modelo de observación ideal:

```math
\hat y[m]=\sum_{\ell=0}^{L-1}
\hat h_{p_m}[\ell]\,x[n_m-\ell]
```

donde:

- $\hat y[m]$: salida predicha para la observación $m$.
- $\hat h_{p_m}[\ell]$: coeficientes estimados del kernel seleccionado.
- $x[n_m-\ell]$: muestras de referencia alineadas.
- $L$: cantidad de coeficientes por kernel.

Las $L$ muestras representan el historial necesario para calcular una salida de un modelo FIR con memoria.

En el sistema real, la observación también puede depender del comportamiento del Cal ADC y del camino de realimentación. Estos efectos deben considerarse para que la predicción y la observación sean comparables.

## 5. Cálculo del error y adaptación

Una vez calculada la predicción, se obtiene el error:

```math
e[m]=y_{\mathrm{cal}}[m]-\hat y[m]
```

Este error representa la diferencia entre lo que se observó y lo que el modelo estimado predice para ese instante.

Si la estimación es adecuada y el modelo representa correctamente el sistema, se espera que el error disminuya, aunque pueden permanecer componentes debidas al ruido, la cuantización y otras no idealidades.

### Actualización mediante LMS

El algoritmo **Least Mean Squares (LMS)** permite ajustar los coeficientes utilizando el error y las muestras de referencia.

Definimos el vector de entrada alineado:

```math
\mathbf{x}_m=
\begin{bmatrix}
x[n_m] & x[n_m-1] & \cdots & x[n_m-L+1]
\end{bmatrix}^{T}
```

Para el caso de señales y coeficientes reales, la actualización LMS puede escribirse como:

```math
\hat{\mathbf{h}}_{p_m}^{\,\mathrm{nuevo}}
=
\hat{\mathbf{h}}_{p_m}^{\,\mathrm{actual}}
+
\mu\,e[m]\,\mathbf{x}_m
```

donde $\mu$ es el tamaño de paso del algoritmo.

En este modelo, **cada observación permite actualizar el kernel asociado a su fase**. Los demás kernels conservan sus coeficientes durante esa actualización.

Como el Cal ADC entrega observaciones a una tasa menor que la tasa equivalente de la señal, los kernels no necesariamente se actualizan en cada posición temporal del canal.

La secuencia de observaciones y su asociación con las fases serán importantes para determinar la velocidad de convergencia y la capacidad de seguimiento del estimador.

El análisis detallado del algoritmo LMS, sus parámetros y su implementación se desarrolla en [Channel Estimator](Channel-Estimator).

## 6. Relación entre estimación y ecualización

Aunque están relacionados, la estimación del canal y la ecualización cumplen funciones diferentes.

### Adaptación del Channel Estimator

El CE busca que su modelo reproduzca correctamente la respuesta observada del canal.

Para ello, utiliza el error entre la observación del Cal ADC y la salida predicha por sus kernels estimados.

El resultado son las estimaciones de las respuestas del canal:

```math
\hat{\mathbf h}_0,\hat{\mathbf h}_1,\ldots,\hat{\mathbf h}_{15}
```

### Adaptación del ecualizador

El ecualizador busca modificar la señal digital para compensar los efectos no deseados del canal analógico.

El **Adaptation Engine** utiliza la información proporcionada por el CE para asistir la actualización de los coeficientes del ecualizador.

Por lo tanto, debemos distinguir dos procesos:

| Proceso | Objetivo | Información utilizada |
|---|---|---|
| Adaptación del CE | Identificar las respuestas del canal. | Referencia digital, observaciones y error de predicción. |
| Adaptación del EQ | Compensar los efectos del canal. | Información estimada del canal y estrategia de ecualización. |

La estimación no implica necesariamente calcular una inversa exacta del canal. La estrategia de compensación debe considerar las características de sus respuestas y las restricciones del ecualizador.

## 7. Aspectos a considerar en el diseño

El funcionamiento del lazo plantea varios aspectos que deberán estudiarse durante el desarrollo:

- **Sincronización:** establecer la correspondencia entre referencia y observación.
- **Selección de fase:** identificar el kernel asociado a cada observación.
- **Memoria de referencia:** conservar las muestras necesarias para calcular las predicciones.
- **Convergencia:** analizar cuánto tarda la estimación en aproximarse a la respuesta del canal.
- **Seguimiento:** evaluar la capacidad de actualizar los coeficientes ante variaciones de las condiciones de operación.
- **No idealidades del Cal ADC:** determinar cómo afectan el ruido, la cuantización, el jitter y otras alteraciones a la estimación.

Estos aspectos permitirán definir y evaluar la arquitectura digital del estimador.

## Ver también

- [Señales e interfaces](Senales-e-interfaces)
- [Canal equivalente SISO PTV](Canal-equivalente-SISO-PTV)
- [Arquitectura del CE](Arquitectura-del-CE)
- [Calibration ADC](Cal-ADC)
- [Channel Estimator](Channel-Estimator)
- [Correlador](Correlador)
