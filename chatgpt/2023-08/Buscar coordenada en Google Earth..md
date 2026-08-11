---
title: "Buscar coordenada en Google Earth."
date: 2023-08-24T13:04:34.615720
model: None
chatgpt_id: 78eefd6a-8aee-4f62-8eb8-44e74c34dc2a
starred: None
archived: False
tags: [chatgpt]
---

# Buscar coordenada en Google Earth.

**👤 Usuario** 13:04

chat como busco una coordenada en Google Earth tengo solo coordenada norte y este

---

**🤖 ChatGPT** 13:04

Para buscar una coordenada en Google Earth utilizando solo las coordenadas norte y este, sigue estos pasos:

1. Abre Google Earth en tu dispositivo (puedes usar la versión de escritorio o la aplicación móvil).

2. En la barra de búsqueda, generalmente en la parte superior izquierda, deberías ver una casilla donde puedes ingresar información.

3. Ingresa las coordenadas en el formato adecuado. Las coordenadas norte y este se suelen expresar en grados decimales. El formato típico es "Latitud, Longitud". Por ejemplo, si tus coordenadas son 40.7128 grados de latitud norte y -74.0060 grados de longitud este (que es la ubicación de la ciudad de Nueva York), ingresarías: "40.7128, -74.0060".

4. Presiona "Enter" o el botón de búsqueda.

5. Google Earth debería centrarse en las coordenadas que ingresaste, y verás un marcador en esa ubicación en el mapa.

Recuerda que las coordenadas norte y este deben estar en el formato correcto para que esto funcione adecuadamente. Además, ten en cuenta que las coordenadas pueden representar cualquier lugar en la Tierra, así que asegúrate de verificar que estén en el lugar correcto.

---

**👤 Usuario** 13:05

Tengo esta información Norte 516543.07 Este 7315759.63, como debo ingresarlo?

---

**🤖 ChatGPT** 13:05

Las coordenadas que tienes parecen estar en el sistema de coordenadas UTM (Universal Transverse Mercator). Para ingresar estas coordenadas en Google Earth, debes seguir estos pasos:

1. Abre Google Earth en tu dispositivo (versión de escritorio o aplicación móvil).

2. En la barra de búsqueda, ingresa las coordenadas en el formato de UTM. Debes ingresar la coordenada este (Easting) primero, seguida de la coordenada norte (Northing), separadas por una coma y un espacio. 

   En tu caso, sería: "7315759.63, 516543.07".

3. Presiona "Enter" o el botón de búsqueda.

Google Earth debería centrarse en las coordenadas que ingresaste y mostrar un marcador en esa ubicación en el mapa. Ten en cuenta que las coordenadas UTM son específicas de un sistema de proyección cartográfica y están relacionadas con un huso UTM. Por lo tanto, es importante asegurarte de que estás utilizando el huso correcto para la ubicación que estás buscando.

---

**👤 Usuario** 13:08

la aplicación me dice que no entiende la ubicación

---

**🤖 ChatGPT** 13:08

Lamento escuchar eso. Si Google Earth no está reconociendo las coordenadas UTM que proporcionaste, es posible que haya algún error en el formato de entrada o en el sistema de coordenadas. Asegúrate de seguir los siguientes pasos:

1. Abre Google Earth en tu dispositivo.

2. En la barra de búsqueda, ingresa las coordenadas UTM en el formato correcto: "Este, Norte". Por ejemplo, "7315759.63, 516543.07".

3. Asegúrate de que no haya espacios adicionales ni caracteres incorrectos en la entrada.

4. Si Google Earth todavía no reconoce las coordenadas, intenta cambiar el orden de las coordenadas. Algunas aplicaciones y sistemas utilizan el orden Este-Norte en lugar de Norte-Este.

5. Si aún tienes problemas, podría ser útil verificar si las coordenadas están en el sistema de referencia de coordenadas correcto. Por ejemplo, si las coordenadas son UTM, debes estar seguro de que estás utilizando el huso UTM adecuado y el datum correcto.

Si ninguna de estas soluciones funciona, podrías intentar buscar ayuda en foros especializados en cartografía o sistemas de coordenadas para obtener más asistencia con tu situación específica.

---

**👤 Usuario** 13:11

como puedo transformar la coordenada que tengo al formato que reconozca google earth

---

**🤖 ChatGPT** 13:11

Para convertir tus coordenadas UTM al formato que Google Earth reconoce (latitud y longitud en grados decimales), necesitas utilizar una herramienta de conversión en línea o un software de GIS (Sistemas de Información Geográfica). Aquí te indico cómo hacerlo utilizando una herramienta en línea:

1. Abre tu navegador web y busca "conversor UTM a latitud longitud en línea" o algo similar. Hay varias opciones disponibles en línea, como "UTM to Latitude Longitude converter".

2. Ingresa las coordenadas UTM en los campos correspondientes. Por lo general, tendrás que proporcionar la zona UTM, el hemisferio (norte o sur) y las coordenadas Este (Easting) y Norte (Northing).

3. Haz clic en el botón de conversión o en una opción similar.

4. La herramienta te proporcionará las coordenadas en formato de latitud y longitud en grados decimales.

5. Toma las coordenadas de latitud y longitud resultantes y utilízalas para buscar la ubicación en Google Earth.

Recuerda que la precisión de las coordenadas convertidas dependerá de la precisión de las coordenadas UTM originales y de la herramienta de conversión que utilices. Es importante también seleccionar el sistema de referencia de coordenadas y el datum correctos para obtener resultados precisos.

Si trabajas frecuentemente con coordenadas y necesitas conversiones precisas, considera usar un software de GIS como QGIS o ArcGIS, ya que estos programas te permitirán realizar conversiones y análisis geoespaciales de manera más detallada y controlada.

---

**👤 Usuario** 13:15

encontré un conversor pero me pida la zona y el hemisferio, que datos debo poner ahí?

---

**🤖 ChatGPT** 13:16

Para utilizar un conversor de coordenadas UTM a latitud y longitud, necesitas proporcionar la zona UTM y el hemisferio correctos para tus coordenadas. Aquí tienes cómo determinar esos valores:

1. **Zona UTM:** La Tierra está dividida en 60 zonas UTM, numeradas del 1 al 60. Cada zona abarca 6 grados de longitud y está centrada en un meridiano. La elección de la zona depende de la longitud este de tu ubicación. La mejor manera de determinar la zona es conocer la longitud de tu ubicación y luego calcular a qué zona pertenece.

2. **Hemisferio:** Debes determinar si tus coordenadas están en el hemisferio norte o sur. Normalmente, las coordenadas UTM tendrán un valor norte (en el hemisferio norte) o sur (en el hemisferio sur).

Dado que tus coordenadas originales son "Norte 516543.07, Este 7315759.63", no proporcionas información sobre la longitud o la región geográfica específica. Sin esta información, es difícil determinar la zona UTM y el hemisferio correctos.

Si las coordenadas son parte de un proyecto específico o si conoces la ubicación geográfica general de las coordenadas, podrías utilizar un mapa o una herramienta en línea para determinar la zona UTM adecuada y el hemisferio correspondiente. También podrías consultar documentos o mapas topográficos que aporten información sobre la ubicación en cuestión.

Una vez que tengas la zona UTM y el hemisferio, podrás ingresar esos valores en el conversor junto con las coordenadas Este y Norte para obtener las coordenadas en formato de latitud y longitud.

---

**👤 Usuario** 13:19

tengo estas coordenadas del sitio -24.273960035531708, -68.8314497980758

---

**🤖 ChatGPT** 13:19

Las coordenadas que proporcionaste son en formato de latitud y longitud en grados decimales. Estas coordenadas ya son directamente reconocibles por Google Earth. Para buscar esta ubicación en Google Earth, simplemente sigue estos pasos:

1. Abre Google Earth en tu dispositivo (versión de escritorio o aplicación móvil).

2. En la barra de búsqueda, ingresa las coordenadas en el formato de latitud y longitud que proporcionaste: "-24.273960035531708, -68.8314497980758".

3. Presiona "Enter" o el botón de búsqueda.

Google Earth debería centrarse en las coordenadas que ingresaste y mostrar un marcador en esa ubicación en el mapa. Las coordenadas en formato de latitud y longitud son ampliamente utilizadas y son directamente reconocibles por muchas aplicaciones de mapas y herramientas GIS, incluyendo Google Earth.

---

**👤 Usuario** 13:20

si lo regonoció Google Earth ahora como determino zona y hemisferio

---

**🤖 ChatGPT** 13:20

Lamento la confusión anterior. Si ya has identificado la ubicación usando las coordenadas en formato de latitud y longitud, no necesitas determinar la zona UTM ni el hemisferio, ya que estos son relevantes para las coordenadas UTM. Las coordenadas en formato de latitud y longitud son un sistema de ubicación independiente de las zonas UTM.

Por lo tanto, si Google Earth reconoció las coordenadas en latitud y longitud que proporcionaste ("-24.273960035531708, -68.8314497980758"), ya has logrado identificar la ubicación correctamente y no es necesario convertir ni determinar la zona UTM ni el hemisferio. Estas coordenadas ya son utilizables tal como están en aplicaciones y herramientas que manejan latitud y longitud en grados decimales.

---

**👤 Usuario** 13:21

por eso, la ultima coordenada enviada es mi referencia, pero necesito determinar otros puntos pero no logro pasar de utp a  latitud y longitud

---

**🤖 ChatGPT** 13:21

Mis disculpas por la confusión. Entiendo tu situación ahora. Si deseas convertir coordenadas UTM a latitud y longitud y estás teniendo dificultades, aquí te proporciono los pasos generales:

1. **Determinar la Zona UTM y el Hemisferio:** Para convertir coordenadas UTM a latitud y longitud, primero necesitas saber la zona UTM y el hemisferio correspondientes a tus coordenadas. La zona UTM suele estar indicada en el formato "ZonaXX" donde "XX" es el número de la zona (por ejemplo, Zona 19 para parte de Argentina). Además, debes saber si estás en el hemisferio norte o sur.

2. **Utilizar una Herramienta de Conversión:** Una vez que tengas la zona UTM y el hemisferio, busca una herramienta en línea o un software de conversión UTM a latitud y longitud. Aquí hay un ejemplo de cómo hacerlo en una herramienta en línea:

   a. Ingresa las coordenadas UTM en los campos correspondientes. Por lo general, deberás ingresar la coordenada Este (Easting) y la coordenada Norte (Northing), junto con la zona y el hemisferio.

   b. Haz clic en el botón de conversión.

   c. La herramienta te proporcionará las coordenadas en formato de latitud y longitud.

3. **Usar las Coordenadas Convertidas:** Una vez obtenidas las coordenadas en latitud y longitud, puedes usarlas para ubicar tus puntos en Google Earth u otras aplicaciones de mapeo.

Si estás teniendo dificultades con la conversión, podrías buscar una herramienta en línea confiable y específica para convertir coordenadas UTM a latitud y longitud. También podrías considerar utilizar un software de GIS como QGIS, que tiene funciones de conversión incorporadas y te permitirá trabajar con varios sistemas de coordenadas.

Si proporcionas más detalles sobre tus coordenadas UTM (zona, hemisferio, coordenadas Este y Norte), podría ayudarte a encontrar una herramienta de conversión adecuada o proporcionarte las coordenadas convertidas directamente.

---

**👤 Usuario** 15:08

bor conoces la plataformar MS Planner?

---

**🤖 ChatGPT** 15:09

Sí, estoy familiarizado con Microsoft Planner. Microsoft Planner es una aplicación de administración de tareas y proyectos que forma parte de la suite de productividad de Microsoft 365. Permite a los equipos crear planes, organizar y asignar tareas, establecer fechas límite y colaborar en proyectos. Es una herramienta útil para la gestión de proyectos y la colaboración en equipo, especialmente para tareas que se benefician de la visualización en un tablero de kanban.

Algunas de las características típicas de Microsoft Planner incluyen:

1. **Tableros Kanban:** Los proyectos se organizan en tableros kanban que contienen listas de tareas (columnas) y tarjetas de tareas individuales.

2. **Tareas y Subtareas:** Puedes crear tareas y asignarlas a miembros del equipo. También puedes subdividir tareas en subtareas.

3. **Asignación de Responsables:** Puedes asignar tareas a miembros específicos del equipo y establecer fechas de inicio y finalización.

4. **Etiquetas y Categorías:** Puedes usar etiquetas y categorías para organizar y filtrar tareas de manera más eficiente.

5. **Comentarios y Adjuntos:** Los miembros del equipo pueden comentar en las tarjetas de tarea y adjuntar archivos relevantes.

6. **Vista de Calendario:** Puedes ver las tareas en un formato de calendario, lo que te permite planificar y asignar tareas de manera efectiva.

7. **Integración con Microsoft 365:** Planner se integra con otras aplicaciones de Microsoft 365, como Outlook y Teams.

8. **Notificaciones:** Los miembros del equipo reciben notificaciones sobre actualizaciones y cambios en las tareas que les conciernen.

Si estás utilizando Microsoft Planner o considerando utilizarlo, es importante que explores sus características en detalle y veas cómo se integra con tus flujos de trabajo existentes. Puede ser especialmente útil para equipos que trabajan en proyectos colaborativos y necesitan una manera eficiente de administrar tareas y mantenerse organizados.

---

**👤 Usuario** 15:09

en mi trabajo la usamos para gestión de proyectos, sabes si se puede agregar un parametro a planner donde se indique el monto del proyecto para que al momento de descargar el resumen en excel puede mostrarse?

---

**🤖 ChatGPT** 15:09

Hasta mi última actualización en septiembre de 2021, Microsoft Planner no ofrecía una funcionalidad nativa para agregar un campo personalizado como "monto del proyecto" directamente en la interfaz. Sin embargo, siempre es posible que hayan habido actualizaciones o cambios desde entonces, por lo que te recomiendo verificar la documentación más reciente de Microsoft Planner o explorar la plataforma en busca de nuevas funciones.

En el momento de mi conocimiento, Microsoft Planner proporciona campos predefinidos como "Asignado a", "Fecha de vencimiento" y "Etiquetas". Si necesitas realizar un seguimiento específico del monto del proyecto o de campos personalizados adicionales, es posible que necesites utilizar una solución más avanzada, como Microsoft Project o Microsoft Excel en combinación con Microsoft Planner.

Si necesitas incluir información personalizada como el monto del proyecto en tus resúmenes o informes, aquí hay una posible solución:

1. **Utilizar Microsoft Excel:** Crea un archivo de Excel para llevar un seguimiento de los proyectos y su información, incluyendo el monto del proyecto. Puedes vincular esta hoja de cálculo a tu plan de Microsoft Planner mediante exportación o entrada manual. De esta manera, puedes usar Excel para manejar información personalizada y generar resúmenes en función de tus necesidades.

2. **Integración con Otras Herramientas:** Si la integración con el monto del proyecto es fundamental para tus necesidades de gestión de proyectos, considera utilizar Microsoft Project, que ofrece una funcionalidad más avanzada para la planificación y gestión de proyectos. También puedes explorar integraciones y soluciones de terceros que puedan ampliar las capacidades de Microsoft Planner para adaptarse a tus requisitos específicos.

Antes de implementar cualquier solución, asegúrate de verificar si ha habido cambios o actualizaciones en Microsoft Planner que puedan haber añadido nuevas características o capacidades de personalización.

---
