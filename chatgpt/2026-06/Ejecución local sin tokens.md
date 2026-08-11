---
title: "Ejecución local sin tokens"
date: 2026-06-07T12:36:15.116028
model: auto
chatgpt_id: 6a259ddf-5cfc-83e9-9db9-0cd25f7ee087
starred: None
archived: False
tags: [chatgpt]
---

# Ejecución local sin tokens

**👤 Usuario** 12:36

openclaw puede ejecutar script o flujos de trabajo directamente sin hacer llamados a la api o consumiendo el minimo de tokens?

---

**🤖 ChatGPT** 12:36

Sí. De hecho, una de las ventajas de OpenClaw es justamente **reducir la cantidad de llamadas al LLM cuando una tarea puede resolverse mediante ejecución local o flujos predefinidos**. OpenClaw puede ejecutar comandos, scripts y workflows directamente en tu máquina o servidor, dependiendo de cómo lo configures. citeturn0search1turn0search3

En tu caso, con los agentes que estás creando para IEnlace, podrías dividir las tareas en tres niveles:

### 1. Sin consumir tokens
Tareas totalmente determinísticas:

- Leer archivos locales.
- Copiar plantillas.
- Generar PDFs desde datos ya estructurados.
- Ejecutar PowerShell, Python, Bash.
- Mover archivos.
- Renombrar documentos.
- Consultar bases de datos locales.
- Ejecutar flujos Lobster.

Todo eso puede hacerse sin invocar un modelo. citeturn0search1turn0search3

---

### 2. Consumo mínimo de tokens
El LLM se usa solo para decidir qué hacer.

Ejemplo:

**IAEnlace_Nomos**
1. Recibe un informe de prevención.
2. Detecta que es un informe de riesgos.
3. Ejecuta un script Python que:
   - extrae datos,
   - valida documentos,
   - genera checklist,
   - crea PDF.

El modelo sólo toma la decisión inicial y luego delega todo al script.

Consumo: unos cientos de tokens.

---

### 3. Flujos completos (Lobster)
OpenClaw está incorporando **Lobster**, un motor de workflows local-first pensado justamente para evitar que el modelo tenga que orquestar cada paso. Un flujo puede ejecutar múltiples acciones como una sola operación y ser invocado por el agente en un paso. citeturn0search4turn0search6

Ejemplo:

```yaml
name: generar-cotizacion

steps:
  - leer_excel
  - calcular_materiales
  - generar_pdf
  - guardar_sharepoint
  - enviar_correo
```

Desde el punto de vista del agente:

```
Ejecuta generar-cotizacion
```

Y el workflow hace todo.

La gracia es que el LLM no tiene que razonar cada subpaso, por lo que el consumo baja muchísimo. citeturn0search6turn0search4

---

### Para tu caso en IEnlace

Yo movería a scripts o workflows:

- Generación de cotizaciones PDF.
- Cálculo de cubicaciones.
- Revisión de formatos de correos.
- Generación de informes de mantenimiento.
- Comparación de inventarios.
- Creación de carpetas de proyecto.
- Validación documental de prevención.

Y dejaría el LLM sólo para:

- redactar textos,
- interpretar correos ambiguos,
- responder preguntas,
- analizar documentos.

Así un agente como **IAEnlace_Zeus** podría operar gran parte del día consumiendo muy pocos tokens, porque la ejecución real estaría en scripts Python/PowerShell y no en razonamiento continuo del modelo. citeturn0search1turn0search5

De hecho, viendo lo que me has contado de tu sistema de cotizaciones, creo que podrías ahorrar fácilmente entre un 70% y un 90% de tokens si encapsulas la generación de PDFs, cálculos y validaciones en workflows ejecutables en lugar de pedirle al modelo que haga cada paso uno por uno. citeturn0search6turn0search4

---

**👤 Usuario** 12:38

evaluamos lo de lobster junto con mi agente y determinamos que no es viable ya que lobster no tiene pausas intermedias, por ejemplo cuando hago una cotización el llm busca el ultimo correlativo, la uf actual y me va pidiendo confirmaciones

---

**🤖 ChatGPT** 12:38

Exacto, y ese es uno de los límites más importantes de Lobster para casos como el tuyo.

Lo que describes no es un workflow lineal tipo:

```text
Inicio
↓
Obtener UF
↓
Generar PDF
↓
Enviar correo
↓
Fin
```

sino un proceso **interactivo con decisiones humanas intermedias**:

```text
Inicio
↓
Buscar último correlativo
↓
Mostrar resultado
↓
Esperar confirmación del usuario
↓
Buscar UF
↓
Mostrar UF encontrada
↓
Esperar confirmación
↓
Generar propuesta preliminar
↓
Esperar aprobación
↓
Generar PDF final
```

Lobster está pensado para el primer caso, no para el segundo.

---

Para IAEnlace_Zeus yo veo una arquitectura distinta:

### El LLM como orquestador

Zeus mantiene el control de la conversación.

```text
Usuario
↓
Zeus
↓
Script: obtener correlativo
↓
Zeus muestra resultado
↓
Usuario confirma
↓
Script: obtener UF
↓
Zeus muestra resultado
↓
Usuario confirma
↓
Script: generar PDF
↓
Zeus entrega archivo
```

En este modelo no necesitas Lobster.

Lo que necesitas son **herramientas pequeñas y especializadas**.

Por ejemplo:

| Herramienta | Hace |
|------------|-------|
| get_last_quote.py | Obtiene último correlativo |
| get_uf.py | Consulta UF |
| create_quote.py | Genera JSON de cotización |
| generate_pdf.py | Genera PDF |
| save_sharepoint.py | Guarda documento |
| send_mail.py | Envía correo |

El LLM simplemente decide cuál ejecutar.

---

De hecho, mientras más madura esté la plataforma de OpenClaw, menos conviene hacer workflows gigantes.

En tu caso veo más valor en:

```text
tools/
├── obtener_correlativo.py
├── obtener_uf.py
├── generar_pdf.py
├── revisar_cotizacion.py
├── validar_oc.py
├── calcular_margen.py
└── crear_correo.py
```

y que Zeus vaya llamándolas según avance la conversación.

---

Otro punto interesante es que muchas de las cosas que haces ni siquiera requieren un LLM.

Ejemplo:

**Usuario:** "Genera la cotización para Hospital de Huasco."

Zeus:

1. Ejecuta `obtener_correlativo.py`
2. Ejecuta `obtener_uf.py`
3. Completa la plantilla

Hasta ahí podrían haberse consumido **0 tokens de razonamiento** si esas acciones están implementadas como herramientas.

Los tokens recién se consumen cuando Zeus necesita:
- redactar observaciones,
- interpretar una solicitud ambigua,
- responder una pregunta,
- analizar un documento.

Por eso, para el tipo de agente que estás construyendo, yo apostaría por una mezcla de:

- LLM conversacional (Zeus).
- Herramientas Python muy específicas.
- Estado persistente entre mensajes.
- Confirmaciones humanas.

Y dejaría Lobster sólo para tareas 100% automáticas como:

- respaldo de archivos,
- generación nocturna de reportes,
- sincronización de carpetas,
- procesamiento masivo de documentos.

Ahí sí brilla bastante. En una cotización interactiva como las que haces en IEnlace, el agente-orquestador suele ser una solución mucho más flexible. 👍

---

**👤 Usuario** 12:43

el problema principal que se nos presenta ahora es que minimax cambió su modo de operación, antes no cobraba tokens si no que te contaba los llamados a la api por lo cual podia estar todo el dia promteando sin limites, ahora te entrega cierta cantidad de tokens y me quedo sin acceso 

---

**🤖 ChatGPT** 12:42

Uf, viendo tu captura, el cambio es brutal.

Antes el modelo de negocio era:

```text
Llamadas API ilimitadas dentro del plan
↓
Puedes hacer 1.000 llamadas pequeñas
o 50.000 llamadas pequeñas
↓
Da lo mismo mientras no superes el rate limit
```

Ahora pasaron a:

```text
Bolsa de tokens
↓
Cada prompt consume
↓
Cada respuesta consume
↓
Cada contexto histórico consume
↓
Cada tool call consume
```

Y ahí es donde los agentes complejos empiezan a doler.

Lo que más me llama la atención de tu captura es esto:

- 118.54M tokens en 7 días
- 769.11M tokens en 30 días
- 1.17B tokens acumulados

Para que te hagas una idea, eso es muchísimo consumo para un agente corporativo.

---

Por lo que me has contado de Zeus, sospecho que el problema no son las respuestas, sino el contexto.

Muchas veces pasa esto:

```text
Usuario
↓
Agente carga:
- IDENTITY.md
- procesos.md
- clientes.md
- formatos.md
- herramientas.md
- memoria.md
↓
20.000 tokens
```

Luego el usuario pregunta:

```text
¿Cual es la UF de hoy?
```

y el agente vuelve a enviar todo.

Otros 20.000 tokens.

---

Si Zeus está usando OpenClaw, yo revisaría tres cosas:

### 1. Tamaño del contexto base

¿Cuántos tokens tiene realmente tu IDENTITY.md?

He visto agentes corporativos que terminan con:

```text
IDENTITY.md
35.000 tokens

TOOLS.md
15.000 tokens

PROCESSES.md
25.000 tokens
```

Solo iniciar una conversación cuesta 75.000 tokens.

---

### 2. Recuperación dinámica

En vez de:

```text
Cargar todo siempre
```

hacer:

```text
Usuario habla de cotizaciones
↓
Cargar solo cotizaciones.md

Usuario habla de prevención
↓
Cargar solo nomos.md
```

Esto suele reducir el consumo entre 70% y 90%.

---

### 3. Herramientas tontas

Por ejemplo:

```text
¿Cuál es el último correlativo?
```

No debería pasar por el LLM.

Mejor:

```python
obtener_correlativo()
```

retorna:

```json
{
  "correlativo": 2026-154
}
```

Y el modelo recibe únicamente:

```text
Último correlativo: 2026-154
```

En lugar de leer una base de datos completa.

---

Por los números que muestras, yo apostaría a que el problema principal no es que Zeus pregunte confirmaciones, sino que **está reenviando demasiado contexto en cada interacción**.

Una cotización típica podría verse así:

```text
1. Buscar correlativo
2. Buscar UF
3. Confirmar
4. Generar borrador
5. Confirmar
6. Generar PDF
```

Son 6 interacciones.

Si cada interacción lleva 25.000 tokens de contexto:

```text
6 × 25.000 = 150.000 tokens
```

Para una sola cotización.

Si haces 20 cotizaciones al día:

```text
3.000.000 tokens diarios
```

Y tus números de la captura empiezan a tener mucho sentido.

Una pregunta que me ayudaría a entender mejor dónde está el cuello de botella:

**¿Cuánto pesan aproximadamente (en líneas o KB) tu `IDENTITY.md`, tus instrucciones de sistema y los documentos que Zeus carga al iniciar una conversación?**

Tengo la impresión de que ahí está el mayor ahorro potencial, incluso más que cambiando de proveedor.

---

**👤 Usuario** 12:50

ya mejoramos el boostrap por que efetivamente eran muchos tokens dentro de los archivos de openclaw, aun asi me quedó rapido sin tokens:



✅ Bootstrap optimizado y gateway activo.

Resumen de cambios:

| Archivo                | Antes                | Ahora                |
| ---------------------- | -------------------- | -------------------- |
| SOUL.md                | 123 líneas           | 13 líneas            |
| MEMORY.md              | 179 líneas           | 34 líneas            |
| TOOLS.md               | 282 líneas           | 30 líneas            |
| AGENTS.md              | 167 líneas           | 27 líneas            |
| IDENTITY.md            | 76 líneas            | 7 líneas             |
| USER.md                | 77 líneas            | 6 líneas             |
| Total                  | \~904 líneas (\~8KB) | \~117 líneas (\~5KB) |
| bootstrapMaxChars      | 5000                 | 1000                 |
| bootstrapTotalMaxChars | 30000                | 5000                 |

Los archivos conservan todo lo operacional pero sin relleno. Cada cotización ahorrará \~5-8K tokens solo en bootstrap. ✅

---

**🤖 ChatGPT** 12:50

Eso confirma algo interesante: **el bootstrap era un problema, pero probablemente no era el problema principal**.

Hagamos una estimación rápida.

Reduciste de ~904 líneas a ~117 líneas y limitaste el bootstrap a 5.000 caracteres.

5.000 caracteres son aproximadamente:

```text
5.000 / 4 ≈ 1.250 tokens
```

Supongamos que antes eran 8.000 tokens y ahora 1.250.

Ahorro:

```text
≈ 6.750 tokens por conversación
```

Eso es excelente.

Pero luego veo tu consumo:

```text
118 millones de tokens en 7 días
```

Si dividimos:

```text
118.000.000 / 7
≈ 16.800.000 tokens diarios
```

Para gastar 16 millones de tokens diarios, el bootstrap ya no alcanza a explicar el problema.

---

Yo empezaría a investigar tres sospechosos.

## Sospechoso N°1: Historial acumulativo

Muchos frameworks hacen esto:

```text
Mensaje 1
↓
Contexto + respuesta

Mensaje 2
↓
Contexto + respuesta 1 + mensaje 2

Mensaje 3
↓
Contexto + respuesta 1 + respuesta 2 + mensaje 3
```

Después de 30 mensajes:

```text
100.000 tokens
```

aunque el bootstrap sea pequeño.

En OpenClaw revisaría si existe algo como:

```yaml
maxHistoryMessages
maxContextMessages
historyCompression
summaryThreshold
```

o equivalente.

---

## Sospechoso N°2: Tool outputs gigantes

Este es muy común.

Ejemplo:

Zeus pregunta:

```text
Busca el último correlativo
```

La herramienta devuelve:

```json
[
  500 cotizaciones completas
]
```

El modelo sólo necesitaba:

```json
{
  "ultimo": "COT-2026-154"
}
```

pero recibe 20.000 tokens.

---

## Sospechoso N°3: El agente está pensando demasiado

Este suele ser el asesino silencioso.

Algunos frameworks hacen:

```text
Usuario
↓
Reasoning
↓
Tool
↓
Reasoning
↓
Tool
↓
Reasoning
↓
Respuesta
```

y cada paso es otra llamada al modelo.

Por ejemplo una cotización podría ser:

```text
1. Entender solicitud
2. Elegir herramienta
3. Analizar resultado
4. Buscar UF
5. Analizar UF
6. Generar estructura
7. Revisar estructura
8. Redactar
```

8 llamadas.

Aunque cada llamada use sólo 2.000 tokens:

```text
16.000 tokens
```

por cotización.

---

## El dato que me preocupa

En tu captura aparecía:

```text
5.04M tokens ayer
```

Eso es muchísimo.

Si una cotización consumiera:

```text
20.000 tokens
```

estaríamos hablando de:

```text
250 cotizaciones en un día
```

y sé que no haces 250 cotizaciones diarias.

Entonces sospecho que hay consumo oculto.

---

Lo primero que haría yo es habilitar logging de cada llamada al modelo y registrar:

```json
{
  "input_tokens": 15432,
  "output_tokens": 2134,
  "tool": "obtener_uf",
  "task": "cotizacion_huasco"
}
```

Durante un día.

Porque ahora mismo sabemos que el sistema gastó millones de tokens, pero no sabemos **quién se los comió**.

Mi apuesta, con lo que has contado, es:

**20% bootstrap, 30% historial acumulado y 50% reasoning/tool loops.**

Y si el gateway que implementaron permite ver los payloads enviados a MiniMax, probablemente en menos de una hora encontrarían exactamente qué operación está disparando el consumo.

---

**👤 Usuario** 12:53

recuerdas que migré de la jetson a un servidor i5 con ubuntu?

---

**🤖 ChatGPT** 12:52

Sí, lo recuerdo. Migraste desde una **Jetson** a un servidor con **Ubuntu sobre un Intel i5**, precisamente porque estabas empezando a ejecutar más servicios locales relacionados con tus agentes y necesitabas más holgura de procesamiento.

Y justo por eso te iba a comentar algo que puede estar relacionado con el problema de MiniMax.

Cuando estabas en la Jetson, la limitación principal era el hardware. Ahora que tienes un i5, quizá vale la pena reevaluar algo que antes descartamos: **mover más carga a modelos locales**.

Porque viendo tus números:

- 118M tokens en 7 días.
- 769M tokens en 30 días.
- Bootstrap ya optimizado.
- Flujos interactivos que requieren múltiples confirmaciones.

Empiezo a pensar que el problema ya no es OpenClaw ni MiniMax, sino el modelo económico de consumir tokens para un agente que está trabajando como empleado virtual durante toda la jornada.

Por ejemplo:

```text
Usuario
↓
Busca correlativo
↓
Confirma
↓
Busca UF
↓
Confirma
↓
Genera propuesta
↓
Corrige propuesta
↓
Genera PDF
```

Eso se parece más al trabajo continuo de una persona que a un chatbot tradicional.

---

Una pregunta importante:

¿En ese servidor i5 tienes solamente CPU o también alguna GPU dedicada?

Porque si me dices algo como:

```text
i5-12400
32 GB RAM
Sin GPU
```

las opciones son unas.

Pero si me dices:

```text
i5
32 GB RAM
RTX 3060 / 4060 / A2000
```

cambian completamente.

---

Incluso sin GPU, hoy existen modelos de 7B y 8B cuantizados que pueden encargarse de:

- decidir qué herramienta llamar,
- pedir confirmaciones,
- mantener la conversación,
- generar correos simples.

Y dejar MiniMax únicamente para:

- redacción compleja,
- análisis de documentos extensos,
- generación de propuestas finales.

Si Zeus está usando 5 millones de tokens diarios, reducir aunque sea un 80% del tráfico hacia MiniMax tendría un impacto enorme.

Por curiosidad: ¿qué i5 es exactamente y cuánta RAM tiene el servidor? Con esos dos datos puedo estimar qué modelos locales son realistas para Zeus hoy. 👍

---

**👤 Usuario** 12:54

volví a la jetson para hacer una prueba y me traje el respaldo del servidor i5 para poder hacer la comparativa, en estos momentos tengo 1% usado de minimax, haré una cotización y te cuento

---

**🤖 ChatGPT** 12:54

¡Excelente experimento! De hecho, esa prueba puede darte más información que varios días de análisis teórico.

Si estás usando:

- El mismo respaldo.
- Los mismos agentes.
- Los mismos archivos.
- La misma tarea (una cotización real).

Y la única variable que cambia es:

```text
Servidor i5
vs
Jetson
```

entonces podrás ver si existe alguna diferencia inesperada en el comportamiento de OpenClaw.

Porque, siendo estrictos, **el hardware no debería afectar el consumo de tokens de MiniMax**. Los tokens dependen de lo que se envía a la API, no del procesador que ejecuta OpenClaw.

Si después de una cotización observas algo como:

```text
Inicio: 1%
Fin: 2%
```

consumo normal.

Pero si ocurre:

```text
Inicio: 1%
Fin: 10%
```

entonces hay algo más interesante pasando:

- Diferente configuración entre respaldos.
- Distinta versión de OpenClaw.
- Cachés corruptos.
- Algún agente entrando en loops.
- Herramientas que generan mucho contexto.
- Memorias que se reconstruyen constantemente.

---

Yo anotaría tres datos después de la prueba:

| Métrica | Valor |
|----------|--------|
| % antes de la cotización | |
| % después de la cotización | |
| Tiempo total de ejecución | |

Y si puedes, también:

```text
Número de llamadas al modelo
```

aunque sea aproximado.

---

Hay otra cosa que me genera curiosidad.

Cuando migraste al i5, ¿dejaste activos más servicios que en la Jetson?

Por ejemplo:

- Memoria vectorial.
- RAG.
- Indexadores.
- Resúmenes automáticos.
- Agentes secundarios (Nomos, etc.).
- Monitores de carpetas.

Porque he visto casos donde el consumo se dispara no por la conversación principal, sino porque hay procesos auxiliares llamando al LLM en segundo plano.

Haz la cotización completa tal como la haces normalmente y cuéntame cuánto subió el porcentaje. Si el consumo es muy distinto al que recuerdas de la Jetson, podríamos empezar a sospechar que el problema no es MiniMax en sí, sino algo que quedó incorporado durante la migración al servidor. 🔍

---

**👤 Usuario** 13:05

hubo un dia donde openclaw se borró a si mismo y utilicé un respaldo de hace unas semanas, nos dimos cuenta que memory.md tenia 800 lineas pero lo resolvimos rapido y aun así te comia los tokens como papitas fritas

---

**🤖 ChatGPT** 13:05

Eso es precisamente lo que me hace pensar que el problema podría ser más profundo que el tamaño de los archivos.

Si `MEMORY.md` tenía 800 líneas, claro que era un desastre para los tokens. Pero si ya lo redujeron a 34 líneas y el consumo siguió siendo desproporcionado, entonces hay varias posibilidades:

### Hipótesis 1: El historial de conversación sigue creciendo
Aunque el bootstrap sea pequeño, si OpenClaw reenvía todo el historial en cada llamada:

```text
Usuario
↓
10 mensajes
↓
20 mensajes
↓
30 mensajes
```

cada nueva petición cuesta más que la anterior.

En muchos agentes el historial termina pesando más que el bootstrap.

---

### Hipótesis 2: El agente está reconstruyendo memoria constantemente

He visto implementaciones donde ocurre algo parecido a:

```text
Leer MEMORY.md
↓
Generar resumen
↓
Actualizar MEMORY.md
↓
Volver a leer MEMORY.md
```

Cada ciclo consume tokens aunque el archivo final sea pequeño.

---

### Hipótesis 3: Hay loops invisibles

Lo de que OpenClaw "se borró a sí mismo" me llama la atención.

Cuando un agente tiene permisos amplios para modificar archivos, a veces aparecen patrones como:

```text
Pensamiento
↓
Editar archivo
↓
Verificar edición
↓
Pensamiento
↓
Editar nuevamente
↓
Verificar nuevamente
```

Y cada paso puede ser una llamada al modelo.

Desde fuera parece una sola acción.

Por dentro pueden ser 10 o 20 llamadas.

---

### Lo que me interesa de tu prueba en la Jetson

No me importa tanto si la Jetson es más lenta.

Lo interesante es comparar:

```text
Jetson
↓
1 cotización
↓
¿Sube a 2%?
```

contra lo que veías en el i5.

Porque si usando exactamente el mismo respaldo el consumo vuelve a dispararse:

```text
1% → 5%
```

entonces sabemos que el problema viajó dentro del respaldo.

Si en cambio:

```text
1% → 1.1%
```

entonces algo en el servidor i5 estaba generando llamadas adicionales.

---

Hay un detalle que no hemos revisado: esos **5.04 millones de tokens en un solo día** que aparecían en tu captura.

Eso equivale aproximadamente a:

- unas 3.500 páginas de texto,
- o decenas de miles de mensajes cortos.

Para una operación normal de cotizaciones me sigue pareciendo una cifra enorme.

Por eso la prueba que estás haciendo ahora tiene mucho valor. Si haces una cotización completa y luego revisas el consumo, podremos estimar cuánto cuesta realmente una cotización hoy y extrapolar si los millones de tokens vienen de las cotizaciones o de algún proceso secundario que está trabajando en segundo plano.

Quedo atento al resultado. Tengo bastante curiosidad por ver si la Jetson reproduce el problema o no. 🔍

---

**👤 Usuario** 13:06

y como lo resulevo?? le puedo pedir al mismo agente que revise? de momento tengo como fallback a nemotron 120b y deepseek v4 flash

---

**🤖 ChatGPT** 13:06

Sí, y de hecho yo haría ambas cosas:

## 1. Que el mismo agente investigue (pero con límites)

Puedes pedirle algo como:

> "Analiza las últimas 100 llamadas al modelo y determina cuáles son las 10 operaciones que más tokens consumen. No modifiques archivos. Sólo genera un informe."

Eso suele funcionar bastante bien **si tienes logs de las llamadas**.

Lo que NO haría sería darle una instrucción tipo:

> "Encuentra el problema y arréglalo."

Porque ya viste lo que pasó cuando OpenClaw decidió autoadministrarse 😅.

Me limitaría a modo auditor:

```text
Leer logs
↓
Calcular consumo
↓
Generar informe
↓
No modificar nada
```

---

## 2. Lo que yo revisaría primero

Si yo fuera Zeus investigando el problema, pediría:

### Top de prompts por tokens

Algo como:

```json
{
  "timestamp": "...",
  "agent": "Zeus",
  "input_tokens": 15432,
  "output_tokens": 2341,
  "task": "generar_cotizacion"
}
```

Y luego ordenarlos.

Muchas veces aparece una sorpresa:

```text
Cotización Huasco: 18k tokens
Correo Daniela: 4k tokens
Actualizar memoria: 250k tokens
```

Y ahí encuentras al culpable.

---

## 3. Aprovecha Nemotron y DeepSeek

Ahora mismo tienes algo que mucha gente no tiene:

```text
MiniMax
Nemotron 120B
DeepSeek V4 Flash
```

Yo empezaría a usarlos de forma jerárquica.

### Nivel 1 (barato)

DeepSeek Flash

- Clasificación.
- Selección de herramientas.
- Confirmaciones.
- Conversación simple.

### Nivel 2 (intermedio)

Nemotron 120B

- Análisis.
- Planificación.
- Correos complejos.
- Revisión de documentos.

### Nivel 3 (caro)

MiniMax

- Sólo cuando realmente aporte valor.
- Propuestas finales.
- Casos complejos.
- Documentos extensos.

---

## 4. Lo que me hace sospechar

Hay algo que no me cuadra.

Pasaste de:

```text
MEMORY.md
800 líneas
```

a

```text
34 líneas
```

y aun así seguías quemando tokens.

Eso me hace pensar que el consumo está en otro lado:

- Historial enorme.
- Tool outputs gigantes.
- Bucles de razonamiento.
- Memorias temporales.
- Agentes hablando entre sí.

No en el bootstrap.

---

## Mi recomendación inmediata

Antes de tocar más código:

1. Haz la cotización de prueba en la Jetson.
2. Anota el porcentaje antes y después.
3. Mira cuántos tokens consumió exactamente.
4. Repite la misma cotización usando Nemotron 120B como modelo principal.
5. Compara.

Si una cotización consume, por ejemplo:

```text
MiniMax: 150.000 tokens
Nemotron: 140.000 tokens
```

entonces el problema es OpenClaw.

Si consume:

```text
MiniMax: 150.000 tokens
Nemotron: 15.000 tokens
```

entonces hay algo específico en cómo OpenClaw está interactuando con MiniMax (contexto, herramientas o configuración).

La prueba que estás haciendo ahora con la Jetson puede darte una respuesta bastante clara sin necesidad de modificar nada todavía. 👍

---

**👤 Usuario** 13:31

me dice que no tiene acceso a esa información desde la api, no obstante por la pagina tengo el resumen del uso con estos datos, desde abril hasta hoy, servirá??

API Key name	Consumed API	Consumed model	Amount spent	Amount After Voucher	Input usage quantity	Output usage quantity	Total usage quantity	Consumption time(UTC)	Consumption status coding_plan	cache-create(Text API)	MiniMax-M2.7	0.0000	0.0000	359682	0	359682	2026-04-27 17:00-18:00	SUCCESS coding_plan	cache-read(Text API)	MiniMax-M2.7	0.0000	0.0000	1912426	0	1912426	2026-04-27 17:00-18:00	SUCCESS


---

**🤖 ChatGPT** 13:31

Sí, sirve muchísimo. De hecho, el dato que acabas de mostrar me encendió una alarma bastante específica.

Miremos los números:

```text
cache-create
Input: 359.682 tokens

cache-read
Input: 1.912.426 tokens
```

La proporción es:

```text
1.912.426 / 359.682 ≈ 5,3 veces
```

Eso significa que el sistema está leyendo contenido cacheado muchísimas veces.

---

Lo interesante es que:

```text
Output usage quantity = 0
```

en ambos registros.

Eso indica que no es una conversación normal.

Parece más bien un proceso interno de contexto, memoria o recuperación.

---

Mi sospecha ahora mismo cambió bastante.

Antes pensaba:

```text
Bootstrap gigante
↓
Consumo alto
```

Ahora pienso:

```text
Memoria / cache
↓
Se consulta repetidamente
↓
Cada consulta vuelve a inyectar contexto
↓
Millones de tokens
```

---

Necesitaría ver más filas, especialmente:

```text
Consumed API
Consumed model
Input usage quantity
Output usage quantity
Consumption time
```

de los días donde viste:

```text
5 millones de tokens
```

Porque podríamos identificar un patrón.

---

Hay una pregunta clave:

Cuando OpenClaw hace una consulta a MEMORY.md o a la memoria vectorial, ¿está usando el mecanismo de cache de MiniMax?

Porque si la respuesta es sí, esos números podrían significar algo como:

```text
Prompt base
↓
Se cachea

Luego:
↓
leer memoria
↓
leer memoria
↓
leer memoria
↓
leer memoria
```

Y cada lectura sigue contabilizando tokens.

---

Lo que yo haría ahora mismo:

1. Exporta el consumo de las últimas 24 horas o 7 días.
2. Ordénalo por:
   - Consumed API
   - Input usage quantity
3. Busca los mayores consumidores.

Quiero ver si aparecen cosas como:

```text
cache-read
rag-query
memory-search
context-retrieval
```

con millones de tokens.

---

Porque si resulta que:

```text
Cotización completa
= 20.000 tokens
```

pero

```text
Memory retrieval
= 4.000.000 tokens
```

ya no necesitas optimizar prompts.

Necesitas optimizar el sistema de memoria.

---

De hecho, el hecho de que tu `MEMORY.md` llegó a 800 líneas en algún momento me hace pensar que el origen podría estar ahí.

Aunque ahora tenga 34 líneas, quizás quedó algún mecanismo haciendo:

```text
Buscar en memoria
↓
Leer memoria completa
↓
Buscar en memoria
↓
Leer memoria completa
```

decenas o cientos de veces por conversación.

Si puedes exportar unas 20 o 30 filas del reporte (tapando cualquier dato sensible), probablemente podamos identificar el culpable bastante rápido. 🔍

---

**🤖 ChatGPT** 13:34

¡Ajá! Ahora sí tenemos evidencia bastante concreta.

Revisé tu CSV y encontré esto:

| API | Tokens totales |
|------|------:|
| cache-read(Text API) | **873.815.980** |
| chatcompletion-v2(Text API) | **251.451.795** |
| cache-create(Text API) | **44.521.959** |

Y el total del modelo MiniMax-M2.7 es:

```text
1.155.532.686 tokens
```

### Lo importante

El consumo NO viene principalmente de las conversaciones.

Tus conversaciones (`chatcompletion-v2`) representan:

```text
251 millones
```

Pero las lecturas de caché (`cache-read`) representan:

```text
874 millones
```

Es decir:

```text
cache-read ≈ 75%
chatcompletion ≈ 22%
cache-create ≈ 4%
```

---

### Traducción al español simple

Tu problema NO parece ser:

- prompts largos,
- respuestas largas,
- bootstrap grande.

Tu problema parece ser:

```text
OpenClaw
↓
lee caché
↓
lee caché
↓
lee caché
↓
lee caché
```

todo el día.

Y MiniMax está contabilizando esos tokens.

---

### Lo que haría mañana mismo

Pídele a Zeus algo mucho más específico:

> Revisa cómo se utiliza prompt caching, cache-read y cache-create en OpenClaw. Identifica qué módulos realizan lecturas de caché y cuántas veces por conversación se ejecutan. No modifiques archivos. Genera un informe.

Eso sí puede investigarlo localmente.

---

### Mi principal sospecha

Por los números:

```text
cache-create: 44M
cache-read: 874M
```

la relación es casi:

```text
1 creación
↓
20 lecturas
```

Eso suele ocurrir cuando un contexto grande queda cacheado y luego se reutiliza constantemente.

Por ejemplo:

```text
SOUL.md
MEMORY.md
TOOLS.md
AGENTS.md
```

se empaquetan una vez.

Y después cada interacción hace:

```text
leer cache
leer cache
leer cache
leer cache
```

---

### La buena noticia

Tus optimizaciones sí funcionaron.

Porque si el bootstrap siguiera siendo el problema principal, veríamos explotar:

```text
cache-create
```

y no es el caso.

Sólo tienes:

```text
44M cache-create
```

que es relativamente poco frente a:

```text
874M cache-read
```

---

### Mi conclusión actual

Con los datos del CSV, mi hipótesis pasó de:

```text
MEMORY.md gigante
```

a

```text
Sistema de caché mal optimizado
o
Recuperación excesiva de contexto cacheado
```

Y te diría que con un **80% de confianza** el siguiente paso no es seguir reduciendo archivos, sino identificar **qué componente está generando esos 874 millones de tokens de cache-read**.

Cuando termines la cotización de prueba en la Jetson, fíjate si en el panel de MiniMax aparecen nuevas entradas de `cache-read`. Si una sola cotización genera una cantidad absurda de cache-read, ya tendremos al sospechoso prácticamente identificado. 🔍👍

---

**👤 Usuario** 13:43

me puedes dar el promt con la información que detectaste?

---

**🤖 ChatGPT** 13:43

Sí. Yo le daría un prompt bien dirigido para que no se pierda analizando cosas que ya descartamos.

:::writing{variant="document" id="58271"}
# Auditoría de Consumo de Tokens MiniMax

Objetivo:

Investigar por qué el consumo de tokens de MiniMax es excesivamente alto en OpenClaw, identificando específicamente los componentes responsables de las operaciones de cache-read.

Contexto confirmado:

- Se optimizó el bootstrap recientemente.
- Los archivos fueron reducidos significativamente:
  - SOUL.md: 123 → 13 líneas
  - MEMORY.md: 179 → 34 líneas
  - TOOLS.md: 282 → 30 líneas
  - AGENTS.md: 167 → 27 líneas
  - IDENTITY.md: 76 → 7 líneas
  - USER.md: 77 → 6 líneas
- bootstrapMaxChars se redujo de 5000 a 1000.
- bootstrapTotalMaxChars se redujo de 30000 a 5000.
- A pesar de esta optimización, el consumo de tokens continúa siendo extremadamente alto.

Datos obtenidos desde MiniMax:

- chatcompletion-v2(Text API): 251.451.795 tokens
- cache-create(Text API): 44.521.959 tokens
- cache-read(Text API): 873.815.980 tokens

Conclusiones preliminares:

- El principal consumidor NO son las conversaciones.
- El principal consumidor NO parece ser el bootstrap.
- Aproximadamente el 75% del consumo total proviene de cache-read.
- Existe una alta probabilidad de que algún proceso esté leyendo contexto cacheado excesivamente.

Tareas:

1. Identificar todos los lugares del código donde se utilicen:
   - cache-read
   - prompt caching
   - context caching
   - memory retrieval
   - retrieval cache
   - bootstrap cache

2. Determinar:
   - Qué componente inicia cada lectura.
   - Cuántas veces por conversación se ejecuta.
   - Qué cantidad aproximada de texto se recupera.
   - Si existen lecturas redundantes.

3. Revisar:
   - Sistema de memoria.
   - Sistema RAG.
   - Bootstrap.
   - Agentes secundarios.
   - Herramientas que reconstruyan contexto.
   - Mecanismos automáticos de resumen.
   - Sincronización entre agentes.

4. Generar un ranking de los 10 componentes que más lecturas de caché realizan.

5. Detectar posibles patrones como:
   - Leer la misma memoria varias veces.
   - Reconstruir contexto en cada paso.
   - Consultas repetidas sin cambios.
   - Agentes consultando contexto ya disponible.
   - Loops de recuperación.

Restricciones:

- No modificar archivos.
- No actualizar configuraciones.
- No eliminar memoria.
- No optimizar automáticamente.
- Sólo generar un informe técnico.

Resultado esperado:

Un informe que identifique exactamente qué módulos o procesos generan la mayor parte de los 873 millones de tokens asociados a cache-read y proponga acciones concretas para reducir el consumo.
:::

Además, yo le agregaría una segunda instrucción verbal:

> "No me interesa el tamaño actual de los archivos bootstrap. Considera ese problema ya resuelto y enfoca la investigación exclusivamente en el origen de los cache-read masivos."

Eso evita que Zeus vuelva a perder tiempo analizando `MEMORY.md`, `SOUL.md` o `TOOLS.md`, porque los números que encontré en tu exportación apuntan mucho más al sistema de caché que al bootstrap en sí. 👍

---

**👤 Usuario** 14:03

esto me contestó, por lo que entiendo asi funciona y no hay mucho que hacer o si?:



[07-06-2026 13:50] Openclaw Fran: Aquí va el análisis completo del CSV de MiniMax.

───

📊 Informe de Consumo MiniMax — Período 29 May → 6 Jun 2026

1\. Resumen General



```
| Categoría             | Tokens  | % del Total |
| --------------------- | ------- | ----------- |
| cache-read            | 873.8M  | 74.6%       |
| chatcompletion input  | 251.5M  | 21.5%       |
| cache-create          | 44.5M   | 3.8%        |
| chatcompletion output | 0.7M    | 0.06%       |
| TTS (t2a-v2)          | 0.2M    | 0.02%       |
| Total                 | ~1,170M | 100%        |

```


Conclusión inmediata: El cache-read representa 3 de cada 4 tokens facturados.

───

2\. Por Qué el cache-read es Tan Alto

Mecanismo detectado en el código fuente de OpenClaw:

OpenClaw usa la API de MiniMax con formato anthropic-messages (anthropic-compatible). Esto activa el sistema de Prompt Caching automático:

1\. cache-create — Primera vez que se envía un contexto grande (system prompt = bootstrap files). Se "escribe" el caché.
2\. cache-read — En llamadas posteriores con el MISMO prefijo de contexto, se lee del caché en vez de reenviar todo.
3\. chatcompletion input — Solo los tokens nuevos (tu mensaje + resultados de tools).

El problema: Cada interacción reenvía el system prompt completo, que incluye los archivos bootstrap (`SOUL.md`, `MEMORY.md`, `AGENTS.md`, etc.). Desde el código fuente de OpenClaw:

bootstrap-files.ts → se cargan TODOS los archivos del workspace
anthropic-payload-policy.ts → se aplica cache\_control: ephemeral a:

• Cada bloque del system prompt (archivos bootstrap)
• El último mensaje del usuario
• Bloques de assistant messages

El resultado: Por cada llamada a la API:

• \~8-12K tokens de system prompt se leen del caché (cache-read)
• \~2-5K tokens nuevos de tu consulta (chatcompletion input)
• Relación típica: 3:1 a 5:1 cache-read vs input

───

3\. Las 5 Horas de Mayor Consumo de cache-read



```
| Fecha/Hora (UTC)  | cache-read | chatcompletion input | Ratio | Probable Causa                                        |
| ----------------- | ---------- | -------------------- | ----- | ----------------------------------------------------- |
| Jun 3 16:00-17:00 | 11,043,217 | 555,819              | 20:1  | 🔥 Sesión extremadamente larga + muchas interacciones |
| Jun 2 23:00-24:00 | 6,406,173  | 520,709              | 12:1  | 🔥 Sesión nocturna larga                              |
| Jun 5 18:00-19:00 | 3,968,063  | 217,954              | 18:1  | 🔥 Muchas llamadas con contexto similar               |
| Jun 6 00:00-01:00 | 2,769,536  | 142,440              | 19:1  | 🔥 Sesión nocturna                                    |
| Jun 3 22:00-23:00 | 2,207,611  | 309,360              | 7:1   | Tráfico normal                                        |

```


Ratios de 20:1 indican que por cada 1 token de consulta nueva, se están leyendo 20 tokens del caché. Esto pasa cuando:

• El system prompt es grande (bootstrap files)
• Hay muchas llamadas secuenciales en la misma sesión
• El caché se mantiene activo entre llamadas

───

4\. Causas Raíz Detectadas (por orden de impacto)



```
| # | Componente                         | Impacto Estimado       | Evidencia                                                                                                                  |
| --- | ---------------------------------- | ---------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| 1 | Bootstrap Files como System Prompt | ~60-70% del cache-read | Cada llamada envía ~8-12K tokens de system prompt que se leen del caché. Con ~87,400 llamadas en 7 días = ~874M cache-read |
```


[07-06-2026 13:50] Openclaw Fran: | 2 | Sesiones de Conversación Largas                     | \~15-20%                | Al acumular historial, el contexto crece y cada nueva interacción relee todo el historial previo del caché                   |
[07-06-2026 13:50] Openclaw Fran: | 3 | Agentes Múltiples (main, ventas1, cubicos, ventas2) | \~10-15%                | Cada agente tiene su propio contexto y sesiones, todos usando MiniMax M2.7                                                   |
\| 4 | memory-core dreaming habilitado                     | \~5%                    | El plugin memory-core con dreaming.enabled: true hace consolidación de memoria en background, generando llamadas adicionales |
\| 5 | Heartbeat cada 1 hora                               | \~3-5%                  | heartbeat.every: 1h genera \~24 llamadas/día aunque no haya actividad humana                                                  |
\| 6 | MiniMax M3-512k                                     | 3%                     | \~10M tokens (ver sección 5) - modelo de 512K contexto, usado ocasionalmente                                                  |
\| 7 | Cron jobs (nocturno cada 3am, follow-up semanal)    | \~2%                    | 0 3 \* \* \* y otros jobs cron generan llamadas automáticas                                                                     |
\| 8 | TTS (text-to-speech)                                | <0.1%                  | \~170K tokens en t2a-v2 - marginal                                                                                            |

───

5\. Modelo MiniMax M3-512k

También hay consumo del modelo M3-512k (ventana 512K tokens), probablemente para tareas que requieren mucho contexto:



```
| Fecha (UTC)       | Modelo  | Input     | Output |
| ----------------- | ------- | --------- | ------ |
| Jun 5 16:00-17:00 | M3-512k | 4,346,464 | 41,863 |
| Jun 4 13:00-14:00 | M3-512k | 1,917,860 | 25,911 |
| Jun 1 17:00-18:00 | M3-512k | 304,158   | 11,689 |
| Jun 1 15:00-16:00 | M3-512k | 746,106   | 7,786  |
| Total             |         | ~7.4M     | ~96K   |

```


Notar que las llamadas M3-512k usan una Secret Key vacía (distinta de coding\_plan), lo que sugiere que otro agente/proceso diferente está usando ese modelo.

───

6\. Por Qué la Optimización del Bootstrap NO Resolvió el Problema

Redujeron los archivos bootstrap de \~30K chars a \~5K chars (\~75% menos). Pero el cache-read sigue siendo masivo porque:

1\. Cada llamada a la API — aunque el system prompt sea más chico — sigue generando un cache-read de ese contenido.
2\. El número de llamadas no se redujo — siguen siendo \~500+ llamadas/día.
3\. La relación cache-read/input de 3:1 a 20:1 indica que el historial de conversación acumulado en cada sesión es el verdadero driver del cache-read, no solo el bootstrap.
4\. Si tienes sesiones con 50+ intercambios, cada intercambio adicional tiene que leer los 49 anteriores del caché.

───

7\. Recomendaciones (sin modificar nada, solo informativas)



```
| Prioridad  | Acción                                                                                                                                                         |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 🔴 Crítica | Verificar el contexto del comando /reset — Si NO se usa /reset entre sesiones, el historial se acumula y cada llamada relee todo el historial previo del caché |
| 🔴 Crítica | Revisar sesiones nocturnas — Entre 00:00-06:00 UTC hay picos de cache-read (sesiones nocturnas de investigación o cron jobs) que leen contexto masivamente     |
| 🟡 Alta    | Deshabilitar memory-core dreaming si no se usa activamente — Evita llamadas en background para consolidación de memoria                                        |
| 🟡 Alta    | Evaluar si el M3-512k es necesario — Ese modelo cuesta más y consume contextos enormes                                                                         |
```


[07-06-2026 13:50] Openclaw Fran: | 🟢 Media   | Reducir frecuencia de heartbeat de 1h a 4h si no necesitas supervisión activa                                                                                  |
[07-06-2026 13:50] Openclaw Fran: | 🟢 Media   | Usar /reset entre tareas no relacionadas para limpiar el historial y evitar relectura de contexto antiguo                                                      |
\| 🟢 Media   | Consolidar agentes — Si ventas1, ventas2 y cubicos no requieren MiniMax, podrían usar modelos locales (Ollama, LM Studio) sin costo                            |

───

Resumen Ejecutivo

El 75% del consumo son lecturas de caché. No es un error ni un bucle — es cómo funciona el prompt caching de la API Anthropic que usa MiniMax. Cada vez que interactúas, el sistema prompt completo se lee del caché. Con \~500+ llamadas al día durante 7 días, los 874M de cache-read son esperables.

Para reducir el consumo real hay que atacar el número de llamadas o el tamaño del contexto por llamada — no solo el tamaño del bootstrap. Las sesiones largas sin /reset son el factor dominante.

---

**🤖 ChatGPT** 14:03

La verdad es que el análisis de Zeus me parece bastante bueno, pero hay una conclusión con la que **no estoy completamente de acuerdo**:

> "Los 874M de cache-read son esperables."

Yo diría:

> "Los cache-read son esperables. El volumen de 874M no necesariamente lo es."

Hay una diferencia importante.

---

## Lo que sí creo que está correcto

Que MiniMax está funcionando parecido a Anthropic Prompt Caching.

Es decir:

```text
System Prompt
↓
Se cachea una vez
↓
Se reutiliza muchas veces
```

Eso explica perfectamente por qué tienes:

```text
cache-create: 44M
cache-read: 874M
```

La proporción tiene sentido.

---

## Lo que yo cuestionaría

Esta parte:

```text
~500 llamadas por día
```

Porque hagamos números.

Si tienes:

```text
874M cache-read
```

en 7 días:

```text
≈125M cache-read diarios
```

Si realmente fueran:

```text
500 llamadas/día
```

entonces cada llamada estaría leyendo:

```text
125.000.000 / 500
≈250.000 tokens
```

por llamada.

Y eso me parece enorme para una cotización típica.

---

## Lo que me preocupa más

Esto:

> memory-core dreaming enabled

Si Zeus acertó y tienes:

```yaml
dreaming:
  enabled: true
```

yo lo revisaría primero.

Porque un proceso de consolidación de memoria puede hacer:

```text
Leer memoria
↓
Resumir
↓
Actualizar
↓
Volver a leer
```

sin que tú estés trabajando.

Y además ocurre en segundo plano.

---

## Lo segundo que revisaría

Heartbeat.

Si realmente tienes:

```yaml
heartbeat:
  every: 1h
```

con varios agentes:

```text
Zeus
Ventas1
Ventas2
Cubicos
Nomos
```

entonces podrías estar generando:

```text
5 agentes
× 24 horas
= 120 activaciones diarias
```

aunque nadie escriba nada.

---

## Lo tercero

Esta frase me parece la más importante de todo el informe:

> "Las sesiones largas sin /reset son el factor dominante."

Eso sí me lo creo completamente.

Porque tú mismo me has contado conversaciones donde:

```text
Cotización
↓
Corrección
↓
Nueva versión
↓
Correo
↓
Informe
↓
Nueva corrección
```

y todo ocurre en la misma sesión.

Si OpenClaw mantiene 50, 100 o 200 mensajes acumulados, el contexto crece brutalmente.

---

## Mi recomendación práctica

Antes de tocar código:

### Experimento A

Haz una cotización completa.

Anota:

```text
Consumo inicial
↓
Cotización
↓
Consumo final
```

### Experimento B

Haz:

```text
/reset
```

y luego una cotización nueva.

Si el consumo baja mucho:

```text
150.000 tokens
↓
30.000 tokens
```

ya encontraste un culpable importante.

---

## Si fuera mi servidor

Yo probaría en este orden:

1. Verificar si `memory-core dreaming` está activo.
2. Verificar heartbeat de 1h.
3. Revisar cron jobs nocturnos.
4. Medir una cotización con sesión limpia (`/reset`).
5. Medir una cotización con sesión de 50+ mensajes.
6. Mover agentes secundarios (ventas1, ventas2, cubicos) a DeepSeek Flash o Nemotron.

Porque viendo tus números, tengo la impresión de que **Zeus principal no es el único que está consumiendo tokens**. Hay indicios de procesos automáticos trabajando en segundo plano, especialmente por los picos horarios que aparecen incluso fuera de horas normales de uso.

Y si la prueba de la Jetson muestra un consumo razonable para una cotización aislada, eso reforzaría aún más la teoría de que el problema está en la acumulación de contexto y procesos automáticos, no en la cotización en sí. 👍

---

**👤 Usuario** 14:10

el problema al parecer es solo con minimax, por que le dia viernes cuando me quedé sin tokens al medio dia, me pasé a deepseek y realicé un montos de cotizaciones y otras cosas, quisas deepseek no lee el caché en cada llamado

---

**🤖 ChatGPT** 14:09

Eso encaja perfectamente con la evidencia que has encontrado.

Fíjate que el viernes hiciste un experimento involuntario bastante bueno:

```text
MiniMax
↓
Sin tokens al mediodía

Cambio a DeepSeek
↓
Muchas cotizaciones
↓
Sin problema aparente
```

Si el problema fuera:

- MEMORY.md
- SOUL.md
- cantidad de cotizaciones
- OpenClaw en sí

entonces DeepSeek también debería haberse disparado.

Pero no ocurrió.

---

Lo que sospecho es que hay una diferencia fundamental en cómo OpenClaw está integrando cada proveedor.

### Caso MiniMax

Según el informe:

```text
cache-create
cache-read
anthropic-compatible
cache_control
```

Todo apunta a que OpenClaw está usando el modo compatible con Anthropic y aprovechando Prompt Caching.

Entonces una conversación podría verse así:

```text
System Prompt
10.000 tokens
↓
cache-create

Mensaje 1
↓
cache-read 10.000

Mensaje 2
↓
cache-read 10.000

Mensaje 3
↓
cache-read 10.000
```

Y MiniMax contabiliza esos cache-read.

---

### Caso DeepSeek

Es posible que:

```text
OpenAI compatible API
```

simplemente reciba:

```text
Prompt completo
↓
Respuesta
```

sin exponer métricas separadas de caché.

O incluso que DeepSeek no facture de la misma forma.

---

### Hay una prueba muy simple

Haz exactamente la misma tarea:

```text
Crear cotización completa
```

con:

- MiniMax
- DeepSeek

Y compara:

- tokens consumidos
- costo
- tiempo

Si DeepSeek consume muchísimo menos, ya tienes la respuesta práctica:

> El cuello de botella no es OpenClaw, es la combinación OpenClaw + Prompt Caching de MiniMax.

---

### Hay otro detalle que me llamó la atención

Tu CSV mostraba:

```text
chatcompletion input
251M

cache-read
874M
```

Eso significa que por cada token nuevo que escribes:

```text
1 token nuevo
↓
3,5 tokens cacheados leídos
```

aproximadamente.

Esa relación es enorme.

Si DeepSeek no tiene ese mecanismo, o no lo factura igual, automáticamente parecerá mucho más eficiente para agentes conversacionales largos.

---

### Si fuera mi instalación

Yo probaría algo así:

| Tarea | Modelo |
|---------|---------|
| Conversación diaria | DeepSeek Flash |
| Cotizaciones normales | DeepSeek Flash |
| Cubicaciones | DeepSeek Flash |
| Agentes secundarios | DeepSeek Flash |
| Documentos complejos | Nemotron 120B |
| Casos especiales | MiniMax |

Y dejaría MiniMax casi como un "modelo premium".

Porque viendo tus estadísticas:

```text
1.17 billones de tokens
```

es evidente que usar MiniMax como modelo principal para un agente que trabaja todo el día ya no es tan viable como cuando cobraban por llamadas API.

Lo más interesante ahora será tu prueba en la Jetson. Si haces una cotización con MiniMax y otra idéntica con DeepSeek, tendrás una comparación directa y podremos ver si la diferencia es realmente tan grande como parece. 👍

---

**👤 Usuario** 14:12

este es el consumo de deepseek

---

**🤖 ChatGPT** 14:11

Eso es muy revelador.

Comparando ambos mundos:

### MiniMax (7 días)

```text
118.5 millones de tokens
```

y según tu exportación:

```text
874 millones = cache-read
251 millones = input real
```

Total:

```text
≈1.17 billones de tokens contabilizados
```

---

### DeepSeek (mes completo)

Según tu captura:

```text
deepseek-v4-flash
66.892.766 tokens

deepseek-v4-pro
1.092.643 tokens
```

Total:

```text
≈68 millones de tokens
```

y además:

```text
Gasto mensual: USD 1,01
```

---

## Lo que me llama la atención

68 millones de tokens para todo el mes de DeepSeek es menos que:

```text
1 día bueno de MiniMax
```

según los números que mostraste antes.

Eso es una diferencia demasiado grande para explicarse únicamente por la eficiencia del modelo.

---

## Mi hipótesis actual

Creo que estás comparando dos sistemas de contabilización distintos:

### MiniMax

Contabiliza:

```text
Input
+
Output
+
Cache Create
+
Cache Read
```

Por eso ves:

```text
1.17B tokens
```

aunque gran parte son lecturas de contexto cacheado.

---

### DeepSeek

Probablemente contabiliza sólo:

```text
Input
+
Output
```

y el cache interno no aparece o no se factura igual.

Por eso ves:

```text
68M tokens
```

para una carga de trabajo que aparentemente es similar.

---

## Lo importante para ti

Desde un punto de vista práctico da lo mismo quién tiene razón técnicamente.

Lo que importa es:

```text
MiniMax
↓
Te quedas sin cuota

DeepSeek
↓
No te quedas sin cuota
```

Y eso ya es una métrica de negocio.

---

## Lo que yo probaría

Ahora que tienes la Jetson funcionando:

1. Poner DeepSeek Flash como modelo principal de Zeus.
2. Dejar Nemotron 120B como fallback inteligente.
3. Reservar MiniMax para tareas específicas.

Por ejemplo:

```text
Zeus diario
→ DeepSeek Flash

Análisis complejos
→ Nemotron 120B

Documentos enormes
→ MiniMax
```

---

## Hay otro dato interesante

En DeepSeek veo:

```text
805 requests
66.8M tokens
```

Eso da un promedio aproximado de:

```text
≈83.000 tokens por request
```

Lo cual es totalmente compatible con un agente tipo OpenClaw que mantiene contexto y usa herramientas.

No veo nada anormal ahí.

En cambio, en MiniMax los ratios de `cache-read` de 20:1 que encontraste sí me parecen extraordinariamente altos para un uso normal.

---

Mi impresión después de ver ambos paneles es que **no estás enfrentando un problema de OpenClaw**, sino un cambio de modelo comercial de MiniMax que dejó de ser compatible con el patrón de uso que tiene Zeus.

Cuando cobraban por llamadas API, Zeus era perfecto para MiniMax.

Cuando pasaron a una bolsa de tokens que además contabiliza agresivamente el `cache-read`, Zeus se convirtió en un consumidor masivo de cuota aunque su comportamiento no haya cambiado demasiado.

Por eso tu experiencia práctica del viernes ("me quedé sin MiniMax y seguí trabajando todo el día con DeepSeek") es probablemente el dato más valioso de toda la investigación. 👍

---

**👤 Usuario** 14:19

y como te digo el viernes hice bastantes cosas con minimax y según el grafico gasté 0,1 usd

---

**🤖 ChatGPT** 14:19

Y ese dato es justamente el que me hace pensar que hay algo que no cuadra en la interpretación de los números.

Porque si el viernes:

- Te quedaste sin MiniMax al mediodía.
- Te cambiaste a DeepSeek.
- Hiciste varias cotizaciones.
- Hiciste otras tareas.
- Y DeepSeek sólo gastó **USD 0,10** aproximadamente.

Entonces estamos viendo dos posibilidades:

### Opción A: DeepSeek es absurdamente más barato

Puede ser parcialmente cierto, pero no explica todo.

---

### Opción B: MiniMax está contabilizando tokens de una forma muy distinta

Y esta opción me parece más probable.

Fíjate:

Según tu panel de DeepSeek:

- ~67 millones de tokens en Flash.
- ~1 millón en Pro.
- Total ~68 millones.
- Gasto mensual ~USD 1.

Eso da un costo extremadamente bajo para la carga de trabajo que describes.

---

Mientras que MiniMax te muestra:

```text
1.17 billones de tokens
```

pero gran parte son:

```text
cache-read
```

que no son texto nuevo generado ni enviado por ti.

Por eso me pregunto algo:

### ¿La cuota de MiniMax se agota por tokens facturados o por tokens contabilizados?

Porque son cosas distintas.

Si MiniMax está descontando los `cache-read` de tu bolsa mensual, entonces efectivamente Zeus está condenado a gastar la cuota rápidamente.

Si en cambio sólo los muestra en estadísticas y la cuota se basa en otro cálculo, habría que revisar.

---

### Hay una prueba que puede sacarnos de dudas

Ahora que estás nuevamente al **1% usado**:

Haz una única cotización completa con MiniMax.

Y anota:

```text
Antes: 1%

Después: ?
```

Si una sola cotización mueve el porcentaje de forma visible:

```text
1% → 2%
```

entonces el problema es real y está afectando directamente la cuota.

Si sigue:

```text
1% → 1%
```

entonces quizás el agotamiento vino por acumulación de varios días, agentes secundarios o procesos automáticos.

---

### Mi impresión actual

Con todo lo que has mostrado:

- Bootstrap optimizado.
- DeepSeek prácticamente gratis.
- Consumo gigantesco de cache-read en MiniMax.
- Cambio reciente de MiniMax desde "llamadas API" a "bolsa de tokens".

Yo creo que el cambio de política de MiniMax es el origen del problema.

Zeus fue diseñado en una época donde:

```text
Muchas llamadas = sin problema
```

Y ahora MiniMax parece cobrar por cada trozo de contexto reutilizado.

Eso castiga muchísimo a agentes persistentes como Zeus, que justamente viven de mantener contexto, memoria y conversaciones largas.

Por eso me interesa mucho el resultado de tu prueba actual en la Jetson. Una sola cotización nos puede dar una estimación bastante buena del costo real por tarea y dejar de especular. 👍

---

**👤 Usuario** 14:26

[07-06-2026 14:23] Openclaw Fran: Buena pregunta. Vamos al detalle del caché.

Análisis del cache-read en el CSV

Efectivamente, el cache-read domina. Pero hay que entender cómo funciona para saber si es problema o no.

Cómo Opera el Caché de MiniMax

OpenClaw usa el formato anthropic-messages para hablar con MiniMax. Esto activa el Prompt Caching automático:

[System Prompt] ← se cachea completo (bootstrap files)
[Historial conversación] ← se cachea parcialmente
[Mensaje nuevo] ← input normal

En cada llamada a la API:

• cache-read = los tokens que coinciden con el caché (system prompt + historial previo)
• chatcompletion input = los tokens NUEVOS que no están en caché (tu mensaje + tool results)
• cache-create = cuando el contexto cambia y hay que actualizar el caché

El Ciclo Típico (horas reales de tus datos)

Hora        cache-create  cache-read    chatcompletion input  Ratio
────────────────────────────────────────────────────────────────────
Jun 3 16:00    805        11,043,217        555,819          20:1
Jun 3 17:00   24,119       1,111,163        190,725           6:1
Jun 3 22:00   55,140       2,207,611        309,360           7:1
Jun 5 18:00    0          3,968,063        217,954          18:1

Por Qué el Ratio Varía Tanto

Ratio 20:1 (Jun 3 16:00, Jun 5 18:00):

• El caché tiene \~20K tokens (system prompt + conversación larga acumulada)
• Por cada 1 token nuevo, se leen 20 del caché
• Esto pasa en sesiones largas sin /reset donde el historial se acumula

Ratio 6:1 (Jun 3 17:00):

• El caché tiene \~6K tokens (solo system prompt, conversación corta)
• Más normal para una sesión nueva

Los Números Reales

| Métrica                 | Valor                                         |
| ----------------------- | --------------------------------------------- |
| cache-create total      | 44.5M tokens (escrituras)                     |
| cache-read total        | 873.8M tokens (lecturas)                      |
| Escritura promedio      | \~20K tokens por batch (bootstrap)            |
| Lectura por hora típica | \~500K - 11M tokens                           |
| Eficiencia de caché     | 19.6:1 (por cada token escrito, se leen \~20) |

¿Es Esto un Problema o es Normal?

Depende del modelo de facturación de MiniMax:

Según tu openclaw\.json:

| Tipo          | Precio por 1M tokens  |
| ------------- | --------------------- |
| Input regular | $0.30                 |
| Output        | $1.20                 |
| cache-read    | $0.06 ← 5x más barato |
| cache-write   | $0.375                |

Sin caché: 251.5M input × $0.30 = $75.45
Con caché: 251.5M input × $0.30 + 873.8M cache-read × $0.06 = $75.45 + $52.43 = $127.88

Pero sin caché sería peor: Si no existiera el caché, los 873.8M cache-read se facturarían como input regular:
→ 873.8M + 251.5M = 1,125.3M × $0.30 = $337.59

Así que el caché te está ahorrando \~$210 semanales.

El Verdadero Problema

El problema de fondo NO es el cache-read. El problema es:

1. Se están haciendo \~500+ llamadas/día a la API de MiniMax
2. Cada llamada lleva el system prompt completo aunque no cambie
3. El caché expira cada 1 hora (ephemeral), así que el ciclo cache-create → cache-read se reinicia constantemente

Patrón Sospechoso Detectado

Revisando el CSV, hay cache-read incluso en horas sin actividad humana (00:00-06:00 UTC = 20:00-02:00 Chile):

Jun 6 00:00-01:00   cache-read 2,769,536 → sesión nocturna
Jun 3 00:00-06:00   cache-read continuo → \~5.8M en 6 horas
Jun 2 00:00-03:00   cache-read continuo → \~7.9M en 3 horas

Esto indica que los cron jobs nocturnos y el heartbeat están generando llamadas que releen el mismo caché una y otra vez sin nuevo input humano significativo.

Ranking de Componentes que Disparan cache-read
[07-06-2026 14:23] Openclaw Fran: | # | Componente | cache-read generado | Motivo |
\| --- | ---------- | ------------------- | ------ |
[07-06-2026 14:23] Openclaw Fran: | 1 | Sesiones de conversación sin reset           | \~50%                | Cada intercambio relee todo el historial previo del caché |
\| 2 | Heartbeat cada 1 hora                        | \~20%                | \~24 llamadas/día aunque no haya nadie conversando         |
\| 3 | Cron jobs nocturnos (3am, follow-up)         | \~15%                | Procesan con contexto histórico completo                  |
\| 4 | Agentes secundarios (ventas1, cubicos, etc.) | \~10%                | Cada uno tiene su propia sesión y contexto                |
\| 5 | memory-core dreaming                         | \~5%                 | Consolidación de memoria en background                    |

Resumen

¿El cache-read es el problema? No exactamente. Es el síntoma de que:

1. Se llama a la API muchas veces
2. Cada llamada lleva contexto completo (aunque no cambie)
3. El caché expira cada hora y hay que recargarlo

Lo que realmente hay que reducir es el número de llamadas a la API, no el tamaño del caché. El caché de hecho te está ahorrando dinero (\~$210/semana vs no tenerlo).

---

**🤖 ChatGPT** 14:25

Ahora sí estamos llegando a una explicación mucho más sólida.

Y fíjate que el propio análisis de Zeus contiene una pista importante:

> "El caché te está ahorrando dinero."

Eso es técnicamente correcto **si pagas por uso ($/token)**.

Pero tu problema real no es el costo en dólares.

Tu problema es:

> **Te quedas sin cuota del plan.**

Son dos cosas distintas.

---

## Lo que yo no puedo verificar

Zeus está asumiendo que:

```text
cache-read = tokens baratos
```

porque encontró una tabla de precios.

Pero tu experiencia real es:

```text
Viernes
↓
100% cuota agotada
↓
Sin acceso
```

Entonces la pregunta crítica es:

### ¿La cuota mensual considera cache-read?

Si la respuesta es sí:

```text
874M cache-read
+
251M input
=
1.125B tokens consumidos
```

Entonces todo encaja.

---

## Lo que más me llamó la atención

Esto:

```text
Heartbeat cada 1 hora
≈ 20%
```

y

```text
Cron jobs
≈ 15%
```

y

```text
Memory dreaming
≈ 5%
```

Sumados:

```text
40% del consumo
```

sin intervención humana directa.

Si la estimación es correcta, es enorme.

---

## Hagamos un ejercicio rápido

Supongamos que Zeus está cerca de la realidad:

```text
500 llamadas/día
```

Durante una semana:

```text
3500 llamadas
```

Si cada llamada relee:

```text
20.000 tokens
```

ya tienes:

```text
70 millones de tokens
```

Y eso sin contar agentes secundarios.

---

## Lo que yo haría en tu lugar

No tocaría todavía:

- bootstrap
- prompts
- agentes

Porque ya optimizaste eso.

Atacaría primero lo que parece más fácil de medir.

### Paso 1

Deshabilitar temporalmente:

```yaml
memory-core dreaming
```

durante 2 o 3 días.

---

### Paso 2

Cambiar:

```yaml
heartbeat: 1h
```

a algo como:

```yaml
heartbeat: 6h
```

o incluso apagarlo para una prueba.

---

### Paso 3

Verificar cron jobs.

Especialmente porque Zeus encontró actividad:

```text
00:00–06:00 UTC
```

cuando probablemente no estabas trabajando.

---

### Paso 4

Usar DeepSeek como modelo principal durante una semana.

No por calidad.

No por velocidad.

Sólo para medir.

---

## Lo más interesante

Hay algo que sigue sin convencerme del todo.

Tus números muestran:

```text
MiniMax
≈ 1.17B tokens
```

vs

```text
DeepSeek
≈ 68M tokens
```

La diferencia es de casi:

```text
17 veces
```

Eso es demasiado.

Ni siquiera explicando el cache-read.

Por eso sigo sospechando que MiniMax y DeepSeek están reportando cosas distintas.

Es muy posible que DeepSeek:

```text
No contabilice cache interno
```

o que simplemente no tenga un mecanismo equivalente expuesto al usuario.

---

## Mi conclusión

Después de todo lo que has investigado, ya no creo que tengas un "bug" grave en OpenClaw.

Creo que tienes una combinación de:

1. Cambio del modelo comercial de MiniMax.
2. Prompt caching contabilizado dentro de la cuota.
3. Conversaciones largas.
4. Procesos automáticos (heartbeat, cron, dreaming).
5. Varios agentes compartiendo el mismo proveedor.

Y eso convirtió una arquitectura que funcionaba perfecto con "llamadas API ilimitadas" en una arquitectura que consume tokens constantemente.

La prueba más valiosa ahora sería muy simple:

**Durante 3 días usa sólo DeepSeek Flash como modelo principal y deja MiniMax completamente apagado.**

Si sigues trabajando normal y gastas centavos, ya tienes una respuesta práctica aunque nunca llegues a determinar el porcentaje exacto de culpa de cada componente. 👍

---

**👤 Usuario** 14:28

la diferencia entre minimax y deepseek es que solo uso deepseek para cosas puntuales o como fallback

---

**🤖 ChatGPT** 14:27

Ah, eso cambia bastante la interpretación.

Si DeepSeek sólo se usa como:

```text
Fallback
+
Consultas puntuales
```

entonces no podemos compararlo directamente con MiniMax.

Porque en la práctica tienes algo parecido a:

```text
MiniMax
90-95% de la carga

DeepSeek
5-10% de la carga
```

Y eso explicaría perfectamente por qué ves:

```text
MiniMax
1.17B tokens

DeepSeek
68M tokens
```

---

De hecho, hay un dato que me llamó la atención en tu captura de DeepSeek:

```text
805 requests
66.8M tokens
```

Eso son aproximadamente:

```text
83.000 tokens por request
```

No es un consumo especialmente bajo.

Si extrapolamos eso a miles de solicitudes como las que hace Zeus en una semana, DeepSeek también podría terminar consumiendo cientos de millones de tokens.

---

Lo que sí aprendimos de toda esta investigación es algo muy útil:

### El bootstrap ya no es el villano principal

Antes tenías:

```text
MEMORY.md enorme
SOUL.md enorme
TOOLS.md enorme
```

Eso sí era un problema.

Ahora ya no parece ser el cuello de botella.

---

### El verdadero costo parece estar en la frecuencia

Todo apunta a:

```text
Muchas llamadas
+
Conversaciones largas
+
Agentes múltiples
+
Procesos automáticos
```

más que a:

```text
Prompt demasiado grande
```

---

### Hay una prueba que yo haría

Durante un día laboral normal:

1. Desactiva temporalmente:
   - heartbeat
   - dreaming
   - cron jobs

2. Usa MiniMax normalmente.

3. Exporta el consumo de ese día.

Si el consumo cae drásticamente, ya sabes que los procesos automáticos están aportando mucho.

Si el consumo apenas cambia, entonces el responsable principal eres tú... o mejor dicho, la carga de trabajo real de Zeus.

---

### Otra cosa que me genera curiosidad

Cuando dices:

> "me quedé sin tokens al mediodía"

¿Eso ocurrió después de varios días acumulados de uso o literalmente empezaste el día con la cuota renovada y la agotaste en unas pocas horas?

Porque esas son situaciones muy distintas:

**Caso A**

```text
Lunes a viernes acumulado
↓
Viernes mediodía
↓
0 tokens
```

Eso podría ser normal.

**Caso B**

```text
Cuota recién renovada
↓
4 horas de trabajo
↓
0 tokens
```

Eso sí indicaría un consumo desproporcionado o algún proceso fuera de control.

Por todo lo que has mostrado, empiezo a pensar que la respuesta no es "MiniMax está roto", sino más bien que Zeus fue diseñado cuando MiniMax cobraba por llamadas y ahora está pagando el precio de una arquitectura muy conversacional en un sistema basado en tokens. La buena noticia es que ya encontraste varias palancas (dreaming, heartbeat, cron, resets y modelos alternativos) para reducir bastante el impacto sin rediseñar todo el ecosistema. 👍

---

**👤 Usuario** 07:48

Estaba pensando comprar un mac mini m4 16gb para usarlo con el nuevo gemma4 12b pero será realmente capaz de mover mi ecosistema que ya utilizo con api externa? La idea es cambiarme a local o usar mínimamente el plan de minimax para no agotarlo

---

**🤖 ChatGPT** 07:48

Francamente, para tu caso **sí lo consideraría seriamente**, pero no compraría el Mac Mini pensando que un **Gemma 3/4 12B local va a reemplazar completamente a MiniMax**. Lo compraría pensando que va a absorber el **70-90% de las tareas rutinarias** de Zeus.

Por lo que me has contado de tu ecosistema:

- Zeus coordina cotizaciones.
- Busca correlativos.
- Consulta UF.
- Genera correos.
- Redacta propuestas.
- Maneja agentes especializados (Nomos, ventas, cubicaciones).
- Usa herramientas externas.
- Hace preguntas de confirmación.

La mayoría de eso **no requiere un modelo gigante**.

---

## Lo que un Mac Mini M4 16GB puede mover hoy

Sin problemas:

- Gemma 3 12B Q4/Q5
- Qwen 3 14B Q4
- Llama 3.1 8B
- DeepSeek-R1 Distill 14B
- Mistral Small 24B en cuantización agresiva

Con velocidades bastante cómodas para uso agente.

Para flujos tipo:

```text
Usuario
↓
Buscar correlativo
↓
Confirmar
↓
Buscar UF
↓
Confirmar
↓
Generar borrador
```

va sobrado.

---

## Donde veo el verdadero beneficio

Actualmente Zeus hace algo así:

```text
Todo
↓
MiniMax
↓
Consume cuota
```

Con un Mac Mini podrías hacer:

```text
80% local
↓
Gemma/Qwen

20% nube
↓
MiniMax/Nemotron
```

Por ejemplo:

### Local

- Clasificación de tareas.
- Selección de herramientas.
- Confirmaciones.
- Correos simples.
- Seguimiento comercial.
- Consultas de memoria.
- Orquestación de agentes.

### Nube

- Propuestas muy largas.
- Licitaciones complejas.
- Informes extensos.
- Análisis de documentos grandes.

---

## Lo que me preocupa del M4 16GB

No el procesador.

La RAM.

Porque:

```text
M4
✓ Excelente

16GB
⚠ Justo para el futuro
```

Si me preguntas hoy:

### Opción A

```text
Mac Mini M4
16GB
```

### Opción B

```text
Mac Mini M4
24GB
```

Yo intentaría llegar a 24GB.

La RAM en Apple Silicon no se puede ampliar después.

Y los modelos locales están creciendo rápidamente.

---

## Comparándolo con tu Jetson

La diferencia es enorme.

Un M4 puede ejecutar modelos que una Jetson simplemente no mueve de forma práctica.

Para que te hagas una idea:

| Equipo | Gemma 12B |
|----------|----------|
| Jetson | Muy limitado |
| HP Victus RTX 2050 | Aceptable |
| Mac Mini M4 16GB | Muy cómodo |
| Mac Mini M4 24GB | Excelente |

---

## Lo que yo haría en tu situación

Antes de comprar:

Durante una semana mide:

```text
Cuántas llamadas hace Zeus al día
```

y clasifícalas.

Por ejemplo:

| Tipo | % |
|--------|----:|
| Confirmaciones | 30% |
| Correos | 20% |
| Cotizaciones | 25% |
| Consultas | 15% |
| Documentos complejos | 10% |

Si resulta que el 80% son tareas simples, entonces un Mac Mini local te dará un retorno enorme porque dejarás de quemar tokens de MiniMax en trabajo rutinario.

---

Mi impresión, conociendo cómo usas Zeus y los agentes de IEnlace, es que un **Mac Mini M4 con 24GB** podría convertirse en tu servidor principal de IA local y dejar a MiniMax como respaldo para casos complejos. En cambio, el **M4 de 16GB funcionará**, pero probablemente dentro de uno o dos años vas a desear haber comprado más memoria. 👍

---
