## Introduction

[ctranslate2] (https://github.com/OpenNMT/CTranslate2) is an optimized library for inference with neuronal machine translation models, such as those trained with OpenNMT or Marian, quickly and efficiently in CPU and GPU. It is designed to facilitate the implementation of translation engines in production, significantly reducing memory usage and response time.

In this tutorial we will explain how to convert a model of transformed translation trained with Marian to ctranslate.  This conversion will allow Marian engines to be used without the need to launch a Marian server and with greater compatibility with various operating systems. 

## Required composites 

To perform this conversion we need the following components:

* The Marian model (it has to be type transformer in npz format): model.npz 
* Vocab-SL.yml and vocab-TL.yml vocab, for example: vocab-es.yml and vocab-en.yml.  It is also necessary to know the dimension of vocabulary, for example, 32,90, 64,000 etc. If it is not known you can count on wc -l (they will give inaccurate figures, for example, if in theory the voabulars are 800, maybe give 10 and 11. 320 00 24.389 30.094
* ctranslate2 installed in the system. Follow the instructions of [https://github.com/OpenNMT/CTranslate2](https://github.com/OpenNMT/CTranslate2]. It can be easily installed
* The script [completeVocab.py] (https://github.com/mtuoc/MTUOC-Marian-training/blob/main/completeVocab.py)

## Model conversion

It is important that you always work with copies of the files, as they are modified during the process.

###1. Completing glossaries

The glossaries have to be the same size and conform to the exact number provided for in the training.  Then you have to run the script [completeVocab.py] (https://github.com/mtuoc/MTUOC-Marian-training/blob/main/completeVocab.py)

'''
python3 completeVocab.py vocab-es.yml 32000
python3 completeVocab.py vocab-en.yml 32000
'''

###2. Model conversion

Suppose we have the model.npz and the vocabulary with the sizes completed in the subdirectory convertmodel. 

```ct2-marian-converter --model_path ./convertmodel/model.npz --vocab_paths ./convertmodel/vocab-es.yml ./convertmodel/vocab-en.yml --output_dir ctranslate2-model```

This command will create the ctranslate0-model directory that will contain the converted model- 
