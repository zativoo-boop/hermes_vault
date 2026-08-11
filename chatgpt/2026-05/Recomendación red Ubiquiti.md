---
title: "Recomendación red Ubiquiti"
date: 2026-05-05T17:15:27.021161
model: auto
chatgpt_id: 69fa5d50-9e88-83e9-8817-1e39ffddbea0
starred: None
archived: False
tags: [chatgpt]
---

# Recomendación red Ubiquiti

**👤 Usuario** 17:17

estoy armando una red de 65 puntos de red y 3 APs, pero necesito que sea todo ubiquiti, me recomiendas modelo en esta marca, no lo mas top, pero tampoco lo mas barato, algo intermedio, incluye 1 consola 2 switch de 24 100/1000 y uno de 24 poe 100/1000, 3 ap u6 o u6lite

---

**🤖 ChatGPT** 17:15

Buenísimo proyecto 👀🔥 — 65 puntos + 3 AP ya es una red “seria”, así que estás justo en ese punto donde elegir bien los equipos te evita cuellos de botella después.

Voy directo a una **configuración Ubiquiti intermedia (ni pro ni básica)**, bien balanceada para oficina/empresa chica-mediana:

---

## 🧠 Arquitectura recomendada (resumen)
- 1 consola (gateway + controller)
- 2 switches 24p no PoE
- 1 switch 24p PoE (para AP + crecimiento)
- 3 AP WiFi 6

---

## 🔷 Consola (core del sistema)
### 💡 Opción recomendada (equilibrio perfecto)
product["turn0product1","Ubiquiti Cloud Gateway Ultra",{"render_as":"hero","description":"Gateway UniFi con controller integrado, ideal para redes empresariales medianas sin irse a gama alta"}]

**Por qué este:**
- Corre UniFi Network (no necesitas Cloud Key aparte)
- Maneja sin problema 65+ dispositivos
- VPN, firewall, VLAN, todo integrado
- Mucho más limpio que armar Dream Machine + extras

👉 Alternativa si quieres más músculo:  
- entity["turn0product4","Ubiquiti Cloud Gateway Max"] (más throughput, pero ya sube de gama)

---

## 🔌 Switches de acceso (no PoE)
Para tus puntos de red cableados:

### 🧩 Opción estándar
product["turn0product3","Ubiquiti UniFi USW-24 Gigabit Switch",{"render_as":"block","description":"Switch L2 administrable 24 puertos Gigabit ideal para distribución de red cableada"}]

**Compra 2 unidades**

✔ 24 puertos 10/100/1000  
✔ Administración UniFi  
✔ Silencioso (fanless)  
✔ Perfecto para puestos de trabajo

---

## ⚡ Switch PoE (clave para APs + crecimiento)
### 💡 Recomendado (intermedio real)
product["turn0product0","Ubiquiti UniFi USW-24-PoE",{"render_as":"block","description":"Switch 24 puertos con 16 PoE+ ideal para APs, cámaras y dispositivos IP"}]

**Importante:**
- 16 puertos PoE+ (no todos)  
- Budget total ~95W citeturn0search0  

👉 Esto alcanza para:
- 3 AP (≈10-13W c/u)
- algunas cámaras o teléfonos

⚠️ Ojo: si el proyecto crece (muchas cámaras), este se queda corto → ahí saltas a Pro.

---

## 📡 Access Points
### 💡 Opción costo/calidad
product["turn0product2","Ubiquiti UniFi U6 Lite",{"render_as":"block","description":"AP WiFi 6 económico y estable, ideal para oficinas con densidad media"}]

**Compra 3 unidades**

✔ WiFi 6  
✔ 2x2 MIMO  
✔ ~1200 Mbps en 5GHz  
✔ Consumo bajo (perfecto para ese switch)

👉 Alternativa si quieres más cobertura:
- U6+ o U6 Pro (mejor rendimiento, más caro)

---

# 📊 PRODUCT COMPARISON TABLE (equipos clave)

| Componente | entity["turn0product1","Cloud Gateway Ultra"] | entity["turn0product3","USW-24"] | entity["turn0product0","USW-24-PoE"] | entity["turn0product2","U6 Lite"] |
|---|---|---|---|---|
| Tipo | Gateway + Controller | Switch L2 | Switch L2 PoE | Access Point |
| Puertos | WAN + LAN | 24x GbE | 24x GbE | 1x GbE |
| PoE | ❌ | ❌ | ✅ (16 puertos) | ✅ (recibe) |
| Gestión UniFi | ✅ | ✅ | ✅ | ✅ |
| Uso principal | Core/red | Usuarios cableados | AP + dispositivos PoE | WiFi |
| Escalabilidad | Media | Alta | Media | Media |

---

## 🧠 Mi lectura técnica (importante)
Tu diseño está **bien pensado**, pero te dejo 2 recomendaciones clave:

### 1. Distribución ideal
- Switch PoE → APs + cámaras + IoT
- Switches normales → puestos de trabajo

### 2. Backbone
Conecta todo así:
```
Gateway → Switch PoE → Switch 1 → Switch 2
```
(o mejor aún en estrella si puedes)

---

## ⚠️ Punto crítico que muchos olvidan
El **USW-24-PoE tiene solo 95W** → si en el futuro agregas:
- cámaras PoE
- teléfonos IP
- más APs  

👉 te vas a quedar corto (esto pasa MUCHO en proyectos reales) citeturn0search4  

---

## 🏁 Conclusión clara
Tu stack ideal intermedio sería:

- 1x Cloud Gateway Ultra  
- 2x USW-24  
- 1x USW-24-PoE  
- 3x U6 Lite  

💥 Con esto tienes:
- red ordenada  
- gestión centralizada  
- escalabilidad razonable  
- costo controlado  

---

Si quieres, te puedo armar el **diagrama completo tipo rack + VLAN + segmentación (CCTV / usuarios / invitados)** — ahí es donde realmente se vuelve pro tu proyecto 😏

---
