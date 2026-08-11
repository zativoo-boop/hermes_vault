---
title: "Comparar RUTs en Excel"
date: 2025-05-15T16:32:43.731469
model: auto
chatgpt_id: 68264f6a-b9ec-8013-9bf1-a05c439998a2
starred: None
archived: False
tags: [chatgpt]
---

# Comparar RUTs en Excel

**👤 Usuario** 16:32

Tengo dos listas en Excel con datos de trabajadores en diferentes hojas. Necesito comparar si son los mismos ruts, o hay alguno diferente, o si hay alguno extra. ¿Hay alguna fórmula que me permita hacer esto?

---

**🤖 ChatGPT** 16:32

Sí, puedes comparar listas de RUTs en Excel utilizando funciones como `BUSCARV`, `XLOOKUP` o `CONTAR.SI`. Aquí tienes varias formas de hacerlo, dependiendo de tu versión de Excel:

---

### **Opción 1: Usar `CONTAR.SI` (compatible con todas las versiones)**

Supón que:
- En **Hoja1** tienes los RUTs en la columna A (desde A2).
- En **Hoja2** tienes los RUTs en la columna A (desde A2 también).

En **Hoja1**, en la celda B2, escribe:

```excel
=SI(CONTAR.SI(Hoja2!A:A, A2)>0, "Existe", "No existe")
```

Esto te dirá si el RUT de Hoja1 está en Hoja2.

Haz lo mismo en Hoja2 para ver cuáles están en Hoja1:

```excel
=SI(CONTAR.SI(Hoja1!A:A, A2)>0, "Existe", "No existe")
```

---

### **Opción 2: Usar `XLOOKUP` (Excel 365 o 2021+)**

En **Hoja1**, celda B2:

```excel
=XLOOKUP(A2, Hoja2!A:A, Hoja2!A:A, "No existe")
```

Esto devuelve el mismo RUT si lo encuentra, o “No existe” si no.

---

### **Opción 3: Formato condicional para resaltar diferencias**

Selecciona los RUTs en **Hoja1!A2:A100**, luego ve a:
> **Inicio > Formato condicional > Nueva regla > Usar una fórmula**

Usa esta fórmula:

```excel
=ESERROR(COINCIDIR(A2, Hoja2!A:A, 0))
```

Esto resaltará los RUTs que no están en la otra hoja.

---

¿Quieres que te ayude a preparar un archivo de ejemplo?

---
