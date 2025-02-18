# 1. Einleitung

In diesem Tutorial lernen wir, wie wir vergleichbare Korpora aus [Wikipedia] (https://www.wikipedia.org/) erstellen können. Dies kann eine sehr interessante Ressource sein, denn diese Enzyklopädie ist in vielen Sprachen und spricht von vielen Themen. 

# 2. Empfohlenes Lesen

In diesem Tutorial empfehle ich Ihnen das Lesen eines Artikels, der darüber spricht, wie der Wikimatrix Corpus erstellt wurde, da es eine gewisse Beziehung zu dem hat, was wir tun werden.

[Schwenk, H., Chaudhary, V., Sun, S., Gong, H., & Guzmán, F. (2021, April). WikiMatrix: Mining 135M Parallel Sentences in 1620 Language Pairs from Wikipedia. In Proceedings of the 16th Conference of the European Chapter of the Association for Computational Linguistics: Main Volume (pp. 1351-1361).](https://aclanthology.org/2021.eacl-main.115/)

# 3. Wikipedia

Die [Wikipedia](https://www.wikipedia.org/) ist eine kollaborative Enzyklopädie, die in etwa 300 verschiedenen Sprachen erhältlich ist. Bei der Wikipedia ist Folgendes zu beachten:

* Wikipedias in jeder Sprache sind unabhängig. Obwohl zwei Wikipedias einen Artikel über das gleiche Thema haben, bedeutet das nicht, dass es Übersetzungen sind. Die Artikel werden unabhängig erzeugt, obwohl sie oft aus der Übersetzung eines Artikels in eine andere Sprache stammen. Es ist daher nicht zu erwarten, dass Artikel zum selben Thema in zwei Sprachen Übersetzungen sind. 

* Die Artikel der Wikipedia haben einen interlinguistischen Link, so dass sie aus dem Artikel in einer Sprache direkt zum gleichen Artikel in einer anderen Sprache gehen können.

* Die Artikel werden nach Themen auf der Grundlage einer Reihe von Kategorien klassifiziert. Diese Kategorien sind im Prinzip frei wählbar, aber es gibt eine Reihe von weit verbreiteten Kategorien, die allgemein üblich sind. Diese Kategorien können auch auf Wissensbereiche bezogen werden. Siehe: [Wikipedia:Contents/Categories](https://en.wikipedia.org/wiki/Wikipedia:Contents/Categories).

* Es gibt Projekte, die die Inhalte der Wikipedia in Datenbanken umwandeln, z.B. [dBPedia](https://www.dbpedia.org/)

* Alle Wikipedia-Inhalte können über [dumps](https://dumps.wikimedia.org/) heruntergeladen werden. Es sind sehr umfangreiche Dateien, im zweiten Teil dieses Tutorials werden wir lernen, mit diesen Dateien zu arbeiten.


# 4. Erstellung von vergleichbaren Korpora mit CCWikipedia

Für diesen Teil der Tätigkeit verwenden wir [https://github.com/aoliverg/CCWikipedia](https://github.com/aoliverg/CCWikipedia). Das [wiki] (https://github.com/aoliverg/CCWikipedia/wiki/CCWikipedia) erklärt diese Anwendung im Detail. Wie Sie sehen werden, gibt es eine Version mit einer visuellen Schnittstelle. Sie können diese Version verwenden, aber ich empfehle Ihnen, die Terminal-Version zu benutzen, da Sie sie auch auf Servern ohne grafische Oberfläche verwenden können.

Denken Sie daran, dass Sie vor dem Start die Datenbank [CPfromWiki.sqlite](http://lpg.uoc.edu/smarterp/CPfromWiki.sqlite] erhalten müssen. (Erstellen Sie es noch nicht selbst, obwohl es möglich ist). Um es herunterzuladen, macht es:

`wget http://lpg.uoc.edu/smarterp/CPfromWiki.sqlite`

Jetzt können wir CCWikipedia erhalten, indem wir es tun:

`git clone https://github.com/aoliverg/CCWikipedia.git`

Wir verwenden das createCCWCorpus.py Programm, das die Option -h bietet, um Hilfe zu erhalten:

```
python3 createCCWCorpus.py -h
usage: createCCWCorpus.py [-h] -d FILENAME -c CATEGORIA --level LEVEL --lang LANG -o OUTDIR [-a ARTICLELIST]

Script for the creation of parallel corpora from Wikipedia

options:
  -h, --help            show this help message and exit
  -d FILENAME, --database FILENAME
                        The CCW sqlite database to use.
  -c CATEGORIA, --categories CATEGORIA
                        The categories to search for (a category or a list of categories separated by ,
  --level LEVEL         The category level depth.
  --lang LANG           The language (two letter ISO code used in Wikipedia.
  -o OUTDIR, --output OUTDIR
                        The name of the sqlite database to be created.
  -a ARTICLELIST, --articlelist ARTICLELIST
                        The name of the text file containing the list of files.
```

Wenn wir die medizinischen Artikel auf Englisch und bis zu zwei Ebenen darunter herunterladen möchten, können wir schreiben:

`python3 createCCWCorpus.py -d CPfromWiki.sqlite -c Medicine --level 2 --lang en -o medicine-eng -a medicine-eng.txt`

Wichtig ist, dass das Ausgabeverzeichnis existieren muss, also müssen wir es mit erstellen:

```
mkdir medicine-eng
mkdir medicine-spa
```

Die Liste der Artikel (die auch in der Datei medicine-eng.txt gespeichert wird) und die Gesamtzahl der Artikel werden auf dem Bildschirm angezeigt. Um zu bestätigen, dass wir sie herunterladen möchten, man muss auf Y klicken.

```
...
Desmethylchlorotrianisene
Alpha-Hydroxyetizolam
Cannabielsoin
Deuterated drug
TOTAL PAGES 13554
Download? (Y/N)
```

Und jetzt auf Spanisch (beachten Sie, dass die Kategorie(n) auf Englisch angegeben werden müssen):

```
python3 createCCWCorpus.py -d CPfromWiki.sqlite -c Medicine --level 2 --lang es -o medicine-spa -a medicine-spa.txt
TOTAL CATEGORIES 350
TOTAL PAGES 3707
Download? (Y/N)
```

Sie können diese Artikel oder die Artikel zu den Sprachen und Themen, die Sie am meisten interessieren, herunterladen.

Nach dem Herunterladen werden alle Dateien in die Verzeichnisse der Ausgangs- und Zielsprache unterteilt:

`python3 MTUOC-segmenterDIR.py -i medicine-eng -o medicine-seg-eng -s segment.srx -l English`

`python3 MTUOC-segmenterDIR.py -i medicine-spa -o medicine-seg-spa -s segment.srx -l Spanish`

Nun werden alle Segmente jeder Sprache miteinander verknüpft und Wiederholungen eliminiert:

```
cat ./medicine-seg-eng/* | sort | uniq | shuf > medicine-uniq-eng.txt
cat ./medicine-seg-spa/* | sort | uniq | shuf > medicine-uniq-spa.txt
```

Wir können die erhaltenen Segmente zählen:

```
wc -l medicine-uniq-*
   742062 medicine-uniq-eng.txt
   185324 medicine-uniq-spa.txt
```

Nun können wir sie „alignieren“, d. h. nach möglichen Segmenten suchen, die Übersetzungsäquivalente darstellen. Wir können es machen:

Wenn wir GPU auf unserem Computer haben:

`python3 MTUOC-bitext_mining-GPU.py medicine-uniq-eng.txt medicine-uniq-spa.txt medicine-aligned-brut-eng-spa.txt`

Wenn wir keine GPU haben, werden wir es tun (aber denken Sie daran, dass der Prozess sehr langsam sein kann):

`python3 MTUOC-bitext_mining.py medicine-uniq-eng.txt medicine-uniq-spa.txt medicine-aligned-brut-eng-spa.txt`

Sie können die Ergebnisse der Prozesse unter den folgenden Links herunterladen:


* Artikel auf Englisch: http://lpg.uoc.edu/seminarioTAN/Woche_5/medicine-eng.zip
* Artikel auf Spanisch: http://lpg.uoc.edu/seminarioTAN/Woche_5/medicine-spa.zip
* Segmentierte Artikel auf Englisch: http://lpg.uoc.edu/seminarioTAN/semana_5/medicine-seg-eng.zip
* Segmentierte Artikel auf Spanisch: http://lpg.uoc.edu/seminarioTAN/semana_5/medicine-seg-spa.zip
* Ergebnis der Ausrichtung: http://lpg.uoc.edu/seminarioTAN/Woche_5/medicine-aligned-brut-eng-spa.txt

Wenn Sie sich das Ergebnis der Aufstellung ansehen, werden Sie feststellen, dass auf den ersten Plätzen (denken Sie daran, dass die Aufstellungsdatei so sortiert ist, dass die Aufstellungen mit den höchsten Vertrauenswerten auf den ersten Plätzen stehen) englisch-englisch Aufstellungen stehen. Der Grund dafür ist, dass die spanischen Artikel auch englische Abschnitte enthalten, weshalb sie angeglichen werden. Aber das können wir automatisch durch Corpus-Reinigungstechniken filtern, die wir nächste Woche sehen werden.

# 5. Direkte Nutzung der Wikipedia-Dumps

Im vorigen Abschnitt haben wir erklärt, wie man mit Hilfe eines speziellen Programms vergleichbare Korpora aus Wikipedia erstellt. Das Programm verwendet eine große Datenbank, um zu wissen, welche Artikel heruntergeladen werden sollen, aber die Artikel werden direkt von Wikipedia heruntergeladen. Dies führt zu massiven Anfragen an die Wikipedia-Website, was letztendlich zu einem Problem für Wikipedia selbst führen kann. Um diese massiven Anfragen zu vermeiden, können Sie direkt mit den *dumps* der Wikipedia arbeiten, die sehr große Dateien sind, die alle Artikel der Wikipedia in einer bestimmten Sprache enthalten.

Dumps für Wikipedia und alle anderen Wikimedia-Projekte können von https://dumps.wikimedia.org/backup-index.html heruntergeladen werden.

Wenn wir zum Beispiel die englische Wikipedia herunterladen wollen, suchen wir auf dieser Seite nach „enwiki“ und folgen dem Link. Das Gleiche können wir mit der spanischen Wikipedia machen, indem wir nach „eswiki“ suchen. Das Problem ist, dass diese Dateien RIESIG sind und daher das Herunterladen sehr lange dauert und wir viel Speicherplatz benötigen.

Um diesen Teil agiler zu machen, werden wir mit zwei Sprachen üben, die kleinere Wikipedias haben. Insbesondere schlage ich vor, jetzt mit der Wikipedia in Asturisch und Okzitanisch zu arbeiten. Alles, was wir tun, wird genau dasselbe sein wie bei den größeren Wikipedias, z. B. dem englischen und dem spanischen Wikipedia. Aber die Tests werden viel schneller mit kleinen Wikipedias sein.

Wir haben die Wikipedias heruntergeladen:

```
wget https://dumps.wikimedia.org/astwiki/20240501/astwiki-20240501-pages-articles.xml.bz2
wget https://dumps.wikimedia.org/ocwiki/20240501/ocwiki-20240501-pages-articles.xml.bz2
```

Die heruntergeladenen Dateien sind in bz2 komprimiert. ¡NICHT DEKOMPRIMIEREN! Wir werden direkt mit den komprimierten Dateien arbeiten. Dies ist besonders wichtig, wenn wir mit großen Wikipedias arbeiten. Zum Beispiel können wir den Inhalt mit bzmore oder bzcat anstelle von more und cat anzeigen.

Sehen Sie sich den Inhalt dieser Dateien an. Wie Sie sehen können, handelt es sich bei diesen Dateien um XML-Dateien, die verschiedene Informationen über die Artikel und den Text der Dateien selbst im Wiki-Format enthalten.

## 5.1. Konvertierung des Dumps in Textdateien

Sobald wir die Dumps haben, wollen wir für jeden der interessierenden Artikel eine Textdatei extrahieren. Es kann sein, dass wir die Texte aller Artikel extrahieren oder uns auf eine Reihe von Kategorien beschränken wollen.

Im Repository [https://github.com/aoliverg/dumpsWikipedia](https://github.com/aoliverg/dumpsWikipedia) stehen Ihnen eine Reihe von Skripten zur Verfügung, die diese Aufgabe erleichtern werden.

Mit dem Skript wikipedia2text.py, das mit der Option -h die Hilfe anzeigt, können wir einen Wikipedia-Dump in Textdateien umwandeln, eine für jeden Artikel:

```
python3 wikipedia2text.py -h
usage: wikipedia2text.py [-h] -d DUMP_PATH -l LANGUAGE -o OUTDIR [-c CATEGORIES] [-t TITLESFILE]

Script to convert Wikipedia dumps to text files according to a set of categories

options:
  -h, --help            show this help message and exit
  -d DUMP_PATH, --dump DUMP_PATH
                        The wikipedia dump.
  -l LANGUAGE, --language LANGUAGE
                        The language code (en, es, fr ...).
  -o OUTDIR, --outdir OUTDIR
                        The output directory.
  -c CATEGORIES, --categories CATEGORIES
                        A file with one category per line.
  -t TITLESFILE, --titlesfile TITLESFILE
                        A file where the converted article titles will be stored. By default titles-list.txt.
```

Wenn wir den gesamten Wikipedia-Dump konvertieren wollen (passen Sie den Namen des Dumps an den heruntergeladenen an:

```python3 wikipedia2text.py -d astwiki-20240501-pages-articles.xml.bz2 -l ast -o wikipedia-ast/```

Das Ausgabeverzeichnis, im Beispiel wikipedia-ast, wird erstellt, wenn es nicht existiert, und enthält eine Textdatei für jeden Artikel. In der Datei titles-list.txt wird der Titel der heruntergeladenen Dateien gespeichert. Wir können einen anderen Namen für diese Datei mit der Option -t angeben.

In vielen Fällen wird es jedoch in unserem Interesse sein, die in Text umgewandelten Artikel auf eine Reihe von Kategorien zu beschränken. Dazu können wir eine Textdatei erstellen, z.B. Kategorien.txt, die eine Kategorie pro Zeile enthält. Der Name der Kategorie muss in der Sprache sein, die dem Dump entspricht, mit dem wir es zu tun haben. Erstellen Sie zunächst eine Textdatei categories.txt, die z. B. Medizin enthält (wenn Sie den Dump auf Asturisch behandeln). Im nächsten Abschnitt werden wir sehen, wie wir die Kategorien in einer Sprache erkunden können. Um die Konvertierung auf die Artikel der Kategorie Medizin zu beschränken (oder die, die Sie in der Datei categories.txt haben), können Sie schreiben:

```python3 wikipedia2text.py -d astwiki-20240501-pages-articles.xml.bz2 -l ast -o wikipedia-medicina-ast/ -c categorias.txt```

## 5.2. Untersuchung der Kategorien

Um zu wissen, welche Kategorien in das Kategoriearchiv aufgenommen werden sollen, und so die Anzahl der erzeugten Dateien zu begrenzen, haben wir mehrere Möglichkeiten:

* Manuelle Option I. Die englische Wikipedia bietet eine Seite mit Kategorien, die nach wissenschaftlichen Disziplinen geordnet sind: [https://en.wikipedia.org/wiki/Outline_of_academic_disciplines](https://en.wikipedia.org/wiki/Outline_of_academic_disciplines). Wenn Sie oben sehen, ist dieselbe Seite in anderen Sprachen verfügbar. Wenn die Sprache, die euch interessiert, zu diesen Sprachen gehört, könnt ihr interessante Informationen über die Kategorien erhalten, die euch dort interessieren.
* Manuelle Option II. Sie können nach Artikeln zu den Themen suchen, die Sie interessieren, und unten nachsehen, zu welchen Kategorien diese Seiten gehören. Durch Anklicken dieser Kategorie wird eine Kategorieseite geöffnet, die häufig Informationen über Unterkategorien enthält. Wenn ihr das alles durchforscht, könnt ihr die Kategoriendatei erstellen.
* Automatische Option: Im gleichen Repository haben wir das Programm exploreCategories.py, das uns erlaubt, die Kategorien zu erforschen, die die Artikel enthalten, die eine Reihe von Kategorien haben, die wir erforschen wollen. Dieses Programm verfügt auch über die Option -h, die uns die Hilfe zeigt:

```
python3 exploreCategories.py -h
usage: exploreCategories.py [-h] -d DUMP_PATH -l LANGUAGE -c CATEGORY -o OUTFILE [--limit LIMIT]

Script to explore categories from a Wikipedia dump

options:
  -h, --help            show this help message and exit
  -d DUMP_PATH, --dump DUMP_PATH
                        The wikipedia dump.
  -l LANGUAGE, --language LANGUAGE
                        The language code (en, es, fr ...).
  -c CATEGORY, --categories CATEGORY
                        A category or a list of categories separated by :.
  -o OUTFILE, --outfile OUTFILE
                        The output directory.
  --limit LIMIT         The limit in number of articles found.
```

Wenn wir zum Beispiel die Kategorien sehen wollen, die mit Medizin verbunden sind, können wir schreiben:

```python3 exploreCategories.py -d astwiki-20240501-pages-articles.xml.bz2 -l ast -c Medicina --limit 100 -o categorias-medicina-ast.txt```

Der Prozess recht langsam ist, können Sie die Option --limit verwenden, die den Prozess anhält, wenn er eine bestimmte Anzahl von Seiten mit der angegebenen Kategorie gefunden hat (im Beispiel 100). Wenn keine Begrenzung angegeben wird, scannt das Programm den gesamten Dump. Das Programm erstellt die Datei categories-medicine-ast.txt, die die Liste der verwandten Kategorien in absteigender Reihenfolge der Häufigkeit ihres Auftretens enthält, zum Beispiel:

```
Medizin
Medizinische Spezialitäten
Biologie
Anatomie
Biografien nach Tätigkeit
Biochemie
Arzneimittel
Ethik
Biophysik
Chemie
Griechische Mythologie
Linguistik
Nobelpreisträger
Physiologie
Psychologie
Anthropologie
Soziologie
```

Die Kategorien und ihre Häufigkeit werden ebenfalls auf dem Bildschirm angezeigt:

```
Medizin 33
Medizinische Spezialitäten 5
Biologie 3
Anatomie 2
Biographien nach Tätigkeit 1
Biochemie 1
Arzneimittel 1
Ethik 1
Biophysik 1
Chemie 1
Griechische Mythologie 1
Linguistik 1
Nobelpreisträger 1
Physiologie 1
Psychologie 1
Anthropologie 1
Soziologie 1
```

Wir können diese Datei so bearbeiten, dass sie unseren Bedürfnissen entspricht, und sie mit dem oben beschriebenen Programm wikipedia2text.py verwenden.

Anstelle einer einzigen Kategorie können auch mehrere Kategorien angegeben werden, die z. B. durch „:“ getrennt sind:

```python3 exploreCategories.py -d astwiki-20240501-pages-articles.xml.bz2 -l ast -c "Medicina:Anatomía:Especialidaes médiques" --limit 100 -o categorias-medicina-ast.txt```
