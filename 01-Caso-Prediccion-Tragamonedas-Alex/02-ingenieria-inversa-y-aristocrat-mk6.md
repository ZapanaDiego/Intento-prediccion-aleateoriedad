# Ingeniería Inversa y Vulnerabilidades en Aristocrat Mark VI y Plataformas Legacy

## 1. ¿Qué Máquinas Fueron Vulneradas por el Sindicato de Alex?

La investigación del FBI, las alertas de seguridad de **World Game Protection** (WGP) y el reportaje técnico de *Wired* confirmaron que el sindicato de San Petersburgo desarrolló módulos de predicción para al menos tres familias de plataformas de principios de la década de 2000:

1. **Aristocrat Leisure — Plataforma `Mark VI` (MK6):** Lanzada alrededor de 2001–2002, fue una de las plataformas de video-slots más exitosas del mundo, con más de $100,000$ gabinetes instalados globalmente. Entre los juegos vulnerados figuraban:
   - *Pelican Pete*
   - *Star Drifter*
   - *50 Lions* y *100 Lions*
   - *Queen of the Nile* (versiones MK6)
   - *Heart of Gold*
   - *Sun & Moon*
2. **Novomatic — Plataforma `Coolfire I` (y primeras revisiones de `Coolfire II`):** Muy difundida en Europa oriental, Alemania, Austria y Latinoamérica (con juegos icónicos como *Book of Ra*, *Lucky Lady's Charm*, *Sizzling Hot* y *Dolphin's Pearl*).
3. **Atronic / GTech (posteriormente fusionada con IGT):** Modelos legacy de principios de los años 2000 comercializados en Europa y Estados Unidos.

---

## 2. Arquitectura de Hardware Desmontada en San Petersburgo

Cuando el equipo de Alex adquirió máquinas físicas en Rusia tras la prohibición de 2009, se encontró con una arquitectura de sistema embebido dividida en dos componentes principales (mencionados explícitamente en la transcripción del video base):

### 2.1. La Placa Lógica Principal (*Main Logic Board* — Aristocrat MK6)
- **Microprocesador:** Basada en procesadores embebidos de 32 bits (arquitectura derivada de Motorola/Freescale `m68k` / `ColdFire` o procesadores RISC industriales de la época).
- **Almacenamiento del Firmware y Juego (EPROMs):** El sistema operativo base (*Set Chip / System Base*) y el código matemático del juego estaban grabados en chips de memoria **EPROM** (*Erasable Programmable Read-Only Memory*, como las series `27C160` / `27C322`).
- **Memoria NVRAM respaldada por batería:** Almacenaba la contabilidad de la máquina, el historial de los últimos giros y, crucialmente, **el estado persistente del generador de números pseudoaleatorios (PRNG)** y los contadores de reloj en tiempo real (RTC).

### 2.2. La Placa SMIB (*Slot Machine Interface Board*)
- En el video de Veritasium se menciona fonéticamente como *"Smith"*, que corresponde a la sigla técnica **SMIB** (*Slot Machine Interface Board*).
- **Función técnica:** La SMIB es una tarjeta de interfaz instalada dentro del gabinete que se conecta mediante puerto serie (protocolo **SAS** — *Slot Accounting System* o protocolo propietario ASP de Aristocrat) a la placa lógica principal por un lado, y a la red central de gestión del casino (*Casino Management System*, como IGT Advantage, Aristocrat Oasis 360 o Bally SDS) por el otro.
- **Implicación para la ingeniería inversa:** La placa lógica principal está sellada y vinculada criptográficamente o mediante sumas de verificación a las EPROMs del juego. Sin embargo, al tener acceso físico total a la placa lógica y a la interfaz SMIB en su laboratorio en San Petersburgo, Alex pudo:
  1. Volcar (*dump*) el contenido binario completo de las memorias EPROM utilizando un lector programador de chips.
  2. Desensamblar el binario en **IDA Pro** para reconstruir el código fuente en ensamblador/C de la rutina del **PRNG** y las tablas de mapeo de los carretes virtuales (*Virtual Reel Strips*).
  3. Conectar analizadores lógicos a la NVRAM, al bus del procesador y a la interfaz SMIB para observar cómo evolucionaba el estado interno del PRNG en cada ciclo de reloj (milisegundo a milisegundo).

---

## 3. ¿Cuál Era el Fallo Matemático Real en el PRNG de Estas Máquinas?

Existe un matiz técnico muy importante entre la explicación divulgativa del video de Veritasium y los detalles criptográficos reales de las plataformas como **Aristocrat Mark VI**:

### 3.1. El papel del Mersenne Twister (`MT19937`) y los PRNGs Lineales/Cíclicos
- El video de Veritasium utiliza el **Mersenne Twister (`MT19937`)** como ejemplo paradigmático de cómo un PRNG complejo (con una matriz de estado de $624$ enteros de 32 bits y un período colosal de $2^{19937}-1 \approx 4.3 \times 10^{6001}$) sigue siendo **100% determinista e invertible**.
- En un `MT19937` estándar, cada salida de 32 bits pasa por una transformación lineal invertible de *tempering* (cuatro operaciones `XOR` con desplazamientos de bits). Si un atacante observa $624$ salidas consecutivas (o utiliza restricciones algebraicas a partir de los resultados de los carretes), puede aplicar la transformación inversa bit a bit, reconstruir los $624$ valores de la tabla de estado interna y predecir **todos los estados futuros**.
- Además, en el caso específico de la plataforma **Aristocrat Mark VI** y **Novomatic Coolfire**, los investigadores de seguridad de casinos descubrieron dos debilidades adicionales aún más graves que facilitaban la reconstrucción con apenas **20 a 30 giros grabados en video**:

#### Vulnerabilidad A: Sembrado Débil y Espacio de Semillas Reducido (*Weak Seeding / Clock Dependency*)
- En lugar de inicializar el PRNG con una fuente de entropía física de 128 o 256 bits, las máquinas legacy inicializaban o actualizaban su semilla utilizando **contadores de tiempo del sistema** (como el temporizador en milisegundos desde el encendido de la máquina o el reloj RTC de 32 bits).
- Si el espacio efectivo de semillas iniciales o el estado del registro interno del PRNG es de $32$ a $48$ bits (o si la actualización depende de un contador de reloj predecible), un servidor con tarjetas gráficas (GPUs) o tablas precomputadas en San Petersburgo no necesita resolver un espacio de $2^{19937}$ estados: **solo necesita buscar en un espacio de unos pocos miles de millones de estados ($2^{32} \approx 4.29 \times 10^9$)** cuál coincide con la secuencia de 20 giros observada en el video.

#### Vulnerabilidad B: Avance a Frecuencia Constante (*Deterministic Background Cycling*)
- Por regulación (para evitar que una máquina quede estática esperando al jugador), el PRNG de una máquina tragamonedas debe seguir generando números continuamente en segundo plano (*background cycling*) incluso cuando nadie toca la máquina.
- En las máquinas vulnerables, este bucle de fondo avanzaba a una **frecuencia de reloj fija y determinista** (por ejemplo, vinculada a las interrupciones del temporizador del procesador o a la frecuencia de refresco de video de $60\text{ Hz}$ / $100\text{ Hz}$ / $1000\text{ Hz}$), **sin inyectar ruido físico externo (jitter eléctrico o entropía ambiental)** entre giros.
- Consecuencia fatal: una vez que el servidor de Alex en San Petersburgo identificaba en qué punto exacto de la secuencia ($S_{t_0}$) se encontraba la máquina en el instante $t_0$, podía calcular con precisión de milisegundos en qué estado ($S_{t_0 + \Delta t}$) estaría la máquina $5$, $10$ o $30$ minutos después, simplemente multiplicando el tiempo transcurrido $\Delta t$ por la tasa de avance constante del bucle.

---

## 4. El Mapeo Inverso: De los Símbolos en Pantalla al Estado del PRNG

Un detalle brillante de la ingeniería inversa de Alex es cómo resolvió el **problema de observación parcial**:
- Una máquina tragamonedas **no muestra en pantalla el número entero de 32 bits** que salió del PRNG.
- Lo que muestra en pantalla es una **cuadrícula de símbolos** (por ejemplo, $5$ carretes con $3$ símbolos visibles cada uno en un juego como *Pelican Pete* o *50 Lions*).
- Cada carrete virtual (*Virtual Reel Strip*) tiene una longitud fija conocida por Alex tras extraer la EPROM (por ejemplo, $L_1, L_2, L_3, L_4, L_5$ posiciones, típicamente entre $32$ y $128$ paradas por carrete).
- Cuando el jugador pulsa **Spin**, la máquina extrae $5$ números consecutivos del PRNG ($R_1, R_2, R_3, R_4, R_5$) y calcula las posiciones de parada:
  $$P_i = R_i \pmod{L_i} \quad \text{o mediante escalado entero } P_i = \left\lfloor \frac{R_i \cdot L_i}{2^{32}} \right\rfloor$$
- Al grabar el video de un solo giro, el operador en San Petersburgo observa la ventana de 3 símbolos de cada uno de los 5 carretes. Como la secuencia de símbolos de la tira virtual ya fue extraída de la EPROM, esos 3 símbolos consecutivos **identifican de forma única (o casi única) el índice de parada $(P_1, P_2, P_3, P_4, P_5)$**.
- Cada giro grabado aporta $\approx 25\text{ a }35\text{ bits}$ de información sobre la salida del PRNG junto con la marca de tiempo exacta (*timestamp*) del fotograma de video en que el jugador pulsó el botón.
- Con **15 a 25 giros grabados** (junto con los intervalos de tiempo $\Delta t_k$ entre cada pulsación medidos a partir de los fotogramas del video a 30 o 60 fps), el sistema de ecuaciones sobredetermina por completo el estado interno del PRNG, reduciendo los candidatos a **un único estado interno posible**.

---

## 5. ¿Por Qué los Casinos No Podían Simplemente «Parchear» las Máquinas?

Como destacó *Wired*, este ataque provocó pánico en la industria global de casinos por tres razones estructurales:
1. **Firmware grabado en EPROMs físicas de solo lectura:** Las máquinas Aristocrat Mark VI no se actualizaban por red como una computadora moderna. Cambiar el algoritmo PRNG requería diseñar un nuevo chip EPROM, someterlo durante meses a la certificación de laboratorios independientes (como GLI) y de cada comisión estatal de juegos, y enviar técnicos a abrir físicamente decenas de miles de máquinas en todo el mundo para reemplazar los chips a mano.
2. **Limitaciones del hardware legacy:** Las placas madre de principios de los 2000 carecían de coprocesadores criptográficos dedicados (TPM / TRNG por hardware) capaces de generar entropía física de alta velocidad sin degradar el rendimiento del juego.
3. **Longevidad en mercados secundarios:** Aunque los grandes casinos de Las Vegas reemplazaron gradualmente sus gabinetes Mark VI por plataformas modernas (Viridian, Helix, MarsX), miles de unidades Mark VI y Coolfire I siguieron operando durante años en casinos regionales, salas de juego en Latinoamérica, Europa del Este y cruceros.
