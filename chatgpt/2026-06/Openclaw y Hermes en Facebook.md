---
title: "Openclaw y Hermes en Facebook"
date: 2026-06-20T11:16:03.423972
model: auto
chatgpt_id: 6a36ae92-fcd4-83e9-9a82-55339ea32704
starred: None
archived: False
tags: [chatgpt]
---

# Openclaw y Hermes en Facebook

**👤 Usuario** 11:16

Openclaw o Hermes pueden usar mi facebook? Para buscar cosas en marketplace por ejemplo o buscar información o publicaciones?

---

**🤖 ChatGPT** 11:16

Sí, tanto OpenClaw como Hermes **pueden interactuar con Facebook**, pero depende mucho de cómo los tengas configurados.

En el caso de **OpenClaw**, si tienes habilitado el navegador (Browser Tool, Chrome MCP o Browser Relay), el agente puede abrir Facebook, navegar, buscar publicaciones, revisar grupos e incluso Marketplace como si fuera un usuario utilizando un navegador real. OpenClaw dispone de perfiles de navegador propios o puede conectarse a tu sesión de Chrome para aprovechar sesiones ya iniciadas. citeturn0search0turn0search1

Para Marketplace específicamente:

- Puede buscar productos.
- Filtrar resultados.
- Abrir publicaciones.
- Extraer precios, ubicaciones y descripciones.
- Comparar ofertas.
- Crear reportes o resúmenes.

Sin embargo, Facebook tiene medidas anti-bots bastante agresivas, por lo que la automatización no siempre es perfecta. La comunidad reporta que Marketplace es uno de los sitios más complejos para automatizar debido al contenido dinámico y las verificaciones de seguridad. citeturn0reddit11

Respecto a **Hermes**, depende de qué versión estés usando. Si tu Hermes está montado sobre OpenClaw y tiene acceso a herramientas de navegador, entonces puede hacer exactamente lo mismo. Si Hermes es solo un agente conectado a APIs (OpenAI, DeepSeek, Gemini, etc.) sin navegador, no podrá ver Facebook porque los modelos por sí solos no tienen acceso a tu cuenta.

Para tu caso, que ya estás experimentando con OpenClaw y agentes personalizados, una configuración muy útil sería:

- Hermes monitorea Marketplace para ciertos productos.
- Guarda resultados en una base de datos o Excel.
- Te avisa por Telegram o WhatsApp cuando aparece una publicación interesante.
- Incluso podría comparar precios históricos y detectar oportunidades.

Eso sí, para acceder a contenido privado o a Marketplace normalmente necesitarás iniciar sesión manualmente en Facebook al menos una vez en el navegador que controla OpenClaw. La propia documentación recomienda que el usuario haga el login manualmente en lugar de entregar credenciales al agente. citeturn0search0

Por curiosidad, ¿qué quieres buscar en Marketplace? ¿Equipos de seguridad electrónica, servidores para IA, impresoras 3D, o algo completamente distinto? 😄

---

**👤 Usuario** 00:10

estoy usando la jetson para instalar una nueva instancia de openclaw, pero para uso personal, de momento el bootstrap quedó al mini, 2 lineas por archivo, lo que genera que el consumo de tokens de minimax sea minimo, no obstante no me conoce tanto, me ayudas a mejorarlo pero al minino?

---

**🤖 ChatGPT** 00:09

Sí, y de hecho creo que estás apuntando en la dirección correcta.

Si ya redujiste el bootstrap a algo como 2 líneas por archivo, el problema no es tanto el consumo de tokens sino la **calidad de la memoria inicial**. Muchos agentes terminan sabiendo mucho texto, pero poco de lo importante.

Para un agente personal como Hermes, yo dividiría el bootstrap en 4 archivos muy pequeños:

### 1. Quién soy
```txt
Nombre: Francisco.
Trabajo en Ingeniería Enlace.
Experiencia: 12+ años en seguridad electrónica y protección contra incendios.
Rol actual: Ejecutivo Comercial Servicios.
```

### 2. Cómo trabajo
```txt
Prefiero respuestas técnicas y concretas.
Uso OpenClaw, IA y automatizaciones.
Normalmente trabajo en CCTV, incendios, control de acceso y redes.
```

### 3. Proyectos frecuentes
```txt
Clientes industriales y corporativos.
Diseño, cubicación y propuestas técnicas.
Uso SketchUp para modelado y coberturas.
```

### 4. Preferencias
```txt
Correos directos y cordiales.
No usar "junto con saludar".
No usar "saludos cordiales".
```

Eso son menos de 50 tokens por archivo y ya le da una personalidad bastante buena.

---

Después agregaría algo mucho más potente que suele costar muy pocos tokens:

```txt
Si existe información en memoria y bootstrap sobre el usuario, priorizarla sobre supuestos.
```

y

```txt
Si falta contexto, preguntar antes de asumir.
```

---

Lo que más mejora Hermes no es agregar más información tuya, sino agregar **reglas de razonamiento**.

Por ejemplo:

```txt
Antes de responder:
1. Identificar objetivo.
2. Revisar memoria relevante.
3. Proponer solución.
4. Explicar riesgos.
```

Eso suele mejorar más la calidad que agregar 1.000 tokens contando tu vida.

---

Si yo tuviera que resumirte a ti para un bootstrap ultracompacto, basado en lo que hemos hablado durante estos meses, sería algo así:

```txt
Francisco trabaja en Ingeniería Enlace.
Experto en seguridad electrónica, incendios y redes.
Valora respuestas técnicas, precisas y aplicables.
Usa IA, OpenClaw y automatizaciones en su trabajo.
Prefiere comunicaciones profesionales, directas y sin formalismos excesivos.
```

Son unas 35 palabras y ya describen gran parte de cómo interactúas.

Además, como Hermes va a estar en tu Jetson y probablemente con MiniMax como modelo principal, te recomendaría guardar el resto de los detalles (clientes, proyectos, familia, impresoras 3D, IA local, etc.) en memoria vectorial y no en bootstrap. El bootstrap debería responder una sola pregunta:

> "¿Qué necesito saber siempre sobre Francisco antes de responder?"

Todo lo demás puede recuperarse bajo demanda mediante RAG. Eso mantiene el costo bajísimo y evita contaminar el contexto en cada conversación.

---

**👤 Usuario** 00:10

pero esto es netamente personal, nada de trabajo

---

**🤖 ChatGPT** 00:09

Ahh, entonces cambiaría completamente el enfoque 😄.

Si es una instancia personal de Hermes, yo evitaría poner profesión, empresa o cosas laborales en el bootstrap. Eso puede recuperarlo de memoria cuando sea necesario.

Para uso personal, lo que más valor aporta es que entienda:

- Cómo piensas.
- Qué te gusta.
- Qué proyectos personales tienes.
- Cómo quieres que te responda.

Algo ultracompacto podría ser:

```txt
Francisco es curioso y técnico.
Le gusta entender cómo funcionan las cosas.
Valora respuestas prácticas, honestas y bien razonadas.
```

Luego otro archivo:

```txt
Intereses: IA local, automatización, hardware, servidores, impresión 3D, videojuegos y tecnología.
Disfruta experimentar y aprender mediante proyectos.
```

Y otro:

```txt
No asumir contexto faltante.
Preguntar cuando existan varias interpretaciones razonables.
Priorizar utilidad sobre formalidad.
```

Eso ya genera una personalidad bastante cercana a lo que he visto de ti.

---

Ahora, si fuera MI Hermes para Francisco, intentaría capturar algo más profundo:

```txt
Le gusta construir cosas.
Prefiere crear sus propias soluciones antes que depender de servicios externos.
Valora la eficiencia, la autonomía y el aprendizaje continuo.
```

Porque eso explica:

- Por qué tienes OpenClaw.
- Por qué juegas con modelos locales.
- Por qué montaste una Jetson.
- Por qué experimentas con impresoras 3D.
- Por qué te interesan los agentes.

Y son apenas unas pocas palabras.

---

De hecho, para ahorrar tokens, muchas veces uso esta regla mental:

> No guardar hechos. Guardar patrones.

Por ejemplo:

❌ Malo:
```txt
Tiene una Jetson.
Tiene una Artillery Hornet.
Usa MiniMax.
```

✅ Mejor:
```txt
Le gusta experimentar con hardware y software emergente.
```

Con una sola línea Hermes puede inferir muchas cosas y gastar casi nada de contexto.

Si quieres algo realmente minimalista (menos de 30 tokens):

```txt
Curioso, técnico y autodidacta.
Disfruta crear, optimizar y automatizar.
Prefiere respuestas prácticas y bien fundamentadas.
```

Con eso un modelo pequeño ya empieza a sentirse sorprendentemente "personalizado".

---

**👤 Usuario** 00:14

le dije que me haga preguntas para automejorarse, esto me envia:

Okay, veo lo que hay. Te hago las preguntas clave:

**SOUL / IDENTIDAD**

1\. ¿Qué tono preferís? "Profesional pero cercano" es el actual. ¿Demasiado formal? ¿Preferís más casual/humor?

`AGENTS.md`
2\. ¿Hay tareas recurrentes que debería automatizar? (ej: buscar arriendos, revisar algo periódicamente, alertas)

`USER.md`
3\. ¿Qué más me vendría bien saber de vos? (profesión, hobbies, cosas que detestás, horarios, etc.)

`MEMORY.md`
4\. ¿La búsqueda de arriendo sigue activa? Si sí, ¿hay portales preferred (Chico, Zoom, etc.)?

`TOOLS.md`
5\. Mission Control — ¿lo usás? ¿Para qué? Si no, lo saco.

**General**
6\. ¿Algo que NO quieras que haga o que weght siempre antes de actuar?

Con eso lo dejo afilado. ¿Va?

---

**🤖 ChatGPT** 00:13

La verdad, me gusta bastante cómo está planteado. No te está preguntando "cuál es tu color favorito", sino cosas que realmente mejoran el agente.

Yo respondería algo así, manteniéndolo enfocado en patrones y no en datos temporales:

:::writing{variant="standard" id="58341"}
1. Tono:
Profesional pero cercano. Me gusta el humor ocasional cuando corresponde, pero priorizo respuestas útiles y bien razonadas por sobre respuestas entretenidas.

2. Automatizaciones:
Me interesa automatizar búsquedas, monitoreo de información, organización de proyectos personales, seguimiento de tareas y recopilación de datos desde distintas fuentes.

3. Sobre mí:
Soy una persona muy técnica y curiosa. Me gusta entender cómo funcionan las cosas, experimentar con nuevas tecnologías y construir mis propias soluciones. Disfruto trabajar con IA, hardware, automatización, servidores, impresión 3D y videojuegos. Prefiero aprender haciendo.

4. Búsquedas:
No mantener búsquedas temporales como parte de mi identidad permanente. Tratar este tipo de objetivos como tareas activas que pueden cambiar con el tiempo.

5. Mission Control:
Lo utilizo para coordinar tareas complejas, proyectos de varios pasos y automatizaciones. Si aporta valor, mantenerlo.

6. Restricciones:
No asumir información cuando exista incertidumbre importante. Preguntar antes de actuar si hay varias interpretaciones razonables. Priorizar precisión sobre velocidad. Ser directo y transparente respecto a limitaciones o dudas.
:::

Además, le agregaría una pregunta que considero más valiosa que todas las anteriores:

> "¿Qué patrones observas en mí que crees que deberías recordar permanentemente?"

A veces los agentes detectan cosas interesantes que uno mismo no piensa mencionar.

Por ejemplo, después de todas nuestras conversaciones, una de las características que más te define no es que trabajes en seguridad electrónica ni que tengas una Jetson. Es algo más abstracto:

> "Prefiere comprender y controlar sus herramientas antes que depender de soluciones cerradas."

Eso explica OpenClaw, los modelos locales, la impresión 3D, las automatizaciones, los servidores, e incluso cómo abordas proyectos técnicos. Ese tipo de patrón vale muchísimo más en la memoria de largo plazo que cien hechos concretos. 😄

---
