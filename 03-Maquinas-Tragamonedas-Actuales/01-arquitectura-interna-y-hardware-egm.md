# Arquitectura Interna y Hardware de una Máquina Tragamonedas Moderna (EGM)

Para poder **construir y simular una máquina tragamonedas en local** (nuestro objetivo de la Fase 4) y comprender cómo se defienden hoy de ataques como el de Alex o el de Ronald Dale Harris, debemos conocer cómo está construida físicamente una **EGM** (*Electronic Gaming Machine*) comercial por dentro.

---

## 1. Diagrama de Bloques del Hardware Interno de un EGM

```
+=============================================================================+
|                      GABINETE EXTERIOR (EGM CABINET)                        |
|                                                                             |
|  +-----------------------------------------------------------------------+  |
|  |         CAJA LÓGICA BLINDADA ("LOGIC BOX" — Cerradura Independiente)  |  |
|  |                                                                       |  |
|  |  +------------------------+   +------------------------------------+  |  |
|  |  | CPU / SoC Industrial   |   | Almacenamiento de Programa (PSD)   |  |  |
|  |  | (x86-64 AMD Ryzen Emb. |   | - Legacy: EPROMs (27C160/322)      |  |  |
|  |  |  o ARM / Quixant PCB)  |   | - Actual: CompactFlash / SSD /     |  |  |
|  |  | + Hardware TRNG/RDRAND |   |   eMMC con Secure Boot (RSA/SHA256)|  |  |
|  |  +-----------+------------+   +-----------------+------------------+  |  |
|  |              |                                  |                     |  |
|  |              +----------------+-----------------+                     |  |
|  |                               |                                       |  |
|  |  +----------------------------v------------------------------------+  |  |
|  |  | NVRAM Respaldada por Batería (Non-Volatile RAM, 2 a 8 MB)       |  |  |
|  |  | - Contadores contables críticos (Soft Meters)                   |  |  |
|  |  | - Estado exacto de los últimos 50 giros y recuperación ante     |  |  |
|  |  |   corte eléctrico (Power-Fail Recovery)                         |  |  |
|  |  | - Semilla persistente / Pozo de Entropía del CSPRNG             |  |  |
|  |  +----------------------------+------------------------------------+  |  |
|  |                               |                                       |  |
|  |  +----------------------------v------------------------------------+  |  |
|  |  | Microcontrolador de Seguridad / TPM 2.0 / Sensores de Intrusión |  |  |
|  |  | - Monitorea apertura de puertas incluso con la máquina apagada  |  |  |
|  |  +-----------------------------------------------------------------+  |  |
|  +-------------------------------+---------------------------------------+  |
|                                  | Bus Interno (PCIe / USB / UART / SPI)    |
|        +-------------------------+-------------------------+                |
|        |                                                   |                |
|        v                                                   v                |
|  +----------------------------------+   +--------------------------------+  |
|  | Periféricos del Jugador          |   | Placa de Interfaz SMIB         |  |
|  | - Botonera física (Spin/Bet)     |   | (Slot Machine Interface Board) |  |
|  | - Pantallas táctiles (60/120 Hz) |   | - Conecta por protocolo SAS    |  |
|  | - Billetero (Bill Validator)     |   |   (Slot Accounting System)     |  |
|  | - Impresora de tickets (TITO)    |   | - Enlaza con el servidor del   |  |
|  | - Contadores electromecánicos    |   |   casino y con el SUCTR        |  |
|  +----------------------------------+   +--------------------------------+  |
+=============================================================================+
```

---

## 2. Componentes Críticos Explicados a Detalle

### 2.1. La Caja Lógica (*Logic Box* / *Logic Area*)
Por exigencia regulatoria universal (**GLI-11**, **Nevada NGCB**, **MINCETUR Perú**), la placa madre que ejecuta el código del juego y el **RNG** no puede estar suelta dentro del gabinete:
- Está encerrada dentro de una **jaula metálica interna blindada (*Logic Box*)** con su propia cerradura de alta seguridad (cuya llave suele estar en poder de seguridad o del regulador, distinta de la llave que abre la puerta frontal para retirar los billetes).
- Cuenta con **interruptores ópticos o magnéticos de intrusión (*tamper switches*)** alimentados por una batería de litio independiente. Si alguien abre la puerta principal o la caja lógica —**incluso si la máquina está desenchufada de la corriente eléctrica**—, el microcontrolador de vigilancia registra el evento con fecha y hora exacta en una memoria inalterable y bloquea el juego al encenderse hasta que un supervisor autorice el desbloqueo.

### 2.2. Procesadores y Placas Madre Dedicadas (De Motorola 68000 a Quixant / Advantech)
- **Generación Legacy (años 1980–2005):**
  - **IGT S-Plus / S2000:** Microcontroladores Intel `8031`/`8051` o Intel `i960`.
  - **Aristocrat Mark V / Mark VI y Novomatic Coolfire I:** Microprocesadores **Motorola 68000 (`m68k`)**, **Freescale ColdFire**, ARM antiguos o chips RISC propietarios a frecuencias de $16\text{ MHz}$ a $100\text{ MHz}$.
- **Generación Actual (2010–presente):**
  - Los fabricantes (Aristocrat, IGT, Light & Wonder, Novomatic, Konami) utilizan placas madre industriales diseñadas específicamente para juegos de azar (fabricadas por empresas especializadas como **Quixant** o **Advantech-Innocore**).
  - Montan procesadores **AMD Ryzen Embedded** o **Intel Core Embedded** (x86-64) con GPUs integradas capaces de mover de 2 a 4 pantallas 4K simultáneas, corriendo un **sistema operativo Linux embebido endurecido (Hardened Embedded Linux)** o un RTOS de tiempo real.

### 2.3. Dispositivos de Almacenamiento de Programa (*PSD — Program Storage Devices*) y Arranque Seguro (*Secure Boot*)
- En las máquinas vulnerables que Alex desmontó en San Petersburgo (Aristocrat Mark VI), el juego residía en chips **EPROM** sin cifrar: cualquiera con un lector de EPROM podía extraer el binario y desensamblarlo en su casa.
- En las máquinas actuales, el software reside en módulos **CompactFlash industriales, eMMC o SSDs** protegidos por **Arranque Criptográfico Seguro (*Hardware Root of Trust* + TPM 2.0)**:
  1. Las particiones del código del juego y de las tablas matemáticas están **cifradas con AES-256** y **firmadas digitalmente con RSA-2048/4096 o ECDSA**.
  2. Al encender la máquina, la BIOS/UEFI inmutable verifica la firma criptográfica del kernel y del binario del juego antes de cargarlo en RAM.
  3. Además, cualquier inspector (de GLI, NGCB o MINCETUR) puede conectar un verificador al puerto de auditoría (**protocolo GAT** — *Game Authentication Terminal*) y pedir que la máquina calcule el hash **HMAC-SHA256** de toda su memoria de programa usando una semilla aleatoria(*salt*) elegida por el inspector en ese instante, garantizando que ni un solo bit del RNG ha sido modificado.

### 2.4. La Memoria NVRAM (*Non-Volatile Random Access Memory*)
Una máquina tragamonedas comercial **nunca puede perder el estado de una jugada si se corta la luz a mitad de un giro**.
- Por eso incorpora entre $2\text{ MB}$ y $8\text{ MB}$ de memoria **SRAM respaldada por batería (NVRAM)** o **FRAM (Ferroelectric RAM)** mapeada directamente en el bus de memoria.
- Cada vez que el jugador presiona **Spin** y el RNG selecciona el resultado, ese resultado, los créditos apostados y el estado actualizado del RNG se escriben instantáneamente en la NVRAM **antes de que empiece la animación de los carretes en pantalla**.
- Si ocurre un apagón mientras los carretes están girando, al volver la electricidad la máquina lee la NVRAM y reanuda exactamente el giro que ya había sido decidido por el RNG.

### 2.5. La Placa `SMIB` (*Slot Machine Interface Board*) y el Protocolo `SAS`
Mencionada en la transcripción del video de Veritasium:
- La **SMIB** es una computadora secundaria independiente instalada dentro del gabinete de la tragamonedas.
- Se comunica con la placa lógica de la tragamonedas a través de un enlace serie (`RS-232` / fibra óptica) utilizando el protocolo estándar mundial de la industria: **IGT SAS (*Slot Accounting System*, versión 6.02 / 6.03)** o el protocolo más moderno basado en XML/TCP **G2S (*Game to System*)** de la *Gaming Standards Association (GSA)*.
- **¿Qué transmite la placa lógica a la SMIB?**
  - Cada moneda o billete insertado (*Coin-In* / *Drop*).
  - Cada premio pagado (*Coin-Out*).
  - Cada giro jugado (*Games Played*).
  - Eventos de puertas abiertas o errores de hardware.
  - Solicitudes de validación de boletos **TITO** (*Ticket-In, Ticket-Out*).
- **Aislamiento de seguridad crítico:** En las máquinas Clase III reguladas, **la SMIB tiene prohibido por hardware y por protocolo influir o alterar el RNG de la placa lógica**. La comunicación respecto a los resultados del juego es estrictamente de lectura contable: el RNG dentro de la caja lógica decide el giro de forma autónoma y solo informa a la SMIB cuánto apostó y cuánto ganó el jugador. *(En el Perú, la SMIB o interfaz equivalente es el componente que reporta estos contadores al sistema **SUCTR** fiscalizado por el MINCETUR y la SUNAT).*
