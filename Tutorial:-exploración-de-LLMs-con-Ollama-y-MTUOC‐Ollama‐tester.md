## 1. Introducción

Muy probablemente hayas probado muchos LLMs vía web, como por ejemplo [ChatGPT](https://chatgpt.com/), [Gemini](https://gemini.google.com/) o [Copilot](https://copilot.microsoft.com/). Incluso es posible que hayas experimentado con sitios web, como [lmarena.ai](https://lmarena.ai/) que permite interactuar con un gran número de LLMs.

En este tutorial vamos a aprender a utilizar LLMs que funcionarán localmente en nuestro ordenador. Esto tiene numerosas ventajas entre las que podemos destacar la privacidad absoluta y la reducción de costes, ya que el uso de estos LLMs será gratuito. Además, como veremos también en este tutorial, podremos utilizar estos LLMs descargados en otras aplicaciones. Ahora bien, hay que tener en cuenta que los LLMs pueden llegar a ser archivos muy grandes y que algunos LLMs requieren de capacidad de computación muy elevada para su ejecución.

Afortunadamente existen diversas técnicas que permiten reducir significativamente el tamaño de los modelos LLMs si que se vea demasiado afectada la calidad de los resultados. En el Anexo 1 pongo un resumen (realizado por ChatGPT, de las principales técnicas para la reducción del tamaño de los modelos). Así, antes de descargar e instalar un modelo, mira el tamaño y si es demasiado elevado, mira si hay alguna versión del mismo modelo que ocupe menos.

En el tutorial veremos ejemplos de uso de los LLMs para la traducción, aunque estos LLMs puedan ser generales y puedan responder preguntas y desarrollar diálogos.

El número de LLMs disponibles es creciente y es muy difícil mantener una lista actualizada de todos ellos. Una buena referencia puede ser la página de la Wikipedia [List of large language models](https://en.wikipedia.org/wiki/List_of_large_language_models).

## 2. Lectura recomendada

Os recomiendo esta lectura para haceros una idea del uso de un LLM para la traducción y el modo de evaluarlo.

[Bawden, R., & Yvon, F. (2023, June). Investigating the Translation Performance of a Large Multilingual Language Model: the Case of BLOOM. In EAMT 2023-24th Annual Conference of the European Association for Machine Translation.](https://aclanthology.org/2023.eamt-1.16/)

## 3. LLMs _instruct_ y modelos específicos para la traducción

Una primera distinción importante entre LLMs para el uso en traducción es entre los modelos _instruct_ y los específicos para la traducción.

* Los LLM generales _instruct_ son capaces de llevar a cabo muchas tareas que dependerá de la instrucción que le pongas (o _prompt_): contestar preguntas, hacer diálogos, resúmenes, etc. Entre estas tareas también está la de traducción de textos, para lo que daremos un prompt específico. Ejemplos de modelos generales son ChatGPT, Gemini, Llama....
* Los LLM para la traducción son modelos que sólo saben traducir y no les puedes pedir otras tareas (bueno, pedirlas sí que puedes, pero no la responderán satisfactoriamente). Muchos de estos modelos vienen de LLMs generales a los que se les ha hecho un _finetuning_ para la traducción exponiendo a estos modelos a textos paralelos. En general estos modelos tienen predefinidos unos prompt específicos para traducir, que se derivan de cómo se le ha presentado el corpus paralelo para hacer el finetuning para la traducción. Además de traducir, estos modelos específicos pueden llevar a cabo otras tareas relacionadas con la traducción, como la corrección de errores o la postedición automática. Ejemplos de modelos específicos para la traducción son TowerInstruct y SalamandraTA.

Otro aspecto muy importante a tener en cuenta para el uso de LLMs para la traducción es si el LLM "sabe" esta lengua, es decir, si en el corpus de entrenamiento había una cantidad suficiente de textos para nuestro par de lenguas. Si no es así, es posible que el sistema también pueda llevar a cabo traducciones pero serán del tipo _zero shot_. una traducción zero-shot es aquella en la que el modelo traduce entre dos idiomas sin haber sido explícitamente entrenado en ese par de lenguas durante su fase de entrenamiento supervisado.

Por este motivo es muy importante consultar las fichas detalladas de los modelos que pretendamos utilizar para saber más detalles sobre las lenguas disponibles y recomendaciones de prompts.

## 4. Prompts para la traducción con LLMs

En este apartado vamos a analizar algunos prompts relacionados con la traducción. Puedes probar estos prompts con [ChatGPT](https://chat.openai.com/) o cualquier otro sistema comercial. También puedes probar los prompts con diferentes modelos en [lmarena.ai](https://lmarena.ai/). Más adelante en este mismo tutorial aprenderemos a probar estos modelos con MTUOC-Ollama-tester, e incluso aprenderemos a utilizarlos con MTUOC-server, lo que nos permitirá utilizar los modelos en Trados, OmegaT y con las herramientas de Okapi.


Recordemos lo que hemos explicado en el apartado anterior. Si el modelo que vamos a utilizar es específico para la traducción, la propia ficha del modelo nos dirá qué prompt conviene utilizar. Vamos a ver los ejemplos de TowerInstruct y SalamandraTA.

### 4.1. Prompts específicos para LLMs específicos para traducción

**4.1.a. TowerInstruct**

En la ficha de [TowerInstruct](https://huggingface.co/Unbabel/TowerInstruct-7B-v0.1) se especifica que el prompt tiene que tener la estructura:

```
Translate the following text from [Source_language] into [Target_language].
[Source_language]: [The source language text to translate].
[Target_language]:
```

Por ejemplo, si escribimos:

```
Translate the following text from English into Spanish.
English: This is a sample sentence to be translated.
Spanish:
```

Y el modelo TowerInstruct devolverá:

```Este es un ejemplo de oración que se debe traducir.```

Hay que tener en cuenta que el sistema también responderá satisfactoriamente a prompts similares, por ehjemplo:

```
English: This is a sample sentence to be translated.
Spanish:
```

**4.1.b. SalamandraTA**

En la ficha del modelo [SalamandraTA](https://huggingface.co/BSC-LT/salamandraTA-2b-instruct) se propone el mismo prompt que para TowerInstruct.

### 4.2. Prompts para traducir con LLMs generales


En la lectura recomendada se estudian 7 prompts que reproducimos a continuación:

**Tabla 1 – Prompts para traducción (WMT’14)**

| **#** | **Nombre del prompt**        | **Estructura del prompt**                                                                                   | **Variantes disponibles**                                                                                         |
|-------|------------------------------|-------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------|
| 1–2   | a good translation           | Given the following source text (in L1): `[source sentence]`, a good L2 translation is: `[target sentence]` | -target / -source+target                                                                                          |
| 3     | version                      | If the original version says `[source sentence]` then the L2 version should say: `[target sentence]`         | -target                                                                                                           |
| 4     | gpt3                         | What is the L2 translation of the sentence: `[source sentence]`? `[target sentence]`                         | -target                                                                                                           |
| 5–6   | xglm                         | (L1:) `[source sentence]` = L2: `[target sentence]`                                                          | -target / -source+target                                                                                          |
| 7     | translate as                 | `[source sentence]` translates into L2 as: `[target sentence]`                                               | -target                                                                                                           |

> 🔹 **L1**: idioma de origen; **L2**: idioma de destino.  
> 🔹 Las variantes *-target* solo indican el idioma de destino.  
> 🔹 Las variantes *-source+target* indican explícitamente tanto el idioma de origen como el de destino. En el artículo original, el idioma origen aparece entre paréntesis y en rojo.

Puedes probar alguno de estos prompts i observar el resultado. Dependiendo del modelo y del prompt es posible que el sistema, además de la traducción devuelva explicaciones adicionales. Por ejemplo, si en ChatGPT probáis el prompt:

```
Given the following source text (in English): "This is a sample sentence to be translated", a good Spanish translation is: 
```

Devolverá (prueba hecha el día 18/07/2025)

```
A good Spanish translation of:

"This is a sample sentence to be translated"

is:

"Esta es una frase de muestra para traducir."

Alternative natural variant:
"Esta es una oración de ejemplo para traducir."

Explanation:
"Esta es" = "This is" (feminine form because frase or oración is feminine)

"una frase de muestra" / "una oración de ejemplo" = "a sample sentence"

"para traducir" = "to be translated" (expressing purpose using the infinitive)

Both versions are grammatically correct. The choice between frase and oración may depend on the regional or stylistic preference:

Frase is more common in informal usage and refers to a phrase or sentence.

Oración is often preferred in grammatical or formal contexts when referring strictly to a full sentence.

Let me know if you need a variant tailored to a specific dialect or register.
```

Esto puede resultar interesante si el que lee la respuesta es una persona. Pero si queremos hacer consultas automáticas al LLM desde una API, por ejemplo en una herramienta de traducción asistida, lo que desearemos es que el LLM devuelva la traducción y nada más. Esto se puede conseguir modificando ligeramente el prompt. Por ejemplo el prompt:

```
Provide only the translation and nothing else. Given the following source text (in English): "This is a sample sentence to be translated", a good Spanish translation is: 
```
Devuelve únicamente:

```
Esta es una frase de muestra para traducir.
```

Sobre el diseño de prompts eficientes para la traducción se pueden encontrar varios enlaces en Internet. Incluso es posible preguntar a un LLM sobre cómo confeccionar estos prompts. Otra vez, lo interesante será ir probando diversas variaciones hasta que encontremos un prompt que nos funcione satisfactoriamente.

Esquemáticamente podemos dividir el prompt en diversas secciones, que no necesariamente tendrán que aparecer en el orden en el que las presentamos, ni tendrán que aparecer todas ellas. Además, los ejemplos los pongo en inglés, pero pueden estar en otras lenguas.:

* Explicar el papel del asistente, es decir, del LLM, con frases del estilo: "You are an experienced professional translator", "You are a experienced professional technical|medical|literary|... translator from English into Spanish"
* Especificar cómo queremos obtener el resultado: "Provide the translation and nothing else.", "Provide the result in json format "source:", "translation:"".
* Proporcionar la frase, párrafo o documento a traducir: "The source sentence is "This is a sample sentence to be translated."
* Proporcionar un glosario terminológico: "Using the following glossary "interest rate":"tipo de interés"". Esta información pueden venir de una base de datos terminológica.
* Proporcionar ejemplos de traducción, que pueden provenir, por ejemplo, de memorias de traducción.
* Proporcionar un

Veamos ahora algunos ejemplos de resultados obtenidos con ChatGPT el día 18/07/2025:

***
**CONTROL SOBRE EL FORMATO DE SALIDA:"**

**Prompt:"**

You're a professional English to Spanish translator. Provide the result in json format "source:", "translation:". The source sentence is "This is a sample sentence to be translated."

**Resultado:"**

{
  "source": "This is a sample sentence to be translated.",
  "translation": "Esta es una frase de ejemplo para traducir."
}

***
***
**AÑADIR GLOSARIOS, EJEMPLOS Y PALABRAS A EVITAR:"**

***
**Prompt:"**

You're a professional English to Spanish translator specialized in economy. Translate the following sentence providing the translation and nothing else. "An interest rate is a percentage that represents the cost or return generated by a loan or certain saving instruments."

**Resultado:"**

Una tasa de interés es un porcentaje que representa el costo o el rendimiento generado por un préstamo o ciertos instrumentos de ahorro.

***
**Prompt:"**

You're a professional English to Spanish translator specialized in economy. Translate the following sentence providing the translation and nothing else. "An interest rate is a percentage that represents the cost or return generated by a loan or certain saving instruments." Use the following glossary: "interest rate":"tipo de interés"

**Resultado:"**

Un tipo de interés es un porcentaje que representa el coste o el rendimiento generado por un préstamo o ciertos instrumentos de ahorro.

***
**Prompt:"**

You're a professional English to Spanish translator specialized in economy. Translate the following sentence providing the translation and nothing else. "An interest rate is a percentage that represents the cost or return generated by a loan or certain saving instruments." Use the following glossary: "interest rate":"tipo de interés". Use the following example "A mortgage loan is a loan used either by purchasers of real property to raise funds to buy real estate, or by existing property owners to raise funds for any purpose while putting a lien on the property being mortgaged.":"Un préstamo hipotecario se define como un préstamo utilizado por compradores de bienes inmuebles para recaudar fondos para comprar bienes inmuebles, o por propietarios de propiedades existentes para recaudar fondos para cualquier propósito mientras se coloca un gravamen sobre la propiedad que se hipoteca."

**Resultado:"**

Un tipo de interés se define como un porcentaje que representa el coste o el rendimiento generado por un préstamo o ciertos instrumentos de ahorro.

***
**Prompt:"**

You're a professional English to Spanish translator specialized in economy. Translate the following sentence providing the translation and nothing else. "An interest rate is a percentage that represents the cost or return generated by a loan or certain saving instruments." Use the following glossary: "interest rate":"tipo de interés". Use the following example "A mortgage loan is a loan used either by purchasers of real property to raise funds to buy real estate, or by existing property owners to raise funds for any purpose while putting a lien on the property being mortgaged.":"Un préstamo hipotecario se define como un préstamo utilizado por compradores de bienes inmuebles para recaudar fondos para comprar bienes inmuebles, o por propietarios de propiedades existentes para recaudar fondos para cualquier propósito mientras se coloca un gravamen sobre la propiedad que se hipoteca.". Avoid the use of "préstamo" in the translation.

**Resultado:"**

Un tipo de interés se define como un porcentaje que representa el coste o el rendimiento generado por una operación de crédito o ciertos instrumentos de ahorro.

***
***

## 5. Prompts para otras tareas relacionadas con la traducción

A los LLMs, ya sean específicos para la traducción como generales, se les pueden pedir tareas diferentes a la traducción, pero también relacionadas con la traducció. En este apartado mostramos algunos ejemplos de prompt extraídos de las fichas de algunos modelos, aunque se pueden probar también con otros modelos.

### 5.1. SalamadraTA

El modelo [SalamandraTA](https://huggingface.co/BSC-LT/salamandraTA-2b-instruct) en su ficha de modelo propone los siguientes prompts.

**Posedición automática:**

```
Please fix any mistakes in the following {source}-{target} machine translation or keep it unedited if it's correct.
Source: {source_sentence}
MT: {machine_translation}
Corrected:"
```

**Traducción a nivel de párrafo:**

```
Please translate this text from {source} into {target}.
{source}: {paragraph}
{target}:
```

**Reconocimiento de entidades nombradas:***

```
Analyse the following tokenized text and mark the tokens containing named entities.
Use the following annotation guidelines with these tags for named entities:
- ORG (Refers to named groups or organizations)
- PER (Refers to individual people or named groups of people)
- LOC (Refers to physical places or natural landmarks)
- MISC (Refers to entities that don't fit into standard categories).
Prepend B- to the first token of a given entity and I- to the remaining ones if they exist.
If a token is not a named entity, label it as O.
Input: {list of words in a sentence}
Marked: 
```

**Corrección gramatical:**

```
Please fix any mistakes in the following {source} sentence or keep it unedited if it's correct.
Sentence: {sentence}
Corrected:
```

## 6. Ollama

### 6.1. Introducción

Ollama es una plataforma que permite ejecutar grandes modelos de lenguaje (LLM) de forma local en cualquier ordenador. Ofrece una interfaz sencilla para descargar, ejecutar e interactuar con modelos como LLaMA, Mistral, Gemma, entre otros, sin necesidad de depender de servicios en la nube. Ollama facilita el uso de estos modelos en tareas como generación de texto, resumen, preguntas y respuestas, y más, todo desde una línea de comandos o mediante su API local.

Está diseñado para ser ligero, fácil de usar y multiplataforma, compatible con Windows, Linux y macOS.

Toda la información sobre Ollama está en [https://ollama.com/](https://ollama.com/).

### 6.2. Instalación de Ollama

**Windows:**

Descarga el instalador para Windows de [https://ollama.com/download/windows](https://ollama.com/download/windows) y ejecuta el instalador.

**Linux:**

Desde un terminal de Linux escribe:

`sudo curl -fsSL https://ollama.com/install.sh | sh`


**Mac:**

Se puede instalar de dos manera, siempre desde un terminal. Puedes escribir:

`curl -fsSL https://ollama.com/install.sh | sh`

O bien:

`brew install ollama`

También es posible descargar el instalador (.dmg) de [https://ollama.com/download/mac](https://ollama.com/download/mac).

### 6.3. Instalación de un modelo

Una vez instalado Ollama, podremos instalar todos los modelos que deseemos. Sobre esto hay que tener en cuenta varios aspectos:

* Desde la página principal de Ollama ([https://ollama.com/](https://ollama.com/)) hay un buscador de modelos. Se introduce el nombre y aparecen las coincidencias.
* Muchos modelos se distribuyen en diferentes tamaños. Hay que tener en cuenta el espacio de disco disponible y la potencia de nuestro ordenador, para ser realistas y descargar modelos con tamaños adecuados a nuestro hardware.
* Puedes instalar los modelos desde Ollama o bien desde el programa que os proponemos en la siguiente sección.

Para instalar un modelo desde Ollama, por ejemplo el modelo deepseek-r1:8b podemos escribir en un Teminal o pantalla de Símbolo de Sistema:

`ollama run deepseek-r1:8b`

## 7. MTUOC Ollama Tester

### 7.1. Introducción

Este programa permite descargar y probar modelos de Ollama de una manera muy sencilla. Se puede descargar de [https://github.com/mtuoc/MTUOC-Ollama-tester](https://github.com/mtuoc/MTUOC-Ollama-tester). En las Releases hay versiones ejecutables para Windows. Para poder ejecutar el programa, es necesario instalar Ollama previamente. 

La interfaz gráfica del programa está organizada en tres secciones diferenciadas:

* Modelos y parámetros: en esta sección se puede seleccionar alguno de los modelos descargados, descargar nuevos modelos y ajustar los parámetros de los modelos.
* Mensajes de chat (_Chat messages_): en esta sección podremos especificar los prompts que queremos enviar al LLM. Esta sección tiene tres cuadros de texto de entrada: role\_system, role\_user y role\_assistant y uno de salida, Response, donde el LLM mostrará la respuesta.
* Expresión regular (_Regular expression_): en esta sección podemos poner y probar una expresión regular que permita extraer la respuesta del sistema sin información adicional. Es interesante para poder automatizar la consulta a LLMs con, por ejemplo, [MTUOC-server](https://github.com/mtuoc/MTUOC-server).

### 7.2. Sección modelos y parámetros

Esta sección tiene el siguiente aspecto:

![](https://github.com/mtuoc/tutorials/blob/main/images/ollama-seccion-modelos.jpeg)

En esta sección podemos seleccionar el modelo de la lista desplegable o bien instalar un nuevo modelo. Recuerda también que se pueden instalar, listar y borrar modelos desde Terminal (mira el anexo 2 de este tutorial). Cuando instalemos un nuevo modelo tendremos que hacer click en el botón Refresh.

Además podemos especificar una serie de parámetros avanzados. En un primer momento ¡NO LOS TOQUES! ya que los valores por defecto que aparecen pueden adecuados en la mayoría de los casos. Cuando acabes este tutorial, puedes experimentar con estos parámetros consultando el anexo 3.

### 7.3. Sección mensajes de chat

En esta sección tenemos los siguientes cuadros de texto:

![](https://github.com/mtuoc/tutorials/blob/main/images/ollama-seccion-chat.jpeg)

En la sección role:user pondremos el prompt, es decir, la petición que hacemos al sistema y al hacer clic en Send se enviará al modelo y se obtendrá la respuesta en el cuadro Response.

Pero vemos que hay tres cuadros de texto donde podemos poner la petición: role:system, role:user y role:assistant. Aunque podemos utilizar sólo el role:user, los otros son útiles para hacer prompts más precisos en algunos modelos.  Los roles system, user y assistant indican quién está hablando y con qué propósito:

**role: system**
* Quién es: La voz "invisible" que configura el comportamiento del asistente.
* Función: Define el contexto inicial, las instrucciones o el estilo del asistente.

Ejemplo:

`{ "role": "system", "content": "Eres un experto en lingüística que responde en catalán." }`

* Importancia: Solo se establece una vez (generalmente al inicio) y no cambia durante la conversación, salvo que se reinicie o modifique a propósito.

**role: user**

* Quién es: La persona que interactúa con el modelo (el usuario final).
* Función: Representa los mensajes o preguntas reales que se le hacen al asistente.

Ejemplo:

`"role": "user", "content": "Què és una gramàtica generativa?" }`

**role: assistant**

* Quién es: El modelo que responde (por ejemplo, ChatGPT).
* Función: Contiene las respuestas generadas por el sistema basadas en los mensajes previos.

Ejemplo:

`{ "role": "assistant", "content": "La gramàtica generativa és una teoria lingüís..."}`

### 7.4. Sección expresión regular

Esta sección sirve para experimentar con expresiones regulares que nos permitan detectar la respuesta sin información adicional y es útil para configurar un MTUOC-server que automatice las peticiones a un LLM. No explicaremos esta sección en este tutorial, ya que hay un tutorial dedicado íntegramente a la integración de Ollama con MTUOC-server.

Esta sección tiene el siguiente aspecto:

![](https://github.com/mtuoc/tutorials/blob/main/images/ollama-seccion-expresionregular.jpeg)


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

## Anexo 2. Uso de Ollama desde terminal

Este anexo describe cómo interactuar con Ollama desde la terminal para gestionar modelos y realizar peticiones (prompts) directamente.

### 1. Listar modelos instalados
Para ver qué modelos están ya descargados e instalados localmente:

`ollama list`

Este comando mostrará una lista con nombre, tamaño, fecha de instalación y etiquetas de los modelos disponibles.

### 2. Instalar nuevos modelos

Para descargar un modelo desde el repositorio oficial de Ollama, usa:

`ollama run <modelo>`

Por ejemplo, para instalar y usar el modelo llama3:

`ollama run llama3`

El modelo se descarga la primera vez. Las siguientes veces, se carga directamente desde tu equipo.

También puedes instalarlo sin ejecutarlo con:

`ollama pull llama3`

### 3. Hacer prompts desde terminal

Una vez tengas el modelo instalado, puedes iniciar una conversación directamente:

`ollama run llama3`

Luego escribe tu prompt. Por ejemplo:

`> ¿Qué es el humanismo renacentista?`

El modelo generará una respuesta que se mostrará en la terminal. Puedes seguir escribiendo nuevos mensajes mientras la sesión esté abierta.

### 4. Salir del modo interactivo

Para salir del modo de conversación interactiva de Ollama, pulsa:

`Ctrl + C`

Esto finalizará la sesión y volverás a tu línea de comandos habitual.

### 5. Ejecutar prompts en una sola línea (modo script)

Si deseas automatizar una pregunta/respuesta en un solo comando:

`echo "Resume el argumento de 'El Quijote'" | ollama run llama3`

O usando curl contra la API local de Ollama (puerto 11434):

```
curl http://localhost:11434/api/generate -d '{
  "model": "llama3",
  "prompt": "Resume el argumento de El Quijote"
}'
```


## Anexo 3. Parámetros avanzados de Ollama

**temperature**

* Qué hace: Controla la aleatoriedad de las respuestas.
* Valor bajo (ej. 0.1): resultados más predecibles y repetitivos.
* Valor alto (ej. 0.9): resultados más creativos y variados.
* Consejo: 0.7–1.0 es un rango típico para generar texto con variedad.

**top_p** 

* Qué hace: Usa nucleus sampling, limitando la elección a las palabras más probables cuyo conjunto suma el porcentaje indicado.
* Valor 1.0: el modelo puede elegir entre todas las palabras posibles.
* Valor 0.9: limita la elección a las palabras que juntas sumen el 90% de probabilidad.
* Consejo: ayuda a hacer el texto más coherente pero flexible.

**top_k**

* Qué hace: Limita las opciones a las k palabras más probables en cada paso.
* Valor bajo: más controlado, menos creativo.
* Valor alto: más posibilidades, más creatividad.
* Consejo: suele usarse en combinación con top_p, o uno u otro.

**repeat_penalty**

* Qué hace: Penaliza palabras o frases repetidas en el texto generado.
* Valor > 1: evita que se repitan las mismas palabras constantemente.
* Valor < 1: permite más repetición.
* Consejo: 1.1 es razonable si notas repeticiones molestas.

**seed**

* Qué hace: Establece una semilla para hacer el resultado reproducible.
* Sin valor (vacío): resultados diferentes cada vez.
* Con valor numérico: puedes obtener el mismo resultado si repites la generación.

**num_predict**

* Qué hace: Define el número máximo de tokens (palabras/piezas) que el modelo puede generar.
* Valor -1: sin límite, hasta que el modelo decida parar.
* Valor positivo: fuerza una longitud máxima.
* Consejo: útil para limitar la respuesta si el modelo genera demasiado texto.

**as_json**

* Qué hace: Indica si el resultado debe devolverse en formato JSON.
* False: salida normal, solo el texto.
* True: devuelve un JSON estructurado (por ejemplo: { "response": "...texto..." }).