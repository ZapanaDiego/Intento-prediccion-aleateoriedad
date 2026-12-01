# Referencias Académicas, Estándares y Enlaces sobre Algoritmos de Aleatoriedad

Este documento reúne las fuentes primarias, artículos científicos históricos, estándares criptográficos y repositorios de software libre correspondientes a todos los algoritmos estudiados en `02-Algoritmos-de-Aleatoriedad/`.

---

## 1. Artículos Históricos Fundacionales (Monte Carlo, Middle-Square y LCG)

1. **John von Neumann (1951):**
   - **Título:** *"Various techniques used in connection with random digits"*
   - **Publicación:** *National Bureau of Standards Applied Mathematics Series*, Vol. 12, pp. 36–38.
   - **Importancia:** Artículo histórico donde von Neumann describe el método del cuadrado medio (*Middle-Square*) utilizado en la ENIAC, introduce el **extractor de aleatoriedad de von Neumann** para monedas sesgadas y pronuncia su famosa frase sobre estar "en estado de pecado".

2. **Nicholas Metropolis y Stanislaw Ulam (1949):**
   - **Título:** *"The Monte Carlo Method"*
   - **Publicación:** *Journal of the American Statistical Association*, 44(247), 335–341.
   - **Enlace DOI:** https://doi.org/10.1080/01621459.1949.10483310

3. **George Marsaglia (1968):**
   - **Título:** *"Random numbers fall mainly in the planes"*
   - **Publicación:** *Proceedings of the National Academy of Sciences (PNAS)*, 61(1), 25–28.
   - **Enlace directo:** https://www.pnas.org/doi/10.1073/pnas.61.1.25
   - **Importancia:** Demostración matemática de que todos los Generadores Lineales Congruenciales (LCG) producen puntos que caen en un número reducido de hiperplanos paralelos (exponiendo el fallo catastrófico de `RANDU`).

4. **Joan Boyar (1989):**
   - **Título:** *"Inferring sequences produced by pseudo-random number generators"*
   - **Publicación:** *Journal of the ACM (JACM)*, 36(1), 129–141.
   - **Enlace DOI:** https://doi.org/10.1145/58562.59305
   - **Importancia:** Demuestra cómo predecir un LCG incluso cuando el multiplicador $a$, el incremento $c$ y el módulo $m$ son completamente desconocidos.

---

## 2. PRNGs Modernos No Criptográficos (Mersenne Twister, Xoshiro, PCG)

1. **Makoto Matsumoto y Takuji Nishimura (1998) — Mersenne Twister (`MT19937`):**
   - **Título:** *"Mersenne Twister: A 623-dimensionally equidistributed uniform pseudo-random number generator"*
   - **Publicación:** *ACM Transactions on Modeling and Computer Simulation (TOMACS)*, 8(1), 3–30.
   - **Página oficial (Universidad de Hiroshima):** https://www.math.sci.hiroshima-u.ac.jp/m-mat/MT/emt.html

2. **Melissa E. O'Neill (2014) — Familia PCG (*Permuted Congruential Generator*):**
   - **Título:** *"PCG: A Family of Simple Fast Space-Efficient Statistically Good Algorithms for Random Number Generation"*
   - **Sitio oficial y paper técnico:** https://www.pcg-random.org/
   - **Importancia:** Incluye comparativas exhaustivas de predictibilidad, tamaño de estado y fallos de `MT19937` frente a `TestU01`.

3. **David Blackman y Sebastiano Vigna (2021) — Familia `xoshiro` / `xoroshiro`:**
   - **Título:** *"Scrambled Linear Pseudorandom Number Generators"*
   - **Publicación:** *ACM Transactions on Mathematical Software (TOMS)*, 47(4), 1–32.
   - **Sitio oficial con código en C:** https://prng.di.unimi.it/

4. **Caso Minecraft y el LCG de Java (`java.util.Random`):**
   - **Documentación oficial de Oracle (`java.util.Random`):** https://docs.oracle.com/javase/8/docs/api/java/util/Random.html
   - **Explicación matemática de Matthew Bolan (citado en el video de Veritasium):** Canal y análisis de correlación entre generación de arcilla (*clay patches*) y vetas de diamantes en Minecraft Java Edition pre-1.18 debido al uso de `java.util.Random` con semillas desplazadas por constantes fijas.

---

## 3. Estándares Criptográficos (CSPRNGs) y Baterías Estadísticas

1. **NIST SP 800-90A Rev. 1 (Estándar oficial de CSPRNGs / DRBGs):**
   - **Título:** *"Recommendation for Random Number Generation Using Deterministic Random Bit Generators"*
   - **Enlace oficial del NIST:** https://csrc.nist.gov/pubs/sp/800/90/a/r1/final
   - **Contenido:** Especificación completa de `Hash_DRBG`, `HMAC_DRBG` y `CTR_DRBG` (AES).

2. **NIST SP 800-90B (Estándar para Fuentes de Entropía Física / TRNGs):**
   - **Título:** *"Recommendation for the Entropy Sources Used for Random Bit Generation"*
   - **Enlace oficial del NIST:** https://csrc.nist.gov/pubs/sp/800/90/b/final

3. **NIST SP 800-22 Rev. 1a (Suite de Pruebas Estadísticas de Aleatoriedad):**
   - **Título:** *"A Statistical Test Suite for Random and Pseudorandom Number Generators for Cryptographic Applications"*
   - **Enlace oficial del NIST:** https://csrc.nist.gov/pubs/sp/800/22/r1/a/final

4. **Daniel J. Bernstein (2008) — Cifrador y CSPRNG `ChaCha20`:**
   - **Título:** *"ChaCha, a variant of Salsa20"*
   - **Enlace oficial (cr.yp.to):** https://cr.yp.to/chacha.html

5. **Pierre L'Ecuyer y Richard Simard (2007) — Batería `TestU01`:**
   - **Título:** *"TestU01: A C library for empirical testing of random number generators"*
   - **Sitio oficial (Universidad de Montreal):** https://simul.iro.umontreal.ca/testu01/tu01.html

---

## 4. Aleatoriedad Física y Cuántica (LavaRand y Faro Cuántico de Bell del NIST)

1. **NIST & University of Colorado Boulder — Faro de Aleatoriedad Cuántica (`CURBy`):**
   - **Portal oficial en vivo (mencionado en el video base):** https://random.colorado.edu/
   - **NIST Interoperable Randomness Beacons Portal:** https://csrc.nist.gov/projects/interoperable-randomness-beacons
   - **Artículo en *Nature* (Peter Bierhorst et al., NIST, 2018):** *"Experimentally generated randomness certified by the impossibility of superluminal signals"*, *Nature* 556, 223–226. https://www.nature.com/articles/s41586-018-0019-0

2. **Experimento de Test de Bell Cósmico con Cuásares (David Kaiser et al., MIT, 2018):**
   - **Título:** *"Cosmic Bell Test Using Random Measurement Settings from High-Redshift Quasars"*
   - **Publicación:** *Physical Review Letters*, 121, 080403.
   - **Enlace APS:** https://journals.aps.org/prl/abstract/10.1103/PhysRevLett.121.080403

3. **Cloudflare `LavaRand` (Pared de Lámparas de Lava):**
   - **Documentación oficial del blog de ingeniería de Cloudflare:** *"Randomness 101: LavaRand in Production"*
   - **Enlace directo:** https://blog.cloudflare.com/randomness-101-lavarand-in-production/
