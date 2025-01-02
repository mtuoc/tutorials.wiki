# Introducción

Para entrenar sistemas TAN necesitaremos disponer de un corpus paralelo de tamaño suficiente. Existen diversos repositorios en Internet de donde podemos obtener corpus paralelos para diversos pares de lenguas y especialidades. Existen diversos repositorios que disponen de corpus paralelos para su descarga libre. Como veremos hay uno que destaca entre todos ellos: Opus Corpus, aunque hay también otras opciones interesantes.

En este tutorial también veremos los principales formatos en los que se distribuyen estos corpus paralelos.

# Lectura recomendada

[Tiedemann, J. (2022). From open parallel corpora to public translation tools: The success story of OPUS. In _LIVE and LEARN: Festschrift in honor of Lars Borin_ (pp. 133-138). University of Göteborg.](https://helda.helsinki.fi/server/api/core/bitstreams/bcc5e5f6-f7a0-40f0-8651-796c8178c658/content)

# Opus Corpus

Hay un repositorio que destaca principalmente: [Opus Corpora](https://opus.nlpl.eu/). Acceded a este recurso e inspeccionadlo detenidamente. Como veréis, hay un buscador donde podéis poner la lengua de partida y la de llegada. Si ponés de partida Inglés y de llegada Español, y observad cuántos corpus salen. Os aparece una tabla con estadísticas básicas de número de segmentos y tokens. Es importante que cada nombre de corpus es un enlace y al clicar váis a una página donde se explican los detalles del corpus especificado.

Un aspecto muy importante a tener en cuenta sobre estos corpus es que la lengua de partida del corpus no tiene porqué ser la lengua real original y la de llegada la traducción. Por ejemplo en un corpus inglés - español, en un segmento quizás sea el inglés el original y el español la traducida, pero en otro puede ser alrevés o incluso que las dos lenguas sean en realidad la traducción de una tercera lengua que sería el original. Mirando la descripcio detallada del corpus podremos saber, o mejor dicho, intuir, si son en realidad los origininales o no.

Otro aspecto es que algunos de los corpus son realmente enormes y la descarga necesita bastante tiempo y necesitas además bastante disco duro en el ordenador.

Ahora bajad algun corpus pequeño, por ejemplo el EMEA con poco más de 1M de segmentos (no bajéis ahora el ELRC-EMEA, que es mucho más grande. Veréis que lo podéis bajar en formato Moses y en formato TMX. Bajad los dos formatos, descomprimid los archivos si es necesario y observad (abriéndolo en un buen editor de textos (un poco más adelante pongo algunos consejos sobre qué editores de texto son adecuados). Un poco más adelante en este tutorial explicamos todos los detalles sobre estos formatos y cómo pasar de uno al otro.



