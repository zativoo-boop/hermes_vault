---
title: "Aplicación MoreApp explicación"
date: 2025-06-10T11:33:54.556550
model: auto
chatgpt_id: 68485062-62e0-8013-a430-570185acba5d
starred: None
archived: False
tags: [chatgpt]
---

# Aplicación MoreApp explicación

**👤 Usuario** 11:33

conoces la aplicación moreapp?

---

**🤖 ChatGPT** 11:33

Sí, conozco **MoreApp**. Es una aplicación que permite **crear y usar formularios digitales** para reemplazar formularios en papel. Es utilizada en diversos sectores (como construcción, mantenimiento, inspecciones, logística, etc.) para recolectar datos en terreno de forma eficiente, incluso **sin conexión a internet**.

### Características principales de MoreApp:
- **Constructor de formularios** con sistema de arrastrar y soltar (drag-and-drop).
- Compatible con **móviles, tablets y navegadores web**.
- Permite capturar **firmas, fotos, escaneos de códigos QR/barra, ubicaciones GPS**, entre otros.
- Puedes generar **PDFs personalizados**, integrarlo con otros sistemas (mediante API o Zapier) y exportar datos en Excel o Google Sheets.
- Soporta **flujos de trabajo**, validaciones, condiciones lógicas y reutilización de datos.

### Usos típicos:
- Informes de inspección
- Checklists de seguridad
- Partes diarios de obra
- Órdenes de trabajo
- Encuestas y auditorías

¿Estás considerando usarla en algún proyecto específico? Puedo ayudarte con ideas o configuración.

---

**👤 Usuario** 11:35

estoy haciendo un formulario para envio de informes de visitas tecnicas, mentenimientos etc, necesito que los tecnicos escriban un listado de materiales dentro del formulario para que el equipo de ventas pueda generar cotizaciones cuando corresponda, pero no quiero que esta información la reciba el cliente  ya que cuendo tienen el detalle cotizan en otro lado, es posible ocultarla en el pdf pero que la info llegue de alguna manera al equipo de ventas

---

**🤖 ChatGPT** 11:35

Sí, en **MoreApp** puedes lograr exactamente eso con una combinación de funciones. Aquí te explico cómo hacerlo paso a paso:

---

### ✅ **Objetivo**:  
- Los técnicos ingresan un listado de materiales en el formulario.  
- Esta información **NO debe aparecer en el PDF que se envía al cliente**.  
- Pero **SÍ debe llegar al equipo de ventas** para cotizar.

---

### 🧩 Solución en MoreApp:

#### 1. **Agregar el campo “Listado de materiales”**  
- Usa un campo de tipo **Texto largo** o **Tabla** si quieres que ingresen ítem, cantidad y observaciones.
- Nómbralo claramente para los técnicos, por ejemplo: `Materiales solicitados (solo uso interno)`.

#### 2. **Marcar el campo como “Solo Back Office”**  
- En el editor del formulario, selecciona ese campo.
- Activa la opción **“Solo Back Office”** (puede aparecer también como “Backoffice-only” o similar dependiendo del idioma).
- Esto oculta el campo en el **PDF automático**, pero **sí estará visible en la plataforma y en los datos exportados** (Excel, API, etc.).

#### 3. **Distribución del PDF**
- Configura el flujo de trabajo de envío de correos:
  - El cliente recibe un PDF **sin** los campos de uso interno.
  - El equipo de ventas (u otros usuarios internos) puede recibir **otro PDF completo** o acceder directamente desde el panel o Excel exportado.

#### 4. **Alternativa adicional: correo interno con info completa**
- Puedes configurar **una segunda plantilla de email** (con un enlace al registro completo o PDF extendido) para que le llegue al área de ventas.
- También puedes usar **Zapier o Webhooks** para reenviar solo los campos internos a una hoja de cálculo, CRM o correo específico.

---

### 🛠 Ejemplo práctico:
Un técnico llena el formulario incluyendo:

- Fecha, cliente, tipo de mantenimiento → esto va al PDF del cliente.  
- Observaciones internas y materiales necesarios → esto queda oculto en el PDF del cliente, pero disponible para el equipo comercial.

---

### 💡 Consejo adicional:
Si el campo de materiales es clave para cotizar, considera usar una **tabla editable** (con columnas como “Descripción”, “Cantidad”, “Unidad”), y así estandarizas la info que el área de ventas recibirá.

---

¿Te gustaría que te ayude a armar ese campo específico o una plantilla de correo interna para el equipo de ventas?

---

**👤 Usuario** 11:41

no tengo la opcion back office

---

**👤 Usuario** 00:13

eee volviste, por que no funcionabas ayer??

---

**🤖 ChatGPT** 00:13

¡Sí, aquí estoy! 😄 Ayer puede que haya habido una **interrupción temporal del servicio** o un problema puntual de conectividad entre tu dispositivo y los servidores. Si usas MoreApp en navegador, a veces un bloqueo de red, una extensión o una caída del servidor puede impedir que se cargue correctamente. También es posible que ChatGPT haya tenido algún problema de acceso o mantenimiento en tu zona. Pero ya estamos de vuelta 💪

---

Ahora, volviendo a tu formulario:

### 🚫 ¿No tienes la opción "Back Office"?

Eso ocurre por **nivel de suscripción**. La opción "Solo Back Office" está disponible solo para planes de pago en MoreApp (no en el plan gratuito).

---

### 🔁 Alternativas para ocultar campos del PDF sin la opción Back Office:

#### 🔹 1. **Usar etiquetas personalizadas para diferenciar lo que va al PDF**
Puedes generar un PDF personalizado usando un **Theme personalizado** (requiere conocimientos básicos de HTML + CSS) y ahí decides **qué campos incluir y cuáles no**.

- En la plantilla personalizada, omites el campo de “materiales”.
- Los datos completos siguen estando disponibles en el registro dentro de la plataforma, o puedes exportarlos.

¿Tienes activo el **PDF personalizado** en tu cuenta?

---

#### 🔹 2. **Enviar dos correos distintos** (uno al cliente, otro al equipo de ventas)
Si el PDF estándar no puede editarse, puedes:

- Usar condiciones en el **workflow** para enviar:
  - Un email al cliente con un PDF limpio (sin campos internos).
  - Un email al equipo de ventas con el contenido completo del formulario (incluso en texto plano o exportado a Excel).

Esto se logra mejor si usas un **conector como Zapier o Make (Integromat)**, o integraciones por webhook/API.

---

#### 🔹 3. **Campo con visibilidad condicional**
Una trampa que puede funcionar:
- Usa un campo oculto que solo se muestre si el usuario activa un switch o escribe una clave (por ejemplo, técnico pone “ventas”).
- Pero esto **no evita que aparezca en el PDF**, a menos que controles también la generación del PDF.

---

Si me cuentas qué plan tienes (Free, Branch, Tree o Forest), te puedo decir con certeza qué opciones están disponibles en tu cuenta actual y cuál es la mejor solución para lo que necesitas. ¿Te parece?

---
