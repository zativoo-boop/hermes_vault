---
title: "Escala en plano cad"
date: 2025-08-25T09:28:22.421767
model: auto
chatgpt_id: 68ac64b9-c97c-8331-8d80-83aeb74880d8
starred: None
archived: False
tags: [chatgpt]
---

# Escala en plano cad

**👤 Usuario** 09:28

si en un plano cad en la pestaña modelo tengo un portón qwue mide 10 unidades, pero en el layout mide 46,62 que escala tengo? 

---

**🤖 ChatGPT** 09:28

La relación es directa: **escala = medida en layout / medida en modelo**.

Tienes: 46,62 (layout) / 10 (modelo) = **4,662**  
→ Eso es una **escala 4,662:1** (estás ampliando el modelo en el viewport).

Si lo quieres expresado como escala “1:n” (reducción típica en planos), es el inverso:  
1 / 4,662 ≈ **1:0,2146** (no estándar).  
Si tus 10 “unidades” fueran 10 m y en el layout mediste en mm, eso equivale aprox. a **1:214,6** (muy cerca de **1:200**).

Tip en AutoCAD:
- Para mantener esa ampliación: `4.662xp`.
- Para un estándar cercano (p.ej. **1:200**): `1/200xp` (o ajusta según tus unidades).

---

**👤 Usuario** 09:31

en el layoud estoy usando un cajetin A0 y el modelo ya lo ajusté y me gusta como se ve, pero quiero dejar la escala indicada en el plano

---

**🤖 ChatGPT** 09:31

Perfecto 👍  
En AutoCAD cuando ya tienes el viewport ajustado “a ojo” y te gusta cómo se ve en tu cajetín, lo que corresponde es identificar **qué escala real se generó** para luego indicarla en el plano.  

👉 Paso a paso:  

1. **Mide en modelo (espacio modelo)**: ya viste que el portón mide **10 unidades**.  
2. **Mide en paper space (layout dentro del viewport)**: el mismo portón te dio **46,62**.  
3. **Calcula la escala**:  
   \[
   \text{Escala} = \frac{46,62}{10} = 4,662
   \]  

Ahora, depende de tus **unidades de dibujo**:  
- Si en modelo **1 unidad = 1 metro** y en layout mides en milímetros, entonces **46,62 mm en papel representan 10 m reales**.  
   \[
   \frac{10\,m}{46,62\,mm} \approx 1:214,6
   \]  
   → En el plano deberías anotar la escala como **1:215 aprox.** (o redondear a la más estándar, **1:200**).  

- Si en modelo **1 unidad = 1 mm**, la escala sería distinta (4,66:1, que no es típica).  

⚡ Recomendación práctica:  
- En el **viewport** selecciona el borde, ve a propiedades y revisa la propiedad **Escala estándar**. Si no coincide con ninguna estándar, puedes:  
   - Ajustarla a la más cercana (ej. 1:200).  
   - O dejarla tal cual y en la rotulación poner: **Escala 1:215 (aprox.)**.  

¿Quieres que te arme la rotulación como quedaría (ejemplo de texto para poner en tu cajetín en A0)?

---

**👤 Usuario** 09:32

estás mal, puse 1:200 en la escala del viewport y el plano creció

---

**🤖 ChatGPT** 09:32

Ya, entiendo lo que te pasó 👌  
Eso pasa porque lo que calculamos antes **no era la escala de AutoCAD**, sino solo una relación entre las medidas que tomaste.  
Vamos a ordenarlo bien:  

---

### Cómo funciona en AutoCAD
- En **Modelo** siempre trabajas a escala 1:1 (tu portón mide 10 unidades reales).  
- En **Layout** el viewport “reduce” el modelo según una escala de impresión, para que quepa dentro del cajetín A0.  
- Las **escalas de viewport** en AutoCAD se dan en relación **papel : modelo**. Ejemplo:  
  - 1:100 significa que **1 unidad en papel = 100 unidades en modelo**.  
  - Para aplicarlo se usa `1/100xp` en el viewport.  

---

### Lo que pasó en tu caso
Dijiste:  
- Modelo → portón = **10 unidades**.  
- Layout → portón = **46,62** (medido en papel space).  

Eso significa que el viewport está mostrando el modelo con una escala de:  

\[
10 \, \text{modelo} = 46,62 \, \text{papel}
\]  

\[
\frac{\text{papel}}{\text{modelo}} = \frac{46,62}{10} = 4,662
\]  

O sea, **1 unidad de modelo se está viendo como 4,662 unidades de papel**.  
Esa no corresponde a ninguna escala estándar como 1:100 o 1:200, por eso cuando cambiaste a 1:200 AutoCAD reajustó el viewport y se “corrió” el tamaño.  

---

### Qué hacer ahora
Tienes 2 opciones:  

1. **Si te gusta como se ve y no quieres mover nada:**  
   - Calcula la escala real para rotular:  
     \[
     \text{Escala} = 1 : \frac{1}{4,662} \approx 1:0,2146
     \]  
     Si tus unidades son **metros** y el papel es en **mm**, entonces realmente la escala es:  
     \[
     10\,m \rightarrow 46,62\,mm \quad \Rightarrow \quad 1:215
     \]  
     Entonces en el cajetín escribe **Escala: 1:215 (aprox.)**.  

2. **Si quieres una escala estándar (ej. 1:200):**  
   - Selecciona el viewport.  
   - En propiedades, en la sección de “Escala estándar del viewport”, elige **1:200**.  
   - Ajusta con zoom/pan para que el cajetín se vea bien.  

---

👉 Pregunta clave: ¿en tu modelo 1 unidad = 1 metro o = 1 mm?  
Así te digo exactamente qué escala poner en el cajetín sin que te “crezca” ni se desajuste.

---

**👤 Usuario** 09:35

no tampoco me da, el plano crece, mi si yo ajusto a ojo en la herramienta "Escala para el viewpoert seleccionado" me sale 0.004609

---

**🤖 ChatGPT** 09:35

¡Perfecto, ese dato aclara todo! 🙌  

Ese número que te aparece en AutoCAD (**0.004609**) **sí es la escala real del viewport**.  

---

### Cómo interpretarlo
En AutoCAD, cuando ves la escala como un valor decimal en el viewport:

- Ese valor significa **relación Papel/Modelo**.  
- Ejemplo: si pones `1/200 = 0.005`, estás en **1:200**.  
- Tú tienes **0.004609**, que está muy cerca de 0.005.  

\[
1 / 0.004609 \approx 217
\]  

O sea, tu escala es **1:217 aprox.**  

---

### Entonces:
- Tu viewport **no está en un valor estándar**, sino en una escala personalizada.  
- Por eso cuando lo cambiaste a 1:200 (0.005) el plano “creció” un poco: 1:200 ≠ 1:217.  

---

✅ **Soluciones prácticas**:

1. **Si quieres mantener lo que ajustaste a ojo**  
   → Deja la escala como **0.004609** y en tu cajetín escribe:  
   **Escala: 1:217** (o redondea a 1:215).  

2. **Si quieres usar una escala estándar**  
   → Cambia el viewport a **1:200 (0.005xp)**.  
   → Luego reajusta el cuadro/cajetín para que se vea bien.  

---

👉 En resumen:  
- Ahora mismo tu plano está en **1:217**.  
- Si lo quieres en estándar, cámbialo a **1:200**.  

¿Quieres que te muestre un truco para fijar tu viewport en la escala exacta 1:200 sin que se mueva al hacer zoom?

---

**👤 Usuario** 09:41

hice todo mal, estaba comparando una cota que decia 10 unidades, pero en realidad esa cosa mide 10000, ahora mido la misma cota en el layout y me dice que mide 45.4545, pero al multiplicarlos por 200, que fue la escala que utilicé (1:200) la calculadora me dice que el resultado es 9090.90

---

**🤖 ChatGPT** 09:41

¡Listo, ya apareció el “culpable”! 🙂

- En **modelo** la pieza mide **10 000** (seguramente mm = 10 m).
- En **layout** te mide **45,4545**.
- La **escala real** del viewport es:
  \[
  \text{papel/modelo} = 45{,}4545/10000 = 0{,}00454545 \;\Rightarrow\; \textbf{1:220}
  \]
  (porque \(1/0{,}00454545 \approx 220\)).

Por eso, cuando multiplicaste 45,4545 × 200 te dio **9090,9**: ¡porque el viewport no está en 1:200 sino ~1:220!

### Cómo dejarlo exactamente en 1:200
1. Entra al **viewport** (doble clic dentro).
2. En la línea de comando escribe: `1/200xp` y Enter.  
   (Eso fija el factor **0,005**).
3. **Bloquea** el viewport (propiedad “Display Locked: Yes”) para que un zoom involuntario no te cambie la escala.

### Verificación rápida
- Dibujo mide 10 000 en modelo → en papel debe medir **10 000 / 200 = 50 mm**.  
- Cota en layout: debería marcar **50,000**. Si no, aún no quedó en 1:200.

> Tip: si trabajas en modelo en **mm** y el cajetín/papel también está en **mm**, usa siempre escalas tipo `1/50xp`, `1/100xp`, `1/200xp`.  
> Si modelas en **m** (10 en vez de 10 000), entonces para 1:200 tendrías que usar `1000/200xp = 5xp` (porque 1 m = 1000 mm en papel).

---
