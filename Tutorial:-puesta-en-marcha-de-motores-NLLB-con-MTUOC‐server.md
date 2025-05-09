# 1. Introducción

En este tutorial vamos a aprender a poner en marcha motores de traducción automática neuronal con el servidor MTUOC-server. Este proceso es muy sencillo, ya que cuando se configura correctamente el servidor indicando qué motor neuronal se quiere utilizar, el programa descarga automáticamente el modelo y lo pone en marcha.

Recuerda que puedes obtener MTUOC-server del repositorio: [https://github.com/mtuoc/mtUOC-server](https://github.com/mtuoc/mtUOC-server). El servidor se distribuye en código fuente y también en binarios para Windows y próximamente también para MacOs y Linux. Puedes descargar MTUOC-server directamente de la última **Release** desde [https://github.com/mtuoc/MTUOC-server/releases](https://github.com/mtuoc/MTUOC-server/releases). Aunque vayas a utilizar las versiones ejecutables, es imprescindible también descargar el código fuente, ya que incluye otros archivos y binarios imprescindibles para el funcionamiento. Una vez descargado y descomprimido el código fuente descarga el binario en el mismo directorio. Si tienes un intérprete de Python versión 3 instalado en tu ordenador, también puedes ejecutar directamente el código fuente, previa instalación de los prerequisitos que están en el archivo requirements.txt de la distribución. Puede ser aconsejable crear un entorno virtual de Pyhton para ejecutar el servidor.

# 2. Lectura recomendada

Es interesante leer el artículo relacionado con el modelo NLLB: 

[Scaling neural machine translation to 200 languages. Nature, 2024, 630.8018: 841-846.](https://www.nature.com/articles/s41586-024-07335-x)

#3. Puesta en marcha del motor NLLB en MTUOC-server

Una vez hemos obtenido el MTUOC-server tendremos que editar dos archivos yaml (recuerda que son archivos de texto y que se puede editar en cualquier editor de textos):

**config-server.yaml**

```
MTengine: NLLB
system_name: NLLB

MTUOCServer:
  port: 8000
  type: MTUOC
  #one of MTUOC, Moses, ModernMT, OpenNMT, NMTWizard
  verbosity_level: 2
  #specific configuration when acting as ONMT server
  log_file: log.log
....
```
En MTEngine tenemos que indicar NLLB. En system_name podemos poner cualquier nombre que queramos.

Y en **config-NLLB.yaml**:

```
NLLB:
  model: facebook/nllb-200-distilled-600M
  src_lang: spa_Latn
  tgt_lang: hrv_Latn
  beam_size: 5
  num_hypotheses: 5
```

En model tendremos que escoger alguno de los diferentes modelos NLLB disponibles en HuggingFace:

* facebook/nllb-200-distilled-600M
* facebook/nllb-200-distilled-1.3B
* facebook/nllb-200-3.3B

Estos modelos se diferencian en el número de parametros (600M, 1.3B y 3.3B) y cuanto más grandes más ocuparán también en disco.

Después tendremos que poner las lenguas de partida y de llegada (recuerda que es un sistema multilingüe que puede traducir desde y hacia unas 200 lenguas). 

Después al poner en marcha MTUOC-server, si el modelo no se ha descargado todavía, se descargará automáticamente y se pondrá en marcha para las lenguas seleccionas.

La lista de lenguas y códigos de NLLB es la siguiente:



