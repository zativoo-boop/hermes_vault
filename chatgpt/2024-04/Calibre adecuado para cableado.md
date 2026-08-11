---
title: "Calibre adecuado para cableado"
date: 2024-04-10T09:28:26.336362
model: text-davinci-002-render-sha
chatgpt_id: f28e01d1-fc1a-40bf-9764-face7b33b13e
starred: None
archived: False
tags: [chatgpt]
---

# Calibre adecuado para cableado

**👤 Usuario** 09:28

hola chat, tengo un proyecto de cámaras de seguridad para proteger el perímetro de una papelera en coronel, son 1600 metros, va un poste cada 400metros y debemos alambrar con FO y cordón rvk, en cada poste se instalará un switch poe con 2 cámaras, una ptz y una térmica adicionalmente se instalara una sirena tipo claxon y un proyector led de 500w para iluminar y alertar cuando exista una intrusión, con estos datos puedes calcular el calibre del cable para la alimentación de 220V?

---

**🤖 ChatGPT** 09:28

¡Hola! Para calcular el calibre del cable necesario para la alimentación de 220V en este proyecto, necesitamos considerar la potencia total requerida y la distancia de cableado. 

Primero, determinemos la potencia total consumida por todos los proyectores LED y las sirenas tipo claxon. 

1. **Proyector LED**: 500W
2. **Sirena tipo claxon**: La potencia de una sirena tipo claxon puede variar, pero para este cálculo, tomemos un valor conservador de, digamos, 100W.

Entonces, la potencia total sería:

\(500W + 100W = 600W\)

Ahora, necesitamos considerar la pérdida de voltaje en el cable debido a la distancia. Dado que la distancia total del perímetro es de 1600 metros y hay postes cada 400 metros, tenemos 4 tramos de cable de 400 metros.

Para calcular la pérdida de voltaje, necesitamos conocer la resistencia del cable por metro. Esto depende del calibre del cable. Usualmente, para cables de alimentación de 220V, se utilizan calibres como 10 AWG, 12 AWG, etc. 

Supongamos que vamos a usar un calibre de cable de 10 AWG (aproximadamente 5.2 mm de diámetro).

La resistencia típica para el calibre 10 AWG es de alrededor de 1.037 ohmios por cada 1000 pies, lo que equivale a aproximadamente 3.4 ohmios por cada 1000 metros.

Entonces, para 400 metros tendríamos una resistencia de:

\(400 \text{ metros} \times \frac{3.4 \text{ ohmios}}{1000 \text{ metros}} = 1.36 \text{ ohmios}\)

Para los 4 tramos de 400 metros:

\(1.36 \text{ ohmios/tramo} \times 4 = 5.44 \text{ ohmios}\)

Ahora, podemos usar la Ley de Ohm (\(V = I \times R\)) para encontrar la caída de voltaje en el cable. 

Dado que queremos mantener una caída de voltaje mínima, supongamos una caída del 5%. Entonces:

\(V_{\text{caída}} = 0.05 \times 220V = 11V\)

Ahora, podemos usar esta caída de voltaje junto con la potencia total para calcular la corriente total utilizando la fórmula de potencia (\(P = V \times I\)):

\(I = \frac{P}{V} = \frac{600W}{220V} \approx 2.727 \text{ A}\)

Finalmente, podemos usar la Ley de Ohm nuevamente para encontrar la resistencia total del cable:

\(V_{\text{caída}} = I \times R_{\text{total}}\)

Entonces,

\(11V = 2.727A \times R_{\text{total}}\)

\(R_{\text{total}} = \frac{11V}{2.727A} \approx 4.03 \text{ ohmios}\)

Ahora podemos usar esta resistencia total y la resistencia por metro del cable para encontrar el calibre adecuado. Para un calibre de 10 AWG, la resistencia por metro es de aproximadamente 3.4 ohmios por 1000 metros.

Dividiendo la resistencia total por la resistencia por metro, obtenemos la longitud equivalente de cable que se ajusta a la resistencia total:

\( \frac{4.03 \text{ ohmios}}{3.4 \text{ ohmios/1000m}} = 1.186 \text{ km}\)

Entonces, necesitarías aproximadamente 1.186 kilómetros de cable. Dependiendo de la disponibilidad comercial, puedes encontrar el calibre adecuado de acuerdo con esta longitud. Generalmente, para distancias largas como estas, se prefieren calibres más gruesos como 8 AWG o incluso 6 AWG para minimizar la caída de voltaje.

---

**👤 Usuario** 09:29

como dato, tengo energía 220v en el primer punto, y los postes se conectaran en cascada

---

**🤖 ChatGPT** 09:30

Gracias por proporcionar esa información adicional. Con la conexión en cascada de los postes, la pérdida de voltaje se acumulará a lo largo de toda la longitud del cableado. Esto significa que la caída de voltaje total puede ser más significativa de lo que calculamos anteriormente.

Dado que la pérdida de voltaje se acumula a lo largo de los postes, necesitamos considerar la distancia total desde el punto de alimentación inicial hasta el poste más lejano. Si los postes se conectan en cascada, la distancia total desde el punto de alimentación inicial hasta el último poste sería de 1600 metros.

Voy a recalcular los parámetros usando esta nueva información:

1. **Distancia total**: 1600 metros.
2. **Potencia total**: 600W (500W para el proyector LED y 100W para la sirena).
3. **Voltaje de caída aceptable**: 5% de 220V = 11V.

Usaremos la misma fórmula \(V = I \times R\) para calcular la caída de voltaje, pero consideraremos ahora la distancia total de 1600 metros.

Primero, necesitamos calcular la resistencia total del cable considerando la distancia total de 1600 metros y el calibre de cable elegido (por ejemplo, 10 AWG).

La resistencia por metro del cable 10 AWG es de aproximadamente 3.4 ohmios por cada 1000 metros.

Entonces, la resistencia total del cable sería:

\(R_{\text{total}} = 1600 \text{ metros} \times \frac{3.4 \text{ ohmios}}{1000 \text{ metros}} = 5.44 \text{ ohmios}\)

Ahora, podemos usar la Ley de Ohm para encontrar la corriente total:

\(I = \frac{P}{V} = \frac{600W}{220V} \approx 2.727 \text{ A}\)

Usaremos esta corriente total y la resistencia total del cable para calcular la caída de voltaje:

\(V_{\text{caída}} = I \times R_{\text{total}} = 2.727 \text{ A} \times 5.44 \text{ ohmios} \approx 14.84V\)

Esta caída de voltaje es superior al 5% aceptable. Por lo tanto, es probable que necesites un calibre de cable más grueso o considerar otras opciones para reducir la pérdida de voltaje, como la instalación de subestaciones intermedias para alimentar secciones más largas del perímetro.

---

**👤 Usuario** 09:30

estoy considerando cordon rvk 3x2.5mm

---

**🤖 ChatGPT** 09:31

El cordón RVK (también conocido como cable RV-K) es comúnmente utilizado en instalaciones eléctricas para aplicaciones de alimentación y control. El calibre "3x2.5mm" indica que es un cable compuesto por 3 conductores, cada uno con un calibre de 2.5mm².

Para calcular la pérdida de voltaje con este tipo de cable, primero necesitamos determinar la resistencia total del cableado.

Dado que el cable RVK tiene tres conductores (fases) y vamos a utilizar uno de ellos para la alimentación de 220V, consideraremos solo un conductor para calcular la resistencia.

La resistencia del conductor se puede calcular usando la resistividad del material del conductor (generalmente cobre) y la longitud del cable. Para cables de 2.5mm², la resistividad típica es de aproximadamente 7.41 ohmios por kilómetro (o 0.00741 ohmios por metro).

Dado que la distancia total es de 1600 metros y estamos utilizando solo un conductor, la resistencia total del cable sería:

\(R_{\text{total}} = 1600 \text{ metros} \times 0.00741 \text{ ohmios/metro} = 11.856 \text{ ohmios}\)

Ahora, podemos usar la misma fórmula \(V = I \times R\) para calcular la caída de voltaje. Usaremos la corriente total calculada anteriormente (aproximadamente 2.727 A):

\(V_{\text{caída}} = I \times R_{\text{total}} = 2.727 \text{ A} \times 11.856 \text{ ohmios} \approx 32.35V\)

Esta caída de voltaje es mayor de lo que consideramos aceptable (11V), lo que significa que el cable RVK de 2.5mm² no sería adecuado para esta aplicación sin una pérdida de voltaje significativa.

Te recomendaría considerar un cable de mayor calibre, como un cable RVK de 4mm² o incluso 6mm², para minimizar la caída de voltaje y garantizar una alimentación adecuada a lo largo del perímetro. Es posible que también desees consultar a un electricista calificado para obtener asesoramiento específico sobre el tipo de cable y la instalación más adecuados para tu proyecto.

---

**👤 Usuario** 09:52

si hjaces el calculo con cable de 4mm cuanta caida de tensión te da?

---

**🤖 ChatGPT** 09:53

Por supuesto, calcularé la caída de tensión utilizando un cable RVK de 4mm². Usaremos la misma fórmula que antes:

\(R_{\text{total}} = 1600 \text{ metros} \times 0.004 \text{ ohmios/metro} = 6.4 \text{ ohmios}\)

Ahora, utilizaremos la misma corriente total de aproximadamente 2.727 A:

\(V_{\text{caída}} = I \times R_{\text{total}} = 2.727 \text{ A} \times 6.4 \text{ ohmios} \approx 17.44V\)

Con un cable de 4mm², la caída de tensión resultante es de aproximadamente 17.44V. Esto sigue siendo más alto que el 5% de la tensión de 220V (11V), pero es una mejora significativa con respecto al cable de 2.5mm². Dependiendo de tus tolerancias de pérdida de voltaje y el nivel de precisión requerido, este valor puede ser aceptable para tu aplicación.

---

**👤 Usuario** 09:56

con 4 mm pero 1400 metros cuanto te da?

---

**🤖 ChatGPT** 09:56

Claro, calcularé la caída de tensión utilizando un cable RVK de 4mm² para una distancia de 1400 metros:

\(R_{\text{total}} = 1400 \text{ metros} \times 0.004 \text{ ohmios/metro} = 5.6 \text{ ohmios}\)

Utilizando la misma corriente total de aproximadamente 2.727 A:

\(V_{\text{caída}} = I \times R_{\text{total}} = 2.727 \text{ A} \times 5.6 \text{ ohmios} \approx 15.36V\)

Con un cable de 4mm² y una distancia de 1400 metros, la caída de tensión sería de aproximadamente 15.36V. Esto es más bajo que el valor calculado anteriormente para una distancia de 1600 metros, lo que indica que reducir la distancia también reduce la caída de tensión. Dependiendo de tus requisitos específicos y tolerancias de pérdida de voltaje, este valor puede ser más aceptable para tu aplicación.

---
