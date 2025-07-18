## 1. Introducción

Muy probablemente hayas probado muchos LLMs vía web, como por ejemplo [ChatGPT](https://chatgpt.com/), [Gemini](https://gemini.google.com/) o [Copilot](https://copilot.microsoft.com/). Incluso es posible que hayas experimentado con sitios web, como [lmarena.ai](https://lmarena.ai/) que permite interactuar con un gran número de LLMs.

En este tutorial vamos a aprender a utilizar LLMs que funcionarán localmente en nuestro ordenador. Esto tiene numerosas ventajas entre las que podemos destacar la privacidad absoluta y la reducción de costes, ya que el uso de estos LLMs será gratuito. Además, como veremos también en este tutorial, podremos utilizar estos LLMs descargados en otras aplicaciones. Ahora bien, hay que tener en cuenta que los LLMs pueden llegar a ser archivos muy grandes y que algunos LLMs requieren de capacidad de computación muy elevada para su ejecución.

Afortunadamente existen diversas técnicas que permiten reducir significativamente el tamaño de los modelos LLMs si que se vea demasiado afectada la calidad de los resultados. En el Anexo 1 pongo un resumen (realizado por ChatGPT, de las principales técnicas para la reducción del tamaño de los modelos). Así, antes de descargar e instalar un modelo, mira el tamaño y si es demasiado elevado, mira si hay alguna versión del mismo modelo que ocupe menos.

En el tutorial veremos ejemplos de uso de los LLMs para la traducción, aunque estos LLMs puedan ser generales y puedan responder preguntas y desarrollar diálogos.

El número de LLMs disponibles es creciente y es muy difícil mantener una lista actualizada de todos ellos. Una buena referencia puede ser la página de la Wikipedia [List of large language models](https://en.wikipedia.org/wiki/List_of_large_language_models).

## 2. Lectura recomendada

Os recomiendo esta lectura para haceros una idea del uso de un LLM para la traducción y el modo de evaluarlo.

[Bawden, R., & Yvon, F. (2023, June). Investigating the Translation Performance of a Large Multilingual Language Model: the Case of BLOOM. In EAMT 2023-24th Annual Conference of the European Association for Machine Translation.](https://aclanthology.org/2023.eamt-1.16/)

## 3. Prompts para la traducción con LLMs





## Anexo 1. Técnicas de reducción de los tamaños de los modelos LLM 

Nota importante: Este anexo lo ha escrito ChatGPT en fecha 17/07/2025 como resultado del siguiente prompt: ¿Me puedes explicar cómo se reduce el tamaño de un LLM?

Reducir el tamaño de un modelo de lenguaje grande (LLM, por sus siglas en inglés) implica aplicar distintas técnicas que permiten disminuir el número de parámetros o su demanda computacional, sin perder en exceso la calidad o precisión del modelo. A continuación te explico las principales estrategias:

### 1. Pruning (Poda)

**Qué es**: Elimina pesos o neuronas poco relevantes tras el entrenamiento.

**Tipos**:

* Unstructured pruning: se eliminan conexiones individuales de forma dispersa.
* Structured pruning: se eliminan neuronas, capas o canales completos.

**Ventaja**: Reduce el tamaño del modelo y mejora la velocidad de inferencia.

### 2. Knowledge Distillation

**Qué es**: Entrenar un modelo más pequeño ("student") para imitar el comportamiento de uno más grande ("teacher").

**Cómo funciona**: Se entrena el modelo pequeño con los outputs del grande (probabilidades, logits). El modelo pequeño aprende no solo la respuesta final, sino también las distribuciones intermedias de probabilidad.

**Resultado**: Un modelo más pequeño pero con rendimiento competitivo.

### 3. Quantization (Cuantización)

**Qué es**: Reducir la precisión numérica de los pesos del modelo, por ejemplo, de 32 bits (float32) a 8 bits (int8).

**Tipos**:

* Post-training quantization: se aplica tras el entrenamiento.
* Quantization-aware training: el modelo se entrena con conciencia de que será cuantizado.

**Ventajas**:

* Ahorra espacio.
* Mejora eficiencia en hardware especializado (TPUs, GPUs).

### 4. Weight Sharing (Compartición de Pesos)

**Qué es**: Reutilizar un conjunto pequeño de pesos en diferentes partes del modelo.

**Ejemplo**: Usar los mismos pesos en todas las capas de atención o feed-forward.

**Resultado**: Disminuye significativamente el número de parámetros únicos.

### 5. Low-Rank Factorization (Factorización de Baja Rango)

**Qué es**: Aproximar matrices grandes del modelo (como pesos de transformadores) mediante descomposición en productos de matrices de menor rango.

**Ejemplo**: Matriz W ≈ A × B, donde A y B son matrices más pequeñas.

**Ventaja**: Menos parámetros y menos operaciones en inferencia.

## 6. Tensor Decomposition y Sparsity

**Tensor Decomposition**: similar a la factorización de matrices, pero para tensores (estructuras multidimensionales).

**Sparsity (Dispersión)**: aprovechar que muchos pesos pueden ser cero o cercanos a cero.

Esto reduce tanto memoria como cálculo en tiempo de ejecución.

### 7. Adapter Layers / LoRA (Low-Rank Adaptation)

En lugar de modificar todo el modelo, se añaden capas ligeras (adapters) o se insertan actualizaciones de bajo rango (LoRA), entrenadas para tareas específicas. Así:

* Se conserva el modelo original congelado.
* Solo se almacenan y ejecutan los componentes ligeros adaptativos.
* Esto es especialmente útil para reducir el tamaño de modelos personalizados o multiidioma.

### Combinación de Técnicas

Muchas implementaciones prácticas combinan varias técnicas:

Ej.: distillation + quantization + pruning.