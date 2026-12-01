# Taxonomía General de la Aleatoriedad: Del Determinismo de Laplace a la Mecánica Cuántica

## 1. ¿Qué es Realmente la Aleatoriedad?

En matemáticas, física y ciencias de la computación, la palabra **«aleatoriedad»** engloba tres propiedades distintas que con frecuencia se confunden:

1. **Uniformidad Estadística e Independencia (Aleatoriedad Empírica):** Una secuencia de números parece aleatoria si ningún valor o patrón aparece con más frecuencia de la esperada por el azar (pasa pruebas de frecuencia, corridas, autocorrelación, etc.). *Un algoritmo 100% determinista y predecible puede cumplir esta propiedad.*
2. **Incompresibilidad Algorítmica (Complejidad de Kolmogórov-Chaitin):** Una cadena de bits $s$ de longitud $n$ es algorítmicamente aleatoria si el programa de computadora más corto capaz de generarla tiene una longitud cercana a $n$ bits ($K(s) \ge n - c$). Bajo esta definición, **ningún PRNG con semilla pequeña produce aleatoriedad real**, porque una secuencia de millones de bits puede comprimirse en un programa de unas pocas líneas más una semilla de 32 o 64 bits.
3. **Impredecibilidad Criptográfica y Física:** Imposibilidad de predecir el siguiente bit de la secuencia ($b_{n+1}$) con una probabilidad significativamente mayor a $1/2$, incluso conociendo todos los bits anteriores $(b_1, \dots, b_n)$ y la arquitectura del sistema:
   - **Impredecibilidad computacional (CSPRNG):** Predecir el siguiente bit es teóricamente posible para un ser con poder de cómputo infinito, pero requiere resolver un problema matemáticamente intratable en tiempo polinomial (como invertir AES-256 o SHA-256).
   - **Impredecibilidad ontológica o fundamental (QRNG):** Ni siquiera una inteligencia con conocimiento completo del universo (el *Demonio de Laplace*) puede predecir el resultado antes de que ocurra la medición cuántica, porque la información simplemente no existe en el universo previo al colapso/medición (certificado por la violación de las desigualdades de Bell).

---

## 2. Clasificación Completa de los Generadores de Números Aleatorios

```
Generadores de Números Aleatorios (RNG)
│
├── 1. Deterministas / Algorítmicos (PRNG — Pseudo-Random Number Generators)
│   │  (Máquinas de estados finitos: S_{n+1} = f(S_n), Salida O_n = g(S_n))
│   │
│   ├── 1.1. PRNGs No Criptográficos (Velocidad y Estadística, NO Seguridad)
│   │   ├── Históricos / Obsoletos: Middle-Square (von Neumann), Fibonacci Retardado
│   │   ├── Congruenciales Lineales (LCG): RANDU, java.util.Random, glibc rand()
│   │   ├── Registros de Desplazamiento Lineales (LFSR / GFSR): LFSR, TGFSR, Mersenne Twister (MT19937)
│   │   ├── Basados en Operaciones Bitwise (Familia Xorshift): Xorshift64, Xoroshiro128++, Xoshiro256**
│   │   └── Congruenciales Permutados y Basados en Contador: PCG (PCG32/64), SplitMix64, Philox, SFC64
│   │
│   └── 1.2. CSPRNGs (Cryptographically Secure PRNGs / DRBGs — Seguridad e Impredecibilidad)
│       ├── Basados en Cifrado de Flujo / ARX: ChaCha20-DRBG, Salsa20, RC4 (obsoleto)
│       ├── Estándar NIST SP 800-90A: CTR_DRBG (AES-256), Hash_DRBG (SHA-256/512), HMAC_DRBG
│       ├── Diseños con Acumulador de Entropía (OS Pools): Yarrow, Fortuna, Linux /dev/urandom
│       └── Basados en Teoría de Números (Complejidad Asintótica): Blum Blum Shub (BBS), Micali-Schnorr
│
└── 2. No Deterministas / Físicos (Harvesting de Entropía del Mundo Real)
    │
    ├── 2.1. TRNGs Clásicos / Electrónicos (True Random Number Generators)
    │   ├── Ruido Térmico (Johnson-Nyquist) en resistencias
    │   ├── Ruido de Disparo (Shot Noise) y Ruido de Avalancha en diodos Zener en polarización inversa
    │   ├── Jitter de Fase en Osciladores de Anillo (Ring Oscillators — Intel/AMD RDRAND y RDSEED)
    │   └── Caos Macroscópico Clásico: Dinámica de fluidos (Cloudflare LavaRand), turbulencia atmosférica, ruido de radio
    │
    └── 2.2. QRNGs Cuánticos (Quantum Random Number Generators)
        ├── Óptica Cuántica Básica: Fotón individual en divisor de haz (Beam Splitter 50/50), tiempo de llegada de fotones
        ├── Fluctuaciones del Vacío Cuántico (Homodyne Detection) y Desintegración Radiactiva (Geiger)
        └── QRNGs Independientes del Dispositivo / Certificados por Bell (DI-QRNG): Entrelazamiento de fotones (NIST CURBy)
```

---

## 3. Modelo Matemático Formal de Cualquier PRNG

Todo generador pseudoaleatorio (ya sea un simple LCG de 1950 o un CSPRNG moderno sin resiembra) es una **Máquina de Estados Finitos Determinista** definida por una quíntupla $(S, O, s_0, f, g)$:

- **$S$ (Espacio de estados internos):** Un conjunto finito de estados posibles. Si el estado ocupa $b$ bits de memoria RAM, existen como máximo $|S| = 2^b$ estados posibles.
- **$s_0 \in S$ (Semilla o estado inicial):** El punto de partida derivado de una semilla (*seed*).
- **$f: S \rightarrow S$ (Función de transición de estado):** La regla determinista que calcula el siguiente estado interno:
  $$s_{n+1} = f(s_n)$$
- **$O$ (Espacio de salidas):** El conjunto de números que el generador entrega al exterior (por ejemplo, enteros de 32 bits $\{0, 1, \dots, 2^{32}-1\}$).
- **$g: S \rightarrow O$ (Función de extracción o salida):** La transformación que produce el número visible a partir del estado interno:
  $$x_n = g(s_n)$$

### Consecuencias Matemáticas Ineludibles de este Modelo

1. **Todo PRNG es periódico a largo plazo:** Por el principio del palomar (*Pigeonhole Principle*), como el espacio de estados $S$ es finito ($|S| = 2^b$), la secuencia de estados $s_0, s_1, s_2, \dots$ **obligatoriamente debe repetir un estado anterior** en a lo sumo $2^b$ pasos. Una vez que $s_{i+P} = s_i$, toda la secuencia se repite en un bucle infinito de período $P \le 2^b$.
2. **La diferencia entre un PRNG vulnerable y un CSPRNG seguro está en las funciones $f$ y $g$:**
   - En un **PRNG vulnerable** (como LCG o Mersenne Twister), la función de salida $g(s_n)$ es **fácilmente invertible** (o revela directamente la mayor parte de los bits de $s_n$) y la transición $f(s_n)$ es **lineal**. Por eso un atacante puede despejar $s_n = g^{-1}(x_n)$ y calcular el futuro ($s_{n+1} = f(s_n)$) y el pasado ($s_{n-1} = f^{-1}(s_n)$).
   - En un **CSPRNG**, la función de salida $g(s_n)$ es una **función criptográfica unidireccional (*One-Way Function*)** (como AES o ChaCha20 o SHA-256). Aunque el atacante vea millones de salidas $x_1, x_2, \dots, x_k$, despejar el estado interno $s_n$ requiere romper el cifrado (complejidad $\mathcal{O}(2^{128})$ o $\mathcal{O}(2^{256})$).

---

## 4. Tabla Comparativa Global de Familias de Generadores

| Familia | Ejemplo Representativo | Estado Interno | Período Típico | ¿Pasa TestU01 (BigCrush)? | ¿Predecible por un Atacante? | Uso en Tragamonedas |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Middle-Square** | von Neumann (4/8 dígitos) | $14 - 27\text{ bits}$ | $\le 10^2 - 10^4$ | No (Falla todo) | **Sí (Trivial, 1 salida)** | Nunca (Solo histórico 1948) |
| **LCG** | `java.util.Random`, `RANDU` | $31 - 64\text{ bits}$ | $2^{31} - 2^{64}$ | No (Hiperplanos) | **Sí (Muy fácil, 2–3 salidas)** | Máquinas antiguas años 70–80 |
| **LFSR / GFSR** | `MT19937` (Mersenne Twister) | $19,937\text{ bits}$ ($2.5\text{ KB}$) | $2^{19937}-1$ | Falla complejidad lineal | **Sí (624 salidas o seed débil)** | **Máquinas años 90–2000 (Vulneradas por Alex)** |
| **Xorshift / PCG** | `Xoshiro256**`, `PCG64` | $128 - 256\text{ bits}$ | $2^{128} - 2^{256}$ | **Sí (Excelente)** | **Sí (Con SMT solver Z3 / álgebra)** | Simulaciones Monte Carlo, videojuegos normales |
| **CSPRNG** | `ChaCha20`, `AES-CTR_DRBG` | $256 - 512\text{ bits}$ | $> 2^{64}$ por llave + resiembra | **Sí (Excelente)** | **No (Inviable: $2^{128} - 2^{256}$ ops)** | **Tragamonedas modernas (Estándar GLI-11)** |
| **TRNG + CSPRNG** | Diodo Zener / `RDSEED` + `HMAC_DRBG` | Físico continuo + $512\text{ bits}$ | Infinito (aperiódico) | **Sí (Excelente)** | **No (Acoplado a ruido térmico)** | **Tragamonedas de alta seguridad y servidores** |
| **QRNG (Bell)** | NIST `CURBy` (`random.colorado.edu`) | Fotones entrelazados | Infinito (aperiódico) | **Sí (Certificado)** | **Imposible por leyes cuánticas** | Faros criptográficos públicos y auditorías |
