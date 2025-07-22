# Introducció

Un aspecte molt important d’un sistema de traducció automàtica és la capacitat de traduir oracions que continguin etiquetes HTML/XML i que la traducció contingui aquestes mateixes etiquetes en el lloc adequat. En un entorn productiu es tradueixen formats de documents complexos, com poden ser docx o odt, que contenen moltíssimes etiquetes. Si les etiquetes no es recuperen al seu lloc correcte el document traduït tindrà un format diferent i sovint contindrà errors que faran que ni tan sols es pugui obrir. Per exemple, si el nostre sistema de traducció rep l'oració:

```This is a <b>simple</b> test.```

La traducció a l’espanyol haurà de ser alguna cosa de l’estil:

```Esta es una prueba <b>sencilla</b>```

Els sistemes basats en regles, els estadístics i algunes tipologies de neuronals (com s2s), poden retornar, a més de la traducció una alineació entre els _tokens_ de l'oració original i traduïda sense etiquetes. En les nostres oracions els tokens serien:

```This is a simple test .```

```1 2 3 4 5 6```

I en espanyol:

```Esta es una prueba sencilla .```

```1 2 3 4 5 6```

I l'alineació:

```1-1 2-2 3-3 4-5 5-4 6-6```

Amb aquesta informació d'alineació un algoritme pot deduir que les etiquetes \<b\> i \</b\> estan entre el _token_ 4 de l'original, però que hauran d'estar entre el 5 de la traducció.

Els sistemes neuronals basats en la tipologia Transformers no són capaços de retornar una alineació correcta juntament amb la traducció. Una solució a això és entrenar el sistema amb _guided aligment_, és a dir, dedicar una de les capes de la xarxa neuronal a entrenar un sistema que sigui capaç de retornar les alineacions.

Però és possible que ja disposem d'un model entrenat sense _guided alignment_ que vulguem aprofitar. En aquest cas podem entrenar un model de [fast_align](https://github.com/clab/fast_align), que sigui capaç de calcular l'alineació a partir de l'oració original sense etiquetes i l'oració traduïda automàticament sense etiquetes. MTUOC-server pot trucar a un algoritme que obtingui aquesta informació de fast_align i recuperar les etiquetes.

En aquest tutorial aprendrem a entrenar un model d'alineació a partir d'un corpus paral·lel.

# Obtenció de fast_align

Fast_align es pot obtenir i compilar de [https://github.com/clab/fast_align](https://github.com/clab/fast_align)

Pots obtenir fast_align compilat per a diversos sistemes operatius i els scripts que utilitzarem en aquest tutorial de [https://github.com/mtuoc/MTUOC_fast_align](https:/github.com/mtuoc/MTUOC_fast_align)

# Creació del model d'alineació

Partirem d'un corpus paral·lel en format Moses del parell de llengües d'interès i de la temàtica del model de traducció que volem utilitzar. Si és un model entrenat per nosaltres, podrem utilitzar el mateix corpus d'entrenament. No és necessari entrenar el model d’alineació amb corpus de gran mida, poden ser suficient uns 5 milions de segments, i fins i tot menys. Si el corpus és molt més gran, el procés d'entrenament serà lent i el model creat massa pesat.

Els dos corpus a alinear (el corresponent a la llengua 1 i el corresponent a la llengua 2) s'ha de convertir en un únic arxiu en un format:

```segmento_L1 ||| segmento_L2```

però on els segments estiguin tokenizados prèviament. Convé tokenitzar el corpus amb el mateix tokenitzador que s’utilitzarà a l’MTUOC-server. En aquest exemple utilitzem els tokenitzadors propis del projecte MTUOC:

```cat corpus.en | python3 MTUOC_tokenizer_eng.py > corpus.tok.en```

```cat corpus.en | python3 MTUOC_tokenizer_eng.py > corpus.tok.en```

Ara podem crear l'arxiu de dues maneres diferents:

* Directament al Terminal de Linux:

```paste corpus.tok.en corpus.tok.es | sed 's/\t/ ||| /' > train.toalign```

O bé mitjançant el script de Python mergefiles.py que es distribueix en els arxius d'aquesta setmana:

```python3 mergefiles.py corpus.tok.en corpus.tok.es > train.toalign```

Ara podem alinear els corpus i obtenir els paràmetres d'entrenament escrivint:

```./fast_align -i train.toalign -d -v -o -p align-en-es_params >train.sp.en.es.align 2> align-en-es_err```

I si volem també l'alineació inversa:

```./fast_align -i train.toalign -r -d -v -o -p align-es-en_params >train.sp.es.en.align 2> align-es-en_err```


