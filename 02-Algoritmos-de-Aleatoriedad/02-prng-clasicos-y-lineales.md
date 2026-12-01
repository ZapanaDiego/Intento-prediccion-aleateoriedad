# PRNGs Clásicos y Lineales: Middle-Square, LCG y LFSR (Matemática y Predicción)

Este documento analiza en detalle los generadores clásicos de primera y segunda generación, su formulación matemática exacta y los métodos algebraicos mediante los cuales se pueden **predecir al 100%** sus salidas futuras.

---

## 1. El Método del Cuadrado Medio (*Middle-Square Method*, John von Neumann, 1946–1949)

### 1.1. Formulación Matemática
Para generar números de $d$ dígitos en base $B$ (usualmente $B=10$ con $d$ par, o $B=2$ en binario):
1. Se parte de una semilla $X_0$ de $d$ dígitos.
2. En cada iteración $n$, se eleva al cuadrado $X_n^2$, obteniendo un número de hasta $2d$ dígitos.
3. Se extraen los $d$ dígitos centrales dividiendo por $B^{d/2}$ y tomando el módulo $B^d$:
   $$X_{n+1} = \left\lfloor \frac{X_n^2}{B^{d/2}} \right\rfloor \pmod{B^d}$$

### 1.2. Análisis del Ejemplo de la Transcripción ($d = 4$, $X_0 = 2137$)
- $X_0 = 2137 \implies X_0^2 = 04\,5667\,69 \implies X_1 = 5667$
- $X_1 = 5667 \implies X_1^2 = 32\,1148\,89 \implies X_2 = 1148$
- $X_2 = 1148 \implies X_2^2 = 01\,3179\,04 \implies X_3 = 3179$
- Al continuar hasta el paso $n = 43$, la secuencia llega a $X_{43} = 4100$.
- A partir de ahí, siempre que los dos últimos dígitos son `00`, el cuadrado termina en `0000`, por lo que los dos últimos dígitos del término central vuelven a ser `00`:
  - $4100^2 = 16\,8100\,00 \implies 8100$
  - $8100^2 = 65\,6100\,00 \implies 6100$
  - $6100^2 = 37\,2100\,00 \implies 2100$
  - $2100^2 = 04\,4100\,00 \implies 4100$ (Bucle cerrado de longitud 4).

### 1.3. Las 8 Trampas (Atractores) de 4 Dígitos
Si se evalúan exhaustivamente las $10,000$ semillas posibles ($0000$ a $9999$), el grafo dirigido de estados tiene **exactamente 8 ciclos atractores** (todas las semillas colapsan rápidamente en uno de ellos):
1. **Punto fijo nulo (longitud 1):** `0000` $\rightarrow$ `0000` (atrae $\sim 20\%$ de las semillas; cualquier número menor a $100$ o múltiplo de $100$ cuyo cuadrado tenga `0000` en el centro muere aquí).
2. **Puntos fijos no nulos (longitud 1):**
   - `3792` ($3792^2 = 14\,3792\,64 \implies 3792$)
   - `7600` ($7600^2 = 57\,7600\,00 \implies 7600$)
   - `0100` ($0100^2 = 00\,0100\,00 \implies 0100$)
   - `2500` ($2500^2 = 06\,2500\,00 \implies 2500$)
3. **Ciclo de longitud 4 (el atractor dominante, $\sim 67\%$ de las semillas):**
   - `4100` $\rightarrow$ `8100` $\rightarrow$ `6100` $\rightarrow$ `2100` $\rightarrow$ `4100`
4. **Ciclos adicionales cortos:**
   - `0540` $\rightarrow$ `2916` $\rightarrow$ `5030` $\rightarrow$ `3009` $\rightarrow$ `0540` (longitud 4)
   - `1600` $\rightarrow$ `5600` $\rightarrow$ `3600` $\rightarrow$ `9600` $\rightarrow$ `1600` (longitud 4)

- **Cómo predecirlo:** Como la salida $X_n$ **es idéntica al estado interno completo**, basta con ver **1 sola salida** ($X_n$) para conocer toda la secuencia futura sin ninguna incertidumbre.

---

## 2. Generadores Lineales Congruenciales (LCG — D. H. Lehmer, 1949)

### 2.1. Formulación Matemática y Teorema de Hull-Dobell
Un LCG define su secuencia mediante la relación de recurrencia lineal modular:

$$X_{n+1} = (a X_n + c) \pmod m$$

donde:
- $m > 0$ es el **módulo**,
- $0 < a < m$ es el **multiplicador**,
- $0 \le c < m$ es el **incremento**,
- $0 \le X_0 < m$ es la **semilla**.

Por el **Teorema de Hull-Dobell (1962)**, cuando $c \ne 0$, el LCG alcanza su período máximo posible $P = m$ si y solo si:
1. $\gcd(c, m) = 1$ ($c$ y $m$ son coprimos).
2. Todo factor primo $p$ que divide a $m$ también divide a $(a - 1)$.
3. Si $4$ divide a $m$, entonces $4$ también divide a $(a - 1)$.

### 2.2. El Defecto Geométrico: Teorema de Marsaglia y el Caso `RANDU`
En 1968, George Marsaglia demostró en su célebre artículo *"Random numbers fall mainly in the planes"* que si se toman $k$-tuplas de salidas consecutivas de un LCG para formar puntos en un espacio de $k$ dimensiones, todos los puntos caen en a lo sumo $(k! \cdot m)^{1/k}$ hiperplanos paralelos.

El caso más infame fue **`RANDU`** (IBM System/360, años 1960):
$$X_{n+1} = 65539 \cdot X_n \pmod{2^{31}}$$
Se eligió $a = 65539$ porque en binario es $2^{16} + 3$, lo que permitía calcular la multiplicación con desplazamientos de bits muy rápidos en hardware de los años 60. Pero algebraicamente:
$$a^2 = (2^{16} + 3)^2 = 2^{32} + 6 \cdot 2^{16} + 9 \equiv 6(2^{16} + 3) - 9 = 6a - 9 \pmod{2^{31}}$$
Por lo tanto, para cualesquiera tres salidas consecutivas $(X_n, X_{n+1}, X_{n+2})$:
$$X_{n+2} \equiv a^2 X_n \equiv (6a - 9) X_n \equiv 6 X_{n+1} - 9 X_n \pmod{2^{31}}$$
Esta relación lineal rígida ($X_{n+2} - 6 X_{n+1} + 9 X_n = k \cdot 2^{31}$) obliga a que todos los puntos tridimensionales caigan exactamente sobre **15 planos paralelos**, invalidando décadas de simulaciones de Monte Carlo.

---

## 3. Cómo Predecir un LCG: Ataques Matemáticos

### 3.1. Caso A: Parámetros $(a, c, m)$ conocidos y salida completa visible
Si la máquina entrega $X_n$ completo, basta **1 sola salida** para aplicar $X_{n+1} = (a X_n + c) \pmod m$ indefinidamente.

### 3.2. Caso B: Estado truncado (El Ataque a `java.util.Random` / Minecraft)
En `java.util.Random`, el estado interno es de **48 bits** ($m = 2^{48}$):
$$S_{n+1} = (25214903917 \cdot S_n + 11) \pmod{2^{48}}$$
Pero la función `nextInt()` no devuelve los 48 bits, sino únicamente los **32 bits más significativos** (desplazando 16 bits a la derecha):
$$Y_n = \left\lfloor \frac{S_n}{2^{16}} \right\rfloor = S_n \gg 16$$

**Algoritmo de predicción con solo 2 salidas ($Y_1$ y $Y_2$):**
1. Al observar $Y_1$ (32 bits), sabemos que el estado interno $S_1$ tiene la forma:
   $$S_1 = (Y_1 \ll 16) \lor \text{low}_{16}$$
   donde $\text{low}_{16} \in \{0, 1, \dots, 65535\}$ son los únicos 16 bits desconocidos.
2. Un bucle en Python o C prueba los $2^{16} = 65,536$ candidatos posibles para $\text{low}_{16}$. Para cada candidato calcula el siguiente estado:
   $$\hat{S}_2 = (25214903917 \cdot S_1 + 11) \pmod{2^{48}}$$
3. Compara los 32 bits superiores $(\hat{S}_2 \gg 16)$ con la segunda salida observada $Y_2$.
4. En promedio solo **1 candidato** coincide. En menos de $0.5\text{ milisegundos}$, el atacante tiene el estado completo $S_2$ de 48 bits y puede predecir todos los números futuros y pasados (ya que $a$ es impar y por tanto invertible módulo $2^{48}$).

### 3.3. Caso C: Parámetros $(a, c, m)$ desconocidos (Criptoanálisis de Boyar / Plumstead)
¿Qué pasa si una máquina tragamonedas usa un LCG propietario cuyos parámetros secretos $(a, c, m)$ no conocemos, y solo observamos salidas consecutivas $X_0, X_1, X_2, X_3, X_4, \dots$?
1. Definimos las primeras diferencias $T_n = X_{n+1} - X_n$. Al restar dos ecuaciones consecutivas del LCG se cancela la constante $c$:
   $$T_{n+1} = X_{n+2} - X_{n+1} \equiv a(X_{n+1} - X_n) \equiv a T_n \pmod m$$
2. Esto implica que la combinación $U_n = T_{n+2} T_n - T_{n+1}^2$ es siempre un **múltiplo exacto del módulo secreto $m$**:
   $$T_{n+2} T_n - T_{n+1}^2 \equiv (a^2 T_n)(T_n) - (a T_n)^2 \equiv 0 \pmod m$$
3. **Recuperación del módulo secreto $m$:** Calculando el máximo común divisor ($\gcd$) de varios valores de $|T_{n+2} T_n - T_{n+1}^2|$ a partir de apenas **6 a 8 salidas**, se obtiene directamente el módulo secreto $m$.
4. **Recuperación de $a$ y $c$:** Una vez conocido $m$, se despeja el multiplicador secreto mediante el inverso modular:
   $$a = T_1 \cdot T_0^{-1} \pmod m, \qquad c = (X_1 - a X_0) \pmod m$$
   ¡Con menos de 10 salidas se rompe un LCG aunque todo su código fuente sea secreto!

---

## 4. Registros de Desplazamiento con Retroalimentación Lineal (LFSR)

### 4.1. Funcionamiento
Un **LFSR** (*Linear Feedback Shift Register*) almacena un estado de $L$ bits $(b_{L-1}, \dots, b_1, b_0)$ y en cada ciclo desplaza todos los bits una posición, calculando el nuevo bit entrante como el `XOR` (suma en el cuerpo finito $\text{GF}(2)$) de un subconjunto de posiciones llamadas *taps* definidas por un polinomio primitivo de grado $L$:
$$b_{n+L} = \sum_{i=1}^{L} c_i b_{n+L-i} \pmod 2$$
Si el polinomio es primitivo en $\text{GF}(2)$, el período es $P = 2^L - 1$.

### 4.2. Vulnerabilidad Fatal: El Algoritmo de Berlekamp-Massey
Aunque un LFSR de $L = 128$ bits tiene un período gigantesco de $2^{128}-1$, es completamente lineal en $\text{GF}(2)$.
- El **Algoritmo de Berlekamp-Massey (1969)** demuestra que observando únicamente **$2L$ bits consecutivos de salida** (por ejemplo, $256$ bits para un LFSR de 128 bits), se puede reconstruir en tiempo polinomial $\mathcal{O}(L^2)$ tanto el estado interno completo como los coeficientes secretos del polinomio (*taps*), prediciendo el $100\%$ de los bits futuros.
