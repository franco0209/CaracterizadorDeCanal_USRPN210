# Base teórica para sustentar la Práctica 3

Caracterización del canal inalámbrico con dos USRP N210. Los valores numéricos corresponden a los parámetros por defecto de la app.

## 0. La idea en un minuto

Se transmite una **señal conocida**. Como sabemos qué se envió, cualquier diferencia en lo recibido la produce el canal (más el ruido y las imperfecciones del hardware). El canal hace cuatro cosas:

| Efecto | Qué le hace a la señal | Escala | Se arregla con |
|---|---|---|---|
| Distancia | Le quita energía | metros | potencia o ganancia |
| Obstrucción | Le quita más energía (sombra) | tamaño del objeto | potencia o reubicar |
| Fading | La potencia sube y baja por interferencia | ≈ λ/2 (16 cm) | diversidad, codificación |
| Multitrayectoria | Llegan copias retardadas: cambia la forma | ns a µs | ecualización, OFDM, RAKE |

Modelo general: `y(t) = Σₖ aₖ·x(t − τₖ)·e^{j(2πΔf·t + φₖ)} + w(t)`
con `aₖ` amplitud, `τₖ` retardo, `φₖ` fase de cada camino, `Δf` offset de frecuencia y `w` ruido.

**Constantes en toda la serie:** f_c, f_s, ganancias, amplitud y señal. Si cambian, ya no se sabe si la variación viene del canal o del equipo.

## 1. SDR y muestras I/Q

- Un **SDR** hace en software lo que antes hacía hardware dedicado. El N210 baja la señal de f_c a banda base y entrega muestras complejas por Gigabit Ethernet.
- **I/Q**: `r[n] = I[n] + j·Q[n]`. Guarda amplitud `|r|` y fase `∠r`. Potencia: `P = (1/N)·Σ|r[n]|²`.
- El ADC del N210 trabaja a 100 MS/s; la FPGA diezma por un entero D, así que `f_s = 100 MHz / D`.
- **dBFS** es potencia relativa a la escala completa del conversor, **no es dBm**. Sin calibrar, P₀ es relativo, pero el exponente `n` y las atenuaciones (diferencias en dB) sí son válidos.

## 2. Señal de prueba (2.1a)

**Zadoff-Chu:** `x[k] = exp(−jπ·u·k·(k+1)/N)`, con N = 127, u = 5 (coprimo con N).

| Propiedad | Para qué sirve |
|---|---|
| Amplitud constante | Potencia estable, sin picos que saturen |
| Autocorrelación periódica ideal (un impulso) | Sincronizar y ver ecos sin lóbulos falsos |
| Espectro de módulo constante | Al calcular H = Y/X no se amplifica el ruido |

| Parámetro | Valor | Consecuencia |
|---|---|---|
| f_c | 915 MHz | λ = 32.8 cm |
| f_s | 5 MS/s | resolución 1/f_s = 200 ns = 60 m |
| Ráfaga | 127 × 8 = 1016 muestras | 203.2 µs |
| Periodo | 20 ms | ciclo de trabajo 1.02 % |
| Rango de CFO | ±f_s/(2N) | ±19.7 kHz |
| Retardo observable | N/f_s | 25.4 µs |
| Ganancia de procesado | 10·log₁₀(1016) | 30.1 dB (usando la ráfaga entera) |

Se **repite 8 veces** para detectar sin ambigüedad, estimar el CFO y promediar. El **silencio** permite medir el ruido.

## 3. Detección y potencia (2.1b-d)

**1. Detección (Schmidl-Cox).** Compara la señal con ella misma N muestras después:

`P(d) = Σ r[d+k]·r*[d+k+N]`  `M(d) = |P(d)|² / (R₁·R₂)`  con L = (8−1)·127 términos

R₁ y R₂ son las energías de las dos ventanas. `0 ≤ M ≤ 1`: cerca de 1 dentro de una ráfaga, cerca de 0 en ruido. Umbral 0.5. No depende del CFO porque este solo rota P(d), sin cambiar su módulo.

**2. CFO.** Los dos osciladores no son idénticos: `Δf = −∠P(d)·f_s / (2π·N)`. Se corrige multiplicando por `e^{−j2πΔf·n/f_s}`.

**3. Sincronismo fino.** Correlación con la ZC conocida (filtro adaptado); el máximo marca el inicio con precisión de una muestra.

**4. Potencia.** Señal y ruido no están correlacionados, así que sus potencias se suman:

`P_señal = P_total − P_ruido`  `SNR = P_señal / P_ruido`

Se descarta la medida con SNR < 6 dB o con 0.1 % o más de muestras saturadas. Antes se resta el valor medio (fuga del oscilador local, DC).

**Promedios en lineal, no en dB.** La potencia media física es la media aritmética. Ejemplo: −40 y −60 dB dan −43 dB en lineal, pero −50 dB si se promedian los dB.

## 4. Pérdida de propagación (2.2)

**Espacio libre (Friis):** `P_r = P_t·G_t·G_r·(λ/4πd)²`. A 915 MHz y 1 m la pérdida es 31.7 dB, y suma 6 dB cada vez que se duplica d.

**Log-distancia:** `P(d) = P₀ − 10·n·log₁₀(d/d₀) + X_σ`, con d₀ = 1 m.

| n | Entorno típico |
|---|---|
| 1.6–1.8 | Pasillo con línea de vista (efecto guía de onda) |
| 2 | Espacio libre |
| 2.7–3.5 | Interior o urbano con obstáculos |
| 4–6 | Muy obstruido |

**Ajuste por mínimos cuadrados:** con `X = −10·log₁₀(d)` queda la recta `P = P₀ + n·X`. La pendiente es `n` y la ordenada es P₀.

- **σ**: desviación de los residuos, `√(Σr²/(N−2))`. Representa el sombreado.
- **R²**: fracción de la variación que explica el modelo.
- **Incertidumbre:** `SE(n) = σ/√Σ(X−X̄)²`. Disminuye al separar las distancias en escala logarítmica, por eso 1, 2, 4, 8 y 16 m.

## 5. Obstrucciones (2.3)

`Atenuación = P_LOS − P_obstáculo`, a la **misma distancia** y sin mover las antenas.

Mecanismos: **absorción** (agua, cuerpo humano, madera húmeda), **reflexión** (metal) y **difracción** (la onda rodea los bordes).

**Zona de Fresnel:** `r₁ = √(λ·d₁·d₂/(d₁+d₂))`. A 4 m y en el punto medio, r₁ ≈ 57 cm. Un objeto pequeño no bloquea toda la zona y atenúa poco, aunque tape la "vista".

| Material | Atenuación orientativa a ~900 MHz |
|---|---|
| Vidrio | 1–4 dB |
| Madera | 2–6 dB |
| Persona | 3–10 dB |
| Pared | 5–15 dB |
| Metal | 10–30 dB |

Son referencias; el valor real depende del tamaño, grosor y posición. Con ecos, la señal puede llegar rodeando el obstáculo. Diferencias menores a unos 2 dB no son concluyentes.

## 6. Desvanecimiento a pequeña escala (2.4)

Varias ondas se suman con fases distintas: `r = Σ aₖ·e^{j(φₖ + 2π·x·cosθₖ/λ)}`. Al mover el RX unos centímetros cambian las fases y la suma pasa de constructiva a destructiva.

- Paso de **λ/8 = 4.1 cm** (varias muestras por cada oscilación), cubriendo varias λ.
- **Rayleigh** (sin camino dominante): `f(r) = 2r·e^{−r²}`. I y Q son aproximadamente gaussianas (teorema del límite central). Los desvanecimientos profundos son frecuentes: cerca del 10 % del tiempo 10 dB o más bajo la media.
- **Rice** (con camino dominante): `K = potencia directa / potencia dispersa`. K = 0 es Rayleigh; K grande, señal casi estable.
- **Estimación de K por momentos:** `v = var(P)/media(P)² = (1+2K)/(1+K)²`, de donde `K = √(1−v) / (1−√(1−v))`; si v ≥ 1, K = 0. Con pocas posiciones es una estimación gruesa.

**Diferencia con la pérdida de propagación:** esta es una tendencia suave en metros; el fading son variaciones bruscas en centímetros, con la distancia prácticamente igual.

## 7. Multitrayectoria y estimación del canal (2.5)

Canal como filtro: `y[n] = Σ h[k]·x[n−k] + w[n]`.

**Procedimiento:**
1. Tomar la ráfaga sincronizada y sin CFO.
2. Descartar la primera copia (transitorio).
3. Promediar las otras 7 (el ruido baja 10·log₁₀7 = 8.5 dB).
4. `H[k] = Y[k] / X[k]`.
5. `h[n] = IFFT(H)`.

**Por qué vale la división:** como la señal es periódica y los ecos duran menos que un periodo, la convolución se comporta como **circular**, y la DFT la convierte en un producto.

**Perfil de potencia-retardo:** `PDP(τ) = |h(τ)|²`. Cada pico es un camino; `camino extra = c·τ` (1 µs = 300 m).

| Parámetro | Fórmula | Significado |
|---|---|---|
| Retardo medio | τ̄ = Στ·P / ΣP | centro de la energía |
| Dispersión RMS | σ_τ = √(Σ(τ−τ̄)²·P / ΣP) | cuánto se esparcen los ecos |
| Ancho de coherencia | B_c ≈ 1/(5·σ_τ) | banda en la que el canal es casi plano |

- Si el ancho de banda de la señal B es mucho menor que B_c: **canal plano**.
- Si B > B_c: **selectivo en frecuencia**, con nulos en |H(f)| e interferencia entre símbolos (ISI).
- Dos caminos separados menos de 1/f_s (200 ns) **no se distinguen**. En interiores los ecos suelen ser de decenas de ns, así que a 5 MS/s pueden verse como un solo pico. Con f_s = 25 MS/s la resolución es 40 ns (12 m).
- La curva se interpola con ventana de Hann para reducir lóbulos laterales. Esto **no mejora la resolución real**.

## 8. Análisis (2.6)

- **Distancia y obstrucciones:** reducen la SNR sin deformar apreciablemente la señal. Subir potencia o ganancia compensa.
- **Fading:** subir potencia solo añade margen y exige decenas de dB. Es mejor la **diversidad** (antenas, frecuencia, tiempo), codificación y entrelazado.
- **Multitrayectoria selectiva:** subir potencia amplifica igual la señal y sus ecos, y la ISI no mejora. Hace falta **ecualización**, **OFDM** (subportadoras angostas con prefijo cíclico) o **RAKE**.
- **Ganancia RX no es lo mismo que potencia TX:** la ganancia del receptor amplifica señal y ruido que entran por la antena; ayuda solo mientras domine el ruido de las etapas posteriores.

## 9. Preguntas probables

**¿Por qué Zadoff-Chu y no un tono o una señal aleatoria?** Un tono no permite separar retardos. Una secuencia aleatoria no tiene autocorrelación ideal ni espectro exactamente plano.

**¿Cómo detectan la señal sin sincronizar los equipos?** Con Schmidl-Cox, que solo aprovecha la repetición; después se ajusta con la correlación.

**¿Qué pasa si no se corrige el CFO?** La fase gira durante la correlación, el pico baja y el canal estimado se distorsiona.

**¿Miden el retardo absoluto?** No. TX y RX no comparten reloj; solo se miden retardos relativos al camino principal.

**¿Por qué restar el ruido?** Con baja SNR la potencia total sobrestima la señal y aplana la curva, dando un `n` menor al real.

**¿Por qué σ no es cero?** Por sombreado, multitrayectoria, orientación de antenas y errores al medir la distancia.

**¿Qué limita sus resultados?** Pocas posiciones, resolución de 200 ns, potencia sin calibrar, personas moviéndose, interferencia en la banda y reflexiones del suelo.

**¿Por qué mantener las ganancias fijas?** Cada dB de cambio aparecería como un dB de pérdida o ganancia del canal.

**¿Qué hace la guía cuando pregunta si pusiste el obstáculo?** Compara la medida con un rango esperado (`logica/guia.py`). Es una ayuda para detectar errores de montaje, no una prueba física; una medida confirmada queda marcada.

## 10. Antes de sustentar

- Distinguir claramente **datos simulados** de **datos medidos**. El simulador usa un modelo conocido: sirve para probar el software, no como resultado experimental.
- Sustituir los valores de ejemplo por los **medidos**: n, σ, R², atenuaciones, K, σ_τ y B_c.
- Si cambian algún parámetro (por ejemplo f_s), recalcular la tabla de la sección 2.

| Código | Contenido |
|---|---|
| `logica/senal_prueba.py` | Zadoff-Chu y ráfaga |
| `logica/deteccion.py` | Schmidl-Cox, CFO, sincronismo |
| `logica/potencia.py` | potencia, ruido, SNR |
| `logica/propagacion.py` | modelo log-distancia |
| `logica/obstrucciones.py` | atenuación frente a LOS |
| `logica/desvanecimiento.py` | Rayleigh, Rice, K |
| `logica/canal.py` | respuesta del canal y dispersión |
| `radio.py` | control del USRP |
