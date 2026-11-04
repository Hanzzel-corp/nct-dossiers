# Dossiers — Proyecto NCT

Resúmenes ejecutivos de tres obras del proyecto **NCT (Números Cuánticos Tridimensionales)**, desarrollado por José Zamora — Hanzzel Corp entre abril de 2024 y mayo de 2026 desde Argentina.

---

## Contenido

### `La_Quinta_Fuerza_Dossier.pdf` — 3 páginas

Resumen ejecutivo del libro técnico **La Quinta Fuerza Universal**. Contiene:

- Descripción del experimento de validación sobre NYU Depth V2.
- Resultados estadísticos: p < 0.01 en 30/30 corridas grouped block, p ≤ 0.017 en 24/24 corridas leave-one-cluster-out.
- Tabla de afinidades formales con literatura existente (Robbins 1956, Linde-Buzo-Gray 1980, Jacobs et al. 1991, Tan-Triggs 2010, van den Oord et al. 2017, entre otros).
- Cuatro niveles de afirmación con condiciones de falsabilidad explícitas.

### `NCT_La_gestacion_Dossier.pdf` — 3 páginas

Resumen ejecutivo del libro de proceso **NCT — La gestación de una idea**. Contiene:

- Cronología material del proyecto: abril 2024 a mayo 2026.
- **Tabla de estado real de los sistemas del proyecto** (pieza central): catorce sistemas clasificados en cuatro categorías — reproducible, funcional, prototipo, conceptual o visión.
- Lo que el libro afirma y lo que no afirma.
- Tabla de niveles de afirmación con condiciones de falsabilidad.

### `CQ_Dossier.pdf` — 3 páginas

Resumen ejecutivo del tercer libro **Curvibits Cuánticos — Diseño y simulación de una unidad de cómputo cuántico-inspirada**. Contiene:

- Definición operativa de los CQ con los cuatro parámetros geométricos (α curvatura, β acoplamiento, γ confinamiento, ε perturbación armónica).
- Hardware y escala efectiva: notebook THUNDEROBOT 911 Air, PennyLane con `default.qubit`, `num_qubits=10`, `num_dimensions=12`, algoritmo genético 100×100 generaciones.
- **Tabla de estado real de los componentes CQ** (pieza central): catorce componentes clasificados en las mismas cuatro categorías.
- Tres niveles de afirmación con condiciones de falsabilidad: implementación, robustez, programa de investigación.

---

## Sobre el proyecto

NCT es una representación discreta basada en un alfabeto de cuatro símbolos `{+, −, 0, ~}` aplicado a tres ejes geométricos. El experimento principal evalúa su uso como corrección residual sobre descriptores clásicos de discontinuidades en mapas de profundidad RGB-D; el resultado reportado es exploratorio y de magnitud modesta.

El proyecto se ubica, por afinidad técnica, en la línea de *quantum-inspired classical computing* (Tang 2018 y trabajos posteriores) — explora ideas de computación clásica inspirada en conceptos cuánticos, sin hardware cuántico ni afirmaciones de comportamiento cuántico físico.

Los **Curvibits Cuánticos** son la pieza más ambiciosa del proyecto en su forma actual: un diseño conceptual de unidad de cómputo cuántico-inspirada, con código Python auditable que corre en hardware doméstico usando PennyLane.

## Repositorios relacionados

- **Experimento principal** (código abierto, reproducible):
  [github.com/Hanzzel-corp/nct-depth-motif](https://github.com/Hanzzel-corp/nct-depth-motif)

- **Otros sistemas del proyecto**:
  [github.com/Hanzzel-corp](https://github.com/Hanzzel-corp)

## Libros completos

Las versiones completas de los tres libros del proyecto NCT **no están disponibles en este repositorio**:

- **La Quinta Fuerza Universal** (~65 páginas) — libro técnico con el experimento, su matemática completa y sus condiciones de falsabilidad.
- **NCT — La gestación de una idea** (~58 páginas) — bitácora del proceso de veinticinco meses.
- **Curvibits Cuánticos — Diseño y simulación de una unidad de cómputo cuántico-inspirada** (~35 páginas) — tercer libro sobre los CQ.

Para acceder a los libros completos, contactar al autor por la vía correspondiente.

## Copyright

© 2026 José Zamora — Hanzzel Corp. Todos los derechos reservados. Ver [`COPYRIGHT.txt`](./COPYRIGHT.txt) para detalles sobre usos permitidos y restringidos.

---

**Autor**: José Zamora · Hanzzel Corp · Adrogué, Buenos Aires, Argentina · Mayo 2026

---

## Dirección de investigación y autoría

**José Zamora — Investigador principal independiente (Independent Principal Investigator), Hanzzel Corp.**

Este repositorio es un proyecto individual del ecosistema Hanzzel Corp. La relación técnica de este proyecto con NCT, cuando existe, se limita al alcance descrito en esta documentación; la pertenencia institucional no implica integración adicional ni valida resultados más allá de la evidencia documentada aquí.
