---
title: "Configurar ZK F19 acceso"
date: 2025-10-20T14:36:55.165671
model: auto
chatgpt_id: 68f672eb-8a30-8326-95c0-e7096416d16e
starred: None
archived: False
tags: [chatgpt]
---

# Configurar ZK F19 acceso

**👤 Usuario** 14:38

hola, estoy tratando de configurar un equipo zk f19 al software ZKbio Access, tengo la ip del equipo está en red, llego por browser y tengo acceso al equipo, pero el servidor no lo reconoce

---

**🤖 ChatGPT** 14:36

Perfecto 👌, partamos por pasos — lo que describes es bastante común cuando el **F19 (firmware antiguo)** se intenta integrar con **ZKBio Access (software más nuevo, orientado a terminales ZKBioTime / SilkBio / ProFace / SpeedFace / etc.)**.  

Antes de darte una guía exacta, necesito confirmar **qué versión de ZKBio Access** estás usando (por ejemplo: *ZKBio Access IVS, ZKBio Access 3.3, o ZKBio Access 5*). Pero mientras tanto, te explico las causas más frecuentes y cómo solucionarlo 👇

---

### 🔍 1. Verificar compatibilidad del equipo
El **ZK F19** es un equipo biométrico de control de acceso basado en **ZKAccess firmware**, no en **ZKBio Access firmware**, por lo tanto:
- **ZKBio Access** (el nuevo software en plataforma BioTime) **no detecta equipos con firmware antiguo** (ZEM500, ZEM800, etc.).
- El software **compatible** originalmente con el F19 es **ZKAccess 3.5** o **ZKAccess 5.2.**

🧩 **Solución:**  
Si estás usando ZKBio Access (no ZKAccess), probablemente **nunca lo verá**, aunque esté en red.  
Puedes:
- Instalar **ZKAccess 3.5 o 5.2** (que sí reconoce el F19).  
- O si tu versión de ZKBio Access lo permite, probar agregar el equipo manualmente con **protocolo UDP**, no ADMS.

---

### ⚙️ 2. Revisar parámetros del F19
En el navegador (donde accedes por IP):

1. Entra a **Comm. → Comm. Settings**  
2. Asegúrate de que:
   - **IP:** fija (ej. 192.168.1.120)  
   - **Mask/Gateway:** correcto  
   - **Server IP:** sea la IP del PC donde corre ZKBio Access  
   - **Port:** 4370  
   - **Device ID:** 1 o el que indiques  
3. Guarda y reinicia el equipo.

---

### 🖥️ 3. En el ZKBio Access
En el módulo de dispositivos:
1. Clic en **Add Device / Add Terminal**
2. Modo de comunicación: **TCP/IP**
3. IP: la del F19  
4. Puerto: **4370**
5. Device type: **Standalone / Access terminal (no PUSH)**  
6. Intenta escanear o conectar manualmente.

> ⚠️ Si el sistema te pide “ADMS”, eso significa que el software solo acepta dispositivos con **modo PUSH**, lo cual el F19 no tiene de fábrica.

---

### 🧰 4. Alternativa técnica (si quieres mantener ZKBio Access)
Algunos técnicos logran conectar F19 mediante un **firmware PUSH modificado** (no oficial) que lo hace compatible con BioTime/BioAccess, pero esto:
- Anula garantía,  
- Y puede “brickear” el equipo.  
Así que solo se recomienda si ya tienes experiencia con ZK firmware tools.

---

### ✅ Recomendación práctica
Si tu objetivo es **centralizar control de acceso con ZKBio Access**, te conviene migrar a un equipo más nuevo (por ejemplo **ZKTeco ProID, SpeedFace-V5L, o F22**) que ya usan el nuevo protocolo.

Pero si solo quieres controlar usuarios, huellas y logs del F19, instala **ZKAccess 3.5/5.2**, que es 100 % funcional y más estable con ese hardware.

---

¿Podrías confirmarme la **versión exacta de tu ZKBio Access** (la ves en el título del navegador o en la esquina superior del programa)? Así te indico exactamente qué opciones de conexión admite tu versión.

---

**👤 Usuario** 14:47

este firmware tiene el equipo actualmente 8.0.4.6-20220919

---

**🤖 ChatGPT** 14:45

Excelente dato 👌  
El **firmware 8.0.4.6 (20220919)** indica que tu F19 está con **firmware ZMM220 / ZKAccess**, no con firmware **ZKBio Access (Push)**.  
👉 Esto **confirma que no es compatible nativamente con ZKBio Access** (ni ZKBio Access IVS ni ZKBio Access 5).

---

### 🔍 Qué significa esto
- El F19 con firmware **8.x.x.x** sigue usando el protocolo **ZKAccess SDK (TCP/UDP puerto 4370)**.  
- **ZKBio Access**, en cambio, requiere dispositivos con **firmware PUSH** (que envían datos al servidor usando HTTP/HTTPS o ADMS).  
- Por eso, aunque el equipo responde por IP y puedes entrar vía navegador, el software **no lo detecta ni se comunica**, porque no hablan el mismo “idioma”.

---

### 🧩 Opciones para ti

#### ✅ **Opción 1: Usar software ZKAccess 3.5 o 5.2**
- Es el software oficial para ese modelo.  
- Permite agregar el equipo directamente por IP y puerto 4370.  
- Puedes gestionar usuarios, huellas, tarjetas, horarios, registros, etc.  
- Es liviano, sin necesidad de base de datos externa.  

👉 Te recomiendo descargar **ZKAccess 3.5.1.3 (Build 2022)** desde el sitio de soporte de ZKTeco.

---

#### ⚙️ **Opción 2: Actualizar a firmware PUSH (bajo tu riesgo)**
Existe firmware alternativo para algunos F19 que los convierte en equipos PUSH, compatibles con ZKBio Access o BioTime, pero:
- **No es oficial ni garantizado por ZKTeco.**
- Puede dejar el equipo inutilizable si no es exactamente el modelo correcto (ZMM220, ZMM210, etc.).
- Necesitas el **ZK Firmware Tool** y el archivo `.bin` correcto.  

Solo te lo recomendaría si ya tienes respaldo del firmware actual y experiencia en flasheo de dispositivos ZKTeco.

---

#### 🚀 **Opción 3: Migrar a equipo nativo ZKBio Access**
Si tu meta es integrar todo bajo **ZKBio Access (plataforma centralizada con base de datos SQL y web UI)**, considera usar equipos nuevos:
- **F22, F28, ProID**, **SpeedFace-V5L**, **MB20-VL**, etc.  
Estos vienen con firmware **PUSH** y se agregan automáticamente al servidor al configurar la IP del servidor ADMS.

---

Si quieres, puedo ayudarte a **ver si tu equipo admite actualización a firmware PUSH sin riesgo**: necesito que me confirmes lo siguiente (lo ves en el navegador del F19, pestaña “Device Info”):

1. **Platform (ZEM / ZMM / ZLM)**  
2. **Device Name completo (ej. F19 ZMM220_T)**  
3. **Fingerprint Algorithm (ej. ZKFinger VX10.0)**  

Con eso puedo decirte exactamente si hay firmware PUSH disponible y seguro para tu equipo. ¿Me los puedes copiar aquí?

---
