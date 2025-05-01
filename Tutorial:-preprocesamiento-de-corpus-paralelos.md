# 1. Pasos genéricos de preprocesamiento

## 1.1. Tokenización

La tokenización consiste en dividir el texto en unidades léxicas o _tokens_. Un _token_ puede ser tanto una palabra como elementos como símbolos de puntuación y expresiones numéricas.

El proyecto MTUOC proporciona tokenizadores para diversas lenguas:

* Aragonés (arg)
* Asturiano (ast)
* Catalán (cat)
* Croata (hrv)
* Alemán (deu)
* Inglés (eng)
* Francés (fra)
* Gallego (gal)
* Italiano (ita)
* Portugués (por)
* Ruso (rus)
* Sardo (srd)
* Español (spa)
* Ofrece también un tokenizador genérico (gen) que puede utilizarse para otras lenguas hasta que se desarrolle uno específico.
* Ofrece también un pseudo-tokenizador para el chino (zho-pseudo) que lo que hace simplemente es separar todos los caracteres del archivo por espacios en blanco.
* Ofrece un tokenizador chino basado en la libreria jieba (zho_jieba)
* Ofrece un tokenizador japonés basado en la librería fugashi (jap_fugashi)

Aunque normalmente los tokenizadores los utilizaremos dentro de scripts de bash, también los podemos utilizar directamente desde terminal. 

Podemos tokenizar una oración haciendo:

`echo "They're the teacher's best students." | python3 MTUOC_tokenizer_eng.py`

y obtenemos:

`They 're the teacher 's best students .`

Podemos tokenizar todo un archivo y enviarlo a otro archivo haciendo:

`python3 MTUOC_tokenizer_eng.py < entrada.txt > salida.txt`

La operación inversa a tokenizar se llama detokenizar:

`echo "They 're the teacher 's best students ." | python3 MTUOC_tokenizer_eng.py detokenize`

Que nos devuelve:

`They're the teacher's best students.`

También se puede realizar esta operación sobre todo un archivo:

`python3 MTUOC_tokenizer_eng.py detokenize < entrada.txt > salida.txt`

El pseudotokenizador chino hace lo siguiente:

`echo "毛澤東思想、馬克思主義可戰 勝新冠肺炎？中共狂灌輸中小學生" | python3 MTUOC_tokenizer_zho_pseudo.py tokenize`

y nos devuelve:

`毛 澤 東 思 想 、 馬 克 思 主 義 可 戰 勝 新 冠 肺 炎 ？ 中 共 狂 灌 輸 中 小 學 生`

Para el chino MTUOC también ofrece un tokenizador que se basa en la libreria de Python jieba: MTUOC_tokenizer_zho_jieba.py

`echo "毛澤東思想、馬克思主 義可戰 勝新冠肺炎？中共狂灌輸中小學生" | python3 MTUOC_tokenizer_zho-jieba.py tokenize`

que nos devuelve:

`毛澤東思想 、 馬克思 主   義可戰   勝新冠 肺炎 ？ 中共 狂 灌輸 中小學生`

En la versión actual se dispone de diversos modos de tokenización y detokenización:

* tokenize / detokenize: la tokenización y detokenización normal, como los presentados en los ejemplos anteriores.
* tokenize_j / detokenize_j: tokenización con marcas "joiner", y la correspondiente detokenización:

```
echo "They're the teacher's best students." | python3 MTUOC_tokenizer_eng.py tokenize_j
They ￭'re the teacher ￭'s best students ￭.
Echo "They ￭'re the teacher ￭'s best students ￭." | python3 MTUOC_tokenizer_eng.py detokenize_j
They're the teacher's best students.
```

Esta marca de tokenización facilita la posterior detokenización.

* tokenize_jn / detokenize_jn: tokenización con marcas "joiner" y la separación de las cifras de las expresiones numérica y la correspondiente detokenización:
```
echo "L'àvia ha guanyat 145.765 euros a la Loteria." | python3 MTUOC_tokenizer_cat.py tokenize_jn
L'￭ àvia ha guanyat 1￭ 4￭ 5 ￭.￭ 7￭ 6￭ 5 euros a la Loteria ￭.
echo "L'￭ àvia ha guanyat 1￭ 4￭ 5 ￭.￭ 7￭ 6￭ 5 euros a la Loteria ￭."  | python3 MTUOC_tokenizer_cat.py detokenize_jn
L'àvia ha guanyat 145.765 euros a la Loteria.
```

* tokenize_s/detokenizer_s/tokenize_sn/detokenize_sn: utiliza marcas de "splitter"

```
echo "L'àvia ha guanyat 145.756 euros a la Loteria." | python3 MTUOC_tokenizer_cat.py tokenize_sn
L' àvia ▁ha ▁guanyat ▁1 4 5 . 7 5 6 ▁euros ▁a ▁la ▁Loteria .
```

## 1.2. Truecasing

El _truecasing_ consiste en asignar a cada token las mayúsculas y minúsculas como le corresponden independientemente de la posición en la oración o del estilo de capitalización de la oración. Para realizar esta operación primero tenemos que disponer de un modelo de truecasing que se entrena a partir de diccionarios de formas de palabras y de los propios corpus.

Es importante recordar que el truecasing solo tiene sentido para aquellas lenguas que disponen de mayúsculas y minúsculas. Sololas lenguas que utilizan los siguientes alfabetos tienen letras mayúsculas y minúsculas:

* armenio
* cirílico
* griego
* latín

Por lo tanto, las siguientes lenguas NO hacen distinción de mayúsculas y minúsculas (lista traducida de [https://www.quora.com/Which-languages-have-no-capitalized-letter](https://www.quora.com/Which-languages-have-no-capitalized-letter)):

* amárico
* árabe
* asamés
* azerbaiyano
* brahui
* balinés
* baluchi
* batak (toba)
* baybayin
* bengalí
* bilén
* birmano
* chino
* georgiano
* guyaratí
* gurmují
* hebreo
* hindi
* japonés
* canarés o kannada
* cachemir
* jémer
* coreano
* kurdo
* laosiano
* lontara
* malayalam
* brahmi medio
* odia
* pastún
* persa
* punjabi
* sindhi
* cingalés
* sundanés
* sylheti
* tamil
* telugu
* tailandés
* tibetano
* tigré
* tigriña
* tirhuta
* urdu
* uigur
* yídish


El programa MTUOC_train_truecases.py lleva a cabo el entrenamiento de modelos de truecasing. Podmeos ver la ayuda con -h o --help:

```
python3 MTUOC_train_truecaser.py -h
usage: MTUOC_train_truecaser.py [-h] -m MODEL -c CORPUS -d DICTIONARY -t TOKENIZER [--mtuoc MTUOC]
MTUOC program for truecaser training.
optional arguments:
  -h, --help            show this help message and exit
  -m MODEL, --model MODEL
                        The resulting truecasing model.
  -c CORPUS, --corpus CORPUS
                        The corpus to be used or None.
  -d DICTIONARY, --dictionary DICTIONARY
                        The dictionary to be used or None.
  -t TOKENIZER, --tokenizer TOKENIZER
                        The tokenizer to be used.
  --mtuoc MTUOC, --MTUOC MTUOC
                        The path to the MTUOC components
```

Si disponemos de un corpus llamado corpus.txt, de un diccionario de formas llamado diccionario.txt para entranar un modelo llamado tc.xx  y utilizando el tokenizador MTUOC_tokenizer_xxx.py haremos:

`python3 MTUOC_train_truecaser.py -m tc.xx -c corpus.txt -d diccionario.txt -t MTUOC_tokenizer_xxx.py`

Para los archivos de ejemplo, si queremos entrenar el truecaser para el español, escribiremos:

`python3 MTUOC_train_truecaser.py -m tc.es -c GlobalVoices.en-es.es -d spa.dict -t MTUOC_tokenizer_spa.py`

Si sólo lo queremos entrenar con el corpus.txt

`python3 MTUOC_train_truecaser.py -m tc.xx -c corpus.txt -t MTUOC_tokenizer_xxx.py`

Si sólo lo queremos entrenar con el diccionario:

`python3 MTUOC_train_truecaser.py -m tc.xx -d diccionario.txt -t MTUOC_tokenizer_xxx.py`

Una vez tenemos el modelo podremos utilizar

```
python3 MTUOC_truecaser.py -h
usage: MTUOC_truecaser.py [-h] -m MODEL [-t TOKENIZER] [-u] [-r] [--mtuoc MTUOC]
MTUOC program for truecasing.
optional arguments:
  -h, --help            show this help message and exit
  -m MODEL, --model MODEL
                        The truecasing model to use.
  -t TOKENIZER, --tokenizer TOKENIZER
                        The tokenizer to used
  -u, --ucf             Set if you want first word capitalized
  -r, --restore         Set if you want to restore case (uppercase lower cased)
  --mtuoc MTUOC, --MTUOC MTUOC
                        The path to the MTUOC components
```

Para  utilizar el truecaser escribimos:

`echo "La Primavera llegará pronto a Barcelona ." | python3 MTUOC_truecaser.py -m tc.es`

Que nos devolverá:

`la primavera llegará pronto a Barcelona .`

Podemos recuperar la oración con las mayúsculas correctas por posición utilizando el programa MTUOC_detruecaser. Podemos utilizar las opciones -h --help para obtener la ayuda:

```
python3 MTUOC_detruecaser.py -h
MTUOC Truecaser: detruecases a text. It simply writes the first letter of the sentence in Upper Case
     python3 MTUOC_detruecaser.py < corpus.true > corpus.detrue
Para utilizarlos podemos hacer::
echo "la primavera llegará pronto a Barcelona ." | python3 MTUOC_detruecaser.py
```

Que nos devuelve:

`La primavera llegará pronto a Barcelona .`

## 1.3. Tratamiento de expresiones numéricas

Las expresiones numéricas requieren un tratamiento especial tanto en los sistemas estadísticos como en los neuronales. Hay que recordar que existe un número infinito de expresiones numéricas diferentes, por lo que aprender la traducción de cada una de ellas sería imposible. La estrategia de tratamiento de expresiones numéricas será diferente para estadística y neuronal:

* Sistemas estadísticos: las expresiones numéricas se sustituirán por un código (@NUM@) en los corpus de entrenamiento y en las oraciones a traducir por el sistema y se restaurarán en las oraciones traducidas. 
* Sistemas neuronales: se separan las cifras de las expresiones numéricas con espacios en blanco en el corpus de entrenamiento y en las oraciones a traducir. Se eliminan los espacios en blanco entre cifras cuando se recibe una traducción.

## 1.4. Tratamiento de emails y URLs

Estos dos elementos, emails y URLs, en general no son traducibles y requieren un tratamiento especial. Normalmente se reemplazan por unos codigos tanto en el corpus de entrenamiento como en la oración a traducir, y se restauran una vez traducida la oración por los correspondientes originales:

* Reemplazo de los emails por un código (por defecto @EMAIL@).
* Reemplazo de las URLs por un código (por defecto @URL@).

## C1.5. Subpalabras
### C1.5.a. Introducción

Los primeros sistemas neuronales tenían un problema importante en la extensión del vocabulario, es decir, en el número de palabras diferentes (en realidad, de formas, es decir, de palabras flexionadas) capaz de traducir. Dado que cada palabra (en realidad forma) se convierte en un vector y el sistema trabaja con estos vectores, el número de palabras era finito. Si el número de palabras posible era muy grande, el sistema requería mucha memoria para trabajar, y si era pequeño, el número de palabras desconocidas era demasiado grande.

Con estos sistemas, ocurría a menudo que una oración como "I spent my holidays in Spain" en un sistema queno tenía "Spain" en su diccionario pero sí France, por ejemplo, s traducía por "He pasado mis vacaciones en Francia". Un estrategia utilizada era sustituir las palabras desconocidas por una etiqueta, por ejemplo \<unk\>, de manera que la oración de partida quedaba "I spent my holidays in \<unk\>", que se traducía por "He pasado mis vacaciones en \<unk\>". Una vez obtenida la traducción se recuperaba el original de la palabra desconocida y se ponía en la traducción, o bien directamente, quedando "He pasado mis vacaciones en Spain.", o bien consultando un diccionario, que si contenía el para Spain-España, resultaba en la traducción correcta: "He pasado mis vacaciones en España".

Desde hace unos pocos años la estrategia más extendida para solucionar el problema de la limitación de vocabulario es trabajar con subpalabras (subwords), es decir, con fragmentos de palabras. De esta manera, las palabras más frecuentes (en realidad formas) se utilizan enteras, pero las menos frecuentes se dividen en trozos que sean frecuentes. De esta manera se pueden representar todas las palabras, ya sean enteras o por fragmentos. El sistema traduce palabras y subpalabras y dando como resultado una traducción con palabras y subpalabras. A final del proceso, se unen los trozos de las subpalabras traducidas.

En esta sección estudiaremos dos de los algoritmos utilizados para el cálculo y uso de subpalabras: subword-nmt y sentencepiece. Como veremos un poco más adelante, sentencepiece va más allá del cálculo y uso de subpalabras y pretende ser un tokenizador y detokenizador universal no supervisado.

Si quieres replicar el preprocesamiento de tokenización y truecasing puedes escribir (lo haremos todo con corpus de 100K segmentos de tamaño símplemente para no tarde mucho en hacerlo):

```
head -n 100000 corpus.en > corpus100K.en
head -n 100000 corpus.ca > corpus100K.ca
cat corpus100K.en | python3 MTUOC_tokenizer_eng.py > corpus100K.tok.en
cat corpus100K.ca | python3 MTUOC_tokenizer_cat.py > corpus100K.tok.ca
python3 MTUOC_train_truecaser.py -m tc.en -c corpus100K.tok.en -d eng.dict -t MTUOC_tokenizer_eng.py
python3 MTUOC_train_truecaser.py -m tc.ca -c corpus100K.tok.ca -d cat.dict -t MTUOC_tokenizer_cat.py
cat corpus100K.tok.en | python3 MTUOC_truecaser.py -m tc.en > corpus100K.true.en
cat corpus100K.tok.ca | python3 MTUOC_truecaser.py -m tc.ca > corpus100K.true.ca
```

### 1.5.b. subword-nmt

Se puede encontrar todos los detalles sobre este algoritmo en Github: [https://github.com/rsennrich/subword-nmt](https://github.com/rsennrich/subword-nmt)

También puede resultar interesante leer el artículo: 

[Sennrich, R., Haddow, B., & Birch, A. (2015). Neural machine translation of rare words with subword units. arXiv preprint arXiv:1508.07909.](https://arxiv.org/abs/1508.07909)

Para utilizar subword-nmt es necesario instalarlo: 

`sudo pip3 install subword-nmt`

Y ya lo podremos utilizarlo haciendo:

```
subword-nmt learn-bpe -s {num_operations} < {train_file} > {codes_file}
subword-nmt apply-bpe -c {codes_file} < {test_file} > {out_file}
```

Con lo archivos de ejemplo que Si corpus.en está tokenizado y truecased:

```
subword-nmt learn-bpe -s 32000 < corpus100K.true.en > codes.en
subword-nmt apply-bpe -c codes.en < corpus100K.true.en > corpus100K.BPE.en
```

Y podremos observar los resultados:

`Turkey is discrimin@@ ating against EU pharmaceuticals producers by forcing them to move production there .`

Si hacemos lo mismo mismo para el catalán:

```
subword-nmt learn-bpe -s 32000 <corpus100K.true.ca > codes.ca
subword-nmt apply-bpe -c codes.ca < corpus100K.true.ca > corpus100K.BPE.ca
```

Y observamos los resultados:

`per què el preu de David Bow@@ ie is és diferent del preu habitual del museu ?`

Como podemos ver, las palabras menos frecuentes se han dividido, utilizando el símbolo @@. La segmentación original se puede recuperar con una simple substitución:

`sed -r 's/(@@ )|(@@ ?$)//g'`

Así que si hacemos:

`echo "Turkey is discrimin@@ ating against EU pharmaceuticals producers by forcing them to move production there ." | sed -r 's/(@@ )|(@@ ?$)//g'`

Obtenemos

`Turkey is discriminating against EU pharmaceuticals producers by forcing them to move production there .`

Es interesante leer el apartado "BEST PRACTICE ADVICE FOR BYTE PAIR ENCODING IN NMT" del [Github del proyecto](https://github.com/rsennrich/subword-nmt). Hay que recordar que como práctica habitual, las unidades subpalabra se calculan:

* para lenguas que utilizan el mismo alfabeto: a la vez (es decir, concatenando los corpus) para la lengua de partida y de llegada.
* para lenguas que no utilizan el mismo alfabeto: por separado para cada lengua.

También es importante recordar que cuando utilizamos subword-nmt los corpus tienen que estar tokenizados y truecased.

### 1.5.c. sentencepiece

Todos los detalles sobre sentencepiece se pueden encontrar en Github: [https://github.com/google/sentencepiece](https://github.com/google/sentencepiece)

También es recomendable leer el artículo:

[Kudo, T., & Richardson, J. (2018). Sentencepiece: A simple and language independent subword tokenizer and detokenizer for neural text processing. arXiv preprint arXiv:1808.06226.](https://www.google.com/url?q=https%3A%2F%2Farxiv.org%2Fabs%2F1808.06226&sa=D&sntz=1&usg=AOvVaw2x2BHRVCmoC-VTabmArA8_)

Se puede instalar directamente sentencepiece desdde pip:

`pip install sentencepiece`


Un tema importante a recordar es que sentencepiece es un tokenizador y detokenizador no supervisado y que puede utilizarse tanto como algoritmo para calcular y aplicar subpalabras como para procesador único del corpus, sin requerir ni tokenización ni truecasing previo. Tal como dicen los autores:

* SentencePiece allows us to make a purely end-to-end system that does not depend on language-specific pre/postprocessing. *

Así pues, quedara a nuestro criterio optar por:

* Tokenización y truecasing previo a la aplicación de sentencepiece.
* Utilizar únicamente sentencepiece.

Aunque no haya una regla única para decidir entre una opción u otra, aquí dejo unos consejos:

* Si los textos a traducir son muy libres en el uso de oraciones en mayúsculas (por ejemplo en literatura donde los títulos de los capítulos pueden ir en mayúculas), es mejor optar por realizar truecasing y sentencepiece, con la tokenización optativa. También es posible realizar únicamente sentencepiece en el preprocesamiento, pero calcular un modelo de truecasing que se aplicará en el momento de traducir únicamente a los segmentos que estén todo en mayúsculas.
* En los casos en que el uso de palabras u oraciones en mayúsculas están limitados a pocos casos repetitivos (por ejemplo textos de diarios oficiales de gobiernos) es mejor utilizar solo sentencepiece.

En los archivos de ejemplo, podemos aplicar sentencepiece sobre el corpus tokenizado y truecased haciendo:

spm_train --input=corpus100K.true.en --model_prefix=spmodel-en --vocab_size=32000 --character_coverage=1.0 --model_type=bpe
spm_encode --model=spmodel-en.model --output_format=piece < corpus100K.true.en> corpus100K.SP.en

Y observamos los resultados:

`▁the ▁us ▁loves ▁ly n ch ings ▁, ▁especially ▁from ▁the ▁air ▁, ▁knowing ▁that ▁they ▁are ▁more ▁powerful ▁than ▁principles ▁.`

Hacemos lo mismo para el catalán:

```
spm_train --input=corpus100K.true.ca --model_prefix=spmodel-ca --vocab_size=32000 --character_coverage=1.0 --model_type=bpe
spm_encode --model=spmodel-ca.model --output_format=piece < corpus100K.true.ca> corpus100K.SP.ca
```

Y observamos los resultados:

`▁un ▁radi òleg ▁o ▁un ▁altre ▁metge ▁estarà ▁disponible ▁per ▁a ▁ajuda ▁immediata ▁.`

O bien aplicar el proceso sobre el corpus sin preprocesar, haciendo:

```
spm_train --input=corpus100K.en --model_prefix=spmodel-en --vocab_size=32000 --character_coverage=1.0 --model_type=bpe
spm_encode --model=spmodel-en.model --output_format=piece < corpus100K.en> corpus100K.SP.en
▁The ▁US ▁loves ▁l yn ch ings , ▁especially ▁from ▁the ▁air , ▁knowing ▁that ▁they ▁are ▁more ▁powerful ▁than ▁principles .
spm_train --input=corpus100K.ca --model_prefix=spmodel-ca --vocab_size=32000 --character_coverage=1.0 --model_type=bpe
spm_encode --model=spmodel-ca.model --output_format=piece < corpus100K.ca> corpus100K.SP.ca
▁Un ▁radi òleg ▁o ▁un ▁altre ▁metge ▁estarà ▁disponible ▁per ▁a ▁ajuda ▁immediata .
```

Para decodificar una oración se puede escribir:

`echo "▁The ▁US ▁loves ▁l yn ch ings , ▁especially ▁from ▁the ▁air , ▁knowing ▁that ▁they ▁are ▁more ▁powerful ▁than ▁principles ." | spm_decode --model spmodel-en.model --input_format=piece`

y obtenemos:

`The US loves lynchings, especially from the air, knowing that they are more powerful than principles.`

En sentencepiece se suele aplicar el mismo criterio sobre la concatenación de los corpus de la lengua de partida y de llegada. Hay que recordar que como práctica habitual, las unidades subpalabra se calculan:
* para lenguas que utilizan el mismo alfabeto: a la vez (es decir, concatenando los corpus) para la lengu
a de partida y de llegada.
* para lenguas que no utilizan el mismo alfabeto: por separado para cada lengua.

## 1.6. División del corpus en train, val y eval

El corpus paralelo de entrenamiento lo dividiremos en tres fragmentos:

* **train**: será el fragmento que sirva para entrenar el sistema.
* **val**: será el fragmento que se utilizará en cada iteración de entren
* **eval**: será el fragmento que se utilice para evaluar el sistema una vez entrenado.

Para hacer esta separación podemos utilizar el programa [MTUOC_split_corpus.py](https://drive.google.com/file/d/1idEdv1Wl6bDF0Q06kezb9u197ndalQFq/view?usp=sharing)
Es necesario saber el número de líneas del corpues que queremos dividir, para ello recuerda el uso de wc -l

```
wc -l corpus-eng-spa.txt
269053
```

(tu corpus dará un número diferente)
En total tiene 269.053 segmentos, como reservamos 10.000 para val y eval (5.000 para cada uno), el corpus train tendrá 268.053 segmentos. Entonces escribimos:

```
python3 MTUOC_split_corpus.py EMEA-limpio-eng-spa.txt train-eng-spa.txt 268053 val-eng-spa.txt 5000 eval-eng-spa.txt 5000
['train-eng-spa.txt', '268053', 'val-eng-spa.txt', '5000', 'eval-eng-spa.txt', '5000']
```

Y se generan los siguientes archivos con los siguientes números de segmentos:

* train-eng-spa.txt 268053
* val-eng-spa.txt 5000
* eval-eng-spa.txt 5000

El paso de división se puede realizar la división con instrucciones de UNIX (head, que toma las primeras líneas; tail, que toma las últimas líneas). En el caso que nos ocupa y teniendo en cuenta el tamaño del corpus (que en vuestro caso será diferente):

Para train:

`head -n 268053 corpus-eng-spa.txt > train-eng-spa.txt`

Para val:

`tail -h 10000 corpus-eng-spa.txt | head -n 5000 > val-eng-spa.txt`

Para eval:

`tail -n 5000 corpus-eng-spa.txt > eval-eng-spa.txt

# 2. Script de preprocesamiento

## 2.1. Introducción

En la sección anterior hemos aprendido los pasos básicos de preprocesamiento de un corpus y cómo ejecutarlos uno a uno en un terminal. En la práctica utilizaremos un script de preprocesamiento que realizará todos los pasos uno detrás de otro. El proyecto MTUOC proporciona un script muy versatil para preprocesar corpus.

El script se puede obterner de: [https://github.com/mtuoc/MTUOC-corpus-preprocessing ](https://github.com/mtuoc/MTUOC-corpus-preprocessing)

Puedes clonar el repositorio haciendo:

```git clone  https://github.com/mtuoc/MTUOC-corpus-preprocessing.git```

## 2.2. Archivo de configuración

Antes de utilizar el programa MTUOC-corpus-preprocessing.py es necesario editar el archivo de configuración config-corpus-preprocessing.yaml. Los archivos yaml son archivos de texto que se pueden editar en cualquier editor de textos. El archivo de configuración contiene los siguientes campos:

```
MTUOC: /MTUOC

preprocess_type: sentencepiece
#one of smt sentencepiece subwordnmt

corpus: corpus-eng-spa.txt
from_train_val: False
train_corpus: train-eng-spa.txt
val_corpus: val-eng-spa.txt
valsize: 5000
evalsize: 5000

SLcode3: eng
SLcode2: en
TLcode3: spa
TLcode2: es

SL_DICT: /MTUOC/eng.dict
TL_DICT: /MTUOC/spa.dict
#state None or null.dict if not word form dictionary available for that languages

SL_TOKENIZER: MTUOC_tokenizer_eng.py
TOKENIZE_SL: False
TL_TOKENIZER: MTUOC_tokenizer_spa.py
TOKENIZE_TL: False

###PREPARATION
REPLACE_EMAILS: True
EMAIL_CODE: "@EMAIL@"
REPLACE_URLS: True
URL_CODE: "@URL@"

TRAIN_SL_TRUECASER: True
TRUECASE_SL: True
SL_TC_MODEL: auto
#if auto the name will be tc.+SLcode2

TRAIN_TL_TRUECASER: True
TRUECASE_TL: True
TL_TC_MODEL: auto
#if auto the name will be tc.+TLcode2

CLEAN: False

MIN_TOK: 1
MAX_TOK: 80

MIN_CHAR: 1
MAX_CHAR: 1000

#SENTENCE PIECE and SUBWORD NMT
bos: <s>
#<s> or None
eos: </s>
#</s> or None
JOIN_LANGUAGES: True
SPLIT_DIGITS: True
VOCABULARY_THRESHOLD: 50

#SMT
REPLACE_NUM: True
NUM_CODE: "@NUM@"

#SENTENCE PIECE
CONTROL_SYMBOLS: ""
USER_DEFINED_SYMBOLS: "@EMAIL@,@URL@,<tag0>,<tag1>,<tag2>,<tag3>,<tag4>,<tag5>,<tag6>,<tag7>,<tag8>,<tag9>,<tag10>,</tag0>,</tag1>,</tag2>,</tag3>,</tag4>,</tag5>,</tag6>,</tag7>,</tag8>,</tag9>,</tag10>,<tag0/>,<tag1/>,<tag2/>,<tag3/>,<tag4/>,<tag5/>,<tag6/>,<tag7/>,<tag8/>,<tag9/>,<tag10/>,"
SP_MODEL_PREFIX: spmodel
MODEL_TYPE: bpe
#one of unigram, bpe, char, word

VOCAB_SIZE: 32000
CHARACTER_COVERAGE: 1.0
CHARACTER_COVERAGE_SL: 1.0
CHARACTER_COVERAGE_TL: 1.0
INPUT_SENTENCE_SIZE: 5000000

#SUBWORD NMT
LEARN_BPE: True
JOINER: "@@"

#use one of ￭ or @@

NUM_OPERATIONS: 85000
APPLY_BPE: True
BPE_DROPOUT: True
BPE_DROPOUT_P: 0.1
```

Una vez editado el archivo de configuración, para iniciar el preprocesamiento escribiremos:

`python3 MTUOC-corpus-preprocessing.py`

## C2.3. Explicación de los campos del archivo de configuración:

* **MTUOC**: Se tiene que indicar el directorio donde están ubicados los archivos y programas auxiliares del proyecto MTUOC ([https://github.com/mtuoc/MTUOC](https://github.com/mtuoc/MTUOC)). Se aconseja ubicarlos en la raíz del sistema, pero pueden estar en cualquier otro directorio. Es muy importante recordar que los siguientes scripts tienen que tener permisos de ejecución: atools, build_binary, eflomal_align.py, fast_alig y lmplz. Para ello podemos escribir (si tenemos los scripts en /MTUOC):

`sudo chmod +x /MTUOC/fast_align /MTUOC/build_binary /MTUOC/eflomal-align.py /MTUOC/fast_align /MTUOC/lmplz`

* **preprocess_type:**: Se incluyen tres tipos de preprocesamiento: **smt**: para traducción automática estadística; **subword-nmt**: para traducción automática neuronal utilizando subword-nmt; **sentencepiece**: para traducción automática neuronal utilizando sentencepiece.
* **corpus**: La ruta y el nombre del corpus paralelo a utilizar. El corpus tiene que estar en formato de texto tabulado.
* **from_train_val**: False/True: Si utilizamos el corpus paralelo indicado en el punto anterior, se tiene que poner en **False**; si se quiere utilizar un corpus de entrenamiento y uno de validació (que se indican en los siguientes dos puntos), se tiene que poner en **True**. Un caso típico para poner True es si hemos utilizado el programa de combinación de corpus MTUOC-corpus-combination.py.
* **train_corpus**: La ruta y nombre del corpus de entrenamiento si hemos puesto True en **from_train_val**
* **val_corpus**: La ruta y nombre del corpus de validación si hemos puesto True en **from_train_val**
* **valsize**: El número de segmentos que ser reservarán para el corpus de validación si hemos puesto **from_train_val** en False.
* **evalsize**: El número de segmentos que ser reservarán para el corpus de evalaución si hemos puesto **from_train_val** en False.
* **SLcode3**: El [código ISO](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) de tres letras de la lengua de partida.
* **SLcode2**: El [código ISO](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) de dosletras de la lengua de partida.
* **TLcode3**: El [código ISO](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) de tres letras de la lengua de llegada.
* **TLcode2**: El [código ISO](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) de dos letras de la lengua de llegada.
* **SL_DICT**: La ruta y nombre del diccionario de formas de la lengua de partida (si se desea entrenar un truecaser utilizado este diccionaro). Por ejemplo: /MTUOC/eng.dict. Poner None o /MTUOC/null.dic si no se desea utilizar ningún diccionario para el entrenamiento del truecaser.
* **TL_DICT**: La ruta y nombre del diccionario de formas de la lengua de llegada(si se desea entrenar un truecaser utilizado este diccionaro). Por ejemplo: /MTUOC/spa.dict. Poner None o /MTUOC/null.dic si no se desea utilizar ningún diccionario para el entrenamiento del truecaser.
* **SL_TOKENIZER**: El tokenizader para la lengua de partida. Se utilizará este tokenizador si se quiere tokenizar el corpus de partida (en True la siguiente opción) y si se quiere entrenar un truecaser para la lengua de partida.
* **TOKENIZE_SL**: **True** si se desea tokenizar el corpus de la lengua de partida o **False** si no se desea tokenizar. 
* **TL_TOKENIZER**: El tokenizader para la lengua de llegada. Se utilizará este tokenizador si se quiere tokenizar el corpus de partida (en True la siguiente opción) y si se quiere entrenar un truecaser para la lengua de llegada.
* **TOKENIZE_TL**: **True** si se desea tokenizar el corpus de la lengua de llegada o **False** si no se desea tokenizar.
* **REPLACE_EMAILS**: **True** si se desean reemplazar las direcciones de correo electrónico por el código que se indica en el apartado siguiente; **False** si no se desea realizar este reemplazo.
* **EMAIL_CODE**: Código a utilizar al reemplazar las direcciones de correo electónico (por ejemplo "@EMAIL@")
* **REPLACE_URLS**: **True** si se desean reemplazar las URLs por el código que se indica en el apartado siguiente; **False** si no se desea realizar este reemplazo.
* **URL_CODE**: Código a utilizar al reemplazar las URLs (por ejemplo "@URL@")

* **TRAIN_SL_TRUECASER**: **True** si se desea entrenar un truecaser para la lengua de partida; **False** en caso contrario.
* **TRUECASE_SL**: **True** si se desea realizar el truecasing del corpus de la lengua de partida. El truecasing se realizará con el modelo indicado en el apartado siguiente. El modelo puede haberse entrenado durante este preprocesamiento, o bien se puede utilizar un modelo de truecasing ya existente.
* **SL_TC_MODEL**: La ruta y nombre del modelo de truecasing a entrenar y/o utilizar. Si se indica **auto**, se utilizará como nombre tc.+SLcode2 y se considera que está en la misma ruta que este archivo de configuración.

* **TRAIN_TL_TRUECASER**: **True** si se desea entrenar un truecaser para la lengua de llegada; **False** en caso contrario.
* **TRUECASE_TL**: **True** si se desea realizar el truecasing del corpus de la lengua de llegada. El truecasing se realizará con el modelo indicado en el apartado siguiente. El modelo puede haberse entrenado durante este preprocesamiento, o bien se puede utilizar un modelo de truecasing ya existente.
* **TL_TC_MODEL**: auto

* **CLEAN**: **True** si se desea limpiar el corpus de segmentos demasiado cortos o largos, atendiendo a los criterios que se indican en los apartados siguientes:
* **MIN_TOK**: Número mínimo de tokens.
* **MAX_TOK**: Número máximo de tokens
* **MIN_CHAR**: Número mínimo de caracteres.
* **MAX_CHAR**: Número máximo de caracteres.

* #SENTENCE PIECE and SUBWORD NMT: Las siguientes 5 opciones son comunes en subword-nmt y sentencepiece.

* **bos**: El token de inicio de segmento a añadir (por ejemplo **<s>**). Si no se desea ninguno poner **None**.
* **eos**: El token de final de segmento a añadir (por ejemplo **</s>**). Si no se desea ninguno poner **None**.
* **JOIN_LANGUAGES**: Si se desea concatenar los corpus de la lengua de partida y de llegada para el cálculo de los modelos. En general, para lenguas que comparten alfabeto se indica **True**. Para lenguas que no comparten alfabeto, generalmente si indica **False**.
* **SPLIT_DIGITS**: Si se desean separar las cifras de las expresiones numéricas por un espacio. Generalmente se indica **True**.
* **VOCABULARY_THRESHOLD**: Es una opción que se explica en detalle en las webs de [subword-nmt ](https://github.com/rsennrich/subword-nmt) y [sentencepiece](https://github.com/google/sentencepiece)

* #SMT: Las siguientes dos opciones son específicas para el procesamiento para sistemas estadísticos.
* **REPLACE_NUM**: **True** si se desea reemplazar las expresiones numéricas por el código que se indica en la siguiente opción, **False** en caso contrario. Generalmente se indica **True**.
* **NUM_CODE**: El código a utilizar al reemplazar las expreiones numéricas (por ejemplo "@NUM@").

* #SENTENCE PIECE: Estas opciones son específicas para sentencepiece y coinciden en nombre con las opciones originales que se pueden consultar en la web de [sentencepiece](https://github.com/google/sentencepiece)
* **CONTROL_SYMBOLS**: ""
* **USER_DEFINED_SYMBOLS**: \"@EMAIL@,@URL@,<tag0>,<tag1>,<tag2>,<tag3>,<tag4>,<tag5>,<tag6>,<tag7>,<tag8>,<tag9>,<tag10>,</tag0>,</tag1>,</tag2>,</tag3>,</tag4>,</tag5>,</tag6>,</tag7>,</tag8>,</tag9>,</tag10>,<tag0/>,<tag1/>,<tag2/>,<tag3/>,<tag4/>,<tag5/>,<tag6/>,<tag7/>,<tag8/>,<tag9/>,<tag10/>,\"
* **SP_MODEL_PREFIX**: spmodel
* **MODEL_TYPE**: one of unigram, bpe, char, word
* **VOCAB_SIZE**: 64000
* **CHARACTER_COVERAGE**: 1.0
* **CHARACTER_COVERAGE_SL**: 1.0
* **CHARACTER_COVERAGE_TL**: 1.0
* **INPUT_SENTENCE_SIZE**: 5000000

* #SUBWORD NMT: Estas opciones son específicas para subword-nmt y coinciden en nombre con las opciones originales que se pueden consultar en la web de [subword-nmt ](https://github.com/rsennrich/subword-nmt)
* **LEARN_BPE**: True
* **JOINER**: "@@" (#use one of ￭ or @@)

* **NUM_OPERATIONS**: 85000
* **APPLY_BPE**: True
* **BPE_DROPOUT**: True
* **BPE_DROPOUT_P**: 0.1

Las últimas opciones, no obstante, son comunes para todo el programa:

* **VERBOSE**: **True** si se desea que por pantalla aparezca información sobre el proceso; **False** en caso contrario.
* **LOG_FILE**: Ruta y nombre del archivo de log del proceso (por ejemplo: process.log).
* **DELETE_TEMP**: **True** si se desean borrar los archivos temporales; **False** en caso contrario. Los archivos temporales pueden llegar a ser muy grandes y es aconsejable poner esta opción en **True** para ahorrar espacio de disco.

## 2.4. Guided alignment

Un aspecto muy importante en la práctica de los sistemas de traducción automática es que sea capaz  de tratar correctamente las etiquetas XML/HTML. Es decir, que si en la oración de partida aparecen etiquetas, en la traducción aparezcan las mismas etiquetas en las posiciones correctas.

Por regla general, cuando entrenamos sistemas de traducción automática (tanto estadísticos como neuronales) eliminamos las etiquetas de los corpus de entrenamiento. Cuando traducimos con el sistema entrenado, eliminamos también las etiquetas de la oración original. El sistema de TA resultante, por si solo, no será capaz de restaurar las etiquetas en la traducción. Para ello, utilizaremos un algoritmo que a partir de la oración original, la oración traducida automáticamente y la información de alineación a nivel de palabra entre la oración de partida y la traducción automática. Esta información nos indica que la palabra (¡o subpalabra!) 1 de la oración de partida es la 1 de la traducción, la 2 es la 3, la 3 es la 2, etc.

Los sistemas estadísticos y los sistemas neuronales s2s son capaces de devolverte tanto la traducción como esta información de alineación con buena precisión. Los sistemas neuronales transformer NO son capaces (bien, te devuelven una alineación a nivel de palabra pero con muchísios errores). Para que un sistema neuronal de tipo transformer sea capaz de devolverte la alineación correcta, es necesario proporcionarle la información de alineación a nivel de palabra del corpus de entrenamiento. Con esta información el sistema es capaz de aprender a dar las alineaciones correctas. Recordad que hablamos de palabras, pero si aplicamos subwords, la alineación en realidad será a nivel de subpalabra.

Una vez realizado el preprocesamiento podemos hacer el cálculo de las alineaciones a nivel de palabra del corpus de entrenamiento preprocesado utilizando eflomal ([https://github.com/robertostling/eflomal](https://github.com/robertostling/eflomal)). Para facilitar el uso de eflomal el proyecto MTUOC distribuye el script MTUOC_guided_alignment_eflomal [https://github.com/mtuoc/MTUOC_eflomal_aligner](https://github.com/mtuoc/MTUOC_eflomal_aligner). En el readme [https://github.com/mtuoc/MTUOC_eflomal_aligner/blob/main/README.md](https://github.com/mtuoc/MTUOC_eflomal_aligner/blob/main/README.md) se explica cómo instalar las dependencias y cómo ejecutar el script.

El entrenamiento con guided alignment es optativo, pero si entrenamos un motor neuronal de tipo tranformer y queremos que nuestro motor sea capaz de recuperar etiquetas oi bien hacemos guided alignment o bien calculamos un modelo especifico para el cálculo de alineaciones de palabra que se utilizará después de traducir con el modelo de traducción. Para más detalles sobre cómo entrenar estos motores puedes consultar el [Tutorial: entrenamiento de modelos de alineación con fast_align para utilizarlos con MTUOC‐server
mtuoc edited this page Jan 8, 2025 · [Tutorial: entrenamiento de modelos de alineación con fast_align para utilizarlos con MTUOC‐server](https://github.com/mtuoc/tutorials/wiki/Tutorial:-entrenamiento-de-modelos-de-alineaci%C3%B3n-con-fast_align-para-utilizarlos-con-MTUOC%E2%80%90server)