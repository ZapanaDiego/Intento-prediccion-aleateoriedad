# AGENTS.md — Guía Maestra y Hoja de Ruta del Proyecto de Investigación y Simulación de Aleatoriedad

> [!CAUTION]
> ## REGLA PRIMORDIAL E INAMOVIBLE (PRIORIDAD MÁXIMA — PROHIBIDO ELIMINAR)
> **Todo lo que se realice en este proyecto DEBE quedar registrado en el Historial de Cambios al final de este archivo (`AGENTS.md`).**
> - Se debe guardar y almacenar absolutamente **cualquier cambio, adición, edición, experimento, código, documento o ajuste** que se realice en el repositorio.
> - Ninguna tarea se considera terminada hasta que su entrada correspondiente haya sido agregada al historial con fecha, hora (hora de Arequipa, `America/Lima`), resumen detallado y rutas de archivos afectados.
> - **Esta regla es prioritaria, obligatoria y permanente: NO se puede eliminar, omitir ni debilitar bajo ninguna circunstancia.**

---

## 1. Identidad y Propósito del Proyecto

Este repositorio (`/home/diego/Proyectos/Intento-prediccion-aleateoriedad`) tiene como propósito **investigar a profundidad la naturaleza matemática, algorítmica, física y criptográfica de la aleatoriedad**, con especial énfasis en el funcionamiento interno de las **máquinas tragamonedas (Electronic Gaming Machines — EGMs)** y la pregunta científica central planteada por Diego:

> *¿Es la aleatoriedad computacional realmente predecible? ¿Hasta qué punto todo sistema determinista (y todo generador de números en software/hardware) puede predecirse si se conoce su estado interno o sus salidas?*

---

## 2. Fases de Trabajo y Evolución del Proyecto

El proyecto se divide en cuatro grandes etapas progresivas:

### Fase 1: Investigación Exhaustiva y Clasificación Documental (Estado: COMPLETADA)
Reunir, estructurar y clasificar toda la evidencia histórica, matemática, criptográfica y regulatoria en directorios temáticos con archivos `.md` detallados y enlaces verificables:
1. **Análisis de la fuente base (`00-Fuente-Base-y-Contexto`):** Desglose técnico del documento original (`La-aleatoriedad-es-una-mentira.Te-explico-por-que.md`, transcripción del documental de Veritasium) desde el Método de Monte Carlo en la ENIAC (Ulam y von Neumann) hasta los diamantes en Minecraft (Matthew Bolan), el sindicato de San Petersburgo y el faro cuántico del NIST.
2. **El Caso de Predicción de Tragamonedas (`01-Caso-Prediccion-Tragamonedas-Alex`):** Investigación forense y periodística sobre **"Alex" y el sindicato ruso de San Petersburgo**, los operativos de campo (Murat Bliev, Igor Lavrenov, Yevgeniy Nazarov, Ivan Gudalov), el incidente del casino *Lumière Place* (St. Louis, Missouri, 2014), la ingeniería inversa tras la prohibición de casinos en Rusia (2009), el hardware/software vulnerado (**Aristocrat Mark VI**, **Novomatic Coolfire**, placas **SMIB**), la sincronización temporal de $\sim 250\text{ ms}$ mediante vibración en iPhone y otros casos históricos (Ronald Dale Harris, Tommy Glenn Carmichael).
3. **Taxonomía y Algoritmos de Aleatoriedad (`02-Algoritmos-de-Aleatoriedad`):** Estudio matemático y criptográfico de todas las familias de generadores:
   - **PRNGs clásicos e históricos:** *Middle-Square* (von Neumann), **LCG** (*Linear Congruential Generator*, teorema de Marsaglia e hiperplanos en `RANDU`, `java.util.Random` de 48 bits), LFSR.
   - **PRNGs modernos no criptográficos:** **Mersenne Twister (`MT19937`)** (matriz de estado de 624 palabras de 32 bits, *twist*, *tempering* e inversión algebraica tras 624 salidas), **Xorshift / Xoshiro256\*\***, **PCG** (*Permuted Congruential Generator*).
   - **CSPRNGs (Criptográficamente Seguros):** **ChaCha20-DRBG**, **Fortuna**, estándar **NIST SP 800-90A** (`CTR_DRBG` con AES, `Hash_DRBG`, `HMAC_DRBG`), Blum Blum Shub (BBS) y el criterio de resistencia a compromiso de estado (*backtracking* y *prediction resistance*).
   - **TRNGs y QRNGs (Aleatoriedad Física y Cuántica):** Ruido térmico (Johnson-Nyquist), efecto túnel y avalancha en diodos Zener, *clock jitter* (`RDRAND`/`RDSEED`), caos macroscópico (**Cloudflare LavaRand**), y generación cuántica certificada por desigualdades de Bell (**NIST / CURBy** en `random.colorado.edu`) junto con extractores de entropía (von Neumann, Trevisan, Toeplitz).
   - **Baterías de pruebas estadísticas y criptoanálisis:** NIST SP 800-22, Dieharder, TestU01 (*SmallCrush*, *Crush*, *BigCrush*), PractRand, reducción de retículos (LLL) y resolución SAT/SMT (Z3).
4. **Arquitectura y Algoritmos en Máquinas Tragamonedas Actuales (`03-Maquinas-Tragamonedas-Actuales`):**
   - **Hardware interno de un EGM:** Unidad lógica blindada (*Logic Box*), procesadores embebidos (desde Motorola 68000 / ColdFire hasta x86/ARM industriales de Quixant y Advantech), memorias EPROM/Flash verificadas con firmas SHA-256/RSA, TPM, sensores de intrusión y placas **SMIB** (*Slot Machine Interface Board*) con protocolo **SAS** (*Slot Accounting System*).
   - **Ciclo del RNG, Carretes Virtuales y Hojas PAR:** Patente de Inge Telnaes (1984), desacoplamiento entre carrete visual y tira virtual ponderada (*Virtual Reel Strip*), bucle de *background cycling* a miles de Hertz, escalado sin sesgo (*Rejection Sampling* vs sesgo modular), cálculo exacto de **RTP** (*Return to Player*), frecuencia de acierto (*Hit Frequency*) e índice de volatilidad.
   - **Arquitecturas de fabricantes líderes:** **Aristocrat** (Mark VI $\rightarrow$ Viridian / Helix / MarsX, mecánica *Reel Power*), **IGT** (S2000 $\rightarrow$ AVP / Ascent / Peak, *Game King*), **Novomatic** (Coolfire I/II $\rightarrow$ Impera / Novo Line) y **Light & Wonder** (Bally/WMS).
   - **Diferencia entre Clase II y Clase III:** *Standalone PRNG* (Vegas-style) vs *Central Determinant Electronic Bingo* y Terminales de Lotería de Video (VLT).
   - **Regulaciones internacionales y en Perú:** Estándar técnico **GLI-11** (*Gaming Laboratories International*), **Nevada Gaming Control Board (NGCB)**, **UK Gambling Commission (UKGC)**, **DICJ de Macao** y el marco normativo peruano del **MINCETUR / DGJCMT** (homologación, laboratorios autorizados y sistema **SUCTR**).

---

### Fase 2: Experimentos Simples de Predicción (Próxima Etapa)
Construir scripts locales didácticos y reproducibles para demostrar matemáticamente cómo se predice un PRNG débil:
- **Experimento 2.1:** Implementación y colapso en bucles del método *Middle-Square* de 4 y 8 dígitos (reproduciendo las 8 trampas de von Neumann).
- **Experimento 2.2:** Implementación de un **LCG** (`RANDU` y `java.util.Random` de 48 bits), visualización 3D de los 15 hiperplanos de Marsaglia y script de ataque que recupera la semilla completa de 48 bits observando únicamente 2 salidas consecutivas de 32 bits.

### Fase 3: Criptoanálisis de Generadores Complejos (Etapa Intermedia)
- **Experimento 3.1 (Ataque al Mersenne Twister `MT19937`):** Implementar la inversión bit a bit de la función de *tempering* ($y \oplus (y \gg 11)$, etc.) para clonar el vector de estado interno de 624 enteros de 32 bits y predecir con un $100\%$ de exactitud todos los giros subsiguientes.
- **Experimento 3.2 (Ataque de Sincronización Temporal / Reloj):** Simular un PRNG sembrado con `timestamp` o contadores de microsegundos (vulnerabilidad tipo Aristocrat Mark VI) y recuperar la fase del ciclo a partir de una ventana de resultados observados.
- **Experimento 3.3 (Evaluación de CSPRNG):** Demostrar experimentalmente por qué el mismo ataque algebraico o de estado falla por completo frente a `ChaCha20` o `AES-CTR_DRBG` con *re-seeding* entrópico.

### Fase 4: Simulación Integral de una Máquina Tragamonedas en Local (Objetivo Final)
Construir un simulador modular completo de una máquina tragamonedas en local con:
1. **Motor Matemático (PAR Sheet configurable):** Tiras de carretes virtuales (*Virtual Reel Strips*), tabla de pagos (*Paytable*), cálculo analítico y por Monte Carlo del RTP y volatilidad.
2. **Módulo RNG Intercambiable:** Selector de motor entre:
   - Modo Vulnerable A: `LCG` (48 bits).
   - Modo Vulnerable B: `MT19937` o PRNG cíclico dependiente de tiempo (*Background Cycling* a frecuencia fija, emulando una máquina legacy de los años 2000).
   - Modo Seguro C: `CSPRNG` moderno conforme a **GLI-11** (con inyección continua de entropía del sistema y *Rejection Sampling*).
3. **Agente Predictor ("Modo Auditor / Alex"):** Un proceso separado que únicamente observa los símbolos finales de la pantalla (como si grabara video de los giros), reconstruye o sincroniza el estado interno cuando la máquina opera en Modo A o B, y emite una señal de disparo (*trigger* con compensación de latencia humana de $250\text{ ms}$) para demostrar cuándo es posible predecir el lanzamiento y por qué el Modo C neutraliza el ataque.

---

## 3. Estructura de Directorios del Repositorio

Toda la documentación de investigación está clasificada temáticamente en Markdown (`.md`):

```text
/home/diego/Proyectos/Intento-prediccion-aleateoriedad/
├── AGENTS.md                                      # Esta guía maestra, objetivos y arquitectura del proyecto
├── README.md                                      # Índice general navegable y síntesis ejecutiva de la investigación
├── La-aleatoriedad-es-una-mentira.Te-explico-por-que.md  # Transcripción original de referencia proporcionada por Diego
│
├── 00-Fuente-Base-y-Contexto/
│   └── analisis-video-veritasium.md               # Desglose técnico, cronológico y matemático del video base
│
├── 01-Caso-Prediccion-Tragamonedas-Alex/
│   ├── 01-cronologia-y-operacion-lumiere.md       # El golpe en Lumière Place (2014), arrestos del FBI y red global
│   ├── 02-ingenieria-inversa-y-aristocrat-mk6.md  # Desmontaje en San Petersburgo, hardware Mark VI / SMIB y fallos PRNG
│   ├── 03-arquitectura-ataque-sincronizacion.md   # Pipeline técnico: grabación, servidor, latencia de 250ms y vibración
│   ├── 04-otros-casos-historicos-hackeo-slots.md  # Ronald Dale Harris (NGCB EPROMs), Tommy Carmichael y otros casos
│   └── 05-fuentes-y-enlaces-caso-alex.md          # Hemeroteca, expedientes judiciales (DOJ) y enlaces de referencia
│
├── 02-Algoritmos-de-Aleatoriedad/
│   ├── 01-taxonomia-general-aleatoriedad.md       # Clasificación: Determinismo, Caos, PRNG, CSPRNG, TRNG y QRNG
│   ├── 02-prng-clasicos-y-lineales.md             # Middle-Square, LCG (RANDU, Java 48-bit, Minecraft) y LFSR
│   ├── 03-prng-modernos-no-criptograficos.md      # Mersenne Twister (MT19937), Xorshift, Xoshiro256** y familia PCG
│   ├── 04-csprng-criptograficamente-seguros.md    # ChaCha20, Fortuna, NIST SP 800-90A (AES-CTR/HMAC DRBG) y BBS
│   ├── 05-trng-fisicos-y-qrng-cuanticos.md        # Ruido térmico, RDRAND, LavaRand, Test de Bell (NIST CURBy) y extractores
│   ├── 06-pruebas-estadisticas-y-criptoanalisis.md# Dieharder, TestU01, NIST 800-22 y técnicas para romper PRNGs (Z3, LLL)
│   └── 07-referencias-y-enlaces-algoritmos.md     # Papers académicos, repositorios y enlaces técnicos verificados
│
├── 03-Maquinas-Tragamonedas-Actuales/
│   ├── 01-arquitectura-interna-y-hardware-egm.md  # Logic box, CPU, EPROM/Flash, TPM, SMIB y protocolo SAS
│   ├── 02-funcionamiento-rng-carretes-y-par.md    # Background cycling, Virtual Reels (Telnaes), PAR Sheets, RTP y escalado
│   ├── 03-algoritmos-por-fabricante-y-clase.md    # Aristocrat, IGT, Novomatic, Clase II (Bingo central) vs Clase III
│   ├── 04-regulaciones-internacionales-y-peru.md  # Estándar GLI-11, Nevada NGCB, UKGC, Macao DICJ y Perú (MINCETUR/SUCTR)
│   └── 05-referencias-y-enlaces-tragamonedas.md   # Estándares oficiales, patentes y documentación técnica
│
└── 04-Hoja-de-Ruta-Simulacion-Local/
    └── diseno-arquitectura-simulador.md           # Especificación técnica de los laboratorios y simulador EGM de las Fases 2-4
```

---

## 4. Reglas Operativas para Agentes en este Repositorio

1. **Historial Obligatorio e Inamovible (Prioridad Máxima):** Registrar en la Sección 5 (*Historial de Cambios*) de este `AGENTS.md` absolutamente todo lo que se haga o agregue en el proyecto, sin excepción. Esta regla no puede eliminarse.
2. **Rigor Matemático y Técnico:** Toda afirmación sobre un generador de números aleatorios debe estar respaldada por su formulación matemática exacta (relación de recurrencia, tamaño de estado en bits, período y complejidad de inversión).
3. **Organización Documental:** Cada nuevo hallazgo, experimento o código debe registrarse en su directorio correspondiente y enlazarse en `README.md`.
4. **Ética y Enfoque Científico:** Todo el trabajo de criptoanálisis y simulación tiene un propósito estrictamente **académico, educativo y de auditoría de seguridad en local**, orientado a demostrar por qué los algoritmos no criptográficos fallan y cómo los estándares modernos (CSPRNG + entropía física) protegen la integridad de los sistemas.
5. **Seguridad de Archivos:** Nunca eliminar archivos ni directorios sin permiso explícito de Diego, respetando siempre las reglas globales de Carlos.

---

## 5. Historial de Cambios y Registro de Actividades (Log Obligatorio)

| Fecha y Hora (`America/Lima`) | Tipo | Descripción detallada de lo realizado | Archivos / Rutas afectadas |
| :--- | :--- | :--- | :--- |
| **2026-11-30 19:00 -05** | Investigación / Estructura inicial | Lectura y análisis de la transcripción base (`La-aleatoriedad-es-una-mentira.Te-explico-por-que.md`). Investigación exhaustiva y creación de la Fase 1 completa: caso ruso de predicción de tragamonedas (Alex / Lumière Place / Aristocrat Mark VI), taxonomía y criptoanálisis de algoritmos de aleatoriedad (Middle-Square, LCG, LFSR, MT19937, Xorshift/Xoshiro, PCG, CSPRNG, TRNG, QRNG), arquitectura y regulación de tragamonedas actuales (GLI-11, NGCB, UKGC, DICJ, MINCETUR/SUCTR Perú) y diseño del simulador local. | `AGENTS.md`, `README.md`, `00-Fuente-Base-y-Contexto/*` (1 archivo), `01-Caso-Prediccion-Tragamonedas-Alex/*` (5 archivos), `02-Algoritmos-de-Aleatoriedad/*` (7 archivos), `03-Maquinas-Tragamonedas-Actuales/*` (5 archivos), `04-Hoja-de-Ruta-Simulacion-Local/*` (1 archivo). |
| **2026-11-30 19:28 -05** | Regla prioritaria / Historial | Se agregó la **Regla Primordial e Inamovible (Prioridad Máxima)** en la parte superior y en la Sección 4 de `AGENTS.md`, exigiendo registrar absolutamente cualquier cambio o adición en el proyecto, y se creó la Sección 5 (*Historial de Cambios y Registro de Actividades*) con el registro retroactivo inicial. | `AGENTS.md` |
| **2026-11-30 19:31 -05** | Git / Conexión GitHub | Conexión del repositorio local con GitHub (`https://github.com/ZapanaDiego/Intento-prediccion-aleateoriedad.git`). Se omitió el `echo "# ..." >> README.md` para no duplicar el título existente. Se ejecutó `git init`, `git add` de los 22 archivos (README, AGENTS, transcripción base y directorios 00-04), `commit -m "first commit"`, `branch -M main` y `remote add origin`. El `push -u origin main` quedó pendiente por falta de autenticación HTTPS (sin credential helper / PAT). Repositorio remoto verificado como existente y vacío. | `AGENTS.md`, `.git/`, `README.md` (sin modificar), 22 archivos en staging inicial |
| **2026-11-30 19:32 -05** | Git / Push exitoso vía SSH | Cambio de remoto HTTPS a SSH (`git@github.com:ZapanaDiego/Intento-prediccion-aleateoriedad.git`) por elección del usuario. Se omitieron `echo >> README.md`, `git init` y `git add README.md` aislado por ya estar completados. Verificación SSH exitosa (`Hi ZapanaDiego!`). Ejecución de `git remote set-url origin <ssh>` y `git push -u origin main` con resultado `new branch main -> main`. Repo local sincronizado: `main...origin/main` (2 commits). | `AGENTS.md`, `.git/config` (remote origin SSH) |
