# 🤖 Análisis Inteligente de Publicidad de Temu y Asistente de Compra (con IA)

![Badge de la tecnología principal o estado]
[![Licencia](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE) 

## 🚀 Descripción del Proyecto

Este proyecto implementa un flujo de trabajo automatizado para gestionar y analizar la publicidad recibida por correo electrónico de la plataforma Temu. Utiliza un disparador de **Gmail** para monitorizar una etiqueta específica de correos de Temu y, posteriormente, emplea el modelo de lenguaje **Google Gemini** para realizar un análisis de contenido y tono.

El objetivo principal es:
* **Decodificar la Urgencia:** Analizar el lenguaje ("¡Se Requiere Acción Inmediata!") para identificar tácticas de *marketing* agresivas.
* **Generar Recomendaciones Cautelosas:** Proporcionar una recomendación inteligente y no impulsiva, promoviendo la investigación y comparación de precios antes de la compra.
* **Automatizar el Resumen:** Enviar un *email* de análisis al usuario con el resumen y la recomendación, manteniendo la bandeja de entrada principal limpia.

## ✨ Características Principales

* **Integración con Gmail:** Dispara el flujo de trabajo inmediatamente al recibir un nuevo correo con la etiqueta "Publicidad Temu".
* **Análisis Avanzado con IA:** Utiliza **Google Gemini Chat Model** para el análisis semántico y la síntesis del contenido del correo.
* **Recomendación de Compra:** Genera una conclusión accionable: *proceder con cautela, investigar y comparar activamente.*
* **Notificación Automática:** Envía el resultado del análisis a un correo electrónico designado (configurado en el nodo `Send Analysis Email`).

## 🛠️ Tecnologías Utilizadas (Asunción de Nodos n8n)

* **Flujo de Trabajo:** Plataforma de automatización (e.g., n8n).
* **Disparador de Correo:** `Gmail Trigger` (para monitorear correos etiquetados).
* **Modelo de Lenguaje:** `Google Gemini Chat Model` (para el análisis).
* **Envío de Correo:** Nodo de envío de email (e.g., `Send Analysis Email`).

## ⚙️ Configuración e Instalación

### Requisitos Previos

1.  Una instancia activa de la plataforma de automatización (como n8n).
2.  Credenciales de **Gmail OAuth2** configuradas.
3.  Una **API Key** válida para el modelo **Google Gemini**.
4.  Una etiqueta en Gmail llamada `Publicidad Temu` (o la que hayas configurado) donde se dirigen los correos publicitarios.

### Pasos de Instalación

1.  **Importar el Flujo de Trabajo:**
    * Descarga el archivo `Temu Advertising Email Analysis and Purchase Recommendation (3).json`.
    * Importa el archivo JSON en tu instancia de automatización.
2.  **Configurar Credenciales:**
    * Actualiza las credenciales del `Gmail Trigger - Publicidad Temu` con tus credenciales de Gmail.
    * Configura el nodo `Google Gemini Chat Model` con tu API Key.
3.  **Ajustar Variables:**
    * Modifica el nodo `Workflow Configuration` (o el nodo de envío de email) para establecer la dirección de correo electrónico del destinatario del análisis (`recipientEmail`).
4.  **Activar:**
    * Asegúrate de que el flujo de trabajo esté activo y monitoreando el *trigger*.

## 🤝 Contribuciones

¡Las contribuciones son bienvenidas! Si deseas mejorar el análisis, agregar nuevas plataformas o refinar las recomendaciones, no dudes en abrir un *Issue* o enviar un *Pull Request*.

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Consulta el archivo [LICENSE](LICENSE) para más detalles.

---