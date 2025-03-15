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