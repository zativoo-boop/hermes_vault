---
title: "Honor Watch 5 NFC"
date: 2026-03-05T13:14:49.587434
model: auto
chatgpt_id: 69a9abea-14c0-8331-a701-89f849be17c0
starred: None
archived: False
tags: [chatgpt]
---

# Honor Watch 5 NFC

**👤 Usuario** 13:14

Bro tengo un Smart watch marca Honor modelo honor watch 5, mi telefono lo detecta como tarjeta mifare por el sensor nfc

---

**🤖 ChatGPT** 13:14

¡Buen dato bro! 🔎 Eso que detectaste es súper interesante.

Si tu **teléfono detecta el entity["product","Honor Watch 5","smartwatch"] como una tarjeta **MIFARE** a través del **NFC**, normalmente significa que el reloj está **emulando una tarjeta NFC**. Esto se usa para funciones como:

- **Pagos sin contacto**
- **Llaves digitales**
- **Tarjetas de transporte**
- **Credenciales de acceso**

En términos técnicos, el reloj probablemente está usando **HCE (Host Card Emulation)** o un **Secure Element** para comportarse como una tarjeta NFC tipo **MIFARE** cuando el teléfono lo escanea.

### Pero ojo con algo importante
Que el teléfono lo detecte como **MIFARE** **no significa necesariamente que sea una MIFARE Classic real**. Muchos dispositivos simplemente:

- responden con un **UID**
- usan un **tipo de tecnología similar**
- o se presentan como **ISO 14443 Type A** (la base de MIFARE)

y el lector lo etiqueta como "MIFARE".

### Lo interesante para tu caso (control de acceso)
Como tú trabajas con **tarjetas MIFARE y lectores Wiegand**, esto abre una posibilidad interesante:

Podrías intentar ver si el reloj **emite un UID fijo**, lo que permitiría usarlo como credencial.

Para probarlo podrías:

1. Escanear el reloj con apps como:
   - **NFC Tools**
   - **NXP TagInfo**
2. Revisar:
   - **UID**
   - **Tipo de chip detectado**
   - **ISO standard (14443A / 14443B)**

### Lo que quiero saber ahora 👀
Para afinar más la respuesta:

1. ¿Con qué app lo detectaste?
2. ¿Te muestra **UID o número de serie**?
3. ¿El reloj estaba en alguna función tipo **wallet / tarjeta / transporte** cuando lo escaneaste?

Porque si efectivamente **emite UID**, incluso podrías **probarlo en un lector ZKTeco o Dahua** y ver si lo toma como tarjeta 😏.  
Y ahí se pone muy entretenido el experimento.

---

**👤 Usuario** 13:16

Mira, peri me di cuenta que cada vez que lo leo la serie cambia 

---

**🤖 ChatGPT** 13:16

¡Buen experimento bro! 🔬 Se ve clarito en tu captura lo que está pasando.

Tu reloj está presentándose como **entity["nfc_chip","NXP MIFARE Plus","NFC chip family"]** bajo el estándar **entity["nfc_standard","ISO/IEC 14443-4","contactless smart card standard"]**, que es el mismo tipo de comunicación que usan muchas **tarjetas inteligentes seguras**.

Pero el detalle clave que descubriste es este:

### 🔑 El UID cambia cada vez
El **Serial number (UID)** que ves (`08:72:D5:4E`) **no es fijo**, por eso cada lectura te muestra uno distinto.

Eso se llama **UID aleatorio (Random UID)** y se usa por seguridad para evitar:

- clonación de credenciales
- seguimiento del dispositivo
- uso como identificador permanente

Muchos dispositivos modernos hacen esto, especialmente relojes, teléfonos y tarjetas virtuales.

### Lo que indican los datos de tu captura
- **Technology:** IsoDep, NfcA → comunicación tipo smartcard
- **SAK 0x20** → típico de tarjetas avanzadas tipo MIFARE DESFire / Plus
- **NFC Forum Type 4** → estructura usada para apps NFC modernas
- **Record:** `app/hwonehop` → probablemente una app interna del ecosistema Honor

### ⚠️ Consecuencia para control de acceso
Como el **UID cambia**, tu reloj **no sirve como tarjeta directa para lectores que usan UID**, por ejemplo:

- lectores **Wiegand 26**
- lectores **ZKTeco / Dahua básicos**
- lectores que solo capturan **CSN**

Porque cada lectura enviaría **un número distinto**.

### 🧠 Pero esto es interesante para alguien que trabaja con control de acceso (como tú)
Significa que el reloj está usando un **modo de emulación segura**, probablemente **HCE**, donde:

- el UID es dinámico  
- la autenticación real ocurre a nivel de **aplicación NFC**

Esto es más parecido a cómo funcionan:

- **entity["mobile_app","Google Wallet","mobile payment app"]**
- **entity["mobile_app","Apple Wallet","mobile payment app"]**

### Experimento entretenido que podrías hacer 😏
Prueba esto:

1. Acerca el reloj a un **lector Dahua o ZKTeco**.
2. Mira si el lector:
   - no detecta nada
   - detecta pero cambia el número
   - o detecta siempre el mismo.

A veces los lectores antiguos **ignoran el random UID** y muestran uno base.

### Dato curioso
Si el reloj permitiera **emulación de tarjeta de acceso**, podrías usarlo como credencial NFC real. Algunos relojes lo permiten, pero normalmente **solo dentro de apps específicas**.

---

Si quieres, muéstrame otra captura cuando lo vuelvas a leer.  
Hay **dos detalles técnicos (ATQA y SAK)** que me gustaría revisar contigo porque **podrían revelar exactamente qué tipo de emulación está usando el reloj**. Y ahí se pone aún más nerd el análisis 😄.

---
