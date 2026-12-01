# Diseño y Arquitectura del Simulador Local de Máquina Tragamonedas y Laboratorio de Predicción

Este documento traduce toda nuestra investigación de la **Fase 1** en el plano de ingeniería para las **Fases 2, 3 y 4** del proyecto: construir laboratorios progresivos de predicción y, finalmente, una **simulación local completa de una máquina tragamonedas (EGM)** junto con un **módulo predictor ("Agente Alex")**.

---

## 1. Progresión Pedagógica y Técnica (De lo Sencillo a lo Complejo)

Tal como definió Diego al inicio del proyecto (*"primero vamos a hacer cosas sencillas, vamos a hacer después cosas más complejas y por último la simulación total"*), la implementación seguirá tres escalones modulares:

### Escalón 1: Laboratorio de Generadores Básicos (Fase 2)
1. **`lab01_middle_square.py`:**
   - Implementa el algoritmo de John von Neumann de 4 y 8 dígitos.
   - Traza automáticamente el grafo dirigido de las $10,000$ semillas de 4 dígitos para demostrar que el $100\%$ de las semillas colapsa en exactamente **8 trampas cíclicas** (con `4100 -> 8100 -> 6100 -> 2100` atrapando al $\sim 67\%$).
2. **`lab02_lcg_hyperplanes_and_crack.py`:**
   - **Parte A (`RANDU`):** Genera ternas $(X_n, X_{n+1}, X_{n+2})$ con $X_{n+1} = 65539 X_n \bmod 2^{31}$ y grafica los 15 hiperplanos de Marsaglia.
   - **Parte B (Ataque a `java.util.Random` / Minecraft):** Recibe únicamente **2 salidas consecutivas de 32 bits**, realiza la búsqueda sobre los $2^{16} = 65,536$ estados ocultos en menos de $1\text{ ms}$, recupera la semilla completa de 48 bits y predice con $100\%$ de acierto las siguientes 1,000 salidas.
   - **Parte C (Ataque Ciego de Boyar):** Recibe 8 salidas de un LCG cuyos parámetros $(a, c, m)$ son desconocidos y los deduce mediante máximos comunes divisores ($\gcd$) e inversos modulares.

---

### Escalón 2: Criptoanálisis de Generadores Complejos (Fase 3)
1. **`lab03_mersenne_twister_cloner.py`:**
   - Implementa `MT19937` desde cero y su inversor algebraico bit a bit `untemper()`.
   - Observa 624 salidas de 32 bits, reconstruye el arreglo interno `MT[0..623]` y predice el $100\%$ de los números futuros del generador nativo `random` de Python.
2. **`lab04_xorshift_z3_cracker.py`:**
   - Modela simbólicamente `XorShift128+` / `Xoshiro256**` para recuperar su estado interno a partir de unas pocas salidas truncadas o escaladas.
3. **`lab05_time_seeded_slot_prng_attack.py`:**
   - Simula el escenario exacto de las máquinas legacy (tipo **Aristocrat Mark VI**): un PRNG inicializado con una semilla acotada (como el contador de tiempo de arranque) que avanza a frecuencia constante. Demuestra cómo con solo **15 a 20 giros de carretes** (viendo únicamente los índices de parada $P_1 \dots P_5$ y los intervalos de tiempo $\Delta t_k$) se sincroniza el estado completo sin necesitar 624 salidas.

---

### Escalón 3: Simulación Total de la Máquina Tragamonedas y el Sistema de Predicción (Fase 4)

Construiremos una arquitectura cliente-servidor o multiproceso en local compuesta por dos entidades independientes que solo interactúan a través de la pantalla visual y el botón **Spin** (exactamente como en el casino *Lumière Place*):

```
+===========================================================================+
|                1. SIMULADOR DE MÁQUINA TRAGAMONEDAS (EGM)                 |
|                                                                           |
|  [Reloj de Fondo (Background Cycling: 60 Hz / 200 Hz / 1000 Hz)]          |
|         │                                                                 |
|         ▼                                                                 |
|  [Motor RNG Seleccionable]                                                |
|    ├── Modo 1 (Vulnerable - Nivel Básico): LCG de 48 bits                 |
|    ├── Modo 2 (Vulnerable - Caso Alex): MT19937 / PRNG con Time-Seed      |
|    └── Modo 3 (Seguro - Estándar GLI-11): CSPRNG (ChaCha20 / AES-CTR)     |
|        + Resiembra continua con entropía del SO (os.urandom)              |
|         │                                                                 |
|         ▼ (Al recibir evento "SPIN" en el instante t_press)               |
|  [Escalador Sin Sesgo (Rejection Sampling)]                               |
|         │                                                                 |
|         ▼                                                                 |
|  [Mapeo de 5 Carretes Virtuales (PAR Sheet configurable: RTP ~92%)]       |
|         │                                                                 |
|         ▼                                                                 |
|  [Evaluador de Líneas / Scatters / Free Spins + Contabilidad NVRAM/SAS]   |
+====================================+======================================+
                                     │
         Canal Óptico Simulado       │       Canal Mecánico Simulado
    (Solo ve símbolos en pantalla    │   (Envía pulso "SPIN" tras vibración
      y timestamp del fotograma)     │    + latencia humana ~250ms ± σ)
                                     ▼
+===========================================================================+
|                2. AGENTE PREDICTOR ("SERVIDOR DE ALEX")                   |
|                                                                           |
|  1. Fase de Escaneo: Observa N=20 giros normales y registra (P1..P5, t_k) |
|  2. Fase de Sincronización:                                               |
|     - En Modo 1 y Modo 2: Reconstruye el estado S(t) en segundos.         |
|     - En Modo 3 (CSPRNG GLI-11): Falla en sincronizar (demostración       |
|       experimental de seguridad criptográfica).                           |
|  3. Fase de Proyección y Disparo Háptico:                                 |
|     - Simula los próximos 60 segundos del bucle de fondo.                 |
|     - Localiza los instantes t_win donde el pago >= umbral objetivo.      |
|     - Dispara la alerta de vibración en t_vibrate = t_win - 250 ms.       |
+===========================================================================+
```

---

## 2. Especificación Matemática de la Hoja PAR (*PAR Sheet*) de Nuestro Simulador

Para que nuestra máquina tragamonedas simulada sea 100% realista, utilizaremos una arquitectura de **5 carretes $\times$ 3 filas** inspirada en los gabinetes **Aristocrat Mark VI** (*Pelican Pete* / *50 Lions*):

1. **Longitud de las 5 Tiras Virtuales ($L_1, L_2, L_3, L_4, L_5$):**
   - Cada tira virtual tendrá entre $64$ y $128$ paradas, con una secuencia fija de símbolos definida en un archivo JSON/Markdown auditable (`par_sheet.json`).
   - Ciclo total del juego: $N_{\text{ciclo}} = 64^5 = 1,073,741,824$ combinaciones posibles (más de mil millones de combinaciones).
2. **Símbolos y Pesos:**
   - `WILD` (Comodín): Peso bajo (1–2 por tira en carretes 2, 3, 4, 5).
   - `SCATTER` (Activador de Bono / Giros Gratis): 2–3 por tira.
   - `JACKPOT_777` / `DIAMANTE` (Símbolos altos): 2–4 por tira.
   - `CAMPANA` / `SANDIA` (Símbolos medios): 6–8 por tira.
   - `A`, `K`, `Q`, `J`, `10` (Símbolos bajos de relleno): 8–12 por tira cada uno.
3. **Métricas Verificables por Simulación de Monte Carlo:**
   - El simulador incluirá un **Auditor GLI-11 en local** que calculará analíticamente el **RTP exacto** (por ejemplo, $92.45\%$), la **Hit Frequency** ($\sim 31\%$) y el **Índice de Volatilidad ($VI$)**, y luego correrá $10,000,000$ de giros por el Método de Monte Carlo para comprobar que el RTP empírico converge al RTP teórico, y cómo se dispara por encima del **$300\%$** cuando se activa el predictor de Alex en los Modos 1 y 2.
