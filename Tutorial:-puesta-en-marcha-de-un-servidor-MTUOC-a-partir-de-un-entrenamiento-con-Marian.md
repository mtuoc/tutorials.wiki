# 1. Introducción

En este tutorial se explica el procedimiento para poner en marcha un [servidor MTUOC](https://github.com/mtuoc/MTUOC-server) a partir de un entrenamiento realizado con [Marian](https://marian-nmt.github.io/) y considerando que el preprocesamiento del corpus se ha realizado con [MTUOC-corpus-preprocessing](https://github.com/mtuoc/MTUOC-corpus-preprocessing) utilizando [SentencePiece]. Para otras configuraciones el procedimiento será similar y se tendrán que ajustar algunos detalles.

# 2. Archivos necesarios

En el tutorial proporcionamos los enlaces a todos los archivos necesarios de un entrenamiento español-inglés, a partir del corpus NTEU. También proporcionamos algunos archivos intermedios por si alguien desea replicar todos los pasos de entrenamiento. Concretamente hemos utilizado los siguientes dos corpus:

* [Compilation of English-Spanish; Castilian parallel corpora resources used for training of NTEU Machine Translation engines. Tier 3.](https://elrc-share.eu/repository/browse/compilation-of-english-spanish-castilian-parallel-corpora-resources-used-for-training-of-nteu-machine-translation-engines-tier-3/5b8439a61ad811ec9c1a00155d02670620c7c38191204af6a9e39cf58f04919f/)
* [Compilation of English-Spanish parallel corpora resources used for training of NTEU Machine Translation engines.](https://elrc-share.eu/repository/browse/compilation-of-english-spanish-parallel-corpora-resources-used-for-training-of-nteu-machine-translation-engines/8301cd7cef1d11eb9c1a00155d026706af0199628020459f8c8a8fdbc12d25d7/)

Estos corpus se han convertido de TMX a texto tabulado, se han concatenado y se han eliminado las repeticiones, obteniendo el corpus [NTEU-uniq-eng-spa.txt](lpg.uoc.edu/tutorials/MTUOC-server-Marian/NTEU-uniq-eng-spa.txt.gz), de 18.759.269 segmentos. Este corpus se ha pasado por un proceso de rescoring utilizando [MTUOC-PCorpus-rescorer-txt.py y MTUOC-PCorpus-selector-txt.py](https://github.com/mtuoc/MTUOC-PCorpus-rescorer) y utilizando un índice de 0.75 para todos los parámetros, hemos obtenido el corpus [NTEU-rescored-075075075-eng-spa.txt](lpg.uoc.edu/tutorials/MTUOC-server-Marian/NTEU-rescored-075075075-eng-spa.txt.gz) de 14.484.106 segmentos.

Para el corpus de validación se ha utilizado [Flores+](https://github.com/openlanguagedata/flores). Hemos hecho un `paste` de [dev.eng_Latn](https://raw.githubusercontent.com/mtuoc/tutorials/refs/heads/main/MTUOC-server-Marian/dev.eng_Latn) y [dev.spa_Latn](https://raw.githubusercontent.com/mtuoc/tutorials/refs/heads/main/MTUOC-server-Marian/dev.spa_Latn) para obtener el conjunto de valiación [val-eng-spa.txt](https://raw.githubusercontent.com/mtuoc/tutorials/refs/heads/main/MTUOC-server-Marian/val-eng-spa.txt).

En la siguiente carpeta comprimida: [preprocessing-NTEU-eng-spa.zip](lpg.uoc.edu/tutorials/MTUOC-server-Marian/preprocessing-NTEU-eng-spa.zip) podemos obtener los archivos necesarios procedentes del preprocesamiento.

En la seguiente carpeta comprimida podemos obtener los archivos resultantes del entrenamiento, con la excepción que hemos eliminado la mayoría de los modelos intermedios y los corpus de entrenamiento, para reducir el tamaño resultante: [training-NTEU-spa-eng.zip](lpg.uoc.edu/tutorials/MTUOC-server-Marian/training-NTEU-spa-eng.zip)

# 3. Archivos importantes resultantes del entrenamiento

Una vez realizado en entrenamiento tendremos una serie de archivos muy importantes para poder poner en marcha el servidor:

* Vocabularios: vocab-es.yml y vocab-en.yml
* Modelos resultantes de los diferentes checkpoints:  model.iterXXXXX.npz (donde XXXXX indica el paso del checkpoint).
* Modelos finales: model.npz y dado que hemos utilizado dos métricas de validación, los mejores modelos según estas métricas, en nuestro caso model.npz.best-bleu-detok.npz y model.npz.best-cross-entropy.npz.

Es habitual recuperar un número de modelos.iter, como por ejemplo 3, los que tengan mejores valores de una determinada métrica de validación, para evaluar un motor que utilice un _ensemble_ de estos modelos.

Esto se puede hacer con el programa [getBestCheckpoint.py](https://raw.githubusercontent.com/mtuoc/MTUOC-Marian-training/refs/heads/main/getBestCheckpoint.py), de la siguiente manera:

`python3 getBestCheckpoint.py valid.log bleu-detok 3`

Que nos devuelve los tres modelos con mejor bleu-detok:

```
1290000 32.636
1270000 32.4479
1310000 32.4363
model.iter1290000.npz model.iter1270000.npz model.iter1310000.npz
```

En los archivos del entrenamiento ya encontraréis únicamente estos modelos, junto con los finales.

# 4. Archivos necesarios del preprocesamiento

Para poder poner en marcha el servidor necesitaremos los siguientes archivos resultantes del preprocesamiento (y que podéis descargar del enlace indicado en la introducción):

* spmodel.model
* tc.es

# 5. Montaje del servidor


 