## Introducción

[ctranslate2](https://github.com/OpenNMT/CTranslate2) es una biblioteca optimizada para realizar inferencia con modelos de traducción automática neuronal, como los entrenados con OpenNMT o Marian, de forma rápida y eficiente en CPU y GPU. Está diseñada para facilitar la implementación de motores de traducción en producción, reduciendo significativamente el uso de memoria y el tiempo de respuesta.

En este tutorial vamos a explicar cómo convertir un modelo de traducción transformer entrenado con Marian a ctranslate2. Esta conversión permitirá utilizar motores Marian sin necesidad de poner en marcha un servidor marian y con mayor compatibilidad con diversos sistemas operativos.

## Componenetes necesarios

Para realizar esta conversión necesitamos los siguientes componentes:

* El modelo marian (tiene que ser tipo transformer en formato npz): model.npz
* Los vocabularios vocab-SL.yml y vocab-TL.yml, por ejemplo: vocab-es.yml y vocab-en.yml. También es necesario conocer la dimensión del vocabulario, por ejemplo, 32.000, 64.000 etc. Si no se sabe se puede contar con wc -l (darán cifras no exactas, por ejemplo, si en teoría los voabularios son de 32000, quizás dé 24.389 y 30.094.
* ctranslate2 instalado en el sistema. Seguid las instrucciones de [https://github.com/OpenNMT/CTranslate2](https://github.com/OpenNMT/CTranslate2]. Se puede instalar fácilmente
* El script [completeVocab.py](https://github.com/mtuoc/MTUOC-Marian-training/blob/main/completeVocab.py)

## Conversión del modelo

Es importante que trabajes siempre con copias de los archivos, ya que estos se modifican durante el proceso.

###1. Completación de los glosarios

Los glosarios tienen que tener el mismo tamaño y ajustarse al número exacto previsto en el entrenamiento. Entonces se tiene que ejecutar el script [completeVocab.py](https://github.com/mtuoc/MTUOC-Marian-training/blob/main/completeVocab.py)

'''
python3 completeVocab.py vocab-es.yml 32000
python3 completeVocab.py vocab-en.yml 32000
'''

###2. Conversión del modelo

Supongamos que tenemos el model.npz y los vocabularios con los tamaños completados en el subdirectorio convertmodel.

```ct2-marian-converter --model_path ./convertmodel/model.npz --vocab_paths ./convertmodel/vocab-es.yml ./convertmodel/vocab-en.yml --output_dir ctranslate2-model```

Este comandon crearé el directorio ctranslate2-model que contendrá el modelo convertido-