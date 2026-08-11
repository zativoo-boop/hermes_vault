---
title: "Voltaje en PoE"
date: 2025-05-07T11:05:21.439309
model: auto
chatgpt_id: 681b76af-3634-8013-bc65-04f5d016484e
starred: None
archived: False
tags: [chatgpt]
---

# Voltaje en PoE

**👤 Usuario** 11:05

cuanto voltaje da una boca poe?

---

**🤖 ChatGPT** 11:05

Una boca PoE (Power over Ethernet) puede entregar diferentes niveles de voltaje dependiendo del estándar que esté utilizando. Aquí están los valores típicos según cada estándar PoE:

### Estándares PoE y voltajes comunes:

| Estándar          | Potencia Máxima | Voltaje Típico | Corriente Aproximada |
|------------------|-----------------|----------------|-----------------------|
| **IEEE 802.3af** (PoE)     | 15,4 W           | 44–57 V DC      | Hasta 350 mA           |
| **IEEE 802.3at** (PoE+)    | 30 W             | 50–57 V DC      | Hasta 600 mA           |
| **IEEE 802.3bt** (PoE++):<br>Tipo 3 | 60 W             | 50–57 V DC      | Hasta 960 mA           |
| **IEEE 802.3bt** (PoE++):<br>Tipo 4 | 100 W            | 50–57 V DC      | Hasta 1,9 A            |

> Nota: Aunque el voltaje puede variar levemente, la mayoría de los dispositivos PoE trabajan con **48V DC nominales** como estándar común.

¿Tienes un equipo específico que quieres alimentar con PoE?

---

**👤 Usuario** 11:07

tengo una camara ip que esta a 150 metros de un switch poe de 24p 370w y esta completo de camaras, pero la que está a 150 metros se me cuelga en ocaciones, mi hipotesis es que falla por alimentación, ya que al reiniciarla opera con normalidad pero a las horas vuelve a fallar

---

**🤖 ChatGPT** 11:07

Tu hipótesis es muy razonable: **es altamente probable que la caída de voltaje en los 150 metros de cable esté afectando la alimentación de la cámara**, especialmente si:

- El switch está cercano a su límite de potencia total (370W).
- Estás usando cable UTP de categoría básica (Cat 5e o inferior).
- La cámara tiene un consumo cercano al límite de lo que puede entregar PoE (por ejemplo, cámaras con IR, motores o calefactores).

### Causas probables del problema:
1. **Caída de voltaje por distancia**: A 150 metros, el voltaje puede caer por debajo del mínimo necesario para operar de forma estable. Aunque el estándar Ethernet limita el cable a 100 metros, algunos instaladores extienden esa distancia bajo ciertas condiciones, pero no es confiable.
2. **Consumo acumulado en el switch**: Si todas las 24 bocas están alimentando cámaras, es probable que el switch esté repartiendo menos potencia por puerto, y no llegue lo suficiente a la cámara más lejana.
3. **Calidad del cable o conectores**: Si el cable UTP tiene alto AWG (es decir, conductores más delgados), o si los conectores están defectuosos, la resistencia aumenta y con ella la caída de tensión.

---

### Soluciones recomendadas:

#### ✅ Opción 1: **Instalar un inyector PoE más cercano a la cámara**
- Usa un inyector PoE local (a menos de 100 metros de la cámara), alimentado desde corriente 220V.
- Conectas el inyector al cable de red que viene del switch (solo datos) y este sí entrega alimentación fresca a la cámara.

#### ✅ Opción 2: **Reubicar un switch PoE intermedio**
- Si tienes una caseta o gabinete a mitad de camino, podrías poner ahí un switch PoE pequeño con uplink desde el principal, que alimente solo esa cámara o un grupo cercano.

#### ✅ Opción 3: **Usar un extensor PoE activo con alimentación externa**
- Algunos extensores PoE (como los de Ubiquiti o Planet) permiten recibir alimentación y retransmitir PoE hasta 200 metros, pero debes alimentar el extensor con 48V desde una fuente cercana.

---

### Verificación sugerida:
- **Mide el voltaje en el conector RJ45** de la cámara con un medidor PoE tester cuando está encendida. Si está por debajo de 44V, es probable que ese sea el problema.
- **Consulta el consumo real de la cámara** (en W) y compáralo con la capacidad PoE del puerto.

¿Sabes cuántos watts consume esa cámara o el modelo exacto?

---

**👤 Usuario** 11:09

es una lpr iDS-2CD7A46G0/P-IZHS(Y) Hikvision 

esto indica el datasheet 
12 VDC ± 20%, 1.19 A, max. 14.28 W, three-core terminal block
PoE: 802.3at, Type 2, Class 4, 42.5 V to 57 V), 0.396 A to 0. 295 A, max. 16.8 W

---

**🤖 ChatGPT** 11:09

Gracias, esa cámara **iDS-2CD7A46G0/P-IZHS(Y)** de Hikvision tiene un consumo bastante elevado para estándares PoE, y con los datos del datasheet se confirma:

- **Consumo máximo por PoE: hasta 16.8 W**, usando **IEEE 802.3at (PoE+), Clase 4**
- **Requiere al menos 42.5V DC para operar correctamente por PoE**

A 150 metros, estás **muy por fuera del límite recomendado (100 m)** del estándar Ethernet, y a esa distancia es **altamente probable que el voltaje caiga por debajo de los 42.5V mínimos necesarios**, especialmente si el switch está cargado.

---

### 🔍 Diagnóstico respaldado:
- La cámara requiere **PoE+ (802.3at)**, **no PoE básico (802.3af)**.
- A 150 m, un cable típico (Cat5e o Cat6) puede tener **una caída de hasta 5–10V**, dependiendo del grosor del conductor (AWG) y la calidad de instalación.
- Esa caída **puede llevar el voltaje por debajo del umbral crítico**, lo que causa cuelgues, reinicios o pérdida de conexión.
- El hecho de que **se recupere al reiniciarla** es típico de una cámara que logra arrancar con el voltaje inicial, pero luego colapsa por consumo sostenido.

---

### ✅ Soluciones recomendadas en este caso:

#### 🔌 Opción 1: **Fuente externa de 12VDC (preferida si es viable)**
- La cámara admite 12 VDC ±20%, es decir, entre **9.6V y 14.4V**.
- Puedes instalar una **fuente de poder local de 12VDC/2A** cerca de la cámara.
- Solo usas el cable de red para datos (sin PoE).
- Asegúrate de usar el conector de 3 pines (three-core terminal block) correctamente polarizado.

#### ⚡ Opción 2: **Inyector PoE+ cercano (menos de 100 m)**
- Instalas un **inyector PoE+ (802.3at, 30W)** a menos de 100 m de la cámara.
- El inyector toma el cable que viene del switch (solo datos) y entrega alimentación nueva.
- Asegúrate de que el inyector sea compatible con Clase 4.

#### 📦 Opción 3: **Switch PoE+ intermedio**
- Instalar un switch PoE+ chico (4-8 puertos) en una caseta o gabinete a ~75 m del switch principal y ~75 m de la cámara.

---

¿Tienes posibilidad de alimentar la cámara con una fuente 12VDC en el sitio, o sería más factible instalar un inyector PoE+ intermedio?

---

**👤 Usuario** 11:10

el cable por lo menos es cat6a marca panduit, descarto que sea problema de alambrado

---

**🤖 ChatGPT** 11:10

Perfecto, si estás usando **cable Cat6A Panduit**, eso descarta:

- Pérdidas significativas por calidad de conductor (es un cable excelente).
- Problemas por interferencia o mala aislación.
- Problemas típicos de conectores mal hechos (si están certificados correctamente).

Sin embargo, incluso con cable de alta calidad, **150 metros sigue siendo demasiado para PoE+ (802.3at)**, y se producirán **pérdidas por caída de voltaje debido a la distancia física**, no a la calidad del cable. El estándar sigue limitado a 100 metros por una razón fundamental: **la resistencia del cobre (ohmios por metro) y la caída de tensión resultante bajo carga.**

---

### 📉 Estimación rápida de caída de voltaje (para Cat6A 23 AWG):
- Resistencia por conductor ≈ 0.058 ohmios por metro (ida y vuelta = 116 ohmios a 100 m).
- A 150 m: ≈ **0.087 ohmios × 2 × 150 = 26.1 ohmios totales**
- Si la cámara consume 0.35 A (PoE+):  
  **V = I × R = 0.35 × 26.1 ≈ 9.1 V de caída**  
  → Si el switch entrega 48 V, a la cámara podrían llegarle solo ~39 V: **muy por debajo del mínimo requerido de 42.5 V**.

---

### ✅ Conclusión y acción recomendada:

Aunque el cable es de primer nivel, **la distancia es físicamente excesiva para PoE+ confiable.**

**Solución ideal**:
- Instala un **inyector PoE+ (802.3at, 30W)** a menos de 100 metros de la cámara.
- O, si tienes acceso a corriente cerca de la cámara, conecta una **fuente de 12VDC 2A** directamente al terminal block de la cámara.

¿Tienes acceso a corriente eléctrica cerca de la cámara, o deberías evaluar un inyector PoE intermedio?

---

**👤 Usuario** 11:12

el conector es norma t568A, que pines debo testear para saber el voltaje?

---

**🤖 ChatGPT** 11:12

Excelente pregunta. Para verificar el **voltaje PoE** con un multímetro en un conector RJ45 bajo **norma T568A**, debes identificar qué pares están siendo usados para entregar la alimentación según el tipo de PoE:

---

### 🔌 Tipos de PoE:  
#### 1. **PoE tipo A (Endspan)** – alimentación por los mismos pares que llevan datos  
- **Pines usados para voltaje:**
  - **Pin 1 (verde/blanco)** → +V
  - **Pin 2 (verde)** → +V  
  - **Pin 3 (naranja/blanco)** → -V
  - **Pin 6 (naranja)** → -V

#### 2. **PoE tipo B (Midspan)** – alimentación por los pares no usados para datos (solo en Fast Ethernet, no en Gigabit)  
- **Pines usados:**
  - **Pin 4 (azul)** → +V
  - **Pin 5 (azul/blanco)** → +V  
  - **Pin 7 (marrón/blanco)** → -V
  - **Pin 8 (marrón)** → -V

> **IMPORTANTE**: Como estás usando **Cat6A y muy probablemente Gigabit Ethernet**, **se usan los 4 pares para datos**, por lo que **PoE se inyecta sobre los mismos pares de datos (tipo A o 4-pair en PoE++)**, no por los "libres" como en PoE tipo B tradicional.

---

### ✅ Para medir el voltaje PoE (más confiable en tipo A):
1. Conecta el cable al switch PoE y a la cámara (o a una carga PoE).
2. Coloca tu multímetro en voltaje DC (mínimo escala de 50V).
3. Inserta las puntas del multímetro en:
   - **Rojo (positivo)** en **pin 1 o 2**
   - **Negro (negativo)** en **pin 3 o 6**

   También puedes probar:
   - **Rojo en pin 4 o 5**, **Negro en pin 7 u 8** (por si el switch usa tipo B o 4-par con PoE++).

4. Deberías leer algo entre **44V y 57V DC**, si el switch está inyectando correctamente y no hay caída excesiva.

---

¿Quieres que te indique visualmente cómo son los pines en un conector T568A para que puedas identificar exactamente dónde medir?

---
