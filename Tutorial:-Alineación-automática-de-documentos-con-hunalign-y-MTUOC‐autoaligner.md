# 1. Introducción

En este tutorial vamos a aprender a alinear documentos con [Hunalign](https://github.com/danielvarga/hunalign), un programa que tiene ya muchos años pero que se continúa utilizando muy activamente en la creación de corpus paralelos. Es un programa en Terminal que nos permitirá tener un mayor control sobre todo el proceso y alinear un gran número de documentos a la vez de una manera muy ágil. Dado que el proceso de alineación automática con Hunalign requiere realizar diversos pasos manuales anteriores y posteriores al uso de Hunalign, dentro del proyecto MTUOC se ha creado una herramienta denominada MTUOC-autoaligner-hunalign que permite realizar todos los pasos necesarios y configurarlos mediante un archivo yaml.

# 2. Lectura recomendada

[D. Varga, L. Németh, P. Halácsy, A. Kornai, V. Trón, V. Nagy (2005). Parallel corpora for medium density languages In Proceedings of the RANLP 2005, pages 590-596.](https://github.com/danielvarga/hunalign/blob/master/www.kornai.com/Papers/ranlp05parallel.pdf)

# 3. Pasos genéricos de alineación de documentos

En la sección anterior hemos aprendido a utilizar LF-Aligner, un programa que se basa en el famoso programa [hunalign](https://github.com/danielvarga/hunalign). En esta sección vamos a aprender a utilizar directamente hunalign, lo que nos permitirá alinear un gran número de documentos en un solo paso. Pero hunalign, a diferencia de LF-Aligner, únicamente alinia los documentos, pero hay una serie de pasos genéricos que tendremos que realizar nosotros mismos. Los pasos genéricos para la alineación de documentos son:

1. Conversión de los archivos a texto.
2. Segmentación de los archivos de texto. En general querremos tener una alineación a nivel de oración o segmento, por lo que será necesario dividir el texto del documento, que de habitualmente está organizado en párrafos, en segmentos u oraciones.
3. Alineación propiamente dicha, que la realizaremos con hunalign. El programa relacionará los segmentos del archivo original con los segmentos del archivo traducido.
4. Selección de los segmentos, basada en un índice de calidad que ofrece hunalign para cada segmento.
5. Conversión de la alineación al formato requerido. Al finalizar el proceso tendremos un archivo de texto tabulado que quizás necesitemos convertir en algún otro formato, como por ejemplo TMX.

MTUOC-autoaligner-hunalign permite realizar los pasos del 2 al 4 de manera automática en un solo paso. Los paso 1 i 5 los tendremos que realizar con programas auxiliares.

Un aspecto muy importante a tener en cuenta para poder alinear una gran candidad de documentos es que los documentos en una y otra lengua o bien:

* tienen exactamente los mismo nombres, es decir por ejemplo, tenemos el documento en ingles documentoA.docx y su correspondiente en español se llama también documentoA.docx, y de la misma manera para todos los documentos.
* los nombres difieren en un sufijo (normalmente indicativo de la lengua) antes de la extensió, como por ejemplo cuando tenemos el documento documentoA-eng.docx para el inglés y el documentoA-spa.docx para el español.

# 4. Archivos necesarios

## 4.1. Documentos a alinear

En este apartado aprenderemos a alinear unos 260 pares de documentos docx que podéis encontrar en los siguientes archivos comprimidos:

* [2023-en.zip](https://github.com/mtuoc/tutorials/blob/main/Hunalign/2023-en.zip)
* [2023-es.zip](https://github.com/mtuoc/tutorials/blob/main/Hunalign/2023-es.zip)

Descarga y descomprime estos archivos.

## 4.2. Diccionarios de alineación

Hunalign necesita un diccionario de alineación que consiste en palabras o expresiones en la lengua de partida y de llegada separadas por @ (pero con la lengua de llegada en primer lugar). El uso del diccionario es obligatorio, pero en caso de no disponer de uno, se puede utilizar el diccionario vacío null.dic que se distribuye con [MTUOC-aligner](https://github.com/mtuoc/MTUOC-aligner). Pero el proyecto MTUOC proporciona los siguientes diccionarios:

### Diccionarios hunapertium

Estos diccionarios se han creado a partir de los diccionarios de transferencia del sistema de traducción [Apertium](https://www.apertium.org). Estos diccionarios y los scripts para crearlos se pueden obtener del siguiente repositorio: [https://github.com/aoliverg/hunapertium](https://github.com/aoliverg/hunapertium).

### Diccionarios a partir de los diccionarios MUSE

También es posible crear los diccionarios de alineación a partir de los diccionarios proporcionados por el proyecto [MUSE](https://github.com/facebookresearch/MUSE). En este caso tenemos dos tipos de diccionarios

#### Diccionarios bilingües entre diversas lenguas

Son los siguientes diccionarios:

**European languages in every direction**

|   src-tgt  | German | English | Spanish | French | Italian | Portuguese |
|:----------:|:------:|:-------:|:-------:|:------:|:-------:|:----------:|
| German | - |[full](https://dl.fbaipublicfiles.com/arrival/dictionaries/de-en.txt) [train](https://dl.fbaipublicfiles.com/arrival/dictionaries/de-en.0-5000.txt) [test](https://dl.fbaipublicfiles.com/arrival/dictionaries/de-en.5000-6500.txt)|[full](https://dl.fbaipublicfiles.com/arrival/dictionaries/de-es.txt) [train](https://dl.fbaipublicfiles.com/arrival/dictionaries/de-es.0-5000.txt) [test](https://dl.fbaipublicfiles.com/arrival/dictionaries/de-es.5000-6500.txt)|[full](https://dl.fbaipublicfiles.com/arrival/dictionaries/de-fr.txt) [train](https://dl.fbaipublicfiles.com/arrival/dictionaries/de-fr.0-5000.txt) [test](https://dl.fbaipublicfiles.com/arrival/dictionaries/de-fr.5000-6500.txt)|[full](https://dl.fbaipublicfiles.com/arrival/dictionaries/de-it.txt) [train](https://dl.fbaipublicfiles.com/arrival/dictionaries/de-it.0-5000.txt) [test](https://dl.fbaipublicfiles.com/arrival/dictionaries/de-it.5000-6500.txt)|[full](https://dl.fbaipublicfiles.com/arrival/dictionaries/de-pt.txt) [train](https://dl.fbaipublicfiles.com/arrival/dictionaries/de-pt.0-5000.txt) [test](https://dl.fbaipublicfiles.com/arrival/dictionaries/de-pt.5000-6500.txt)|
| English |[full](https://dl.fbaipublicfiles.com/arrival/dictionaries/en-de.txt) [train](https://dl.fbaipublicfiles.com/arrival/dictionaries/en-de.0-5000.txt) [test](https://dl.fbaipublicfiles.com/arrival/dictionaries/en-de.5000-6500.txt)| - |[full](https://dl.fbaipublicfiles.com/arrival/dictionaries/en-es.txt) [train](https://dl.fbaipublicfiles.com/arrival/dictionaries/en-es.0-5000.txt) [test](https://dl.fbaipublicfiles.com/arrival/dictionaries/en-es.5000-6500.txt)|[full](https://dl.fbaipublicfiles.com/arrival/dictionaries/en-fr.txt) [train](https://dl.fbaipublicfiles.com/arrival/dictionaries/en-fr.0-5000.txt) [test](https://dl.fbaipublicfiles.com/arrival/dictionaries/en-fr.5000-6500.txt)|[full](https://dl.fbaipublicfiles.com/arrival/dictionaries/en-it.txt) [train](https://dl.fbaipublicfiles.com/arrival/dictionaries/en-it.0-5000.txt) [test](https://dl.fbaipublicfiles.com/arrival/dictionaries/en-it.5000-6500.txt)|[full](https://dl.fbaipublicfiles.com/arrival/dictionaries/en-pt.txt) [train](https://dl.fbaipublicfiles.com/arrival/dictionaries/en-pt.0-5000.txt) [test](https://dl.fbaipublicfiles.com/arrival/dictionaries/en-pt.5000-6500.txt)|
| Spanish |[full](https://dl.fbaipublicfiles.com/arrival/dictionaries/es-de.txt) [train](https://dl.fbaipublicfiles.com/arrival/dictionaries/es-de.0-5000.txt) [test](https://dl.fbaipublicfiles.com/arrival/dictionaries/es-de.5000-6500.txt)|[full](https://dl.fbaipublicfiles.com/arrival/dictionaries/es-en.txt) [train](https://dl.fbaipublicfiles.com/arrival/dictionaries/es-en.0-5000.txt) [test](https://dl.fbaipublicfiles.com/arrival/dictionaries/es-en.5000-6500.txt)| - |[full](https://dl.fbaipublicfiles.com/arrival/dictionaries/es-fr.txt) [train](https://dl.fbaipublicfiles.com/arrival/dictionaries/es-fr.0-5000.txt) [test](https://dl.fbaipublicfiles.com/arrival/dictionaries/es-fr.5000-6500.txt)|[full](https://dl.fbaipublicfiles.com/arrival/dictionaries/es-it.txt) [train](https://dl.fbaipublicfiles.com/arrival/dictionaries/es-it.0-5000.txt) [test](https://dl.fbaipublicfiles.com/arrival/dictionaries/es-it.5000-6500.txt)|[full](https://dl.fbaipublicfiles.com/arrival/dictionaries/es-pt.txt) [train](https://dl.fbaipublicfiles.com/arrival/dictionaries/es-pt.0-5000.txt) [test](https://dl.fbaipublicfiles.com/arrival/dictionaries/es-pt.5000-6500.txt)|
| French |[full](https://dl.fbaipublicfiles.com/arrival/dictionaries/fr-de.txt) [train](https://dl.fbaipublicfiles.com/arrival/dictionaries/fr-de.0-5000.txt) [test](https://dl.fbaipublicfiles.com/arrival/dictionaries/fr-de.5000-6500.txt)|[full](https://dl.fbaipublicfiles.com/arrival/dictionaries/fr-en.txt) [train](https://dl.fbaipublicfiles.com/arrival/dictionaries/fr-en.0-5000.txt) [test](https://dl.fbaipublicfiles.com/arrival/dictionaries/fr-en.5000-6500.txt)|[full](https://dl.fbaipublicfiles.com/arrival/dictionaries/fr-es.txt) [train](https://dl.fbaipublicfiles.com/arrival/dictionaries/fr-es.0-5000.txt) [test](https://dl.fbaipublicfiles.com/arrival/dictionaries/fr-es.5000-6500.txt)| - |[full](https://dl.fbaipublicfiles.com/arrival/dictionaries/fr-it.txt) [train](https://dl.fbaipublicfiles.com/arrival/dictionaries/fr-it.0-5000.txt) [test](https://dl.fbaipublicfiles.com/arrival/dictionaries/fr-it.5000-6500.txt)|[full](https://dl.fbaipublicfiles.com/arrival/dictionaries/fr-pt.txt) [train](https://dl.fbaipublicfiles.com/arrival/dictionaries/fr-pt.0-5000.txt) [test](https://dl.fbaipublicfiles.com/arrival/dictionaries/fr-pt.5000-6500.txt)|
| Italian |[full](https://dl.fbaipublicfiles.com/arrival/dictionaries/it-de.txt) [train](https://dl.fbaipublicfiles.com/arrival/dictionaries/it-de.0-5000.txt) [test](https://dl.fbaipublicfiles.com/arrival/dictionaries/it-de.5000-6500.txt)|[full](https://dl.fbaipublicfiles.com/arrival/dictionaries/it-en.txt) [train](https://dl.fbaipublicfiles.com/arrival/dictionaries/it-en.0-5000.txt) [test](https://dl.fbaipublicfiles.com/arrival/dictionaries/it-en.5000-6500.txt)|[full](https://dl.fbaipublicfiles.com/arrival/dictionaries/it-es.txt) [train](https://dl.fbaipublicfiles.com/arrival/dictionaries/it-es.0-5000.txt) [test](https://dl.fbaipublicfiles.com/arrival/dictionaries/it-es.5000-6500.txt)|[full](https://dl.fbaipublicfiles.com/arrival/dictionaries/it-fr.txt) [train](https://dl.fbaipublicfiles.com/arrival/dictionaries/it-fr.0-5000.txt) [test](https://dl.fbaipublicfiles.com/arrival/dictionaries/it-fr.5000-6500.txt)| - |[full](https://dl.fbaipublicfiles.com/arrival/dictionaries/it-pt.txt) [train](https://dl.fbaipublicfiles.com/arrival/dictionaries/it-pt.0-5000.txt) [test](https://dl.fbaipublicfiles.com/arrival/dictionaries/it-pt.5000-6500.txt)|
| Portuguese |[full](https://dl.fbaipublicfiles.com/arrival/dictionaries/pt-de.txt) [train](https://dl.fbaipublicfiles.com/arrival/dictionaries/pt-de.0-5000.txt) [test](https://dl.fbaipublicfiles.com/arrival/dictionaries/pt-de.5000-6500.txt)|[full](https://dl.fbaipublicfiles.com/arrival/dictionaries/pt-en.txt) [train](https://dl.fbaipublicfiles.com/arrival/dictionaries/pt-en.0-5000.txt) [test](https://dl.fbaipublicfiles.com/arrival/dictionaries/pt-en.5000-6500.txt)|[full](https://dl.fbaipublicfiles.com/arrival/dictionaries/pt-es.txt) [train](https://dl.fbaipublicfiles.com/arrival/dictionaries/pt-es.0-5000.txt) [test](https://dl.fbaipublicfiles.com/arrival/dictionaries/pt-es.5000-6500.txt)|[full](https://dl.fbaipublicfiles.com/arrival/dictionaries/pt-fr.txt) [train](https://dl.fbaipublicfiles.com/arrival/dictionaries/pt-fr.0-5000.txt) [test](https://dl.fbaipublicfiles.com/arrival/dictionaries/pt-fr.5000-6500.txt)|[full](https://dl.fbaipublicfiles.com/arrival/dictionaries/pt-it.txt) [train](https://dl.fbaipublicfiles.com/arrival/dictionaries/pt-it.0-5000.txt) [test](https://dl.fbaipublicfiles.com/arrival/dictionaries/pt-it.5000-6500.txt)| - |

Si nos interesa concretamente uno de estos diccionarios podemos descargar la versión _full_ y convertirlo mediante el programa MUSE2Hunalign que se distribuye con [MTUOC-aligner](https://github.com/mtuoc/MTUOC-aligner). Este programa se distribuye en versión Terminal, que pide como primer parámetro el archivo que contiene el diccionario MUSE y como segundo parámetro el archivo de diccionario de alineación resultante, pro ejemplo:

`python MUSE2Hunalign.py en-es.txt dictali-eng-spa.txt`

Donde en el archivo dictali-eng-spa.txt tendremos el diccionario de alineación en el formato requerido por Hunalign.

Este programa también se distribuye en versió con una interfaz gráfica sencilla (y en versiones ejecutables para diversos sistemas operativos en la Releases recientes):  MUSE2HunalignGUI. Cuando se pone en marcha aparece la siguiente interfaz gráfica:

![](https://github.com/mtuoc/tutorials/blob/main/images/MUSE2Hunalign.JPG)

donde tendremos que indicar el archivo MUSE y el de salida y hacer clic en el botón **Process**.

```