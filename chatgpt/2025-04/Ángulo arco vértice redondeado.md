---
title: "Ángulo arco vértice redondeado"
date: 2025-04-09T19:24:06.163550
model: auto
chatgpt_id: 67f70195-6a38-8013-8477-9c92dd6a0d2d
starred: None
archived: False
tags: [chatgpt]
---

# Ángulo arco vértice redondeado

**👤 Usuario** 19:25

estoy dibujando en 3d un video door bell de Hipcam para poder crear una visera para el sol, ahora bien, el quipo tiene forma prismatica, pero sus vertices son redondeados, como puedo saber el angulo del arco del vertice para poder dibujarlo?te puedo dar la medidas de su cara superior en 2d (luego extruiré) , de largo tiene 166mm y de ancho 67,5mm, pero si mido en diagonal me da 169mm

---

**🤖 ChatGPT** 19:25

Perfecto, con esas medidas ya podemos hacer una buena estimación del radio de los vértices redondeados y así deducir el arco que necesitas para modelar correctamente en 3D.

### Lo que sabemos:
- Largo (vertical): 166 mm  
- Ancho (horizontal): 67,5 mm  
- Diagonal (medida real desde una esquina redondeada a la opuesta): 169 mm  

Dado que los vértices están redondeados, **la distancia en diagonal es menor de lo que sería en un rectángulo perfecto** (es decir, los vértices recortan un poco la diagonal). Así que podemos comparar la diagonal de un rectángulo "puro" con la diagonal real para calcular cuánto "muerde" cada esquina, y con eso deducir el radio del redondeo.

---

### Paso 1: Calcular la diagonal de un rectángulo sin redondeos

Usamos el teorema de Pitágoras:

\[
d = \sqrt{L^2 + A^2} = \sqrt{166^2 + 67.5^2} = \sqrt{27556 + 4556.25} = \sqrt{32112.25} ≈ 179.13 \text{ mm}
\]

---

### Paso 2: Comparar con la medida real

- Diagonal teórica: 179.13 mm  
- Diagonal medida real: 169 mm  
- Diferencia: ~10.13 mm

Como hay **cuatro vértices redondeados**, esta diferencia se reparte en dos vértices a lo largo de la diagonal (uno en cada extremo), por lo tanto cada vértice recorta aproximadamente **5.065 mm** a lo largo de la diagonal.

---

### Paso 3: Estimar el radio del redondeo

Suponiendo que el redondeo es un **cuarto de círculo** en cada vértice, y que esa “mordida” de 5.065 mm ocurre diagonalmente, el radio \( r \) puede deducirse por trigonometría o por inspección geométrica como aproximadamente ese valor.

Entonces:

**Radio ≈ 5 mm**

---

### Paso 4: Determinar el ángulo del arco

Si estás modelando un cuarto de círculo por vértice, el ángulo del arco es:

**90°**

Si en cambio parece que el redondeo es más suave (más extendido), podrías medir el arco más largo y estimar que el ángulo del arco es mayor (120°, 135°, etc.), pero si no lo parece, el estándar en la mayoría de los dispositivos es un **redondeo de cuarto de círculo**, por lo que te recomiendo empezar modelando con **fillets de radio 5 mm y 90°**.

---

¿Quieres que te ayude a dibujar esto en 2D con coordenadas para que luego lo extruyas? ¿O estás usando algún software en particular como Fusion 360, SketchUp, SolidWorks, etc.?

---

**👤 Usuario** 19:26

estoy usando fuision360, intentaré con el radio de 5mm y te voy comentando gracias

---

**🤖 ChatGPT** 19:26

Perfecto, en Fusion 360 deberías poder hacer esto fácil con el **comando Fillet** en el sketch:

1. Dibuja un rectángulo de 166 mm x 67.5 mm.
2. Usa el comando **Sketch → Fillet**, selecciona cada vértice del rectángulo.
3. Aplica un radio de **5 mm** en cada esquina.
4. Luego simplemente **extruye** el perfil para darle la altura.

Quedo atento si el resultado no se parece al dispositivo real, y ahí ajustamos el radio o incluso modelamos el arco de otra forma (con spline o arco de 3 puntos, por ejemplo).

¡Suerte con el diseño!

---

**👤 Usuario** 19:29

en fusion al mover el scroll del mouses me funciona al reves que en cad por ejemplo, como lo puedo modificar?

---

**🤖 ChatGPT** 19:29

Sí, en Fusion 360 el scroll del mouse por defecto hace **zoom invertido** respecto a AutoCAD. Pero puedes cambiarlo fácilmente:

### Para invertir el scroll del mouse en Fusion 360:

1. Ve al **ícono de usuario** (arriba a la derecha).
2. Haz clic en **"Preferences"**.
3. En la ventana de preferencias, selecciona la pestaña **"General"**.
4. Busca la opción **"Reverse Zoom Direction"**.
5. Actívala (o desactívala, dependiendo de cómo lo prefieras).
6. Haz clic en **"Apply"** y luego en **"OK"**.

Ahora el zoom funcionará igual que en AutoCAD.  
¿Te gustaría igualar también los controles de navegación (órbita, pan) a los de AutoCAD? Fusion también tiene un modo de compatibilidad para eso.

---

**👤 Usuario** 19:39

mira con un radio de 11mm la diagonal se acerca a la medida que tomé

---

**🤖 ChatGPT** 19:39

¡Sí, perfecto! Viendo tu sketch, tiene mucho sentido:

- Con **radio 11 mm**, la diagonal resultante es **170.839 mm**, que está **muy cerca de los 169 mm reales** que mediste físicamente.  
- Esa pequeña diferencia puede deberse a tolerancias de fabricación o al hecho de que el borde redondeado no es exactamente un arco de círculo perfecto.

Esto sugiere que el fabricante probablemente usó un redondeo de **R11** o muy cercano a eso, así que estás muy bien encaminado.

---

### Recomendación:

- Deja el **radio en 11 mm**, parece una buena estimación.
- Si vas a diseñar la **visera para encaje o fijación**, podrías considerar tolerancias de unos ±0.5 mm para que no quede ni muy justo ni muy suelto.
- Puedes también medir uno de los arcos en el dispositivo con un calibre si tienes acceso directo, y confirmar el valor exacto.

¿Vas a imprimir la visera en 3D o es solo para render o prototipo virtual?

---

**👤 Usuario** 21:16

dibujé varios rectangulos con otras medidas para ir probando, pero cuando extruyo 1 el resto desaparece?

---

**🤖 ChatGPT** 21:16

¡Buena pregunta! Eso pasa mucho en Fusion 360, y tiene una explicación simple:

### ¿Por qué desaparecen los otros rectángulos al extruir uno?

Cuando extruyes un perfil en Fusion 360, **el sketch original se oculta automáticamente por defecto** para dejarte ver mejor el sólido. Si tenías **varios perfiles en el mismo sketch**, y extruyes uno, el sketch completo se oculta, y por eso parecen desaparecer los demás.

---

### ¿Cómo hacer que los otros rectángulos vuelvan a aparecer?

1. Ve al **árbol de diseño** (lado izquierdo).
2. Busca el sketch (probablemente se llama `Sketch1`).
3. Haz clic en el **ícono del ojo** al lado del sketch para **mostrarlo nuevamente**.

Ahora deberías ver todos los rectángulos otra vez.

---

### ¿Qué hacer si quieres extruir varios perfiles del mismo sketch?

Puedes:
- Seleccionar varios perfiles **manteniendo presionada `Ctrl`** (o `Cmd` en Mac) al usar la herramienta **Extrude**.
- O repetir la extrusión para cada uno, reactivando el sketch si se oculta.

---

¿Quieres que esos rectángulos sean cuerpos separados? Porque también podemos hablar del parámetro “**New Body**” o “Join/Cut/New Component**” si es que vas a imprimirlos o trabajarlos por separado.

---

**👤 Usuario** 21:23

ahora debo extruir paro la base es mas grande que la parte superior, al extruir desde la medida base no logro hacer esta reducción

---

**🤖 ChatGPT** 21:23

¡Perfecto! Estás buscando hacer una **extrusión con reducción** (también llamado **extrusión con taper**, o **ángulo de salida**), que simula esa forma de “tronco de pirámide” o “caja cónica”.

---

### Para extruir con reducción en Fusion 360:

1. Selecciona el perfil 2D (la base más grande).
2. Ve a **"Create" → "Extrude"** (o presiona `E`).
3. En la ventana de Extrude:
   - En la opción **"Direction"**, deja “**One Side**”.
   - En **"Taper Angle"**, escribe un ángulo negativo si quieres que la cara superior sea **más pequeña**, por ejemplo: `-5°`.
   - Ajusta la **altura** como siempre.

---

### Consejo:
- Empieza con `-5°` o `-7°`, y ajusta según necesites.  
- Puedes usar **"Two Sides"** si necesitas controlar base y top por separado.
- Si quieres un **ángulo preciso basado en medidas** (por ejemplo, si la parte superior mide X y la inferior Y), dime ambas medidas y la altura, y te calculo el ángulo exacto.

---

¿Quieres que la visera encaje sobre esa forma también? Porque si tiene ángulos, conviene modelarla en base a esa inclinación.

---

**👤 Usuario** 21:27

Si, intento hacer esta parte 

---

**🤖 ChatGPT** 21:27

Perfecto, en la foto se ve clarito: la parte superior del timbre es **más angosta** que la base, y esa reducción se da en forma de pendiente recta (no curva), así que lo ideal es **extruir con ángulo (Taper)** o modelar con dos perfiles y usar **Loft**.

---

### Opción 1: Extruir con ángulo (más simple)
1. Dibuja solo la **base (más grande)**.
2. Usa la herramienta **Extrude (E)**.
3. En el panel de extrusión:
   - **Distance**: la altura que mediste del equipo.
   - **Taper Angle**: un valor **negativo**, como `-4°` o el que se ajuste al estrechamiento de la parte superior.

---

### Opción 2: Loft (más preciso si tienes ambas caras medidas)
1. Dibuja la base (más grande).
2. Crea un plano a la altura deseada (`Construct → Offset Plane`).
3. En ese plano, dibuja la cara superior (más angosta).
4. Usa la herramienta **Loft**: `Create → Loft` y selecciona ambas caras.

---

Si me das:
- el **ancho superior e inferior**
- la **altura**
  
Te calculo el ángulo exacto para el **Taper**, o te ayudo a armar el **Loft** con medidas justas.

¿Quieres hacerlo con Taper rápido o prefieres Loft para mayor control?

---

**👤 Usuario** 21:39

al mover una pieza, se mueve por el tamaño de la grilla, o sea de 5 en 5 mm, como lo hago para que se mueva libremente?

---

**🤖 ChatGPT** 21:39

¡Eso es porque tienes la **grilla activa** y la opción de **snap** (ajuste a la cuadrícula) habilitada! Para mover una pieza de manera **libre** y no por intervalos de 5 mm, necesitas desactivar esa opción.

### Para mover una pieza libremente en Fusion 360:

1. **Desactivar el Snap de la grilla**:
   - Ve a la **barra de herramientas superior**, haz clic en **"Grid and Snap"** (es un ícono con un cuadrado de puntos).
   - En el menú desplegable, desmarca **"Snap to Grid"**.
   
2. **Desactivar la cuadrícula**:
   - Haz clic con el **botón derecho** en el área de trabajo y selecciona **"Grid Display"** para desactivarla. Esto elimina la visualización de la cuadrícula y permite mover las piezas libremente.

3. **Mover sin restricciones**:
   - Luego de desactivar estas opciones, puedes mover la pieza con **el comando de mover (M)** sin que se ajuste a la grilla.

---

¡Ahora deberías poder mover la pieza sin restricción de la grilla! ¿Te gustaría que te ayude a ajustar alguna otra configuración de movimiento o medidas?

---

**👤 Usuario** 21:55

estoy intentando rotar una de las extrusiones con la opcion mover o copiar pero no puedo, queda igual

---

**🤖 ChatGPT** 21:55

¡Entiendo! A veces, al intentar rotar una extrusión con la opción **Mover/Copiar** en Fusion 360, puede parecer que no pasa nada, o que no se realiza la rotación correctamente. Aquí hay algunas cosas a tener en cuenta y pasos para rotar una extrusión de manera efectiva:

### Pasos para rotar una extrusión con la herramienta **Mover/Copiar**:

1. **Selecciona la extrusión o el cuerpo que deseas rotar**:
   - Haz clic en el **cuerpo 3D** que quieres mover (puedes seleccionarlo directamente en el área de trabajo o en el árbol de componentes a la izquierda).
   
2. **Usa el comando "Mover/Copiar"**:
   - Haz clic en **"Modify"** en la barra de herramientas superior.
   - Selecciona **"Move"** (o usa el atajo de teclado `M`).

3. **Escoge el tipo de movimiento**:
   - Cuando aparece el cuadro de diálogo, selecciona el **"Rotate"**.
   - Luego, selecciona el **punto de referencia** o **pivote** para la rotación. Asegúrate de que esté en el lugar donde deseas que gire (puede ser el centro de la pieza o un punto específico).

4. **Elige el eje de rotación**:
   - Fusion te permite elegir entre los **ejes X, Y, Z** para definir en qué dirección se va a realizar la rotación. Haz clic en el eje adecuado y ajusta el **ángulo de rotación** en el cuadro de diálogo.

5. **Realiza la rotación**:
   - Mueve el **cursor** para ajustar el ángulo o escribe el valor exacto que deseas. 
   - Si el ángulo no es suficiente, puedes ajustar el número de grados manualmente en el cuadro de diálogo.

6. **Confirmar**:
   - Haz clic en **OK** para finalizar la rotación.

---

### Si no funciona:

1. **Verifica el modo de selección**:
   - Asegúrate de haber seleccionado el **cuerpo completo** (no solo el perfil de la extrusión).

2. **Revisa la "Base Point"**:
   - El punto de referencia para la rotación debe estar bien definido. Si el pivote está fuera del área visible o no se selecciona correctamente, la pieza podría no rotar.

3. **Revisa el "Constraint"**:
   - Si la pieza está fija en algún otro componente o plano (por ejemplo, si tiene restricciones), puede estar evitando que se mueva o rote. En ese caso, borra las restricciones antes de intentar moverla.

---

Si aún no logras rotarla, ¿te gustaría que intentemos con un método alternativo, como crear un **"Component"** y rotarlo allí, o quizás revisar alguna otra restricción que tenga la pieza?

---
