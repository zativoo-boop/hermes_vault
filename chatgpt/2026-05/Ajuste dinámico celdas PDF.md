---
title: "Ajuste dinámico celdas PDF"
date: 2026-05-22T12:21:00.570858
model: auto
chatgpt_id: 6a108269-a894-83e9-8b69-effa198dd511
starred: None
archived: False
tags: [chatgpt]
---

# Ajuste dinámico celdas PDF

**👤 Usuario** 12:23

mira, mi agente me ayuda con la generación de cotizaciones en pdf, pero tengo problemas con los nombres largos, como le pido que ensanche la celda hacia abajo para poner el texto que sobresalga, asi como lo hace el excel

---

**🤖 ChatGPT** 12:21

Puedes pedírselo de forma mucho más específica usando términos tipo **“auto height”, “word wrap” o “multiline cell”**.  
Lo que necesitas es básicamente:

- que el texto haga salto de línea automáticamente
- que la fila aumente su altura dinámicamente
- que NO reduzca el tamaño de fuente
- que NO corte el texto

Algo así funciona muy bien para agentes que generan PDFs:

> Si el contenido de una celda excede el ancho disponible:
> - habilitar ajuste automático de texto (word wrap)
> - dividir el texto en múltiples líneas
> - aumentar dinámicamente la altura de la fila/celda
> - mantener el ancho de la columna fijo
> - no truncar texto
> - no reducir el tamaño de fuente
> - comportarse similar a Excel cuando una celda tiene “ajustar texto”

O más técnico:

> Implementa auto-wrap en celdas de tablas PDF.  
> La altura de cada fila debe calcularse según la cantidad de líneas resultantes del texto.  
> El texto debe permanecer dentro del ancho definido de la columna.

Y si usa librerías tipo:
- ReportLab
- pdfmake
- jsPDF
- pdf-lib
- Puppeteer HTML→PDF

puedes incluso decirle:

> Usa cálculo dinámico de altura basado en line-height y cantidad de líneas renderizadas.

En tu caso concreto, el texto:

> HIK NVR 32Ch/16ch POE 4K Cap.4HDD AcuSense DS-7632NXI-K2 C/U

debería quedar así automáticamente:

```text
HIK NVR 32Ch/16ch POE 4K
Cap.4HDD AcuSense
DS-7632NXI-K2 C/U
```

aumentando la altura de la fila, igual que Excel.

---
