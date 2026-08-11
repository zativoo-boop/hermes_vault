---
title: "Dimensionamiento de UPS 48 Horas"
date: 2024-07-12T12:29:02.379650
model: auto
chatgpt_id: 98666c98-f922-4456-95f5-cf5d3e8aa166
starred: None
archived: False
tags: [chatgpt]
---

# Dimensionamiento de UPS 48 Horas

**👤 Usuario** 12:29

tengo una central de incendio la cual en stand  by consume 1400w por hora, el fin de semana el sitio queda sinb luz, de cuantos kva tendria que ser la ups para soportar 48 horas sin luz

---

**🤖 ChatGPT** 12:29

Para determinar de cuántos kVA debe ser la UPS para soportar 48 horas sin luz para una central de incendio que consume 1400W por hora, hay que seguir estos pasos:

1. **Calcular el consumo total en watts-hora (Wh):**
   - Consumo por hora: 1400W
   - Tiempo total: 48 horas

   \[
   \text{Consumo total} = 1400 \, \text{W} \times 48 \, \text{horas} = 67200 \, \text{Wh}
   \]

2. **Convertir el consumo total a kilowatt-hora (kWh):**

   \[
   67200 \, \text{Wh} = 67.2 \, \text{kWh}
   \]

3. **Convertir los kWh a kVAh (kilovolt-amperio-hora):**
   Para convertir de kW a kVA se usa el factor de potencia (Power Factor, PF). Si asumimos un factor de potencia típico de 0.8 (a menos que tengas un valor específico):

   \[
   \text{kVAh} = \frac{\text{kWh}}{\text{PF}} = \frac{67.2 \, \text{kWh}}{0.8} = 84 \, \text{kVAh}
   \]

4. **Calcular la potencia de la UPS en kVA:**
   Una UPS se dimensiona generalmente por su capacidad en kVA, además de su capacidad en tiempo. Para una duración de 48 horas:

   - La capacidad de la UPS debería ser mayor o igual a 1400W en kVA:

   \[
   \text{Potencia en kVA} = \frac{1400 \, \text{W}}{1000 \, \text{W/kW}} = 1.4 \, \text{kVA}
   \]

5. **Considerar una reserva adicional para seguridad:**
   Se recomienda tener una reserva adicional (por ejemplo, del 20%) para asegurarse de que la UPS pueda manejar variaciones y picos de consumo.

   \[
   \text{Reserva adicional} = 1.4 \, \text{kVA} \times 1.2 = 1.68 \, \text{kVA}
   \]

Por lo tanto, necesitarías una UPS con una capacidad mínima de 1.68 kVA, y debe tener una batería que pueda proporcionar 84 kVAh para cubrir las 48 horas de autonomía. 

Sin embargo, al considerar márgenes de seguridad y la posible degradación de las baterías con el tiempo, podrías considerar una UPS de aproximadamente 2 kVA con baterías adecuadas para asegurar las 48 horas de respaldo.

---

**👤 Usuario** 12:32

ahora si es consumo es de 2000w por hora?

---

**🤖 ChatGPT** 12:33

Si el consumo es de 2000W por hora, vamos a recalcular los valores necesarios para la UPS que debe soportar 48 horas sin luz.

1. **Calcular el consumo total en watts-hora (Wh):**
   - Consumo por hora: 2000W
   - Tiempo total: 48 horas

   \[
   \text{Consumo total} = 2000 \, \text{W} \times 48 \, \text{horas} = 96000 \, \text{Wh}
   \]

2. **Convertir el consumo total a kilowatt-hora (kWh):**

   \[
   96000 \, \text{Wh} = 96 \, \text{kWh}
   \]

3. **Convertir los kWh a kVAh (kilovolt-amperio-hora):**
   Para convertir de kW a kVA se usa el factor de potencia (Power Factor, PF). Si asumimos un factor de potencia típico de 0.8:

   \[
   \text{kVAh} = \frac{\text{kWh}}{\text{PF}} = \frac{96 \, \text{kWh}}{0.8} = 120 \, \text{kVAh}
   \]

4. **Calcular la potencia de la UPS en kVA:**
   Una UPS se dimensiona generalmente por su capacidad en kVA, además de su capacidad en tiempo. Para una duración de 48 horas:

   - La capacidad de la UPS debería ser mayor o igual a 2000W en kVA:

   \[
   \text{Potencia en kVA} = \frac{2000 \, \text{W}}{1000 \, \text{W/kW}} = 2 \, \text{kVA}
   \]

5. **Considerar una reserva adicional para seguridad:**
   Se recomienda tener una reserva adicional (por ejemplo, del 20%) para asegurarse de que la UPS pueda manejar variaciones y picos de consumo.

   \[
   \text{Reserva adicional} = 2 \, \text{kVA} \times 1.2 = 2.4 \, \text{kVA}
   \]

Por lo tanto, necesitarías una UPS con una capacidad mínima de 2.4 kVA, y debe tener una batería que pueda proporcionar 120 kVAh para cubrir las 48 horas de autonomía.

Sin embargo, al considerar márgenes de seguridad y la posible degradación de las baterías con el tiempo, podrías considerar una UPS de aproximadamente 3 kVA con baterías adecuadas para asegurar las 48 horas de respaldo.

---
