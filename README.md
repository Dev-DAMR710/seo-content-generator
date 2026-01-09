# 🚀 Generador de Contenido SEO Automatizado (AIO)

Un flujo de trabajo "End-to-End" construido en **n8n** que orquesta **OpenAI (GPT-4)** y **Google Sheets** para redactar, optimizar y publicar artículos de blog directamente en **WordPress**.

![Diagrama del Flujo](diagrama-flujo.png)

## ⚡ Características Clave
* **Conciencia de Contexto:** Ingiere palabras clave, intención de búsqueda y tono de marca desde Google Sheets.
* **Roles de Agentes IA:** Utiliza prompts especializados para un "Agente Redactor" y un "Agente Experto en SEO".
* **SEO Técnico Automático:** Genera meta-títulos y descripciones compatibles con Yoast SEO siguiendo reglas estrictas de longitud.
* **Auto-Publicación:** Se conecta a la API REST de WordPress para crear borradores listos para revisión.

## 🛠 Stack Tecnológico
* **n8n** (Orquestación de Flujos)
* **OpenAI API** (Generación de Texto / Modelos LLM)
* **WordPress REST API** (Integración CMS)
* **Google Sheets** (Base de Datos de Gestión)

## 📂 Cómo usar este flujo
Puedes importar el archivo `workflow.json` directamente en tu instancia de n8n para replicar este sistema.
*Nota: El archivo ha sido sanitizado para proteger credenciales y datos de clientes.*
