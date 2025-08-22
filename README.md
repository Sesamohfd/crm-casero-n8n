# crm-casero-n8n 📒 CRM Casero sin Código con n8n

Un CRM 100% gratuito, automatizado y sin programación, ideal para freelancers, emprendedores y equipos pequeños.

🚀 Funcionalidades:
- Recibe leads de formularios
- Guarda datos en Google Sheets
- Envía email de bienvenida
- Notifica en Telegram
- Asigna vendedor aleatorio
- Alerta de seguimiento a los 3 días

🔧 Tecnologías: n8n, Google Sheets, Telegram, SMTP

---

## 🚀 Cómo usarlo

### 1. Crea tu Google Sheets
Crea una hoja llamada `CRM - Clientes y Leads` con esta pestaña:

**Hoja: `Clientes`**

| nombre | email | producto_interés | fecha_registro | estado | vendedor | contacto_realizado |
|--------|-------|------------------|----------------|--------|----------|---------------------|

### 2. Importa los flujos en n8n
- Ve a tu instancia de n8n.
- Menú → "Importar desde archivo".
- Sube `crm-flujo-principal.json` y `crm-flujo-seguimiento.json`.

### 3. Configura credenciales
- **Google Sheets**: OAuth2
- **Telegram**: Crea un bot con @BotFather
- **Email**: Configura tu SMTP (Gmail, Outlook, etc.)

### 4. Conecta tu fuente de leads
Haz que tu formulario (Google Forms, web, etc.) envíe un POST a:
