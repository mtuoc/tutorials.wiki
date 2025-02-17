# 1. Introducció

En aquest tutorial aprendrem a alinear documents amb [Hunalign](https://github.com/danielvarga/hunalign), un programa antic però que es continua utilitzant freqüentment en la creació de corpus paral·lels. És un programa de Terminal que ens permetrà tenir més control sobre tot el procés i alinear un gran nombre de documents d’una manera molt àgil.

# 2. Lectura recomanada

D. Varga, L. Németh, P. Halácsy, A. Kornai, V. Trón, V. Nagy (2005). Parallel corpora for medium density languages In Proceedings of the RANLP 2005, pages 590-596. [(pdf)](https://github.com/danielvarga/hunalign/blob/master/www.kornai.com/Papers/ranlp05parallel.pdf)

# 3. Passos genèrics d’alineació de documents

A la secció anterior hem après a utilitzar LF-Aligner, un programa basat en el famós programa [hunalign](https://github.com/danielvarga/hunalign). En aquesta secció aprendrem a fer servir directament hunalign, cosa que ens permetrà alinear un gran nombre de documents en un sol pas. Però hunalign, a diferència de LF-Aligner, únicament alinea els documents, però hi ha una sèrie de passos genèrics que haurem de realitzar nosaltres mateixos. Els passos genèrics per a l’alineació de documents són:

*Conversió dels arxius a text.
* Segmentació dels arxius de text. En general voldrem tenir una alineació a nivell d’oració o segment, per la qual cosa serà necessari dividir el text del document, que habitualment està organitzat en paràgrafs, en segments o oracions.
*Alineació pròpiament dita, que la durem a terme amb hunalign. El programa relacionarà els segments de l’arxiu original amb els segments de l’arxiu traduït.
* Selecció dels segments, basada en un índex de qualitat que ofereix hunalign per a cada segment.
* Conversió de l’alineació al format requerit. En finalitzar el procés tindrem un arxiu de text tabulat que potser necessitarem convertir en algun altre format, com per exemple TMX.

# 4. Alineació de dos documents amb hunalign

En aquest pas podeu alinear els arxius que vulgueu, però per fer la prova us proposo els mateixos arxius que hem alineat amb LF-Aligner:

* [N2130752-eng.docx](https://github.com/mtuoc/tutorials/blob/main/LF-ALigner/N2130752-eng.docx)
* [N2130755-spa.docx](https://github.com/mtuoc/tutorials/blob/main/LF-ALigner/N2130755-spa.docx)

###Pas 1. Conversió dels arxius a text

Aquest primer pas el podeu fer amb el programa que desitjeu. Aquí veurem un programa del conjunt d’eines MTUOC que permet convertir un gran nombre de formats a text: [MTUOC-any2text](https://github.com/mtuoc/MTUOC-any2text)

Tots els detalls sobre com utilitzar aquesta eina els podeu trobar en el seu [Wiki](https://github.com/mtuoc/MTUOC-any2text/wiki/MTUOC%E2%80%90any2text-(eng)), per la qual cosa aquí senzillament reproduiré les instruccions que hem d’usar per a realitzar la conversió. Abans d’executar els programes no oblidis d'instal·lar els prerequisits.

Per a convertir a text l’arxiu N2130752-eng.docx escriurem a Terminal:

‘Python3 MTUOC-any2text.py –i N2130752-eng.docx’

I per a convertir l’arxiu N2130755-spa.docx escriurem:

‘Python3 MTUOC-any2text.py –i N2130755-spa.docx’

Veureu que s’han creat arxius de text afegint l’extensió.txt al nom dels arxius.

###Pas 2. Segmentació dels arxius

Aquest pas es pot realitzar també amb molts programes i jo us proposo emprar [https://github.com/mtuoc/MTUOC-segmenter](https://github.com/mtuoc/MTUOC-segmenter). Aquí usarem un segmentador basat en un arxiu SRX (*Segmentation Rules eXchange*). Amb el programa es proporciona un arxiu segment.srx, però podeu utilitzar qualsevol altre arxiu SRX. Obriu l’arxiu segment.srx amb un editor de textos i observeu el contingut. Veureu que hi ha una sèrie de llengües que disposen de regles específiques, si les vostres llengües de treball no estan incloses en aquest arxiu srx, podeu utilitzar la llengua Generic, buscar un altre arxiu srx o mirar l’apartat **Més sobre segmentació** més endavant en aquesta mateixa pàgina.

L’explicació del programa es pot trobar en el seu [Wiki](https://github.com/aoliverg/MTUOC-segmenter/wiki/MTUOC%E2%80%90segmenter-(eng)), per la qual cosa aquí presentem únicament les instruccions necessàries. De nou, com ja hem explicat, no oblidis d'instal·lar els prerequisits.

Per a segmentar l’arxiu N2130752-eng.docx.txt escriurem a terminal:

`pithon3 MTUOC-segmenter.py –i N2130752-eng.docx.txt –o N2130752-seg-eng.docx.txt –segment.srx –l English –p’

I per a segmentar l’arxiu N2130755-spa.docx.txt escriurem:

`pithon3 MTUOC-segmenter.py –i N2130755-spa.docx.txt –o N2130755-seg-spa.docx.txt –segment.srx –l Spanish –p’

Observeu els arxius segmentats (o bé amb ‘more’ o bé obrint-los en un editor de textos). Si us hi fixeu, hem utilitzat l’opció – p perquè s’afegeixi la marca de paràgraf <p> en cada salt d'aquests. Aquesta informació és útil per a hunalign.

###Pas 3. Alineació

A la pàgina web de [Hunalign](https://github.com/danielvarga/hunalign) s'hi donen tots els detalls sobre com utilitzar aquesta eina. Podeu descarregar els binaris de hunalign per a Linux, Windows i Mac també des de [https://github.com/mtuoc/hunalign](https://github.com/mtuoc/hunalign). Aquests arxius són:

* Per a Linux: hunalign *Per a Windows: hunalign.exe. També són necessaris msvcp100.dll i msvcr100.dll *Per a Mac: hunalignMAC (potser hauràs de canviar el nom per hunalign, o bé recorda executar el programa amb el nom correcte)

Per a alinear amb hunalign és necessari disposar d’un diccionari bilingüe en el format adequat. Podeu obtenir diccionaris o crear-los vosaltres mateixos des del reposador [https://github.com/aoliverg/hunapertium](https://github.com/aoliverg/hunapertium) o utilitzant el programa MUSE2Hunalign.py distribuït amb [MTUOC-aligner](https://github.com/mtuoc/MTUOC-aligner). Tot i que la precisió de l’alineació millora amb l’ús de diccionaris, si no es disposa de cap per al parell de llengües de treball, es pot treballar amb un arxiu buit (amb [MTUOC-aligner](https://github.com/mtuoc/MTUOC-aligner) es distribueix el diccionari buit null.dic). Amb Unix es pot crear un diccionari buit escrivint:

‘touch null.dic’

Amb els arxius d’aquesta setmana distribuïm el diccionari hunapertium-en-es.

’./hunalign hunapertium-en-es.dic N2130752-seg-eng.docx.txt N2130755-seg-spa.docx.txt –text –utf –realign > alineacion-eng-spa.txt’

A la documentació de [Hunalign](https://github.com/danielvarga/hunalign) pots trobar l’explicació de cada un d’aquests paràmetres. Ara a alinacion-eng-spa.txt tenim el resultat de l’alineació automàtica. A continuació podem veure un fragment:

```
<p>	<p>	0
I.	I.	1.8 Stocktaking of key global health and foreign policy commitments. Balanç dels principals compromisos en matèria de salut mundial i política exterior<p>	<p>	0
```1.09821’’ 0

Les marques de paràgraf <p> s'alineen amb elles mateixes, però tenen un índex de 0 al tractar-se d'una alineació que no ens servirà. A la resta de segments tenim els segments en anglès, tabulador, el segment en espanyol, tabulador i l'índex de fiabilitat. 


###Pas 4. Selecció dels segments

Ara el que volem fer és seleccionar els parells de segments amb una fiabilitat superior a un cert llindar, per exemple: 0. Això ho podem fer amb el programa ‘selectAlignmentsFile.py’ distribuït amb [MTUOC-aligner](https://github.com/mtuoc/MTUOC-aligner). L’opció –h us mostra l’ajuda. Podem escriure:

‘pithon3 selectAlignmentsFile.py –i alineacion-eng-spa.txt –o alineacion–seleccionada-eng-spa.txt –c 0’

I es seleccionaran únicament els parells de segments amb un índex de fiabilitat superior a 0. Observa el resultat amb "more" o obrint-lo en un editor de textos.

###Pas 5. Conversió al format final

Ara tenim el nostre corpus paral·lel en un format de text tabulat, que ja ens anirà bé per entrenar motors. Aquest corpus pot contenir segments repetits. Recordeu que podem eliminar-los amb la següent instrucció:

```cat alineacion-seleccionada-eng-spa.txt | sort | uniq | shuf > alineacion-unic-eng-spa.txt```

Si volem covertir aquests segments únics a format Moses podem fer:

`‘cut –f 1 alineacion-unic-eng-spa.txt > alineacion-unic.en-es.en cut –f 2 alineacion-unic-eng-spa.txt > alineacion-unic.en-es.es’

Ja no per a entrenar motors, però sí per a utilitzar aquest corpus paral·lel com a memòria de traducció en les nostres eines de traducció assistida, ens pot interessar convertir l’alineació en format TMX. Per a això podem utilitzar el programa [MTUOC-tabtxt2TMX.py](https://github.com/mtuoc/MTUOC-tabtxt2TMX). Aquest programa mostra l’ajuda amb l’opció –h:

```
python3 MTUOC-tabtxt2TMX.py -h
usage: MTUOC-tabtxt2TMX.py [-h] -i FENTRADA -o FSORTIDA -s L1 -t L2

MTUOC-tabtxt2TMX: A Starter to convert a parallel corpus in tabbed text into a TMX file.

options:
  -h, --help            show this help message and exit
  -i FENTRADA, --input FENTRADA
                        The input file to convert.
  -o FSORTIDA, --output FSORTIDA
                        Fix some issues in PDF conversion.
  -s L1, --L1code L1    The language code for the source language.
  -t L2, --L2code L2    The language code for the target language.
```

Per a convertir l’arxiu alineacion-unic-eng-spa.txt a TMX podem escriure:

`python3 MTUOC-tabtxt2TMX.py -i alineacion-unic-eng-spa.txt -o alineacion-eng-spa.tmx -s en-US -t es-ES`

#5 Alineació de múltiples documents amb hunalign

L’avantatge d’utilitzar hunalign en lloc de LF-Aligner, a més a més d'un major control sobre tots els paràmetres, és la possibilitat d’alinear centenars o milers de parells de documents d’una manera molt ràpida. En aquest apartat aprendrem a alinear uns 260 parells de documents docx que podeu trobar als següents arxius comprimits:

* [2023-en.zip](https://github.com/mtuoc/tutorials/blob/main/Hunalign/2023-en.zip)
* [2023-es.zip](https://github.com/mtuoc/tutorials/blob/main/Hunalign/2023-es.zip)

Descarrega i descomprimeix aquests arxius.

Els programes que hem presentat per als diferents passos d’alineació de dos documents estan també en versió DIR, que és capaç de tractar tots els arxius d’un determinat directori. 

**MOLT IMPORTANT:** Per a poder alinear múltiples arxius de manera automàtica, els noms dels arxius de la llengua de partida i d’arribada:

*hauran de ser idèntics.. Per exemple, arxiu1.txt i arxiu1.txt (que com estaran en directoris diferents, no hi haurà problema)* o bé, tindran exactament el mateix nom, però poden diferir amb els codis que indiquin la llengua de l’arxiu. Per exemple, arxiu1-en.txt i arxiu1-es.txt

Veurem ara tots els passos per a alinear múltiples parells de documents:

###Pas 1. Conversió dels arxius a text

Utilitzarem la versió DIR de MTUOC-any2text, MTUOC-any2textDIR.py. Podeu veure les instruccions d’ús amb l’opció –h.

```
python3 MTUOC-any2textDIR.py -i 2023-en/ -o 2023-txt-en
python3 MTUOC-any2textDIR.py -i 2023-es/ -o 2023-txt-es
```

En els directoris 2023-txt-en i 2023-txt-es tenim els arxius convertits a text.

###Pas 2. Segmentació dels arxius

Utilitzarem la versió DIR de MTUOC-segmenter, MTUOC-segmentertDIR.py. Podeu veure les instruccions d’ús amb l’opció –h.

```
python3 MTUOC-segmenterDIR.py -i 2023-txt-en/ -o 2023-seg-en -s segment.srx -l English -p
python3 MTUOC-segmenterDIR.py -i 2023-txt-es/ -o 2023-seg-es -s segment.srx -l Spanish -p
```

En els directoris 2023-seg-en i 2023-seg-es tenim els arxius de text segmentats.

###Pas 3. Alineació

El pas d’alineació amb hunalign el realitzarem aprofitant el mode ‘batch’ que ofereix aquest programa. A hunalign se li pot proporcionar un arxiu ‘batch’ el qual té a cada línia: arxiu segmentat en la llengua de partida TABULADOR arxiu segmentat en la llengua d’arribada TABULADOR arxiu que contindrà l’alineació.

[MTUOC-aligner](https://github.com/mtuoc/MTUOC-aligner) proporciona un programa, MTUOC-create-batchfile.py, que crea automàticament aquest arxiu batch. L’opció –h mostra la següent ajuda:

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

Fixeu-vos bé en els arxius que alinearem: el nom dels arxius ha de ser exactament el mateix per a la llengua de partida que per a la d’arribada. Si executem la següent ordre:

`python3 MTUOC-create-batchfile.py --dirSL 2023-seg-en/ --dirTL 2023-seg-es --dirALI 2023-ali-en-es --batchfile batchfile.txt`

El programa crearà l’arxiu ‘batch’, el qual es dirà ‘batchfile.txt’. A més a més, mostra la següent informació per pantalla:

```
*** como-zimbabue-esta-construyendo-un-estado-de-vigilancia-del-gran-hermano.txt.docx.txt                               
*** en-turquia-tribunal-condena-a-prision-a-popular-alcalde.txt.docx.txt                                                
*** este-juego-en-linea-expone-los-peligros-de-la-mineria-en-alta-mar.txt.docx.txt    
```
Que indica que aquests arxius a la llengua de partida no tenen la seva parella a la llengua d'arribada.

En el cas que els arxius tinguin codis de llengua al final del nom, com per exemple, tots els arxius en la llengua de partida acaben en «-en.txt» i els de la llengua d’arribada en «-es.txt», executariem el programa utilitzant les opcions –r1 i –r2, de la següent manera:

`python3 MTUOC-create-batchfile.py --dirSL 2023-seg-en/ --dirTL 2023-seg-es --dirALI 2023-ali-en-es --batchfile batchfile.txt --r1 en.txt --r2 es.txt`

Observeu el contingut de l’arxiu batchfile.txt

Ara ja podem alinear tots els arxius amb una única instrucció:

`./hunalign -batch hunapertium-en-es.dic -text -utf -realign batchfile.txt`
 
En el directori 2023-ali-en-es tindrem tots els arxius alineats.

###Pas 4. Selecció dels segments

La selecció dels arxius la realitzarem amb el programa ‘selectAlignmentsDir.py’ de la següent manera (recorda que l’opció –h mostra l’ajuda del programa).

`python3 selectAlignmentsDir.py -i 2023-ali-en-es/ -o alineaciones-seleccionadas-eng-spa.txt -c 0`

###Pas 5. Conversió al format final

En aquest pas no canvia res pel que fa a l’alineació de dos documents i per això podeu repetir les accions explicades anteriorment.