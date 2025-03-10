# 1. Introducción

En este tutorial vas a aprender a evaluar sistemas de traducción automática mediante métricas automáticas, utilizando una aplicación en línea llamada Mateo. La evaluación de sistemas con métricas automáticas tiene sus limitaciones y los resultados se deben tomar como indicativos. Normalmente se utilizan para comparar diversos sistemas y ver si alguno de los sistemas es mejor que los otros. Como que cada métrica automática tiene sus ventajas e inconvenientes, es interesante utilizar más de una métrica en cada evaluación.

# 2. Lecturas recomendadas

En este apartado os recomiendo lecturas sobre Mateo y sobre las métricas automáticas que vamos a utilizar.

**Sobre Mateo**

[Vanroy, B., Tezcan, A., & Macken, L. (2023). MATEO: MAchine Translation Evaluation Online. In M. Nurminen, J. Brenner, M. Koponen, S. Latomaa, M. Mikhailov, F. Schierl, … H. Moniz (Eds.), _Proceedings of the 24th Annual Conference of the European Association for Machine Translation_ (pp. 499–500). Tampere, Finland: European Association for Machine Translation (EAMT).](https://aclanthology.org/2023.eamt-1.52/).

**Sobre BLEU**

[Papineni, K., Roukos, S., Ward, T., & Zhu, W. J. (2002, July). Bleu: a method for automatic evaluation of machine translation. In _Proceedings of the 40th annual meeting of the Association for Computational Linguistics_ (pp. 311-318).](https://aclanthology.org/P02-1040/)

**Sobre TER**

[Snover, M., Dorr, B., Schwartz, R., Micciulla, L., & Makhoul, J. (2006). A study of translation edit rate with targeted human annotation. In _Proceedings of the 7th Conference of the Association for Machine Translation in the Americas: Technical Papers_ (pp. 223-231).](https://aclanthology.org/2006.amta-papers.25/)

**Sobre chrF2**

[Popović, M. (2017, September). chrF++: words helping character n-grams. In _Proceedings of the second conference on machine translation_ (pp. 612-618).](https://aclanthology.org/W17-4770/)

**Sobre COMET**

[Rei, R., Stewart, C., Farinha, A. C., & Lavie, A. (2020, November). COMET: A Neural Framework for MT Evaluation. In Proceedings of the 2020 Conference on Empirical Methods in Natural Language Processing (EMNLP) (pp. 2685-2702).](https://aclanthology.org/2020.emnlp-main.213/)

#3. Uso de Mateo

Para acceder a Mateo sigue el siguiente enlace: [https://mateo.ivdnt.org/Evaluate](https://mateo.ivdnt.org/Evaluate).

El uso es extremadamente intuitivo y no requiere demasiadas explicaciones. Lo importante es que antes de empezar tienes que disponer de los siguientes archivos (conmsideramos un ejemplo de evaluación de un sistema Apertium eng-spa, pero los nombres de los archivos pueden ser diferentes):

* Referencia (Reference file): es el archivo que contiene la traducción de referencia de los segmentos del archivo de evaluación. (por ejemplo eval.es)
* Original (Source file): es el archivo que contiene el original del conjunto de evaluación) (por ejemplo eval.en)
* Hipótesis (que dependiendo de cuántos sistemas comparéis será System #1 file): la traducción automática con el sistema bajo evaluación (por ejemplo eval.en-Apertium.ca)

Es importante tener en cuenta que podremos tantas hipótesis como sistemas estemos comparando. El número de sistemas a comparar se puede establecer con la opción How many systems do you wish to compare? (max. 4).

## 3.1. Selección de las métricas

## 3.2. Evaluación de un único sistema

## 3.3. Comparación de diversos sistemas

