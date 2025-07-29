## Introducció

[ctranslate2](https://github.com/opennmt/ctranslate2) és una biblioteca optimitzada per a realitzar inferència amb models de traducció automàtica neuronal, com els entrenats amb OpenNMT o Marian, de forma ràpida i eficient en #CPU i GPU. Està dissenyada per a facilitar la implementació de motors de traducció en producció, reduint significativament l'ús de memòria i el temps de resposta.

En aquest tutorial explicarem com convertir un model de traducció transformer entrenat amb Marian a ctranslate2. Aquesta conversió permetrà utilitzar motors Marian sense necessitat de posar en marxa un servidor marian i amb més compatibilitat amb diversos sistemes operatius.

## Components necessaris

Per a realitzar aquesta conversió necessitem els següents components:

* El model marian (ha de ser tipus transformer en format npz): model.npz
* Els vocabularis vocab-#SL.yml i vocab-TL.yml, per exemple: vocab-és.yml i vocab-en.yml.+ També és necessari conèixer la dimensió del vocabulari, per exemple, 32.000, 64.000 etc. Si no se sap es pot comptar amb wc -l (donaran xifres no exactes, per exemple, si en teoria els voabularios són de 32000, potser dona 24.389 i 30.094.
* ctranslate2 instal·lat en el sistema. Seguiu les instruccions de [https://github.com/OpenNMT/CTranslate2](https://github.com/OpenNMT/CTranslate2]. Es pot instal·lar fàcilment
* L'script [completeVocab.py](https:///github.com/mtuoc/MTUOC-Marian-training/blob/main/completeVocab.py)

## Conversió del model

És important que treballis sempre amb còpies dels arxius, ja que aquests es modifiquen durant el procés.

###1.  Completació dels glosaris

Els glossaris han de tenir la mateixa mida i ajustar-se al nombre exacte previst en l’entrenament. Aleshores s’ha d’executar l’script 
[completeVocab.py](https:/github.com/mtuoc/MTUOC-Marian-training/blob/main/completeVocab.py)

'''
python3 completeVocab.py vocab-es.yml 32000
python3 completeVocab.py vocab-en.yml 32000
'''

###2. Conversió del model

Suposem que tenim el model.npz i els vocabularis amb les mides completades en el subdirectorio convertmodel.

```ct2-marian-converter --model_path ./convertmodel/model.npz --vocab_paths ./convertmodel/vocab-es.yml ./convertmodel/vocab-en.yml --output_dir ctranslate2-model``

Aquest comando crearà el directori ctranslate2-model que contindrà el model convertit -
