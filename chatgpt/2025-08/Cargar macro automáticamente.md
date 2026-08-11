---
title: "Cargar macro automáticamente"
date: 2025-08-03T22:38:21.010758
model: auto
chatgpt_id: 68901d1c-b20c-8013-95ed-7835e867a5e3
starred: None
archived: False
tags: [chatgpt]
---

# Cargar macro automáticamente

**👤 Usuario** 22:39

estoy usando una macreo de autocad que sirve para medir lineas multiples, pero debo carparga con appload cada vez que cargo un plano, hay alguna manera de que esta app se carge de manera automatica?

---

**🤖 ChatGPT** 22:39

Sí, en AutoCAD puedes hacer que una macro (o aplicación `.lsp`, `.vlx`, `.arx`, etc.) se cargue automáticamente cada vez que abres AutoCAD **o** cada vez que abres un dibujo. Aquí tienes varias opciones para lograrlo, dependiendo del tipo de archivo que estás cargando y cómo prefieres automatizarlo:

---

### ✅ Opción 1: Agregar el archivo LISP al **Startup Suite**
Si tu macro está en formato `.lsp`, esta es la opción más simple.

1. Escribe `APPLOAD` en la línea de comandos.
2. En el cuadro de diálogo, haz clic en el botón **"Contents..."** junto a **Startup Suite**.
3. Haz clic en **"Add"** y selecciona tu archivo `.lsp` o `.vlx`.
4. Presiona **Close**, luego **Close** de nuevo.

➡️ Esta macro se cargará automáticamente **cada vez que abras AutoCAD**.

---

### ✅ Opción 2: Usar `acaddoc.lsp` para cargar con cada dibujo
Si quieres que se cargue **cada vez que abres un dibujo**, puedes usar `acaddoc.lsp`:

1. Abre el Bloc de Notas (o un editor de texto).
2. Escribe esta línea (ajusta la ruta y el nombre del archivo según corresponda):

```lisp
(load "NombreDeTuMacro.lsp")
```

3. Guarda este archivo como `acaddoc.lsp` en una carpeta segura.
4. Asegúrate de que esta carpeta esté incluida en las rutas de búsqueda de AutoCAD:

   - Escribe `OPTIONS` → pestaña **Files** → **Support File Search Path**.
   - Agrega la carpeta donde guardaste `acaddoc.lsp`.

➡️ Este archivo se carga **cada vez que abres un dibujo** (no solo al abrir AutoCAD).

---

### ✅ Opción 3: Modificar el archivo `acad.lsp` (menos recomendable)
También puedes incluir el `load` en `acad.lsp`, pero este archivo se ejecuta **una sola vez al inicio de AutoCAD**, y si tienes varias instalaciones puede haber conflicto.

---

### ✅ Opción 4: Usar una macro CUI personalizada (avanzado)
Si quieres agregarlo como botón, menú o comando personalizado que siempre esté presente, puedes crear un **menú CUI** con esa macro. Dime si quieres esto y te explico cómo.

---

¿Sabes qué tipo de archivo es tu macro (`.lsp`, `.vlx`, `.arx`, etc.)? ¿Y quieres que se cargue al abrir AutoCAD o solo al abrir ciertos planos?

---
