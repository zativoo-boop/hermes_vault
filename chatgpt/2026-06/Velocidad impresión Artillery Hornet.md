---
title: "Velocidad impresión Artillery Hornet"
date: 2026-06-14T21:04:53.801467
model: auto
chatgpt_id: 6a2f4f28-98c4-83e9-bdc9-f1dd08eea96a
starred: None
archived: False
tags: [chatgpt]
---

# Velocidad impresión Artillery Hornet

**👤 Usuario** 21:05

sabes que velocidad aguanta una artillery hornet? necesito hacer una impresión super rapida, es un triangulo extruido 3cm y como de 15cm de largo

---

**🤖 ChatGPT** 21:04

Sí. La Artillery Hornet no es una impresora especialmente rápida, pero para una pieza tan simple (un prisma triangular de 30 mm de alto y 150 mm de largo) puedes exprimirla bastante más que los valores que muestras.

Tus velocidades actuales son bastante conservadoras:

- Perímetros: 45 mm/s
- Relleno: 50 mm/s
- Travel: 130 mm/s

Yo probaría algo así:

| Parámetro | Actual | Rápido |
|------------|---------|---------|
| Perímetros | 45 | 70-80 mm/s |
| Small perimeters | 25 | 40 mm/s |
| External perimeters | 25 | 40-50 mm/s |
| Infill | 50 | 90-120 mm/s |
| Solid infill | 50 | 80-100 mm/s |
| Travel | 130 | 180-220 mm/s |
| Primera capa | 20 | 25-30 mm/s |

Además:

- Altura de capa: 0,28 mm (si usas boquilla 0,4)
- Ancho de línea: 0,48 mm
- Infill: 5-10% si no requiere resistencia.
- 2 perímetros en lugar de 3.
- Desactiva ironing.
- Usa relleno Lines o Lightning si tu slicer lo permite.

Lo que realmente limita la Hornet no suele ser la velocidad configurada, sino la aceleración.

Revisa estos valores:

- Aceleración impresión: 1500-2000 mm/s²
- Travel: 2500-3000 mm/s²

Si están en 500-800 mm/s², aunque pongas 100 mm/s nunca llegará a esa velocidad en una pieza de 15 cm.

Para una pieza como la que describes, incluso podrías imprimirla acostada, con:
- 0,28 mm de capa
- 2 perímetros
- 5% de relleno
- 80 mm/s

y probablemente terminar en menos de la mitad del tiempo respecto a un perfil estándar.

¿Qué boquilla estás usando? ¿0,4 mm o tienes alguna 0,6 mm? Porque con una 0,6 mm podrías reducir el tiempo de impresión de ese triángulo casi otro 30-40% sin que se note mucho en la calidad.

---

**👤 Usuario** 21:06

usaré 0,36 de altura incluso estaba pensando en hacerla en 0,4 directamente

---

**🤖 ChatGPT** 21:05

Si la pieza es funcionalmente simple y te importa más el tiempo que la estética, yo me atrevería con 0,4 mm de altura de capa, pero hay un detalle importante:

- Con boquilla 0,4 mm, la regla general es no superar el **80% del diámetro de la boquilla**, es decir **0,32 mm**.
- A 0,36 mm ya estás un poco fuera de especificación, aunque muchas impresoras lo imprimen sin problemas.
- A 0,40 mm con boquilla 0,4 mm estás en el límite absoluto y dependerá mucho de la nivelación y del flujo.

Para una Artillery Hornet yo probaría primero:

- Boquilla: 0,4 mm
- Altura capa: **0,32 mm**
- Ancho línea: 0,48 mm
- Velocidad: 80 mm/s
- Infill: 5%
- 2 perímetros

Ese perfil suele ser bastante seguro.

Ahora bien, si el triángulo es algo tipo una cuña o un soporte de 150 mm de largo y no necesitas una superficie bonita, puedes probar directamente 0,4 mm de capa. Lo peor que puede pasar es:
- Acabado más tosco.
- Menor adherencia entre capas.
- Más riesgo de pequeñas subextrusiones.

Pero para una pieza de prueba rápida probablemente salga bien.

Otro truco que te hará ganar mucho más tiempo que subir de 0,32 a 0,4 mm es aumentar el ancho de línea:

- Capa: 0,32 mm
- Ancho línea: **0,6 mm**

Con eso el slicer genera menos trayectorias y la pieza se imprime muy rápido.

¿Qué material vas a usar? PLA, PETG o ABS. Con PLA la Hornet suele aguantar bastante castigo y podrías imprimir ese triángulo a 80-100 mm/s sin demasiados problemas. 👍

---

**👤 Usuario** 21:07

si pla

---

**🤖 ChatGPT** 21:07

Con PLA tienes bastante margen para experimentar. Para una pieza tan sencilla yo intentaría algo agresivo:

- Altura de capa: **0,36 mm** (primero)
- Ancho de línea: **0,52 - 0,60 mm**
- Perímetros: **80 mm/s**
- Infill: **100-120 mm/s**
- Travel: **180-200 mm/s**
- Primera capa: **25 mm/s**
- Temperatura: **210-220°C** (dependiendo del PLA)

Antes de lanzarte a 0,4 mm de capa, revisa si tu slicer te muestra alguna advertencia. Con boquilla de 0,4 mm muchos perfiles limitan la altura máxima a 0,32 mm, pero en la práctica algunas máquinas imprimen 0,36 mm sin drama.

También revisa el **caudal volumétrico**. La Hornet tiene un hotend relativamente básico. Si intentas 0,4 mm de capa, 0,6 mm de ancho y 100 mm/s, estarías pidiendo:

**0,4 × 0,6 × 100 = 24 mm³/s**

Eso está muy por encima de lo que puede fundir una Hornet de serie.

En cambio:

**0,36 × 0,6 × 60 = 13 mm³/s**

Ya es mucho más realista.

Para una pieza de 15 cm de largo, el cuello de botella probablemente será el caudal del hotend y no la velocidad configurada.

Si me dices:
- boquilla (¿0,4 mm?)
- dimensiones exactas del triángulo (base × altura × largo)
- porcentaje de relleno

te puedo estimar cuánto demorará con 0,2 mm, 0,32 mm y 0,36 mm para ver si vale la pena forzar la máquina. 👍

---

**👤 Usuario** 21:21

tengo este error pero en ningun parametro encuentro 0.35mm

---

**🤖 ChatGPT** 21:20

Eso parece ser **PrusaSlicer o SuperSlicer**, y el error indica que el **ancho de extrusión del soporte (support material extrusion width)** quedó configurado en 0,35 mm, aunque no necesariamente aparezca en la sección de velocidades.

Busca en:

**Print Settings → Advanced → Extrusion Width**

o

**Print Settings → Support Material → Advanced**

Dependiendo de la versión puede aparecer como:

- Default extrusion width
- Support material extrusion width
- Support material interface extrusion width

Muchas veces está configurado en **0** (automático), pero si en algún momento cargaste un perfil o modificaste un parámetro avanzado, pudo quedar fijado en 0,35 mm.

La razón del error es que estás intentando imprimir a **0,36 mm de altura de capa**, pero el slicer detecta que el soporte usaría una línea de **0,35 mm de ancho**, algo físicamente imposible porque el ancho de línea debería ser mayor o igual a la altura de capa.

Una forma rápida de encontrarlo es:

1. Ve a la caja de búsqueda del slicer.
2. Escribe **0.35**.
3. Revisa todos los parámetros que aparezcan.

O busca directamente:

**"support material extrusion width"**

Si no vas a usar soportes en esa pieza, también puedes simplemente desactivar:

**Generate Support Material**

y el error debería desaparecer.

Por curiosidad, ¿estás usando PrusaSlicer, SuperSlicer o OrcaSlicer? Porque te puedo indicar exactamente dónde está el parámetro según el slicer. 👍

---

**👤 Usuario** 21:22

lo cambié a 36 pero me da el mismo error ahora con 36, deberia ser superior?

---

**🤖 ChatGPT** 21:21

Sí. El **ancho de extrusión debe ser mayor que la altura de capa**.

Si estás imprimiendo a **0,36 mm de altura**, poner el ancho de extrusión en **0,36 mm** sigue siendo problemático porque la boquilla estaría depositando un hilo tan alto como ancho, algo que el slicer considera no imprimible o muy poco fiable.

Prueba con alguno de estos valores:

- 0,45 mm (mínimo razonable)
- 0,48 mm (valor típico para boquilla 0,4)
- 0,52 mm
- 0,60 mm (si buscas velocidad)

De hecho, para una impresión rápida con boquilla de 0,4 mm yo usaría:

- Altura de capa: 0,36 mm
- Ancho de línea: 0,55-0,60 mm

Ahora, si cambiaste el valor a 0,36 y el error persiste, puede que exista **otro parámetro de soporte** en 0,36 mm. El mensaje menciona específicamente:

> support_material_extrusion_width

No necesariamente es el mismo parámetro que modificaste.

Te recomiendo:
1. Ir a la búsqueda del slicer.
2. Escribir **support_material_extrusion_width** o simplemente **support**.
3. Buscar cualquier ancho de extrusión de soporte que esté en 0,35 o 0,36.
4. Ponerlo en **0** (automático) o en **0,45-0,50 mm**.

Si me mandas una captura de la sección **Advanced → Extrusion Width** o me dices si es **PrusaSlicer, SuperSlicer u OrcaSlicer**, te indico exactamente cuál está causando el error. 👍

---

**👤 Usuario** 21:24

ok lo logré peero ahora me da este otro error

---

**🤖 ChatGPT** 21:23

¡Bien! Ya pasaste el problema del ancho de extrusión. 😄

Este nuevo error significa algo distinto:

> **Conflicts in G-code paths have been detected at layer 110**

El slicer detectó que dos objetos ocupan el mismo espacio físico en esa capa. Veo además:

> **(Stand.stl <-> Stand.stl)**

Lo que sugiere que tienes **dos copias del mismo STL** sobre la cama y que en alguna altura comienzan a intersectarse.

Las causas más comunes son:

### 1. Tienes dos piezas superpuestas
A veces al importar un STL dos veces, una queda exactamente encima de la otra.

Revisa la lista de objetos y verifica que no existan dos "Stand.stl".

### 2. Estás imprimiendo varias copias muy juntas
Si activaste impresión secuencial ("Complete individual objects"), el slicer necesita espacio para que el cabezal no choque con una pieza terminada.

Prueba:
- Seleccionar todos los objetos.
- Click derecho → Arrange.
- O separarlos unos 20-30 mm.

### 3. El modelo se intersecta consigo mismo
Si copiaste, espejaste o escalaste una pieza, puede haber quedado parcialmente dentro de otra.

### 4. Estás usando "Complete Individual Objects"
Esta es la que más me tinca.

Busca en:

**Print Settings → Output Options → Complete individual objects**

o

**Sequential Printing**

Si está activado:
- Desactívalo.
- Vuelve a laminar.

---

Una pista importante es el texto:

> **jump to Stand.stl**

Haz clic ahí. Normalmente el slicer te lleva directamente al objeto conflictivo y suele mostrar en rojo la zona del problema.

¿Estás imprimiendo una sola pieza o varias copias del triángulo a la vez? Si me muestras una captura completa de la cama del slicer, probablemente encuentre el problema en segundos. 👍

---
