# 1. Einleitung

In diesem Tutorial werden wir lernen, wie man Dokumente mit [Hunalign] (https://github.com/danielvarga/hunalign) ausrichtet, einem Programm, das schon viele Jahre alt ist, aber immer noch sehr aktiv bei der Erstellung von parallelen Korpora eingesetzt wird. Es ist ein Terminal-Programm, dass es uns ermöglicht, mehr Kontrolle über den gesamten Prozess zu haben und eine große Anzahl von Dokumenten gleichzeitig auf eine sehr agile Weise auszurichten.

# 2. Empfohlenes Lesen

D. Varga, L. Németh, P. Halácsy, A. Kornai, V. Trón, V. Nagy (2005). Parallel corpora for medium density languages In Proceedings of the RANLP 2005, pages 590-596. [(pdf)](https://github.com/danielvarga/hunalign/blob/master/www.kornai.com/Papers/ranlp05parallel.pdf)

# 3. Allgemeine Schritte zur Dokumentausrichtung

Im vorigen Abschnitt haben wir gelernt, LF-Aligner zu verwenden, ein Programm, das auf dem berühmten Programm [hunalign][https://github.com/danielvarga/hunalign] basiert. In diesem Abschnitt werden wir lernen, Hunalign direkt zu verwenden, so dass wir eine große Anzahl von Dokumenten in einem einzigen Schritt ausrichten können. Aber hunalign richtet im Gegensatz zu LF-Aligner nur die Dokumente aus, aber es gibt eine Reihe von generischen Schritten, die wir selbst durchführen müssen. Die allgemeinen Schritte zur Dokumentausrichtung sind:

* Konvertierung von Dateien in Text.
* Segmentierung der Textdateien. In der Regel wird eine Ausrichtung auf Satz- oder Segmentebene gewünscht, so dass der Text des Dokuments, der normalerweise in Absätzen organisiert ist, in Segmente oder Sätze unterteilt werden muss.
* Die Ausrichtung selbst, die mit hunalign durchgeführt wird. Das Programm wird die Segmente der Originaldatei mit den Segmenten der übersetzten Datei verbinden.
* Auswahl der Segmente, basierend auf einem Qualitätsindex, der Humalign für jedes Segment bietet.
* Konvertierung der Ausrichtung zum gewünschten Format. Am Ende des Prozesses haben wir eine tabellarische Textdatei, die wir eventuell in ein anderes Format, z. B. TMX, konvertieren müssen.

# 4. Ausrichtung von zwei Dokumenten mit hunalign

In diesem Schritt könnt ihr die Dateien ausrichten, die ihr wollt, aber um den Test durchzuführen, schlage ich euch dieselben Dateien vor, die wir mit LF-Aligner ausgerichtet haben:

* [N2130752-eng.docx](https://github.com/mtuoc/tutorials/blob/main/LF-ALigner/N2130752-eng.docx)
* [N2130755-spa.docx](https://github.com/mtuoc/tutorials/blob/main/LF-ALigner/N2130755-spa.docx)

### Schritt 1. Konvertierung von Dateien in Text

Dieser erste Schritt kann mit dem Programm Ihrer Wahl durchgeführt werden. Hier ist ein Programm aus dem MTUOC-Toolkit, mit dem Sie eine große Anzahl von Formaten in Text umwandeln können: [MTUOC-any2text](https://github.com/mtuoc/MTUOC-any2text)

Alle Einzelheiten zur Verwendung dieses Tools finden Sie im [Wiki] (https://github.com/mtuoc/MTUOC-any2text/wiki/MTUOC%E2%80%90any2text-(eng)), daher werde ich hier einfach die Anweisungen wiedergeben, die wir zur Durchführung der Konvertierung verwenden müssen. Vor dem Ausführen der Programme vergessen Sie nicht, die Anforderungen zu installieren.

Um die Datei N2130752-eng.docx in Text umzuwandeln, schreiben wir in Terminal:

`python3 MTUOC-any2text.py -i N2130752-eng.docx`

Und um die Datei N2130755-spa.docx zu konvertieren, schreiben wir:

`python3 MTUOC-any2text.py -i N2130755-spa.docx`

Sie werden sehen, dass Textdateien erstellt wurden, indem Sie die Erweiterung .txt an den Dateinamen anhängen.

### Schritt 2. Dateisegmentierung

Dieser Schritt kann auch mit vielen Programmen durchgeführt werden, und ich schlage vor, [https://github.com/mtuoc/MTUOC-segmenter](https://github.com/mtuoc/MTUOC-segmenter] zu verwenden. Hier wird ein Segmentierer verwendet, der auf einer SRX-Datei (*Segmentation Rules eXchange*) basiert. Mit dem Programm wird eine segment.srx-Datei bereitgestellt, aber Sie können jede andere SRX-Datei verwenden. Öffnen Sie die Datei segment.srx mit einem guten Text-Editor und beobachten Sie den Inhalt. Sie werden sehen, dass es eine Reihe von Sprachen gibt, die spezifische Regeln haben. Wenn Ihre Arbeitssprachen nicht in dieser srx-Datei enthalten sind, können Sie die  Sprache Generic verwenden oder eine andere srx-Datei suchen.

Die Erklärung des Programms finden Sie in Ihrem [Wiki](https://github.com/aoliverg/MTUOC-segmenter/wiki/MTUOC%E2%80%90segmenter-(eng)), so dass wir hier nur die notwendigen Anweisungen vorlegen. Vergiss nicht, die Voraussetzungen zu installieren, wie wir es bereits erläutert haben.

Um die Datei N2130752-eng.docx.txt zu segmentieren, werden wir in Terminal ausschreiben:

`python3 MTUOC-segmenter.py -i N2130752-eng.docx.txt -o N2130752-seg-eng.docx.txt -s segment.srx -l English -p`

Und um die Datei N2130755-spa.docx.txt zu segmentieren, schreiben wir:

`python3 MTUOC-segmenter.py -i N2130755-spa.docx.txt -o N2130755-seg-spa.docx.txt -s segment.srx -l Spanish -p`

Beobachten Sie die segmentierten Dateien (mit more oder öffnen Sie sie in einem Texteditor). Wenn Sie sehen, haben wir die Option -p verwendet, um die Absatzmarke in jedem Absatzumbruch hinzuzufügen. Diese Informationen sind nützlich für hunalign.

### Schritt 3. Ausrichtung

Ausführliche Informationen über die Verwendung dieses Tools finden Sie auf der Website [Hunalign] (https://github.com/danielvarga/hunalign). Sie können hunalign-Binärdateien für Linux, Windows und Mac auch von [https://github.com/mtuoc/hunalign](https://github.com/mtuoc/hunalign) herunterladen. Diese Dateien sind:

* Für Linux: hunalign
* Für Windows: hunalign.exe und sind auch msvcp100.dll und msvcr100.dll erforderlich
* Für Mac: hunalignMAC (vielleicht kannst du im Namen von hunalign wechseln oder dich daran erinnern, das Programm mit dem richtigen Namen auszuführen)

Um mit hunalign auszurichten, ist ein zweisprachiges Wörterbuch im richtigen Format erforderlich. Sie können Wörterbücher aus dem Projektarchiv [https://github.com/aoliverg/hunapertium](https://github.com/aoliverg/hunapertium) beziehen oder mit dem Programm MUSE2Hunalign.py erstellen, das mit [MTUOC-aligner](https://github.com/mtuoc/MTUOC-aligner] verteilt wird. Obwohl die Genauigkeit der Ausrichtung mit der Verwendung von Wörterbüchern verbessert wird, wenn für das Arbeitssprachenpaar keine verfügbar ist, kann man mit einer leeren Datei arbeiten (mit [MTUOC-aligner](https://github.com/mtuoc/MTUOC-aligner) wird das leere Wörterbuch null.dic verteilt). Unter Unix können Sie ein leeres Wörterbuch erstellen, indem Sie eingeben:

`touch null.dic`

Mit den Dateien dieses Tutorials verteilen wir das hunapertium-en-de.dic Wörterbuch

`./hunalign hunapertium-en-es.dic N2130752-seg-eng.docx.txt N2130755-seg-spa.docx.txt -text -utf -realign > alineacion-eng-spa.txt`

In der [Hunalign]-Dokumentation (https://github.com/danielvarga/hunalign) finden Sie die Erklärung zu jedem dieser Parameter. Jetzt haben wir in alinacion-eng-spa.txt das Ergebnis der automatischen Ausrichtung. Im Folgenden finden Sie ein Fragment:

```
<p>	<p>	0
I.	I.	1.8
Stocktaking of key global health and foreign policy commitments	Eine Bestandsaufnahme der wichtigsten globalen gesundheitspolitischen und außenpolitischen Verpflichtungen	1.09821
<p>	<p>	0
```

Absatzmarken <p> sind an Absatzmarken ausgerichtet, haben aber einen Index von 0, da diese Ausrichtung nicht funktioniert. In allen anderen Segmenten haben wir das Segment auf Englisch, Tabulator, Segment auf Spanisch, Tabulator und Zuverlässigkeitsindex. 


### Schritt 4. Auswahl der Segmente

Jetzt wollen wir die Paare von Segmenten auswählen, deren Zuverlässigkeit über einer bestimmten Grenze liegt, z. B. 0. Dies kann mit dem Programm selectAlignmentsFile.py durchgeführt werden, das mit [MTUOC-aligner](https://github.com/mtuoc/MTUOC-aligner) verteilt wird. Die Option -h zeigt Ihnen die Hilfe. Wir können schreiben:

`python3 selectAlignmentsFile.py -i alineacion-eng-spa.txt -o alineacion-seleccionada-eng-spa.txt -c 0`

Und nur Segmentpaare mit einem Zuverlässigkeitsindex von mehr als 0 werden ausgewählt. Beobachten Sie das Ergebnis mit more oder in einem Texteditor.

### Schritt 5. Konvertierung in das endgültige Format

Jetzt haben wir unseren parallelen Korpus in einem Tablett-Textformat, das uns schon gut gehen wird, um Motoren zu trainieren. Dieser Corpus kann wiederholte Segmente enthalten. Daran erinnern, dass wir sie mit der folgenden Anweisung entfernen können:

```cat alineacion-seleccionada-eng-spa.txt | sort | uniq | shuf > alineacion-unic-eng-spa.txt```

Wenn wir diese einzigartigen Segmente in das Moses-Format umwandeln wollen, können wir:

```
cut -f 1 alineacion-unic-eng-spa.txt > alineacion-unic.en-es.en
cut -f 2 alineacion-unic-eng-spa.txt > alineacion-unic.en-es.es
```

Nicht mehr, um Motoren zu trainieren, aber vielleicht, um diesen parallelen Korpus als Übersetzungsspeicher in unsere CAT-Tools zu verwenden, können wir die Ausrichtung in TMX-Format umwandeln. Dazu können wir das Programm verwenden [MTUOC-tabxt2TMX.py](https://github.com/mtuoc/MTUOC-tabxt2TMX). Dieses Programm zeigt die Hilfe mit der Option -h:

```
python3 MTUOC-tabtxt2TMX.py -h
usage: MTUOC-tabtxt2TMX.py [-h] -i FENTRADA -o FSORTIDA -s L1 -t L2

MTUOC-tabtxt2TMX: A script to convert a parallel corpus in tabbed text into a TMX file.

options:
  -h, --help            show this help message and exit
  -i FENTRADA, --input FENTRADA
                        The input file to convert.
  -o FSORTIDA, --output FSORTIDA
                        Fix some issues in PDF conversion.
  -s L1, --L1code L1    The language code for the source language.
  -t L2, --L2code L2    The language code for the target language.
```

Um die Datei alineacion-unic-eng-spa.txt in TMX zu konvertieren, können wir schreiben:

`python3 MTUOC-tabtxt2TMX.py -i alineacion-unic-eng-spa.txt -o alineacion-eng-spa.tmx -s en-US -t es-ES`

# 5 Ausrichtung von mehreren Dokumenten mit hunalign. 

Der Vorteil der Verwendung von hunalign gegenüber LF-Aligner ist neben der besseren Kontrolle über alle Parameter die Möglichkeit, hunderte oder tausende von Dokumentenpaaren sehr schnell auszurichten. In diesem Abschnitt lernen wir etwa 260 Paar DOCX-Dokumente ausrichten, die Sie in den folgenden komprimierten Dateien finden können:

* [2023-en.zip](https://github.com/mtuoc/tutorials/blob/main/Hunalign/2023-en.zip)
* [2023-es.zip](https://github.com/mtuoc/tutorials/blob/main/Hunalign/2023-es.zip)

Laden Sie diese Dateien unter und entpacken Sie sie.

Die Programme, die wir für die verschiedenen Schritte des Abgleichs zweier Dokumente vorgestellt haben, gibt es auch in der DIR-Version, die alle Dateien in einem bestimmten Verzeichnis bearbeiten kann. 

**SEHR WICHTIG:** Um mehrere Dateien automatisch abgleichen zu können, müssen die Dateinamen der Ausgangs- und Zielsprache angegeben werden:

* müssen genau derselbe Name sein. Zum Beispiel Datei1.txt und Datei1.txt (die in verschiedenen Verzeichnissen sind, wird kein Problem sein)
* oder sie werden genau der gleiche Name sein, können aber am Ende in Codes abweichen, die die Sprache der Datei angeben. Zum Beispiel Datei1-en.txt und Datei1-es.txt

Jetzt sehen wir uns alle Schritte an, um mehrere Paare von Dokumenten auszurichten:

### Schritt 1. Konvertierung von Dateien in Text

Wir verwenden die DIR-Version von MTUOC-any2text, MTUOC-any2textDIR.py. Sie können die Anweisungen für die Verwendung der Option -h einsehen.

```
python3 MTUOC-any2textDIR.py -i 2023-en/ -o 2023-txt-en
python3 MTUOC-any2textDIR.py -i 2023-es/ -o 2023-txt-es
```

In den Verzeichnissen 2023-txt-en und 2023-txt-es haben wir die Dateien in Text umgewandelt.

### Schritt 2. Dateisegmentierung

Wir verwenden die DIR-Version von MTUOC-segmenter, MTUOC-segmentertDIR.py. Sie können die Anweisungen für die Verwendung der Option -h einsehen.

```
python3 MTUOC-segmenterDIR.py -i 2023-txt-en/ -o 2023-seg-en -s segment.srx -l English -p
python3 MTUOC-segmenterDIR.py -i 2023-txt-es/ -o 2023-seg-es -s segment.srx -l Spanish -p
```

In den Verzeichnissen 2023-seg-en und 2023-seg-es haben wir die segmentierten Textdateien.

### Schritt 3. Ausrichtung

Der Ausrichtungsschritt mit hunalign wird im Batch-Modus durchgeführt, den dieses Programm bietet. Es kann eine Batch-Datei an hunalign übergeben werden, die in jeder Zeile steht: Segmentdatei in der Ausgangssprache TABULATOR Segmentdatei in der Zielsprache TABULATOR Datei, die die Ausrichtung enthält. 

[MTUOC-aligner](https://github.com/mtuoc/MTUOC-aligner) bietet ein Programm, MTUOC-create-batchfile.py, das automatisch diese Batch-Datei erstellt. Option -h zeigt die folgende Hilfe an:

```
python3 MTUOC-create-batchfile.py -h
usage: MTUOC-create-batchfile.py [-h] --dirSL DIRSL --dirTL DIRTL --dirALI DIRALI --batchfile BATCHFILE [--r1 R1]
                                 [--r2 R2]

A script to create the batch file to be used with hunalign.

options:
  -h, --help            show this help message and exit
  --dirSL DIRSL         The input dir containing the segmented text files for the source language.
  --dirTL DIRTL         The input dir containing the segmented text files for the target language.
  --dirALI DIRALI       The output dir to save the aligned files.
  --batchfile BATCHFILE
                        The name of the alignment script.
  --r1 R1               The first string for name replacement.
  --r2 R2               The second string for name replacement.
```

Schauen Sie sich die abzugleichenden Dateien genau an: Die Dateinamen sind für die Ausgangs- und die Zielsprache genau gleich. Wenn wir den folgenden Befehl ausführen:

`python3 MTUOC-create-batchfile.py --dirSL 2023-seg-en/ --dirTL 2023-seg-es --dirALI 2023-ali-en-es --batchfile batchfile.txt`

Das Programm erstellt eine Batchdatei mit dem Namen batchfile.txt. Außerdem werden die folgenden Informationen auf dem Bildschirm angezeigt:

```
*** como-zimbabue-esta-construyendo-un-estado-de-vigilancia-del-gran-hermano.txt.docx.txt                               
*** en-turquia-tribunal-condena-a-prision-a-popular-alcalde.txt.docx.txt                                                
*** este-juego-en-linea-expone-los-peligros-de-la-mineria-en-alta-mar.txt.docx.txt    
```
Es zeigt an, dass diese Dateien in der Ausgangssprache haben nicht ihren Partner in der Ankunftssprache.

Falls die Dateien Sprachcodes am Ende des Namens haben, z.B. alle Dateien in der Ausgangssprache enden auf „-en.txt“ und die in der Zielsprache enden auf „-es.txt“, würden wir das Programm mit den Optionen --r1 und --r2 ausführen, wie folgt:

`python3 MTUOC-create-batchfile.py --dirSL 2023-seg-en/ --dirTL 2023-seg-es --dirALI 2023-ali-en-es --batchfile batchfile.txt --r1 en.txt --r2 es.txt`

Beachten Sie den Inhalt der Datei batchfile.txt

Jetzt können wir alle Dateien mit einem einzigen Befehl ausrichten:

`./hunalign -batch hunapertium-en-es.dic -text -utf -realign batchfile.txt`
 
Unter der Adresse 2023-ali-en-en-es werden wir alle Dateien ausgerichtet haben.

### Schritt 4. Auswahl der Segmente

Die Auswahl der Dateien erfolgt mit dem Programm selectAlignmentsDir.py wie folgt (die Option -h zeigt die Hilfe des Programms an).

`python3 selectAlignmentsDir.py -i 2023-ali-en-es/ -o alineaciones-seleccionadas-eng-spa.txt -c 0`

### Schritt 5. Konvertierung in das endgültige Format

 In diesem Schritt ändert sich nichts an der Ausrichtung der beiden Dokumente, so dass Sie die oben beschriebenen Aktionen wiederholen können.
