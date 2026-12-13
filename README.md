# Keep Talking

Apuntes de estudio en español sobre cómo funcionan los modelos de lenguaje, de contar letras a los agentes.

![Línea de tiempo de los modelos de lenguaje: Markov en 1913, Shannon en 1948, ELIZA en 1966, la traducción estadística en 1990, la red de Bengio en 2003, word2vec en 2013, seq2seq y atención en 2014, el Transformer en 2017, GPT y BERT en 2018, GPT-3 en 2020, ChatGPT en 2022, los modelos que razonan en 2024 y los agentes en 2025](imagenes/linea-de-tiempo.png)

> *For millions of years mankind lived just like the animals. Then something happened which unleashed the power of our imagination. We learned to talk.*

Este repo es mi cuaderno para entender los modelos de lenguaje desde abajo. Sigue el curso [CME 295, Transformers & Large Language Models](https://cme295.stanford.edu/syllabus/) de Stanford (otoño de 2026) y le agrega la historia, la matemática clásica y código que se puede correr. Todos los ejemplos usan un mismo texto, el *Quijote*, así que los resultados se pueden comparar de un notebook a otro. Va creciendo a medida que avanzo en el curso.

## Por qué «Keep Talking»

El nombre es un tributo a **Stephen Hawking** y a **Pink Floyd**. «Keep Talking» es una canción de *The Division Bell* (1994) que usa la voz sintetizada de Hawking, grabada para un aviso de BT. Es la cita de arriba: lo que nos cambió como especie fue aprender a hablar. Este repo trata de máquinas que aprendieron a hacerlo.

## Contenido

| Parte | Notebook | Qué cubre |
|---|---|---|
| **00 · Introducción** | [Keep talking: de contar letras a los agentes](00-introduccion/01_keep_talking.ipynb) | Qué es un modelo de lenguaje y la regla de la cadena. Markov contando vocales, las aproximaciones de Shannon, ELIZA y la perplejidad de los n-gramas, todo corrido sobre el *Quijote*. Después, la historia de Bengio a los agentes, con sus papers |
| **01 · Tokenización** | [Qué es un token](01-tokenizacion/01_que_es_un_token.ipynb) | Alfabeto, vocabulario y tokenizador como funciones. Tokens por palabra, por carácter y por byte. Las leyes de Zipf y de Heaps en el *Quijote*, las palabras fuera del vocabulario, UTF-8 y los tokens especiales |
| | [BPE desde cero](01-tokenizacion/02_bpe_desde_cero.ipynb) | El algoritmo del paper de Sennrich, con su código original y una implementación propia que da las mismas fusiones. BPE entrenado sobre el *Quijote*, cuánto comprime, y BPE por bytes con el tokenizador real de GPT-2 |

Cada notebook termina con un resumen y ejercicios. Lo que viene de la clase se marca con el número de lámina; lo que agrego yo lleva su fuente.

## Cómo leerlo

Los notebooks se leen en GitHub sin correr nada: el código está ejecutado y los gráficos a la vista.

Para correrlos:

```bash
git clone https://github.com/B3njjaman/keep-talking.git
cd keep-talking
pip install -r requirements.txt
jupyter notebook
```

Están corridos con Python 3.11, NumPy 2.4, Matplotlib 3.10 y tokenizers 0.22. El notebook de BPE tarda cerca de un minuto en aprender sus 1.000 fusiones. Para la parte de GPT-2 se descarga de Hugging Face solo el archivo del tokenizador, no el modelo.

## La ruta

Sigue el orden de la clase 1 de CME 295 y después el resto del curso:

- [x] Introducción: historia y tareas del lenguaje natural
- [x] Tokenización: definiciones, niveles y BPE
- [ ] Embeddings y word2vec
- [ ] RNN y LSTM
- [ ] Atención
- [ ] La arquitectura Transformer
- [ ] Un ejemplo de punta a punta
- [ ] Clases 2 a 9 de CME 295: LLM, entrenamiento, RL, sistemas, agentes, evaluación y difusión

## El texto de los ejemplos

[`datos/quijote.txt`](datos/quijote.txt) es *Don Quijote de la Mancha*, de Miguel de Cervantes, en la edición de Project Gutenberg ([eBook #2000](https://www.gutenberg.org/ebooks/2000)). Es de dominio público; le quité el encabezado y el pie de Project Gutenberg.

## Fuentes

- CME 295, Transformers & Large Language Models, de Afshine y Shervine Amidi: [programa](https://cme295.stanford.edu/syllabus/), [video de la clase 1](https://youtu.be/114i2Kz-LZA) y [sus láminas](https://cme295.stanford.edu/slides/fall26-cme295-lecture1.pdf).
- Los papers de cada tema están enlazados en el notebook donde se usan.
