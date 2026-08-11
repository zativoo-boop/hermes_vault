---
title: "Cambio cámaras LPR"
date: 2026-06-18T14:04:51.634694
model: auto
chatgpt_id: 6a343329-e0a4-83e9-b23a-414abbb5c9e5
starred: None
archived: False
tags: [chatgpt]
---

# Cambio cámaras LPR

**👤 Usuario** 14:05

te acuerdas de un problema con unas camaras lpr hikvision que finalmente las cambiamos a vivotek?

---

**🤖 ChatGPT** 14:04

Sí, me acuerdo de ese caso. Era un proyecto donde tenían cámaras LPR Hikvision y finalmente se terminó evaluando o migrando a Vivotek.

Lo que tengo registrado es que el problema principal estaba relacionado con la configuración LPR de las Hikvision:

- El cliente solicitó que las cámaras quedaran en color.
- Durante ese cambio se perdió la configuración manual específica para LPR.
- El modo **NightShot** quedó alterado (la configuración correcta era mantenerlo activo permanentemente).
- Como consecuencia, las cámaras comenzaron a sufrir **encandilamiento por los focos de los vehículos**, afectando la lectura de patentes.
- Se había enviado el manual de configuración al área de servicio para restaurar los parámetros LPR originales y corregir o disminuir considerablemente el problema.

También recuerdo que tú ya tenías experiencia con una LPR Vivotek (la IB9387-EHTV-V3 está en tu historial), por lo que no me sorprendería que la solución final haya sido reemplazar las Hikvision por Vivotek debido al desempeño en ese escenario.

¿Te refieres a ese proyecto o a otro donde efectivamente se cambiaron físicamente las Hikvision por Vivotek? Si me das un poco más de contexto (cliente o síntoma específico), probablemente pueda ubicar exactamente cuál era el problema.

---

**👤 Usuario** 14:06

si ese mismo, fue hace un año casi, una de las camaras está presentando problemas de lectura, llamé a la empresa donde las vendes y me dijeron que tengo que solcitar un ticket, me ayudas con la descipción del problema?:

Solicito ayuda con configucación de lectura de cámara lpr vivotek, se configuró según manual pero la lectura en la cámara de salida está siendo deficiente, en especifico detectamos que la primera letra de cada patente no está siendo bien leida, se revizaron las placas para descartar problemas fisicos sin encontrar daños notorios, agradesco el apoyo para solucionar esta situación, cordialmente  

---

**🤖 ChatGPT** 14:05

Podrías enviarlo de una forma un poco más técnica y ordenada para facilitar que soporte entienda el problema:

:::writing{variant="standard" id="58241"}
Solicito apoyo para la revisión y ajuste de la configuración de una cámara LPR Vivotek instalada en nuestro proyecto.

La cámara fue configurada conforme al manual de puesta en marcha; sin embargo, actualmente presenta un desempeño deficiente en la lectura de patentes en la pista de salida. Específicamente, hemos detectado que la primera letra de las placas patentes no está siendo reconocida correctamente de manera recurrente, mientras que el resto de los caracteres suele ser leído sin inconvenientes.

Como parte de las verificaciones iniciales, se revisaron las placas de los vehículos para descartar daños físicos, suciedad o deterioro que pudieran afectar la lectura, sin encontrarse anomalías relevantes.

Agradeceremos su apoyo para revisar la configuración de reconocimiento y determinar posibles ajustes o acciones correctivas que permitan restablecer un funcionamiento adecuado del sistema.

Quedo atento a sus comentarios.

Cordialmente,
:::

Si quieres aumentar las probabilidades de que el soporte vaya directo al problema, también incluiría datos como:
- Modelo exacto de la cámara.
- Versión de firmware.
- Distancia aproximada al vehículo.
- Capturas donde se vea la lectura incorrecta.
- Ejemplos concretos (por ejemplo, "LBTX-45" leído como "BTX-45" o "IBTX-45").

Eso suele ahorrar varios correos de ida y vuelta.

---

**👤 Usuario** 14:09

acá tengo los datos que saqué de la factura pero no logro extraer el texto ya que es modo imagen

---

**🤖 ChatGPT** 14:07

Sí, pude leer el texto de la imagen. El contenido es:

- **IB9387-EHTV-V3**, (2.7 - 13.5 mm)
- **5MP @ 30 fps**
- **Lente varifocal 2.7 ~ 13.5 mm**
- **H.265**
- **Memoria 32 GB microSDHC Clase 10**
- **Neural Edge Stop and Go**

Podrías complementar el ticket así:

:::writing{variant="standard" id="61784"}
Solicito apoyo para la revisión y ajuste de la configuración de una cámara LPR Vivotek modelo IB9387-EHTV-V3.

La cámara fue configurada conforme al manual de puesta en marcha; sin embargo, actualmente presenta un desempeño deficiente en la lectura de patentes en la pista de salida. Específicamente, hemos detectado que la primera letra de las placas patentes no está siendo reconocida correctamente de manera recurrente, mientras que el resto de los caracteres suele ser leído sin inconvenientes.

Como parte de las verificaciones iniciales, se revisaron las placas de los vehículos para descartar daños físicos, suciedad o deterioro que pudieran afectar la lectura, sin encontrarse anomalías relevantes.

La cámara corresponde al modelo IB9387-EHTV-V3 con aplicación LPR "Neural Edge Stop and Go". Agradeceremos su apoyo para revisar la configuración de reconocimiento, validar parámetros de captura y OCR, y determinar posibles ajustes o acciones correctivas que permitan restablecer un funcionamiento adecuado del sistema.

Quedo atento a sus comentarios.

Cordialmente,
:::

Por cierto, que falle siempre la **primera letra** me hace pensar más en un problema de configuración del área de detección, velocidad de obturación, ancho efectivo de la patente en la imagen o parámetros del OCR, que en un problema físico de la cámara. Si tienes una captura de una patente mal leída y otra correctamente leída, podría ayudarte a identificar qué parámetro revisar antes de abrir el ticket.

---
