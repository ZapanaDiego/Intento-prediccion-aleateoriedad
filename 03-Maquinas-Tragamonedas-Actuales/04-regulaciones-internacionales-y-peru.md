# Regulaciones Técnicas Internacionales (GLI-11, Nevada, UK, Macao) y Marco Legal en el Perú (MINCETUR)

Como señaló Diego en el planteamiento del proyecto, los algoritmos y requisitos de seguridad de las máquinas tragamonedas varían según la jurisdicción y el país, pero convergen en un estándar técnico global de máxima exigencia: el estándar **GLI-11** de *Gaming Laboratories International*.

A continuación se detalla qué exigen exactamente las leyes y estándares técnicos para aprobar el **RNG** de una máquina tragamonedas en las jurisdicciones más estrictas del mundo y específicamente en el **Perú**.

---

## 1. El Estándar Mundial de Referencia: `GLI-11` (Gaming Devices in Casinos)

**Gaming Laboratories International (GLI)** es el laboratorio independiente de pruebas y certificación más grande del mundo (acreditado en más de 480 jurisdicciones, incluyendo Nevada, Nueva Jersey, Macao, Reino Unido y el **MINCETUR en el Perú**).

Su documento **GLI-11 (versión 3.0+)** dedica su Sección 3 y anexos matemáticos exclusivamente a los requisitos que debe cumplir el **Generador de Números Aleatorios (RNG)** para poder recibir un certificado de homologación:

### 1.1. Los 7 Mandamientos del RNG bajo GLI-11
1. **Confidencialidad y Auditoría de Código Fuente (*White-Box Inspection*):**
   El fabricante está obligado a entregar a GLI el **código fuente completo en C/C++ o ensamblador** del algoritmo RNG, sus funciones de sembrado (*seeding*), su bucle de fondo y sus funciones de escalado, junto con una herramienta de extracción que permita al laboratorio generar cientos de millones de números crudos y escalados para someterlos a baterías estadísticas (`DIEHARD`, `NIST SP 800-22`, `TestU01`, pruebas de Chi-cuadrado y correlación serial con un nivel de confianza del $99\%$).
2. **Impredecibilidad Criptográfica (*Cryptographic Unpredictability*):**
   Debe ser computacionalmente inviable predecir el siguiente resultado del RNG aun cuando un atacante tenga conocimiento completo del algoritmo, del hardware y de todo el historial de resultados anteriores.
3. **Ciclado Continuo en Segundo Plano (*Background Cycling*):**
   El RNG debe estar en ejecución continua mientras la máquina esté encendida, o bien utilizar una fuente de entropía física/criptográfica en tiempo real de modo que el estado del generador cambie constantemente entre partidas.
4. **Sembrado y Resiembra (*Seeding and Re-seeding*):**
   - El método de generación de semillas debe garantizar que dos máquinas idénticas encendidas al mismo tiempo **jamás produzcan la misma secuencia de resultados**.
   - Si la máquina se apaga y se vuelve a encender, el RNG no debe reiniciarse a una semilla fija de fábrica: debe restaurar su estado desde la memoria NVRAM y/o combinarlo con una nueva fuente de entropía física (reloj de alta resolución, jitter de hardware, TRNG).
5. **Escalado sin Sesgo (*Unbiased Scaling*):**
   Cuando el rango del número crudo del RNG ($[0, M-1]$) es mayor que el número de paradas del carrete virtual ($L_i$), el método de reducción (por ejemplo, muestreo por rechazo o *rejection sampling*) **no debe introducir ningún sesgo estadístico** a favor ni en contra de ninguna parada.
6. **Independencia Estricta de Cada Evento (*Event Independence*):**
   - Cada giro debe ser un evento estadísticamente independiente.
   - Está **terminantemente prohibido** que la máquina adapte o modifique las probabilidades del RNG en función de si la máquina viene pagando mucho ("caliente") o poco ("fría"). *El mito popular de que una máquina que no ha pagado en todo el día "está a punto de pagar" es ilegal por diseño bajo GLI-11.*
7. **Prohibición de Decisiones Secundarias y Casi Aciertos (*No Secondary Decisions / No Near-Miss Manipulation*):**
   Una vez que el jugador presiona *Spin* y el RNG selecciona las paradas de los carretes, ese resultado es definitivo. Si la combinación es perdedora, el software no puede reemplazarla por otra combinación perdedora que "se vea más cerca del premio mayor".

---

## 2. Comparativa de Regulaciones en las Jurisdicciones Más Complejas del Mundo

### 2.1. Estados Unidos — Nevada Gaming Control Board (NGCB Regulation 14 & Technical Standard 1)
- **Nivel de exigencia:** Histórico referente mundial para casinos físicos (Las Vegas).
- **Requisitos específicos de RNG (TS 1.040):**
  - Exige un nivel de confianza estadística del **$99\%$** en pruebas de distribución uniforme, independencia y corridas.
  - Exige que la elección de los símbolos esté determinada **única y exclusivamente por el RNG**, prohibiendo que el volumen de apuestas, la tarjeta de fidelidad del jugador (*Player's Club Card*) o la hora del día alteren las probabilidades de las tiras virtuales para una misma denominación.
  - Fija un **RTP mínimo legal del $75\%$** en el estado de Nevada (aunque por competencia de mercado en el Strip de Las Vegas los casinos operan entre el $88\%$ y el $95\%$).

### 2.2. Macao — DICJ (*Direcção de Inspecção e Coordenação de Jogos* — EGM Technical Standards)
- **Nivel de exigencia:** El mercado de mayor volumen financiero del mundo.
- **Requisitos específicos:**
  - Prohíbe explícitamente características de autopartida rápida o algoritmos de escalado con sesgo modular.
  - Exige trazabilidad total de las revisiones de hardware (placas PCB, versión de SMIB y hashes SHA de cada EPROM/Flash) y establece un **RTP mínimo legal del $85\%$** (y máximo del $98\%$).

### 2.3. Reino Unido — UK Gambling Commission (UKGC Remote & Gaming Machine Technical Standards)
- **Nivel de exigencia:** El regulador más estricto en auditoría de software y protección al jugador (tanto en máquinas físicas Categoría B1/B2/B3 como en slots online).
- **Requisitos específicos (RTS 7 — Generation of Random Outcomes):**
  - Exige que si un juego utiliza un PRNG, su semilla y resiembra provengan de fuentes de entropía impredecibles auditadas periódicamente.
  - Exige que la máquina registre un **historial auditable completo** que permita reconstruir exactamente qué número entregó el RNG y cómo se mapeó a la pantalla en caso de disputa de un jugador.
  - En años recientes impuso restricciones de diseño de interfaz: tiempo mínimo obligatorio entre giros (p. ej. $\ge 2.5\text{ segundos}$ en online), prohibición de celebrar como victoria premios menores a la apuesta total (*Losses Disguised as Wins*) y prohibición de la parada rápida manual (*slam stop*) que da al jugador una falsa ilusión de control sobre el RNG.

---

## 3. Regulación y Fiscalización en el Perú (MINCETUR / DGJCMT y Sistema SUCTR)

En el **Perú** (incluyendo todas las salas de tragamonedas formales que operan en **Arequipa**, Lima y el resto del país), la explotación de máquinas tragamonedas está estrictamente regulada por la **Ley N.º 27153** (*Ley que regula la explotación de los juegos de casino y máquinas tragamonedas*, y sus modificatorias como la Ley N.º 27796 y Ley N.º 28945, además de la reciente Ley N.º 31557 para juegos a distancia).

### 3.1. Autoridad Reguladora: MINCETUR — DGJCMT
La autoridad nacional competente es la **Dirección General de Juegos de Casino y Máquinas Tragamonedas (DGJCMT)**, dependiente del Viceministerio de Turismo del **MINCETUR**.

### 3.2. Requisitos Técnicos de las Máquinas Tragamonedas y sus RNGs en el Perú
Para que un modelo de máquina tragamonedas y su memoria de programa de juego puedan ingresar y operar legalmente en una sala peruana, deben cumplir con lo siguiente:

1. **Homologación y Registro Obligatorio mediante Laboratorios Autorizados:**
   - Ninguna máquina ni chip de juego (*memorias de solo lectura / programas de juego*) puede operar sin estar inscrito en el **Registro de Modelos de Máquinas Tragamonedas y Memorias de Solo Lectura Homologadas** de la DGJCMT.
   - Las pruebas de certificación del hardware y del **RNG** son realizadas por **Laboratorios de Certificación autorizados por el MINCETUR** (como **GLI — Gaming Laboratories International**, **BMM Testlabs** o **SIQ**), los cuales aplican los estándares equivalentes a **GLI-11** para certificar la aleatoriedad estadística, la impredecibilidad del RNG y la inviolabilidad del programa.
2. **Porcentaje de Retorno Mínimo Legal en el Perú ($\text{RTP} \ge 85\%$):**
   - El **Artículo 10.º de la Ley N.º 27153** establece por ley que toda máquina tragamonedas que opere en el Perú debe tener un **porcentaje de retorno al público (RTP teórico) no menor al $85.0\%$** calculado sobre el ciclo total del juego en su hoja técnica (*PAR Sheet*).
3. **Antigüedad y Reconstrucción de Máquinas:**
   - La normativa peruana regula estrictamente la importación, identificación con placa del fabricante y los códigos de registro otorgados por el MINCETUR para cada gabinete y para cada memoria de juego homologada.
4. **El Sistema Unificado de Control en Tiempo Real (`SUCTR` — MINCETUR / SUNAT):**
   - Todas las máquinas tragamonedas formales en el Perú deben estar interconectadas permanentemente mediante una tarjeta de interfaz de comunicaciones (tipo **SMIB** conectada al puerto **SAS** de la máquina) a un servidor local en la sala que transmite los contadores contables y eventos de seguridad al **SUCTR** (*Sistema Unificado de Control en Tiempo Real*), fiscalizado conjuntamente por el **MINCETUR** y la **SUNAT**.
   - **¿Qué hace y qué NO hace el SUCTR?**
     - El SUCTR **monitorea y audita en tiempo real** cada apuesta, cada premio pagado, la apertura de puertas de la máquina y el código hash/identificación de la memoria del juego para evitar la evasión del Impuesto a los Juegos de Máquinas Tragamonedas y detectar manipulaciones de software.
     - El SUCTR **NO genera los números aleatorios**: como las máquinas en el Perú son de **Clase III**, el **RNG reside dentro de la placa lógica blindada de cada máquina tragamonedas individual**.
5. **Inspectores de Campo del MINCETUR:**
   - Los inspectores de la DGJCMT realizan visitas inopinadas a las salas de juego portando dispositivos de verificación para comprobar que la firma criptográfica (*checksum / hash SHA / firma digital*) de las memorias EPROM/Flash instaladas en la caja lógica de cada máquina coincida bit a bit con el código certificado en la resolución directoral de homologación del MINCETUR.
