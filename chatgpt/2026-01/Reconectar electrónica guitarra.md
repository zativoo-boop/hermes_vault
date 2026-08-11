---
title: "Reconectar electrónica guitarra"
date: 2026-01-18T17:41:35.978634
model: auto
chatgpt_id: 696d4555-bbd8-8328-bdd4-2540d91cfb0a
starred: None
archived: False
tags: [chatgpt]
---

# Reconectar electrónica guitarra

**👤 Usuario** 17:41

Chat ayudame mira se me soltó el arnes de la electronica de mi guitarra preferí desconectar todo para partir ordenado el problema es que no tome ninguna foto de como estaba antes y no encuentro ningún diagrama parecido para mi guitarra, usa 2 cápsulas hambucker y 2 potenciometros 1 de volumen y uno de todo (ambos b500k) y tiene una palanca de 3 posiciones 

---

**🤖 ChatGPT** 17:41

Perfecto, tranquilo 👍 esto tiene solución y **no es raro** que no encuentres el diagrama exacto, porque muchas guitarras con **2 humbuckers + 1 volumen + 1 tono + switch de 3 posiciones** usan el **mismo esquema base tipo Les Paul simplificado**.

Voy paso a paso para que lo puedas reconectar sin perderte 👇

---

## 🔧 ESQUEMA GENERAL (lo que deberías tener)

### Componentes:
- 2 cápsulas **Humbucker**
- 1 **potenciómetro de Volumen B500k**
- 1 **potenciómetro de Tono B500k**
- 1 **Selector 3 posiciones** (tipo toggle o blade)
- 1 **Jack mono**

---

## 🎸 CONEXIÓN ESTÁNDAR (FUNCIONA EN 90% DE LOS CASOS)

### 1️⃣ Cápsulas (Humbuckers)

Cada humbucker normalmente trae:
- **Vivo (hot)** → suele ser **rojo, blanco o amarillo**
- **Masa (ground)** → normalmente **negro o malla**

👉 Si tus cápsulas tienen **4 cables + malla**, probablemente ya estén soldados internamente (o debes unir dos colores entre sí).

### Conexión:
- Vivo cápsula **mástil → selector**
- Vivo cápsula **puente → selector**
- Todas las masas → **parte trasera del pote de volumen**

---

### 2️⃣ Selector de 3 posiciones

El selector tiene:
- **2 entradas** (una por cápsula)
- **1 salida común**

🔹 Conexión típica:
```
Cápsula mástil  → Pin A del switch
Cápsula puente → Pin B del switch
Salida común   → Entrada del potenciómetro de volumen
```

---

### 3️⃣ Potenciómetro de Volumen (B500k)

Visto desde atrás (patitas hacia ti):

```
[ 1 ] [ 2 ] [ 3 ]
```

✔ Conecta así:
- **Pin 1 → masa (carcasa del pote)**
- **Pin 2 (centro) → salida al jack (tip)**
- **Pin 3 → señal desde el selector**

📌 La carcasa del pote debe ir conectada a:
- Masa del jack
- Masa de cápsulas
- Masa del pote de tono

---

### 4️⃣ Potenciómetro de Tono (B500k)

- Un extremo → **masa**
- Pin central → **condensador**
- Otro lado del condensador → **pin 2 o 3 del volumen** (donde entra la señal)

🎯 Valor típico del capacitor:
- **0.022µF** (sonido más brillante)
- **0.047µF** (más oscuro)

---

### 5️⃣ Jack de salida

- **Tip (punta)** → cable desde pin central del volumen
- **Sleeve (cuerpo)** → masa común

---

## ⚠️ MUY IMPORTANTE (por tu foto)

En tu imagen se ve:
- Cables **rojo / azul / negro**
- Potes soldados al cuerpo (bien)
- Un cable suelto (probablemente masa o señal)

👉 Reglas clave:
✅ **Todas las masas deben estar unidas**
❌ **Nunca cruces señal con masa**
✅ El blindaje (si existe) va a masa

---

## 🔍 Si quieres, puedo ayudarte exacto a exacto

Si me dices:
1. Marca de la guitarra  
2. Colores exactos de cada cable de las cápsulas  
3. Tipo de selector (palanca tipo Strat o switch tipo LP)

👉 Te hago **el diagrama exacto para tu guitarra**, cable por cable.

Si quieres, también puedes subir una foto más clara del selector y de los potes 👍

---

**👤 Usuario** 17:56

Me puedes hacer un diagrama please una imagen 🙏

---

**👤 Usuario** 18:00

Pero tengo solo 2 potenciometro, agregaste 1 extra, mi guitarra no tiene un tercero 

---
