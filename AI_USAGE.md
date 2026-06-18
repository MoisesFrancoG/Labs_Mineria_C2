# AI_USAGE

Use IA como apoyo durante los Laboratorios 1 y 2. No fue un reemplazo completo del trabajo: la use para revisar instrucciones, ordenar ideas, validar que no faltaran celdas importantes y mejorar la redaccion para que fuera mas clara y defendible.

## Herramienta usada

ChatGPT / Codex.

## Lab 1 - Preprocesamiento

La IA me apoyo a identificar las celdas pendientes del notebook, revisar el flujo general del pipeline y organizar el codigo de normalizacion, stopwords, stemming, lematizacion y `preprocesar`.

Tambien me ayudo a redactar de forma mas natural las justificaciones sobre:

- Por que quitar acentos por defecto en un buscador.
- Por que conservar negaciones como `no`, `sin`, `nunca` y `tampoco`.
- Por que elegir lematizacion en lugar de stemming para este corpus.

Yo revise que esas decisiones tuvieran sentido con el corpus de noticias de Chiapas y ajuste las respuestas para poder explicarlas con mis propias palabras.

## Lab 2 - Motor de busqueda

La IA me apoyo a estructurar las funciones principales del buscador: `tf`, `idf`, `tfidf`, `vectorizar_consulta`, `coseno` y `buscar`, cuidando que se implementaran desde cero y no con una libreria tipo `TfidfVectorizer`.

Tambien me ayudo a pensar consultas donde el buscador falla y a explicar la causa de esas fallas, principalmente por sinonimia, vocabulario que no aparece en el corpus y falta de contexto.

Yo revise que el Lab 2 reutilizara el mismo pipeline de `preprocesar` del Lab 1 y que las explicaciones fueran entendibles para defenderlas oralmente.
