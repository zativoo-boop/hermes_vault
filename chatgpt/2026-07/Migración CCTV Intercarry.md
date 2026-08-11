---
title: "Migración CCTV Intercarry"
date: 2026-07-07T11:14:41.055264
model: auto
chatgpt_id: 6a4d17d3-7b94-83e9-9c34-d2265381d126
starred: None
archived: False
tags: [chatgpt]
---

# Migración CCTV Intercarry

**👤 Usuario** 11:16

te acuerdas de proyecto migración cctv de intercarry??

---

**🤖 ChatGPT** 11:14

Sí, me acuerdo. El contexto que tengo es el siguiente:

- El proyecto es la migración de CCTV de Intercarry.
- Estuvo suspendido durante varios meses porque la red MPLS no estaba operativa.
- El nuevo encargado por parte del cliente es Fabio.
- Quedaron a la espera de la confirmación de que la MPLS estuviera funcionando para poder actualizar la Carta Gantt y reiniciar el proyecto.

Si mal no recuerdo, era uno de tus proyectos prioritarios en este período.

¿En qué etapa estás ahora? ¿Ya habilitaron la MPLS y retomaron la migración, o necesitas ayuda con algún documento, planificación, informe o correo relacionado con el proyecto?

---

**👤 Usuario** 11:17

si ya habilitaron la mpls, en su momento me ayudaste a calcular el consumo en watts de los equipos a trasladas, ahora el encargado me pide si tenemos requerimiento electricos para que los pueda ejecutar mantención antes de trasladar lo equipos:



### Consumo eléctrico estimado de los equipos a trasladar

A continuación, el consumo eléctrico aproximado (valores referenciales de ficha técnica, se agregó un 20% de holgura en el cálculo por cualquier eventualidad) de los equipos que se trasladarán desde Lo Espejo al nuevo rack en Vicuña Mackenna:

- **3 × Servidores DSS7016DR-S2:** \~250 W c/u → **750 W**
- **2 × Estaciones de trabajo:** \~150 W c/u → **300 W**
- **2 × Joysticks DHI-NKB5000-F:** \~20 W c/u → **40 W**
- **10 × Monitores profesionales:**  \~100 W c/u → **1.000 W**
- **Switch Dahua 24 puertos:** \~80 W → **80 W**
- **Matriz / processor de videowall Dahua:** \~300 W → **300 W**
- **Otros periféricos y materiales (PDU, controladores, etc.):** \~100 W → **100 W**

**Subtotal estimado:** **2.570 W**

Aplicando un **20% adicional de holgura** para picos de consumo y tolerancias:
**Total con 20%:** **3.084 W** ≈ **3,1 kW**





me puedes confirmar de cuantos KVA es la UPS que instalaran, y que es lo que requieres para realizar esa instalacion e integracion a los circuitos electricos de la sala

---

**🤖 ChatGPT** 11:16

Sí. Con esos consumos ya tienes una buena base para responder, pero hay dos puntos importantes:

1. El consumo de 3,1 kW es la potencia requerida por los equipos, no el tamaño de la UPS.
2. Para definir la UPS hay que conocer su factor de potencia (PF). Las UPS modernas suelen tener PF entre 0,9 y 1,0.

Con un consumo de 3,1 kW:

- Si la UPS tiene PF = 1,0 → mínimo 3,1 kVA.
- Si la UPS tiene PF = 0,9 → mínimo 3,45 kVA.

En la práctica, no instalaría una UPS de 3 kVA porque trabajaría prácticamente al límite. Lo razonable sería una UPS de 5 kVA (o superior), dejando capacidad para crecimiento, autonomía y evitando operar sobre el 80% de carga.

Respecto a los requerimientos eléctricos que normalmente solicitaría antes de la integración, serían los siguientes:

- Un circuito eléctrico dedicado para la UPS.
- Alimentación en 220 Vac, 50 Hz.
- Capacidad suficiente para soportar al menos 3,1 kW de carga continua (idealmente con margen de crecimiento).
- Protecciones eléctricas dedicadas (interruptor termomagnético y diferencial, según el diseño eléctrico de la sala).
- Punto de conexión ubicado junto al rack donde se instalará la UPS.
- Barra de puesta a tierra disponible y certificada para la conexión de la UPS y del rack.
- Espacio físico para la instalación de la UPS (rackeable o tipo torre, según el modelo que se suministre).
- Canalizaciones disponibles para la alimentación de entrada y salida de la UPS hacia los equipos del rack.
- Condiciones ambientales acordes al fabricante (temperatura, ventilación y humedad).

Si la UPS será integrada a los circuitos de la sala, además se debe considerar:

- Transferencia de la carga desde el circuito existente hacia la salida protegida de la UPS.
- Identificación y etiquetado de los nuevos circuitos.
- Coordinación de una ventana de mantenimiento para realizar el cambio sin afectar la operación.

Una observación sobre el cálculo que enviaste: los servidores DSS7016DR-S2 normalmente consumen bastante menos que 250 W en operación típica (dependiendo de la cantidad de discos y carga), pero como agregaste un 20% de holgura, el total de 3,1 kW es una estimación conservadora y perfectamente válida para que el área eléctrica dimensione la infraestructura.

Lo único que confirmaría antes de responderle al cliente es si efectivamente la UPS que suministrarán será de 5 kVA, 6 kVA o 10 kVA. Ese dato debería venir definido en el proyecto o por el proveedor de la UPS. Si me dices qué modelo instalarán, puedo decirte exactamente cuántos kVA entrega y si esos 3,1 kW quedan dentro de un rango recomendable de utilización.

---

**👤 Usuario** 11:18

la ups ya la compré, es de 10KVA

---

**🤖 ChatGPT** 11:16

Perfecto. Con una UPS de 10 kVA estás bastante holgado para la carga proyectada.

Si la UPS tiene un factor de potencia de 1,0 (muy común en equipos modernos), entrega hasta 10 kW. Si es PF 0,9, entrega 9 kW. En ambos casos, una carga estimada de 3,1 kW representa aproximadamente un 31% a 34% de su capacidad, lo que es un margen muy cómodo.

Podrías responderle algo como esto:

:::writing{variant="chat_message" id="27841"}
Hola Fabio,

La UPS que se instalará corresponde a un equipo de 10 kVA, cuya capacidad es ampliamente suficiente para la carga estimada de los equipos a trasladar (aprox. 3,1 kW considerando un 20% de holgura).

Para realizar la instalación e integración eléctrica, requerimos lo siguiente:

- Un circuito eléctrico dedicado para la alimentación de la UPS, en 220 Vac, 50 Hz.
- Protecciones eléctricas dedicadas para dicho circuito, de acuerdo con el diseño eléctrico de la sala.
- Punto de alimentación disponible en la ubicación donde se instalará la UPS.
- Barra de puesta a tierra operativa para la conexión de la UPS y del rack.
- Espacio físico suficiente para la instalación del equipo y sus baterías.
- Canalización disponible para la alimentación de entrada y salida de la UPS hacia el rack.
- Coordinar una ventana de mantenimiento para realizar la integración de los equipos a la salida protegida de la UPS.

Con estos requerimientos cubiertos podremos realizar la instalación e integración de la UPS sin inconvenientes.

Quedo atento a cualquier consulta.
:::

Solo haría una última validación: ¿la UPS es monofásica 220 V o trifásica (entrada y/o salida)? En una UPS de 10 kVA existen ambas configuraciones, y ese dato cambia el tipo de alimentación que debe preparar el área de mantención.

---

**👤 Usuario** 11:20

este es el equipo considerado [https://www.estec.cl/media/catalog/product/file/P05056.pdf](https://www.estec.cl/media/catalog/product/file/P05056.pdf)

---

**🤖 ChatGPT** 11:18

Perfecto, con ese dato ya cambia un poco la recomendación.

El equipo corresponde a una UPS Online Trimerx WINPRO-10K de 10 kVA / 9 kW, tipo torre, con bypass manual. citeturn0search0

Lo importante es que esta UPS **no es una UPS enchufable**, sino un equipo de potencia que requiere conexión eléctrica fija, por lo que el área de mantención efectivamente debe preparar la infraestructura eléctrica antes de la instalación.

Yo le solicitaría al cliente algo como esto:

:::writing{variant="chat_message" id="64873"}
Hola Fabio,

La UPS considerada para el proyecto corresponde a un equipo Online de 10 kVA (9 kW), capacidad suficiente para respaldar la carga estimada de los equipos a trasladar, la cual es de aproximadamente 3,1 kW considerando un margen de holgura.

Para su instalación e integración requerimos que la sala cuente con las siguientes condiciones:

- Circuito eléctrico exclusivo para la alimentación de la UPS.
- Alimentación eléctrica de acuerdo con las especificaciones del fabricante de la UPS (tensión y configuración según ficha técnica del equipo).
- Protecciones eléctricas dedicadas para el circuito de alimentación de la UPS (interruptor termomagnético y demás protecciones que determine el área eléctrica).
- Punto de conexión en la ubicación donde quedará instalada la UPS.
- Sistema de puesta a tierra operativo para la conexión de la UPS y del rack.
- Canalización disponible para la alimentación de entrada y la salida protegida hacia el rack de CCTV.
- Espacio físico suficiente para la instalación de la UPS y una adecuada ventilación para su operación.
- Ventana de mantenimiento coordinada para realizar la migración de la carga desde la alimentación existente hacia la salida protegida de la UPS.

Una vez habilitados estos puntos podremos realizar la instalación, energización e integración de los equipos del sistema CCTV a la nueva UPS.
:::

Solo te haría una observación como ingeniero: **antes de enviar ese correo revisaría la ficha técnica del PDF**, porque las UPS de 10 kVA pueden venir en dos configuraciones:

- Entrada monofásica 220 V / salida monofásica 220 V.
- Entrada trifásica 380/400 V / salida monofásica o trifásica.

Ese detalle define si mantención debe preparar un circuito monofásico o trifásico, y es probablemente la información que Fabio necesita. El enlace que me enviaste apunta al PDF, pero desde aquí no puedo abrir directamente ese archivo; solo pude verificar el modelo comercial. citeturn0search0

Si me subes el PDF directamente al chat, en un minuto reviso la ficha técnica y te digo exactamente:
- tipo de alimentación (1F o 3F),
- corriente nominal,
- calibre de protecciones recomendado,
- sección de conductores sugerida,
- y te preparo los requerimientos eléctricos con un nivel de detalle que el área de mantención pueda ejecutar sin necesidad de interpretar la ficha.

---

**👤 Usuario** 16:40

mas informal, es un mensaje por monday

---

**🤖 ChatGPT** 16:39

:::writing{variant="chat_message" id="85412"}
Hola Fabio,

La UPS que se instalará es de **10 kVA (9 kW)**, por lo que tiene capacidad de sobra para la carga estimada de los equipos (aprox. 3,1 kW).

Para poder realizar la instalación necesitamos que esté disponible:

- Alimentación eléctrica para la UPS según la ficha técnica del equipo.
- Circuito dedicado con sus protecciones correspondientes.
- Punto de tierra operativo.
- Espacio para instalar la UPS junto al rack.
- Canalización para conectar la salida de la UPS hacia los equipos del rack.

Una vez que eso esté listo, nosotros realizamos la instalación, la integración de la UPS y el traspaso de los equipos a la alimentación respaldada.

Si necesitan algún dato adicional de la UPS para preparar la instalación eléctrica, me avisan y se los envío.
:::

---

**👤 Usuario** 11:42

me puedas dar un resumen del trabajo que se realizará en Intercarry para enviarselo a la prevensionista de riesgos de IEnlace porfa, que me está apoyando con la documentación de ingreso de los técnicos, la confirmación de los PTS y el listado de trabajadores yo agrego yo:

Buenas tardes

De acuerdo a lo conversado con [@Francisco Javier Villalobos](mailto\:fvillalobos@ienlace.cl)  me indica que se debe ejecutar trabajo de CCTV  , y trabajos de SOLDADURA Y CORTE CON ESMERIL, en Intercarry, 

Favor indicar si los siguientes PTS son los que debemos enviar para la ejecución del trabajo.

Además,. indicar que trabajadores realizarán el trabajo.

Quedo atenta a sus comentarios

---

**🤖 ChatGPT** 11:40

Puedes responderle con un resumen como este:

:::writing{variant="email" id="51384" subject="Información trabajos Intercarry"}
Buenas tardes,

Comparto un resumen de los trabajos que se ejecutarán en Intercarry para apoyar la preparación de la documentación de ingreso.

El proyecto consiste en la migración de la plataforma de CCTV desde el CD Lo Espejo hacia las nuevas dependencias en Vicuña Mackenna. Las principales actividades consideran:

- Traslado e instalación de servidores, estaciones de trabajo, matriz de videowall, switch, monitores y demás equipos asociados al sistema de CCTV.
- Montaje y organización de equipos en rack.
- Instalación y ordenamiento de cableado de energía y datos.
- Integración de los equipos a la nueva UPS de respaldo.
- Pruebas de funcionamiento y validación de la plataforma de CCTV.

Adicionalmente, se contempla la fabricación e instalación de algunos soportes metálicos para el montaje de equipos, por lo que será necesario realizar trabajos de soldadura y corte con esmeril.

En principio, los PTS asociados a trabajos de CCTV, manipulación e instalación de equipos, trabajos en caliente (soldadura) y uso de esmeril serían los aplicables. Si consideran necesario incorporar algún procedimiento adicional de acuerdo con los riesgos identificados, quedo atento a sus observaciones.

Respecto al listado de trabajadores, lo incorporaré una vez esté definido el equipo que participará en la ejecución.
:::

Creo que este resumen le da a Prevención una visión mucho más clara del alcance del proyecto y les permitirá verificar si falta algún PTS (por ejemplo, manipulación de cargas, uso de herramientas eléctricas, bloqueo eléctrico, etc.).

---

**👤 Usuario** 11:43

esta parte no aplica, dale solo con el resumen del trabajo

---

**🤖 ChatGPT** 11:41

Claro, algo mucho más simple y enfocado solo en el alcance del trabajo:

:::writing{variant="document" id="32781"}
Resumen de los trabajos a ejecutar en Intercarry:

El proyecto consiste en la migración de la plataforma de CCTV desde el CD Lo Espejo hacia las dependencias de Vicuña Mackenna.

Las actividades principales consideran el desmontaje, traslado e instalación de servidores, estaciones de trabajo, videowall, monitores, switch y demás equipos asociados al sistema de CCTV. Además, se realizará la instalación de una UPS de 10 kVA para respaldar la plataforma, el conexionado eléctrico y de datos de los equipos, la organización del cableado en el rack, pruebas de funcionamiento y puesta en marcha del sistema.

Como parte de la habilitación de la sala también se contempla la fabricación e instalación de soportes metálicos, por lo que será necesario realizar trabajos de soldadura y corte con esmeril.
:::

Creo que este resumen le entrega a Prevención el contexto suficiente para validar los PTS que corresponden sin entrar en detalles técnicos innecesarios.

---

**👤 Usuario** 11:44

agrega que una vez terminado el trabajo fisico, solo quedaran fuinciones de programación a nivel de sala de monitoreo

---

**🤖 ChatGPT** 11:42

:::writing{variant="document" id="62415"}
Resumen de los trabajos a ejecutar en Intercarry:

El proyecto consiste en la migración de la plataforma de CCTV desde el CD Lo Espejo hacia las dependencias de Vicuña Mackenna.

Las actividades principales consideran el desmontaje, traslado e instalación de servidores, estaciones de trabajo, videowall, monitores, switch y demás equipos asociados al sistema de CCTV. Además, se realizará la instalación de una UPS de 10 kVA para respaldar la plataforma, el conexionado eléctrico y de datos de los equipos, la organización del cableado en el rack, pruebas de funcionamiento y puesta en marcha del sistema.

Como parte de la habilitación de la sala también se contempla la fabricación e instalación de algunos soportes metálicos, por lo que será necesario realizar trabajos de soldadura y corte con esmeril.

Una vez finalizados los trabajos físicos en terreno, las actividades restantes corresponderán únicamente a labores de programación, configuración y validación del sistema desde la sala de monitoreo.
:::

---

**👤 Usuario** 14:01

Gracias Don Sergio, los pido a la brevedad, respecto de las fechas de los trabajos en caliente aun no lo tengo del todo claro, el día miércoles junto con el personal técnico lo evaluaremos y le informamos, no obstante se coordinarán con una semana de anticipación para poder contar con todo lo indicado en el correo de prevención, cordialmente  

---

**🤖 ChatGPT** 13:59

:::writing{variant="chat_message" id="41752"}
Gracias, don Sergio.

Solicitaré los documentos a la brevedad. Respecto a las fechas para los trabajos en caliente, aún no las tenemos completamente definidas. El día miércoles las evaluaremos junto al personal técnico y ese mismo día le informaremos.

De todas formas, estos trabajos se coordinarán con al menos una semana de anticipación, de manera de contar oportunamente con toda la documentación y requisitos indicados por Prevención.

Me despido de manera cordial.
:::

---
