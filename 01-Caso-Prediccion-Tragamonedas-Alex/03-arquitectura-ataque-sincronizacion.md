# Arquitectura Técnica del Ataque de Sincronización Temporal (Pipeline de 250 ms)

## 1. Visión General del Flujo de Ataque en Tiempo Real

El sistema creado por **Alex** en San Petersburgo es un caso de estudio clásico de un **sistema ciberfísico en lazo cerrado con humano en el bucle (*Human-in-the-Loop Cyber-Physical Attack*)**. El atacante no tiene conexión eléctrica con la máquina tragamonedas; toda la entrada de datos ocurre por **canal óptico** (cámara del iPhone) y toda la inyección de comandos ocurre por **canal mecánico-háptico** (vibración del teléfono $\rightarrow$ sistema nervioso del agente $\rightarrow$ pulsación física del botón *Spin*).

```
[Máquina Tragamonedas (Aristocrat MK6)]
       │  (1) Muestra paradas de los 5 carretes en pantalla (60 Hz)
       ▼
[Cámara del iPhone del Operativo (EE. UU. / Macao / Perú)]
       │  (2) Transmite stream de video (15-25 giros con timestamps)
       ▼
[Servidor Central de Alex (San Petersburgo, Rusia)]
       │  (3) Extrae índices de parada (P1..P5) + intervalos Δt
       │  (4) Sincroniza el estado interno del PRNG (S_t)
       │  (5) Simula el avance futuro del PRNG y localiza ventanas de pago alto
       ▼
[App Móvil en el Bolsillo del Operativo]
       │  (6) Emite micro-vibración en t_target - 250 ms
       ▼
[Reacción Neuromuscular del Operativo (~250 ms)]
       │  (7) Dedo presiona el botón físico "SPIN" exactamente en t_target
       ▼
[Máquina Tragamonedas captura el estado ganador del PRNG]
```

---

## 2. Fase 1: Adquisición de Datos y Marca de Tiempo (*Timestamping*)

1. **Grabación encubierta:** El operativo llevaba el teléfono en un bolsillo de camisa con el lente descubierto o lo sostenía casualmente frente al pecho mientras jugaba unos 20 giros a apuesta mínima.
2. **Importancia crítica del tiempo entre giros ($\Delta t$):**
   - El servidor en Rusia no solo necesitaba saber *qué símbolos* salieron en el giro $k$, sino **exactamente cuántos milisegundos transcurrieron** entre la pulsación del giro $k$ y la pulsación del giro $k+1$.
   - Como el video se graba a una tasa de cuadros constante ($30\text{ fps} \approx 33.3\text{ ms}$ por cuadro, o $60\text{ fps} \approx 16.67\text{ ms}$ por cuadro) y el audio/animación registra el instante exacto en que se inicia el giro de los carretes, el equipo de San Petersburgo podía medir los intervalos $\Delta t_1, \Delta t_2, \dots, \Delta t_n$ con una precisión de $\pm 10\text{ ms}$.

---

## 3. Fase 2: Reconstrucción del Estado y Proyección Futura en el Servidor

Una vez recibidos los giros $(G_1, t_1), (G_2, t_2), \dots, (G_m, t_m)$:

1. **Traducción Símbolo $\rightarrow$ Índice de Tira Virtual:**
   Cada combinación visual $G_k$ se traduce mediante las tablas de las EPROMs (extraídas previamente en laboratorio) a una tupla de paradas en las 5 tiras virtuales:
   $$\vec{P}_k = (P_{k,1}, P_{k,2}, P_{k,3}, P_{k,4}, P_{k,5})$$
2. **Búsqueda de Estado (*State Recovery*):**
   El motor de búsqueda en San Petersburgo resuelve el estado interno $S(t_1)$ tal que, al avanzar el PRNG según la tasa de reloj interna de la máquina $\nu_{\text{RNG}}$ (pulsos por segundo), los estados en los instantes $t_k = t_1 + \sum \Delta t_j$ produzcan exactamente las paradas $\vec{P}_k$:
   $$\text{Map}\big(S(t_1 + \Delta t_k)\big) = \vec{P}_k \quad \forall k \in \{1, \dots, m\}$$
3. **Simulación acelerada hacia el futuro (*Fast-Forward Simulation*):**
   Una vez hallado el estado único $S(t_m)$, el servidor de Alex puede **adelantar el reloj virtualmente**: calcula qué combinación de carretes producirá la máquina en cada milisegundo durante los próximos 15, 30 o 60 minutos:
   $$\forall t > t_{\text{actual}}, \quad \text{Payout}(t) = \text{EvalPaytable}\big(\text{Map}(S(t))\big)$$
4. **Detección de «Clusters» o Ventanas Ganadoras:**
   - Aquí reside un detalle técnico crucial: si el PRNG avanza a $1,000$ estados por segundo ($1\text{ estado/ms}$), ningún ser humano podría acertar a una ventana de $1\text{ ms}$ de ancho.
   - Sin embargo, en las máquinas vulnerables ocurrían dos fenómenos que ensanchaban la ventana:
     1. **Frecuencia efectiva de muestreo o cuantización del temporizador:** En varias arquitecturas legacy, el estado o el contador que alimentaba la selección de parada se actualizaba en bloques ligados a interrupciones de reloj más lentas (por ejemplo, cada $10\text{ ms}$ a $50\text{ ms}$, o en múltiplos del barrido vertical de pantalla).
     2. **Agrupamiento de estados favorables (*Winning Windows*):** Al simular hacia adelante, el software de Alex no buscaba necesariamente un punto aislado rodeado de pérdidas, sino intervalos o instantes donde la esperanza matemática (por activación de *Free Spins*, *Scatters* o líneas altas) era máxima, e iba recalibrando el desfase de reloj (*clock drift*) con cada nuevo giro que el jugador realizaba en vivo.

---

## 4. Fase 3: Compensación de Latencia Humana ($250\text{ ms}$)

El eslabón más débil del ataque era la biología humana:

- **Tiempo de reacción somatosensorial (táctil/vibración):** Estudios neurofisiológicos demuestran que el tiempo promedio que tarda un ser humano alerta en sentir un estímulo táctil (vibración) y contraer el músculo flexor del dedo índice es de aproximadamente **$200\text{ ms}$ a $250\text{ ms}$ ($0.25\text{ segundos}$)**, con una desviación estándar (*jitter* humano) de unos $\pm 25\text{ ms}$ en operadores entrenados.
- **Compensación en la aplicación de Alex:**
  Si el servidor determinaba que una combinación ganadora o activación de bono ocurriría en el tiempo absoluto $T_{\text{win}}$, y la latencia de red entre el servidor y el teléfono estaba sincronizada mediante NTP (reloj local del teléfono ya sincronizado), la aplicación disparaba el motor háptico del iPhone en el instante:
  $$T_{\text{vibración}} = T_{\text{win}} - \Delta t_{\text{humano}} - \Delta t_{\text{botón}}$$
  donde $\Delta t_{\text{humano}} \approx 250\text{ ms}$ y $\Delta t_{\text{botón}}$ es el pequeño retardo de *debouncing* electrónico del microinterruptor físico del gabinete.
- **Por qué no ganaban en el 100% de los giros:**
  Como señala la transcripción del video base (*"ahora este truco no garantizaba una victoria en cada giro"*), debido a la varianza natural del reflejo humano ($\pm 25\text{ ms}$), el jugador a veces pulsaba un instante antes o después del objetivo exacto. Sin embargo, al acertar en una fracción significativa de los intentos (por ejemplo, 1 de cada 4 o 5 intentos sobre objetivos de bonificación o premios altos), el **Retorno al Jugador (RTP)** pasaba de un $90\%$ (favorable al casino) a más de un **$200\% - 500\%$ (favorable al jugador)**, vaciando matemáticamente la máquina en menos de una hora.

---

## 5. Parámetros Clave para Nuestra Simulación Local (Fase 4)

Para replicar fielmente este fenómeno en nuestro simulador local, modelaremos tres variables temporales:
1. **`f_rng` (Frecuencia de ciclado del PRNG en segundo plano):** Configurable (por ejemplo, $60\text{ Hz}$, $100\text{ Hz}$, $1000\text{ Hz}$) para estudiar cómo el ancho de la ventana de tiempo ($\tau = 1 / f_{\text{rng}}$) afecta la tasa de éxito del predictor.
2. **`t_reaction_mean` ($\mu = 250\text{ ms}$):** Retardo medio entre la señal de vibración del predictor y la pulsación del botón.
3. **`t_reaction_sigma` ($\sigma$ en ms):** Jitter o imprecisión humana (por ejemplo, $\sigma = 0\text{ ms}$ para un bot perfecto, $\sigma = 15\text{ ms}$ para un operativo entrenado y $\sigma = 50\text{ ms}$ para un jugador sin entrenamiento), permitiendo graficar la curva exacta de **Ganancia vs. Precisión Temporal**.
