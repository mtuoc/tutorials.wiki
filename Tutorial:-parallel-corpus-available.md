# 1. Introduction

To train CAT systems we will need to have a parallel corpus of sufficient size. There are several repositories on the Internet where we can obtain parallel corpus for different pairs of languages and specialties. There are several repositories that have parallel corpus for free download. As we will see there is one that stands out among all of them: Opus Corpus, although there are also other interesting options.

In this tutorial we will also see the main formats in which these parallel corpuses are distributed.

# 2. Recommended reading

[Tiedemann, J. (2022). From open parallel corpora to public translation tools: The success story of OPUS. In _LIVE and LEARN: Festschrift in honor of Lars Borin_ (pp. 133-138). University of Göteborg.](https://helda.helsinki.fi/server/api/core/bitstreams/bcc5e5f6-f7a0-40f0-8651-796c8178c658/content)

# 3. Opus Corpus

There is a repository that highlights mainly: [Opus Corpora] (https://opus.nlpl.eu/). Access this resource and inspect it carefully. As you will see, there is a seeker where you can put the starting language and the arrival language. If you start with English and end with Spanish, see how many corpora come out. You will find a table with basic statistics on the number of segments and tokens. It is important to remember that each corpus name is a link and by clicking on them, you go to a page where the details of the specified corpus are explained.

A very important aspect to take into account about these corpus is that the starting language of the corpus does not have to be the original real language as well as the arrival one does not have to be the translation. For example, in an English-Spanish corpus, in one segment it may be English as the original and Spanish as the translation, but in another it may be the other way around or even that the two languages are in fact the translation of a third language which would be the original. By looking at the detailed description of the corpus we will be able to know, or rather intuit, whether they are in fact the originals or not.

Another aspect is that some of the corpora are really huge and downloading them takes a lot of time and you need a lot of hard disk space on your computer.

Now download some small corpus, for example the EMEA, with little more than 1M segments (do not download now the ELRC-EMEA, which is much larger). You will see that you can download it in Moses format and in TMX format. Download the two formats, unzip the files if necessary and watch (by opening it in a good text editor (some advice on which text editors are suitable is given below)). A little further on in this tutorial we explain all the details about these formats and how to move from one to another.

# 3. ELRC-SHARE

[ELRC-SHARE](https://elrc-share.eu) is a language data repository containing approximately 6,000 data sets of different sizes. It is important to note that these resources have different access licences and that not all of them are free. It explores the NTEU corpora, which are the ones that have been used to train neural machine translation systems [eTranslation](https://commission.europa.eu/resources-partners/etranslation_es).

# 4. Standard formats of parallel corpus

## 4.1. Moses format

The Moses format is very common and consists of two text files, one for each language, in which each line has a segment and these segments are aligned line by line. That is, the first line of the file of the starting language corresponds to the first line of the file of the arrival language.

## 4.2. Tabulated Text Format

This format is also very common and is a single text file with two fields separated by a tabulator. The first field corresponds to the segment in the starting language and the second field to the segment in the arrival language.

## 4.3. TMX format

This format is the standard for the exchange of translation memories. Let us remember that parallel translation and corpus memories are very similar concepts. This format is somewhat less practical for large parallel corpus, as all the marking it carries makes the file sizes much larger than the size of the corresponding Moses or tabulated text files.

# 5. Conversion between parallel corpus formats

## 5.1. Conversion from Moses format to tabulated text

This conversion can easily be done with standard Unix instructions. If we have the Moses corpus.SL and corpus.TL files we can move it to tabulated text by doing:

`paste corpus.SL corpus.TL > corpus-SL-TL.txt`

We can take advantage of this operation to remove repeated segments by using the following instruction:

`paste corpus.SL corpus.TL | sort | uniq | shuf > corpus-uniq-SL-TL.txt`

The part `sort  uniq` deletes repetitions and results in an alphabetically ordered file. To remove this alphabetical order we use `shuf` to randomize the segments. Note Unix's ability to concatenate instructions using a _pipe_ (|).

Here we must remember that any operation on a parallel corpus that involves the elimination of a segment, such as the one we have just seen of eliminating repetitions, must be done on a tabulated corpus and not on the two Moses files, because if we modify one of the Moses files and not the other, the alignment is lost.

It is very important to note that in the previous instructions we have considered that the segments of the corpus do not contain tabulators. If any segment contains a tab character, which matches the separator character of the fields, the result of `paste` would be a segment with more than two fields and incorrect alignment. If we are not sure whether the segments contain tabulators, we can be sure by replacing all possible tabulators with spaces. This can be achieved with the following instruction:

`sed 's/\t/ /g' file.txt > filemod.txt`

or with:

`expand -t 1 file.txt > filemod.txt`

## 5.2. Conversion of tabulated text to Moses format

If we have a tabulated text file, corpus-SL-TL.txt, and we want to convert it into its corresponding two Moses files, we can type in a Linux terminal:

```
cut -f 1 corpus-SL-TL.txt > corpus.SL
cut -f 2 corpus-SL-TL.txt > corpus.TL
```

## 5.3. Conversion from TMX file to tabulated text

To do this conversion we can use the programs found in the following repository: [https://github.com/mtuoc/MTUOC-TMX2tabtxt](https://github.com/mtuoc/MTUOC-TMX2tabtxt). A detailed explanation of how to perform this conversion can be found in the [Tutorial: TMX to Tabular Text Conversion](https://github.com/mtuoc/tutorials/wiki/Tutorial:-conversi%C3%B3n-de-TMX-a-texto-tabulado).

