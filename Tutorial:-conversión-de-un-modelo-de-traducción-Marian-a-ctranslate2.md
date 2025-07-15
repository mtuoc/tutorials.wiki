## Introducción

[ctranslate2](https://github.com/OpenNMT/CTranslate2) es una biblioteca optimizada para realizar inferencia con modelos de traducción automática neuronal, como los entrenados con OpenNMT o Marian, de forma rápida y eficiente en CPU y GPU. Está diseñada para facilitar la implementación de motores de traducción en producción, reduciendo significativamente el uso de memoria y el tiempo de respuesta.

En este tutorial vamos a explicar cómo convertir un modelo de traducción transformer entrenado con Marian a ctranslate2. Esta conversión permitirá utilizar motores Marian sin necesidad de poner en marcha un servidor marian y con mayor compatibilidad con diversos sistemas operativos.

## Componenetes necesarios

Para realizar esta conversión necesitamos los siguientes componentes:

* El modelo marian (tiene que ser tipo transformer en formato npz): model.npz
* Los vocabularios vocab-SL.yml y vocab-TL.yml, por ejemplo: vocab-es.yml y vocab-en.yml. También es necesario conocer la dimensión del vocabulario, por ejemplo, 32.000, 64.000 etc. Si no se sabe se puede contar con wc -l (darán cifras no exactas, por ejemplo, si en teoría los voabularios son de 32000, quizás dé 24.389 y 30.094.
* ctranslate2 instalado en el sistema. Seguid las instrucciones de [https://github.com/OpenNMT/CTranslate2](https://github.com/OpenNMT/CTranslate2]. Se puede instalar fácilmente
* El script 