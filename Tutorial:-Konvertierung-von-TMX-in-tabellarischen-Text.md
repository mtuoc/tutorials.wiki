# 1. Einleitung

Dieses Tutorial erklärt, wie man die Programme aus dem Repository [https://github.com/mtuoc/MTUOC-TMX2tabtxt](https://github.com/mtuoc/MTUOC-TMX2tabtxt) verwendet, um TMX-Dateien in tabellarische Textdateien zu konvertieren. Die Programme in diesem Repository befinden sich in folgenden Versionen:

* Versionen für Terminalnutzung.
* Versionen mit grafischer Benutzeroberfläche (es sind Versionen, die GUI in Ihrem Namen enthalten)

Es können auch Versionen unterschieden werden:

* Einwirkung auf eine einzelne Datei.
* Die sich mit allen TMX-Dateien in einem Verzeichnis befassen.

Und wir werden Programme haben, um zwei Aktionen durchzuführen:

* Sprachcodes der TMX-Datei oder -Dateien erkennen.
* Konvertieren Sie die TMX-Datei(en) in eine tabellarische Textdatei.

In der letzten [release](https://github.com/mtuoc/MTUOC-TMX2tabtxt/releases] werden auch die für Windows ausführbaren Versionen von Programmen mit grafischer Benutzeroberfläche verteilt. 

# 2. Erkennung von Sprachcodes

Wenn Sie nicht sicher sind, welche Sprachen in dem zu konvertierenden TMX enthalten sind und welche Sprachcodes für die einzelnen Sprachen verwendet werden, ist es ratsam, die im TMX vorhandenen Sprachcodes zu ermitteln. Denken wir daran, dass zum Beispiel Englisch die Codes en, en-GB, en-US, eng usw. haben könnte.

Die Erkennung kann für eine einzelne Datei im Terminal mit dem Programm MTUOC-TMXdetectlanguages.p durchgeführt werden, das mit der Option `-h` die Hilfe anzeigt:

```
python3 MTUOC-TMXdetectlanguages.py -h
usage: MTUOC-TMXdetectlanguages.py [-h] -i INPUTFILE

MTUOC program for detecting the language codes of a TMX file.

options:
  -h, --help            show this help message and exit
  -i INPUTFILE, --in INPUTFILE
                        The input TMX file.
```

Wie wir sehen, müssen wir einfach die Eingabedatei mit der Option "Empfänger-i" angeben:

`python3 MTUOC-TMXdetectlanguages.py -i archivo.tmx`

und auf dem Bildschirm erscheinen die folgenden Codes:

```
en
es
```

Wir können auch die Option mit grafischer Benutzerinterface MTUOC-TMXdetectlanguages-GUI.py oder, wenn wir unter Windows sind, direkt Ihre ausführbare Version MTUOC-TMXdetectlanguages-GUI.exe starten. Es erscheint eine Schnittstelle wie die folgende, in der wir die Eingabedatei mit Hilfe der Schaltfläche *Input file* angeben. Wenn wir auf die Schaltfläche *Go!* klicken, zeigt uns das Programm die erkannten Codes an, wie im folgenden Bild:

![](https://github.com/mtuoc/tutorials/blob/main/images/MTUOC-TMXdectectlanguages-GUI.JPG)

Es ist auch möglich, die Sprachencodes aller TMX-Dateien in einem Verzeichnis zu erkennen. Auf dem Terminal kann dies mit dem Programm MTUOC-TMXdetectlanguagesDIR.py gemacht werden, das eine Option `-h` hat, die Hilfe anzeigt:

```
python MTUOC-TMXdetectlanguagesDIR.py -h
usage: MTUOC-TMXdetectlanguagesDIR.py [-h] -d INPUTDIR

MTUOC program for detecting the language code of all TMX files in a given directory.

options:
  -h, --help            show this help message and exit
  -d INPUTDIR, --dir INPUTDIR
                        The input directory where the TMX files are located.
```

Wir müssen einfach das Eingabeverzeichnis mit der Schaltfläche *Input dir* angeben und auf *Go!* klicken. Das Programm zeigt uns alle Sprachencodes:

```
python MTUOC-TMXdetectlanguagesDIR.py -d directorio
en-es.tmx
gnome.tmx
en
es
en-GB
es-ES
eng
spa
```

Wir haben auch die grafische Version MTUOC-TMXdetectlanguagesDIR-GUI.py und MTUOC-TMXdetectlanguagesDIR-GUI.exe, die die folgende grafische Oberfläche hat, in der wir das Eingabeverzeichnis angeben müssen:

![](https://github.com/mtuoc/tutorials/blob/main/images/MTUOC-TMXdectectlanguagesDIR-GUI.JPG)

# 3. Konvertierung von TMX zu Tabellarischem Text

Wenn wir bereits die Sprachencodes der Datei oder Dateien kennen, die wir konvertieren möchten, haben wir die Möglichkeit, dies in Terminal oder mit grafischer Schnittstelle und über eine einzelne Datei oder vor allem das gesamte Verzeichnis zu tun.

Um eine einzelne Datei im Terminal zu konvertieren, können wir das Programm MTUOC-TMX2tabtxt.py verwenden, das eine Option `-h` hat, die die Hilfe anzeigt:

```
python MTUOC-TMX2tabtxt.py -h
usage: MTUOC-TMX2tabtxt.py [-h] -i INPUTFILE -o OUTPUTFILE -s SLCODE [SLCODE ...] -t TLCODE [TLCODE ...] [--noTags]
                           [--simpleTags] [--noEntities] [--fixencoding]

MTUOC program for converting a TMX into a tab text.

options:
  -h, --help            show this help message and exit
  -i INPUTFILE, --in INPUTFILE
                        The input TMX file.
  -o OUTPUTFILE, --out OUTPUTFILE
                        The output text file.
  -s SLCODE [SLCODE ...], --sl SLCODE [SLCODE ...]
                        The code for the source language.
  -t TLCODE [TLCODE ...], --tl TLCODE [TLCODE ...]
                        The code for the target language.
  --noTags              Removes the internal tags.
  --simpleTags          Replaces tags with <t>, </t> or <t/>.
  --noEntities          Replaces html/xml entities by corresponding characters.
  --fixencoding         Tries to restore errors in encoding.
```

Mit `-i` geben wir die Ausgangsdatei und mit `-o` die Ausgabedatei an.

Mit `-s` oder `--sl` geben wir den/die Code(s) an, die der Ausgangssprache entsprechen, und mit `-t` oder `--tl` den/die Code(s), die der Zielsprache entsprechen. Wenn wir mehr als einen Code angeben wollen, trennen wir sie durch Leerzeichen, zum Beispiel: `-s en eng en-GB en-US`.

Die Option `-noTags` entfernt alle HTML/XML-Tags aus den Segmenten. Die Option `--simpleTags` hingegen ersetzt jedes Tag durch `<t>`, `</t>` oder `<t>`.

Die Option `--noEntities` ersetzt HTML/XML-Entities durch ihre entsprechenden Zeichen.

Mit der Option `--fixencoding` wird versucht, eventuelle Zeichenkodierungsfehler in der Datei zu reparieren.

Jetzt können wir die Befehle schreiben, zum Beispiel:

`python MTUOC-TMX2tabtxt.py -i gnome.tmx -o gnome-eng-spa.txt -s en en-GB eng -t es es-ES spa --noTags --noEntities --fixencoding`

Wir können auch die GUI-Version verwenden: MTUOC-TMX2tabxt-GUI.py oder MTUOC-TMX2tabxt-GUI.exe mit der folgenden Schnittstelle:

![](https://github.com/mtuoc/tutorials/blob/main/images/MTUOC-TMX2tabtxt-GUI.JPG)


Wir können auch die DIR-Version verwenden, die alle Dateien in einem Verzeichnis behandelt:

`python MTUOC-TMX2tabtxtDIR.py -d directorio -o corpus-eng-spa.txt -s en en-GB eng -t es es-ES spa --noTags --noEntities --fixencoding`

entweder die Version mit grafischer Schnittstelle: MTUOC-TMX2tabxtDIR-GUI.py oder MTUOC-TMX2tabxtDIR-GUI.exe mit der folgenden gaphischen Schnittstelle:

![](https://github.com/mtuoc/tutorials/blob/main/images/MTUOC-TMX2tabtxtDIR-GUI.JPG)
