---
title: "Integración HikCentral incendio"
date: 2025-11-24T09:52:22.015307
model: auto
chatgpt_id: 692454f1-d60c-8330-a81d-d7a88e325d51
starred: None
archived: False
tags: [chatgpt]
---

# Integración HikCentral incendio

**👤 Usuario** 09:54

sabes si la plataforma Hikcentral tiene integración con centrales de detección de incendio?

---

**🤖 ChatGPT** 09:52

Sí — HikCentral (especialmente la versión **Professional**) permite integración con centrales de detección de incendio (“alarm panels”) a través de protocolos estándares y APIs. Aquí te explico cómo funciona y algunos ejemplos:

---

## 🔍 ¿Cómo se puede integrar una central de incendio con HikCentral?

1. **Protocolo BACnet**  
   - Por ejemplo, Teknim ha integrado su solución de alarma de incendio “Mosaic” con HikCentral Professional usando **BACnet**. citeturn0search0turn0search2turn0search1  
   - Gracias a esto, los mensajes de alarma (“fire alarm” o “error”) se envían a HikCentral, donde se pueden correlacionar con eventos de video, activar cámaras, hacer acciones en mapas, etc. citeturn0search2turn0search0  
   - También se pueden enviar comandos desde HikCentral hacia el panel, como “reset”, “silencio de sirena” (“silence buzzer”), “silencio de alarma de sonido” (“sounder silence”), e incluso comandos de evacuación, todo desde la interfaz de software. citeturn0search2  
   - La integración permite que esto se haga también desde una aplicación móvil u otros clientes, según el diseño. citeturn0search2  

2. **Protocolo SIA**  
   - HikCentral Professional soporta el protocolo **SIA** para alarmas: permite integrar paneles de alarma (alarm panels) usando este estándar para recibir eventos de alarmas. citeturn0search7  
   
3. **OpenAPI / Eventos personalizados**  
   - También puedes usar la **OpenAPI de HikCentral**: recibir eventos personalizados desde otros sistemas (“Generic Event”) vía HTTP, y manejarlos como si fuesen eventos nativos dentro de HikCentral. citeturn0search7  
   - Esto permite que un sistema de detección de incendios (si es compatible con algún protocolo o puede generar llamadas HTTP) envíe sus eventos al HikCentral y que tú diseñes lógica de respuesta (ej: mostrar cámara, generar reportes, notificaciones, etc).

---

## ⚠️ Algunos puntos a considerar / limitaciones

- No todos los paneles de alarma tienen “plug-and-play” con HikCentral: se debe revisar si el fabricante del panel soporta alguno de esos protocolos (BACnet, SIA) o si ya tiene integración con HikCentral.  
- La integración con BACnet (como en el caso de Teknim) requiere que la central de incendio sea “inteligente / direccionable”, puesto que se envía información rica (dirección de zona, errores, ubicación). citeturn0search0  
- Hay que configurar bien los “eventos de alarma” dentro de HikCentral (Alarm Center, reglas de alarma, notificaciones) para que la integración realmente tenga sentido operativo.
- Dependiendo de la versión de HikCentral, puede haber diferencias: por ejemplo, la versión **HikCentral Professional V2.6.2** soporta integración con sistemas BMS / alarmas de terceros a través de BACnet, SIA, Modbus, etc. citeturn0search8  
- En el caso de cámaras térmicas con detección de fuego (“fire source detection”), para que aparezcan como alarma en HikCentral se debe configurar correctamente el “VCA Resource Type” de la cámara. citeturn0search14turn0search15  

---

## ✅ Ejemplos concretos de integración ya usada

- **Teknim Mosaic** (alarma de incendio direccionable) con HikCentral usando BACnet. citeturn0search2turn0search0  
- **Mavili / Maxlogic**: su plug-in SPRVSR+ permite ver y controlar los dispositivos de su panel de alarma a través de HikCentral (mapas, reset, silencio, panel en el software). citeturn0search5  

---

Si quieres, puedo revisar **qué marcas de centrales de detección de incendio (paneles FACP)** tienen actualmente integración oficial con HikCentral pensando en el mercado latinoamericano (o específicamente Chile), para ver opciones concretas para un proyecto tuyo. ¿Te lo averiguo?

---
