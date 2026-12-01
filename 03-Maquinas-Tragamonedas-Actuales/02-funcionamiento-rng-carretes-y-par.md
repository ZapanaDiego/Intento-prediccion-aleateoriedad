# Funcionamiento Matemático del RNG, Carretes Virtuales (Telnaes) y Hojas PAR

Para simular una máquina tragamonedas real desde cero, debemos comprender la cadena exacta de transformaciones matemáticas que ocurren en el microsegundo en que el jugador presiona el botón **«Spin»**:

$$\text{Bucle RNG Continuo} \xrightarrow{\text{Disparo (Spin)}} \text{Entero Crudo } R_i \xrightarrow{\text{Escalado Sin Sesgo}} \text{Índice Virtual } P_i \xrightarrow{\text{Tabla de Mapeo}} \text{Símbolos en Pantalla} \xrightarrow{\text{Tabla de Pagos}} \text{Premio}$$

---

## 1. El Bucle Continuo en Segundo Plano (*Background Cycling*)

Una máquina tragamonedas **no genera números aleatorios solo cuando alguien juega**.
1. **Generación ininterrumpida:** Desde el instante en que la máquina se enciende, un hilo o interrupción de alta prioridad ejecuta la función `NextRandom()` cientos o miles de veces por segundo (típicamente entre $100\text{ Hz}$ y $10,000\text{ Hz}$), descartando los números generados mientras la máquina está en reposo.
2. **¿Por qué existe el *Background Cycling*?**
   - Si el RNG solo avanzara un paso cada vez que el jugador presiona *Spin*, dos máquinas encendidas con la misma semilla producirían exactamente la misma secuencia de giros, y el resultado del giro $k+1$ estaría determinado antes de que el jugador decidiera cuándo tocar el botón.
   - Al avanzar continuamente a alta velocidad, el instante exacto (con resolución de microsegundos) en que el dedo del jugador cierra el circuito del botón **Spin** actúa como un selector temporal sobre el flujo continuo del RNG.
3. **Cómo se corrigió el fallo que explotó Alex:**
   - En las máquinas antiguas (como Aristocrat Mark VI), el *background cycling* avanzaba a un ritmo puramente determinista y predecible.
   - En las máquinas actuales, además de usar un **CSPRNG** (cuyo estado es criptográficamente indescifrable a partir de las salidas), el bucle de fondo varía su paso o **inyecta continuamente entropía física asíncrona** (jitter del reloj de la CPU, temperatura del silicio, microvariaciones de voltaje y tiempos en nanosegundos de los paquetes de red de la SMIB). Así, ni siquiera conociendo el estado en el minuto $t=0$ es posible calcular en qué punto del ciclo estará la máquina en el minuto $t=5$.

---

## 2. El Escalado sin Sesgo (*Unbiased Scaling* / *Rejection Sampling*)

El RNG entrega un entero crudo $R$ uniformemente distribuido en un rango binario grande, por ejemplo $R \in [0, 2^{32}-1]$ (donde $M = 2^{32} = 4,294,967,296$).
Supongamos que el carrete virtual $i$ tiene $L_i$ paradas posibles (por ejemplo, $L_i = 100$ paradas, numeradas de $0$ a $99$).

### 2.1. El Error del Módulo Directo (*Modulo Bias*)
Si un programador novato escribe simplemente:
$$P_i = R \pmod{100}$$
introduce un **sesgo estadístico (Modulo Bias)** prohibido por el estándar **GLI-11**. ¿Por qué?
- Como $2^{32} = 4,294,967,296$ no es divisible exactamente entre $100$:
  $$4,294,967,296 = 42,949,672 \times 100 + 96$$
- Esto significa que las paradas $0$ a $95$ tienen $42,949,673$ valores de $R$ que mapean a ellas, mientras que las paradas $96, 97, 98, 99$ tienen solo $42,949,672$ valores.Si $L_i$ es grande, este sesgo altera el RTP de la máquina y puede ser detectado en pruebas de Chi-cuadrado.

### 2.2. El Algoritmo Correcto: Muestreo por Rechazo (*Rejection Sampling*)
Los estándares **GLI-11** y **Macau DICJ** exigen un algoritmo de escalado 100% libre de sesgo:
1. Se calcula el mayor múltiplo exacto de $L_i$ menor o igual a $2^{32}$:
   $$\text{Limit} = \left\lfloor \frac{2^{32}}{L_i} \right\rfloor \times L_i = 2^{32} - (2^{32} \bmod L_i)$$
2. Se extrae un número crudo $R \in [0, 2^{32}-1]$ del RNG.
3. **Si $R \ge \text{Limit}$**, **se descarta $R$** y se pide inmediatamente otro número al RNG.
4. **Si $R < \text{Limit}$**, se acepta y se calcula la parada perfectamente uniforme:
   $$P_i = R \pmod{L_i} \quad \text{o} \quad P_i = \left\lfloor \frac{R \cdot L_i}{\text{Limit}} \right\rfloor$$

---

## 3. El Mapeo de Carretes Virtuales (La Patente de Inge Telnaes, 1984)

### 3.1. El Problema de las Tragamonedas Mecánicas Clásicas
En una tragamonedas mecánica tradicional de 3 carretes (como las de mediados del siglo XX), cada rueda física de metal solo tenía espacio para unos **$22$ símbolos físicos** ($11$ símbolos y $11$ espacios en blanco).
- El número total de combinaciones posibles era apenas:
  $$22 \times 22 \times 22 = 10,648 \text{ combinaciones}$$
- Si había un símbolo de *Jackpot* en cada carrete, la probabilidad de sacar los tres alineados era obligatoriamente $\frac{1}{10,648}$, por lo que la máquina jamás podía ofrecer un premio mayor superior a unas pocos miles de monedas sin quebrar al casino.

### 3.2. La Solución de Inge Telnaes (Patente de EE. UU. `US4448419A`, 1984)
El ingeniero y matemático noruego-estadounidense **Inge Telnaes** revolucionó la industria (patente adquirida por **IGT**) al **desacoplar el carrete físico o visual que ve el jugador de la tira matemática interna (*Virtual Reel Strip*)**:

- **El Carrete Físico / Visual:** Sigue mostrando, por ejemplo, $22$ posiciones visibles al jugador.
- **El Carrete Virtual en Memoria:** Es un arreglo en software de, por ejemplo, **$256$ paradas virtuales** ($0$ a $255$).
- **La Tabla de Mapeo Ponderada (*Weighting Table*):** Cada una de las $22$ posiciones físicas tiene asignadas un número distinto de paradas virtuales:
  - La posición física donde está el símbolo de **Jackpot (`777`)** tiene asignada **solo 1 parada virtual** (de las 256).
  - La posición física inmediatamente arriba y abajo del Jackpot (espacios en blanco) puede tener asignadas **15 o 20 paradas virtuales**.
  - Los símbolos de pago bajo (cerezas, limones) tienen asignadas **10 o 12 paradas virtuales** cada uno.
- **Explosión combinatoria:** Con 3 carretes virtuales de 256 paradas cada uno, el número de combinaciones pasa de $10,648$ a:
  $$256 \times 256 \times 256 = 16,777,216 \text{ combinaciones}$$
  (y en un video-slot de 5 carretes con 100 paradas por carrete, alcanza $100^5 = 10,000,000,000$ — diez mil millones de combinaciones), permitiendo premios multimillonarios manteniendo exactamente la misma apariencia visual.

> **Regla Regulatoria Estricta sobre el "Casi Acierto" (*Near-Miss Prohibition*):**  
> En los años 80, algunos fabricantes abusaron de la patente de Telnaes asignando pesos gigantescos a los espacios en blanco justo arriba y abajo del símbolo de Jackpot para engañar psicológicamente al jugador haciéndole creer que "casi ganó por un milímetro". En 1989, la **Nevada Gaming Control Board** y posteriormente el estándar **GLI-11** prohibieron la manipulación intencional de *near-misses*: los pesos adyacentes al premio mayor no pueden estar desproporcionadamente inflados respecto al resto de las paradas perdedoras, y una vez que el RNG decide una derrota, el software tiene estrictamente prohibido elegir visualmente una parada "cercana al premio".

---

## 4. La Hoja PAR (*PAR Sheet — Probability and Accounting Report*)

La **PAR Sheet** es el documento de ingeniería matemática (estrictamente confidencial de cada fabricante y entregado a los laboratorios GLI y al MINCETUR para su homologación) que define el ADN completo de una máquina tragamonedas.

Para diseñar nuestro simulador en la Fase 4, construiremos nuestra propia **PAR Sheet** con las siguientes ecuaciones fundamentales:

### 4.1. Ciclo Total del Juego ($N_{\text{ciclo}}$)
Para una máquina de $K$ carretes independientes donde el carrete $i$ tiene una tira virtual de longitud $L_i$:
$$N_{\text{ciclo}} = \prod_{i=1}^{K} L_i = L_1 \times L_2 \times \dots \times L_K$$

### 4.2. Cálculo Exacto del Retorno Teórico al Jugador (**RTP — Return to Player**)
Para cada combinación ganadora $m$ en la tabla de pagos (*Paytable*) que otorga un premio de $W_m$ créditos (por cada 1 crédito apostado):
1. Se cuenta cuántas veces aparece cada símbolo requerido en cada tira virtual: $c_{m,1}, c_{m,2}, \dots, c_{m,K}$.
2. El número total de paradas en el ciclo que producen esa combinación ganadora $m$ es:
   $$H_m = \prod_{i=1}^{K} c_{m,i}$$
3. La probabilidad exacta de obtener el premio $m$ en cualquier giro es:
   $$p_m = \frac{H_m}{N_{\text{ciclo}}}$$
4. El **Retorno Teórico al Jugador (RTP)** es la esperanza matemática total (suma del retorno del juego base más el valor esperado de las rondas de bonificación / giros gratis):
   $$\text{RTP} = \mathbb{E}[W] = \sum_{m} p_m \cdot W_m = \frac{\sum_{m} H_m \cdot W_m}{N_{\text{ciclo}}}$$
   - *Ejemplo regulatorio:* En el Perú, la Ley N.º 27153 exige que toda máquina tragamonedas homologada tenga un **$\text{RTP} \ge 85.0\%$** (típicamente configurado por los casinos entre el $88\%$ y el $96\%$). La ventaja de la casa (*House Edge* o *Theoretical Hold*) es $\text{Hold} = 100\% - \text{RTP}$.

### 4.3. Frecuencia de Acierto (*Hit Frequency* — $HF$)
Es el porcentaje de giros que devuelven cualquier premio mayor a cero ($W_m > 0$), aunque sea menor que la apuesta total:
$$HF = \sum_{m \,:\, W_m > 0} p_m = \frac{\sum_{m \,:\, W_m > 0} H_m}{N_{\text{ciclo}}}$$
*(En video-slots modernos de múltiples líneas, la Hit Frequency suele situarse entre el $25\%$ y el $40\%$, es decir, el jugador ve algún destello o cobro cada 2.5 a 4 giros para mantener el estímulo dopaminérgico, aunque muchos de esos cobros sean "losses disguised as wins" — premios menores a la apuesta total del giro).*

### 4.4. Índice de Volatilidad (*Volatility Index* — $VI$)
Mide qué tan dispersos están los premios (si la máquina paga muchos premios pequeños constantes o pocos premios gigantescos). Se calcula a partir de la desviación estándar $\sigma$ del pago por giro para un intervalo de confianza del $90\%$ ($z_{0.90} = 1.645$):
$$\sigma = \sqrt{\sum_{m} p_m \big(W_m - \text{RTP}\big)^2}, \qquad VI = 1.645 \cdot \sigma$$
Después de $N$ giros jugados, el retorno real observado en la máquina estará con un $90\%$ de probabilidad dentro del rango:
$$\text{RTP}_{\text{observado}}(N) \in \left[ \text{RTP} - \frac{VI}{\sqrt{N}}, \; \text{RTP} + \frac{VI}{\sqrt{N}} \right]$$
*(Esta es exactamente la fórmula que utilizan los contadores de los casinos —como en Lumière Place en 2014— para detectar una anomalía estadística: cuando el retorno real pagado por una máquina supera $\text{RTP} + \frac{3\sigma}{\sqrt{N}}$, salta una alerta automática de fraude o fallo de RNG).*
