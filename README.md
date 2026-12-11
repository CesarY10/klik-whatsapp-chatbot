# 🤖 KLIK WhatsApp AI Agent

[![n8n](https://img.shields.io/badge/Workflow-n8n-EA4B71?style=for-the-badge)](https://n8n.io/)
[![Gemini](https://img.shields.io/badge/LLM-Google%20Gemini-4285F4?style=for-the-badge)](https://ai.google.dev/)
[![WhatsApp](https://img.shields.io/badge/WhatsApp%20API-YCloud-25D366?style=for-the-badge)](https://www.ycloud.com/)
[![Google Sheets](https://img.shields.io/badge/Database-Google%20Sheets-34A853?style=for-the-badge)](https://workspace.google.com/products/sheets/)

Asistente virtual automatizado en WhatsApp para **KLIK (Cyber Coffee & Workshop)**, diseñado para atender consultas de catálogo, cotizar fotocopias e impresiones paso a paso y derivar a un asesor humano con control de estado (**Human-in-the-Loop**).

---

## ✨ Vista Previa

### Flujo en n8n
![Flujo en n8n](./n8n-workflow.png)

### Interacción en WhatsApp
![Demo en WhatsApp](./whatsapp-demo.png)

---

## 🧠 Arquitectura y Flujo de Datos

```mermaid
flowchart LR
    A[Cliente en WhatsApp] --> B[YCloud Webhook]
    B --> C[n8n: Get row Estado_Chats]
    C --> D{¿Estado ASESOR sin comando de retorno?}
    D -->|Sí| E[Silencio para atención humana]
    D -->|No| F[AI Agent + Gemini + Memoria]
    F <--> G[(Google Sheets: Catalogo_Meta)]
    F --> H[Interceptador JS]
    H --> I{¿Actualizar estado?}
    I -->|Sí| J[(Google Sheets: Estado_Chats)]
    I -->|No| K[YCloud HTTP Request]
    J --> K
    K --> A
```

| Componente | Función en el flujo |
| :--- | :--- |
| **Webhook (`YCloud`)** | Recibe mensajes de texto, respuestas de botones interactivos y eventos multimedia o sin texto. |
| **`Estado_Chats` (Google Sheets)** | Almacena `telefono`, `estado` (`BOT` / `ASESOR`) y `actualizado` para pausar o reactivar el bot. |
| **`AI Agent` + Gemini** | Interpreta intenciones, consulta `Catalogo_Meta` y arma la ficha estructurada de fotocopias. |
| **`Interceptador` (JavaScript)** | Limpia etiquetas de control, construye payloads de botones/texto para YCloud y protege ante entradas vacías. |
| **`HTTP Request` (YCloud)** | Envía el mensaje final de texto o botones interactivos al cliente. |

---

## 🔥 Problemas Reales Resueltos

* **Atención híbrida `BOT` / `ASESOR`:** el bot se pausa cuando el usuario solicita asesor o completa una ficha y vuelve a activarse al pulsar **Regresar al menú** o escribir palabras de retorno.
* **Menús y botones dinámicos:** traduce etiquetas internas (`[MOSTRAR_MENU]`, `[BOTONES_CATALOGO]`, `[BOTONES_FOTOCOPIAS]`, `[TRANSFERIR_ASESOR]`, `[REACTIVAR_BOT]`) en botones nativos de WhatsApp.
* **Cotizador guiado de fotocopias:** solicita tipo (Blanco y Negro / Color), tamaño (Carta / Oficio), cantidad, modalidad y entrega para generar una ficha resumen lista para caja.
* **Blindaje ante stickers y mensajes sin texto:** evita errores por entrada vacía devolviendo un saludo de bienvenida directo con los botones principales.

---

## 🚀 Cómo Importar y Configurar

1. Descarga [`KLIK - Chatbot.json`](./KLIK%20-%20Chatbot.json) desde este repositorio.
2. En **n8n**, crea un nuevo workflow, abre el menú `...` y elige **Import from File**.
3. Reemplaza los marcadores de ejemplo por tus valores reales:
   * `TU_YCLOUD_API_KEY` en el header `X-API-Key` del nodo `HTTP Request`.
   * `TU_NUMERO_WHATSAPP` en `fromPhone` dentro de `Code in JavaScript - Interceptador`.
   * `TU_GOOGLE_SHEET_ID` en los nodos de Google Sheets (`Estado_Chats` y `Catalogo_Meta`).
   * `tu-webhook-path-aqui` en el nodo `Webhook` y configúralo en YCloud.
4. Vincula tus credenciales de **Google Gemini**, **Google Sheets** y **YCloud**, y **Publica** el workflow.
