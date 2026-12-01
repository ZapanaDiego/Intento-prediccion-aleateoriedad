# CSPRNGs: Generadores de Números Pseudoaleatorios Criptográficamente Seguros

Cuando el objetivo es **impedir que un adversario inteligente (como el equipo de Alex en San Petersburgo) pueda predecir las salidas futuras** incluso si conoce el código fuente completo de la máquina y ha grabado miles de giros anteriores, es obligatorio abandonar los PRNGs lineales y utilizar un **CSPRNG** (*Cryptographically Secure Pseudo-Random Number Generator*), también denominado **DRBG** (*Deterministic Random Bit Generator*) en los estándares del NIST.

---

## 1. Requisitos Formales de un CSPRNG

Para que un generador sea considerado criptográficamente seguro, debe satisfacer dos teoremas equivalentes formulados por **Andrew Yao (1982)** y **Manuel Blum & Silvio Micali (1984)**, además de dos garantías contra compromiso de estado:

### 1.1. La Prueba del Siguiente Bit (*Next-Bit Test* de Blum-Micali)
Un generador pasa la prueba del siguiente bit si, dados los primeros $k$ bits de salida $(b_1, b_2, \dots, b_k)$, **no existe ningún algoritmo que se ejecute en tiempo polinomial** capaz de predecir el bit $b_{k+1}$ con una probabilidad de éxito superior a:
$$\Pr[\text{predecir } b_{k+1}] = \frac{1}{2} + \epsilon(k)$$
donde $\epsilon(k)$ es una función despreciable (por ejemplo, del orden de $2^{-128}$ o $2^{-256}$).

### 1.2. Resistencia Hacia Atrás (*Backtracking Resistance* / *Forward Secrecy*)
Si en el instante $t$ un atacante lograra leer la memoria RAM de la máquina y obtener el estado interno actual $S_t$, **debe ser computacionalmente imposible reconstruir las salidas o estados anteriores** ($S_{t-1}, S_{t-2}, \dots$). Esto se logra actualizando inmediatamente el estado interno mediante una función unidireccional tras cada generación.

### 1.3. Resistencia a la Predicción tras Compromiso (*Prediction Resistance* / *Backward Secrecy*)
Incluso si el estado $S_t$ se filtrara en un instante dado, el generador debe **inyectar nueva entropía física (resiembra o *re-seeding*)** periódicamente desde un TRNG de hardware para que los estados futuros $S_{t+\Delta t}$ vuelvan a ser completamente impredecibles.

---

## 2. Estándar NIST SP 800-90A: Los Tres DRBGs Certificados

El **Instituto Nacional de Estándares y Tecnología de EE. UU. (NIST)** define en la publicación especial **NIST SP 800-90A Rev. 1** los tres diseños aprobados para sistemas gubernamentales, financieros y **máquinas tragamonedas modernas certificadas bajo GLI-11**:

### 2.1. `CTR_DRBG` (Basado en Cifrado de Bloques en Modo Contador — p. ej. AES-256)
Es exactamente el generador explicado en la segunda mitad del video de Veritasium:
- **Estado interno:** Una clave secreta $K$ de $256\text{ bits}$ (o $128\text{ bits}$) y un contador entero $V$ de $128\text{ bits}$.
- **Generación de salidas:** Para producir cada bloque de $128\text{ bits}$ pseudoaleatorios, el contador se incrementa en 1 y se cifra con **AES**:
  $$V \leftarrow (V + 1) \pmod{2^{128}}, \qquad \text{Salida}_i = \text{AES}_K(V)$$
- **Actualización de clave (*Backtracking Resistance*):** Inmediatamente después de generar los bloques solicitados, el generador cifra bloques adicionales con AES y usa esa salida para **reemplazar la clave $K$ y el contador $V$**, destruyendo la clave anterior.
- **¿Por qué no se puede predecir?** Aunque un atacante observe millones de bloques $\text{AES}_K(1), \text{AES}_K(2), \dots$, predecir el bloque siguiente sin conocer $K$ equivale a romper el cifrado **AES** mediante un ataque de texto plano conocido (*Known-Plaintext Attack*), para el cual no existe ningún atajo matemático viable (requiere $\sim 2^{128}$ o $2^{256}$ operaciones, más que la edad del universo en todas las supercomputadoras de la Tierra).

### 2.2. `Hash_DRBG` (Basado en Funciones Hash Criptográficas — SHA-256 / SHA-512)
- Utiliza funciones hash unidireccionales de la familia **SHA-2** (`SHA-256` o `SHA-512`).
- Mantiene un valor secreto interno $V$ y una constante derivada de la semilla $C$.
- Para generar bits de salida, calcula hashes sucesivos $\text{SHA-256}(V), \text{SHA-256}(V+1), \dots$ y luego actualiza el estado $V \leftarrow (V + \text{SHA-256}(0x03 \parallel V) + C + \text{reseed\_counter}) \pmod{2^{\text{seedlen}}}$.
- Invertir una sola salida para conocer el estado interno $V$ requeriría invertir `SHA-256` (resistencia a la preimagen de $2^{256}$ operaciones).

### 2.3. `HMAC_DRBG` (Basado en Códigos de Autenticación de Mensajes con Hash)
- Diseñado por Hugo Krawczyk, envuelve la función hash en la construcción **HMAC** ($\text{HMAC}_K(V)$).
- Posee demostraciones formales de seguridad criptográfica incluso más fuertes que `Hash_DRBG` y es ampliamente utilizado en bibliotecas TLS, firmas ECDSA (RFC 6979) y módulos de hardware seguro (HSM / TPM).

---

## 3. `ChaCha20` como CSPRNG (El Estándar Moderno de Sistemas Operativos)

Diseñado por el matemático y criptógrafo **Daniel J. Bernstein (djb)** en 2008 como evolución de `Salsa20`, **ChaCha20** es hoy el motor CSPRNG de referencia en el kernel de **Linux** (`/dev/urandom` y `getrandom()`), **OpenBSD** (`arc4random`), **FreeBSD**, **Go** (`math/rand/v2` y `crypto/rand`) y **Rust** (`rand::StdRng`).

### 3.1. Cómo funciona ChaCha20
- Opera sobre una matriz interna de $4 \times 4 = 16$ palabras de $32\text{ bits}$ ($512\text{ bits}$ o $64\text{ bytes}$ en total):
  - **4 palabras constantes** (`"expand 32-byte k"` en ASCII).
  - **8 palabras de clave secreta** ($256\text{ bits}$).
  - **2 palabras de contador de bloque** ($64\text{ bits}$).
  - **2 palabras de nonce / vector de inicialización** ($64\text{ bits}$).
- Ejecuta **20 rondas** de operaciones **ARX** (*Addition* módulo $2^{32}$, *Rotation* de bits y *XOR*) mediante la función `QR(a, b, c, d)` (*Quarter-Round*).
- Al finalizar las 20 rondas, suma la matriz resultante con la matriz inicial (lo que hace imposible invertir las rondas hacia atrás sin conocer la clave de 256 bits).
- **Ventaja clave:** A diferencia de AES, no requiere tablas de búsqueda en memoria (es inmune a ataques de canal lateral por caché de CPU) y alcanza velocidades superiores a varios Gigabytes por segundo usando instrucciones vectoriales SIMD (AVX2 / AVX-512 / NEON).

---

## 4. El Algoritmo `Fortuna` (Niels Ferguson y Bruce Schneier, 2003)

En las máquinas tragamonedas modernas y servidores de juegos en línea, un CSPRNG no vive aislado: necesita recolectar entropía continua del entorno físico de forma segura. **Fortuna** (implementado en Windows 10/11 `BCryptGenRandom`, FreeBSD y macOS/iOS) resuelve cómo gestionar esa entropía:

1. **El Generador (Núcleo tipo `CTR_DRBG`):** Un cifrador de bloques (AES-256) en modo contador que genera salidas y cambia su propia clave de 256 bits después de cada petición (y como máximo cada $1\text{ MB}$ de datos).
2. **Los 32 Pozos de Entropía (*32 Entropy Pools* $P_0, P_1, \dots, P_{31}$):**
   - Los eventos físicos del hardware (tiempos entre interrupciones de red, pulsaciones de botones de la máquina tragamonedas, fluctuaciones térmicas, tiempos de acceso a disco) se distribuyen de forma circular entre 32 pozos independientes.
   - En la resiembra número $k$, el pozo $P_i$ se utiliza **si y solo si $2^i$ divide a $k$**:
     - $P_0$ se usa en todas las resiembras ($k = 1, 2, 3, 4 \dots$).
     - $P_1$ se usa cada 2 resiembras ($k = 2, 4, 6 \dots$).
     - $P_2$ se usa cada 4 resiembras ($k = 4, 8, 12 \dots$).
     - $P_i$ se usa cada $2^i$ resiembras.
3. **¿Por qué este diseño es brillante contra atacantes?**
   Incluso si un atacante conoce el estado actual del generador e inyecta eventos falsos para intentar controlar las resiembras rápidas de $P_0$, los pozos superiores ($P_1, P_2, \dots, P_{31}$) continúan acumulando entropía durante más tiempo hasta reunir suficiente incertidumbre para destruir cualquier conocimiento del atacante en cuanto les toca entrar en una resiembra.

---

## 5. Blum Blum Shub (BBS — 1986) y el Incidente de `Dual_EC_DRBG`

### 5.1. Blum Blum Shub ($X_{n+1} = X_n^2 \pmod M$)
- Basado en la dificultad de factorizar números compuestos grandes $M = p \cdot q$ (donde $p$ y $q$ son primos grandes congruentes con $3 \pmod 4$).
- En cada paso se calcula $X_{n+1} = X_n^2 \pmod M$ y se extrae únicamente el bit menos significativo (o los $\mathcal{O}(\log \log M)$ bits menos significativos).
- **Propiedad única:** Tiene una **demostración matemática de reducción directa**: predecir el bit anterior o siguiente de BBS es tan difícil como **factorizar $M = p \cdot q$** (el problema de residuos cuadráticos).
- **Por qué casi no se usa en tiempo real:** Es muy lento (requiere exponenciación modular de enteros de 2048 o 4096 bits para producir un puñado de bits), por lo que en la práctica se prefiere `ChaCha20` o `AES-CTR_DRBG`.

### 5.2. La Lección Histórica de `Dual_EC_DRBG` (La Puerta Trasera de la NSA)
- En 2006, el NIST incluyó en SP 800-90A un cuarto generador basado en curvas elípticas llamado `Dual_EC_DRBG`, que utilizaba dos puntos fijos de una curva elípticas ($P$ y $Q$).
- En 2007, Dan Shumow y Niels Ferguson demostraron que si alguien conocía el logaritmo discreto escalar $e$ tal que $P = eQ$, podía **predecir el 100% de las salidas futuras de `Dual_EC_DRBG` observando solo 32 bytes de salida**.
- En 2013, las revelaciones de Edward Snowden confirmaron que `Dual_EC_DRBG` contenía una puerta trasera (*kleptographic backdoor*) diseñada por la NSA, lo que llevó al NIST a **retirar y prohibir oficialmente `Dual_EC_DRBG` en 2014**.
- **Moraleja para nuestro estudio:** Incluso un algoritmo complejo puede ser predecible si contiene una estructura matemática asimétrica con una llave maestra oculta (*trapdoor*). Por eso los estándares actuales exigen algoritmos simétricos auditables sin constantes misteriosas (`ChaCha20`, `AES-CTR_DRBG`, `HMAC-SHA256`).
