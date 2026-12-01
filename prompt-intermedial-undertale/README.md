# Procesos creativos en la era de la inteligencia artificial: el *prompt* como interfaz intermedial entre ficción y realidad
(prompt-intermedial-undertale)

**Autor:** Miguel Gea (Universidad de Granada)  
**Ámbito:** Narrativa Transmedia, Comunicación Digital y Estética de los Medios  
**Estado del proyecto:** Manuscrito en revisión (v11.2 — Noviembre 2026)  

---

## Descripción del proyecto

Este repositorio reúne la documentación metodológica, las cadenas de instrucciones (*prompts*), las iteraciones visuales y las matrices de evaluación asociadas al artículo *"Procesos creativos en la era de la inteligencia artificial: el prompt como interfaz intermedial entre ficción y realidad"*.

La investigación analiza el *prompt* en lenguaje natural como una **interfaz intermedial** (Rajewsky, 2005) que negocia entre la intención creativa humana y las representaciones estadísticas de los modelos generativos. A partir del universo ficcional de *Undertale* (Toby Fox, 2015), se desarrolla un laboratorio experimental articulado en dos ejes:

1. **Expansión narrativa transmedia:** Historia paralela protagonizada por *Papyrus* y *Sans* que conecta el espacio museístico contemporáneo (inspirado en el Centro José Guerrero de Granada y la obra de Jorge Carrión) con el imaginario histórico y literario de la Alhambra (*Cuentos de la Alhambra*, Washington Irving).
2. **Transformación audiovisual sintética:** Exploración de la transición estilística entre *pixel art*, representación tridimensional/cinematográfica y estética *cyberpunk*, utilizando el *glitch* como recurso narrativo de frontera entre mundos.

---

## Estructura del repositorio

El archivo experimental sigue la clasificación metodológica descrita en el **Apartado 4.6** del artículo, diferenciando tres tipos de materiales para garantizar la trazabilidad entre intervención humana y generación algorítmica:

* [**`/docs`**](https://mgea.github.io/CCpapers/#/prompt-intermedial-undertale/docs/readme.md): Versión *preprint* del artículo, esquemas conceptuales (interfaz por capas: expresiva, estructurada y adaptativa) y referencias bibliográficas

  * [Versión larga (12.0)](https://mgea.github.io/CCpapers/#/prompt-intermedial-undertale/docs/articulo-12.0.md) 
  * [Versión resumida (12.1)](](https://mgea.github.io/CCpapers/#/prompt-intermedial-undertale/docs/articulo-12.1.md) )

  
* **`/prompts`**: Registro estructurado de instrucciones, incluyendo pruebas de *slash storytelling* (`Personaje / Lugar / Acción / Estilo / Anomalía`), *turnaround prompts* y variaciones de ambigüedad controlada.
* **`/media`**:
  * `01_raw_ai/`: Salidas directas obtenidas de los modelos generativos (incluyendo descartes relevantes).
  * `02_edited/`: Materiales sometidos a ajustes de imagen, *inpainting* o corrección manual.
  * `03_hybrid_compositions/`: Piezas finales integradas en formato cómic, láminas de personaje y secuencias audiovisuales.
* **`/evaluacion`**: Matrices de valoración (escala 1–5) para la expansión narrativa (Tabla 1) y la transformación audiovisual (Tabla 2), con registro de fecha, modelo, versión, parámetros y decisiones editoriales.

---

## Registro de trazabilidad (Metodología)

Cada entrada experimental documentada en `/evaluacion` recoge los siguientes campos mínimos:
* **ID y Fecha de generación**
* **Modelo y versión** (p. ej., Midjourney, FLUX, Sora, Runway)
* **Instrucción (*prompt*) y parámetros técnicos** (`--ar`, `--seed`, `--sref`, `--cref`, etc.)
* **Materiales de referencia** (*Undertale Art Book*, fotografía documental de la Alhambra)
* **Clasificación del material** (`raw_ai` / `edited` / `hybrid`)
* **Evaluación y decisión** (aceptado, iterado o descartado por pérdida de identidad/coherencia)

---

## Cómo citar este trabajo

Si utilizas la metodología, las matrices de evaluación o los materiales de este repositorio, por favor cita el trabajo como:

> Gea, M. (2026). *Procesos creativos en la era de la inteligencia artificial: el prompt como interfaz intermedial entre ficción y realidad* [Repositorio de investigación]. GitHub. https://github.com/mgea/prompt-intermedial-undertale

*(Una vez publicada la versión definitiva, este repositorio contará con identificador persistente DOI a través de Zenodo).*

---

## Licencia y aviso sobre propiedad intelectual

* La metodología, textos académicos y matrices de evaluación se distribuyen bajo licencia Creative Commons CCBYNCSA
* *Undertale*, *Papyrus* y *Sans* son propiedad intelectual de **Toby Fox** (2015). Los materiales derivados alojados en este repositorio tienen fines exclusivamente académicos, experimentales y de investigación sin ánimo de lucro.
