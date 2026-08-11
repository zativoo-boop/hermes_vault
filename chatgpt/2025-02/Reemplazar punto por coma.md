---
title: "Reemplazar punto por coma"
date: 2025-02-19T18:09:52.211099
model: auto
chatgpt_id: 67b6489f-2050-8013-8653-a4ac55496956
starred: None
archived: False
tags: [chatgpt]
---

# Reemplazar punto por coma

**👤 Usuario** 18:09

Tengo una planilla excel una de las columnas tiene valores en uf de ciertos productos, el problema es que los precios se extrageron de un erp el cual pone punto en vez de coma y el excel reconoce este numero como texto, puedo cambiar el punto por coma pero de manera masiva?

---

**🤖 ChatGPT** 18:10

Sí, puedes reemplazar los puntos por comas de manera masiva en Excel con las siguientes opciones:  

### **Método 1: Usar "Buscar y Reemplazar"**  
1. Selecciona la columna donde están los valores en UF.  
2. Presiona **Ctrl + H** para abrir la herramienta "Buscar y reemplazar".  
3. En **Buscar**, escribe un punto (`.`).  
4. En **Reemplazar con**, escribe una coma (`,`).  
5. Haz clic en **Reemplazar todo**.  

Luego, si los valores siguen siendo texto, puedes convertirlos a número:  
- Selecciona la columna,  
- Ve a la pestaña **Datos** → **Texto en columnas**,  
- Presiona **Finalizar**.  

---

### **Método 2: Usar una Fórmula**  
Si prefieres mantener los datos originales y generar una nueva columna con los valores corregidos:  
1. Supongamos que tus valores están en la columna **A**, desde la celda A2.  
2. En la columna B, escribe esta fórmula:  
   ```excel
   =VALOR(SUSTITUIR(A2, ".", ","))
   ```
3. Arrastra la fórmula hacia abajo para aplicarla a todas las filas.  
4. Luego, copia la columna con las fórmulas y usa **Pegado especial → Valores** para reemplazar los textos originales.  

Este método asegura que los números sean reconocidos correctamente por Excel.

---
