---
title: "Switch PoE para Ubiquiti"
date: 2025-02-10T15:13:14.919973
model: auto
chatgpt_id: 67aa41ba-a658-8013-a998-7786b0f714be
starred: None
archived: False
tags: [chatgpt]
---

# Switch PoE para Ubiquiti

**👤 Usuario** 15:13

cualquier switch poev me sirve para encender un ap ubiquiti AC-pto??

---

**🤖 ChatGPT** 15:13

No, no cualquier switch PoE te servirá para encender un **Ubiquiti UniFi AC Pro**. Este access point requiere **PoE pasivo de 48V** o **802.3af (PoE estándar)**.  

### Requisitos de alimentación:
- **PoE pasivo 48V** (0.5A)
- **PoE 802.3af** (estándar)  

### Consideraciones al elegir un switch PoE:
1. **Si el switch es 802.3af:** Funciona sin problemas.  
2. **Si el switch es 802.3at (PoE+):** También es compatible, ya que 802.3at es retrocompatible con 802.3af.  
3. **Si el switch es PoE pasivo pero no de 48V:** No funcionará.  
4. **Si el switch es PoE pasivo de 24V:** No servirá, ya que los AP de Ubiquiti más modernos requieren 48V.  

Si tienes dudas sobre un modelo específico, dime cuál es y te ayudo a verificar su compatibilidad. 🔍

---

**👤 Usuario** 15:14

tengo un ac-pro existente en obra y me piden extender la red algunos metros mas allá, la idea mia es poner un swtich en el punto del ap existente y entrar con el ethernet que alimenta al ap existente y de ahi salir con un patcord para el ap existente y con un cable ams largo al nuevo ap

---

**🤖 ChatGPT** 15:15

Sí, tu idea es válida y funcional, pero hay algunos puntos clave que debes considerar:  

### **Requerimientos y Consideraciones:**  
1. **Switch PoE adecuado**  
   - Asegúrate de que el switch **tenga puertos PoE 802.3af o PoE+ (802.3at)** para alimentar ambos APs.  
   - Un switch PoE pasivo de 24V **no servirá**, ya que el **AC Pro usa 48V**.  

2. **Fuente de alimentación actual**  
   - Si el AP existente está alimentado por un **inyector PoE**, no podrás simplemente conectar un switch sin cambiar la fuente de energía.  
   - La mejor opción es reemplazar el inyector con un **switch PoE con suficientes puertos**.  

3. **Capacidad del switch**  
   - Necesitas al menos **tres puertos** en el switch:
     - **1 puerto** para la entrada de red desde el switch principal.
     - **1 puerto** para el AP existente.
     - **1 puerto** para el nuevo AP.  

4. **Límite de longitud del cable Ethernet**  
   - Recuerda que el **máximo recomendado es 100 metros** entre dispositivos activos.  

### **Ejemplo de Instalación:**  
📌 Si actualmente usas un inyector PoE, reemplázalo con un switch PoE de al menos **3 puertos PoE** y al menos **1 puerto Uplink (sin PoE)**.  

🔹 **Conexión:**  
[Red Principal] ➝ [Nuevo Switch PoE] ➝ [Patchcord al AP existente]  
        ➝ [Cable más largo al nuevo AP]  

Si me dices qué switch tienes disponible o cuál piensas comprar, te puedo confirmar si es compatible. 🚀

---

**👤 Usuario** 15:16

podria utilizar entonces 2 inyctores y un switch convencional

---

**🤖 ChatGPT** 15:16

Sí, podrías utilizar **2 inyectores PoE** junto con un **switch convencional**, pero hay algunas consideraciones importantes:  

### **Esquema de Conexión:**  
1. **Switch convencional (sin PoE)** recibe la señal de red desde el switch principal.  
2. Desde el switch, sales con **dos cables Ethernet**, uno para cada AP.  
3. Antes de llegar a cada AP, intercalas un **inyector PoE** para alimentarlo.  

📌 **Ejemplo de conexión:**  
[Red Principal] ➝ [Switch convencional] ➝ [Inyector PoE 48V] ➝ [AP Existente]  
            ➝ [Inyector PoE 48V] ➝ [Nuevo AP]  

---

### **Ventajas de esta solución:**  
✅ No necesitas comprar un switch PoE, solo usas inyectores.  
✅ Es una alternativa económica si ya tienes un switch convencional.  

### **Desventajas:**  
❌ Mayor cantidad de cables y conexiones, lo que puede ser menos ordenado.  
❌ Necesitas **dos enchufes eléctricos** para los inyectores PoE.  
❌ Puede ser menos escalable si planeas agregar más APs en el futuro.  

Si ya tienes los inyectores y un switch disponible, esta opción es viable. Pero si planeas expandir la red, un **switch PoE** sería más práctico a largo plazo. 🚀

---
