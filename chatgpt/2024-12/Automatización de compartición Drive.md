---
title: "Automatización de compartición Drive"
date: 2024-12-17T11:22:00.193558
model: auto
chatgpt_id: 67618908-0cc8-8013-af37-a6cb63d4c83d
starred: None
archived: False
tags: [chatgpt]
---

# Automatización de compartición Drive

**👤 Usuario** 11:22

trabajo en ventas, cuanto adjudico un proyeto o servicio, debe hacer entrega de esta al gerernte comercial para que este creen el proyecto en nuestro erp, la entrega consiste en una carpeta de google drive, el tema es que ademas de enviar el link por correo debo compartir esta carpeta (el acceso directo) a una carpeta de drive compatida, hay manera de hacer este proceso automatico solo con el envio del correo?

---

**🤖 ChatGPT** 11:22

Sí, puedes automatizar este proceso usando **Google Apps Script** y las capacidades de Google Workspace, para que al enviar el correo con el enlace de la carpeta en Google Drive, esta carpeta también se comparta automáticamente en la carpeta compartida deseada. Aquí te dejo una posible solución:

---

### **Pasos para automatizar el proceso**

1. **Configurar la carpeta principal compartida**  
   Debes tener una carpeta principal en Google Drive (donde todas las carpetas adjudicadas se compartirán automáticamente).

2. **Crear un script con Google Apps Script**  
   Google Apps Script te permite automatizar procesos dentro de Google Workspace (Drive, Gmail, etc.).

3. **Automatizar el proceso**:  
   El script se activará cuando envíes un correo, buscará la carpeta y la moverá a la carpeta principal.

---

### **Código del script**
Sigue estos pasos para crear el script:

1. Abre **Google Drive**.
2. Ve a **Extensiones > Apps Script**.
3. Borra el código existente y pega este código:

```javascript
function onGmailSend(e) {
  // ID de la carpeta principal compartida
  var sharedFolderId = "ID_DE_LA_CARPETA_COMPARTIDA";
  var drive = DriveApp;

  // Obtener el enlace del correo y buscar la carpeta
  var body = e.plainBody;
  var linkRegex = /https:\/\/drive\.google\.com\/drive\/folders\/([a-zA-Z0-9_-]+)/;
  var match = body.match(linkRegex);

  if (match && match[1]) {
    var folderId = match[1];
    var folder = drive.getFolderById(folderId);
    var sharedFolder = drive.getFolderById(sharedFolderId);

    // Mover la carpeta a la carpeta compartida
    sharedFolder.addFolder(folder);
    folder.getParents().next().removeFolder(folder);
  }
}
```

---

### **Configuración del activador**
Para que el script se ejecute automáticamente cuando envíes un correo:

1. En Google Apps Script, ve a la pestaña **Desencadenadores (Triggers)**.
2. Crea un nuevo activador:  
   - **Función**: `onGmailSend`  
   - **Evento**: "Al enviar un correo" (**Gmail API** debe estar activada).  
3. Guarda y autoriza los permisos.

---

### **Cómo funciona**
1. Cuando envíes un correo, el script revisará el cuerpo del correo.
2. Buscará un enlace de carpeta de Google Drive (basado en la estructura de URL).
3. Si encuentra la carpeta, automáticamente la moverá a la carpeta compartida.

---

### **Requisitos**
- Activar la **Gmail API** y **Google Drive API** en Google Cloud Console.
- Tener permisos adecuados para mover carpetas en Google Drive.

---

Si necesitas ayuda con detalles más específicos de configuración o activación de APIs, házmelo saber.

---
