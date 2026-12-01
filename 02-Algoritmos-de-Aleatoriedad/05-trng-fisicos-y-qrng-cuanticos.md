# TRNGs Físicos y QRNGs Cuánticos: De las Lámparas de Lava al Experimento de Bell del NIST

Como vimos en el documento anterior, un **CSPRNG** (`ChaCha20` o `AES-CTR_DRBG`) es un amplificador criptográfico: toma una semilla corta y la expande en una secuencia imposible de invertir. Pero **si la semilla inicial es fija o predecible (como un reloj de sistema con poca resolución), todo el CSPRNG se vuelve predecible**.

Para romper el determinismo de la máquina de estados, la computadora debe extraer **entropía real del universo físico** mediante un **TRNG** (*True Random Number Generator*) o un **QRNG** (*Quantum Random Number Generator*).

---

## 1. TRNGs Electrónicos en Silicio (Hardware RNG)

Las placas lógicas de las máquinas tragamonedas modernas y los procesadores actuales (Intel, AMD, ARM) integran circuitos analógicos dedicados que digitalizan fenómenos microfísicos:

### 1.1. Ruido Térmico de Johnson-Nyquist
- En cualquier conductor o resistor a temperatura $T > 0\text{ K}$, la agitación térmica de los electrones genera una tensión fluctuante cuya densidad espectral de potencia es:
  $$\overline{v_n^2} = 4 k_B T R \Delta f$$
  donde $k_B$ es la constante de Boltzmann, $T$ la temperatura absoluta en Kelvin, $R$ la resistencia en Ohmios y $\Delta f$ el ancho de banda.
- Un amplificador operacional de alta ganancia amplifica este microvoltaje y un comparador (ADC de 1 bit) lo convierte en una cadena de unos y ceros.

### 1.2. Ruido de Avalancha y Efecto Túnel en Diodos Zener
- Cuando un diodo Zener o una unión $p\text{-}n$ se polariza en inversa por encima de su tensión de ruptura (típicamente $> 6\text{ V}$), los portadores de carga acelerados por el campo eléctrico chocan contra la red cristalina liberando pares electrón-hueco en cascada (*ruido de avalancha*), combinado con *shot noise* cuántico.
- Produce una señal de ruido blanco de mayor amplitud que el ruido térmico puro, muy utilizada en tarjetas PCIe/USB generadoras de entropía para servidores de casinos y módulos HSM.

### 1.3. Jitter de Fase en Osciladores de Anillo (*Ring Oscillators* — `RDRAND` / `RDSEED`)
- Es la tecnología integrada dentro de los procesadores modernos x86-64 (**Intel Secure Key** desde Ivy Bridge y **AMD**) accesible mediante las instrucciones de ensamblador `RDRAND` y `RDSEED`:
  - Dos o más circuitos **osciladores de anillo** (cadenas impares de compuertas inversoras `NOT` realimentadas que oscilan a varios GHz) o un circuito metaestable de dos inversores acoplados en cruz se dejan fluctuar libremente.
  - Debido al ruido térmico en los transistores CMOS, el flanco de subida de cada oscilador sufre una variación temporal microscópica e impredecible llamada **jitter de fase**.
  - Al muestrear un oscilador rápido con otro oscilador lento, el jitter acumula entropía a tasas de cientos de Megabits por segundo.
  - En la arquitectura de Intel/AMD:
    1. La fuente física produce bits crudos a $\sim 3\text{ Gbps}$.
    2. Un acondicionador criptográfico (`AES-CBC-MAC`) destila esos bits crudos en semillas de alta entropía (**instrucción `RDSEED`**).
    3. Esas semillas alimentan un CSPRNG en hardware conforme a **NIST SP 800-90A (`AES-CTR_DRBG`)** (**instrucción `RDRAND`**).

---

## 2. TRNGs de Caos Macroscópico: Cloudflare `LavaRand`

Como se menciona en el video de Veritasium, los sistemas basados en la **teoría del caos clásico** aprovechan la sensibilidad extrema a las condiciones iniciales (exponente de Lyapunov positivo $\lambda > 0$, donde cualquier incertidumbre microscópica inicial $\delta_0$ crece exponencialmente como $\delta(t) \approx \delta_0 e^{\lambda t}$):

- **Pared de Lámparas de Lava (Cloudflare, San Francisco):**
  - Una cámara de alta resolución apunta continuamente a una pared con $\sim 100$ lámparas de lava en movimiento convectivo (junto con un péndulo caótico doble en la oficina de Londres y un detector de radiación en Singapur).
  - Cada fotograma capturado por el sensor CMOS de la cámara contiene tanto el **caos fluido-dinámico macroscópico** de las burbujas de cera como el **ruido cuántico/térmico de disparo (*shot noise*)** en cada píxel del sensor de imagen.
  - Se aplica un hash criptográfico (`SHA-256` / `SHA-512`) al mapa de bits de la imagen y se inyecta en el pozo de entropía del kernel de los servidores de producción.

---

## 3. La Frontera Filosófica y Física: ¿Por Qué el Caos Clásico No Basta para la Impredecibilidad Absoluta?

En la mecánica clásica newtoniana:
1. Un lanzamiento de moneda, una ruleta física o una lámpara de lava obedecen ecuaciones diferenciales deterministas (ecuaciones de Newton o de Navier-Stokes).
2. Si se controla con precisión robótica el impulso inicial y la resistencia del aire, **una moneda cae cara el 100% de las veces** (experimento de Persi Diaconis en Stanford, citado en el video de Veritasium).
3. Incluso en sistemas electrónicos en silicio, un atacante con acceso físico cercano podría intentar enfriar el chip o inyectar interferencia electromagnética (RF) para acoplar los osciladores de anillo y reducir su entropía sin que el software lo note.

Esto llevó a los físicos del **NIST** a buscar una fuente de aleatoriedad cuya impredecibilidad **no dependa de nuestra ignorancia práctica sobre las variables del sistema, sino de la inexistencia fundamental de valores predeterminados en la naturaleza**: la **Mecánica Cuántica**.

---

## 4. QRNGs Cuánticos y el Faro Certificado por Bell del NIST (`random.colorado.edu`)

### 4.1. QRNGs Ópticos Estándar vs. QRNGs Certificados por Bell (DI-QRNG)
- **QRNG Óptico Simple:** Envía un fotón individual hacia un espejo semirreflectante (*Beam Splitter* 50/50). Según la mecánica cuántica, el fotón está en superposición $|\psi\rangle = \frac{1}{\sqrt{2}}(|\text{Transmitido}\rangle + |\text{Reflejado}\rangle)$ y al chocar contra uno de los dos detectores SPAD (*Single-Photon Avalanche Diode*) colapsa aleatoriamente en `0` o `1`.
  - *Problema:* ¿Cómo sabe el usuario que el fabricante del dispositivo no puso una memoria oculta dentro de la caja que emite una secuencia pregrabada, o que el láser no tiene fluctuaciones clásicas predecibles?Tienes que *confiar* en el fabricante del hardware.
- **QRNG Independiente del Dispositivo Certificado por el Teorema de Bell (NIST / CU Boulder — `CURBy`):**
  Es el experimento detallado en la última parte del video de Veritasium. Permite **demostrar y certificar matemáticamente cuántos bits de impredecibilidad genuina contienen los datos**, sin tener que asumir que los fotones "se portan bien".

### 4.2. Arquitectura Física del Experimento de Bell en el NIST (Boulder, Colorado)
1. **Fuente de Entrelazamiento (Conversión Paramétrica Descendente Espontánea — SPDC):**
   Un láser bombeado a $\sim 100\text{ MHz}$ incide sobre un cristal no lineal (como PPKTP). Ocasionalmente, un fotón de alta energía se fisiona en dos fotones hijos entrelazados en polarización:
   $$|\Psi\rangle = \frac{1}{\sqrt{2}}\big(|H\rangle_A |H\rangle_B + |V\rangle_A |V\rangle_B\big)$$
2. **Acoplamiento en Fibras Ópticas de $10\text{ }\mu\text{m}$ y Separación Espacial de $110\text{ m}$:**
   Los dos fotones viajan por fibras ópticas hacia dos estaciones de medición (**Estación A / Alice** y **Estación B / Bob**) separadas por **$110\text{ metros}$**.
   - El tiempo que tarda la luz en recorrer $110\text{ m}$ en el vacío es $\Delta t = \frac{110\text{ m}}{3 \times 10^8\text{ m/s}} \approx 367\text{ nanosegundos}$.
   - Cada estación elige su ángulo de medición ($a \in \{a_0, a_1\}$ y $b \in \{b_0, b_1\}$) y completa la detección del fotón ($x, y \in \{0, 1\}$) en una ventana de tiempo **menor a $367\text{ ns}$**.
   - Por la relatividad especial de Einstein, **ninguna señal en el universo puede viajar de la Estación A a la Estación B a tiempo para informar qué ángulo se eligió** (cierre del *resquicio de localidad* o *locality loophole*).
3. **Violación de la Desigualdad de Bell (CHSH):**
   - Si los fotones ya trajeran escrita de antemano una respuesta determinista oculta (las *variables ocultas locales* $\lambda$ que defendía Albert Einstein cuando dijo *"Dios no juega a los dados"*), las correlaciones estadísticas entre Alice y Bob estarían acotadas por la desigualdad clásica de Bell-CHSH:
     $$S_{\text{clásico}} = |E(a_0, b_0) + E(a_0, b_1) + E(a_1, b_0) - E(a_1, b_1)| \le 2$$
   - Los detectores superconductores de nanofilos del NIST (con $> 90\%$ de eficiencia, cerrando también el *detection loophole*) miden una correlación cuántica $S_{\text{cuántico}} > 2$ (acercándose al límite cuántico de Tsirelson $2\sqrt{2} \approx 2.828$).
   - **Teorema de Certificación de Entropía:** La magnitud exacta en que el experimento supera el límite clásico ($S > 2$) impone una **cota inferior matemática estricta sobre la min-entropía condicional $H_{\infty}(X, Y \mid A, B, E)$** de las salidas respecto a cualquier observador externo $E$ en el universo.

---

## 5. Extractores de Aleatoriedad (*Randomness Extractors*)

Como explica el video de Veritasium, incluso en el experimento cuántico del NIST los datos brutos de los detectores están **sesgados** (por ejemplo, muchos más `0` de no-detección que `1` de detección). Para convertir una fuente física sesgada pero con entropía garantizada en bits perfectamente uniformes ($\Pr[b=0] = \Pr[b=1] = 0.5$) se utilizan **Extractores de Aleatoriedad**:

### 5.1. El Extractor de von Neumann (1951 — *Unbiasing a Biased Coin*)
Supongamos una moneda o fuente física sesgada pero con ensayos independientes, donde $\Pr[\text{Cara}] = p$ y $\Pr[\text{Cruz}] = 1 - p$ (con $p \ne 0.5$, por ejemplo $p = 0.7$):
1. Se toman las lecturas en pares consecutivos no solapados $(b_{2i}, b_{2i+1})$:
   - Si sale `(Cara, Cruz)` (`10`), la probabilidad es $p(1-p) = 0.7 \times 0.3 = 0.21 \implies$ **se emite un `0`**.
   - Si sale `(Cruz, Cara)` (`01`), la probabilidad es $(1-p)p = 0.3 \times 0.7 = 0.21 \implies$ **se emite un `1`**.
   - Si sale `(Cara, Cara)` (`11`) o `(Cruz, Cruz)` (`00`), **se descarta el par**.
2. **Resultado:** Como $p(1-p) = (1-p)p$ para cualquier valor de $p \in (0, 1)$, ¡la secuencia resultante tiene **exactamente $50\%$ de ceros y $50\%$ de unos** sin siquiera necesitar saber cuánto valía el sesgo $p$!

### 5.2. Extractores Criptográficos y Cuánticos Modernos (Toeplitz / Trevisan)
Cuando las mediciones físicas pueden tener correlaciones sutiles o adversarios cuánticos (como en el experimento de Bell del NIST):
- El NIST certifica mediante la prueba de Bell que un bloque de millones de mediciones brutas contiene al menos **$k = 820\text{ bits}$ de min-entropía genuina** ($H_{\infty} \ge 820$).
- Luego aplica un **Extractor de Trevisan o Multiplicación por Matrices de Toeplitz (Familias de Funciones Hash 2-Universales)** que comprime esos millones de bits brutos (con $820$ bits de entropía) en una cadena final de **$m = 512\text{ bits}$**.
- Cada medición individual contribuye a todos los 512 bits finales, y la distancia estadística entre esos 512 bits y una moneda ideal perfecta es menor a $\epsilon = 2^{-64}$ (prácticamente cero).
- Estos pulsos de 512 bits se firman digitalmente en la cadena de custodia **Twine** y se publican cada 60 segundos en **`https://random.colorado.edu`**.
