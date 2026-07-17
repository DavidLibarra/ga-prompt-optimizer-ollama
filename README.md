# Optimización de Prompts con Algoritmo Genético (LLM local + Ollama)

Proyecto que usa un **algoritmo genético** para encontrar la mejor combinación de "roles"/instrucciones de sistema (prompts) para un asistente universitario que responde preguntas sobre **formas de pago**, evaluando las respuestas de un LLM local servido con **Ollama**.

## Idea general

1. Se extrae el texto de un PDF institucional (`FORMAS_DE_PAGO.pdf`) como contexto.
2. Un LLM local (vía Ollama) genera dinámicamente:
   - 10 posibles "roles" de prompt (ej. *"Eres un asistente formal"*, *"Eres un tutor conciso"*, etc.).
   - 5 casos de prueba (preguntas frecuentes + respuesta esperada) basados en el contenido del PDF.
3. Cada "individuo" del algoritmo genético es una combinación de 5 roles (una secuencia de instrucciones combinadas en un solo prompt).
4. El **fitness** de cada individuo se calcula generando una respuesta con Ollama para cada pregunta de prueba, y midiendo la **similitud semántica** (embeddings de `sentence-transformers`, similitud coseno) entre la respuesta generada y la respuesta esperada.
5. El algoritmo genético (selección, cruce de un punto, mutación con matriz de compatibilidad entre prompts, elitismo) evoluciona la población para maximizar esa similitud, pregunta por pregunta.
6. Todo el proceso se registra en un log (consola + archivo `.txt`) para su análisis posterior.

## ⚠️ Privacidad / datos institucionales

Este proyecto fue diseñado para usarse con un documento real de tu institución (`FORMAS_DE_PAGO.pdf`). **Ese PDF no está incluido en este repositorio** porque puede contener información institucional sensible (cuentas, montos, horarios, políticas internas, etc.).

- Si vas a correr el proyecto tú mismo, coloca tu propio PDF en la raíz del proyecto con el nombre `FORMAS_DE_PAGO.pdf` (o cambia la ruta en el script).
- Los archivos de log (`resultados_genetico_*.txt`) generados al correr el script **tampoco se suben** al repositorio (ver `.gitignore`), ya que pueden contener preguntas y respuestas derivadas directamente del contenido de ese PDF.
- Si compartes este proyecto públicamente, revisa que ningún log ni PDF institucional haya quedado incluido antes de hacer `git push`.

## Requisitos

- Python 3.9+
- [Ollama](https://ollama.com/) instalado y corriendo localmente (`ollama serve`), con el modelo `gpt-oss:20b` descargado (`ollama pull gpt-oss:20b`) — o cambia `OLLAMA_MODEL` en el script por el modelo que tengas disponible.

```bash
pip install -r requirements.txt
```

## Uso

1. Asegúrate de que Ollama esté corriendo:
   ```bash
   ollama serve
   ```
2. Coloca tu PDF de formas de pago como `FORMAS_DE_PAGO.pdf` en la raíz del proyecto.
3. Ejecuta el script:
   ```bash
   python ga_prompt_optimizer.py
   ```

El script:
- Verifica la conexión con Ollama y que el modelo esté disponible.
- Extrae el texto del PDF.
- Genera dinámicamente roles de prompt y casos de prueba con el LLM.
- Corre el algoritmo genético (10 individuos, 10 generaciones) para cada pregunta de prueba, de forma secuencial.
- Imprime y guarda en un archivo `.txt` un resumen con la mejor combinación de prompts encontrada por pregunta, junto con la evolución del fitness por generación.

## Parámetros configurables

- `OLLAMA_MODEL` — modelo de Ollama a usar.
- `NUM_GENES` — número de instrucciones combinadas por individuo (por defecto 5).
- Tamaño de población y número de generaciones (por defecto 10 y 10, en el bucle principal).
- `prob_cruce` y `prob_mutacion` en `cruzar_individuos` / `mutar_individuo`.

## Tecnologías

- Python
- [Ollama](https://ollama.com/) (LLM local)
- `sentence-transformers` (embeddings, modelo `all-MiniLM-L6-v2`)
- `PyPDF2` (extracción de texto de PDF)
- NumPy

## Licencia

MIT (puedes reemplazar esta sección si prefieres otra licencia).
