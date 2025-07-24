# Einführung

Ein sehr wichtiger Aspekt eines maschinellen Übersetzungssystems ist die Fähigkeit, Sätze zu übersetzen, die HTML-/XML-Tags enthalten, und diese Tags an der richtigen Stelle in der Übersetzung beizubehalten. In einer produktiven Umgebung werden komplexe Dokumentformate wie docx oder odt übersetzt, die sehr viele Tags enthalten. Wenn die Tags nicht an der richtigen Stelle wiederhergestellt werden, hat das übersetzte Dokument ein anderes Format und enthält oft Fehler, sodass es sich nicht einmal öffnen lässt. Wenn unser Übersetzungssystem beispielsweise den folgenden Satz erhält:

```This is a <b>simple</b> test.```

Die Übersetzung ins Spanische müsste in etwa so lauten:

```Esta es una prueba <b>sencilla</b>```

Regelbasierte Systeme, statistische Systeme und einige Arten von neuronalen Netzen (wie s2s) können zusätzlich zur Übersetzung eine Ausrichtung zwischen den Tokens des Original- und des übersetzten Satzes ohne Tags zurückgeben. In unseren Anfragen wären die Tokens:

```This is a simple test .```

```1 2 3 4 5 6```

Und auf Spanisch:

```Esta es una prueba sencilla .```

```1 2 3 4 5 6```

Und die Ausrichtung:

```1-1 2-2 3-3 4-5 5-4 6-6```

Anhand dieser Ausrichtungsinformationen kann ein Algorithmus ableiten, dass die Tags \<b\> und \</b\> im Original zwischen dem Token 4 stehen, in der Übersetzung jedoch zwischen dem Token 5 stehen müssen.

Neuronale Systeme, die auf der Transformers-Typologie basieren, sind nicht in der Lage, zusammen mit der Übersetzung eine korrekte Ausrichtung zurückzugeben. Eine Lösung hierfür besteht darin, das System mit „guided alignment” zu trainieren, d. h. eine der Schichten des neuronalen Netzes dafür zu verwenden, ein System zu trainieren, das in der Lage ist, die Ausrichtungen zurückzugeben.

 Es ist jedoch möglich, dass wir bereits über ein ohne _guided alignment_ trainiertes Modell verfügen, das wir nutzen möchten. In diesem Fall können wir ein Modell von [fast_align](https://github.com/clab/fast_align) trainieren, das in der Lage ist, die Ausrichtung anhand des ursprünglichen Satzes ohne Tags und des automatisch übersetzten Satzes ohne Tags zu berechnen. MTUOC-Server kann einen Algorithmus aufrufen, der diese Informationen aus fast_align abruft und die Tags wiederherstellt.

In diesem Tutorial lernen wir, wie man ein Alignment-Modell anhand eines Parallelkorpus trainiert.

# Erhalten von fast_align

Fast_align kann unter [https://github.com/clab/fast_align](https://github.com/clab/fast_align) heruntergeladen und kompiliert werden.

Sie können fast_align für verschiedene Betriebssysteme kompiliert und die Skripte, die wir in diesem Tutorial verwenden werden, unter [https://github.com/mtuoc/MTUOC_fast_align](https://github.com/mtuoc/MTUOC_fast_align) herunterladen.

# Erstellung des Ausrichtungsmodells

Wir gehen von einem Parallelkorpus im Moses-Format der beiden Sprachen aus, die uns interessieren, und vom Thema des Übersetzungsmodells, das wir verwenden möchten. Wenn es sich um ein von uns trainiertes Modell handelt, können wir denselben Trainingskorpus verwenden. Es ist nicht notwendig, das Alignment-Modell mit einem großen Korpus zu trainieren, etwa 5 Millionen Segmente können ausreichen, sogar weniger. Wenn der Korpus viel größer ist, wird der Trainingsprozess langsam und das erstellte Modell zu schwerfällig.

Die beiden zu alignierenden Korpora (das für Sprache 1 und das für Sprache 2) müssen in eine einzige Datei in einem Format konvertiert werden:

```segmento_L1 ||| segmento_L2```

aber wo die Segmente zuvor tokenisiert wurden. Es empfiehlt sich, den Korpus mit demselben Tokenizer zu tokenisieren, der auch auf dem MTUOC-Server verwendet wird. In diesem Beispiel verwenden wir die Tokenizer des MTUOC-Projekts:

```cat corpus.en | python3 MTUOC_tokenizer_eng.py > corpus.tok.en```

```cat corpus.en | python3 MTUOC_tokenizer_eng.py > corpus.tok.en```

Jetzt können wir die Datei auf zwei verschiedene Arten erstellen:

* Direkt im Linux-Terminal:

```paste corpus.tok.en corpus.tok.es | sed 's/\t/ ||| /' > train.toalign```

Oder mithilfe des Python-Skripts mergefiles.py, das in den Dateien dieser Woche enthalten ist:

```python3 mergefiles.py corpus.tok.en corpus.tok.es > train.toalign```

Jetzt können wir die Korpora ausrichten und die Trainingsparameter abrufen, indem wir Folgendes eingeben:

```./fast_align -i train.toalign -d -v -o -p align-en-es_params >train.sp.en.es.align 2> align-en-es_err```

Und wenn wir auch die umgekehrte Ausrichtung wünschen:

```./fast_align -i train.toalign -r -d -v -o -p align-es-en_params >train.sp.es.en.align 2> align-es-en_err```


