---
title: "Causas de 0 y - en Excel"
date: 2025-03-11T16:28:14.422062
model: auto
chatgpt_id: 67d08ece-0214-8013-b6ea-e0f4b1225119
starred: None
archived: False
tags: [chatgpt]
---

# Causas de 0 y - en Excel

**👤 Usuario** 16:28

Porqe en excel aveces sale un 0 y otras un -

---

**🤖 ChatGPT** 16:28

En Excel, un **0** y un **-** pueden aparecer por diferentes razones, dependiendo del formato de celda y de los cálculos involucrados. Aquí hay algunas explicaciones posibles:  

1. **Formato Contable**: Si una celda está en formato "Contabilidad", los valores negativos pueden mostrarse como un simple guion (**-**) en lugar de un número con signo. Puedes revisar esto en:  
   👉 *Clic derecho en la celda > Formato de celda > Número > Contabilidad*  

2. **Redondeo y Errores de Precisión**:  
   - Algunas operaciones matemáticas pueden dar como resultado valores muy pequeños (por ejemplo, -0.00000001), y Excel los redondea a 0 o los muestra como **-** en ciertos formatos.  
   - Si cambias el número de decimales visibles, el número real puede seguir siendo negativo, pero se muestra como un guion.  

3. **Formato Personalizado**: Excel permite usar formatos personalizados para representar los valores de forma específica. Por ejemplo, si el formato de la celda es `"0;-;0"`, los números negativos se mostrarán como un **-** en lugar de un número real.  

Si quieres ver el valor real detrás del **-**, prueba cambiar el formato de la celda a "General" o "Número". ¿Te pasa con algún archivo en particular?

---
