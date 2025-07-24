# Introduction

A very important aspect of a machine translation system is the ability to translate sentences containing HTML/XML tags and that the translation contains those same tags in the right place. In a productive environment complex document formats are translated, such as docx or odt, which contain many labels. If the tags are not recovered in their right place the translated document will have a different format and will often contain errors that will make it not even open. For example, if our translation system receives the sentence:

```This is To <b>simple</b> test.```

The Spanish translation will have to be something of the style:

```This is a simple <b>test</b>```

Rules-based systems, statisticians and some types of neurals (such as s2s), can return, in addition to translation, an alignment between the _tokens_ of the original sentence and translated without labels. In our prayers the tokens would be:

```This is To simple test .```

```1 2 3 4 5 6```

And in Spanish:

```This is a simple test .```

```1 2 3 4 5 6```

And the alignment:

```1-1 2-2 3-3 4-5 5-4 6-6```

With this information of alignment a algorimo can deduce that the labels \<b\> and \</b\> are among the _token_ 4 of the original, but that they will have to be among the 5 of the translation.

Neuronal systems based on Transformers typology are not able to return a correct alignment along with translation. One solution to this is to train the system with _guided alignment_, that is, to dedicate one layer of the neural network to train a system that is able to return alignments.

But it is possible that we already have a trained model without _guided alignment_ that we want to take advantage of. In this case we can enter a [fast_align](https://github.com/clab/fast_align) model, which is able to calculate alignment from the original sentence without tags and the sentence automatically translated without tags. MTUOC-server can call an algorithm that gets this information from fast_align and recover the tags.

In this tutorial we will learn to train an alignment model from a parallel corpus.

# Getting fast_align

Fast_align can be obtained and compiled from [https://github.com/clab/fast_align](https://github.com/clab/fast_align)

You can get fast_align compiled for various operating systems and scripts that we will use in this tutorial from [https://github.com/mtuoc/MTUOC_fast_align](https://github.com/mtuoc/MTUOC_fast_align)

# Creation of the alignment model

We will start from a parallel corpus in Moses format from the pair of languages of interest and from the theme of the translation model we want to use. If it's a model trained by us, we can use the same body of training. It is not necessary to train the alignment model with large corpus, about 5 million segments can be enough, even less. If the corpus is much larger, the training process will be slow and the model created too heavy.

The two corpus to be aligned (language 1 and language 2) must be converted into a single file in a format:

```segmento_L1 ||| segmento_L2```

but where the segments are previously tokenized. The corpus should be tokenized with the same tokenizer to be used in the MTUOC-server. In this example we use the MTUOC project's own tokenizers:

```cat corpus.en | python3 MTUOC_tokenizer_eng.py > corpus.tok.en```

```cat corpus.en | python3 MTUOC_tokenizer_eng.py > corpus.tok.en```

Now we can create the file in two different ways:

* Directly in the Linux Terminal:

```paste corpus.tok.en corpus.tok.es | sed 's/\t/ ||| /' > train.toalign```

Or through the Python mergefiles.py script that is distributed in this week's files:

```python3 mergefiles.py corpus.tok.en corpus.tok.es > train.toalign```

Now we can align the corpus and get the training parameters by writing:

```./fast_align -i train.toalign -d -v -o -p align-en-es_params >train.sp.en.es.align 2> align-en-es_err```

And if we also want the inverse alignment:

```./fast_align -i train.toalign -r -d -v -o -p align-es-en_params >train.sp.es.en.align 2> align-es-en_err```


