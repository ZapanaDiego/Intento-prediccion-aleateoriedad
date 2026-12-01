# Pruebas Estadísticas de Aleatoriedad y Técnicas de Criptoanálisis para Romper PRNGs

Para investigar y simular si un generador de números aleatorios puede ser predecible, necesitamos dominar **dos disciplinas complementarias pero muy distintas**:
1. **La Evaluación Estadística Empírica:** Baterías de pruebas que analizan la salida de un generador como una "caja negra" para detectar sesgos, correlaciones o patrones geométricos.
2. **El Criptoanálisis Algebraico y Lógico:** Herramientas matemáticas que explotan la estructura interna del algoritmo ("caja blanca" o "caja gris") para reconstruir su estado interno y predecir el siguiente número.

> **Advertencia fundamental:** **Pasar todas las baterías estadísticas del mundo NO significa que un generador sea impredecible.** `MT19937`, `Xoshiro256**` y `PCG64` pasan pruebas estadísticas rigurosas, pero como demostramos en los documentos anteriores, un atacante que conoce el algoritmo puede predecir el $100\%$ de sus salidas futuras.

---

## 1. Las Cuatro Grandes Baterías de Pruebas Estadísticas

Los laboratorios de certificación de máquinas tragamonedas (como **GLI**, **BMM Testlabs** y **eCOGRA**) y los institutos de estándares someten los flujos de datos de los RNGs a estas cuatro suites históricas y modernas:

### 1.1. Pruebas Clásicas de Knuth (*The Art of Computer Programming, Vol. 2 — Seminumerical Algorithms*)
Donald Knuth sistematizó en 1969 las pruebas fundamentales que hoy siguen siendo la primera línea de auditoría en el estándar **GLI-11** para máquinas tragamonedas:
- **Prueba de Bondad de Ajuste Chi-Cuadrado ($\chi^2$) de Pearson:** Divide el rango de paradas de un carrete o símbolos en $k$ categorías con probabilidades esperadas $p_i$. Tras $N$ giros, calcula:
  $$\chi^2 = \sum_{i=1}^{k} \frac{(O_i - N p_i)^2}{N p_i}$$
  Si $\chi^2$ es demasiado alto (o sospechosamente cercano a cero), el generador tiene sesgo en su distribución.
- **Prueba de Kolmogórov-Smirnov (K-S):** Compara la función de distribución acumulada empírica $F_n(x)$ con la uniforme continua ideal $F(x) = x$.
- **Prueba de Corridas (*Runs Test* / *Runs Up and Down*):** Mide la longitud de las rachas monótonas crecientes o decrecientes para detectar si los números oscilan artificialmente rápido o lento.
- **Prueba de Correlación Serial (*Autocorrelation* con retardo $d$):** Verifica que el giro $n$ sea estadísticamente independiente del giro $n+1, n+2, \dots, n+d$ (vital en tragamonedas para asegurar que un premio grande no altere la probabilidad del giro siguiente).
- **Prueba Espectral (*Spectral Test* de Coveyou y MacPherson):** No es una prueba empírica de muestreo, sino un cálculo analítico exacto de la distancia máxima $d_k$ entre hiperplanos adyacentes en un LCG en dimensiones $k = 2, 3, \dots, 8$. Es la prueba que reprueba fulminantemente a `RANDU`.

### 1.2. `DIEHARD` (George Marsaglia, 1995) y `Dieharder` (Robert G. Brown)
Marsaglia creó una batería de 15 pruebas diseñadas para exponer correlaciones sutiles que las pruebas de Knuth no detectaban:
- *Birthday Spacings* (espaciado de cumpleaños en espacios multidimensionales).
- *Overlapping 5-Permutations* (frecuencia de las $5! = 120$ permutaciones de orden en ventanas deslizantes de 5 números).
- *Binary Matrix Rank Test* (rango algebraico de matrices binarias de $31 \times 31$ y $32 \times 32$ en $\text{GF}(2)$, capaz de detectar dependencias lineales).
- *Parking Lot Test*, *Minimum Distance*, *3D Spheres*, *Squeeze Test* y *Craps Test*.
- **Dieharder** es la versión moderna de código abierto en Linux que amplía las muestras de Marsaglia y corrige tamaños de muestra fijos.

### 1.3. `NIST SP 800-22` (*Statistical Test Suite for Random and Pseudorandom Number Generators for Cryptographic Applications*)
Es el estándar oficial del gobierno de EE. UU. compuesto por **15 pruebas** orientadas a secuencias de bits criptográficas:
- Incluye la **Prueba de Complejidad Lineal (*Linear Complexity Test*)**, que aplica el **algoritmo de Berlekamp-Massey** a bloques de la secuencia para calcular la longitud del LFSR más corto capaz de reproducir esos bits. *(Esta prueba detecta y reprueba a los LFSRs simples y al Mersenne Twister si se evalúa sobre sus bits lineales)*.
- Incluye además pruebas de Transformada Discreta de Fourier (espectral para detectar periodicidades), Entropía Aproximada, Sumas Acumuladas (*Cusum*) y Excursiones Aleatorias (*Random Walk*).

### 1.4. `TestU01` (Pierre L'Ecuyer y Richard Simard, 2007) y `PractRand` (Chris Doty-Humphrey)
Son las dos herramientas más exigentes de la actualidad en investigación académica:
- **`TestU01`** (Universidad de Montreal) organiza sus pruebas en tres niveles de severidad creciente:
  1. **SmallCrush:** 10 pruebas rápidas (~1 minuto) para descartar generadores débiles (reprueba a todos los LCGs de 32 bits).
  2. **Crush:** 96 pruebas (~1 hora).
  3. **BigCrush:** 106 pruebas exhaustivas que consumen $\approx 2^{35}$ números (~4 a 8 horas). *BigCrush logra reprobar incluso al Mersenne Twister `MT19937`* en sus dos pruebas de complejidad lineal (`LinearComp`).
- **`PractRand`** (*Practically Random*) puede consumir flujos continuos desde Megabytes hasta **32 Terabytes** de números pseudoaleatorios, detectando fallos estadísticos sutiles en generadores de estado pequeño mucho más rápido que *TestU01*.

---

## 2. Técnicas Modernas de Criptoanálisis para Predecir un PRNG

Cuando queremos pasar de "evaluar la estadística" a **predecir el siguiente giro de una máquina**, utilizamos cuatro técnicas de ataque según la familia del generador:

| Técnica de Ataque | Familias Vulnerables | Cómo Funciona | Herramientas en Python / C++ |
| :--- | :--- | :--- | :--- |
| **1. Inversión Directa de Función de Salida + Clonación** | `Middle-Square`, `LCG` (salida completa), `MT19937`, `Xoshiro256**` | Cuando la función de salida $g(S_n)$ es biyectiva, se calcula $S_n = g^{-1}(X_n)$ con 1 a 624 salidas y se clona el estado. | Operaciones bitwise nativas en Python; librería `randcrack` / `mersenne-twister-predictor`. |
| **2. Fuerza Bruta sobre Bits Ocultos o Semilla Corta (*Time-Seeding Attack*)** | `java.util.Random` (16 bits ocultos), PRNGs sembrados con `time(NULL)` o reloj de milisegundos de 32 bits (Caso Aristocrat MK6) | Se prueban en paralelo los $2^{16}$ bits ocultos o las $2^{32}$ semillas temporales posibles hasta que la secuencia generada coincide con los 10–20 giros grabados. | Python / C++ / OpenCL / CUDA (una GPU moderna evalúa $2^{32}$ semillas en menos de 1 segundo). |
| **3. Solvers SAT / SMT (Satisfacibilidad Módulo Teorías)** | `XorShift128+` (V8 `Math.random()`), `Xoroshiro128++` (Minecraft 1.18+), variantes de `MT19937` con salidas truncadas o módulo carrete ($R_i \bmod L_i$) | Se modela el estado interno como un vector simbólico de bits (`BitVec`) y cada giro observado de la tragamonedas como una restricción lógica. El solver deduce el único estado inicial que satisface todas las restricciones. | **`z3-solver`** (Microsoft Research Z3 en Python). |
| **4. Álgebra Lineal sobre $\text{GF}(2)$ y Reducción de Retículos (`LLL`)** | LFSRs, TGFSRs, LCGs truncados con múltiples salidas pequeñas, `PCG` | Para generadores lineales en $\text{GF}(2)$, se construye la matriz de transición bit a bit y se resuelve por eliminación de Gauss. Para LCGs truncados, se plantea el *Hidden Number Problem* y se resuelve con el algoritmo **LLL** (Lenstra-Lenstra-Lovász). | **SageMath**, `NumPy`, `fpylll`. |

---

## 3. Aplicación a Nuestro Proyecto: Por Qué el Solver `Z3` y el Álgebra en $\text{GF}(2)$ Son Tan Poderosos en Tragamonedas

En una máquina tragamonedas real (o en nuestro simulador de la Fase 4), el jugador **no ve el número de 32 bits completo** que produjo el PRNG, sino solo **la posición de parada del carrete** (por ejemplo, un número entre $0$ y $63$, es decir, apenas $6\text{ bits}$ de información por carrete).

- Si tratamos de aplicar la inversión directa de `untemper()` del Mersenne Twister, no podemos hacerlo directamente sobre una sola salida porque nos faltan $32 - 6 = 26\text{ bits}$ de esa palabra.
- **Sin embargo**, como cada bit de salida del Mersenne Twister (o de un Xorshift) es una combinación lineal en $\text{GF}(2)$ de los bits de su estado inicial, **cada carrete que se detiene en pantalla nos entrega 6 ecuaciones lineales exactas sobre el estado interno**.
- Con 5 carretes por giro, cada giro nos entrega $5 \times 6 = 30\text{ bits}$ de ecuaciones.
- Observando suficientes giros (o sabiendo que el estado proviene de una semilla de 32/48/64 bits), un solver como **Z3** o un sistema lineal en $\text{GF}(2)$ reconstruye el estado completo a pesar de que la máquina ocultaba la mayor parte de los bits de cada número aleatorio.
