---
title: "Cálculo UPS para CCTV"
date: 2025-04-28T20:06:11.118417
model: auto
chatgpt_id: 681017f2-a8bc-8013-a011-f73b4537ecb2
starred: None
archived: False
tags: [chatgpt]
---

# Cálculo UPS para CCTV

**👤 Usuario** 20:06

que datos necesitas para calcular la capacidad de una ups para un rack de cctv?

---

**🤖 ChatGPT** 20:06

Para calcular correctamente la **capacidad de una UPS** para un **rack de CCTV**, necesito que me entregues los siguientes **datos**:

1. **Listado de equipos** que estarán conectados a la UPS:
   - Ejemplos: NVR/DVR, switches PoE, cámaras IP (si están energizadas por el switch o directamente), servidores, monitores, etc.

2. **Consumo eléctrico de cada equipo**:
   - En **watts (W)** o **amperes (A)** y **voltaje (V)** (si el consumo viene en amperes, se puede convertir a watts: \( W = V \times A \)).
   - Si sólo tienes fichas técnicas o modelos de los equipos, también sirve para que yo los busque.

3. **Tiempo de respaldo deseado**:
   - ¿Cuánto tiempo quieres que la UPS mantenga funcionando el sistema en caso de corte de energía? (por ejemplo, 5 minutos, 15 minutos, 1 hora, etc.)

4. **Margen de crecimiento o seguridad**:
   - ¿Quieres considerar un margen extra (por ejemplo, 20-30%) para futuros equipos o para no llevar la UPS al 100% de carga?

5. **Voltaje de alimentación**:
   - ¿Es 220V o 110V? (depende del país y del equipamiento).

6. **Forma de onda requerida**:
   - ¿Los equipos requieren una UPS de **onda senoidal pura** o una **simulada**? (importante para NVRs, switches y equipos sensibles).

7. **Formato físico deseado**:
   - ¿UPS de torre, rackeable, o no tienes preferencia?

---

¿Quieres que prepare una pequeña planilla para que puedas completar estos datos fácil? 🚀

---

**👤 Usuario** 20:27

en rack 1 van solo 4 nvrs DHI-NVR5232-EI 12v 28,2w (ya que llevan 2 discos cada uno) y un sw de 24 bocas poe 12v 10w, no tendrá camaras conectadas en este punto, la upc debe durar 10 min y en formato rack, 220v, respeco de la onda espero tu recomendación, no consideres margen de ampliación

---

**🤖 ChatGPT** 20:27

Perfecto, con esos datos te armo el cálculo detallado:

---

**Equipos en Rack 1:**

- **4 NVRs DHI-NVR5232-EI**  
  - Cada uno: 28,2 W  
  - Total NVRs: \( 4 \times 28,2 = 112,8\ \text{W} \)

- **1 Switch de 24 bocas PoE** (sin cámaras conectadas)  
  - 10 W

**Consumo total**:  
\( 112,8 + 10 = 122,8\ \text{W} \)

---

**Condiciones:**

- Tiempo de respaldo: **10 minutos** (1/6 de hora)
- Voltaje: **220V**
- Formato: **rackeable**
- Margen de ampliación: **no considerar**
- Onda: **te recomiendo onda senoidal pura**, porque aunque estos equipos suelen tolerar onda simulada, el NVR trabaja con discos duros (sensibles a variaciones de energía) y un switch también se puede afectar si hay microcortes. Una UPS con onda senoidal es más estable y evita fallos en eventos de transferencia.

---

**Cálculo de capacidad mínima necesaria en VA:**

Para calcular la potencia en **VA**, se considera un **factor de potencia** típico de **0,8** para equipos electrónicos (si no se indica otro).

\[
\text{Potencia en VA} = \frac{\text{Potencia en W}}{\text{Factor de potencia}}
\]
\[
\text{Potencia en VA} = \frac{122,8}{0,8} = 153,5\ \text{VA}
\]

Redondeando, **mínimo 155 VA**.

---

**Cálculo del tamaño de la UPS para 10 minutos de autonomía:**

Las UPS no entregan toda su capacidad durante tiempo extendido, así que para 10 minutos (que es bastante poco), una UPS de **alrededor de 1000 VA / 900 W** estaría bien dimensionada y sobrada para soportar el consumo de 123 W durante esos 10 minutos (incluso un poco más).

**Conclusión:**

- **Capacidad sugerida**: UPS de **1000 VA** o **superior**, **onda senoidal pura**, **formato rackeable**.
- **Ejemplos de modelos** que podrían servir:
  - APC Smart-UPS SMT1000RMI2U
  - Eaton 5P 1550i Rackmount
  - CyberPower PR1000LCDRT2U (más económico, igual senoidal pura)

---

¿Quieres que además te arme una pequeña tablita con alternativas (económica, estándar y premium)? 🚀

---
