---
title: "Cisco C1111-4PW PoE"
date: 2025-07-21T11:50:24.256155
model: auto
chatgpt_id: 687e61bf-b0b0-8013-b14e-e0566b397163
starred: None
archived: False
tags: [chatgpt]
---

# Cisco C1111-4PW PoE

**👤 Usuario** 11:49

el cisco c1111-4pw es poe?

---

**🤖 ChatGPT** 11:50

Sí, el **Cisco C1111-4PW** (y, en general, la familia C1111-4P) **sí incluye capacidad PoE/PoE+**. Según la hoja de especificaciones:

- El modelo **C1111-4P** ofrece **2 puertos PoE** y **1 puerto PoE+** (802.3at) en sus 4 puertos LAN citeturn0search7.
- Las guías de instalación confirman que la serie 1100 admite opcionalmente PoE y PoE+ con una fuente de alimentación apropiada que puede entregar hasta 125 W para alimentar todos los puertos PoE citeturn0search8.

Por tanto, la versión con sufijo **“W”** (wireless), como tu **C1111-4PW**, mantiene esa capacidad PoE/PoE+. Si necesitas más detalles de configuración o algunos comandos para activarlo en el IOS XE, puedo ayudarte también.

👉 En resumen: **sí**, es PoE, con 2 puertos PoE y 1 de PoE+.

---

**👤 Usuario** 11:50

tengo uno y tengo 3 ap ubiquiti 6 lite, ya le hice el reset al cisco pero no encienden los ap

---

**🤖 ChatGPT** 11:51

Gracias por la info. Vamos paso a paso para ayudarte a identificar por qué tus **Ubiquiti UniFi 6 Lite** no encienden cuando los conectas al **Cisco C1111-4PW**:

---

### ✅ 1. **Verifica que los puertos PoE estén activos**
Aunque el router tenga capacidad PoE, los **puertos LAN no siempre vienen con PoE habilitado por defecto** tras un reset.

Ejecuta en consola (modo privilegiado):
```bash
show power inline
```
Eso te mostrará qué puertos tienen PoE habilitado y cuánta potencia están entregando.

También puedes revisar individualmente:
```bash
show power inline gigabitEthernet 0/1
```
(reemplaza `0/1` por el puerto donde conectaste el AP)

---

### ✅ 2. **Habilita PoE manualmente si está apagado**
Si PoE está “off”, actívalo así (modo configuración global):
```bash
interface gigabitEthernet 0/1
power inline auto
```
Repite para los demás puertos donde quieras conectar un AP.

---

### ✅ 3. **Revisa la fuente de poder**
El **Cisco C1111-4PW** necesita una fuente adecuada para entregar PoE. Por ejemplo:

- Fuente de 125W = puede dar PoE a varios dispositivos
- Fuente de baja potencia (< 60W) = puede que no alcance

Comando para verificar la potencia disponible:
```bash
show environment power
```

---

### ✅ 4. **Verifica el cableado**
Aunque parezca básico: ¿estás usando cables de red **Cat5e o superior** bien crimpados y sin daños? Un cable defectuoso o con conectores sueltos puede impedir la entrega de PoE.

---

### ✅ 5. **¿Los AP funcionan con PoE pasivo?**
No. Los **Ubiquiti UniFi 6 Lite** usan **802.3af (PoE estándar)**, que **es compatible con los puertos PoE del Cisco**. Si no encienden, el problema está en la entrega de energía, no en compatibilidad.

---

### ✅ Diagnóstico final rápido:

- ¿Los puertos LAN del Cisco encienden un LED ámbar al conectar el AP? → Si no, **no está entregando energía.**
- ¿Al ejecutar `show power inline` ves "Power denied" o "Off"? → **No está habilitado el PoE o no hay suficiente energía.**
- ¿Tienes la fuente de 125W o la estándar? → Las fuentes menores no permiten PoE completo.

---

¿Quieres que te ayude a configurar los puertos uno por uno? ¿O a interpretar el resultado de algún comando? Puedes copiar y pegar acá lo que ves en consola y te oriento.

---

**👤 Usuario** 11:51

estoy en windows, sirven estos comandos?

---

**🤖 ChatGPT** 11:52

¡Gracias por la aclaración! No, los comandos que te mostré (`show power inline`, etc.) **solo funcionan desde la consola del equipo Cisco**, no desde Windows directamente.

---

### 🔧 ¿Qué necesitas para acceder al Cisco desde Windows?

Puedes conectarte de dos maneras:

#### ✅ Opción 1: **Cable consola + programa terminal (PuTTY o Tera Term)**
1. Conecta un **cable consola** (azul o USB a serial) del puerto “CONSOLE” del Cisco al PC.
2. Abre **PuTTY** o **Tera Term** (gratis).
3. Conéctate al **puerto COM** correspondiente (puedes verlo en el Administrador de dispositivos de Windows).
4. Configura:
   - **Baud rate:** 9600
   - **Data bits:** 8
   - **Parity:** None
   - **Stop bits:** 1
   - **Flow control:** None

Ahora tendrás acceso a la consola para escribir los comandos que mencioné.

---

#### ✅ Opción 2: **Acceso por SSH (si está configurado)**
Si el router ya tiene IP y SSH activo, puedes usar PuTTY para conectarte así:
- **Host Name:** la IP del router (ej. `192.168.1.1`)
- **Port:** 22
- **Connection type:** SSH

---

### ¿Qué necesitas hacer ahora?
1. ¿Tienes el cable consola?
2. ¿Tienes acceso al router por red (IP) o solo físico?
3. ¿Quieres que te guíe paso a paso con PuTTY?

Dime eso y avanzamos según lo que tengas disponible.

---

**👤 Usuario** 11:53

no tengo cable consola

---

**🤖 ChatGPT** 11:54

Perfecto, gracias por confirmarlo. Como **no tienes cable consola**, las opciones para acceder al router Cisco son:

---

### ✅ OPCIÓN 1: Acceso por red (vía IP)

¿Puedes conectar tu PC al router Cisco por cable de red?

1. **Conecta tu PC a uno de los puertos LAN del Cisco.**
2. En tu PC, ve a **Inicio > CMD** y escribe:
   ```cmd
   ipconfig
   ```
   Fíjate si tienes una IP asignada del tipo `192.168.x.x` o similar.

3. Si obtienes una IP, intenta hacer ping a la **puerta de enlace**:
   ```cmd
   ping 192.168.1.1
   ```

4. Si responde, intenta abrir **PuTTY** o **PowerShell** y conectarte vía **SSH**:
   ```bash
   ssh admin@192.168.1.1
   ```
   (cambia `admin` por el usuario real si lo sabes)

---

### ❌ Si **no obtienes IP** y no tienes acceso por consola:

Entonces lamentablemente estás bloqueado. Al haber hecho un **reset de fábrica**, el equipo probablemente:
- Está sin dirección IP (modo sin configuración)
- No tiene DHCP habilitado
- No tiene SSH activado

Y sin cable consola, **no podrás acceder para activarlo**.

---

### 🔄 Solución recomendada:

**Consigue un cable consola USB a serial.** Es barato (~$5.000 CLP) y **esencial para equipos Cisco**. Uno típico:
- “**USB to RJ45 console cable para Cisco**”
- Se conecta al puerto “CONSOLE” azul del router.

Una vez que lo tengas, puedo guiarte paso a paso para:
- Acceder al equipo
- Habilitar PoE en los puertos
- Configurar IP, SSH, y DHCP si necesitas

---

¿Quieres que te recomiende uno en particular (por mercado libre o Amazon)?

---

**👤 Usuario** 11:55

o esperanza con el switch cisco, necesito un switch poe de 4 bocas el mas barato que funciona con ubiquiti, puede ser dahua o hikvision?

---

**🤖 ChatGPT** 11:56

Sí, totalmente: si necesitas **alimentar tus tres AP Ubiquiti 6 Lite** con un **switch PoE de 4 puertos**, hay varias opciones económicas que funcionan perfectamente — incluso con marcas como **Dahua, Hikvision o TP-Link**.

---

### ✅ Requisitos de tus AP UniFi 6 Lite:

- Estándar PoE: **IEEE 802.3af**
- Consumo máximo: **≈ 13.5 W por AP**
- Total estimado para 3 APs: **~41 W**

---

### 🔍 Opciones económicas compatibles (Chile o internacional):

#### 1. **TP-Link TL-SF1005P / TL-SG1005P**
- **4 puertos PoE + 1 uplink**
- PoE **802.3af** y algunos modelos también **802.3at**
- Potencia total: entre **58 W y 65 W**
- Muy confiable con Ubiquiti
- Precio estimado: **$35.000 - $45.000 CLP**

#### 2. **Hikvision DS-3E0105P-E/M**
- 4 puertos PoE + 1 uplink
- Soporta **802.3af/at**
- Potencia total: **35 W** (justo para 2-3 APs)
- Económico, pero revisa compatibilidad con carga completa
- Precio: **$30.000 - $40.000 CLP**

#### 3. **Dahua DH-PFS3005-4ET-60**
- 4 puertos PoE 802.3af/at
- Potencia total: **60 W**
- Muy buena opción con buena disipación de calor
- Precio: **$40.000 - $50.000 CLP**

---

### ⚠️ Recomendaciones:

- **Evita switches “PoE pasivo”** (no estándar) como algunos modelos antiguos de MikroTik.
- Asegúrate de que diga claramente **802.3af o 802.3af/at**, eso es lo que requiere UniFi.
- Los switches Dahua e Hikvision están hechos para cámaras, pero **funcionan bien con APs Ubiquiti** si cumplen con el estándar.

---

### 📦 Recomendación puntual:
> Si estás en Chile y quieres algo confiable, fácil de encontrar y compatible sin complicaciones:
**➡️ TP-Link TL-SG1005P (PoE+ 802.3af/at, 65W)**  
Es plug and play y suele andar entre $38.000 y $45.000 en tiendas como SP Digital, PC Factory o MercadoLibre.

---

¿Quieres que te busque uno ahora mismo según stock en Chile?

---
