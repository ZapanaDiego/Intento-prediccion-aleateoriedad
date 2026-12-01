# Referencias, Patentes y Estándares Oficiales de Máquinas Tragamonedas

Este documento reúne los enlaces directos a los estándares técnicos oficiales, patentes históricas y portales regulatorios sobre el funcionamiento y certificación de máquinas tragamonedas (**EGMs**) y sus generadores de números aleatorios (**RNGs**).

---

## 1. Estándares Técnicos Internacionales de Certificación de Tragamonedas

1. **Gaming Laboratories International (GLI) — Estándar `GLI-11` (Gaming Devices in Casinos):**
   - **Portal oficial de estándares GLI:** https://gaminglabs.com/gli-standards/
   - **Portal en español (GLI Latinoamérica y Caribe):** https://gliespanol.com/estandares-de-gli/
   - **Importancia:** Contiene la especificación técnica mundial `GLI-11` (Sección de *Random Number Generator Requirements*, *Background Cycling*, *Scaling Algorithms*, *Near-Miss Prohibition* y *Program Storage Device Integrity*).

2. **Nevada Gaming Control Board (NGCB) — Regulation 14 & Technical Standards for Gaming Devices:**
   - **Portal oficial de regulaciones de Nevada:** https://gaming.nv.gov/index.aspx?page=51
   - **Importancia:** Define el *Technical Standard 1* (integridad de la caja lógica, requisitos estadísticos al $99\%$ de confianza para el RNG y prohibición de alteración adaptativa de pagos).

3. **UK Gambling Commission (UKGC) — Remote Gambling and Software Technical Standards (RTS) & Gaming Machine Technical Standards:**
   - **Portal oficial UKGC (RTS 7 — Generation of Random Outcomes):** https://www.gamblingcommission.gov.uk/licensees-and-businesses/guide/remote-gambling-and-software-technical-standards
   - **Machine Technical Standards:** https://www.gamblingcommission.gov.uk/licensees-and-businesses/guide/gaming-machine-technical-standards

4. **Macau DICJ (*Direcção de Inspecção e Coordenação de Jogos*) — EGM Technical Standards:**
   - **Portal oficial de estándares técnicos de Macao:** https://www.dicj.gov.mo/web/en/standard/index.html

5. **Gaming Standards Association (GSA) — Protocolos `G2S` (Game to System) y `S2S`:**
   - **Sitio oficial:** https://www.gamingstandards.com/

---

## 2. Marco Regulatorio y Técnico en el Perú (MINCETUR / DGJCMT)

1. **MINCETUR — Dirección General de Juegos de Casino y Máquinas Tragamonedas (DGJCMT):**
   - **Portal oficial en Gob.pe:** https://www.gob.pe/institucion/mincetur/colecciones/1111-juegos-de-casino-y-maquinas-tragamonedas
   - **Registros y Base de Datos de Modelos de Máquinas Tragamonedas, Memorias de Solo Lectura Homologadas y Laboratorios Autorizados:** Accesibles desde el portal oficial de consultas de la DGJCMT en MINCETUR.
   - **Base legal principal:** Ley N.º 27153 (*Ley que regula la explotación de los juegos de casino y máquinas tragamonedas*), que establece el requisito de homologación previa, auditoría de RNG por laboratorio acreditado, **retorno mínimo al público ($\text{RTP} \ge 85\%$)** e interconexión al sistema **SUCTR**.

---

## 3. Patentes y Documentos Matemáticos Fundacionales de las Tragamonedas

1. **Patente del Carrete Virtual de Inge Telnaes (1984 — Asignada a IGT):**
   - **Número de Patente de EE. UU.:** `US4448419A`
   - **Título:** *"Electronic gaming device utilizing a random number generator for selecting the reel stop positions"*
   - **Inventor:** Inge S. Telnaes (fecha de prioridad: 1982, concedida el 15 de mayo de 1984).
   - **Enlace en Google Patents:** https://patents.google.com/patent/US4448419A/en
   - **Importancia histórica:** Es el documento fundacional de todas las máquinas tragamonedas modernas. Define cómo un microprocesador utiliza un generador de números aleatorios para seleccionar una posición en una tabla virtual grande en memoria y luego mapea esa selección a un número menor de paradas físicas o visuales en los carretes.

2. **Estudio Académico sobre Hojas PAR (*PAR Sheets*) y Matemática de Tragamonedas:**
   - **Autores:** Kevin Harrigan y Michael Dixon (University of Waterloo — Gambling Research Lab, Canadá).
   - **Título:** *"PAR Sheets, probabilities, and slot machine play: Implications for problem and non-problem gambling"*
   - **Publicación:** *Journal of Gambling Issues*.
   - **Importancia:** Investigación académica realizada tras obtener hojas PAR reales de juegos de **IGT** y **Aristocrat** mediante solicitudes de libertad de información (*FOIA*) en Ontario, desglosando exactamente las longitudes de las tiras virtuales, el peso de los símbolos, las asimetrías de los carretes y el cálculo del RTP.
