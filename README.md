# Lady Lou fala português — Contenido en portugués europeo con IA para San Blas on Sailboats

**Proyecto final · IA: Generación de Prompts (Coderhouse)** · Autor: **Federico Arce**

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fedearcedev/ia-prompts-sanblas-pt/blob/main/ProyectoFinal_Prompts_SanBlas.ipynb)

> Toda la implementación (código, textos generados, prompts, imágenes y audio) está en el notebook [`ProyectoFinal_Prompts_SanBlas.ipynb`](ProyectoFinal_Prompts_SanBlas.ipynb).

---

## Resumen

San Blas on Sailboats es un operador turístico pequeño: un velero privado, *Lady Lou*, que navega el archipiélago de San Blas (Panamá). El negocio quiere llegar al mercado de **Portugal**, y para eso necesita publicar contenido constante en **portugués europeo (PT-PT)**: artículos de blog para aparecer en Google.pt, publicaciones de Instagram, respuestas de WhatsApp e imágenes que acompañen cada pieza. No tiene equipo de marketing ni redactor nativo.

Este proyecto es una prueba de concepto (POC) que resuelve ese cuello de botella con ingeniería de prompts. Un modelo **texto-texto** (Google Gemini, plan gratuito) redacta las piezas en PT-PT usando **solo** los datos de una ficha del negocio. Además, encadenando prompts, escribe los prompts para un modelo **texto-imagen** (NightCafe) que genera las ilustraciones de portada. El notebook compara un prompt básico contra uno optimizado con técnicas de Fast Prompting y mide la mejora con controles automáticos y una rúbrica. Como extra, convierte una respuesta de WhatsApp en audio (**texto-audio**).

---

## Introducción

### Nombre del proyecto

**"Lady Lou fala português"**: generador de contenido en portugués europeo para San Blas on Sailboats.

### Presentación del problema

- **El problema:** el sitio y las redes del negocio están en inglés, español y francés. Un viajero de Portugal que busca *"ilhas San Blas Panamá"* no encuentra el negocio, y si llega, no puede leerlo en su idioma.
- **Por qué es un problema:** para posicionarse en Google.pt hace falta publicar con frecuencia en portugués **europeo**. El portugués de Brasil suena extranjero en Portugal: dice "banheiro" en lugar de "casa de banho" o "café da manhã" en lugar de "pequeno-almoço".
- **Por qué es relevante resolverlo:** un negocio de una sola embarcación no puede pagar un redactor nativo de tiempo completo. Si la IA entrega un primer borrador correcto, la persona nativa solo lo revisa, y eso reduce mucho el tiempo y el costo.
- **El riesgo a controlar:** los modelos de lenguaje tienden a **inventar** precios, servicios o cantidades de huéspedes, y a mezclar variantes del portugués. En turismo, un dato inventado es una promesa que el negocio no puede cumplir.

### Desarrollo de la propuesta de solución

La solución es una **cadena de prompts** en la que cada uno tiene una tarea acotada y devuelve JSON:

| Etapa | Modelo | Prompt | Salida |
|---|---|---|---|
| 1 | Texto-texto | Artículo de blog SEO a partir de una palabra clave y la ficha del negocio | Título (≤ 60 caracteres), meta descripción (120 a 155), slug y cuerpo en Markdown |
| 2 | Texto-texto (encadenado) | Toma el **artículo generado** y produce la publicación de Instagram, 3 respuestas de WhatsApp y **el prompt de la imagen** | JSON |
| 3 | Texto-imagen | El prompt de la etapa 2, ejecutado en NightCafe con una guía de estilo fija | Ilustración de portada |
| 4 | Texto-texto (evaluador) | Rúbrica: variante del portugués, fidelidad a la ficha y tono de marca | Puntajes del 1 al 5 |
| Extra | Texto-audio | Respuesta de WhatsApp en voz con acento de Portugal (gTTS) | MP3 |

### Justificación de la viabilidad del proyecto

- **Técnica:** alcanza con Python, un notebook (Colab o Jupyter) y una API de lenguaje. Se usa **Gemini** porque tiene un plan gratuito; el código también funciona con **OpenAI** cambiando una variable (`PROVEEDOR`).
- **Costo:** con el plan gratuito de Gemini cuesta USD 0. El notebook registra los tokens de cada llamada para estimar el costo de un plan pago.
- **Límites de uso:** el flujo completo usa 14 llamadas, porque los evaluadores revisan varios textos en una sola llamada. Las respuestas se guardan en una **caché** (`cache/`), así que volver a ejecutar el notebook no gasta cuota y cualquiera puede reproducir los resultados **sin clave**.
- **Imágenes:** DALL·E dejó de ser gratuita. Por eso, como indica la consigna, los prompts de imagen se ejecutan a mano en **NightCafe** (créditos gratuitos diarios) y las imágenes se guardan en `imagenes/`.
- **Tiempo:** generar el contenido de una palabra clave lleva menos de un minuto; después queda la revisión humana.

---

## Objetivos

**General:** demostrar que un flujo de prompts bien diseñado produce contenido publicable en portugués europeo para un negocio turístico real, sin inventar datos.

**Específicos:**

1. Diseñar prompts texto-texto que respeten la variante PT-PT y usen solo los datos de la ficha del negocio.
2. Medir la mejora de un prompt optimizado frente a un prompt básico (zero-shot).
3. Encadenar prompts para que el modelo de texto escriba los prompts de imagen con una guía de estilo fija.
4. Generar ilustraciones con una herramienta texto-imagen gratuita y documentar cada prompt con su resultado.
5. Optimizar el uso de tokens y de llamadas para trabajar dentro del plan gratuito.

## Metodología

1. **Fuente única de verdad:** los datos del negocio están en [`datos/ficha_negocio.json`](datos/ficha_negocio.json), tomados de los textos que aprobó el dueño. Todos los prompts la reciben como contexto (*grounding*).
2. **Línea base:** un prompt básico, como lo escribiría alguien sin técnica, aplicado a 3 temas.
3. **Optimización:** un prompt con rol, contexto, ejemplos (few-shot), restricciones y formato JSON, aplicado a los mismos 3 temas.
4. **Evaluación:** cada texto pasa por controles automáticos en Python (largo, palabras típicas del portugués de Brasil, números que no están en la ficha, llamada a la acción) y por un evaluador con rúbrica (*LLM-as-a-judge*, con temperatura 0).
5. **Pipeline:** con el prompt optimizado se generan las piezas para 3 palabras clave del mercado portugués, encadenando prompts.
6. **Texto-imagen:** los prompts de imagen generados se ejecutan en NightCafe y se guardan junto con la imagen obtenida.
7. **Revisión humana:** el resultado es un borrador para que lo revise una persona nativa de Portugal; no se publica de forma automática.

## Herramientas y tecnologías

### Técnicas de Fast Prompting

| Técnica | Dónde se usa | Por qué |
|---|---|---|
| **Role prompting** | Instrucción de sistema: "redactor de contenidos de San Blas on Sailboats" | Fija el tono, la variante del idioma y los límites en una sola instrucción reutilizable |
| **Contexto / grounding** | La ficha del negocio en cada prompt | Reduce las alucinaciones: el modelo usa datos reales en lugar de inventarlos |
| **Few-shot** | 2 publicaciones de ejemplo escritas en PT-PT | Muestra la variante europea y el estilo de marca mejor que cualquier descripción |
| **Delimitadores** | `###` y etiquetas `<ejemplo>`, `<texto>` | Evitan que el modelo confunda los ejemplos con la tarea |
| **Restricciones explícitas** | Cantidad de palabras, CTA, hashtags, largo del título y de la meta descripción | Vuelven verificable la salida con código |
| **Salida estructurada (JSON)** | Todas las etapas | Permite encadenar prompts y evaluar automáticamente |
| **Prompt chaining** | Artículo → piezas derivadas → prompt de imagen | Cada prompt es corto y enfocado, y la imagen queda coherente con el texto |
| **Plantilla de prompt de imagen** | Guía de estilo fija y prompt negativo | Todas las imágenes comparten estilo y se evita el fotorrealismo engañoso |
| **Control de parámetros** | `temperature` 0.7 para redactar y 0 para evaluar | Creatividad donde suma, consistencia donde se mide |
| **Iteración con caché** | Caché de respuestas por hash del prompt | Permite iterar los prompts sin gastar cuota repetida |

### Tecnologías

- **Python 3** y **Jupyter / Google Colab**
- **Google Gemini API** (SDK `google-genai`), con OpenAI como alternativa
- **NightCafe Creator** para texto-imagen (sin API, como indica la consigna)
- **gTTS** para texto-audio
- **pandas** para las tablas de evaluación

---

## Implementación

### Estructura del repositorio

```
ProyectoFinal_Prompts_SanBlas.ipynb   ← implementación completa
datos/ficha_negocio.json              ← datos reales del negocio (fuente única de verdad)
prompts/prompts_imagenes.md           ← prompts de imagen generados y usados en NightCafe
imagenes/                             ← imágenes obtenidas (imagen_1.png, imagen_2.png, imagen_3.png)
salidas/pieza_N.md                    ← artículo, Instagram, WhatsApp y prompt de imagen de cada palabra clave
salidas/resultados.md                 ← tablas de evaluación y uso de tokens
audio/resposta_whatsapp_pt.mp3        ← extra texto-audio
cache/                                ← respuestas guardadas para reproducir sin clave
```

### Cómo ejecutarlo

1. Abrir el notebook en Colab con el botón de arriba.
2. Crear una clave gratuita en [Google AI Studio](https://aistudio.google.com/apikey) y guardarla en *Secrets* de Colab como `GEMINI_API_KEY`.
3. Ejecutar todas las celdas (*Entorno de ejecución → Ejecutar todas*).
4. Copiar cada prompt de la sección 6 en [NightCafe](https://creator.nightcafe.studio/), en formato 16:9 y con el prompt negativo, y guardar las imágenes en `imagenes/`.

Sin clave, el notebook usa las respuestas de `cache/` y muestra los mismos resultados.

### Prompt optimizado (texto-texto)

```
[SISTEMA] Eres el redactor de contenidos de San Blas on Sailboats (...). Escribes SIEMPRE en portugués
europeo (PT-PT), nunca en portugués de Brasil. Usas solo los datos de la FICHA DEL NEGOCIO (...).

### FICHA DEL NEGOCIO
{ficha_negocio.json}

### EJEMPLOS DE ESTILO (portugués europeo)
<ejemplo tema="atardecer a bordo"> ... </ejemplo>
<ejemplo tema="camarote privado"> ... </ejemplo>

### TAREA
Escribe una publicación de Instagram nueva sobre: {tema}.

### REQUISITOS
- Entre 60 y 110 palabras, en portugués europeo.
- Usa al menos un dato concreto de la ficha y ningún número que no esté en ella.
- Termina invitando a escribir por WhatsApp.

### FORMATO DE SALIDA
{"texto": "...", "hashtags": ["#..."], "dato_de_la_ficha": "..."}
```

### Prompts de imagen (texto-imagen)

Los escribe el modelo de texto a partir de cada artículo (prompt chaining). Todos terminan con la misma guía de estilo:

```
editorial watercolor illustration, hand-drawn texture, soft natural palette of turquoise, sand and coral,
calm Caribbean atmosphere, wide 16:9 composition, generous negative space for a blog title
```

Prompt negativo: `photorealistic, photo, text, letters, logo, watermark, identifiable faces, crowds, cruise ship, distorted boat`

**Decisión de diseño:** se piden **ilustraciones**, no fotos. Una foto generada de "un velero en San Blas" podría hacerle creer al cliente que es el barco real. Una ilustración es claramente decorativa y no promete nada que el negocio no ofrezca.

Los prompts exactos usados y las imágenes obtenidas están en [`prompts/prompts_imagenes.md`](prompts/prompts_imagenes.md) y en la sección 6 del notebook.

| Imagen 1 | Imagen 2 | Imagen 3 |
|---|---|---|
| ![Imagen 1](imagenes/imagen_1.png) | ![Imagen 2](imagenes/imagen_2.png) | ![Imagen 3](imagenes/imagen_3.png) |

---

## Resultados

El notebook mide dos cosas (sección 8), y las tablas completas de la ejecución quedan en [`salidas/resultados.md`](salidas/resultados.md):

1. **Prompt básico vs. optimizado**, sobre 3 temas: largo, marcas de portugués de Brasil, números inventados, llamada a la acción y puntajes de la rúbrica (variante del portugués, fidelidad a la ficha y tono de marca).
2. **Calidad del pipeline**, para 3 palabras clave: si cada artículo y cada publicación de Instagram cumplen los límites de largo, el título de hasta 60 caracteres, la meta descripción de 120 a 155 caracteres, la palabra clave al inicio, ningún número fuera de la ficha y los puntajes de la rúbrica.

**¿Se llega a la solución esperada?** Sí, si el prompt optimizado elimina los números inventados y las marcas de portugués de Brasil que aparecen con el prompt básico, y si las piezas del pipeline cumplen los límites SEO. En ese caso el resultado es un borrador listo para que una persona nativa lo revise, junto con su ilustración y su audio, con un costo de USD 0 en el plan gratuito.

---

## Conclusiones

- **El contexto y los ejemplos pesan más que la redacción del pedido.** La diferencia entre el prompt básico y el optimizado no está en "pedir mejor": está en darle al modelo la ficha del negocio para que no invente, y ejemplos en portugués europeo para que no derive al de Brasil.
- **El formato JSON vuelve medible el trabajo.** Con salidas estructuradas, cada pieza se puede verificar con código y encadenar con el prompt siguiente sin intervención manual.
- **El prompt chaining da coherencia entre texto e imagen.** Como el prompt de imagen se escribe a partir del artículo, la ilustración acompaña lo que el texto cuenta, y la guía de estilo mantiene una identidad visual común.
- **Optimizar prompts también es optimizar recursos.** Evaluar varios textos en una sola llamada, usar temperatura 0 para evaluar y guardar las respuestas en caché permite trabajar dentro del plan gratuito y reproducir los resultados sin clave.
- **La IA produce el borrador, y la persona nativa decide.** Los controles detectan los errores más frecuentes, pero la publicación final sigue necesitando la revisión de un nativo de Portugal y la aprobación del dueño.

Se cumplieron los objetivos: hay prompts texto-texto con salida verificable, una comparación medida contra una línea base, prompts de imagen generados por encadenamiento con sus imágenes, un extra de texto-audio y un flujo que funciona dentro del plan gratuito.

**Próximos pasos:** una interfaz simple (por ejemplo, con Gradio) para que el dueño genere piezas sin abrir el notebook, un diccionario PT-PT/PT-BR más completo para los controles y la medición del impacto real en Google Search Console una vez publicado el contenido.

---

## Referencias

- Google AI for Developers. *Gemini API documentation*. https://ai.google.dev/gemini-api/docs
- OpenAI. *Prompt engineering guide*. https://platform.openai.com/docs/guides/prompt-engineering
- NightCafe Creator. https://creator.nightcafe.studio/
- gTTS: Google Text-to-Speech para Python. https://gtts.readthedocs.io/
- Brown, T. et al. (2020). *Language Models are Few-Shot Learners*. https://arxiv.org/abs/2005.14165
- Zheng, L. et al. (2023). *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena*. https://arxiv.org/abs/2306.05685
