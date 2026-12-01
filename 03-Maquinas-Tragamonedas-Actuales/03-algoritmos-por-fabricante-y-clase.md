# Algoritmos y Arquitecturas por Fabricante y Clase de Máquina (Clase II vs. Clase III)

No todas las máquinas que parecen una tragamonedas por fuera funcionan con el mismo tipo de algoritmo o arquitectura de red por dentro. En la industria mundial existen **tres arquitecturas lógicas radicalmente distintas** (**Clase III**, **Clase II** y **VLT / HHR**), además de filosofías específicas en cada gran fabricante (**Aristocrat**, **IGT**, **Novomatic** y **Light & Wonder**).

---

## 1. Las Tres Arquitecturas Globales: Clase III vs. Clase II vs. VLT

| Característica | Clase III (*Vegas-Style Standalone EGM*) | Clase II (*Central Determinant Electronic Bingo*) | VLT (*Video Lottery Terminal*) / Lotería Electrónica |
| :--- | :--- | :--- | :--- |
| **Dónde opera** | Casinos comerciales de Las Vegas, Atlantic City, Macao, Europa y **todos los casinos y salas autorizadas en el Perú (MINCETUR)**. | Casinos tribales en EE. UU. (bajo la ley federal *IGRA* de 1988 sin pacto estatal de Clase III). | Bares, hipódromos y loterías estatales (Canadá, Italia VLT, Nueva York, Oregón). |
| **¿Dónde reside el RNG?** | **Dentro de cada máquina individual** (en la placa lógica blindada). | **En un servidor central** que realiza un sorteo de bingo multijugador entre máquinas conectadas. | **En un servidor central de lotería estatal**, que reparte boletos electrónicos de un mazo finito (*finite pool*). |
| **¿Cómo se decide el giro?** | El RNG interno de la máquina genera $K$ números independientes en el milisegundo en que se pulsa *Spin* y los mapea a las tiras de carretes virtuales. | Al pulsar *Spin*, la máquina compra un cartón de bingo de $5 \times 5$, se une a una partida ultrarrápida con otros jugadores, el servidor extrae bolas de bingo y el premio ganado según el patrón de bingo se **disfraza visualmente** con una animación de carretes que coincide con ese monto. | El servidor central extrae el siguiente "boleto raspa y gana" digital de una serie pregenerada y la terminal dibuja los carretes correspondientes a ese premio. |
| **Independencia estadística** | **100% independiente (con reemplazo).** La probabilidad de sacar el Jackpot es exactamente la misma en cada giro, incluso si acaba de salir hace 10 segundos. | Depende del sorteo de bingo en red (jugador contra jugador por los patrones de la ronda). | **Sin reemplazo dentro del mazo activo:** si ya salieron todos los premios mayores del lote actual de boletos digitales, no puede salir otro hasta que se abra el siguiente lote. |
| **Implicación para Ataques de Predicción** | Si el RNG local es un PRNG débil (como en el caso de Alex con Aristocrat MK6), el estado local de esa máquina puede sincronizarse midiendo sus giros. | **Imposible de atacar con el método de Alex en la máquina local**, porque los carretes son solo una animación *post-facto* de un bingo jugado en el servidor central con tiempos de emparejamiento variables entre múltiples jugadores. | **Imposible de atacar por timing local**, porque el resultado proviene de una cola secuencial en un servidor remoto cifrado. |

> **Variante Adicional: Máquinas HHR (*Historical Horse Racing*)**  
> Utilizadas en hipódromos de EE. UU. (como Kentucky o Virginia): no usan un RNG para los carretes, sino que seleccionan al azar **3 carreras de caballos reales históricas** de una base de datos de decenas de miles de carreras corridas en el pasado (ocultando los nombres de los caballos). El resultado del orden de llegada real de los caballos (`1.º, 2.º, 3.º`) determina el pago conforme a un pozo mutuo (*pari-mutuel*) y luego la pantalla reproduce una animación de carretes de tragamonedas que entrega exactamente ese premio.

---

## 2. Evolución de los Algoritmos RNG en los Grandes Fabricantes (Clase III)

En las máquinas **Clase III** (que son las estándar en los casinos de Las Vegas, Macao y el Perú, y las que simularemos en nuestro proyecto), la arquitectura del RNG evolucionó en tres generaciones bien definidas:

### Generación 1 (1980–1995): LCGs y Registros de Desplazamiento Lineales (LFSRs) de 16 a 32 bits
- **Contexto:** Procesadores de 8 y 16 bits (`Intel 8051`, `Motorola 6809`, `68000`) con apenas unos pocos Kilobytes de RAM.
- **Algoritmos:** Generadores Lineales Congruenciales (**LCG**), generadores de Fibonacci retardado (*Lagged Fibonacci*) o combinaciones de dos **LFSRs** / generadores `KISS` de George Marsaglia.
- **Vulnerabilidad:** Períodos cortos ($2^{32}$), estados internos diminutos (4 a 16 bytes) y alta vulnerabilidad a ataques desde adentro si se conocía el código fuente (como demostró **Ronald Dale Harris** en 1995).

### Generación 2 (1996–2010): Mersenne Twister (`MT19937`) y PRNGs de Gran Período sin Criptografía
- **Contexto:** Transición a video-slots de 32 bits (**Aristocrat Mark VI**, **Novomatic Coolfire I/II**, **IGT AVP inicial**).
- **Por qué la industria adoptó `MT19937` y variantes similares:**
  - En los años 90 y 2000, las regulaciones de los laboratorios exigían principalmente dos cosas: **que el período fuera astronómicamente largo** (para que nunca se repitiera durante la vida útil de la máquina) y **que pasara las pruebas estadísticas de uniformidad (Chi-cuadrado, Diehard)**.
  - El **Mersenne Twister (`MT19937`)** (publicado en 1997) parecía el candidato perfecto para los ingenieros de software de casinos: era rápido, libre de patentes, pasaba las pruebas de equidistribución en 623 dimensiones y tenía un período de $2^{19937}-1$.
- **El Error Conceptual que Descubrió Alex:**
  - Los ingenieros de tragamonedas confundieron **calidad estadística** con **impredecibilidad criptográfica**.
  - Al combinar un PRNG no criptográfico (o con un sembrado dependiente del reloj del sistema de 32 bits) con un bucle de fondo (*background cycling*) de frecuencia fija sin inyección continua de entropía física, permitieron que cualquier persona que volcara las EPROMs pudiera sincronizar su propio simulador con la máquina del casino.

### Generación 3 (2011–Presente): CSPRNGs + Entropía Física Continua (Post-Caso Alex)
Tras el impacto global del sindicato de San Petersburgo, los principales fabricantes y los estándares como **GLI-11 v3.0+** y **NGCB Technical Standard 1** blindaron sus generadores:

#### 2.1. Aristocrat Leisure (Plataformas *Viridian*, *Helix*, *MarsX*, *Baron*)
- **Abandono total de la arquitectura MK6:** Las plataformas actuales corren sobre sistemas embebidos x86-64 seguros con arranque verificado criptográficamente.
- **Arquitectura RNG actual:** Utilizan generadores deterministas criptográficamente seguros (**CSPRNGs / DRBGs** basados en primitivas como **SHA-256 / AES-CTR**, alineados con **NIST SP 800-90A**) combinados con **resiembra continua (*continuous re-seeding*)** alimentada por fuentes de entropía de hardware (`RDSEED` de la CPU, fluctuaciones de temporizadores de alta frecuencia en nanosegundos e interrupciones de periféricos).
- **Particularidad matemática (*Reel Power*):** En lugar de líneas de pago clásicas, Aristocrat popularizó el sistema de $243$, $1024$ o $3125$ formas de ganar (*Ways to Win*) y carretes dinámicos con tiras virtuales cambiantes entre el juego base y las rondas de bonificación (*Hold & Spin* en juegos como *Dragon Link* y *Lightning Link*). En los bonos tipo *Hold & Spin*, cada celda individual de la matriz de $5 \times 3$ actúa como un mini-carrete independiente que realiza su propia llamada al RNG contra una tabla de pesos específica para premios y *Jackpots* (*Mini, Minor, Major, Grand*).

#### 2.2. IGT — International Game Technology (Plataformas *AVP*, *Ascent*, *PeakSlant*, *CrystalCurve*)
- **Herencia de la patente Telnaes:** En sus máquinas de rodillos mecánicos motorizados (*Stepper Slots*, como *Megabucks*, *Wheel of Fortune* o *Double Diamond*), el RNG criptográfico selecciona primero la parada en la tira virtual en RAM, la traduce a la posición física de la rueda mediante la tabla de Telnaes y luego envía el número exacto de micropasos al **motor paso a paso (*stepper motor*)**, verificando mediante un codificador óptico (*optical encoder*) en el eje del carrete que la rueda física realmente se detuvo en el símbolo ordenado por el RNG.
- **Arquitectura RNG:** Implementa un servicio centralizado del sistema operativo del gabinete (*RNG Daemon*) basado en CSPRNG con recolección continua de entropía del kernel (eventos de bus PCIe, jitter de reloj de CPU e intervalos en nanosegundos de la interfaz táctil y SAS), aislando el motor matemático del motor gráfico.

#### 2.3. Novomatic (Plataformas *Coolfire II-s*, *Impera Line HD*, *Novo Line Interactive*)
- **Evolución desde Coolfire I:** Tras las vulnerabilidades en las placas antiguas *Coolfire I* basadas en EPROMs y ColdFire, Novomatic migró a plataformas basadas en Linux embebido con módulos criptográficos de hardware (**TPM / Crypto-chips**) en la placa lógica.
- **Particularidad matemática:** Famosos por modelos matemáticos de **alta volatilidad** (*Book of Ra Deluxe*, *Lucky Lady's Charm*). En *Book of Ra*, cuando el RNG base detiene 3 o más símbolos *Scatter* (el Libro), el software realiza una llamada secundaria independiente al RNG para sortear cuál de los 9 símbolos regulares se convertirá en el "Símbolo Especial Expandible" durante los 10 giros gratis, cambiando dinámicamente la esperanza matemática de la ronda de bono según el símbolo sorteado.

---

## 3. ¿Es Posible Predecir una Máquina Tragamonedas Actual de Generación 3?

Desde el punto de vista estrictamente científico y criptográfico:

1. **Si la máquina es de Generación 3 (CSPRNG + TRNG bien implementado bajo GLI-11 actual):**
   - **No es predecible mediante observación de giros en pantalla.**
   - Incluso si un atacante tuviera el código fuente completo de la máquina y grabara $1,000,000$ de giros consecutivos en video:
     - **Barrera 1 (Criptográfica):** Recuperar el estado interno de 256 bits de `AES-CTR_DRBG`, `HMAC-SHA256` o `ChaCha20` a partir de las salidas requiere del orden de $2^{256}$ operaciones, lo cual es física y termodinámicamente imposible.
     - **Barrera 2 (Física / Entrópica):** Incluso si por un milagro o un fallo de memoria el atacante conociera el estado exacto del CSPRNG en el minuto $t=0$, la máquina inyecta continuamente nueva entropía física del hardware (ruido térmico / jitter de osciladores de anillo en el chip) cada pocos milisegundos o en cada interacción, **destruyendo la correlación temporal** entre el estado actual y el estado de 1 minuto después.
2. **¿Cuándo SÍ sigue siendo predecible una máquina hoy en día?**
   - **Caso A (Máquinas Legacy aún en operación):** En salas de juego pequeñas o mercados menos actualizados donde todavía operan gabinetes fabricados en los años 2000 (Generación 2: Aristocrat MK6, Novomatic Coolfire I, clones o placas multijuego no homologadas).
   - **Caso B (Fallos de implementación en el sembrado o en el TRNG):** Si un fabricante programa un CSPRNG excelente (como AES o SHA-256), pero **comete un error al inicializar la semilla** (por ejemplo, lee solo un reloj en milisegundos de 32 bits al arrancar y olvida activar la resiembra continua desde el TRNG físico), el CSPRNG más fuerte del mundo se degrada instantáneamente a un espacio de búsqueda de solo $2^{32}$ semillas, volviendo a ser 100% vulnerable al ataque de Alex.
   - **Caso C (Máquinas con estado persistente de juego o *Advantage Play*):** Muchas tragamonedas modernas tienen mecánicas de "acumulación visual" o contadores progresivos (*Must-Hit-By Jackpots*, comodines que se quedan fijos durante 10 giros como en *Scarab* de IGT, o medidores de bonos). Aquí no se predice el RNG, sino que en ciertos estados visibles dejados por un jugador anterior, el **RTP matemático de los siguientes giros supera el $100\%$**, lo que es explotado legalmente por jugadores profesionales (*Advantage Players* o *Slot Hustlers*).
