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
