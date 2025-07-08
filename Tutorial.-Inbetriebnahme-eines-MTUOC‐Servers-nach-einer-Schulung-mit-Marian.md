# 1. Einführung

In diesem Tutorial wird das Verfahren zum Starten eines [MTUOC-Servers](https://github.com/mtuoc/MTUOC-server) anhand eines mit [Marian](https://marian-nmt.github.io/) durchgeführten Trainings erläutert, wobei davon ausgegangen wird, dass die Vorverarbeitung des Korpus mit [MTUOC-corpus-preprocessing] (https://github.com/mtuoc/MTUOC-corpus-preprocessing) unter Verwendung von [SentencePiece] durchgeführt wurde. Für andere Konfigurationen ist das Verfahren ähnlich, wobei einige Details angepasst werden müssen.

# 2. Erforderliche Dateien

Im Tutorial stellen wir Links zu allen notwendigen Dateien für ein Spanisch-Englisch-Training aus dem NTEU-Korpus zur Verfügung. Wir stellen auch einige Zwischen-Dateien zur Verfügung, falls jemand alle Trainingsschritte nachmachen möchte. Konkret haben wir die folgenden beiden Korpora verwendet:

* [Compilation of English-Spanish; Castilian parallel corpora resources used for training of NTEU Machine Translation engines. Tier 3.](https://elrc-share.eu/repository/browse/compilation-of-english-spanish-castilian-parallel-corpora-resources-used-for-training-of-nteu-machine-translation-engines-tier-3/5b8439a61ad811ec9c1a00155d02670620c7c38191204af6a9e39cf58f04919f/)
* [Compilation of English-Spanish parallel corpora resources used for training of NTEU Machine Translation engines.](https://elrc-share.eu/repository/browse/compilation-of-english-spanish-parallel-corpora-resources-used-for-training-of-nteu-machine-translation-engines/8301cd7cef1d11eb9c1a00155d026706af0199628020459f8c8a8fdbc12d25d7/)

Diese Korpora wurden von TMX in tabellierten Text konvertiert, verkettet und Wiederholungen wurden entfernt, wodurch das Korpus [NTEU-uniq-eng-spa.txt] (lpg.uoc.edu/tutorials/MTUOC-server-Marian/NTEU-uniq-eng-spa.txt.gz) mit 18.759.269 Segmenten erhalten. Dieser Korpus wurde einem Rescoring-Prozess unterzogen, wobei [MTUOC-PCorpus-rescorer-txt.py und MTUOC-PCorpus-selector-txt.py](https://github.com/mtuoc/MTUOC-PCorpus-rescorer) verwendet wurden. Unter Verwendung eines Index von 0,75 für alle Parameter haben wir den Korpus [NTEU-rescored -075075075-eng-spa.txt](lpg.uoc.edu/tutorials/MTUOC-server-Marian/NTEU-rescored-075075075-eng-spa.txt.gz) mit 14.484.106 Segmenten erhalten.

Für den Validierungskorpus wurde [Flores+](https://github.com/openlanguagedata/flores) verwendet. Wir haben einen „Paste“ von [dev.eng_Latn](https://raw.githubusercontent.com/mtuoc/tutorials/refs/heads/main/MTUOC-server-Marian/dev. eng_Latn) und [dev.spa_Latn](https://raw.githubusercontent.com/mtuoc/tutorials/refs/heads/main/MTUOC-server-Marian/dev.spa_Latn) erstellt, um den Validierungssatz [val-eng-spa.txt] (https://raw.githubusercontent.com/mtuoc/tutorials/refs/heads/main/MTUOC-server-Marian/val-eng-spa.txt) zu erhalten.

Im folgenden komprimierten Ordner: [preprocessing-NTEU-eng-spa.zip](lpg.uoc.edu/tutorials/MTUOC-server-Marian/preprocessing-NTEU-eng-spa.zip) finden wir die erforderlichen Dateien aus der Vorverarbeitung.

 Im folgenden komprimierten Ordner finden Sie die aus dem Training resultierenden Dateien, mit der Ausnahme, dass wir die meisten Zwischenmodelle und Trainingskorpora entfernt haben, um die resultierende Größe zu reduzieren: [training-NTEU-spa-eng.zip](lpg.uoc.edu/tutorials/MTUOC-server-Marian/training-NTEU-spa-eng.zip)

# 3. Wichtige Dateien, die aus dem Training resultieren

Nach Abschluss des Trainings verfügen wir über eine Reihe sehr wichtiger Dateien, um den Server in Betrieb nehmen zu können:

* Vokabeln: vocab-es.yml und vocab-en.yml
* Modelle, die aus den verschiedenen Checkpoints resultieren:  model.iterXXXXX.npz (wobei XXXXX den Checkpoint-Schritt angibt).
* Endgültige Modelle: model.npz und da wir zwei Validierungsmetriken verwendet haben, die besten Modelle gemäß diesen Metriken, in unserem Fall model.npz.best-bleu-detok.npz und model.npz.best-cross-entropy.npz.

Es ist üblich, eine Anzahl von Modellen.iter, beispielsweise 3, mit den besten Werten einer bestimmten Validierungsmetrik abzurufen, um einen Motor zu bewerten, der ein Ensemble dieser Modelle verwendet.

Dies kann mit dem Programm [getBestCheckpoint.py](https://raw.githubusercontent.com/mtuoc/MTUOC-Marian-training/refs/heads/main/getBestCheckpoint.py) wie folgt durchgeführt werden:

`python3 getBestCheckpoint.py valid.log bleu-detok 3`

Das gibt uns die drei Modelle mit dem besten Bleu-Detok zurück:

```
1290000 32.636
1270000 32.4479
1310000 32.4363
model.iter1290000.npz model.iter1270000.npz model.iter1310000.npz
```

In den Trainingsunterlagen findet ihr nur noch diese Modelle zusammen mit den endgültigen Versionen.

# 4. Erforderliche Vorverarbeitungsdateien

Um den Server starten zu können, benötigen wir die folgenden Dateien, die aus der Vorverarbeitung resultieren (und die Sie über den in der Einleitung angegebenen Link herunterladen können):

* spmodel.model
* tc.es

# 5. Server-Installation

Um den Server einzurichten, müssen Sie nun die neueste verfügbare Version von [MTUOC-server](https://github.com/mtuoc/MTUOC-server) herunterladen, indem Sie Folgendes ausführen:

`git clone https://github.com/mtuoc/MTUOC-server.git`

Es wird ein Ordner MTUOC-server erstellt, den wir umbenennen können, um ihm einen Namen zu geben, der angibt, um welche Engine es sich handelt. In unserem Fall beispielsweise MTUOC-NTEU-spa-eng.

Wir gehen in das Verzeichnis und kopieren dort die Dateien: model.npz, model.iter1290000.npz, model.iter1270000.npz, model.iter1310000.npz, vocab-es.yml, vocab-en.yml, spmodel.model, tc.es

Wir benötigen außerdem die Tokenizer [MTUOC-tokenizer-spa.py](https://raw.githubusercontent.com/mtuoc/MTUOC-tokenizers/refs/heads/main/MTUOC_tokenizer_spa.py) und MTUOC-tokenizer-eng.py] (https://raw.githubusercontent.com/mtuoc/MTUOC-tokenizers/refs/heads/main/MTUOC_tokenizer_eng.py), aber diese sind glücklicherweise bereits in der Distribution von MTUOC-server enthalten.

Jetzt müssen wir die Datei config-server.yaml bearbeiten und die angegebenen Zeilen ändern:

```
MTEngine:
  MTengine: Marian

Preprocess:

  truecase: upper
  #one of always, never, upper
  truecaser: MTUOC
  #one of MTUOC, Moses
  truecaser_tokenizer: MTUOC_tokenizer_spa
  #one of None, MTUOC_tokenizer_xxx, Moses
  tcmodel: tc.es

  srxlang: Spanish

Marian:
  startMarianServer: True
  startMarianCommand: "./marian-server-CPU -m model.npz -v vocab-es.yml vocab-en.yml -p 8250 --n-best --alignment hard --normalize 1 -b 20 --word-penalty 10 --max-length-factor 1.24 --quiet &"
  IP: localhost

```

Zuletzt benötigen wir noch Marian, kompiliert für unsere GPU, falls vorhanden, oder eine CPU-Version, die unter [lpg.uoc.edu/marian-server-v1.11.0/marian-server-CPU](lpg.uoc.edu/marian-server-v1.11.0/marian-server-CPU) heruntergeladen werden kann. Vergessen Sie nicht, ihm Ausführungsrechte zu erteilen:

`chmod +x marian-server-CPU`

Jetzt können wir den Server starten:

`python3 MTUOC-server.py`

ACHTUNG: Zuvor müssen die Anforderungen der Datei requirements.txt installiert werden.

Nach dem Start erscheint folgende Meldung:

```
2025-01-03 18:03:17.150846	Connection with Marian Server created	
2025-01-03 18:03:17.245553	3	MTUOC server started using MTUOC protocol
MTUOC server IP:	192.168.1.51
MTUOC server port:	8000
MTUOC server type:	MTUOC
```

Jetzt können wir den Motor verwenden.

Wir können den Motor auch so konfigurieren, dass er eine Kombination der drei besten Modelle verwendet, indem wir die Zeile bearbeiten:

```startMarianCommand: "./marian-server-CPU --models model.iter1290000.npz model.iter1270000.npz model.iter1310000.npz --weights 0.34 0.33 0.33 -v vocab-es.yml vocab-en.yml -p 8250 --n-best --alignment hard --normalize 1 -b 20 --word-penalty 10 --max-length-factor 1.24 --quiet &"```

Denken Sie daran, den Motor vor dem erneuten Starten abzuschalten:

`python3 MTUOC-stop-server.py`

Und es wieder in Betrieb nehmen mit:

`python3 MTUOC-server.py`


