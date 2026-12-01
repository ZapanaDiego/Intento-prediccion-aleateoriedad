# Otros Casos Históricos de Predicción y Manipulación de Máquinas Tragamonedas

Para contextualizar el caso de **Alex y el sindicato de San Petersburgo**, es fundamental estudiar los otros grandes casos documentados en los que ingenieros, reguladores corruptos o técnicos explotaron las máquinas tragamonedas. La evolución de estos casos muestra cómo la industria pasó de vulnerabilidades **mecánicas y ópticas** a vulnerabilidades de **firmware interno (EPROMs)** y finalmente a **ataques puramente matemáticos sobre el PRNG**.

---

## 1. Ronald Dale Harris (1993–1995): El Ingeniero de la Comisión de Juegos de Nevada

El caso de **Ronald Dale Harris** es el antecedente más famoso de explotación del software y del generador de números aleatorios desde adentro del propio organismo regulador.

### 1.1. ¿Quién era Ronald Dale Harris?
Harris era ingeniero electrónico y programador informático senior del laboratorio tecnológico de la **Nevada Gaming Control Board (NGCB)** en Las Vegas. Su trabajo oficial consistía precisamente en **auditar el código fuente de los fabricantes**, verificar las memorias **EPROM** de las máquinas tragamonedas en los casinos para detectar fraudes y analizar sus algoritmos **PRNG**.

### 1.2. El Exploit 1: Puertas traseras en las EPROMs («The Secret Knock»)
Entre 1993 y 1995, Harris modificó el software de las computadoras portátiles de inspección que la comisión estatal utilizaba para verificar las máquinas tragamonedas en los casinos:
- En lugar de solo leer la suma de verificación (*checksum*) de la EPROM de la máquina, su herramienta alteraba furtivamente el código del chip o le permitía programar chips EPROM modificados idénticos a los oficiales.
- Harris insertó una subrutina oculta en el código de manejo de monedas (*coin-in interrupt*): si un jugador introducía monedas siguiendo una secuencia específica y antinatural de cantidades y pausas (por ejemplo: 3 monedas, pausa, 2 monedas, pausa, 1 moneda, 5 monedas — conocido como un *"golpe secreto"* o *secret knock*), el programa saltaba por encima de la rutina normal del **RNG** y forzaba inmediatamente las posiciones de parada correspondientes al **Jackpot máximo**.
- Con la ayuda de cómplices que se encargaban de jugar las máquinas marcadas en Las Vegas y Lake Tahoe, Harris cobró decenas de miles de dólares sin levantar sospechas iniciales.

### 1.3. El Exploit 2: Predicción Matemática del RNG de Keno (Enero de 1995)
El golpe que provocó su caída no requirió tocar físicamente el hardware del casino, sino que fue un **ataque de predicción pura de PRNG** muy similar en filosofía al de Alex:
- Los casinos utilizaban computadoras generadoras de números pseudoaleatorios para los sorteos electrónicos de **Keno** (donde se eligen 20 números de 80).
- Como empleado de la NGCB, Harris tenía acceso al **código fuente confidencial del PRNG** de la máquina de Keno fabricada por *Casino Data Systems* y utilizada en el hotel **Bally's Park Place** de Atlantic City, Nueva Jersey.
- Harris programó un simulador del PRNG en su computadora personal. Descubrió que el generador avanzaba de forma determinista y que, al observar los números sorteados en las partidas previas del marcador electrónico del casino, podía deducir la semilla/estado exacto y predecir los 20 números del siguiente sorteo.
- En **enero de 1995**, su cómplice **Reid Errol McNeal** compró un boleto de Keno de $\$100,000\text{ USD}$ en Atlantic City acertando los 8 números seleccionados. El nerviosismo de McNeal al intentar cobrar los $\$100,000$ en efectivo sin identificación adecuada alertó a los investigadores de la *New Jersey Division of Gaming Enforcement*, quienes al registrar su habitación de hotel encontraron los equipos y documentos que conducían directamente a Ronald Dale Harris.
- **Resultado:** Harris fue arrestado, condenado a 7 años de prisión (cumplió 2 años) e incluido permanentemente en el **"Black Book"** (*Lista de Personas Excluidas*) de Nevada.
- **Impacto técnico en la industria:** El caso Harris obligó a separar físicamente los laboratorios de código fuente de los inspectores de campo y aceleró la adopción de firmas criptográficas (SHA/RSA) sobre las imágenes de firmware.

---

## 2. Tommy Glenn Carmichael (1980–2000): De la Mecánica a los Sensores Ópticos

Antes de que los ataques se centraran en predecir la matemática del PRNG, **Tommy Glenn Carmichael** (un extécnico de televisores de Tulsa, Oklahoma) lideró durante dos décadas un sindicato que atacaba la **capa física de actuación (el pago de monedas)** después de que el RNG ya había decidido el resultado:

1. **The Top-Bottom Joint (Años 1960–1980):** En máquinas electromecánicas antiguas, una herramienta de dos piezas metálicas cerraba manualmente el circuito eléctrico del *hopper* (dispensador de monedas).
2. **The Monkey Paw / El Alambre de Piano (Años 1980):** Cuando los fabricantes como IGT y Bally introdujeron máquinas controladas por microprocesador con conductos curvados, Carmichael diseñó una cuerda de guitarra de acero con una punta en forma de garra que se introducía por la ranura de salida de monedas hasta presionar el microinterruptor interno del *hopper*, obligándolo a vaciar todas las monedas.
3. **The Light Wand / La Varita de Luz (Años 1990):**
   - Los fabricantes reemplazaron los interruptores mecánicos por **sensores ópticos infrarrojos** que contaban cada moneda que caía al plato del jugador.
   - Carmichael se hizo pasar por comprador en una feria de casinos, pidió a un ingeniero de Bally/IGT que abriera una máquina nueva para ver su interior y compró una unidad para hacerle ingeniería inversa en su garaje (exactamente igual que haría Alex en 2009 con las Aristocrat Mark VI).
   - Descubrió que al introducir una diminuta bombilla con batería de reloj (*Light Wand*) por el conducto de salida, la luz intensa **cegaba el fotodiodo del sensor óptico**.
   - Cuando el jugador ganaba un premio mínimo legítimo (por ejemplo, 2 monedas), el microprocesador activaba el motor del *hopper* y esperaba a que el sensor óptico contara 2 interrupciones del haz de luz para detener el motor. Como el sensor estaba cegado por la varita de luz de Carmichael, el microprocesador creía que aún no había caído ninguna moneda y vaciaba miles de monedas hasta agotar la tolva.
- **Fin de esta era:** La transición de la industria en los años 2000 al sistema **TITO (*Ticket-In, Ticket-Out*)**, que reemplazó las monedas físicas por boletos impresos con códigos de barras validados por un servidor central, eliminó para siempre los ataques al *hopper* y obligó a los atacantes del siglo XXI (como Alex) a atacar directamente el **cerebro matemático de la máquina: el PRNG**.

---

## 3. El «Bug» de Doble Apuesta en Video Poker (*Game King* de IGT — 2009)

Otro caso famoso de ingeniería inversa de firmware sin manipulación física fue protagonizado en **2009** por **John Kane** y **Andre Nestor**:
- Kane adquirió una máquina **IGT Game King** para uso doméstico y descubrió una secuencia específica de botones (cambiar de juego, cambiar denominación de moneda y activar la opción *Double Up* en un orden preciso) que explotaba un **error lógico en la máquina de estados del firmware** (no en el PRNG, sino en la contabilidad de créditos), permitiendo multiplicar retroactivamente por 10 el valor de una mano ya ganada o volver a jugar manos sin descontar créditos.
- A diferencia del caso de Alex, aquí no hubo predicción del RNG, y los tribunales federales finalmente desestimaron varios cargos de fraude informático (*CFAA*) argumentando que Kane y Nestor solo habían presionado botones públicamente disponibles en el panel frontal de la máquina.

---

## 4. Comparativa Técnica de los Casos Históricos

| Caso / Protagonista | Época | Componente Atacado | ¿Requería Abrir la Máquina en el Casino? | ¿Atacó el Algoritmo PRNG? | Contramedida Adoptada por la Industria |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Tommy Glenn Carmichael** | 1980–2000 | Capa física de pago (interruptor de *hopper* y sensor óptico) | No (inserción por el conducto de monedas) | **No** (forzaba el pago tras un premio pequeño) | Eliminación de monedas físicas $\rightarrow$ Sistema **TITO** (*Ticket-In, Ticket-Out*). |
| **Ronald Dale Harris** (EPROMs) | 1993–1995 | Firmware en memoria EPROM (*Secret Knock*) | Sí (durante inspecciones oficiales de la NGCB) | **Bypass** del RNG mediante secuencia oculta | Verificación criptográfica de firmware (hashes SHA/firmas digitales) y auditoría dual. |
| **Ronald Dale Harris** (Keno) | 1995 | Código fuente del PRNG de Keno | **No** | **Sí** (predicción del estado por acceso a código fuente interno) | Aislamiento estricto del código fuente y resiembras entrópicas. |
| **John Kane & Andre Nestor** | 2009 | Máquina de estados de contabilidad (*IGT Game King*) | **No** (solo secuencia de botones) | **No** (bug lógico de multiplicación de denominación) | Parches de firmware y pruebas exhaustivas de máquina de estados en laboratorios GLI. |
| **«Alex» y Sindicato de San Petersburgo** | 2011–2016+ | **PRNG interno y su sincronización temporal** (*Aristocrat MK6*, *Novomatic Coolfire*) | **No** (solo grabación en video con smartphone y pulsación sincronizada) | **Sí (Ingeniería inversa de EPROMs en laboratorio + reconstrucción de estado PRNG en servidor)** | Migración obligatoria a **CSPRNGs** con inyección continua de entropía física (**GLI-11** moderno). |
