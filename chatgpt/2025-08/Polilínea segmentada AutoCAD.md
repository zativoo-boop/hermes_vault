---
title: "Polilínea segmentada AutoCAD"
date: 2025-08-07T13:34:36.766480
model: auto
chatgpt_id: 6894e3ac-2d58-8332-ad5a-92e40055040b
starred: None
archived: False
tags: [chatgpt]
---

# Polilínea segmentada AutoCAD

**👤 Usuario** 13:34

Estoy haciendo un plano de extensión de incendio, específicamente de gabinetes. Estoy proyectando gabinetes de 25 metros, pero tengo que desplegar el gabinete en el fondo en el plano. Entonces estoy pensando hacer una polilínea de 25 metros, pero segmentada de a metro. El tema es que cuando yo mueva la polilínea dentro del mapa, no quiero que se me deforme ni pierda metros. ¿Es posible hacer esto en AutoCAD?

---

**🤖 ChatGPT** 13:34

Sí, es totalmente posible y recomendable hacerlo como tú planteas, y AutoCAD ofrece herramientas para que **una polilínea segmentada en tramos de 1 metro** se **mantenga rígida y no se deforme al moverla**.

Aquí tienes una forma eficiente y precisa de lograrlo:

---

### ✅ OPCIÓN RECOMENDADA: USAR UNA POLILÍNEA CON VÉRTICES FIJOS

1. **Dibuja la polilínea:**
   - Usa el comando `PLINE` (o `PL`) para trazar tu polilínea de 25 metros segmentada de a 1 metro.
   - Puedes hacerlo manualmente, o usar una ayuda como copiar múltiplemente una línea de 1 metro, luego unirlas con `PEDIT` y `Join`.

2. **Verifica longitud total:**
   - Usa `LIST` o selecciona la polilínea y revisa en las propiedades que la longitud total sea 25 metros.

3. **Agrupa o bloquea (opcional):**
   - Aunque la polilínea ya es una sola entidad, si tienes otros elementos como el símbolo del gabinete, puedes agrupar todo con el comando `GROUP` o convertirlo en un `BLOCK`.
   - Así aseguras que todo se mueva junto y no se deforme.

4. **Mover la polilínea:**
   - Usa `MOVE` normalmente. Al ser una polilínea, **no se va a deformar**, siempre que no la edites con `STRETCH` o similares.

---

### 🔒 ¿CÓMO EVITAR DEFORMACIONES?

Si te preocupa que por error al moverla la deformes:

- **Evita usar `STRETCH` sobre la polilínea**, salvo que realmente quieras modificar su forma.
- Usa `GRIPS` con cuidado: si seleccionas un vértice y lo arrastras, puedes cambiar la geometría. Si solo quieres mover todo el objeto, selecciona **fuera de los grips** o usa el comando `MOVE`.

---

### 🔁 ALTERNATIVA AUTOMÁTICA: LÍNEA CON DIVISIONES

Si solo necesitas mostrar visualmente segmentos de 1 metro:

1. Dibuja una línea de 25 metros.
2. Usa el comando `DIVIDE`, selecciona la línea, y elige dividirla en 25 segmentos.
   - Esto pondrá puntos (no visibles si no tienes `PDMODE` y `PDSIZE` adecuados).
3. Luego puedes usar `MEASURE` si prefieres marcar con bloques o símbolos cada metro.

---

### 📌 CONSEJO FINAL

- Si esta polilínea representa el **alcance de una manguera desde un gabinete**, recuerda indicar el punto de origen (el gabinete) y su cobertura circular o lineal según sea el diseño.
- Si necesitas que se vea en plano como una línea "desplegada", tu idea es correcta: **una polilínea rígida, segmentada, que puedes mover sin perder dimensiones**.

---

¿Quieres que te ayude a generar el comando paso a paso para AutoCAD, o prefieres una rutina LISP para automatizar el dibujo?

---
