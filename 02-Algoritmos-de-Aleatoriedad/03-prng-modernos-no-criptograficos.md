# PRNGs Modernos No Criptográficos: Mersenne Twister, Xorshift/Xoshiro y PCG

Este documento analiza los generadores de alta calidad estadística utilizados en lenguajes de programación modernos, simulaciones científicas y **máquinas tragamonedas comerciales de los años 1990 y 2000 (como las vulneradas en el caso de Alex)**, explicando exactamente cómo funcionan y cómo se atacan.

---

## 1. Mersenne Twister (`MT19937` — Matsumoto y Nishimura, 1997)

El **Mersenne Twister (`MT19937`)** es el generador pseudoaleatorio por defecto en Python (`random`), Ruby, R, PHP, MATLAB y C++ (`std::mt19937`), y fue ampliamente adoptado por fabricantes de máquinas tragamonedas y videojuegos a partir de finales de los años 90 debido a su período astronómico.

### 1.1. Estructura Interna y Matemática
Su nombre proviene de que su período es el primo de Mersenne $2^{19937} - 1 \approx 4.31 \times 10^{6001}$ (un número de $6,002$ dígitos decimales).Técnicamente es un **TGFSR** (*Twisted Generalized Feedback Shift Register*):

1. **Vector de Estado Interno ($624$ palabras de 32 bits):**
   El estado interno consiste en un arreglo de $N = 624$ enteros sin signo de 32 bits ($MT[0 \dots 623]$), totalizando $624 \times 32 = 19,968\text{ bits}$ ($\approx 2.5\text{ KB}$ de memoria).
2. **Fase 1: Inicialización (*Seeding*) con una semilla de 32 bits:**
   Cuando se inicializa con una semilla simple $s_0 = MT[0]$, el arreglo de 624 elementos se llena mediante la recurrencia:
   $$MT[i] = \Big(1812433253 \cdot \big(MT[i-1] \oplus (MT[i-1] \gg 30)\big) + i\Big) \pmod{2^{32}}$$
   *(Nota crítica de seguridad: si la semilla inicial es un entero de 32 bits como un reloj `time()`, aunque el estado tiene 19,937 bits, solo existen $2^{32} \approx 4.29 \times 10^9$ estados iniciales posibles).*
3. **Fase 2: El Giro (*Twist*) cada 624 extracciones:**
   Cuando se agotan los 624 números de la tabla, el algoritmo regenera la tabla combinando bits de tres posiciones ($i$, $i+1$ e $i+397 \pmod{624}$):
   - Toma el bit más significativo ($31$) de $MT[i]$ y los $31$ bits menos significativos de $MT[(i+1) \bmod 624]$ para formar $y$.
   - Actualiza:
     $$MT[i] = MT[(i + 397) \bmod 624] \oplus (y \gg 1) \oplus \begin{cases} 0 & \text{si } y \text{ es par} \\ \text{0x9908B0DF} & \text{si } y \text{ es impar} \end{cases}$$
4. **Fase 3: El Templado (*Tempering*) de cada salida:**
   Para mejorar la distribución estadística de cada número extraído $y = MT[k]$, antes de entregarlo al usuario se le aplican cuatro transformaciones lineales bit a bit:
   $$\begin{aligned}
   y_1 &= y \oplus (y \gg 11) \\
   y_2 &= y_1 \oplus \big((y_1 \ll 7) \land \text{0x9D2C5680}\big) \\
   y_3 &= y_2 \oplus \big((y_2 \ll 15) \land \text{0xEFC60000}\big) \\
   y_{\text{out}} &= y_3 \oplus (y_3 \gg 18)
   \end{aligned}$$

---

### 1.2. Cómo Predecir al 100% el Mersenne Twister (Ataque de Clonación de Estado)

A pesar de su período de $6,002$ dígitos, el Mersenne Twister es **totalmente inseguro y predecible** por dos vías independientes:

#### Vía 1: Inversión Algebraica de la Función de *Tempering* (con 624 salidas)
Cada una de las cuatro operaciones de *tempering* es una transformación lineal biyectiva (una matriz invertible de $32 \times 32$ sobre $\text{GF}(2)$):
- En $y_{\text{out}} = y_3 \oplus (y_3 \gg 18)$, los 18 bits superiores de $y_{\text{out}}$ son **idénticos** a los 18 bits superiores de $y_3$ (porque $y_3 \gg 18$ tiene ceros en sus 18 bits superiores). Conociendo esos 18 bits superiores, hacemos `XOR` con los 14 bits inferiores para recuperar $y_3$ completo en una sola línea:
  $$y_3 = y_{\text{out}} \oplus (y_{\text{out}} \gg 18)$$
- De igual manera, en $y_3 = y_2 \oplus ((y_2 \ll 15) \land \text{0xEFC60000})$, los 15 bits inferiores no fueron alterados, y al desplazarlos 15 posiciones a la izquierda recuperamos los bits superiores:
  $$y_2 = y_3 \oplus \big((y_3 \ll 15) \land \text{0xEFC60000}\big)$$
- Para los desplazamientos de 7 y 11 bits (donde $7 < 32/2$ y $11 < 32/2$), basta con aplicar la operación en bloques de 7 u 11 bits iterativamente (4 pasos para el desplazamiento de 7 bits, 3 pasos para el de 11 bits).

**Resultado del ataque:**
1. El atacante observa $624$ salidas consecutivas ($y_{\text{out}}^{(0)}, \dots, y_{\text{out}}^{(623)}$).
2. Aplica la función inversa `untemper()` a cada una y obtiene exactamente los $624$ enteros internos $MT[0 \dots 623]$.
3. Clona el vector de estado en su propio generador y **predice el 100% de las salidas futuras y pasadas** para siempre.

#### Vía 2: Ataque de Recuperación de Semilla (*Seed Recovery*) con Pocas Salidas (Caso Tragamonedas Legacy)
En una máquina tragamonedas donde el jugador solo graba **20 a 30 giros** (no 624), ¿cómo se predice un `MT19937`?
- Si la máquina inicializó el `MT19937` con una semilla de 32 bits (por ejemplo, el contador de tiempo en milisegundos o segundos al encenderse), o mediante un conjunto acotado de semillas, el estado de 19,937 bits reside en una subvariedad diminuta de a lo sumo $2^{32}$ trayectorias posibles.
- Además, incluso si el estado completo es desconocido pero se observan salidas parciales (como las posiciones de parada de 5 carretes en varios giros), la linealidad total de `MT19937` en $\text{GF}(2)$ permite plantear un sistema de ecuaciones lineales booleanas (o resolverlo con un solver SMT como **Z3** / eliminación gaussiana en $\text{GF}(2)$) para recuperar el estado o la fase del ciclo.

---

## 2. Familia Xorshift, Xoroshiro y Xoshiro (Marsaglia 2003 / Blackman & Vigna 2018)

Para superar la lentitud y el gran tamaño de memoria ($2.5\text{ KB}$) del Mersenne Twister, George Marsaglia introdujo en 2003 los generadores **Xorshift**, perfeccionados luego por Sebastiano Vigna y David Blackman en las familias **`xoroshiro128++`** (adoptado por Minecraft 1.18+ para reemplazar el LCG de Java) y **`xoshiro256**`**.

### 2.1. Matemática de Xorshift64
Con un estado de 64 bits $x \ne 0$:
$$\begin{aligned}
x &\leftarrow x \oplus (x \ll 13) \\
x &\leftarrow x \oplus (x \gg 7) \\
x &\leftarrow x \oplus (x \ll 17)
\end{aligned}$$
Su período es $2^{64}-1$ y es extremadamente rápido, pero al ser puramente lineal en $\text{GF}(2)$ falla algunas pruebas de complejidad lineal en *TestU01*.

### 2.2. `xoshiro256**` y `xoroshiro128++`
Mantienen un estado lineal de $128$ o $256$ bits actualizado mediante rotaciones, desplazamientos y `XOR`, pero aplican un **mezclador no lineal (*scrambler*)** a la salida:
- **`**` (Star-Star):** Multiplica por 5, rota bits y vuelve a multiplicar por 9:
  $$\text{out} = \text{rotl}(s_1 \times 5, 7) \times 9$$
- **`++` (Plus-Plus):** Suma palabras del estado, rota y vuelve a sumar:
  $$\text{out} = \text{rotl}(s_0 + s_3, 23) + s_0$$

### 2.3. ¿Son Predecibles Xorshift y Xoshiro?
**Sí.** Aunque pasan todas las baterías de pruebas estadísticas (*BigCrush* de TestU01), **sus autores advierten explícitamente que NO son criptográficamente seguros**:
- En `xoshiro256**`, el mezclador `**` es **100% invertible** (porque 5 y 9 son impares y tienen inverso multiplicativo módulo $2^{64}$: $5^{-1} \equiv \text{0xCCCCCCCCCCCCCCCD} \pmod{2^{64}}$). Observando 4 salidas consecutivas de 64 bits, se invierte el mezclador en microsegundos y se recupera el estado completo de 256 bits.
- Incluso en variantes truncadas (como el generador `XorShift128+` utilizado por el motor JavaScript **V8 de Chrome / Node.js** para `Math.random()`), utilizando el solver **Z3** con apenas 3 a 5 salidas de punto flotante (`double`) se reconstruyen los 128 bits del estado interno en menos de 1 segundo.

---

## 3. Familia PCG (*Permuted Congruential Generator* — Melissa O'Neill, 2014)

Diseñado por la Dra. Melissa O'Neill (Harvey Mudd College), **PCG** es actualmente uno de los PRNGs no criptográficos más respetados en computación científica y es el generador por defecto en **NumPy** (`PCG64`).

### 3.1. Arquitectura de `PCG32` (`pcg32_random_r`)
Combina dos ideas para eliminar los defectos de los LCG clásicos:
1. **Motor de Transición de Estado (LCG de 64 bits):**
   $$S_{n+1} = (S_n \cdot 6364136223846793005 + c) \pmod{2^{64}}$$
2. **Función de Salida Permutada (`XSH-RR` — Xorshift High, Random Rotation):**
   En lugar de devolver los bits superiores fijos como hacía Java, PCG aplica un desplazamiento con `XOR` y luego **usa los 5 bits más altos del propio estado para decidir cuántos bits rotar la salida de 32 bits**:
   $$\begin{aligned}
   \text{xorshifted} &= \big(((S_n \gg 18) \oplus S_n) \gg 27\big) \bmod 2^{32} \\
   \text{rot} &= S_n \gg 59 \quad (\text{valor entre } 0 \text{ y } 31) \\
   \text{out} &= \text{rotr}_{32}(\text{xorshifted}, \text{rot})
   \end{aligned}$$

### 3.2. ¿Es Predecible PCG?
- **Estadísticamente:** Es extraordinario; pasa *BigCrush* y *PractRand* con un estado mínimo.
- **Criptográficamente:** Aunque es mucho más difícil de invertir que un LCG o un Mersenne Twister (debido a la rotación dependiente de datos), **tampoco es un CSPRNG**. Conociendo el incremento $c$ y observando unas pocas salidas consecutivas de 32 bits, se puede adivinar el valor de rotación $\text{rot} \in \{0 \dots 31\}$ y utilizar reducción de retículos (algoritmo LLL) o búsqueda por ramificación y poda para recuperar el estado interno de 64 bits (o incluso en `PCG64` con estado de 128 bits, como demostraron Bouillaguet et al. en 2020 con ataques prácticos de reconstrucción de estado).

---

## 4. Conclusión Crítica sobre los PRNGs No Criptográficos

| Algoritmo | ¿Por qué se usa en software general? | ¿Por qué FALLA en una máquina tragamonedas o casino? |
| :--- | :--- | :--- |
| **`MT19937`** | Período gigante ($2^{19937}-1$), estándar histórico. | El *tempering* es biyectivo y el estado es lineal en $\text{GF}(2)$. Vulnerable a clonación de estado y búsqueda de semillas. |
| **`XorShift128+` / `Xoshiro256**`** | Velocidad extrema ($< 1\text{ ns}$ por número), excelente estadística. | Los *scramblers* son invertibles o resolubles mediante solvers SAT/SMT (Z3) con solo 4–5 salidas observadas. |
| **`PCG32` / `PCG64`** | Excelente calidad en Monte Carlo y múltiples flujos paralelos. | Su transición subyacente sigue siendo un LCG de 64/128 bits vulnerable a criptoanálisis algebraico y reducción de retículos. |
