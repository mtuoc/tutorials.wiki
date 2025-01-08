# Introducción

Un aspecto muy importante de un sistema de traducción automática es la capacidad de traducir oraciones que contengan etiquetas HTML/XML y que la traducción contenga esas mismas etiquetas en el lugar adecuado. En un entorno productivo se traducen formatos de documentos complejos, como pueden ser docx u odt, que contienen muchísimas etiquetas. Si las etiquetas no se recuperan en su lugar correcto el documento traducido tendrás un formato diferente y a menudo contendrá errores que harán que ni siquiera se pueda abrir. Por ejemplo, si nuestro sistema de traducción recibe la oración:

```This is a <b>simple</b> test.```

La traducción al español tendrá que ser algo del estilo:

```Esta es una prueba <b>sencilla</b>```

Los sistemas basados en reglas, los estadísticos y algunas tipologías de neuronales (como s2s), pueden devolver, además de la traducción una alineación entre los _tokens_ de la oración original y traducida sin etiquetas. En nuestras oraciones los tokens serían:

```This is a simple test .```

```1 2 3 4 5 6```

Y en español:

```Esta es una prueba sencilla .```

```1 2 3 4 5 6```

Y la alineación:

```1-1 2-2 3-3 4-5 5-4 6-6```

Con esta información de alineación un algorimo puede deducir que las etiquetas \<b\> y \</b\> están entre el _token_ 4 del original, pero que tendrán que estar entre el 5 de la traducción.

Los sistemas neuronales basados en la tipología Transformers no son capaces de devolver una alineación correcta junto con la traducción. Una solución a esto es entrenar el sistema con _guided aligment_, es decir, dedicar una de las capas de la red neuronal a entrenar un sistema que sea capaz de devolver las alineaciones.

Pero es posible que ya dispongamos de un modelo entrenado sin _guided alignment_ que queramos aprovechar. En este caso podemos entrear un modelo de [fast_align](https://github.com/clab/fast_align), que sea capaz de calcular la alineación a partir de la oración original sin etiquetas y la oración traducida automáticamente sin etiquetas. MTUOC-server puede llamar a un algoritmo que obtenga esta información de fast_align y recuperar las etiquetas.

En este tutorial aprenderemos a entrenar un modelo de alineación a partir de un corpus paralelo.

# Obtención de fast_align

Fast_align se puede obtener y compilar de [https://github.com/clab/fast_align](https://github.com/clab/fast_align)

Puedes obtener fast_align compilado para diversos sistemas operativos y los scripts que utilizaremos en este tutorial de [https://github.com/mtuoc/MTUOC_fast_align](https://github.com/mtuoc/MTUOC_fast_align)

# Creación del modelo de alineación

Partiremos de un corpus paralelo en formato Moses del par de lenguas de interés y de la temática del modelo de traducción que queremos utilizar. Si es un modelo entrenado por nosotros, podremos utilizar el mismo corpus de entrenamiento. No es necesario entrenar el modelo de alineación con corpus de gran tamaño, pueden ser suficiente unos 5 millones de segmentos, e incluso menos. Si el corpus es mucho más grande, el proceso de entrenamiento será lento y el modelo creado demasiado pesado.

Los dos corpus a alinear (el correspondiente a la lengua 1 y el correspondiente a la lengua 2) se tiene que convertir en un único archivo en un formato:

```segmento_L1 ||| segmento_L2```

pero donde los segmentos estén tokenizados previamente. Conviene tokenizar el corpus con el mismo tokenizador que se utilizará en el MTUOC-server. En este ejemplo utilizamos los tokenizadores propios del proyecto MTUOC:

```cat corpus.en | python3 MTUOC_tokenizer_eng.py > corpus.tok.en```

```cat corpus.en | python3 MTUOC_tokenizer_eng.py > corpus.tok.en```

Ahora podemos crear el archivo de dos maneras diferentes:

* Directamente en el Terminal de Linux:

```paste corpus.tok.en corpus.tok.es | sed 's/\t/ ||| /' > train.toalign```

O bien mediante el script de Python mergefiles.py que se distribuye en los archivos de esta semana:

```python3 mergefiles.py corpus.tok.en corpus.tok.es > train.toalign```

Ahora podemos alinear los corpus y obtener los parámetros de entrenamiento escribiendo:

```./fast_align -i train.toalign -d -v -o -p align-en-es_params >train.sp.en.es.align 2> align-en-es_err```

Y si queremos también la alineación inversa:

```./fast_align -i train.toalign -r -d -v -o -p align-es-en_params >train.sp.es.en.align 2> align-es-en_err```


