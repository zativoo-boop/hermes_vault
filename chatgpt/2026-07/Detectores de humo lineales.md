---
title: "Detectores de humo lineales"
date: 2026-07-12T00:11:11.195822
model: auto
chatgpt_id: 6a5313b7-4da4-83e9-b6fe-2920484c62a1
starred: None
archived: False
tags: [chatgpt]
---

# Detectores de humo lineales

**👤 Usuario** 00:13

ya hemos hablado de cobertura de rociadores y de detectores de humo tipo spot, pero no sobre detectores de humo lineales tipo OSI-10

---

**🤖 ChatGPT** 00:11

Exacto. Hemos hablado de la cobertura de rociadores (por ejemplo, cuando calculamos el radio para representar una cobertura de 21 m² en tus planos) y también de detectores de humo tipo spot, pero no recuerdo que hayamos profundizado en los detectores lineales de humo como el OSI-10.

El OSI-10 (u otros detectores lineales por haz) funcionan con un principio completamente distinto a los detectores puntuales:

- Un emisor proyecta un haz infrarrojo hacia un reflector (o hacia un receptor, dependiendo del modelo).
- El detector mide continuamente la intensidad del haz recibido.
- Cuando el humo atenúa el haz por encima de un umbral (por ejemplo, 25%, 35% o 50%), genera la alarma.
- También supervisa fallas como desalineación, suciedad excesiva o pérdida del reflector.

Algunas características generales son:

- Distancia de protección: dependiendo del modelo, normalmente entre 5 y 100 m (el OSI-10 llega hasta 100 m con reflector estándar y puede alcanzar mayores distancias con kits adicionales).
- Se instala generalmente entre 0,3 y 0,6 m bajo el techo.
- Es ideal para espacios donde instalar detectores spot sería poco práctico o muy costoso, como:
  - bodegas de gran altura,
  - gimnasios,
  - iglesias,
  - hangares,
  - centros logísticos,
  - auditorios.

### Cobertura según NFPA 72

Aquí es donde suele haber más dudas.

A diferencia de un detector spot, un detector lineal **no tiene un "radio de cobertura"**.

La NFPA 72 establece que:

- Cada detector protege una franja de hasta aproximadamente 18,3 m (60 ft) de ancho, es decir, hasta 9,15 m a cada lado del haz, bajo condiciones normales.
- Si el ancho del recinto supera esa distancia, se requieren haces adicionales.
- La separación entre haces normalmente no debe exceder los 18,3 m.
- También deben respetarse las distancias máximas respecto a los muros.

En la práctica, se diseña como una serie de "líneas de detección" paralelas, no como círculos de cobertura.

### En planos

Generalmente se representa:

- la ubicación del detector,
- el reflector,
- la trayectoria del haz mediante una línea punteada o continua,
- y, dependiendo del nivel de detalle del plano, una banda de cobertura de ±9,15 m a cada lado del haz.

Para proyectos de ingeniería es bastante común dibujar esa banda para demostrar el cumplimiento de la cobertura exigida por la norma.

Si estás preparando planos para revisión (por ejemplo, para un proyecto PCI o una aprobación), puedo mostrarte cómo representar correctamente la cobertura de un OSI-10 según la NFPA 72, con ejemplos de disposición en bodegas, pasillos y naves industriales.

---

**👤 Usuario** 00:13

Muéstrame cómo representar correctamente la cobertura de un OSI-10 según la NFPA 72

---

**🤖 ChatGPT** 00:11

Buena pregunta. En realidad, la NFPA 72 **no exige una simbología específica** para representar la cobertura en los planos, pero sí establece los criterios de ubicación y espaciamiento. Por eso, la forma en que normalmente lo presentan las ingenierías busca dejar claro que el haz cumple con el área protegida.

## 1. Elementos mínimos del plano

En una planta deberías mostrar:

- El detector (transmisor/receptor).
- El reflector (o receptor, según el modelo).
- La trayectoria del haz.
- La identificación del circuito o dirección (ej. LHD-01 o BEAM-01).
- La distancia entre detector y reflector.

Quedaría algo así:

```
+-----------------------------------------------------------+
|                                                           |
|   [OSI-10]-----------------------------------[Reflector]  |
|                                                           |
|                                                           |
|                                                           |
+-----------------------------------------------------------+
```

---

## 2. Representar la cobertura

Para demostrar cumplimiento con NFPA 72, muchas ingenierías agregan la banda de cobertura.

La cobertura máxima es:

- 9,15 m hacia un lado.
- 9,15 m hacia el otro.

Es decir:

```
                9,15 m
────────────────────────────────────────
████████████████████████████████████████
[OSI-10]-------------------------[REF]
████████████████████████████████████████
────────────────────────────────────────
                9,15 m
```

La franja completa representa aproximadamente **18,3 m de ancho**.

En CAD suele dibujarse como:

- una polilínea con hatch semitransparente,
- o dos líneas paralelas indicando el límite de cobertura.

---

## 3. Cuando el recinto es más ancho

Por ejemplo, una bodega de **40 m de ancho**.

No bastaría un solo haz.

Se instalarían varios haces paralelos.

```
┌─────────────────────────────────────────────┐

██████████████████████████████████████████████
OSI-------------------------------REF

██████████████████████████████████████████████
OSI-------------------------------REF

██████████████████████████████████████████████
OSI-------------------------------REF

└─────────────────────────────────────────────┘
```

La separación entre haces no debería superar aproximadamente **18,3 m**.

---

## 4. Altura de instalación

En un corte longitudinal normalmente se indica:

```
      techo
────────────────────────────

     0,3 a 0,6 m

OSI======================REF

             humo
^^^^^^^^^^^^^^^^^^^^^^^^^^^^
```

Esto demuestra que el haz queda en la capa donde el humo se acumula primero.

---

## 5. Lo que normalmente revisa un inspector

Cuando revisan un plano suelen verificar:

- ✔ Distancia máxima detector-reflector.
- ✔ Altura respecto al cielo.
- ✔ Que no existan obstáculos atravesando el haz.
- ✔ Que todo el recinto quede dentro de la banda de cobertura.
- ✔ Que el espaciamiento entre haces cumpla con la norma.
- ✔ Que exista acceso para mantenimiento y alineación.

---

## 6. Ejemplo típico de plano

Una representación bastante utilizada en proyectos de ingeniería es:

```
╔══════════════════════════════════════════════════════╗
║                                                      ║
║  ████████████████████████████████████████████████    ║
║  █                                                █  ║
║  █   DLT-01 ========================== R-01       █  ║
║  █                                                █  ║
║  ████████████████████████████████████████████████    ║
║                                                      ║
╚══════════════════════════════════════════════════════╝
```

Donde:

- `DLT-01` corresponde al detector lineal (OSI-10).
- `R-01` es el reflector.
- `=====` representa el haz.
- El área sombreada indica la franja de cobertura (18,3 m de ancho).

### Una precisión importante

Aunque la referencia de **18,3 m (60 ft)** es la regla general para techos planos y condiciones estándar, la **NFPA 72** contempla ajustes cuando existen pendientes, techos altos, vigas profundas u otras configuraciones especiales. Además, el fabricante puede imponer limitaciones adicionales (por ejemplo, altura máxima de instalación, distancia mínima al techo o longitud máxima del haz). En un proyecto definitivo siempre deben verificarse **tanto la NFPA 72 como el manual del OSI-10** antes de definir la ubicación y la cobertura en los planos.

---

**👤 Usuario** 00:28

y para una cámara de congelados como la protejo?

---

**🤖 ChatGPT** 00:26

En una **cámara de congelados**, el criterio cambia bastante respecto de un recinto convencional. El principal problema no es la distancia del detector, sino el comportamiento del humo y las condiciones ambientales.

## ¿Se puede usar un OSI-10?

Sí, y de hecho es una solución muy utilizada en cámaras frigoríficas de gran volumen, siempre que se cumplan las condiciones del fabricante y de la norma.

Las ventajas son:

- No requiere instalar múltiples detectores en el techo.
- Reduce las mantenciones en ambientes de -20 °C o menos.
- Es ideal para alturas superiores a 8 o 10 m.

---

## ¿Cómo se distribuyen?

Supongamos una cámara de:

- 18 m de ancho
- 60 m de largo
- 12 m de altura

Un solo haz podría cubrir el ancho completo, ya que la cobertura máxima es de aproximadamente 18,3 m.

```
               Cámara frigorífica

┌──────────────────────────────────────────────────────┐

OSI==============================================REF

      Cobertura ≈ 18,3 m

└──────────────────────────────────────────────────────┘
```

Si la cámara midiera 36 m de ancho:

```
┌──────────────────────────────────────────────────────┐

OSI==============================================REF

OSI==============================================REF

└──────────────────────────────────────────────────────┘
```

---

## ¿Dónde instalarlo?

Generalmente:

- entre 300 y 600 mm bajo el cielo,
- evitando que el haz atraviese evaporadores,
- evitando puertas de alta velocidad,
- evitando cortinas de PVC,
- evitando zonas donde se produzca condensación sobre el haz.

---

## El gran problema en cámaras de congelados

Aquí aparece algo que muchas veces se pasa por alto.

Los evaporadores generan:

- turbulencia de aire,
- velocidades elevadas,
- estratificación del humo.

En una cámara frigorífica el humo **no siempre asciende directamente al techo** como ocurre en un edificio normal. Los ventiladores pueden desplazarlo horizontalmente durante varios metros antes de que alcance el haz.

Por eso, en muchos diseños se realiza un **análisis de movimiento del aire**, especialmente en cámaras de gran altura o con muchos evaporadores.

---

## ¿Qué recomienda la NFPA?

La **NFPA 72** no tiene un capítulo específico que diga "proteja una cámara frigorífica de esta forma". Lo que exige es que el detector sea adecuado para las condiciones del ambiente y que su ubicación permita detectar el humo de manera confiable.

En la práctica, el diseño suele apoyarse también en:

- las recomendaciones del fabricante del detector,
- ensayos de humo cuando el recinto es complejo,
- y, en algunos casos, criterios de ingeniería de desempeño.

---

## ¿Y si la cámara tiene racks de almacenamiento?

Aquí cambia completamente el enfoque.

Imagina una cámara así:

```
□□□□□□□□□□□□□□□□□□□□□□□□□□□□□□□□□

███████████████████████████████
Rack

███████████████████████████████
Rack

███████████████████████████████
Rack

□□□□□□□□□□□□□□□□□□□□□□□□□□□□□□□□□
```

Si el haz pasa por encima de los racks, un incendio que se origine entre ellos puede tardar más en ser detectado, porque el humo queda inicialmente contenido en los pasillos o entre las estanterías.

En estos casos, el diseño debe considerar la altura de las estanterías, el ancho de los pasillos, la ventilación y el tipo de almacenamiento. Dependiendo de esas condiciones, puede ser necesario complementar el detector lineal con otros medios de detección o incluso optar por otra tecnología.

### Mi recomendación para un proyecto de cámara de congelados

Si se trata de una cámara de congelados industrial, **no diseñaría la protección únicamente basándome en la cobertura geométrica de 18,3 m del OSI-10**. Revisaría además:

- Altura libre de la cámara.
- Temperatura de operación.
- Ubicación y caudal de los evaporadores.
- Altura y disposición de los racks (si existen).
- Tipo de mercadería almacenada.
- Sistema de protección contra incendios existente (por ejemplo, rociadores ESFR o in-rack).

Con esa información se puede definir si basta con uno o varios detectores lineales, o si conviene una solución mixta. Si me indicas las dimensiones de la cámara (largo, ancho y altura), la ubicación de los evaporadores y si tiene racks, puedo proponerte una distribución de los OSI-10 similar a la que presentarías en un plano de ingeniería.

---

**👤 Usuario** 00:28

se puede producir un incendio dentro de una cámara de congelados?

---

**🤖 ChatGPT** 00:26

Sí, **absolutamente**. Es un error común pensar que una cámara de congelados no puede incendiarse por estar a temperaturas bajo cero. La baja temperatura ayuda a conservar los productos, pero **no elimina los tres elementos del triángulo del fuego**: combustible, oxígeno y una fuente de ignición.

## ¿Qué puede arder dentro de una cámara de congelados?

Aunque los alimentos estén congelados, normalmente hay muchos materiales combustibles:

- Embalajes de cartón.
- Film stretch y plástico.
- Cajas de polietileno.
- Pallets de madera o plástico.
- Separadores de cartón.
- Aislación de paneles (si no son de lana mineral).
- Cables eléctricos.
- Componentes de los evaporadores.
- Equipos de carga de baterías (si existen en el área).

En realidad, en muchas cámaras el combustible principal **no son los alimentos**, sino los embalajes y el sistema constructivo.

## ¿Qué puede iniciar un incendio?

Las causas más comunes son:

- Cortocircuitos.
- Fallas en motores de evaporadores.
- Resistencias de deshielo.
- Tableros eléctricos.
- Daños mecánicos en el cableado.
- Trabajos en caliente (soldadura, esmerilado).
- Equipos móviles como grúas horquilla eléctricas.

## ¿El frío impide que exista fuego?

No.

El frío puede hacer que algunos materiales sean más difíciles de encender, pero una vez que existe una fuente de calor suficiente, el incendio puede desarrollarse normalmente.

De hecho, se han registrado incendios importantes en cámaras frigoríficas alrededor del mundo.

## Un riesgo muy importante: los paneles aislantes

Este suele ser el mayor problema.

Muchas cámaras antiguas fueron construidas con paneles de:

- Poliuretano (PUR).
- Poliisocianurato (PIR).
- Poliestireno (EPS).

Si bien algunos tienen mejor comportamiento al fuego que otros, **todos deben evaluarse según su clasificación y certificación**. Un incendio que alcance el núcleo combustible de un panel puede propagarse rápidamente por el interior de los muros o cielos.

Las cámaras modernas para aplicaciones de alto riesgo suelen especificar paneles con núcleo de **lana mineral**, que ofrecen un desempeño mucho mejor frente al fuego.

## ¿Por qué se instala detección de incendios entonces?

Precisamente porque el riesgo existe.

Es habitual encontrar en cámaras frigoríficas:

- Detectores lineales por haz (como el OSI-10).
- Sistemas de aspiración (VESDA) en instalaciones de alta criticidad.
- Detectores de calor en ciertas aplicaciones.
- Sistemas de rociadores automáticos diseñados para almacenamiento refrigerado o congelado.

## En tu ámbito de ingeniería

Como trabajas con proyectos de protección contra incendios, hay algo que siempre conviene recordar: **la temperatura ambiente no determina por sí sola la necesidad de detección**. El diseño debe basarse en el análisis del riesgo: carga combustible, ocupación, altura de almacenamiento, ventilación, características constructivas y requisitos normativos. Una cámara de congelados puede requerir un sistema de detección y extinción tan robusto como el de una bodega convencional, e incluso más, debido a las dificultades de acceso y a las condiciones operacionales.

---

**👤 Usuario** 00:35

y zonas humedas como saunas y duchas?

---

**🤖 ChatGPT** 00:33

Muy buena pregunta. Las **zonas húmedas** son uno de los ambientes donde más problemas dan los detectores automáticos, porque el vapor de agua puede provocar falsas alarmas o afectar el funcionamiento de algunos equipos. La solución depende del tipo de recinto.

## Duchas y camarines

En general, **no se recomienda instalar detectores de humo puntuales** dentro de los recintos de duchas.

El vapor puede:
- Generar falsas alarmas.
- Contaminar la cámara óptica del detector.
- Reducir su vida útil.

Lo habitual es proteger:
- Los pasillos de acceso.
- Los camarines.
- Los espacios contiguos.

Si el recinto de duchas debe protegerse por un requisito específico, normalmente se evalúa el uso de **detectores de calor** en lugar de humo, siempre que sean adecuados para el riesgo.

---

## Saunas

En un sauna la situación es aún más crítica.

Las temperaturas pueden superar los **80–100 °C**, con humedad elevada (especialmente en saunas de vapor).

Los detectores de humo convencionales no están diseñados para operar en esas condiciones.

En estos casos se suele optar por:
- Detectores de calor de alta temperatura, si corresponde.
- Detectores instalados fuera del recinto, protegiendo los accesos.
- Otras soluciones según el análisis de riesgo y las instrucciones del fabricante.

---

## Piscinas cubiertas

Aquí sí es frecuente encontrar detección, pero con precauciones.

Los desafíos son:
- Humedad elevada.
- Condensación.
- Ambientes corrosivos por el cloro.

Dependiendo de la altura y el tamaño del recinto, pueden utilizarse:
- Detectores puntuales con clasificación ambiental adecuada.
- Detectores lineales por haz.
- Sistemas de aspiración (VESDA) con accesorios para ambientes húmedos.

---

## ¿Y un detector lineal OSI-10?

En teoría puede instalarse en un ambiente húmedo si el equipo cuenta con el grado de protección adecuado (por ejemplo, una clasificación IP apropiada) y se siguen las recomendaciones del fabricante.

Sin embargo, **no suele ser una buena opción en saunas o duchas**, porque:
- el vapor puede atenuar el haz y generar falsas alarmas,
- la condensación sobre la óptica o el reflector puede producir fallas o señales de avería,
- los cambios bruscos de temperatura dificultan una operación estable.

---

## ¿Qué dice la NFPA 72?

La NFPA 72 no prohíbe expresamente instalar detectores en estos ambientes, pero sí establece un principio muy importante: los detectores deben seleccionarse e instalarse considerando las condiciones ambientales del lugar. Si el vapor, la humedad, la temperatura o la condensación pueden afectar su desempeño, debe elegirse otra tecnología o reubicar el detector.

### Resumen práctico

| Recinto | Recomendación habitual |
|---------|------------------------|
| Duchas | No instalar detectores de humo; proteger desde el exterior o evaluar detectores de calor si el riesgo lo justifica. |
| Sauna seco | Evitar detectores de humo; considerar detectores de calor de alta temperatura o protección desde el exterior. |
| Sauna de vapor | Generalmente evitar detectores dentro del recinto debido al vapor y la alta humedad. |
| Piscina cubierta | Sí es posible instalar detección, seleccionando equipos aptos para ambientes húmedos y corrosivos. |
| Cámaras frigoríficas | Sí pueden protegerse con detectores lineales, puntuales o de aspiración, según el diseño y las condiciones del recinto. |

En la práctica, en proyectos diseñados bajo la **NFPA 72** también es muy importante revisar la ficha técnica del detector. Muchas veces la norma permite una tecnología, pero el fabricante especifica límites de temperatura, humedad o condensación que hacen que un modelo determinado no sea adecuado para ese ambiente. Ese cruce entre la norma y las especificaciones del equipo es clave para un diseño correcto.

---

**👤 Usuario** 12:21

hay una parte del proyecto que se llama sala de lavado de bandejas, infiero que es una zona humeda, no obstante no se a que hace referencia, teniendo en cuenta que el proyecto es una planta de frutas congeladas

---

**🤖 ChatGPT** 12:19

Sí, por el contexto del plano y el tipo de industria, tu inferencia es bastante acertada.

En una **planta procesadora de frutas congeladas**, la "Lavadora de Bandejas" normalmente corresponde al área donde se lavan y sanitizan las bandejas (o bins, gavetas, bandejas de proceso) utilizadas durante la producción.

En tu plano se aprecia esta secuencia:

- Andén de bandejas.
- Lavadora de bandejas.
- Cámara de congelado N°2.
- Sala de procesos.

Eso coincide con el flujo típico de una planta IQF (Individual Quick Frozen):

1. La fruta sale de la sala de procesos.
2. Se congela.
3. Las bandejas o carros vacíos regresan.
4. Se lavan y sanitizan.
5. Se vuelven a utilizar.

## ¿Es una zona húmeda?

Prácticamente sí.

Una lavadora industrial de bandejas trabaja con:

- Agua a presión.
- Detergentes.
- Sanitizantes.
- En muchos casos agua caliente (60–80 °C).
- Lavados continuos durante la jornada.

Además, es muy común encontrar:

- Vapor.
- Condensación.
- Piso permanentemente mojado.
- Drenajes.
- Mangueras de lavado.

Desde el punto de vista de diseño de detección, se considera un ambiente húmedo.

## ¿Qué detector instalaría?

Aquí haría una evaluación del riesgo.

### Si el recinto es pequeño

Normalmente **no instalaría un detector de humo óptico** dentro de la sala.

¿Por qué?

Porque el vapor y la humedad pueden producir:

- falsas alarmas;
- contaminación de la cámara óptica;
- mayor frecuencia de mantenimiento.

En cambio, protegería los accesos o recintos adyacentes si la estrategia de detección lo permite.

---

### Si existe riesgo eléctrico importante

Por ejemplo:

- tableros,
- motores,
- bombas,
- túnel de lavado automático,

podría evaluarse un **detector de calor**, siempre que la estrategia de protección del proyecto y la normativa aplicable lo permitan.

---

## ¿Hay realmente riesgo de incendio?

Aunque parezca una zona "llena de agua", sí existe.

Los incendios suelen originarse en:

- motores de las cintas;
- tableros eléctricos;
- bombas;
- resistencias de calentamiento;
- cableado;
- variadores de frecuencia.

No suele incendiarse el agua ni las bandejas, sino los equipos eléctricos que hacen funcionar la lavadora.

---

## Algo que veo interesante en tu plano

La sala de lavado está inmediatamente al lado de una **cámara de congelados**.

Eso implica un cambio brusco de temperatura:

- vapor caliente en la lavadora;
- frío intenso en la cámara.

Ese gradiente favorece la condensación cerca de las puertas. Si instalas un detector de humo justo en ese sector, es probable que acumule humedad y requiera más mantenimiento o incluso presente falsas alarmas si no es el modelo adecuado.

## Si yo estuviera revisando este proyecto

Me haría estas preguntas antes de decidir la detección:

1. ¿La lavadora está completamente cerrada o es un equipo abierto?
2. ¿Produce vapor visible durante la operación?
3. ¿Hay extracción mecánica de aire?
4. ¿Cuál es la altura libre del recinto?
5. ¿La sala está clasificada como área de proceso húmedo por el mandante?
6. ¿Qué exige el criterio de diseño del proyecto (NFPA 72, FM Global, requerimientos del cliente, etc.)?

En muchas plantas de alimentos (Nestlé, Agrosuper, Carozzi, Hortifrut, entre otras), las áreas de lavado se tratan con mucho cuidado precisamente por el riesgo de falsas alarmas. Es habitual que se protejan los recintos contiguos o se empleen tecnologías distintas al detector óptico puntual cuando las condiciones ambientales son muy severas.

Si este proyecto corresponde a una planta nueva y estás definiendo la ingeniería de detección, puedo ayudarte a revisar el plano recinto por recinto y decirte qué tipo de detector recomendaría en cada área (cámaras de congelado, salas de proceso, lavado, andenes, túneles, cámaras de fruta, etc.) siguiendo criterios de la NFPA 72 y buenas prácticas de diseño industrial.

---

**👤 Usuario** 12:23

tiene 544m2 y la protegí con un lineal, peroestoy pensando en cambiarlo por sensores de temperatura tipo spot

---

**🤖 ChatGPT** 12:21

Creo que vas por un buen razonamiento, pero antes de cambiarlo haría una evaluación un poco más profunda.

Con **544 m²**, el área ya es considerable, pero el factor decisivo no es la superficie, sino el ambiente de operación.

### Si realmente es una sala de lavado de bandejas

Por lo que muestra el plano, es probable que exista:

- Lavado continuo con agua.
- Vapor.
- Alta humedad.
- Condensación.
- Cambios bruscos de temperatura por la cercanía a la cámara de congelados.

En ese escenario, **un detector lineal de humo (OSI-10)** puede no ser la mejor alternativa. El vapor puede atenuar el haz y provocar falsas alarmas o fallas por suciedad y condensación en la óptica o el reflector.

### ¿Y un detector de temperatura spot?

Aquí hay que tener cuidado.

Un detector de calor:

**Ventajas**
- No le afecta el vapor.
- Tolera mucho mejor la humedad.
- Requiere menos mantenimiento en ambientes de lavado.

**Desventajas**
- Detecta el incendio bastante más tarde que un detector de humo.
- Si la carga combustible es principalmente cartón, pallets o plásticos, el incendio puede estar bastante desarrollado antes de alcanzar la temperatura de disparo.

Por eso, no conviene cambiarlo únicamente porque el ambiente sea húmedo; hay que preguntarse si la estrategia de detección sigue cumpliendo el objetivo del proyecto.

### Lo que yo revisaría primero

Antes de decidir entre lineal o calor, respondería estas preguntas:

- ¿La lavadora genera vapor constantemente o solo en ciertos ciclos?
- ¿La sala tiene extracción mecánica eficiente?
- ¿La altura libre supera los 8 m?
- ¿El techo permanece con condensación?
- ¿Hay equipos eléctricos importantes dentro del recinto?
- ¿La memoria de cálculo o las especificaciones del proyecto exigen detección por humo o solo detección automática?

### Mi impresión viendo el plano

Si esa sala efectivamente funciona como un área de lavado industrial de alimentos, **yo sería bastante reacio a dejar un detector lineal de humo atravesando todo el recinto** sin conocer las condiciones reales de operación.

En una planta de alimentos es más común ver que:

- las salas de proceso húmedo se protegen con detectores de calor adecuados al riesgo, o
- la detección de humo se ubica en áreas adyacentes donde el ambiente es más estable.

### Hay otro aspecto importante

¿Bajo qué norma estás diseñando el sistema?

- ¿NFPA 72?
- ¿NCh 935/1?
- ¿FM Global?
- ¿Una especificación del cliente (por ejemplo, Hortifrut, Frusan, Dole, etc.)?

La respuesta puede cambiar bastante. Hay clientes industriales que, por política corporativa, exigen detección por humo incluso en áreas complejas y optan por tecnologías especiales (como detectores de aspiración con filtrado) en lugar de detectores de calor.

Si me dices además:
- la **altura** de esa sala (se ve grande, pero no la puedo medir en el plano),
- si la lavadora trabaja con **agua fría o caliente**,
- y qué **marca/modelo de central** estás utilizando (Notifier, Edwards, Bosch, Simplex, etc.),

podría darte una recomendación mucho más precisa sobre qué tecnología usaría en ese recinto.

---

**👤 Usuario** 12:24

la otra opción seria un sensore tipo lapiz para ambientes humedos y canalizaciones tipo anzi

---

**🤖 ChatGPT** 12:22

Esa opción, de hecho, **me parece más sólida que cambiar directamente a detectores de calor**, siempre que el ambiente lo permita.

Lo que describes corresponde a un **detector lineal de temperatura (heat sensing cable o cable sensor tipo lápiz)**, instalado con canalización adecuada para ambientes húmedos (por ejemplo, conduit ANSI/galvanizado o PVC según el área y los requisitos sanitarios).

Las ventajas en una sala de lavado son importantes:

- Es prácticamente inmune al vapor y la condensación.
- Tolera lavado frecuente y alta humedad.
- No presenta falsas alarmas por vapor como un detector de humo.
- Permite proteger equipos específicos o zonas de mayor riesgo (motores, tableros, túneles de lavado, etc.).
- Requiere poco mantenimiento.

Sin embargo, hay un aspecto clave:

### Si te refieres a un cable detector lineal de temperatura

Este **no reemplaza directamente** a un detector lineal de humo desde el punto de vista de desempeño. Su función es detectar el aumento de temperatura, por lo que la detección será más tardía que la de un detector de humo.

Por eso, es una solución muy buena cuando:
- el ambiente hace inviable la detección por humo;
- el principal riesgo es eléctrico o de maquinaria;
- la detección temprana por humo no es técnicamente confiable.

### ¿Y detectores de calor spot o cable detector?

Si tuviera que elegir para una sala de lavado industrial:

- Si la altura es baja (3–5 m) y el riesgo está distribuido → detectores de calor puntuales pueden ser suficientes.
- Si la sala es grande, con equipos alineados, túneles de lavado o transportadores → **el cable detector lineal de temperatura suele ser una solución más elegante**, porque protege de forma continua y soporta muy bien el ambiente.

### Hay una alternativa que muchas veces se utiliza

En la industria alimentaria es común combinar tecnologías:

- Áreas secas → detectores de humo.
- Áreas húmedas de lavado → cable detector lineal de temperatura o detectores de calor.
- Salas eléctricas anexas → detectores de humo.

Así se evita tener falsas alarmas en las zonas de proceso sin dejar de contar con detección temprana donde realmente es efectiva.

## En tu proyecto

Si yo estuviera revisando esta ingeniería, **descartaría primero el OSI-10** en esa sala si realmente existe vapor permanente.

Luego evaluaría entre:

1. Detector de calor puntual (si la geometría y la altura lo permiten).
2. Cable detector lineal de temperatura (si el riesgo está asociado a la maquinaria o si la sala es extensa).
3. Solo dejaría detección por humo si pudiera demostrar que el ambiente no genera condensación ni vapor que afecte al detector.

Una última pregunta: cuando dices "sensor tipo lápiz", ¿te refieres a un **cable detector lineal de temperatura** (como Protectowire, SafeLine, Thermocable, etc.) o a un **detector de calor puntual cilíndrico** (que algunos fabricantes llaman "tipo lápiz")? Dependiendo de cuál sea, la recomendación cambia un poco.

---

**👤 Usuario** 12:25

me refiero a este tipo de snesores [https://grupoalmma.cl/incendio/20100898-302-epm-135-detector-termico-135f.html](https://grupoalmma.cl/incendio/20100898-302-epm-135-detector-termico-135f.html)

---

**🤖 ChatGPT** 12:23

¡Ahora entiendo! No te referías a un cable detector, sino al **302-EPM-135** (serie 302), un detector térmico de temperatura fija con compensación de velocidad, herméticamente sellado y diseñado para ambientes severos, humedad e incluso atmósferas peligrosas. citeturn0search0turn0search13

En ese caso, creo que es una alternativa mucho más interesante para la sala de lavado que un detector lineal de humo.

### ¿Por qué?

Ese detector fue diseñado precisamente para condiciones donde un detector convencional tendría problemas:

- Humedad elevada.
- Condensación.
- Lavados frecuentes.
- Ambientes corrosivos.
- Instalación en conduit rígido (ANSI/RMC o IMC, según las especificaciones del proyecto).
- Carcasa sellada y resistente a la corrosión. citeturn0search0turn0search13

Eso calza bastante bien con una sala de lavado de bandejas en una planta de alimentos.

## Lo único que me genera una duda

Mencionaste que el recinto tiene **544 m²**.

Aquí la pregunta ya no es el tipo de detector, sino la **cantidad**.

La NFPA 72 permite espaciamientos típicos de hasta **50 ft (15,2 m)** para detectores de calor en condiciones estándar y techo liso, pero ese espaciamiento debe ajustarse según:

- altura del techo;
- vigas;
- pendientes;
- temperatura ambiente;
- obstrucciones.

Por eso no basta con poner "un detector" o "dos detectores"; habría que hacer la distribución conforme a la norma.

## Yo, para este proyecto, haría algo así

Si se confirma que:

- es un proceso con vapor constante;
- hay lavado permanente;
- existe condensación;
- la altura no es excesiva;

probablemente cambiaría el OSI-10 por detectores térmicos tipo 302-EPM-135 distribuidos según NFPA 72.

Me parece una solución más robusta para ese ambiente que mantener un detector lineal de humo expuesto al vapor.

## Lo que revisaría antes de cerrar el diseño

Hay un detalle que puede cambiar completamente la decisión:

**¿La sala de lavado está protegida por rociadores automáticos?**

Si el recinto tiene cobertura completa de rociadores y el objetivo del sistema de detección es principalmente **generar la alarma** (más que una detección ultratemprana), el uso de detectores térmicos en un ambiente húmedo suele ser una decisión técnicamente defendible.

En cambio, si el proyecto exige **detección temprana de humo** por un criterio del mandante o una aseguradora (por ejemplo, FM Global), entonces habría que evaluar otras tecnologías en lugar de pasar directamente a detectores térmicos.

### Una última observación

Como sé que estás desarrollando la ingeniería del proyecto, yo dejaría registrada la justificación en la memoria de diseño, por ejemplo:

> "La sala de lavado de bandejas corresponde a un ambiente de proceso húmedo con presencia de vapor y condensación, condiciones que pueden afectar el desempeño de detectores de humo fotoeléctricos o lineales. Por ello se seleccionan detectores térmicos herméticos tipo 302-EPM-135, adecuados para ambientes húmedos y corrosivos, manteniendo la cobertura de acuerdo con los criterios de espaciamiento establecidos por NFPA 72 y las recomendaciones del fabricante."

Ese tipo de justificación suele responder de antemano la pregunta que hace un revisor sobre por qué no se utilizó detección por humo en ese recinto.

---

**👤 Usuario** 19:17

respecto a la escala en el plano el emplazamiento completo me cupió en formato A0 pero la escala me da 1:160, estaria OK o es una escala muy rebuscada=

---

**🤖 ChatGPT** 19:15

No me parece una escala rebuscada. De hecho, en proyectos industriales grandes **1:160 es perfectamente aceptable** si cumple con el objetivo principal: que el plano sea legible.

Hay que distinguir entre las escalas "normalizadas" y las escalas "de presentación".

### Desde el punto de vista normativo

Las normas de dibujo técnico (ISO 5455 y su equivalente chilena) establecen escalas preferentes como:

- 1:100
- 1:125
- 1:200
- 1:250
- 1:500

**1:160 no es una escala preferente**, pero tampoco está prohibida. Es bastante común que, en proyectos de ingeniería, AutoCAD termine arrojando escalas como:

- 1:75
- 1:150
- 1:160
- 1:175

simplemente porque el proyecto debe ajustarse a un formato específico.

### En protección contra incendios

He visto muchas veces:

- Plantas generales en 1:200
- Plantas por sector en 1:100
- Detalles en 1:50
- Detalles constructivos en 1:20 o 1:10

Si tu planta completa solo cabe en A0 a 1:160, yo me preguntaría:

> ¿A 1:200 todavía se distinguen claramente los detectores, las canalizaciones, las etiquetas y las cotas?

Si la respuesta es **no**, entonces 1:160 está totalmente justificado.

### Lo que normalmente revisan

Los revisores rara vez objetan una escala no preferente. Lo que sí objetan es:

- textos ilegibles;
- simbología muy pequeña;
- imposibilidad de seguir las canalizaciones;
- cotas que no se leen;
- equipos superpuestos.

Si en 1:160 todo se lee bien, probablemente nadie hará observaciones.

### Una alternativa que a mí me gusta mucho

Cuando el proyecto es muy grande, suelo hacer:

- Plano general en **1:200** (para mostrar el emplazamiento completo).
- Planos sectorizados en **1:100** o **1:125** (para la ejecución).

Por ejemplo, en tu planta podrías tener:

- Plano A-01: Planta General Detección de Incendios (1:200).
- Plano A-02: Sector Procesos (1:100).
- Plano A-03: Cámaras de Congelados (1:100).
- Plano A-04: Sala de Lavado y Servicios (1:100).

Así el plano general sirve para entender el sistema completo y los planos sectorizados facilitan la construcción.

### Mi opinión para tu caso

Como conozco un poco el proyecto (cámaras de congelados, sala de procesos, lavado de bandejas, etc.), **yo no tendría problema en entregar un A0 a escala 1:160** si:

- las etiquetas se leen claramente (idealmente con altura impresa de 2,5 a 3 mm como mínimo);
- la simbología de detectores, módulos y pulsadores es identificable;
- las canalizaciones no quedan demasiado juntas;
- la leyenda indica claramente "ESCALA 1:160".

Si fuera un plano para aprobación municipal o arquitectura, intentaría ajustarme a una escala preferente. Pero para un plano de ingeniería de detección de incendios, donde prima la claridad de la información, **la legibilidad es más importante que utilizar una escala "bonita"**. Yo preferiría un plano perfectamente legible a 1:160 que uno a 1:200 donde haya que hacer zoom para entender el recorrido de los circuitos.

---

**👤 Usuario** 19:26

como le dibujo fondo a un sensor? ahora se me ve la canalización por debajo

---

**🤖 ChatGPT** 19:24

Eso pasa mucho en AutoCAD cuando las canalizaciones pasan por debajo de los bloques de los dispositivos. Hay varias formas de solucionarlo, pero unas son mucho mejores que otras.

### Opción 1 (la que recomiendo): Background Mask en el bloque

Si tu símbolo es un bloque con atributos:

1. Entra al editor de bloques (`BEDIT`).
2. Selecciona el texto o el atributo.
3. En Propiedades activa **Background Mask** (Máscara de fondo).
4. Ajusta el margen (Offset) entre 1.1 y 1.5.

Esto solo oculta lo que está detrás del texto, no del símbolo completo.

---

### Opción 2 (la más profesional): Wipeout

Si quieres que todo el símbolo tape la canalización:

1. Escribe `WIPEOUT`.
2. Dibuja un polígono o rectángulo del tamaño del detector.
3. Envía el Wipeout al fondo del bloque:
   - `DRAWORDER`
   - Bring to Front (el Wipeout)
   - Luego el símbolo encima.

Quedaría así:

```
Canalización -------------------------

           █████████
           █ Sensor█
           █████████
```

En realidad, el rectángulo blanco está ocultando la línea.

Si el Wipeout se ve con un marco, escribe:

```
WIPEOUTFRAME
```

y coloca:

- `0` → no se ve ni se imprime.
- `2` → se ve en pantalla pero no se imprime (es la opción que más uso).

---

### Opción 3: Hatch sólido blanco

Otra técnica muy utilizada:

- Dibuja un rectángulo.
- Haz un `HATCH` sólido.
- Color **255 (blanco)** o color de fondo.
- `DRAWORDER` → Send to Back del símbolo.

Es útil si el plano siempre se imprime con fondo blanco.

---

## ¿Qué usan las ingenierías?

En planos de detección de incendios (Notifier, Edwards, Bosch, Siemens, etc.), lo más habitual es:

- El bloque del detector incorpora un **WIPEOUT**.
- El símbolo queda limpio.
- Las canalizaciones parecen "terminar" en el detector.

Se ve mucho más profesional.

## Mi recomendación para tus bloques

Como estás armando una biblioteca para este proyecto, **editaría cada bloque (detectores, pulsadores, módulos, sirenas, etc.) e incorporaría un WIPEOUT**. Lo haces una sola vez y después todos los planos quedan limpios sin tener que estar ocultando líneas manualmente.

Es una práctica muy común en planos de ingeniería eléctrica y de detección de incendios, y ahorra muchísimo tiempo en proyectos futuros.

---

**👤 Usuario** 19:28

si me funcionó el wipeout pero el poligono quedó con el borde blanco

---

**🤖 ChatGPT** 19:26

Perfecto, eso es completamente normal. Lo que estás viendo es el **marco del WIPEOUT**, no se va a imprimir (dependiendo de la configuración), pero puede molestar al trabajar.

Tienes tres opciones con el comando:

```text
WIPEOUTFRAME
```

o en versiones más nuevas:

```text
FRAME
```

Los valores son:

- `0` → No se muestra el borde y no se imprime.
- `1` → Se muestra el borde y se imprime (normalmente no se usa).
- `2` → Se muestra el borde en pantalla, pero no se imprime. Esta es la opción que más utilizan los dibujantes porque permite seleccionar el WIPEOUT fácilmente.

Si el borde es **blanco** y lo ves en pantalla, probablemente está en `1`. Prueba:

```text
WIPEOUTFRAME
```

Luego escribe:

```text
0
```

y presiona Enter.

Si más adelante necesitas editar el WIPEOUT y no puedes seleccionarlo porque el marco está oculto, cambia temporalmente a:

```text
WIPEOUTFRAME = 2
```

edítalo y luego vuelve a `0`.

### Un consejo para tus bloques

Como estás desarrollando un proyecto de detección bastante grande, yo dejaría los WIPEOUT dentro de cada bloque y trabajaría con `WIPEOUTFRAME = 2`. Así los marcos no se imprimirán, pero siempre podrás seleccionar y modificar los bloques sin complicaciones. Es la forma en que trabajan muchas oficinas de ingeniería con bibliotecas de símbolos.

---

**👤 Usuario** 19:30

puedo hacer el wipeout circular?

---

**🤖 ChatGPT** 19:28

Sí, pero **no directamente**. El comando `WIPEOUT` solo permite crear polígonos (rectangulares o con lados rectos), no círculos.

Sin embargo, tienes varias alternativas:

### Opción 1: Polígono de muchos lados (la más utilizada)

Si tu detector es circular, crea un polígono de 24, 36 o incluso 72 lados.

1. Escribe `POLYGON`.
2. Ingresa `36` lados (o más).
3. Elige el centro del detector.
4. Selecciona `Inscribed` o `Circumscribed`.
5. Dale el radio del detector.
6. Convierte ese polígono en `WIPEOUT` con el comando `WIPEOUT` > `Polyline`.

Visualmente se verá como un círculo perfecto al imprimir.

---

### Opción 2: Hatch sólido blanco

Puedes dibujar un **círculo** y aplicarle un `HATCH` sólido blanco. Luego:

- `DRAWORDER` → Bring to Front (el hatch).
- `DRAWORDER` → Bring to Front (el símbolo del detector).

Es muy limpio, pero depende de que el fondo de impresión sea blanco.

---

### Opción 3: Express Tools (si las tienes)

Algunas versiones de AutoCAD incluyen la opción de crear un WIPEOUT a partir de una polilínea cerrada:

1. Dibuja una polilínea que aproxime un círculo.
2. Ejecuta `WIPEOUT`.
3. Elige la opción **Polyline**.

---

## ¿Qué haría yo?

Para una biblioteca de símbolos PCI, usaría un **polígono de 36 lados** como WIPEOUT dentro del bloque. Es prácticamente indistinguible de un círculo, imprime perfecto y no depende del color de fondo.

Además, como tus detectores spot son circulares, todos quedarán con un acabado mucho más profesional y la canalización desaparecerá justo debajo del símbolo, que es exactamente como se ven los planos de fabricantes como Notifier, Edwards o Siemens.

---

**👤 Usuario** 20:58

como dejo siempre los texto en  posicion correcta? es posible?

---

**🤖 ChatGPT** 20:56

Sí, y de hecho es una de las cosas que más mejora la calidad de un plano. Hay varias formas, dependiendo de qué entiendas por "posición correcta".

## Si te refieres a que el texto siempre quede horizontal

En AutoCAD escribe:

```text
TEXTALIGNMODE
```

o revisa la variable:

```text
MIRRTEXT
```

Pero si usas textos normales o MTEXT, lo ideal es que el texto tenga una **rotación de 0°** y que el UCS esté en World.

---

## Si te refieres a que al girar un bloque el texto no gire

Esta es la mejor opción para símbolos de detección.

Si el texto es un **atributo (ATTDEF)** dentro del bloque:

1. Entra a `BEDIT`.
2. Selecciona el atributo.
3. En Propiedades activa:
   - `Lock Position = Yes` (para que no se mueva accidentalmente).
4. Activa la opción **Match Orientation to Layout** (si tu versión la tiene).

Así, aunque el bloque gire, el texto permanece legible en el Layout.

---

## Si son bloques dinámicos

Puedes agregar un parámetro de rotación y configurar el atributo para que mantenga su orientación.

---

## Si hablas de los textos de canalizaciones

Por ejemplo:

```
L1-SLC
```

que siempre quieres sobre la línea.

Yo uso esta técnica:

- Justificación: **Middle Center**.
- Rotación: igual a la línea.
- Un pequeño desplazamiento (Offset) de 2 o 3 mm.

Así todos quedan iguales.

---

## Si quieres que TODOS los textos del plano sean legibles desde abajo o desde la derecha

Existe una herramienta excelente:

```text
TORIENT
```

(Tools Express)

Seleccionas los textos y AutoCAD los orienta para que puedan leerse correctamente según el sentido del plano.

Es muy utilizada en planos eléctricos y sanitarios.

---

# Si yo estuviera armando tu plantilla DWG

Como sé que este proyecto ya es bastante grande, dejaría una plantilla con:

- Estilo de texto único (Arial o Romans).
- Altura anotativa (si trabajas anotativo) o fija.
- Justificación Middle Center para etiquetas.
- Todos los detectores como bloques con atributos.
- WIPEOUT incorporado.
- Layer exclusivo para textos.
- Layer exclusivo para símbolos PCI.

Así, cuando insertes un detector, el texto ya vendrá perfectamente ubicado y no tendrás que acomodarlo uno por uno.

**Una duda:** ¿los textos que quieres mantener "correctos" son los **ID de los detectores** (D-101, D-102, etc.) o las **etiquetas de las canalizaciones/circuitos**? Dependiendo de cuál sea, hay un método más eficiente.

---
