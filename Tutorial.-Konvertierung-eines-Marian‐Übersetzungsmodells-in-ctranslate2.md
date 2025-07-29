## Einleitung

[ctranslate2](https://github.com/OpenNMT/CTranslate2) ist eine Bibliothek, die für die schnelle und effiziente Inferenz mit neuronalen maschinellen Übersetzungsmodellen wie denen, die mit OpenNMT oder Marian trainiert wurden, auf CPU und GPU optimiert ist. Es wurde entwickelt, um die Implementierung von Übersetzungsmodulen in der Produktion zu vereinfachen und den Speicherverbrauch sowie die Reaktionszeit deutlich zu reduzieren.

In diesem Tutorial erklären wir, wie man ein mit Marian trainiertes Übersetzungsmodell transformer in ctranslate2 konvertiert. Diese Umstellung ermöglicht die Verwendung von Marian-Engines, ohne dass ein marian-Server gestartet werden muss, und bietet eine bessere Kompatibilität mit verschiedenen Betriebssystemen.

## Erforderliche Komponenten

Für diese Umwandlung benötigen wir folgende Komponenten:

* Das Modell marian (muss vom Typ transformer im Format npz sein): model.npz
* Die Vokabulare vocab-SL.yml und vocab-TL.yml, zum Beispiel: vocab-es.yml und vocab-en.yml. Es ist auch notwendig, die Größe des Wortschatzes zu kennen, zum Beispiel 32.000, 64.000 usw. Wenn man diese nicht kennt, kann man mit wc -l rechnen (die Zahlen sind dann nicht exakt, wenn beispielsweise die Vokabulare theoretisch 32.000 Wörter umfassen, kann das Ergebnis 24.389 und 30.094 sein).
* ctranslate2 auf dem System installiert. Befolgen Sie die Anweisungen unter [https://github.com/OpenNMT/CTranslate2](https://github.com/OpenNMT/CTranslate2). Es lässt sich leicht installieren.
* Das Skript [completeVocab.py](https://github.com/mtuoc/MTUOC-Marian-training/blob/main/completeVocab.py)

## Modellkonvertierung

Es ist wichtig, dass Sie immer mit Kopien der Dateien arbeiten, da diese während des Prozesses geändert werden.

###1. Fertigstellung der Glossare

Die Glossare müssen dieselbe Größe haben und genau der im Training vorgesehenen Anzahl entsprechen. Dann muss das Skript [completeVocab.py](https://github.com/mtuoc/MTUOC-Marian-training/blob/main/completeVocab.py) ausgeführt werden.

'''
python3 completeVocab.py vocab-es.yml 32000
python3 completeVocab.py vocab-en.yml 32000
'''

###2. Modellkonvertierung

Nehmen wir an, wir haben die Datei model.npz und die Vokabulare mit den vollständigen Größen im Unterverzeichnis convertmodel.

```ct2-marian-converter --model_path ./convertmodel/model.npz --vocab_paths ./convertmodel/vocab-es.yml ./convertmodel/vocab-en.yml --output_dir ctranslate2-model```

Dieser Befehl erstellt das Verzeichnis ctranslate2-model, das das konvertierte Modell enthält.
