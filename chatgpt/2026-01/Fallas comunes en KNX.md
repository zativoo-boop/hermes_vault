---
title: "Fallas comunes en KNX"
date: 2026-01-14T09:37:16.711320
model: auto
chatgpt_id: 69678dbc-dfec-8331-a7fa-67ef9ca512ee
starred: None
archived: False
tags: [chatgpt]
---

# Fallas comunes en KNX

**👤 Usuario** 09:37

Voy a revisar un sistema knx con un electricista, pero no sabemos mucho de knx, cuales son las fallas mas comunes y en que nos deberíamos enfocar para tratar de localizar el problema, pensando que sea algo físico y no de programación 

---

**🤖 ChatGPT** 09:37

Perfecto, si van **con foco eléctrico / físico (no programación)**, en KNX hay varios puntos típicos donde casi siempre aparece la falla. Te dejo una **guía práctica de terreno**, pensada para una primera visita con electricista.

---

## 1️⃣ Fuente de alimentación KNX (MUY común)
👉 **Primero que todo, revisen esto**

**Fallas típicas**
- Fuente sin tensión de salida (≈30 V DC)
- Fuente sobrecargada
- Fuente dañada por sobretensión
- Fuente en protección térmica

**Qué revisar**
- Medir salida: debería estar entre **29–31 V DC**
- Revisar LED de estado (normalmente verde fijo)
- Ver cuántos dispositivos cuelgan de la fuente (exceso de consumo)
- Revisar fusible interno si tiene

📌 *Si no hay 30 V estables → nada KNX funciona.*

---

## 2️⃣ Bus KNX (cableado verde)
👉 El **bus es el corazón del sistema**

**Fallas físicas frecuentes**
- Cortes parciales del cable
- Empalmes mal hechos
- Polaridad invertida (+ / –)
- Cable pisado, mordido, aplastado
- Conectores KNX sueltos

**Qué revisar**
- Continuidad del bus
- Polaridad correcta (rojo = + / negro = –)
- Que el bus no esté en corto
- Que no esté mezclado con 220 V en el mismo ducto sin separación

📌 *Un corto en cualquier punto puede botar todo el segmento.*

---

## 3️⃣ Sobretensiones / daños por red eléctrica
👉 Muy típico después de:
- Cortes de luz
- Trabajos eléctricos
- Tormentas

**Qué revisar**
- Actuadores con olor a quemado
- Relés pegados
- Módulos que no encienden LED
- Fuente KNX quemada pero 220 V OK

📌 *KNX es robusto, pero los actuadores no perdonan malas tierras.*

---

## 4️⃣ Actuadores (luces, persianas, climatización)
👉 Punto crítico porque mezcla **KNX + potencia**

**Fallas comunes**
- Relé soldado (canal siempre encendido/apagado)
- Actuador sin bus pero con 220 V
- Actuador con bus pero sin 220 V
- Canal muerto por sobrecarga

**Qué revisar**
- Tensión de alimentación del actuador
- LED de estado KNX
- Funcionamiento manual (botón local)
- Que el canal no esté sobrecargado

📌 *Si manual funciona pero no responde al bus → probable tema de bus o dirección.*

---

## 5️⃣ Sensores / pulsadores KNX
👉 Generalmente fallan menos, pero pasa

**Fallas típicas**
- Sin alimentación desde el bus
- Conector flojo
- Daño por humedad
- Golpes

**Qué revisar**
- LED de bus encendido
- Presencia de tensión KNX
- Conexión firme

📌 *Si no prende LED → no hay bus.*

---

## 6️⃣ Segmentación del bus (líneas, acopladores)
👉 En instalaciones medianas/grandes

**Fallas comunes**
- Acoplador de línea muerto
- Fuente por línea sin energía
- Línea secundaria en corto

**Qué revisar**
- Si una zona funciona y otra no
- LEDs en acopladores
- Aislar líneas para ver cuál cae

📌 *Desconectar por tramos ayuda MUCHO a encontrar el problema.*

---

## 7️⃣ Interferencias / mala instalación
👉 Error clásico de electricista no familiarizado con KNX

**Problemas típicos**
- Bus junto a cables de fuerza
- Canalización compartida
- Empalmes no certificados

📌 *KNX tolera ruido, pero no abusos.*

---

## 🔍 Orden recomendado de diagnóstico (en terreno)
1. Medir fuente KNX (30 V)
2. Revisar polaridad y continuidad del bus
3. Desconectar tramos para aislar cortos
4. Ver LEDs de dispositivos
5. Probar actuadores en modo manual
6. Revisar daños visibles / olor / temperatura

---

## 🧠 Tip clave
> **Si el sistema falla “todo junto” → fuente o bus**  
> **Si falla “por zonas” → línea, acoplador o tramo**  
> **Si falla “un punto” → actuador o sensor puntual**

---

Si quieres, dime:
- ¿Es casa, oficina o edificio?
- ¿Cuántos módulos aprox.?
- ¿Falla total o parcial?

Con eso te hago un **checklist exacto para ese escenario** 👍

---
