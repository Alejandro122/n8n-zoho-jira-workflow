# 📄 Google Sheets → Zoho Billing → Gmail / Jira (n8n Workflow)

Este flujo de trabajo en **n8n** automatiza la creación de presupuestos en **Zoho Billing** a partir de nuevas filas en **Google Sheets**.
Si el cliente NO existe, envía un correo (Gmail). Si el cliente SÍ existe, crea el presupuesto (Zoho) y abre un issue en **Jira**.

---

## 📌 Descripción del flujo

1. **Google Sheets Trigger** – Detecta nuevas filas.
2. **Edit Fields** – Copia/prepara el campo `Cliente` desde la hoja.
3. **HTTP Request (GET)** – Busca el cliente en Zoho Billing (`/customers?search_text=`).
4. **Merge** – Combina la data del Set + la respuesta de Zoho.
5. **If** –
   - **TRUE (no existe)** → **Gmail**: envía aviso “Cliente no encontrado”.
   - **FALSE (sí existe)** → **Edit Fields1**: mapea datos → **HTTP POST**: crea estimate → **Jira**: crea issue.
   
```text
Google Sheets Trigger → Edit Fields → HTTP GET (Zoho)
                                └──────────────┐
                                               ▼
                                             Merge → If ──▶ [TRUE] Gmail
                                                      │
                                                      └─▶ [FALSE] Edit Fields1 → POST /estimates → Jira
```

---

## ⚙️ Configuración rápida

### Zoho Billing
- En los nodos HTTP (GET y POST), conecta tu **OAuth2**.
- Header **obligatorio**: `X-com-zoho-billing-organizationid: <TU_ORG_ID>`
- Base URL usada: `https://www.zohoapis.com` (ajústala si tu región usa otra).

### Google Sheets
- Conecta tu credencial y selecciona la hoja en el **Trigger** (evento `rowAdded`).
- El campo **`Cliente`** debe existir en la fila (se usa para buscar en Zoho).

### Gmail
- Conecta tu cuenta y ajusta `toList` (destinatarios).

### Jira
- Usa el nodo **Create an issue** con tu credencial.
- Cambia `projectKey` y `issueTypeName` según tu proyecto.

---

## 🧩 Archivos incluidos

- `n8n_workflow_like_screenshot.json` – Workflow listo para importar en n8n.
- `README.md` – Este archivo de documentación.

---

## 🚀 Importar en n8n

1. Abre n8n → **Import from File**.
2. Selecciona `n8n_workflow_like_screenshot.json`.
3. Conecta credenciales (Sheets, Zoho, Gmail, Jira).
4. Ajusta headers/IDs y guarda.
5. Activa el workflow.

---

## 🛠 Requisitos

- Cuentas activas: **Google**, **Zoho Billing**, **Gmail**, **Jira**.
- Credenciales OAuth/Token configuradas en n8n.
- Acceso a n8n (self-hosted o cloud).

---

## 📜 Licencia

MIT — úsalo y modifícalo libremente.
