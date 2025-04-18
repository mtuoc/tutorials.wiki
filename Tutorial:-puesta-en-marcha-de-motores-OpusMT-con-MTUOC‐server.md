# 1. Introducción

En este tutorial vamos a aprender a poner en marcha motores de traducción automática neuronal con el servidor MTUOC-server. Este proceso es muy sencillo, ya que cuando se configura correctamente el servidor indicando qué motor neuronal se quiere utilizar, el programa descarga automáticamente el modelo y lo pone en marcha.

Recuerda que puedes obtener MTUOC-server del repositorio: [https://github.com/mtuoc/mtUOC-server](https://github.com/mtuoc/mtUOC-server). El servidor se distribuye en código fuente y también en binarios para Windows y próximamente también para MacOs y Linux. Aunque vayas a utilizar las versiones ejecutables, es imprescindible también descargar el código fuente, ya que incluye otros archivos y binarios imprescindibles para el funcionamiento. Una vez descargado el código fuente descarga el binario en el mismo directorio. Si tienes un intérprete de Python versión 3 instalado en tu ordenador, también puedes ejecutar directamente el código fuente, previa instalación de los prerequisitos que están en el archivo requirements.txt de la distribución. Puede ser aconsejable crear un entorno virtual de Pyhton para ejecutar el servidor.

# 2. Lectura recomendada

Es interesante leer el artículo relacionado con los motores de traducción automática OpusMT:

[Tiedemann, J., Aulamo, M., Bakshandaeva, D., Boggia, M., Grönroos, S. A., Nieminen, T., ... & Virpioja, S. (2024). Democratizing neural machine translation with OPUS-MT. Language Resources and Evaluation, 58(2), 713-755.](https://link.springer.com/article/10.1007/s10579-023-09704-w)

# 3. Puesta en marcha de motores bilingües

La mayoría de motores disponibles en OpusMT son bilingües, es decir, traducen de una lengua de partida a una de llegada. En el siguiente apartado veremos que algunos motores son multilingües y cómo ponerlos en marcha.



