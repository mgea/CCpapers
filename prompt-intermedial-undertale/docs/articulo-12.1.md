# Procesos creativos en la era de la inteligencia artificial: el prompt como interfaz intermedial entre ficción y realidad

**Autor:** Miguel Gea
**Ámbito:** Narrativa transmedia, comunicación digital y estética de los medios
**Versión:** Documento sintetizado (10–15 páginas), 1 de diciembre de 2026, **v12.1**

## Resumen

La incorporación de la **inteligencia artificial generativa** a la creación digital desplaza el eje del trabajo desde la manipulación directa de herramientas hacia la formulación de intenciones mediante lenguaje natural. Este artículo analiza el *prompt* como una **interfaz intermedial** (Rajewsky, 2005) que negocia entre la imaginación humana y las representaciones estadísticas del modelo para expandir universos ficcionales.

A partir de una genealogía de las interfaces creativas —desde el metamedio de Kay y Goldberg (1977) y el *creative coding* hasta el *prompt engineering*—, se examina la tensión entre expresividad, ambigüedad y control profundo, incluyendo los riesgos de estandarización estética y sesgo cultural. El marco teórico se aplica al universo de *Undertale* (Toby Fox, 2015) mediante una expansión narrativa protagonizada por *Papyrus* y *Sans* en una Granada histórica ficcionalizada (en diálogo con la Alhambra, Washington Irving y la narrativa museística de Jorge Carrión), empleando los cambios de estilo y el *glitch* como recursos expresivos. Finalmente, se propone que el *prompt* es solo el primer lenguaje de las interfaces generativas, cuya evolución apunta hacia modelos híbridos que integren expresión natural, precisión estructurada y adaptación progresiva al creador (Manovich, 2013, 2014).

**Palabras clave:** inteligencia artificial generativa; *prompt*; interfaz intermedial; narrativa transmedia; *glitch*; procesos creativos; *Undertale*.



## 1. Introducción: de la herramienta de edición al motor generativo

Durante la década de 1990, programas como Adobe Photoshop, Premiere o After Effects digitalizaron las herramientas del estudio analógico, manteniendo cada operación de edición bajo control directo del usuario (Manovich, 2001, 2013). La irrupción de la **inteligencia artificial generativa** introduce un cambio estructural: el usuario ya no ejecuta cada transformación paso a paso, sino que describe escenas, atmósferas o relaciones en lenguaje natural para que el sistema sintetice texto, imagen, sonido o vídeo.   

Como advierte Lev Manovich (2013), *el software no es un instrumento neutral, sino que condiciona la cultura al establecer las estructuras dentro de las cuales se producen los contenidos*. En los modelos generativos, dichas estructuras residen en los datos de entrenamiento y el espacio latente, desplazando el papel del creador desde la destreza técnica manual hacia la **dirección conceptual, la definición estética, la evaluación de resultados y la combinacion de posibilidades expresivas** (Manovich & Arielli, 2025).   

El principal desafío consiste en gestionar la tensión entre **expresividad y control**. El *prompt* no opera como una orden determinista, sino como una **interfaz de negociación intermedial** (Rajewsky, 2005) donde la polisemia del lenguaje humano interactúa con los cálculos probabilísticos del sistema. Desde la creatividad computacional de Margaret Boden (2004), formular *prompts* permite explorar y transformar espacios conceptuales mediante el lenguaje.   

Para contrastar esta hipótesis, el artículo se estructura en cuatro bloques: el **apartado 2** traza la evolución de las interfaces creativas desde el metamedio hasta el *prompt engineering*; el **apartado 3** analiza el *prompt* como interfaz por capas frente a la opacidad algorítmica y los sesgos estéticos; el **apartado 4** desarrolla la experimentación narrativa y audiovisual aplicada al universo de *Undertale* (Toby Fox, 2015); y el **apartado 5** recoge las conclusiones y la reflexión metodológica sobre la cocreación con IA.  

## 2. Genealogía de las interfaces de creación: del metamedio al prompt engineering

Cuando Alan Turing (1936) formuló la máquina universal, demostró que un mismo dispositivo podía ejecutar cualquier operación mediante instrucciones simbólicas. Décadas después, Kay y Goldberg (1977) concibieron el ordenador personal como un soporte dinámico que Manovich (2001) sistematizó como **metamedio**: una plataforma capaz de simular medios anteriores y engendrar nuevos lenguajes computacionales, como el cómic digital expandido (Gea, 2023).  

### 2.1. De la manipulación directa al código generativo

Tras las primeras interfaces de línea de comandos, las décadas de 1980 y 1990 consolidaron las interfaces gráficas de usuario (GUI) basadas en el paradigma WIMP (*Windows, Icons, Menus, Pointer*) y el principio de **manipulación directa** (Shneiderman, 1983). Operar con el ratón sobre metáforas de pinceles, capas o líneas de tiempo democratizó la producción audiovisual, aunque supeditó la creación a las funciones predefinidas por el software comercial (Manovich, 2013).   

![evolucion interfaces](./img/evolucion interfaces.jpg)

**Figura 1.** *Evolución de las interfaces para procesos creativos*. Elaboración propia.

A comienzos del siglo XXI, el **código generativo y el *creative coding*** —impulsado por entornos como Processing (Reas & Fry, 2007) u openFrameworks— desplazó el foco desde la manipulación de objetos hacia el diseño de reglas y sistemas dinámicos. En *Process Compendium* (2004–2010), Casey Reas demuestra que las instrucciones escritas en lenguaje natural sobre relaciones geométricas constituyen el núcleo conceptual de la obra antes de su traducción a código (Reas, 2010).   

<img src="./img/Compendium-process6.png" alt="Compendium-process6" style="zoom:30%;" />

**Figura 2.** *Process Compendium* (2004–2010), Casey Reas. Sistemas generativos basados en reglas de movimiento e interacción entre elementos geométricos. Secuencia de Process 6. Fuente: https://gray.reas.com/text

A diferencia del código formal —donde cada regla es explícita y auditable—, los modelos generativos actuales trasladan la instrucción al lenguaje natural manteniendo ocultos gran parte de sus mecanismos internos.   

### 2.2. Del código formal al prompt engineering

El *prompt* permite comunicar **intenciones creativas incompletas** sin traducirlas previamente a una secuencia exhaustiva de operaciones. Sin embargo, esta apertura introduce indeterminación: una misma frase genera resultados distintos según el modelo y el contexto. El *prompt engineering* se convierte así en una **programación de la intención** orientada a equilibrar apertura exploratoria y precisión técnica.   

Chang et al. (2023) identifican cuatro estrategias clave mediante las cuales los artistas estructuran esta práctica:   

- **El *prompt* como parte de la obra (*Prompts as Art*):** La pieza integra el binomio indivisible entre texto de entrada e imagen generada.   
- **Plantillas paramétricas (*Prompt Templates*):** Estructuras modulares con variables (*slots*) para explorar variaciones sistemáticas.   
- **Vocabulario especializado:** Léxicos técnicos de fotografía, iluminación, arquitectura o historia del arte (Oppenlaender, 2024) para navegar regiones precisas del espacio latente.   
- **Apropiación de errores (*Glitches*):** Uso deliberado de anomalías y distorsiones del modelo como recursos estéticos.   



### 2.3. La síntesis generativa y la transformación de los lenguajes audiovisuales

Los modelos de difusión para imagen (Ho et al., 2020; Rombach et al., 2022) y vídeo (Ho et al., 2022) permiten traducir descripciones textuales o referencias visuales entre distintos soportes. En la línea de la **remediación** de Bolter y Grusin (1999), la IA generativa reorganiza convenciones de medios previos mediante instrucciones lingüísticas. En este trabajo proponemos denominar **interfaz intermedial** a esta función mediadora del *prompt*, apoyándonos en el marco teórico de Rajewsky (2005) para analizar cómo un texto evoca y transforma los códigos expresivos de otros medios.   



## 3. El prompt como interfaz generativa: expresividad, control y profundidad



### 3.1. Entre ficción y realidad: la construcción de lo verosímil

La IA generativa disuelve la exigencia referencial de la fotografía clásica que Roland Barthes (1980) definió como *«esto ha sido»*, conectando con la hiperrealidad de Baudrillard (1981) y la postfotografía de Fontcuberta (2016). Al mismo tiempo, la relación entre ficción y realidad opera en doble sentido: permite ficcionalizar hechos o espacios reales y dotar de verosimilitud documental a escenas puramente imaginadas.   

<img src="./img/Evolucion GenAiok.jpg" alt="Evolucion GenAiok" style="zoom:35%;" />

**Fig 3.** Evolucion hacia hiperrealismo el IA generativa

Como señalan Manovich y Arielli (2025) al contrastar el test de Turing con el **test de Lovelace** (Bringsjord et al., 2001), la relevancia artística de un sistema generativo no reside solo en imitar la apariencia humana o fotográfica, sino en producir combinaciones inesperadas que desborden lo previsto inicialmente por el creador.   

### 3.2. Ficción, representación y coherencia

Intervenir sobre un universo ficcional exige respetar su arquitectura interna de personajes, reglas y expectativas (Ryan, 1992). La IA generativa permite tanto **expandir el universo narrativo** (añadiendo nuevos episodios o escenarios) como **transformar su representación visual**. El reto reside en equilibrar **identidad y variación**: definir qué rasgos esenciales preservan el reconocimiento del personaje y qué elementos pueden reescribirse mediante un proceso iterativo de ajuste.  

### 3.3. El lenguaje natural como interfaz expresiva

La principal fortaleza del lenguaje natural es su capacidad para operar como **interfaz de exploración** en fases tempranas, traduciendo intuiciones o atmósferas («una escena inquietante») sin exigir parámetros rígidos. Aquí la ambigüedad actúa como motor de descubrimiento, aunque reduce la previsibilidad.   

No obstante, esta superficie conversacional descansa sobre arquitecturas parcialmente opacas donde una mínima variación textual altera múltiples variables visuales de forma simultánea. Desde los Estudios Críticos del Código (Berry, 2011; Marino, 2006, 2020), la interfaz no es neutral: exige combinar el lenguaje abierto con restricciones, referencias visuales y marcos estructurados —como propone *Impromptu* (Morales et al., 2025)— para recuperar control operativo.   

### 3.4. Sesgos, convenciones y diversidad estética

La relación entre una instrucción y el resultado generado está mediada por **modelos complejos que operan como sistemas parcialmente opacos**. El usuario puede observar y modificar sus entradas, pero no controla directamente todos los procesos que determinan la salida.El entrenamiento estadístico sobre grandes repositorios visuales introduce tres limitaciones creativas que exigen vigilancia crítica:   

| **Dimensión**                                      | **Mecanismo en la IA generativa**                            | **Impacto creativo y cultural**                              |
| -------------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **Estética promedio** (Murrell, 2023)              | Convergencia hacia regularidades frecuentes y clichés visuales (como en *@insta_repeat*). | Homogeneización formal y pérdida de singularidad frente a soluciones convencionales. |
| **Sesgos semióticos** (Rubio, 2025)                | Asociación recurrente entre identidades sociales y rasgos físicos estereotipados. | Simplificación de identidades complejas bajo apariencia de norma visual. |
| **Desalineación cultural** (Bankov & Biggio, 2025) | Imposición de marcos interpretativos dominantes sobre contextos culturales diversos. | Fricción semiótica y descontextualización de los signos locales. |

<img src="https://camo.githubusercontent.com/bf7460ef3f1316180f7a03fc411d5c41d18d1f758f5a6eba1df3ead196de95bc/68747470733a2f2f696d616765732e73717561726573706163652d63646e2e636f6d2f636f6e74656e742f76312f3565313337363262303561656162343437386130373164352f34393564623731342d326533332d343361392d613836392d6466356365343131386234392f5468652b4167652b6f662b417665726167655f303030365f50656f706c652b2d2b496e666c75656e636572732e6a7067" style="zoom: 15%;" />

**Figura 4.** Repetición de convenciones visuales en fotografías de viajes e *influencers*. Recopilación de imágenes de la cuenta de Instagram @insta_repeat. análisis de Alex Murrell, *The age of average* (2023).

La segunda problemática afecta a la representación de identidades y grupos sociales. El análisis de imágenes generado a partir de instrucciones relacionadas con la identidad latina, publicado por Rubio (2025) en Factchequeado, muestra la recurrencia de determinados rasgos y convenciones visuales en los resultados de varios sistemas. Aunque este tipo de pruebas no debe interpretarse como una demostración universal sobre todos los modelos, permite observar cómo las asociaciones aprendidas pueden simplificar identidades complejas y convertir determinados estereotipos en soluciones visuales recurrentes.

<img src="https://files.factchequeado.com/factchequeado/uploads/2025/05/681b6b6b56314file-jpg.jpg" style="zoom:20%;" />  <img src="https://files.factchequeado.com/factchequeado/uploads/2025/05/681b6bc57df572-jpg.jpg" alt="latina" style="zoom:20%;" /> 

**Figura 5.** Representaciones generadas mediante IA a partir de la instrucción «mujer latina hermosa». Comparación de resultados de DALL·E 3 y Midjourney. Fuente: Rubio (2025), Factchequeado.

La tercera problemática corresponde a la **desalineación cultural**: la aplicación de marcos interpretativos dominantes a contextos que poseen otros sistemas de signos, referencias históricas y convenciones visuales. Desde la semiótica de la cultura, Bankov y Biggio (2025) permiten abordar la IA generativa como un espacio de fricción entre sistemas culturales heterogéneos. La generación puede reproducir signos reconocibles sin conservar necesariamente los contextos que les dan sentido.

Estas problemáticas no constituyen únicamente una cuestión de representación, sino también una limitación de la exploración creativa. Cuando el creador acepta los primeros resultados sin cuestionarlos, puede reproducir soluciones previsibles, patrones estereotipados y estilos dominantes. La evaluación crítica de las propuestas resulta, por tanto, necesaria para ampliar la diversidad estética y narrativa.

### 3.5. El *prompt* como interfaz por capas

Para articular libertad expresiva y precisión técnica, este trabajo propone concebir la evolución de las interfaces generativas en tres niveles progresivos:   

1. **Interfaz expresiva:** Basada en el lenguaje natural abierto; facilita formular intuiciones, metáforas e ideas incompletas.   
2. **Interfaz estructurada:** Incorpora parámetros, referencias visuales, jerarquías y restricciones explícitas para gobernar la continuidad y el estilo.   
3. **Interfaz adaptativa (horizonte de desarrollo):** Sistemas capaces de aprender las preferencias estéticas y patrones iterativos del creador para ajustar la mediación sin anular su autonomía.   

<img src="./img/prompt-capas.jpeg" alt="prompt-capas" style="zoom:30%;" />

**Figura 6.** *El prompt como interfaz generativa por capas.* Modelo de mediación iterativa entre la intención creativa, los niveles de abstracción de la interfaz (expresiva, estructurada y adaptativa), el sistema de inteligencia artificial y la evaluación humana que retroalimenta el proceso. Elaboración propia.

Esta organización permite entender el *prompt* como una etapa de una transformación más amplia. El lenguaje natural ofrece un primer espacio de expresión, pero puede combinarse con estructuras que permitan aumentar la precisión y con mecanismos de adaptación que faciliten la continuidad del trabajo creativo.

## 4. Experimentación narrativa: expansión intermedial de *Undertale*

### 4.1. De universo ficcional a una nueva propuesta narrativa

La experimentación toma como punto de partida *Undertale* (Toby Fox, 2015), un videojuego ampliamente reconocido por su particular construcción narrativa, sus personajes y la relación entre las decisiones del jugador y el desarrollo de la historia. En lugar de analizar nuevamente sus mecanismos de diseño, este trabajo propone explorar las posibilidades de expansión de su universo mediante IA generativa.

La propuesta se centra en la relación entre *Papyrus* y *Sans*, dos personajes cuyos comportamientos y personalidades ofrecen posibilidades para desarrollar una historia paralela. *Papyrus*, entusiasta y preocupado por demostrar sus capacidades, contrasta con la actitud despreocupada y enigmática de Sans. Esta diferencia permite construir una narración en torno a su relación como hermanos, sus formas de entender el mundo y los secretos que pueden existir entre ellos.

<img src="./img/Papyrus_sans_original.jpg" alt="Papyrus_sans_original" style="zoom:50%;" />

**Figura 7.** *Papyrus* y *Sans* de *Undertale* de https://undertale.fandom.com/

Como punto de partida visual y documental se toma el *Undertale Art Book*, que reúne bocetos, diseños y materiales relacionados con el desarrollo del videojuego (Fangamer, 2016). El libro adquiere también una función narrativa: aparece en un museo y se convierte en el objeto que desencadena el viaje de los protagonistas. Su presencia permite introducir una reflexión sobre los límites entre los personajes, sus representaciones y los distintos estados de un universo ficcional.

Esta idea conecta con el proyecto literario y expositivo de Jorge Carrión, que tiene en *Membrana* (2021) un antecedente fundamental. En esta novela, el autor imagina un museo del siglo XXI concebido y organizado por inteligencias artificiales, cuyo catálogo funciona como estructura narrativa para representar un futuro posible. Esta ficción constituye el punto de partida de *Todos los museos son novelas de ciencia ficción* (2022), proyecto que amplía aquel universo mediante un nuevo relato concebido para convertirse también en una exposición en el Centro José Guerrero de Granada. La propuesta de Carrión invita así a considerar el museo no solo como un lugar de conservación y exhibición, sino como un espacio capaz de generar relatos, establecer conexiones entre obras y disciplinas y explorar otras formas de relación entre ficción, memoria y realidad. Desde esta perspectiva, el museo puede convertirse en un escenario narrativo y en una puerta hacia otros mundos posibles.

### 4.2. Papyrus y Sans: un viaje entre universos narrativos

La experiencia narrativa comienza en el interior de un museo, tomando como referencia el Centro José Guerrero de Granada y el planteamiento de Jorge Carrión en *Membrana* (2021) y *Todos los museos son novelas de ciencia ficción* (2022). El visitante recorre el espacio expositivo hasta encontrar un ejemplar del *Undertale Art Book*. Al aproximarse al libro y descubrir sus imágenes, entra en contacto con *Papyrus* y *Sans*, que parecen dirigirse directamente a él desde el interior de sus páginas. Los dos personajes no se limitan a presentarse: buscan atraer al espectador hacia su universo mediante una propuesta que conecta con las aspiraciones de *Papyrus*: participar en una aventura y demostrar que merece formar parte de la Guardia Real. El libro funciona así como un umbral entre el espacio real del museo y el mundo ficcional del videojuego, mientras que el visitante deja de ocupar una posición exclusivamente contemplativa para convertirse en un posible participante de la historia.

La entrada en ese universo desencadena un salto temporal y espacial que conduce a una recreación de la Granada histórica, vinculada a la Alhambra y al imaginario literario de Washington Irving. Este escenario no se plantea como una representación histórica independiente, sino como un nuevo nivel dentro del universo de *Undertale*, comparable a *Snowdin*: un territorio con identidad visual, atmósfera, personajes y reglas propias. La historia y las leyendas de la Alhambra, junto con los relatos de *Cuentos de la Alhambra* (Irving, 1832), proporcionan los materiales culturales a partir de los cuales construir este espacio. 

En este nuevo escenario, *Papyrus* propone al visitante —y también a su hermano *Sans*— participar en una serie de pruebas para demostrar sus capacidades y obtener el reconocimiento necesario para convertirse en miembro de la Guardia Real. La promesa de acceder a ese puesto funciona como motor de la aventura y como mecanismo de implicación del espectador en el universo narrativo. Sin embargo, la presencia de *Papyrus* y *Sans* en la Granada histórica introduce una anomalía: ambos personajes, procedentes de un mundo de estética pixel art, aparecen en un contexto cultural y visual que no les pertenece originalmente. Su aspecto, sus movimientos y su relación con el entorno pueden alterar la representación de los espacios, como si el nuevo escenario estuviera experimentando una interferencia entre dos realidades. La aventura se construye así alrededor de ese encuentro: Granada se convierte en un nivel de *Undertale* y Papyrus y *Sans* son, al mismo tiempo, sus protagonistas y la anomalía que transforma el mundo que los recibe.

La relación entre ambos hermanos constituye el hilo emocional de la historia. Mientras *Papyrus* interpreta el viaje como una oportunidad para demostrar su valía, *Sans* parece conocer mejor que él la naturaleza de la anomalía y sus posibles consecuencias. Esta diferencia permite introducir situaciones humorísticas, momentos de complicidad y pequeños conflictos que desarrollan su relación sin necesidad de alterar los acontecimientos fundamentales del videojuego original.

La propuesta no pretende ampliar el canon oficial de *Undertale*, sino construir una interpretación creativa independiente que utiliza sus personajes y convenciones como punto de partida para explorar nuevas posibilidades narrativas.

### 4.3. El *glitch* como recurso narrativo y visual

El *glitch* constituye uno de los principales **recursos expresivos de la propuesta**. Habitualmente asociado a un error o una alteración del funcionamiento de un sistema digital, puede utilizarse también como elemento visual y narrativo. En este proyecto, el *glitch* representa la inestabilidad de los límites entre universos, medios y estilos de representación.

El tránsito desde el mundo de *Undertale* hacia Granada puede manifestarse mediante fragmentaciones de la imagen, cambios de resolución, discontinuidades en la representación de los personajes o alteraciones del espacio. El fallo deja de ser únicamente un problema técnico y adquiere una función dentro de la narración: señala que los personajes están atravesando una frontera.

La transformación visual de Papyrus y Sans puede organizarse mediante distintos estados. En su representación original, los personajes mantienen la estética pixel art característica del videojuego. En una segunda fase, pueden adquirir una apariencia de mayor resolución, con volumen, texturas y detalles que los aproximen a una representación tridimensional o cinematográfica. En una tercera fase, pueden aparecer elementos propios de una estética futurista o *cyberpunk*.

Estas variaciones no tienen por qué ser permanentes. El cambio de estilo puede utilizarse para mostrar que los personajes no se encuentran completamente integrados en el nuevo espacio. La alta resolución puede sugerir que se están adaptando a un mundo diferente, mientras que el retorno al pixel art puede representar una recuperación de su identidad original o una inestabilidad en el proceso de transformación.

El *glitch* funciona, por tanto, como un estado intermedio entre representaciones. No se limita a añadir ruido visual, sino que permite expresar una transición narrativa. La imagen puede fragmentarse, cambiar de resolución o recuperar elementos de su apariencia inicial para señalar que la identidad del personaje se encuentra en transformación.

La propuesta contempla que *Papyrus* pueda mostrar cierta preferencia por las versiones más espectaculares de su apariencia, mientras que *Sans* acepte con mayor naturalidad las imperfecciones y las discontinuidades. Esta diferencia permite que el recurso visual tenga también una dimensión de caracterización.

No todo error generado debe convertirse automáticamente en un elemento creativo. Una deformación que dificulte la comprensión de la escena o destruya la identidad de un personaje puede resultar simplemente un fallo. El interés aparece cuando la alteración puede interpretarse, seleccionarse y relacionarse con una intención narrativa.

### 4.4. El *prompt* como lenguaje de expansión

En esta experimentación, el *prompt* no se concibe únicamente como una instrucción externa para obtener imágenes o textos. **Se plantea como parte del lenguaje de la obra, porque permite establecer relaciones entre personajes, escenarios, acciones, estilos y transformaciones.**

La formulación de instrucciones puede organizarse mediante una estructura sencilla que combine varios elementos:

- Personaje.
- Lugar.
- Acción.
- Estilo visual.
- Transformación o anomalía.

Esta organización puede utilizarse como punto de partida para formular instrucciones más abiertas o más precisas según las necesidades de cada escena. Por ejemplo, se puede solicitar una representación de Papyrus en un espacio inspirado en la Alhambra, describir una acción concreta y añadir una alteración visual que sugiera su tránsito entre universos.

Como recurso experimental, se propone utilizar una forma de escritura breve separada por barras, denominada provisionalmente *slash storytelling*. No se presenta como una técnica consolidada, sino como una convención de trabajo para organizar los componentes del *prompt* y facilitar la combinación de elementos.

Un ejemplo de estructura sería:

*Papyrus / Alhambra / prueba de la Guardia Real / estética cyberpunk / glitch de transición.*

Esta formulación permite mantener identificables los componentes principales sin describir por completo el resultado. La intención es explorar cómo el sistema interpreta la relación entre ellos y qué soluciones visuales propone.

La experimentación puede alternar instrucciones estructuradas con otras deliberadamente ambiguas. Las primeras permiten comprobar el grado de control sobre la representación; las segundas facilitan la exploración de asociaciones y soluciones inesperadas. La comparación entre ambas puede ayudar a identificar qué tipo de formulación resulta más adecuado para cada fase del proceso.

En este sentido, el *prompt* no se limita a describir imágenes, sino que participa en la construcción del universo narrativo. Una transformación visual puede motivar una nueva escena; una respuesta inesperada puede sugerir una característica del personaje; una combinación de referencias puede abrir una posibilidad que no se había previsto. En estos casos, el proceso de generación no se limita a ilustrar una historia ya terminada, sino que interviene en su desarrollo. El creador selecciona, interpreta y reorganiza esas propuestas para integrarlas en la expansión.

### 4.5. Desarrollo audiovisual y transformación de los personajes

La dimensión audiovisual permite hacer visible la transformación de los personajes y de los espacios que atraviesan. Se plantea una evolución desde una representación cyberpunk, con apariencia tridimensional y mayor definición, hacia versiones progresivamente más cercanas al lenguaje visual original de *Undertale*, incluyendo tratamientos en blanco y negro y representaciones de baja resolución.

Esta evolución puede desarrollarse mediante una secuencia de imágenes y animaciones que muestre los cambios de apariencia como parte del viaje. La transición entre estilos no tiene por qué ser completamente fluida: las interrupciones, las distorsiones y los cambios bruscos pueden reforzar la sensación de que los personajes están atravesando diferentes niveles de realidad.

<img src="./img/secuencia_papyrus.jpeg" alt="secuencia_papyrus" style="zoom: 30%;" />

**Figura 8.** Secuencia de transformación de Papyrus. Elaboración propia.

La experimentación contempla también la reinterpretación de escenarios de Granada y de la Alhambra, los espacios históricos pueden combinarse con elementos del universo de *Undertale* y con referencias a la literatura de Irving, dando lugar a representaciones que no corresponden a una reconstrucción documental, sino a una ficción visual.

Como **expansión transmedial**, esta línea de experimentación se conecta con el Trabajo Fin de Máster de Gonzales Cadillo (2026) que se centra en la *Adaptación de los Cuentos de la Alhambra de Washington Irving mediante Inteligencia Artificial Generativa para impulsar la lectura en los niños y rescatar la memoria colectiva de Granada*. El proyecto explora las posibilidades de la inteligencia artificial generativa para trasladar el imaginario literario de Irving a nuevos formatos audiovisuales y acercarlo al público infantil, poniendo en relación la adaptación literaria, la divulgación cultural y la recuperación de la memoria colectiva de Granada.

La conexión entre ambos trabajos se establece a partir de un **espacio cultural compartido**: la Alhambra y el universo literario construido por Irving. Mientras el TFM de Gonzales Cadillo aborda la adaptación de los relatos desde una perspectiva orientada a la lectura infantil y a la difusión del patrimonio cultural, la propuesta de *Undertale* incorpora ese mismo imaginario como escenario de una *expansión ficcional.* Granada deja de funcionar únicamente como referente geográfico e histórico para convertirse en un territorio narrativo reinterpretado desde las convenciones visuales y las reglas del videojuego.

Esta relación permite explorar dos formas complementarias de mediación generativa. En una, la IA interviene en la adaptación de un universo literario a nuevos formatos audiovisuales; en la otra, facilita la incorporación de ese universo a una ficción procedente de otro medio. En ambos casos, el *prompt* actúa como instrumento para establecer relaciones entre textos, imágenes, personajes y contextos culturales, y para orientar su transformación hacia nuevas formas de representación.

El resultado buscado es una narración que pueda desplegarse mediante texto, imagen y animación, aprovechando las posibilidades específicas de cada medio. El cómic puede desarrollar los diálogos y las relaciones entre los hermanos; las imágenes pueden mostrar las transformaciones de los personajes y los escenarios; y la animación puede representar el tránsito entre sus distintas apariencias.

### 4.6. Evaluación y documentación experimental

La experimentación plantea dos cuestiones complementarias. La primera es cómo mantener la identidad de personajes conocidos cuando se trasladan a contextos narrativos y visuales diferentes. La segunda es cómo aprovechar las variaciones inesperadas de la IA para ampliar una historia sin perder su coherencia.

Para analizar la experimentación se propone una matriz que permita registrar las instrucciones, los resultados y las decisiones tomadas durante el proceso. Su función es evitar que la valoración dependa exclusivamente de la impresión subjetiva ante una imagen o un texto generado.

La matriz se organiza en dos bloques: evaluación narrativa y evaluación audiovisual. Ambos comparten algunos criterios, aunque incorporan aspectos específicos de cada tipo de resultado.

**Tabla 1. Criterios de evaluación de la expansión narrativa**

| Criterio                                  | Aspecto que se evalúa                                        |
| ----------------------------------------- | ------------------------------------------------------------ |
| Identidad de los personajes               | Conservación de los rasgos y características que permiten reconocer a Papyrus y Sans |
| Coherencia con el universo de referencia  | Relación de la propuesta con las reglas y elementos de *Undertale* |
| Coherencia narrativa                      | Continuidad entre acontecimientos, motivaciones y relaciones entre personajes |
| Creatividad y aportación                  | Capacidad de introducir situaciones, relaciones o soluciones que amplíen la propuesta |
| Adaptación al medio                       | Adecuación del contenido a relato, cómic o formato interactivo |
| Control del proceso                       | Capacidad de orientar los resultados mediante instrucciones y revisiones |
| Valor de las propuestas                   | Relevancia de los resultados para el desarrollo de la narración |
| Aprovechamiento de resultados inesperados | Capacidad de interpretar y utilizar propuestas no previstas  |
| Trazabilidad                              | Posibilidad de reconstruir las instrucciones, versiones y decisiones |

**Tabla 2. Criterios de evaluación de la transformación audiovisual**

| Criterio                                  | Aspecto que se evalúa                                        |
| ----------------------------------------- | ------------------------------------------------------------ |
| Identidad visual                          | Conservación de los rasgos reconocibles de los personajes    |
| Coherencia con el diseño original         | Relación entre la reinterpretación y las referencias de *Undertale* |
| Coherencia visual                         | Adecuación de estilo, composición, iluminación y elementos de la escena |
| Continuidad espacial y temporal           | Estabilidad de personajes y escenarios entre imágenes o planos |
| Creatividad y aportación                  | Capacidad de la transformación para proponer soluciones visuales significativas |
| Control del proceso                       | Posibilidad de orientar y corregir los resultados            |
| Valor de las propuestas                   | Relevancia de las imágenes o secuencias para la obra         |
| Aprovechamiento de resultados inesperados | Integración expresiva de variaciones no previstas            |
| Trazabilidad                              | Registro de modelos, versiones, instrucciones y decisiones   |

Los criterios pueden valorarse mediante una escala de cinco niveles (de 1: muy deficiente a 5: Excelente). 

La escala permite organizar la observación, pero no debe interpretarse como una medida objetiva y universal de creatividad. Las puntuaciones se acompañarán de comentarios que expliquen las razones de cada valoración. Tampoco se propone sumar automáticamente todos los valores para obtener una clasificación general: los criterios tienen funciones diferentes y deben analizarse en relación con los objetivos de cada prueba.

El registro experimental deberá incluir, como mínimo, la instrucción utilizada, la fecha de generación, el sistema y la versión del modelo, los parámetros disponibles, las referencias incorporadas, el resultado obtenido y la decisión adoptada. También se documentarán los resultados descartados y las incidencias relevantes.

Se distinguirán tres tipos de materiales: **resultados generados directamente por el sistema**, **resultados modificados** posteriormente y **composiciones que combinan distintos elementos**. Esta distinción permitirá identificar con mayor claridad qué operaciones corresponden al sistema y cuáles proceden de decisiones humanas.

La documentación del proyecto se organiza en el repositorio público de GitHub **prompt-intermedial-undertale** (Gea, 2026). El repositorio está destinado a reunir la metodología, las instrucciones, las iteraciones, los materiales de referencia, los resultados y las decisiones de edición. El contenido está organizado con una estructura para diferenciar las salidas directas de los modelos, los materiales editados y las composiciones híbridas, así como los registros de evaluación y trazabilidad. La documentación se actualizará conforme avance el trabajo.

El objetivo de esta documentación no es proponer una reproducibilidad exacta. Los modelos generativos pueden cambiar y producir resultados diferentes incluso cuando se utilizan instrucciones similares. Se pretende facilitar la trazabilidad del proceso y permitir que otras personas comprendan las condiciones en las que se han obtenido y seleccionado los materiales. Cuando exista una versión estable del conjunto de datos y materiales, podrá archivarse mediante un servicio como Zenodo para obtener un identificador persistente.

## 5. Discusión y conclusiones

### 5.1  El *prompt* como interfaz narrativa e intermedial

La experimentación plantea una forma de entender la IA generativa que va más allá de su utilización como herramienta para producir textos, imágenes o vídeos. En el caso desarrollado, **el *prompt* participa en la construcción de una historia y en la relación entre distintos universos narrativos**. Las instrucciones permiten conectar personajes, escenarios y referencias culturales, pero también explorar cambios de identidad y de representación.

La expansión de *Undertale* a través de la historia de Papyrus y Sans permite observar cómo un universo ficcional puede entrar en contacto con otros imaginarios sin perder necesariamente sus elementos reconocibles. En el caso planteado, el universo de *Undertale* se conecta con Granada y con los relatos de Washington Irving mediante una expansión que combina elementos procedentes de distintos contextos. El museo y el libro funcionan como umbrales narrativos de conexión entre las imágenes, los objetos y los mundos de ficción. 

El *prompt* participa en este proceso porque permite formular y explorar las relaciones entre esos elementos. Una instrucción puede servir para generar una escena, pero también para descubrir una posibilidad narrativa o sugerir una transformación que después se incorpora al relato. La interacción entre formulación y respuesta puede contribuir así a la construcción de la obra.

Esta función no elimina la importancia de la dirección humana. El sistema puede proponer combinaciones, pero corresponde al creador decidir qué elementos resultan pertinentes, cómo se relacionan con el universo de referencia y qué función desempeñan dentro de la narración.

### 5.2. Productividad y creatividad: generar más no significa crear mejor

La disponibilidad de sistemas generativos **permite producir un número elevado de alternativas en un tiempo reducido**. Esta capacidad facilita la exploración de estilos, composiciones y posibilidades narrativas, **pero no garantiza por sí misma un resultado más creativo**.

Sánchez-López, Méndiz-Rojas y San Cornelio (2026) analizan cómo la literatura científica ha descrito esta transformación. Su revisión identifica una relación entre inteligencia artificial, productividad ampliada, iteración rápida y expansión de los espacios de posibilidades, al mismo tiempo que señala tensiones en torno a la autoría, la originalidad, el reconocimiento y la legitimidad. Esta perspectiva resulta útil para interpretar la experimentación propuesta: la generación de numerosas versiones de Papyrus o Sans no constituye, por sí sola, una expansión creativa. Es necesario determinar qué resultados aportan algo a la narración, qué transformaciones mantienen la identidad de los personajes y qué variaciones abren nuevas posibilidades expresivas.

La creatividad se desplaza así, al menos parcialmente, hacia actividades de dirección, selección, interpretación, edición y evaluación. El interés de la IA generativa no reside únicamente en producir más rápido, sino en ampliar el campo de posibilidades que el creador puede explorar. El valor de esa ampliación depende de la capacidad para reconocer, transformar e integrar las propuestas relevantes.

### 5.3. El *glitch* como recurso expresivo

La experimentación también permite reconsiderar el error como un posible elemento del lenguaje audiovisual. El *glitch* puede representar una interrupción, una transición o una pérdida temporal de estabilidad. En el proyecto, su función consiste en hacer visible la relación entre universos ficcionales y sistemas de representación.

El cambio de resolución y de estilo no se utiliza únicamente como variación estética. Puede expresar el modo en que los personajes se adaptan a un nuevo espacio o la dificultad de mantener su identidad durante el tránsito. De este modo, **el *glitch* se incorpora a la narración y puede adquirir una función de caracterización**.

No obstante, es importante mantener una distinción entre el error como incidencia y el error como recurso. La incorporación de una anomalía requiere una decisión creativa. Su valor no procede exclusivamente de su carácter inesperado, sino de la relación que establece con la obra.

### 5.4. La frontera entre ficción y realidad

La combinación de personajes ficticios con espacios reales permite **explorar una frontera cada vez más flexible entre ficción y realidad**. Granada y la Alhambra ofrecen un referente cultural reconocible que puede integrarse en una narración fantástica sin perder necesariamente sus características espaciales e históricas.

La IA generativa facilita la construcción de representaciones que mezclan estos referentes. Sin embargo, la apariencia documental de una imagen no debe confundirse con su condición de registro. La propuesta utiliza lugares y referencias culturales reales como materiales de una expansión ficcional y debe mantener esa distinción en la presentación de los resultados.

Este aspecto adquiere especial importancia cuando las imágenes generadas pueden confundirse con fotografías o documentos. La claridad sobre el carácter ficcional de los materiales y la identificación de las intervenciones generativas forman parte de una práctica responsable.

### 5.5. Hacia nuevas interfaces creativas

El *prompt* en lenguaje natural puede considerarse **uno de los primeros lenguajes expresivos de las interfaces generativas**. Su flexibilidad facilita la comunicación de intenciones todavía incompletas, pero sus ambigüedades pueden dificultar el control de los resultados. La combinación con parámetros, referencias y estructuras más formales permite imaginar interfaces capaces de equilibrar exploración y precisión.

En este sentido, pueden distinguirse tres niveles complementarios: **la interfaz expresiva**, que facilita la formulación abierta de intenciones; **la interfaz estructurada**, que incorpora restricciones y relaciones explícitas; y **una posible interfaz adaptativa**, capaz de tener en cuenta progresivamente las preferencias y decisiones del creador.

Esta última posibilidad debe entenderse como una línea de evolución y no como una capacidad general ya resuelta. Su desarrollo plantearía también cuestiones sobre la transparencia, la autonomía del usuario, la gestión de datos y el control sobre las decisiones creativas.

La principal aportación de la propuesta es plantear que **el *prompt* puede convertirse en un componente del lenguaje de una obra y no limitarse a ser una orden técnica**. En una expansión ficcional, puede conectar mundos, orientar transformaciones y facilitar que las respuestas inesperadas se conviertan en nuevas posibilidades narrativas. Sin embargo, esa función exige una dirección creativa capaz de evaluar los resultados y mantener la coherencia del conjunto.

El *prompt* no es el destino de la interfaz generativa, sino uno de sus primeros lenguajes expresivos. Su evolución podría conducir a interfaces que combinen la libertad del lenguaje natural, la precisión de los lenguajes estructurados y la adaptación progresiva a las intenciones creativas.



### 5.6. Metodología en el proceso de creación del artículo



Este artículo se ha desarrollado también como una experiencia de experimentación con procesos creativos guiados por inteligencia artificial generativa. Una de sus premisas iniciales ha sido explorar hasta qué punto el diálogo con estos sistemas puede intervenir en la construcción de una investigación, no solo como herramienta de asistencia a la escritura, sino como medio para explorar ideas, establecer conexiones, revisar planteamientos y desarrollar nuevas perspectivas.

El proceso ha implicado más de seis iteraciones profundas con IA generativa que se pueden consultar en documentación del repositorio de GitHub. Estas revisiones han ido más allá de la corrección lingüística o la reorganización formal del texto: han afectado a su enfoque conceptual, a la formulación de la hipótesis, a la interpretación del caso práctico y a la relación entre los distintos apartados. La evolución puede sintetizarse en seis momentos especialmente relevantes:

1. **Del** ***prompt*** **como instrucción al** ***prompt*** **como interfaz creativa.** El planteamiento inicial atendía principalmente al uso del lenguaje natural para solicitar contenidos a un sistema generativo. Durante las revisiones, esta perspectiva se amplió para considerar el *prompt* una interfaz entre la intención creativa y las posibilidades del sistema, con capacidad para expresar contextos, asociaciones, metáforas y planteamientos todavía incompletos.
2. **De la generación de contenidos a la exploración intermedial.** La reflexión dejó de centrarse exclusivamente en la obtención de imágenes o textos para abordar la posibilidad de relacionar universos ficcionales, personajes, escenarios y códigos expresivos procedentes de distintos medios. Este cambio permitió consolidar el caso de *Undertale* como una experiencia de expansión narrativa en diálogo con el imaginario cultural y literario de Granada.
3. **Apropiación creativa de los errores y ambigüedad del** ***prompt***. El desarrollo del caso práctico permitió explorar cómo la ambigüedad de las instrucciones puede generar resultados inesperados que, en lugar de considerarse necesariamente errores que deben corregirse, pueden ser apropiados e incorporados al proceso creativo (Chang et al., 2023). Los cambios de resolución, los *glitches*, las deformaciones y las inconsistencias entre estilos visuales podían convertirse así en recursos para representar el desplazamiento de Papyrus y Sans entre universos ficcionales diferentes. La anomalía dejaba de ser únicamente un defecto de generación para adquirir un valor narrativo: hacía visible la fricción entre el lenguaje visual de *Undertale* y la representación del contexto histórico y cultural de Granada. Esta perspectiva permitió entender el *prompt* ambiguo no solo como una fuente de imprecisión, sino también como un mecanismo para provocar situaciones visuales no completamente previstas y explorar después su potencial mediante la selección y la intervención del autor.
4. **De la ambigüedad como limitación a la ambigüedad como recurso expresivo.** Las iteraciones permitieron profundizar en la doble condición del lenguaje natural: su falta de precisión puede dificultar el control de los resultados, pero también abre posibilidades de asociación y exploración que no siempre surgirían mediante instrucciones completamente cerradas. Esta reflexión condujo a considerar la **tensión entre expresividad y control** como uno de los ejes centrales del artículo.
5. **De la cantidad de resultados a la importancia de la evaluación humana.** La experiencia de trabajo puso de manifiesto que la generación de numerosas alternativas no garantiza por sí misma un resultado creativo satisfactorio. Fue necesario revisar, descartar, reformular y seleccionar las propuestas, además de corregir conexiones imprecisas y mantener la coherencia conceptual del texto. Esta constatación reforzó la importancia de la dirección y el criterio del investigador durante todo el proceso.
6. **De la IA como objeto de estudio a la propia escritura como experiencia experimental.** Finalmente, se incorporó la elaboración del artículo como parte de la investigación. El diálogo iterativo con la IA permitió observar directamente cómo las propuestas generadas pueden modificar el enfoque de un trabajo, sugerir relaciones no previstas y contribuir a reformular sus argumentos. Al mismo tiempo, mostró la necesidad de mantener una evaluación crítica de cada aportación.

Desde esta perspectiva, el proceso puede describirse como una forma de **cocreación asistida por IA**, aunque esta denominación requiere una precisión: no implica atribuir al sistema la misma capacidad de decisión, responsabilidad o autoría que al investigador. La IA ha intervenido en la generación de alternativas, la reformulación de ideas y la exploración de posibilidades; el autor ha mantenido la dirección intelectual del trabajo, ha valorado las propuestas, ha decidido cuáles incorporar y asume la responsabilidad de la versión final. El propio proceso de escritura se convierte así en una experiencia que complementa el caso práctico de *Undertale*: en ambos, el *prompt* funciona como punto de partida de un proceso abierto, cuyo resultado depende tanto de las posibilidades generativas del sistema como de las decisiones de quien orienta, interpreta y evalúa sus respuestas.



## Bibliografía

Bankov, K., & Biggio, F. (2025). The cultural explosion of AI: Navigating the intersection of artificial intelligence, society, and culture from a semiotic and interdisciplinary perspective. *Digital Age in Semiotics & Communication, 8*, 7–18. https://doi.org/10.33919/dasc.25.8.1

Barthes, R. (1980). *La chambre claire. Note sur la photographie*. Gallimard / Seuil.

Baudrillard, J. (1981). *Simulacres et simulation*. Galilée.

Berry, D. M. (2011). *The Philosophy of Software: Code and Mediation in the Digital Age*. Palgrave Macmillan.

Boden, M. A. (2004). *The Creative Mind: Myths and Mechanisms* (2.ª ed.). Routledge.

Bolter, J. D., & Grusin, R. (1999). *Remediation: Understanding New Media*. MIT Press.

Bringsjord, S., Bello, P., & Ferrucci, D. (2001). Creativity, the Turing test, and the (better) Lovelace Test. *Minds and Machines, 11*, 3–27.

Carrión, J. (2021). *Membrana*. Galaxia Gutenberg.

Carrión, J. (2022). Todos los museos son novelas de ciencia ficción [Basado en la exposición del Centro José Guerrero https://centroguerrero.es/expos/todos-los-museos-son-novelas-de-ciencia-ficcion/]. Galaxia Gutenberg.

Chang, M., Druga, S., Fiannaca, A., Vergani, P., Kulkarni, C., Cai, C., & Terry, M. (2023). The prompt artists. En *Proceedings of the 15th Conference on Creativity and Cognition* (pp. 75–87). Association for Computing Machinery. https://doi.org/10.1145/3591196.3593515

Fontcuberta, J. (2016). *La furia de las imágenes. Notas sobre la postfotografía*. Galaxia Gutenberg.

Gea, Miguel (2023) *El Cómic digital expandido: técnicas de producción mediante crowdsourcing* en Gómez-Pérez, F.J. (ed.), El hipersector audiovisual-TIC. Una aproximación multidisciplinar. Salamanca: Comunicación Social Ediciones y Publicaciones. 2025 ISBN: 978-84-17600-88-4 D.O.I.:https://doi.org/10.52495/c9.emcs.43.c49  Enlace: https://mgea.github.io/CCpapers/#/e-comic/

Gea, M. (2026). *Prompt intermedial: experimentación con IA generativa a partir de Undertale* [Repositorio de investigación]. GitHub. https://mgea.github.io/CCpapers/#/prompt-intermedial-undertale

Gonzalez-Cadillo,M. (2026). *Adaptación de los Cuentos de la Alhambra de Washington Irving mediante Inteligencia Artificial Generativa para impulsar la lectura en los niños y rescatar la memoria colectiva de Granada*, Trabajo Fin de Máster, Director: Miguel Gea. Máster en Nuevos Medios Interactivos y Periodismo Multimedia de la Universidad de Granada durante el curso académico 2025/2026, Web provisional:  https://depict-film-58121399.figma.site

Ho, J., Jain, A., & Abbeel, P. (2020). Denoising diffusion probabilistic models. *Advances in Neural Information Processing Systems, 33*, 6840–6851.

Ho, J., Chan, W., Saharia, C., Whang, J., Gao, R., Gritsenko, A., Kingma, D. P., Poole, B., Norouzi, M., Fleet, D. J., & Salimans, T. (2022). *Video diffusion models*. arXiv:2204.03458. https://arxiv.org/abs/2204.03458

Irving, W. (1832). *The Alhambra: A Series of Tales and Sketches of the Moors and Spaniards*. Carey & Lea.

Kay, A., & Goldberg, A. (1977). Personal dynamic media. *Computer, 10*(3), 31–41. https://doi.org/10.1109/C-M.1977.217672

Manovich, L. (2001). *The Language of New Media*. MIT Press.

Manovich, L. (2013). *Software Takes Command*. Bloomsbury Academic.

Manovich, L. (2014). Who is an artist in the software era? *Manovich.net*. http://manovich.net/index.php/projects/who-is-an-artist-in-software-era

Manovich, L., & Arielli, E. (2025). *Estética artificial: IA generativa, arte y medios visuales*. Akal. (Obra original publicada en 2024).

Marino, M. C. (2006). Critical code studies. *Electronic Book Review*.

Marino, M. C. (2020). *Critical Code Studies*. MIT Press. https://doi.org/10.7551/mitpress/12122.001.0001

Morales, S., Clarisó, R., & Cabot, J. (2025). Impromptu: A framework for model-driven prompt engineering. *Software and Systems Modeling, 24*, 1627–1645. https://doi.org/10.1007/s10270-024-01235-4

Murrell, A. (2023, 20 de marzo). *The age of average*. https://www.alexmurrell.co.uk/articles/the-age-of-average

Oppenlaender, J. (2024). A taxonomy of prompt modifiers for text-to-image generation. *Behaviour & Information Technology, 43*(15), 3763–3776. https://doi.org/10.1080/0144929X.2023.2286532

Rajewsky, I. O. (2005). Intermediality, intertextuality, and remediation: A literary perspective on intermediality. *Intermédialités*, (6), 43–64. https://doi.org/10.7202/1005505ar

Reas, C. (2010). *Process Compendium 2004–2010*. REAS.com. https://gray.reas.com/compendium_text/

Reas, C., & Fry, B. (2007). *Processing: A Programming Handbook for Visual Designers and Artists*. MIT Press.

Rombach, R., Blattmann, A., Lorenz, D., Esser, P., & Ommer, B. (2022). High-resolution image synthesis with latent diffusion models. En *Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition* (pp. 10684–10695).

Rubio, I. (2025, 7 de mayo). Belleza, género y edad: así retrata la IA generativa la diversidad de las personas latinas. *Factchequeado*. https://factchequeado.com/teexplicamos/20250507/ia-imagenes-diversidad-latinos/

Ryan, M.-L. (1992). *Possible Worlds, Artificial Intelligence, and Narrative Theory*. Indiana University Press.

Sánchez-López, I., Méndiz-Rojas, H., & San Cornelio, G. (2026). Expanded productivity, contested authority: creativity and AI in high-impact research. *AI & SOCIETY, 41*, 10127–10141. https://doi.org/10.1007/s00146-026-03213-4

Shneiderman, B. (1983). Direct manipulation: A step beyond programming languages. *Computer, 16*(8), 57–69. https://doi.org/10.1109/MC.1983.1654471

Toby Fox. (2015). *Undertale* [Videojuego]. Toby Fox.

Turing, A. M. (1936). On computable numbers, with an application to the Entscheidungsproblem. *Proceedings of the London Mathematical Society, s2-42*(1), 230–265. https://doi.org/10.1112/plms/s2-42.1.230

**Referencias de materiales del proyecto**

Fangamer. (2016). *Undertale Art Book*. https://www.fangamer.com/products/undertale-art-book

Undertale fandom (s. f.) https://undertale.fandom.com/

Undertale. (s. f.). *Official website: Help*. https://undertale.com/help/

Adaptación Cuentos Alhambra para fomentar lectura infantil (2026)  https://depict-film-58121399.figma.site 

*Prompt intermedial: experimentación con IA generativa a partir de Undertale* [Repositorio de investigación] https://mgea.github.io/CCpapers/#/prompt-intermedial-undertale

