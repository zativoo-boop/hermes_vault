---
title: "Dividir PDF para eReader"
date: 2025-08-25T21:00:55.907868
model: auto
chatgpt_id: 68ad0712-1330-832f-8450-7505ccf62287
starred: None
archived: False
tags: [chatgpt]
---

# Dividir PDF para eReader

**👤 Usuario** 21:01

descargué un libro de internet para mi hija pero salen 2 paginas por hoja, es un pdf, existe alguna manera de imprimirlo o separarlo para que cada pagina quede en 1 hoja y asi poder leerlo en un ereader?

---

**🤖 ChatGPT** 21:00

Sí, totalmente 👍. Lo que tienes es un **PDF con páginas escaneadas o diseñadas en formato "2 en 1"**, es decir, cada hoja del archivo contiene dos páginas reales. Para que tu hija lo pueda leer en un eReader necesitas **dividir esas hojas por la mitad** y generar un nuevo PDF con una página por hoja.  

Tienes varias opciones:

---

### 🔹 Opción rápida sin instalar nada
- Sube el PDF a **ILovePDF** (https://www.ilovepdf.com/es/dividir-pdf) o **Sejda** (https://www.sejda.com/split-pdf).  
- Algunas de estas herramientas tienen la función de **"Dividir por la mitad"** automáticamente para PDFs escaneados a doble página.  
- Exportas el nuevo archivo y ya tendrás un PDF con una página por hoja.

---

### 🔹 Opción en computador (software)
- **PDFsam Basic (gratis, open source):** Permite dividir PDFs por páginas o recortar.  
- **Adobe Acrobat (versión de pago):** Tiene la opción de "Organizar páginas" y "Dividir".  
- **Briss (gratis y liviano):** Sirve específicamente para **cortar PDFs escaneados por la mitad**. Perfecto para tu caso.

---

### 🔹 Opción en móvil (Android/iOS)
- Apps como **Xodo** o **Foxit PDF** tienen funciones de recorte, aunque no siempre separan automáticamente en dos.  

---

📌 Recomendación: usa **Briss** si quieres algo rápido en PC y sin depender de internet, o **ILovePDF** si prefieres hacerlo online en 2 clics.

---

¿Quieres que te arme un paso a paso con un programa en específico (ej. Briss o PDFsam), o prefieres un método online rápido?

---

**👤 Usuario** 21:10

tengo adobe de pago pero no encuentro la opción, en ilovepdf logré separar ambas mitades pero me generó 2 archivos, los pares e impares, si los uno en ilove pdf no los ordena

---

**🤖 ChatGPT** 21:10

Perfecto, buenísimo que ya lograste cortar las mitades 👌. El problema ahora es que tienes **dos PDFs (pares e impares)** y al unirlos no se mezclan en el orden correcto. Te explico cómo resolverlo en **Adobe Acrobat Pro (de pago)** sin tener que ir archivo por archivo:

---

## 🔹 Método 1: Con “Organizar páginas” en Adobe Acrobat
1. Abre uno de los archivos (ej: el de páginas impares).  
2. Ve al menú **Herramientas → Organizar páginas**.  
3. En la barra superior, selecciona **Insertar → Desde archivo**.  
4. Elige el otro PDF (pares).  
5. Cuando lo insertes, Acrobat te da opción de colocarlo después de cualquier página → selecciona “**Insertar intercalado**”.  

⚠️ Si tu Acrobat no muestra la opción directa de intercalar, puedes usar este truco:  
- Inserta todo el archivo de páginas pares al final.  
- Luego arrastra y suelta las páginas con el mouse para alternarlas (1,2,3,4…).  

---

## 🔹 Método 2: Crear un nuevo PDF intercalado
1. Abre **Herramientas → Combinar archivos**.  
2. Agrega los **dos PDFs** (pares e impares).  
3. En la vista previa, los verás en bloques. Haz clic en el **icono de ordenar**.  
4. Manualmente acomoda arrastrando: 1 (impar), 2 (par), 3 (impar), 4 (par)…  
5. Guarda y listo ✅.  

---

## 🔹 Truco rápido si quieres evitar arrastrar uno por uno
Existe una herramienta online llamada **PDF Mix Tool** (o PDFsam con opción “interleave”) que automáticamente **intercala dos PDFs** (pares e impares) y los convierte en uno bien ordenado. Es gratuita.

---

👉 Pregunta clave: ¿tu PDF original estaba escaneado como **doble página horizontal** (dos columnas) o como **páginas pares e impares separadas verticalmente**?  
Porque si era doble página horizontal, en **Adobe Acrobat** también puedes hacerlo de forma más directa con la opción **"Imprimir → Tamaño → Varias páginas por hoja → 2 páginas"**, pero recortando primero.

¿Quieres que te arme el **paso a paso exacto en Acrobat** para dividirlo y que quede automáticamente intercalado, sin necesidad de dos PDFs separados?

---

**👤 Usuario** 21:17

si estaba escaneado en doble pagina, intentaré hacer lo que indicas de imprimirlo en adobe, no encuentro la opcion que indicas

---

**🤖 ChatGPT** 21:17

Perfecto, si estaba **escaneado en doble página horizontal**, entonces no necesitas generar dos PDFs y unirlos, lo más práctico es **recortar a la mitad cada hoja** en Adobe Acrobat Pro. Te dejo el paso a paso para que quede clarísimo:  

---

## 🔹 Paso a paso en **Adobe Acrobat Pro** (de pago)

1. **Abre tu PDF** en Acrobat Pro.  
2. Ve al menú de arriba y selecciona:  
   **Herramientas → Editar PDF**.  
3. En la barra superior aparecerá la opción **“Recortar páginas”** (ícono de tijera / recuadro).  
4. Con el cursor, dibuja un rectángulo que abarque solo la mitad izquierda de la página (por ejemplo, la página impar).  
   - Haz doble clic dentro del recuadro para abrir las **Opciones de recorte**.  
   - Ajusta si quieres márgenes exactos.  
   - Aplica el recorte a **todas las páginas**.  
   - Guarda ese archivo como **Libro_Parte1.pdf**.  

5. Repite el proceso, pero esta vez recorta la **mitad derecha** (las páginas pares).  
   - Guarda como **Libro_Parte2.pdf**.  

Ahora tendrás dos PDFs, pero en vez de estar en bloque, podrás **intercalarlos automáticamente**.

---

## 🔹 Intercalar automáticamente
Como Acrobat no trae un “intercalar automático”, lo puedes resolver con una de estas 2 opciones:

- **PDFsam (gratis)** → Tiene la función **"Alternate Mix"**, que toma dos PDFs y los va intercalando (impar + par).  
- **PDF Mix Tool** (Linux/Windows) → Igual, función de intercalar.  
- **Online (Sejda o ilovepdf)** → Algunos tienen “mezclar alternando páginas”.

---

📌 Resumen:  
- En Acrobat **recortas en mitades** → obtienes pares e impares.  
- Con **PDFsam / Sejda / Mix Tool** → los intercalas automáticamente.  

---

👉 Pregunto: ¿quieres que te arme un **mini tutorial con imágenes y pasos exactos** para hacerlo con **PDFsam** (que es gratis y muy directo), o prefieres quedarte solo con Acrobat y ordenar manualmente arrastrando páginas?

---

**👤 Usuario** 22:52

me funcionó con pdfsam muchas gracias por la recomendación, lo pasé al ereader y se ve bien, consulta para la ereader que formato es mejor? mobi epub pdf?

---

**🤖 ChatGPT** 22:52

¡Excelente! 🙌 Me alegra que con **PDFsam** te quedara bien y ya lo tengas en el eReader.  

Respecto al formato, depende mucho del **modelo de eReader** y de cómo quieras leer:  

---

## 🔹 Diferencias entre formatos
- **PDF**  
  - Mantiene el diseño original (útil si es un libro con imágenes, tablas o diagramas).  
  - Malo para pantallas pequeñas: no se adapta al tamaño, tienes que hacer zoom o mover la página.  
  - Ideal en eReaders grandes (ej: 10").  

- **EPUB**  
  - Es el **estándar más universal** (aceptado en Kobo, PocketBook, etc., pero no en Kindle sin conversión).  
  - Texto **refluye**: se adapta al tamaño de pantalla, puedes cambiar tipografía, tamaño de letra, interlineado.  
  - Perfecto para novelas, cuentos, y cualquier texto largo.  

- **MOBI / AZW3**  
  - Formatos de **Amazon Kindle**.  
  - MOBI es más antiguo, ya casi no se usa; lo recomendable hoy es **AZW3 o EPUB (convertido para Kindle)**.  
  - Si tu eReader es Kindle, lo mejor es **AZW3** o enviar un **EPUB** (Amazon ya acepta EPUB desde 2022 y lo convierte).  

---

## 🔹 Recomendación práctica
1. Si el libro es **puro texto** → conviértelo a **EPUB** (o AZW3 si es Kindle).  
   - Se leerá mucho más cómodo.  
2. Si el libro tiene **diagramas, imágenes, tablas** y es importante conservar el diseño → déjalo en **PDF**.  

---

👉 Para convertir, lo mejor es usar **Calibre** (gratis, open source). Con él puedes pasar de PDF a EPUB/MOBI/AZW3 y ajustar márgenes, portada, metadatos, etc.  

---

¿Quieres que te arme un **paso a paso en Calibre** para convertir tus PDFs a EPUB/AZW3 y dejarlos optimizados para el eReader de tu hija?

---

**👤 Usuario** 22:54

mi tablet es una nabuk regal hd

---

**🤖 ChatGPT** 22:54

Perfecto, gracias por indicar el modelo exacto. Aquí va la información detallada según el manual oficial y otros recursos confiables:

---

###  Formatos compatibles con el **Nabuk Regal HD**

Según el manual del dispositivo, el **Nabuk Regal HD es compatible con una amplia variedad de formatos**, incluyendo:

- **EPUB**, **PDF**, **MOBI**, **DOC**, **TXT**  
- También soporta formatos menos comunes como **DJVU**, **HTML**, **FB2**, **CHM**, entre otros citeturn0search0turn0search1.  
- Además, puede reproducir **audiolibros**, lo cual es útil si tu hija prefiere esa modalidad citeturn0search0.

Un usuario en Reddit incluso destacó lo versátil que resulta esto:

> "la nabuk es genial, la cantidad de formatos que soporta es fabuloso" citeturn0search4.

---

###  Recomendaciones sobre formato según tipo de contenido

| Tipo de contenido            | Formato recomendado | Razones principales |
|-----------------------------|----------------------|---------------------|
| Solo texto (novelas, cuentos) | **EPUB**              | Se adapta a pantalla, cambia tamaño de letra, fluidez de lectura. |
| Texto con diseño complejo (tablas, diagramas) | **PDF** (opcionalmente recortado) | Conserva la maquetación original; buen soporte de zoom/reflujo en dispositivo. |
| Si prefieres diseño para Kindle (no aplicable aquí) | MOBI/AZW3         | Más útil para dispositivos Kindle, pero el Nabuk los acepta. |
| Solo texto y muy simple     | **TXT**               | Rápido de cargar, minimalista, funciona bien. |
| Otros formatos disponibles   | **FB2**, **HTML**, **DJVU**, **CHM**, **DOC** | Bien soportados, aunque menos comunes. |

---

###  Recomendación final para tu caso

- Si el libro contiene solo texto (por ejemplo, cuentos o novelas), **EPUB** es el mejor formato para una lectura flexible y cómoda.  
- Si quieres preservar la maquetación exacta (como dibujos, tablas, doble página escaneada), el **PDF** es una excelente opción, especialmente si ya lo adaptaste correctamente con PDFsam.  
- Si por alguna razón necesitas, también puedes usar **TXT** para mayor simplicidad, pero esos no tienen formato y no muestran imágenes.

---

¿Quieres que te muestre cómo convertir tu archivo actual (PDF) a EPUB (u otro formato) usando **Calibre**? Es muy útil para dejarlo listo y optimizado para el Nabuk Regal HD. Si te interesa, te preparo un tutorial paso a paso.

---
