---
title: "Conexión COM y GND RS-485"
date: 2026-01-12T10:19:51.577863
model: auto
chatgpt_id: 6964f4dc-05b8-8332-95f4-5894beabf3dc
starred: None
archived: False
tags: [chatgpt]
---

# Conexión COM y GND RS-485

**👤 Usuario** 10:24

en un sistema de control de acceso por ejemplo un lector de proximidad que se conecta por 45 a la unidad de control  el negativo y el común del 485 se puede conectar juntos ?

---

**🤖 ChatGPT** 10:19

Sí — **y en la práctica casi siempre *deben* ir juntos.**  
Te lo explico claro y sin humo, aplicado a control de acceso real (HID, ZKTeco, Suprema, Dahua, etc).

---

## 🔌 En RS-485 hay 3 cosas, no 2

Aunque muchos hablan solo de **A y B**, un bus RS-485 correcto es:

| Señal | Función |
|------|--------|
| A (D+) | Datos |
| B (D−) | Datos |
| GND / COM | Referencia eléctrica |

RS-485 **no es flotante**.  
Si no compartes referencia de tierra, el voltaje entre A y B se vuelve inestable y aparecen:

- Lecturas erráticas  
- Tarjetas que no se leen  
- Equipos que “desaparecen”  
- Daños en el transceiver RS-485

---

## 📌 Entonces:  
> ¿El negativo de alimentación y el COM del RS-485 se pueden unir?

**Sí.  
Y es lo correcto.**

El esquema correcto es:

```
Controladora                 Lector
+12V  --------------------->  +12V
GND   --------------------->  GND
RS485 A ------------------->  A
RS485 B ------------------->  B
COM (RS485) -----┐
                 └── unido a GND
```

En la controladora:
- **COM RS-485 debe ir al mismo GND de la fuente**

En el lector:
- **COM RS-485 debe ir al mismo GND de alimentación**

Esto crea una **referencia común**, que es lo que hace estable el bus.

---

## ⚠️ Qué pasa si NO los unes

Si solo conectas A y B sin tierra común:

- El RS-485 queda “flotante”
- Funciona… a veces
- Cuando hay:
  - Distancia
  - Ruido
  - Diferencias de potencial  
  → empieza a fallar

Eso es el típico caso:
> “Funciona cuando lo pruebo en banco, pero instalado no lee nada”

---

## 🧠 Regla de oro en control de acceso

Si el lector se alimenta desde la controladora:

> **GND alimentación = COM RS-485**

Si el lector tiene fuente aparte:

> **Igual debes unir tierras (GND de ambas fuentes)**

Si no lo haces → RS-485 inestable o muerto.

---

Si quieres, dime qué marca/modelo estás usando (ZK, Dahua, Suprema, Rosslare, etc) y te digo el pinout exacto como debe ir 🔧👍

---
