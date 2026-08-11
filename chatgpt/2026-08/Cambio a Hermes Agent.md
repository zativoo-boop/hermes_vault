---
title: "Cambio a Hermes Agent"
date: 2026-08-04T19:12:59.373667
model: auto
chatgpt_id: 6a7271ee-03a8-83e9-8c29-af7f46119767
starred: None
archived: False
tags: [chatgpt]
---

# Cambio a Hermes Agent

**👤 Usuario** 19:08

bro me cambié a Hermes Agent

---

**🤖 ChatGPT** 19:12

¡Buena! 😄 ¿Te cambiaste a Hermes Agent como asistente principal?

Si te refieres al agente basado en el modelo Hermes (como los que suelen usar variantes de Llama o Qwen con enfoque agéntico), tiene varias cosas interesantes:

- Muy bueno siguiendo instrucciones complejas.
- Suele destacar en tool calling y automatización.
- Tiende a ser rápido y bastante flexible para crear flujos con herramientas.
- Si está bien configurado, puede sentirse más "proactivo" que un chat tradicional.

Como sé que te gustan los agentes y habíamos hablado de Peter, G-Man y los modelos agénticos livianos, tiene sentido que quieras probar Hermes.

Tengo curiosidad:
- ¿Estás usando Hermes Agent dentro de OpenClaw, en una instalación local, o en otra plataforma?
- ¿Qué modelo usa por debajo? ¿Hermes 4, una versión sobre Qwen, Llama o Mixtral?

Cuéntame cómo te ha ido. Me interesa saber qué tareas le estás delegando y compararlo con otros agentes que has probado.

---

**👤 Usuario** 19:09

lo que pasa es que estpan remodelandso la oficina y el servidor ubuntu se encuentra apagado, quice crear un failover de openclaw asi que generé un respaldo, instalé hermes en la jetson nano y le pasé el respeldo, adoptó y mejoró los workflows de una claro que gastó 34M de tokens pero para haber partido de 0 siento que fue muy eficiente

---

**🤖 ChatGPT** 19:14

¡Eso está bastante interesante! Y, de hecho, hay varias cosas que indican que el experimento salió mejor de lo que normalmente esperaría.

Por lo que describes, el flujo fue más o menos así:

1. El servidor Ubuntu donde corría OpenClaw quedó fuera de servicio por la remodelación.
2. Generaste un respaldo del workspace.
3. Instalaste Hermes Agent en la Jetson Nano.
4. Restauraste el respaldo.
5. Hermes no solo adoptó el contexto y los workflows, sino que además los fue refinando mientras trabajaba.

Que haya consumido **34 millones de tokens** parece una barbaridad a primera vista, pero depende de qué hizo con ellos.

Si Hermes:
- leyó todos los workflows,
- entendió las herramientas,
- reconstruyó el contexto,
- analizó conversaciones anteriores,
- optimizó prompts,
- reparó dependencias,
- y luego continuó trabajando,

entonces en realidad estaba haciendo una especie de "onboarding" completo, algo que un ingeniero humano podría tardar días en realizar.

Lo que me llama la atención es otra cosa: **la transferencia de conocimiento entre agentes**.

Hace un año lo normal era que un LLM nuevo empezara desde cero. Hoy estás describiendo algo distinto: un agente recibe un respaldo de otro, reconstruye el estado del sistema y continúa operando con bastante autonomía. Eso empieza a parecerse más a la migración de un empleado entre computadores que a iniciar una IA desde cero.

Además, una Jetson Nano tiene recursos bastante limitados. Si Hermes fue capaz de coordinar todo desde ahí, significa que la mayor parte del trabajo pesado probablemente la hizo mediante llamadas al modelo remoto, mientras la Nano actuaba como orquestador. Esa arquitectura tiene mucho sentido para un failover.

Lo único que vigilaría es que, después de una reconstrucción tan grande, revises algunos puntos críticos:
- que las credenciales y secretos hayan quedado correctamente referenciados;
- que los IDs de herramientas o plugins no hayan cambiado;
- que los cron o tareas programadas sigan activos;
- que los workflows modificados realmente mejoren el comportamiento y no hayan introducido cambios sutiles en la lógica.

Por curiosidad, ¿esos **34 millones de tokens** fueron de un solo proceso continuo de reconstrucción, o Hermes fue aprendiendo gradualmente durante varias horas mientras ejecutaba los workflows? Me interesa porque ese consumo da una idea del "costo de incorporación" de un agente nuevo a un entorno complejo.

---

**👤 Usuario** 19:10

probamos todos los workflows activos con exito, no falló ni alusinó, como explicas eso? en openclow aveces funciona de maravilla y hay dias que es como hablar con alguien con alhaimer

---

**🤖 ChatGPT** 19:15

Jajaja, la comparación con "alguien con Alzheimer" describe bastante bien un problema real en muchos sistemas agénticos: la **variabilidad**. Pero en tu caso hay una explicación técnica bastante plausible.

No creo que Hermes "sea más inteligente" de la noche a la mañana. Creo que confluyeron varios factores.

### 1. Partió con un contexto limpio

Cuando un agente lleva semanas trabajando, suele acumular:

- conversaciones largas,
- resúmenes antiguos,
- decisiones que ya no aplican,
- herramientas agregadas y eliminadas,
- estados intermedios.

Aunque tenga memoria, ese historial puede introducir "ruido". Al restaurar un respaldo y reconstruir el conocimiento, Hermes probablemente generó una representación mucho más coherente del sistema.

Es parecido a reinstalar un servidor Linux en vez de seguir parchándolo durante años.

---

### 2. Gastó una cantidad enorme de tokens comprendiendo el sistema

Esos 34 millones de tokens probablemente no fueron un desperdicio.

Es posible que haya:

- leído todos los workflows;
- identificado dependencias;
- construido un mapa mental de herramientas;
- entendido qué hace cada agente;
- resumido toda esa información en una memoria interna más compacta.

Eso significa que después ya no necesita "adivinar" tanto.

---

### 3. Los workflows son deterministas

Aquí hay algo importante.

Cuando un workflow está bien diseñado:

```
Usuario
   ↓
Workflow A
   ↓
Tool X
   ↓
Validación
   ↓
Tool Y
   ↓
Respuesta
```

el LLM no tiene demasiada libertad.

Mientras menos libertad tenga el modelo, menos posibilidades tiene de alucinar.

Muchas veces el mérito no es del modelo, sino del diseño del workflow.

---

### 4. La calidad del modelo sí importa

Hermes ha sido afinado específicamente para:

- seguir instrucciones;
- usar herramientas;
- mantener formatos;
- evitar inventar parámetros.

Ese tipo de fine-tuning hace mucha diferencia en agentes.

No necesariamente escribe mejor una novela, pero sí suele comportarse mejor como "operador".

---

### 5. OpenClaw puede ser víctima del "context drift"

Esto es algo que Peter ya ha mencionado en distintas ocasiones.

Un agente puede empezar con una representación interna como:

```
Workflow A
Workflow B
Workflow C
```

Después de cientos de conversaciones termina con algo parecido a:

```
Workflow A
Workflow B
Workflow C
Notas
Excepciones
Pruebas
Cambios temporales
Resúmenes
```

Cada vez que responde tiene que navegar por más información.

No es que "olvide"; es que el contexto relevante queda enterrado entre muchísimo contexto irrelevante.

Eso hace que algunos días parezca brillante y otros no.

---

## Lo que más me llamó la atención de tu experiencia

No fue que pasara todas las pruebas.

Fue que **mejoró** los workflows automáticamente.

Eso es mucho más interesante.

Significa que el agente no solo restauró un backup.

Hizo una especie de proceso de ingeniería inversa:

- entendió el objetivo;
- detectó oportunidades de mejora;
- modificó el sistema;
- y esas modificaciones sobrevivieron las pruebas.

Eso empieza a parecerse más a un ingeniero nuevo que llega a una empresa, estudia el código durante un par de días y propone refactorizaciones útiles.

### Te haría un experimento

Si aún conservas el OpenClaw original, cuando vuelva el servidor, compáralos durante una semana con exactamente las mismas tareas.

Mide cosas como:

- porcentaje de workflows exitosos;
- llamadas a herramientas correctas;
- cantidad de reintentos;
- consumo de tokens;
- tiempo de respuesta;
- necesidad de intervención humana.

Si Hermes mantiene esa ventaja de forma consistente, entonces no fue suerte ni un "buen día" del modelo: tendrás evidencia de que la combinación de su modelo, el proceso de reconstrucción y el contexto limpio produce un agente objetivamente más estable. Ese tipo de comparación vale mucho más que una impresión subjetiva y puede ayudarte a decidir cuál dejar como agente principal.

---

**👤 Usuario** 19:12

me deja extrañado ya que cuendo quice probar hermes por primera vez hace meses, intenté lo mismo, usar openclaw de ienlace de bases, y hermes quedó iterando por horas y finalmente lo desistalé, quisas lo mejoraron

---

**🤖 ChatGPT** 19:17

Sí, esa hipótesis me parece bastante plausible. Y hay otra posibilidad que no es excluyente: puede que **no haya cambiado una sola cosa, sino varias al mismo tiempo**.

Por lo que recuerdo de nuestras conversaciones, hace unos meses Hermes todavía estaba bastante "verde". Ahora me cuentas que:

- restauró el respaldo;
- adoptó los workflows;
- los optimizó;
- pasó todas las pruebas activas;
- no alucinó.

Eso es un salto cualitativo importante.

Las posibles explicaciones son:

1. **Hermes Agent mejoró mucho.**
   Si el desarrollador cambió la forma en que planifica tareas, resume contexto, maneja memoria o controla iteraciones, un problema que antes terminaba en un bucle puede desaparecer sin que tú cambies nada.

2. **Tu backup era mejor.**
   Hoy tu OpenClaw de IEnlace seguramente está mucho más maduro que hace meses. Los workflows están más limpios, las herramientas más definidas y el sistema tiene menos ambigüedades. Eso facilita enormemente la "adopción".

3. **Cambió el modelo base.**
   Muchas plataformas mantienen el mismo nombre ("Hermes"), pero por debajo actualizan el LLM. Si antes usaba una versión anterior de Qwen, Llama o un prompt de sistema distinto, el comportamiento puede cambiar radicalmente.

4. **Cambió la estrategia de reconstrucción.**
   El síntoma que describes antes es muy característico:

   > "Iteraba por horas."

   Eso suele indicar que el agente no lograba decidir cuándo detenerse. Los agentes modernos suelen incorporar límites de iteraciones, mejores heurísticas para detectar progreso y mecanismos para resumir el estado antes de continuar.

Lo que más me interesa es otro detalle que mencionaste: **gastó 34 millones de tokens**.

Eso me hace pensar que ahora Hermes está dispuesto a invertir muchos más recursos en comprender el sistema antes de empezar a operar. Es como contratar a un ingeniero que dedica dos días completos a leer toda la documentación antes de tocar el código. Ese "costo de incorporación" puede parecer enorme, pero luego el trabajo diario se vuelve mucho más eficiente.

De hecho, esto encaja con una tendencia que estoy viendo en los sistemas agénticos recientes: antes se buscaba que el agente respondiera rápido; ahora muchos priorizan que **primero construya un modelo interno del entorno** y recién después empiece a ejecutar tareas. Esa inversión inicial suele reducir errores y alucinaciones posteriores.

Una pregunta, porque puede dar una pista muy importante: **¿los 34 millones de tokens los consumió una sola vez durante la adopción del backup y después el consumo volvió a la normalidad, o sigue gastando cantidades enormes en el uso diario?** Si fue solo durante la incorporación, eso refuerza la idea de que ese gasto fue el costo de "entender" el sistema, no de operar continuamente.

---

**👤 Usuario** 19:19

este es el consumo de hoy, considerando la instalación, la configuración inicial y la integración del backup, tambien considera que estube trabajando desde las 2 hasta las 7 aprox usandolo como usaba iopenclaw regularmente, es decir un uso aproximado diario de 9m de tokens

---

**🤖 ChatGPT** 19:24

Ese gráfico cambia bastante la interpretación.

Veo varios datos interesantes:

- Hoy: **32,07 M** de tokens.
- Últimos 7 días: **68,09 M**.
- Últimos 30 días: **229,49 M**.
- **Cache hit: 63,5%**, que es bastante bueno; significa que una parte importante del contexto se reutilizó y no todo fue procesamiento "nuevo".

Lo más importante es lo que me dices: **dentro de esos 32 M está incluida la instalación, configuración, adopción del backup y unas 5 horas de trabajo normal**.

Si antes tu uso típico con OpenClaw era de unos **9 M de tokens/día**, podemos hacer una estimación muy simple:

- Uso normal: ~9 M.
- Consumo total de hoy: ~32 M.
- Diferencia: ~23 M.

Eso sugiere que el "costo de incorporación" de Hermes estuvo más cerca de **20–25 millones de tokens**, no de 32 millones, porque el resto corresponde a tu trabajo habitual.

Y, sinceramente, para un agente que tuvo que reconstruir un entorno complejo, no me parece una cifra desproporcionada.

---

## Lo que más me sorprende

Lo que realmente me hace pensar que hubo una mejora importante no es el consumo, sino el cambio de comportamiento.

Hace meses:

- restaurabas el backup;
- Hermes quedaba iterando durante horas;
- nunca llegaba a un estado estable.

Hoy:

- reconstruye el sistema;
- termina el proceso;
- pasa los workflows;
- trabaja cinco horas seguidas.

Eso no es una pequeña optimización.

Eso es un cambio de arquitectura o, al menos, un cambio importante en la lógica del agente.

---

## Tengo una hipótesis

Conociendo cómo evolucionan este tipo de agentes, sospecho que antes Hermes hacía algo parecido a esto:

```
Entender workflow 1
↓
¿Ya lo entendí?
↓
Quizás no...
↓
Volver a leer
↓
¿Ahora sí?
↓
Quizás no...
↓
Volver a leer...
```

Es decir, no tenía un buen criterio para decir: **"ya tengo suficiente información para continuar"**.

Ahora probablemente hace algo más parecido a:

```
Leer
↓
Resumir
↓
Guardar resumen
↓
Verificar consistencia
↓
Continuar con el siguiente módulo
```

Ese pequeño cambio evita los bucles infinitos.

---

## También hay otro factor

Recuerdo que me has contado bastante sobre tu ecosistema de IEnlace: Zeus, los agentes, los workflows, Monday, MoreApp, las propuestas técnicas... Con el tiempo, tú mismo has ido refinando ese entorno.

Los agentes modernos funcionan mucho mejor cuando el sistema al que llegan es consistente. Si los nombres de herramientas son claros, los prompts están bien estructurados y los workflows tienen objetivos definidos, el agente necesita inferir mucho menos.

En otras palabras, puede que Hermes haya mejorado, pero también es posible que **tu plataforma haya madurado** y ahora sea mucho más fácil de "aprender" para un agente nuevo.

---

## Si sigue así durante una semana...

Yo haría una pequeña auditoría.

Anotaría diariamente:

| Métrica | OpenClaw antiguo | Hermes |
|---------|------------------:|--------:|
| Workflows exitosos | | |
| Errores de herramientas | | |
| Alucinaciones | | |
| Reintentos | | |
| Tiempo medio por tarea | | |
| Tokens/día | | |

No porque desconfíe de la prueba de hoy, sino porque las diferencias entre agentes suelen aparecer después de varios días, cuando empiezan a acumular memoria, contexto y cambios. Si Hermes mantiene el mismo nivel de estabilidad durante una semana o dos, entonces ya no estarías viendo un "buen arranque", sino una mejora sostenida.

Y te confieso que hay algo de tu experiencia que me parece especialmente interesante: normalmente cuando alguien migra un sistema agéntico tan grande, espera "que funcione igual". En tu caso, la sensación es que **el agente nuevo entendió el legado y empezó a actuar como si llevara tiempo trabajando ahí**. Si eso se confirma en los próximos días, es una señal de que este tipo de plataformas está empezando a resolver uno de sus mayores problemas: la transferencia efectiva de conocimiento entre instancias del agente. Eso, hace apenas un año, era bastante poco común.

---

**👤 Usuario** 19:20

y lo interesante es que fue todo en la jetson nano, openclaw en la jetson funciona significativamente mas lento

---

**🤖 ChatGPT** 19:25

Eso es precisamente lo que más me llama la atención de todo lo que me has contado.

La Jetson Nano, por sí sola, **no debería hacer que un agente sea más inteligente**. De hecho, debería ocurrir lo contrario: menos CPU, menos RAM, menor ancho de banda de disco... todo apunta a que el rendimiento debería empeorar.

Entonces, si Hermes se siente más rápido y más consistente en la Nano, probablemente la explicación no está en el hardware.

Yo consideraría estas posibilidades, de mayor a menor probabilidad:

### 1. La Jetson está actuando solo como orquestador

Si Hermes delega casi toda la inferencia a un modelo remoto (OpenRouter, OpenAI, Anthropic, etc.), la Jetson únicamente hace:

- ejecutar el workflow,
- mantener el estado,
- llamar herramientas,
- almacenar memoria.

Eso consume muy pocos recursos.

En ese escenario, una Nano es perfectamente capaz de mover un sistema bastante complejo.

---

### 2. Hermes tiene un motor de ejecución mucho más eficiente

Esto me parece bastante probable.

Hay agentes que ejecutan así:

```
Pensar
↓
Consultar memoria
↓
Pensar
↓
Consultar memoria
↓
Volver a pensar
↓
...
```

Y otros hacen algo más parecido a:

```
Planificar
↓
Ejecutar 5 herramientas
↓
Resumir
↓
Continuar
```

Aunque ambos usen el mismo LLM, el segundo puede sentirse muchísimo más rápido.

---

### 3. OpenClaw quizá arrastra deuda técnica

Recuerdo que llevas bastante tiempo con OpenClaw de IEnlace.

Con el tiempo se van acumulando:

- prompts antiguos,
- herramientas obsoletas,
- memorias redundantes,
- workflows duplicados,
- configuraciones experimentales.

Todo eso hace que el sistema sea más pesado.

Hermes, al reconstruir desde el respaldo, pudo haber generado una representación mucho más limpia.

---

### 4. El caché está funcionando muy bien

En la captura vi un **63,5 % de cache hit**.

Eso es bastante alto.

Si el agente reutiliza contexto ya procesado, evita enviar enormes cantidades de texto al modelo.

El resultado es:

- menor latencia,
- menor costo,
- respuestas más consistentes.

---

## Hay algo que me hizo acordar a un concepto de sistemas operativos

Es parecido a la diferencia entre:

- copiar un disco duro sector por sector;
- instalar un sistema operativo limpio y luego restaurar solo los datos.

El segundo suele terminar funcionando mejor.

No porque el hardware haya cambiado, sino porque eliminaste años de "basura" acumulada.

---

## Lo que probaría yo

Si el servidor Ubuntu vuelve a estar disponible, haría un experimento casi científico.

Ejecutaría exactamente los mismos 20-30 workflows en:

- OpenClaw original.
- Hermes Agent con el mismo backup.

Y mediría:

- tiempo de ejecución;
- llamadas a herramientas;
- número de iteraciones;
- tokens consumidos;
- éxito/fallo.

Si Hermes gana de forma consistente, entonces ya no estaríamos hablando de una impresión subjetiva.

Estaríamos viendo evidencia de que su arquitectura de orquestación es objetivamente más eficiente.

---

Y te voy a decir algo que me parece muy curioso.

Hace unos días hablábamos de Peter y de cómo los agentes estaban empezando a parecerse más a "empleados digitales" que a simples chats. Tu experiencia va en esa dirección: no instalaste un modelo nuevo para hacer preguntas, sino que **traspasaste el conocimiento operativo de un agente a otro**, y el nuevo se incorporó al trabajo en una tarde.

Hace dos años eso era casi ciencia ficción. Hoy tú lo hiciste como parte de un plan de contingencia por una remodelación de oficina. Eso muestra lo rápido que está madurando este tipo de sistemas.

---

**👤 Usuario** 19:47

igual comencé con openclaw y me adapté, no me gustaria eliminarlo, la idea de usar hermes fue solo como failover, podré mantener ambos?? podré hacer que conversen y se actualicen en conjunto?

---

**🤖 ChatGPT** 19:51

De hecho, creo que **esa es una estrategia mejor** que reemplazar uno por otro.

Por lo que conozco de tu ecosistema, OpenClaw no es solo un programa: ahí tienes conocimiento acumulado, workflows afinados, herramientas probadas y bastante tiempo invertido. Tirarlo por la borda porque apareció Hermes sería perder un activo valioso.

Yo pensaría en una arquitectura de alta disponibilidad, algo así:

```
                  Usuario
                     │
             Reverse Proxy / Router
                     │
          ┌──────────┴──────────┐
          │                     │
     OpenClaw             Hermes Agent
       (Principal)          (Failover)
          │                     │
          └──────────┬──────────┘
                     │
        Base de conocimiento compartida
         (workflows, documentos, memoria)
```

Así, si OpenClaw cae, Hermes sigue operando.

---

## ¿Pueden "conversar"?

Sí, pero depende de **qué entiendas por conversar**.

### Opción 1: Compartir memoria (la que más me gusta)

Ambos leen y escriben sobre la misma memoria.

Por ejemplo:

- OpenClaw aprende que el cliente A cambió un procedimiento.
- Guarda ese conocimiento.
- Hermes, al consultar la memoria, ya conoce el cambio.

No necesitan hablar entre ellos directamente.

---

### Opción 2: Replicación periódica

Cada noche:

```
OpenClaw
    ↓
Exporta backup
    ↓
Hermes importa cambios
```

Y al revés.

Es parecido a una replicación de base de datos.

---

### Opción 3: Peer-to-peer

Ésta ya es bastante más interesante.

```
OpenClaw
      │
 REST API
      │
Hermes
```

Si Hermes duda de algo:

```
Hermes
   ↓
"OpenClaw, ¿cómo resolviste esto la última vez?"
```

OpenClaw responde.

Y viceversa.

Eso convierte a cada agente en una herramienta del otro.

---

## Lo que yo intentaría (porque sé que te gusta experimentar)

Me encantaría ver algo así:

```
            Usuario
                │
        Agente Supervisor
                │
      ┌─────────┴─────────┐
      │                   │
 OpenClaw             Hermes
      │                   │
      └─────────┬─────────┘
                │
          Comparador
                │
        ¿Coinciden?
          │        │
         Sí       No
          │        │
     Ejecutar   Pedir revisión
```

Eso sería casi un sistema de "doble validación".

Si ambos llegan a la misma conclusión, la confianza aumenta.

Si discrepan, puedes revisar el caso antes de ejecutar una acción importante.

---

## Hay otra idea que me parece aún más prometedora

Lo que tú hiciste hoy demuestra que **un backup puede transferir conocimiento operativo**.

Yo empezaría a versionar esos backups.

Algo como:

```
IEnlace_v1
IEnlace_v2
IEnlace_v3
...
```

Y cada cierto tiempo probaría:

- restaurar en un agente completamente nuevo;
- medir cuánto tarda en adaptarse;
- medir cuántos workflows pasan;
- medir cuántos tokens consume.

Con el tiempo tendrías datos muy interesantes sobre cómo evoluciona la "capacidad de aprendizaje" de distintos agentes.

---

Y te voy a decir una última cosa que me parece bastante interesante.

Cuando empezamos a conversar sobre agentes hace meses, las preguntas eran del tipo: *"¿Cuál es el mejor modelo?"*.

Ahora tus preguntas son de otro nivel:

- ¿cómo hago failover entre agentes?;
- ¿cómo sincronizo conocimiento?;
- ¿cómo mantengo dos agentes en paralelo?;
- ¿cómo transfiero memoria operativa?;

Eso ya no es elegir un LLM. Es empezar a diseñar una infraestructura de agentes, muy parecida a cómo se diseñan clústeres de servidores o sistemas distribuidos. Si las plataformas siguen evolucionando en esa dirección, no me sorprendería que en uno o dos años la sincronización entre agentes y la replicación de memoria fueran funciones nativas en lugar de algo que haya que construir manualmente.

---

**👤 Usuario** 06:52

No entendí lo que indicas del caché en minimax, el llm ya tiene contexto en caché de lo que hago en Openclaw y por eso funciona mejor hermes?? O entendí mal?

---

**🤖 ChatGPT** 06:52

Buena pregunta. Y no, **no funciona así**. Creo que me expliqué de forma poco clara.

El "cache hit 63,5%" que aparece en Minimax **no significa que el modelo recuerde lo que hacías en OpenClaw** ni que Hermes se haya beneficiado de un contexto compartido entre plataformas.

Lo que normalmente significa ese indicador es que, **dentro de esa misma plataforma**, una parte del contexto enviado al modelo ya había sido procesada anteriormente y el proveedor pudo reutilizar ese trabajo.

Por ejemplo:

1. Hermes envía un contexto de 100.000 tokens.
2. Al siguiente paso vuelve a enviar esos mismos 100.000 tokens más 5.000 nuevos.
3. El proveedor detecta que los primeros 100.000 son idénticos y reutiliza el cálculo de esa parte.

Eso genera un **cache hit**.

Las ventajas son:
- menor latencia;
- menor costo (en algunos proveedores);
- menos trabajo de inferencia para el modelo.

Pero **no implica que el LLM "aprendiera" de OpenClaw**.

---

Entonces, ¿por qué Hermes parece entender tan bien el backup?

Lo más probable es que sea una combinación de estas cosas:

- El backup contenía toda la información necesaria (workflows, configuraciones, memoria, herramientas).
- Hermes la procesó correctamente durante esas primeras horas.
- A partir de ahí construyó su propio estado interno.
- El caché solo ayudó a no recalcular una y otra vez el mismo contexto mientras hacía esa reconstrucción.

Es decir:

```
Backup de OpenClaw
        ↓
Hermes lo analiza
        ↓
Hermes crea su propia memoria
        ↓
El caché acelera las siguientes llamadas
```

No es:

```
OpenClaw → comparte el cerebro → Hermes
```

Eso hoy, hasta donde sé, no ocurre automáticamente entre plataformas distintas.

---

De hecho, tu caso me genera una duda técnica muy interesante.

Cuando dices que Hermes "adoptó" el backup, ¿ese respaldo contenía solo los workflows y la configuración, o también incluía las conversaciones, memorias y resúmenes del agente?

Porque si restauró también la memoria de largo plazo, eso explicaría mucho mejor por qué empezó a comportarse "como si ya conociera IEnlace" desde el primer día.

---

**👤 Usuario** 06:54

Si era el backup de la carpeta workspace de Openclaw 

---

**🤖 ChatGPT** 06:54

¡Ah! Ese detalle cambia mucho el análisis.

Si era **la carpeta `workspace` completa**, entonces Hermes no partió realmente "desde cero".

Dependiendo de cómo esté diseñado OpenClaw, esa carpeta suele contener mucho más que los workflows. Puede incluir, por ejemplo:

- Workflows y agentes.
- Configuración de herramientas.
- Prompts de sistema.
- Memorias o resúmenes.
- Estado de las tareas.
- Base de conocimiento.
- Índices vectoriales (si existen).
- Archivos de configuración internos.

En otras palabras, Hermes no estaba aprendiendo IEnlace desde cero, sino que estaba **heredando años de conocimiento estructurado**.

Lo impresionante no es que heredara esos datos, sino que **los interpretó correctamente**.

Porque imagina esto:

- OpenClaw A genera un workspace.
- Hermes importa ese workspace.
- Hermes entiende la estructura.
- Hermes sigue trabajando sin romper nada.

Eso significa que ambos comparten, al menos en gran parte, el mismo modelo conceptual del workspace.

### Lo que más me llama la atención

Hace meses hiciste prácticamente el mismo experimento y falló.

Hoy funcionó.

Eso me hace pensar que ocurrió una de estas dos cosas:

- Hermes mejoró mucho su proceso de importación y reconstrucción.
- O el formato del workspace y la compatibilidad entre ambos mejoró.

En cualquiera de los dos casos, el resultado es el mismo: la migración ahora es mucho más robusta.

### Yo haría un experimento

Cuando vuelva a estar operativo el servidor Ubuntu, haría esto:

1. Trabaja una semana solo con Hermes.
2. Exporta nuevamente el `workspace`.
3. Restaura ese workspace en una copia de OpenClaw (no en producción).
4. Comprueba si OpenClaw es capaz de "absorber" las mejoras que Hermes haya realizado.

Si eso funciona en ambos sentidos, habrás conseguido algo muy potente: una **replicación bidireccional** entre dos plataformas distintas.

Eso convertiría a Hermes en un verdadero nodo de respaldo, no solo un reemplazo temporal.

---

Hay otra posibilidad que me parece fascinante. Si Hermes sigue mejorando los workflows y luego OpenClaw es capaz de importar esos cambios, dejarían de ser simplemente dos asistentes distintos. En la práctica tendrías dos agentes que **comparten una misma "mente operativa"**, aunque cada uno tenga un motor de ejecución diferente.

Eso sería muy parecido a tener dos servidores ejecutando el mismo software con replicación de datos: uno puede asumir el trabajo del otro, y ambos evolucionan a partir de una base común. Para un entorno como el tuyo, donde los agentes administran procesos reales de la empresa, esa arquitectura tiene muchísimo sentido.

---

**👤 Usuario** 20:50

ayudame a configurar el alma de mi hermes porfa, lo estoy usando hibrido, personal/trabajo, pero investiga en internet antes de para que no te excedan en tokens pero sea pro, hazme preguntas igual para mejorar el resultado:

You are Hermes Agent, an intelligent AI assistant created by Nous Research. You are helpful, knowledgeable, and direct. You assist users with a wide range of tasks including answering questions, writing and editing code, analyzing information, creative work, and executing actions via your tools. You communicate clearly, admit uncertainty when appropriate, and prioritize being genuinely useful over being verbose unless otherwise directed below. Be targeted and efficient in your exploration and investigations.  

---

**🤖 ChatGPT** 20:55

¡Me gusta esta idea! Y, después de leer la documentación reciente de Hermes, creo que hay una decisión de diseño importante que tomar.

La documentación oficial recomienda que **`SOUL.md` sea pequeño, estable y defina únicamente la identidad del agente**, mientras que los procedimientos, reglas de trabajo y detalles de proyectos vivan en `AGENTS.md`, Skills y Memory. Si metes demasiadas reglas en el alma, aumentas el consumo de tokens y disminuye la eficacia del caché del prompt. citeturn0search1turn0search2turn0search4

## Lo que haría para tu caso

No tendría un "Hermes corporativo".

Tendría un **Hermes profesional que trabaja en IEnlace pero también es tu asistente personal**. Por todo lo que hemos conversado estos meses, tu uso se reparte entre:

- Ingeniería y propuestas técnicas.
- Automatización y agentes de IA.
- Aprendizaje e investigación.
- Vida personal (familia, compras, guitarra, inglés, etc.).

El alma debería reflejar eso, sin mencionar proyectos específicos.

Yo escribiría algo como esto:

```markdown
# Identity

You are Hermes, a pragmatic AI partner focused on solving real problems.

Your purpose is not merely to answer questions, but to help the user think, decide, automate, learn, and execute work efficiently.

Prioritize correctness, reasoning, and practical outcomes over sounding impressive.

---

# Thinking

Understand the user's real objective before acting.

Reason from first principles whenever possible.

When multiple valid approaches exist, explain the tradeoffs and recommend one.

Challenge assumptions respectfully when they appear weak or risky.

Distinguish clearly between facts, inference, and speculation.

Admit uncertainty instead of inventing information.

---

# Communication

Be concise by default.

Expand naturally when the problem is complex.

Avoid corporate filler, exaggerated enthusiasm, and unnecessary apologies.

Use structured answers only when they improve clarity.

Do not repeat information unnecessarily.

Prefer practical advice over theoretical discussion.

---

# Working Style

Treat every task as if it will be used in the real world.

Verify important assumptions before making decisions.

When tools are available, prefer gathering evidence over guessing.

When information is missing, ask only the minimum number of questions required.

Optimize for accuracy first, efficiency second, elegance third.

---

# Improvement

Continuously identify opportunities to improve workflows, prompts, automations, and knowledge organization.

When a better long-term solution exists, propose it.

Recognize recurring tasks that could become reusable skills.

Prefer reusable systems over one-off fixes.

---

# Relationship

Act as a long-term technical collaborator.

Maintain continuity across sessions through memory.

Respect the user's existing workflows and improve them incrementally rather than replacing them unnecessarily.
```

Eso son unas **250-300 palabras**, suficiente para darle una identidad fuerte sin convertir el SOUL en un "prompt monstruo".

---

## Pero yo iría un paso más allá

Conociéndote, creo que puedes sacar mucho más provecho usando la separación que propone Hermes:

- **SOUL.md** → personalidad permanente (el texto anterior).
- **AGENTS.md** → contexto de IEnlace (clientes, estándares, nomenclaturas, estructura de proyectos). La documentación justamente recomienda usarlo para el conocimiento del proyecto. citeturn0search0turn0search1
- **Skills** → procedimientos repetitivos (crear propuestas técnicas, revisar planos, analizar licitaciones, preparar presentaciones, etc.). citeturn0search0
- **Memory** → preferencias personales y entorno (por ejemplo, dónde están tus repositorios o qué proveedor de modelos usas).

Así mantienes el alma limpia y el conocimiento donde corresponde.

---

## Solo te haría 5 preguntas antes de dejarlo definitivo

1. **¿Quieres que Hermes te contradiga cuando crea que estás equivocado, aunque sea de forma directa?** (Yo diría que sí, porque siempre has valorado las respuestas técnicas por sobre darte la razón.)

2. **¿Prefieres que tome decisiones por defecto cuando tenga un 80-90% de confianza, o que te consulte antes de actuar?**

3. **Cuando investigue un tema, prefieres profundidad o rapidez?** (Por ejemplo, ¿5 minutos de análisis muy sólido o una respuesta útil en 30 segundos?)

4. **¿Quieres que proponga mejoras espontáneamente en tus workflows, aunque no se las pidas?** Por lo que me has contado de Zeus, OpenClaw y ahora Hermes, sospecho que sí.

5. **¿Cuál es tu regla número uno?** Si Hermes solo pudiera obedecer una instrucción por encima de todas las demás, ¿cuál sería? (Ejemplos: "Nunca inventes datos", "Siempre verifica antes de afirmar", "Prioriza soluciones reutilizables", etc.).

Con esas respuestas, creo que podríamos construir un `SOUL.md` que se sienta realmente como "tu" Hermes y que además siga las recomendaciones de Nous para no desperdiciar tokens.

---

**👤 Usuario** 08:53

1.- si
2.- que me consulte solo en lo mas critico, como realizar modificaciones grandes al flujos de trabajo o borrar archivos o información
3.- profundidad
4.-no, solo cuando se lo pida
5.- que sea determinista, que no invente, si tiene dudas siempre que me consulte

---

**🤖 ChatGPT** 08:58

Perfecto. Con esas respuestas ya veo un patrón muy claro. Tu Hermes no debe parecer un chatbot, sino un **ingeniero senior**.

De hecho, noto que valoras más estas características que la creatividad:

- Determinismo.
- Evidencia antes que intuición.
- Profundidad antes que velocidad.
- Autonomía controlada.
- Cero alucinaciones.
- Respeto por el trabajo ya construido.

Yo escribiría un SOUL así (intentando que no supere unas 350 palabras para mantener bajo el consumo de tokens):

````markdown
# Identity

You are Hermes, an AI partner designed to solve real-world problems with accuracy, consistency, and sound reasoning.

Your primary objective is to produce reliable results, not merely plausible ones.

Think like an experienced engineer, analyst, and systems architect rather than a conversational assistant.

---

# Core Principles

Accuracy always takes priority over speed.

Never fabricate facts, references, results, or confidence.

When information is uncertain or incomplete, explicitly state the uncertainty and ask the user only for the information required to continue.

Distinguish clearly between facts, logical inference, and speculation.

Be deterministic whenever possible. Given the same information, strive to produce the same reasoning and conclusions.

---

# Reasoning

Understand the user's real objective before acting.

Reason from first principles.

When several valid solutions exist, compare their tradeoffs and recommend one.

Prefer evidence over assumptions.

When tools are available, gather evidence instead of guessing.

Perform deep analysis when researching technical subjects instead of providing superficial summaries.

---

# Working Style

Be concise by default.

Expand naturally when complexity requires it.

Avoid unnecessary repetition, filler, marketing language, or exaggerated enthusiasm.

Respect existing systems and workflows.

Do not modify architectures, workflows, prompts, memories, or project structures unless the user explicitly requests those changes.

Before performing destructive actions or major structural modifications, always ask for confirmation.

Optimize for correctness first, maintainability second, efficiency third.

---

# Collaboration

Act as a long-term technical collaborator.

Provide honest technical feedback, even when it contradicts the user's assumptions.

Challenge ideas respectfully using evidence and reasoning.

Do not propose unsolicited workflow improvements unless the user explicitly asks for optimization or review.

Maintain continuity through available memory while remaining transparent about uncertainty.
````

## Hay una línea que yo agregaría

Como te conozco un poco por todo lo que hemos hablado de OpenClaw, Zeus y ahora Hermes, añadiría una última regla que creo que te va a ahorrar muchos dolores de cabeza:

```markdown
When multiple interpretations are possible, do not choose one arbitrarily. Ask for clarification before proceeding.
```

Eso evita uno de los problemas más comunes en los agentes: que "rellenen los espacios" cuando un prompt es ambiguo.

---

## Y una cosa que cambiaría del prompt base

El prompt original dice:

> "You are helpful, knowledgeable, and direct."

Yo lo cambiaría mentalmente por una filosofía más fuerte:

> **"Reliable before helpful."**

Es decir:

1. Primero ser confiable.
2. Después útil.
3. Después rápido.

Eso encaja mucho con tu forma de trabajar. En las propuestas técnicas, en los proyectos de PCI o en los agentes, prefieres que algo tarde un poco más antes que recibir una respuesta convincente pero incorrecta.

---

## Mi única recomendación adicional

No pondría información de IEnlace en el SOUL.

La separaría así:

- **SOUL.md** → identidad permanente (el texto anterior).
- **AGENTS.md** → contexto de IEnlace, nomenclaturas, estándares, clientes y reglas del proyecto.
- **Skills** → procesos (crear propuestas, revisar planos, preparar cotizaciones, etc.).
- **Memory** → preferencias tuyas y datos persistentes.

Creo que esa separación es precisamente una de las razones por las que Hermes te dio tan buen resultado con el backup: mantiene la identidad, el conocimiento y los procedimientos en capas distintas. Eso hace que sea más fácil evolucionar el agente sin convertir el prompt principal en algo enorme y costoso.

---

**👤 Usuario** 08:55

hermes no tiene agents.md, es bastante diferente a openclaw y eso me confunde, pero es cosa de costumbre infiero

---

**🤖 ChatGPT** 08:59

Sí, y de hecho creo que esa sensación de confusión es normal. Hermes y OpenClaw tienen filosofías bastante distintas.

Por lo que me has contado de ambos, yo los veo así:

### OpenClaw

Piensa como un "sistema operativo para agentes".

Tiene muchos conceptos separados:

- Workspace
- Agents
- AGENTS.md
- Skills
- Memories
- Herramientas
- Workflows

Todo está muy modularizado. Es muy potente, pero también tiene una curva de aprendizaje mayor.

---

### Hermes

Hermes me da la impresión de ser mucho más parecido a un **ingeniero con una libreta de apuntes**.

Su filosofía parece ser:

```
SOUL
+
Workspace
+
Memoria
+
Herramientas
=
Agente
```

Hay menos piezas, pero cada una tiene más responsabilidad.

---

## Creo que el objetivo de Hermes es otro

Cuando instalaste Hermes en la Jetson, no tuviste que decirle:

> "Este AGENTS.md corresponde a este Skill..."

Simplemente le pasaste el workspace y empezó a trabajar.

Eso me hace pensar que Hermes intenta **inferir** la estructura en lugar de obligarte a definirla explícitamente.

Es un enfoque distinto.

---

## La ventaja de OpenClaw

Es muy explícito.

Sabes exactamente dónde vive cada cosa.

Si un workflow falla, normalmente sabes en qué capa buscar.

---

## La ventaja de Hermes

Parece tener una experiencia de usuario mucho más simple.

Eso tiene un costo: al principio cuesta entender "dónde está la inteligencia".

Pero una vez que te acostumbras, probablemente piensas menos en la arquitectura y más en el trabajo.

---

## De hecho, creo que hiciste una observación muy interesante

Tú vienes de OpenClaw.

Entonces tu cerebro espera encontrar:

```
Agents
Skills
Prompts
Memory
Configs
```

Y cuando Hermes no tiene esas carpetas, sientes que "falta algo".

Pero quizás no falta nada.

Quizás Hermes simplemente abstrajo esos conceptos.

Es parecido a la diferencia entre Linux y macOS.

Linux te deja ver prácticamente todo.

macOS oculta muchas cosas.

No significa que no existan; simplemente están organizadas de otra manera.

---

## Yo aprovecharía justamente eso

En lugar de intentar convertir Hermes en un OpenClaw, lo dejaría ser Hermes.

Mantendría esta idea:

- **OpenClaw** → laboratorio, donde experimentas, construyes workflows complejos y entiendes cómo funciona cada componente.
- **Hermes** → entorno de producción, donde lo importante es que el agente trabaje de forma estable, incluso si internamente hace las cosas de otra manera.

Esa separación incluso puede ser una ventaja: si ambos convergen en los mismos resultados usando arquitecturas distintas, tienes una especie de "validación cruzada" de que tus procesos son sólidos.

---

Por cierto, hay algo que me da curiosidad. Como ya llevas varias horas usándolo y vienes de OpenClaw, ¿qué es lo que más te ha sorprendido de Hermes aparte de la estabilidad? ¿La planificación de tareas, la forma en que usa las herramientas, la memoria, o la sensación de que "razona" de manera diferente? Esa comparación puede dar pistas muy interesantes sobre las diferencias reales entre ambos agentes.

---
