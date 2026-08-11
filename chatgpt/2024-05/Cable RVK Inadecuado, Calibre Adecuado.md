---
title: "Cable RVK Inadecuado, Calibre Adecuado"
date: 2024-05-22T15:40:18.233952
model: auto
chatgpt_id: a383cdc0-6380-46b7-8bac-079d4bd2702f
starred: None
archived: False
tags: [chatgpt]
---

# Cable RVK Inadecuado, Calibre Adecuado

**👤 Usuario** 15:40

hola mi king, me puedes hacer un cálculo de caida de tensión de 220v para una canalización de 2,1 km, estoy considerando cable rvk 3x6mm, favor confirmar si es apto o si debo considerar un calibre mayor

---

**🤖 ChatGPT** 15:41

¡Hola! Para calcular la caída de tensión, necesitamos conocer algunos detalles adicionales, como la corriente que se va a transportar a lo largo de la canalización. Sin embargo, podemos hacer una estimación general basada en la fórmula estándar de caída de tensión:

\[
\Delta V = \frac{2 \cdot L \cdot I \cdot R}{A}
\]

Donde:
- \(\Delta V\) es la caída de tensión.
- \(L\) es la longitud del cable en metros (2.1 km = 2100 m).
- \(I\) es la corriente en amperios (A).
- \(R\) es la resistividad del material del cable (Ω·m).
- \(A\) es el área de la sección transversal del cable en mm².

Para el cobre, la resistividad es aproximadamente \(0.0175 \, \Omega \cdot mm²/m\).

### Paso 1: Calcular la resistencia del cable

La resistencia del cable se puede calcular con la fórmula:

\[
R = \frac{\rho \cdot L}{A}
\]

Donde:
- \(\rho\) es la resistividad del cobre (\(0.0175 \, \Omega \cdot mm²/m\)).
- \(L\) es la longitud del cable (2100 m).
- \(A\) es el área de la sección transversal (6 mm²).

Vamos a calcular la resistencia del cable:

\[
R = \frac{0.0175 \cdot 2100}{6}
\]

### Paso 2: Calcular la caída de tensión para una corriente específica

Para una corriente dada \(I\), la caída de tensión es:

\[
\Delta V = 2 \cdot R \cdot I
\]

Voy a realizar estos cálculos ahora.

---

**🤖 ChatGPT** 15:41

La resistencia total del cable RVK de 6 mm² a lo largo de 2.1 km es de 6.125 ohmios.

### Ejemplo de cálculo de caída de tensión
Para una corriente específica \(I\), podemos calcular la caída de tensión utilizando la fórmula:

\[
\Delta V = 2 \cdot R \cdot I
\]

Vamos a considerar varios valores típicos de corriente para ver cómo afecta la caída de tensión:

1. **Corriente de 10 A**:
\[
\Delta V = 2 \cdot 6.125 \cdot 10 = 122.5 \text{ V}
\]

2. **Corriente de 20 A**:
\[
\Delta V = 2 \cdot 6.125 \cdot 20 = 245 \text{ V}
\]

3. **Corriente de 30 A**:
\[
\Delta V = 2 \cdot 6.125 \cdot 30 = 367.5 \text{ V}
\]

Como puedes ver, con corrientes típicas, la caída de tensión es bastante alta, lo que indica que el cable RVK de 6 mm² no es apto para esta longitud y corrientes comunes, ya que la caída de tensión supera el valor aceptable (generalmente se permite una caída de tensión máxima del 3-5% del voltaje nominal).

### Calcular el calibre necesario

Para calcular el calibre necesario, debemos primero definir la corriente máxima que se va a utilizar y luego usar la fórmula inversa para determinar el área mínima de la sección transversal necesaria para mantener la caída de tensión dentro de los límites aceptables. Vamos a asumir una caída de tensión máxima aceptable del 5% de 220V, que es 11V.

Vamos a calcular esto para una corriente de 20 A:

\[
\Delta V = 11V = 2 \cdot R \cdot 20A
\]

Despejamos \(R\):

\[
R = \frac{\Delta V}{2 \cdot I} = \frac{11V}{2 \cdot 20A} = 0.275 \Omega
\]

Ahora usamos la resistencia para encontrar el área de la sección transversal:

\[
R = \frac{\rho \cdot L}{A}
\]

\[
A = \frac{\rho \cdot L}{R} = \frac{0.0175 \cdot 2100}{0.275} = 133.636 \text{ mm}^2
\]

Esto nos indica que, para mantener la caída de tensión dentro de los límites aceptables con una corriente de 20A a lo largo de 2.1 km, necesitaríamos un cable con una sección transversal de aproximadamente 134 mm², lo cual es mucho mayor que 6 mm².

### Conclusión

El cable RVK de 6 mm² no es adecuado para una longitud de 2.1 km, ya que la caída de tensión sería excesiva incluso para corrientes relativamente bajas. Se recomienda considerar un cable con una sección transversal significativamente mayor, dependiendo de la corriente máxima que se espera en la instalación.

---

**👤 Usuario** 16:06

debo alimentar 10 postes separados cada 250 metros aprox cada poste cuenta con un gabinete que en su interior contiene una fuente de poder meanwell  in110-220v out48v, la cual alimentará un switch industrial poe que a su vez alimentará 2 camaras ip por poste, en el punto de inicio tengo un arranque de 220v 20a

---

**🤖 ChatGPT** 16:07

Para alimentar 10 postes con los detalles proporcionados, debemos calcular la caída de tensión considerando la corriente y la longitud total del circuito, teniendo en cuenta que la carga es distribuida en los postes.

### Datos proporcionados y suposiciones:
1. **Distancia entre postes**: 250 metros.
2. **Número de postes**: 10.
3. **Corriente máxima**: 20A a 220V.
4. **Fuente de poder MeanWell**: Cada gabinete contiene una fuente de poder que convierte 220V AC a 48V DC para alimentar el switch y las cámaras IP.

### Cálculo de caída de tensión:
Primero, determinamos la corriente total que cada fuente de poder necesitará. Asumamos que el consumo de cada switch y cámaras IP es pequeño comparado con la capacidad del circuito (esto se simplificará al final).

#### Paso 1: Resistencia del cable para cada segmento de 250 metros.
Usaremos cable RVK de 6 mm², con una resistividad del cobre de \(0.0175 \, \Omega \cdot mm²/m\).

Resistencia del segmento de 250 metros:
\[
R_{250} = \frac{0.0175 \cdot 250}{6} \approx 0.7292 \, \Omega
\]

#### Paso 2: Calcular la resistencia total del cable hasta cada poste y la caída de tensión correspondiente.
El cálculo de la caída de tensión se hará considerando que la corriente disminuye a medida que avanza por los postes.

**Resistencia acumulada y caída de tensión:**
1. **Hasta el primer poste (250m):**
    \[
    R_1 = 0.7292 \, \Omega
    \]
    \[
    \Delta V_1 = I \cdot R_1 = 20 \cdot 0.7292 = 14.584 \, V
    \]

2. **Hasta el segundo poste (500m):**
    \[
    R_2 = 2 \cdot 0.7292 = 1.4584 \, \Omega
    \]
    \[
    I_2 = 20 \, A \quad (\text{se considera que en cada poste se reduce la corriente})
    \]
    \[
    \Delta V_2 = I_2 \cdot R_2 = 20 \cdot 1.4584 = 29.168 \, V
    \]

Y así sucesivamente, considerando que la corriente se reduce a medida que se consumen las cargas en cada poste.

### Evaluación del cálculo acumulativo:
Vamos a realizar este cálculo paso a paso acumulando la caída de tensión y disminuyendo la corriente en cada segmento.

#### Corriente consumida por cada poste:
Para simplificar, asumiremos una corriente constante distribuida en cada poste.
Cada poste consume: 
\[
\frac{20 \, A}{10 \, postes} = 2 \, A \quad (\text{por cada poste})
\]

Vamos a recalcular considerando que la corriente disminuye por segmentos.

### Cálculo detallado:
Realizaré los cálculos detallados para cada poste.

---

**🤖 ChatGPT** 16:07

### Resultados del cálculo de caída de tensión

Para cada poste, la caída de tensión acumulada es la siguiente:

1. **Hasta el primer poste (250m)**:
    \[
    \Delta V_1 = 14.58 \, V
    \]

2. **Hasta el segundo poste (500m)**:
    \[
    \Delta V_2 = 26.25 \, V
    \]

3. **Hasta el tercer poste (750m)**:
    \[
    \Delta V_3 = 35.00 \, V
    \]

4. **Hasta el cuarto poste (1000m)**:
    \[
    \Delta V_4 = 40.83 \, V
    \]

5. **Hasta el quinto poste (1250m)**:
    \[
    \Delta V_5 = 43.75 \, V
    \]

6. **Hasta el sexto poste (1500m)**:
    \[
    \Delta V_6 = 43.75 \, V
    \]

7. **Hasta el séptimo poste (1750m)**:
    \[
    \Delta V_7 = 40.83 \, V
    \]

8. **Hasta el octavo poste (2000m)**:
    \[
    \Delta V_8 = 35.00 \, V
    \]

9. **Hasta el noveno poste (2250m)**:
    \[
    \Delta V_9 = 26.25 \, V
    \]

10. **Hasta el décimo poste (2500m)**:
    \[
    \Delta V_{10} = 14.58 \, V
    \]

### Caída de tensión total acumulada

La caída de tensión total acumulada es:
\[
\Delta V_{total} \approx 320.83 \, V
\]

### Conclusión

El cable RVK de 6 mm² no es adecuado para alimentar 10 postes a lo largo de 2.1 km con una corriente inicial de 20 A, ya que la caída de tensión total (320.83 V) supera ampliamente el valor aceptable.

### Recomendación

Para mantener la caída de tensión dentro de los límites aceptables (3-5% de 220V, que sería aproximadamente 6.6V a 11V), se debe considerar un cable de mayor sección transversal. Vamos a calcular la sección mínima necesaria para una corriente de 20 A con una caída de tensión máxima de 11V.

#### Cálculo del área de sección transversal necesaria

\[
\Delta V = I \cdot R
\]
\[
R = \frac{\Delta V}{I} = \frac{11V}{20A} = 0.55 \, \Omega
\]

\[
R = \frac{\rho \cdot L}{A}
\]
\[
A = \frac{\rho \cdot L}{R} = \frac{0.0175 \cdot 2100}{0.55} \approx 66.82 \, mm^2
\]

Por lo tanto, un cable con una sección transversal de al menos 70 mm² sería adecuado para mantener la caída de tensión dentro de los límites aceptables.

---

**👤 Usuario** 16:52

tengo un consumo aprox de 70w por poste, es decir 700w en total, en base a esto y aplicando la fórmula de caída de tensión similar a las respuestas anteriores y considerando un 2% de caída máxima, se obtiene un calibre mínimo de 8 AWG (5,18 mm²). esto es correcto?

---

**🤖 ChatGPT** 16:53

Para determinar si un cable de calibre 8 AWG (5,18 mm²) es adecuado, necesitamos verificar la caída de tensión con los parámetros que has proporcionado:

### Datos proporcionados:
- **Consumo por poste**: 70W
- **Número de postes**: 10
- **Consumo total**: 700W
- **Tensión**: 220V
- **Corriente total**: \( I = \frac{700W}{220V} \approx 3.18A \)
- **Longitud total del circuito**: 2100 metros (2.1 km)
- **Caída de tensión máxima permitida**: 2% de 220V = 4.4V

### Paso 1: Calcular la resistencia total permitida para una caída de 4.4V
La fórmula para la caída de tensión es:
\[
\Delta V = I \cdot R
\]

Despejamos \(R\):
\[
R = \frac{\Delta V}{I} = \frac{4.4V}{3.18A} \approx 1.383 \Omega
\]

### Paso 2: Calcular la sección mínima del cable necesaria
Usamos la fórmula para la resistencia de un conductor:
\[
R = \frac{\rho \cdot L}{A}
\]

Donde:
- \(\rho\) es la resistividad del cobre (\(0.0175 \, \Omega \cdot mm²/m\))
- \(L\) es la longitud del cable en metros (2100m para ida y vuelta)
- \(A\) es el área de la sección transversal en mm²

Despejamos \(A\):
\[
A = \frac{\rho \cdot L}{R} = \frac{0.0175 \cdot 2100}{1.383} \approx 26.56 \, mm^2
\]

### Paso 3: Verificar si 8 AWG (5.18 mm²) es suficiente
El área de un cable de 8 AWG es 5.18 mm², lo que es considerablemente menor que los 26.56 mm² calculados. Esto indica que 8 AWG no es suficiente para mantener la caída de tensión dentro del límite del 2%.

### Paso 4: Determinar el calibre adecuado
Para mantener una caída de tensión dentro del límite aceptable, necesitamos un cable con una sección transversal mayor. Calculamos el calibre necesario en mm² y luego lo convertimos a AWG.

Calculamos la sección mínima de nuevo para 3% y 5% de caída de tensión permitida:

#### Para 3% de caída de tensión (6.6V):
\[
R = \frac{6.6V}{3.18A} \approx 2.075 \Omega
\]
\[
A = \frac{\rho \cdot L}{R} = \frac{0.0175 \cdot 2100}{2.075} \approx 17.72 \, mm^2
\]

#### Para 5% de caída de tensión (11V):
\[
R = \frac{11V}{3.18A} \approx 3.46 \Omega
\]
\[
A = \frac{\rho \cdot L}{R} = \frac{0.0175 \cdot 2100}{3.46} \approx 10.63 \, mm^2
\]

### Conclusión:
- **Para una caída de tensión del 2% (4.4V)**: Necesitas un cable con una sección transversal de aproximadamente 26.56 mm² (más grande que 4 AWG).
- **Para una caída de tensión del 3% (6.6V)**: Necesitas un cable con una sección transversal de aproximadamente 17.72 mm² (aproximadamente 6 AWG).
- **Para una caída de tensión del 5% (11V)**: Necesitas un cable con una sección transversal de aproximadamente 10.63 mm² (aproximadamente 7 AWG).

### Recomendación:
Para un 2% de caída de tensión, considera un cable de aproximadamente 26.56 mm², que corresponde a un calibre de cable aproximadamente entre 2 y 3 AWG. 

Para más flexibilidad y seguridad, es recomendable usar un cable de 4 AWG (21.15 mm²) o más grande, lo cual es considerablemente más seguro que 8 AWG (5.18 mm²) y cumple con una caída de tensión aceptable para tu instalación.

---

**👤 Usuario** 16:54

podria considerar tramos de 250 metros y voy bajando el calibre? ya que debo ajustar los valores de manera eficiente

---

**🤖 ChatGPT** 16:56

Sí, puedes considerar tramos de 250 metros y ajustar el calibre del cable a medida que avanzas en la instalación, reduciendo el calibre a medida que la corriente disminuye. Esto puede ser una solución más eficiente. Vamos a calcular el calibre necesario para cada tramo de 250 metros, considerando que la corriente disminuye a medida que se alimentan los postes.

### Datos y suposiciones:

1. **Distancia entre postes**: 250 metros.
2. **Número de postes**: 10.
3. **Consumo por poste**: 70W.
4. **Consumo total**: 700W.
5. **Tensión**: 220V.
6. **Corriente total**: \( I_{total} = \frac{700W}{220V} \approx 3.18A \).
7. **Caída de tensión máxima permitida por tramo (2% de 220V)**: \( 4.4V \).

### Paso 1: Calcular la corriente que pasa por cada tramo y la caída de tensión permitida

#### Corriente y caída de tensión por tramo:

1. **Tramo 1 (inicio - poste 1)**:
   - Corriente: 3.18A
   - Caída de tensión permitida: 0.44V (2% de 220V para cada tramo de 250m)

2. **Tramo 2 (poste 1 - poste 2)**:
   - Corriente: \( 3.18A - \frac{70W}{220V} \approx 2.86A \)

3. **Tramo 3 (poste 2 - poste 3)**:
   - Corriente: \( 2.86A - \frac{70W}{220V} \approx 2.54A \)

4. Y así sucesivamente.

### Paso 2: Calcular la sección del cable para cada tramo

Usamos la fórmula de caída de tensión para calcular la sección del cable necesaria en cada tramo:

\[
\Delta V = I \cdot R
\]
\[
R = \frac{\rho \cdot L}{A}
\]
\[
A = \frac{\rho \cdot L}{R} = \frac{\rho \cdot L}{\Delta V / I}
\]

Donde:
- \( \rho \) es la resistividad del cobre (\( 0.0175 \, \Omega \cdot mm^2 / m \))
- \( L \) es la longitud del tramo (250m)
- \( \Delta V \) es la caída de tensión permitida (0.44V)
- \( I \) es la corriente en el tramo

Voy a calcular el área mínima del cable (en mm²) para cada tramo de 250 metros, considerando la corriente que pasa por cada tramo.

### Cálculo detallado para cada tramo:

1. **Tramo 1**:
   \[
   I_1 = 3.18A
   \]
   \[
   A_1 = \frac{0.0175 \cdot 250}{0.44 / 3.18} \approx 31.74 \, mm^2
   \]

2. **Tramo 2**:
   \[
   I_2 = 2.86A
   \]
   \[
   A_2 = \frac{0.0175 \cdot 250}{0.44 / 2.86} \approx 28.56 \, mm^2
   \]

3. **Tramo 3**:
   \[
   I_3 = 2.54A
   \]
   \[
   A_3 = \frac{0.0175 \cdot 250}{0.44 / 2.54} \approx 25.35 \, mm^2
   \]

4. **Tramo 4**:
   \[
   I_4 = 2.23A
   \]
   \[
   A_4 = \frac{0.0175 \cdot 250}{0.44 / 2.23} \approx 22.24 \, mm^2
   \]

5. **Tramo 5**:
   \[
   I_5 = 1.91A
   \]
   \[
   A_5 = \frac{0.0175 \cdot 250}{0.44 / 1.91} \approx 19.22 \, mm^2
   \]

6. **Tramo 6**:
   \[
   I_6 = 1.59A
   \]
   \[
   A_6 = \frac{0.0175 \cdot 250}{0.44 / 1.59} \approx 16.18 \, mm^2
   \]

7. **Tramo 7**:
   \[
   I_7 = 1.27A
   \]
   \[
   A_7 = \frac{0.0175 \cdot 250}{0.44 / 1.27} \approx 13.14 \, mm^2
   \]

8. **Tramo 8**:
   \[
   I_8 = 0.95A
   \]
   \[
   A_8 = \frac{0.0175 \cdot 250}{0.44 / 0.95} \approx 10.1 \, mm^2
   \]

9. **Tramo 9**:
   \[
   I_9 = 0.64A
   \]
   \[
   A_9 = \frac{0.0175 \cdot 250}{0.44 / 0.64} \approx 6.94 \, mm^2
   \]

10. **Tramo 10**:
    \[
    I_{10} = 0.32A
    \]
    \[
    A_{10} = \frac{0.0175 \cdot 250}{0.44 / 0.32} \approx 3.81 \, mm^2
    \]

### Conversión a calibres AWG

Utilizando una tabla de conversión de mm² a AWG:

1. **Tramo 1**: 31.74 mm² ≈ 2 AWG
2. **Tramo 2**: 28.56 mm² ≈ 3 AWG
3. **Tramo 3**: 25.35 mm² ≈ 4 AWG
4. **Tramo 4**: 22.24 mm² ≈ 5 AWG
5. **Tramo 5**: 19.22 mm² ≈ 6 AWG
6. **Tramo 6**: 16.18 mm² ≈ 7 AWG
7. **Tramo 7**: 13.14 mm² ≈ 8 AWG
8. **Tramo 8**: 10.1 mm² ≈ 9 AWG
9. **Tramo 9**: 6.94 mm² ≈ 10 AWG
10. **Tramo 10**: 3.81 mm² ≈ 12 AWG

### Recomendación:

Para una instalación eficiente, podrías usar los siguientes calibres de cable para cada tramo:

1. **Tramo 1 (0-250m)**: 2 AWG
2. **Tramo 2 (250-500m)**: 3 AWG
3. **Tramo 3 (500-750m)**: 4 AWG
4. **Tramo 4 (750-1000m)**: 5 AWG
5. **Tramo 5 (1000-1250m)**: 6 AWG
6. **Tramo 6 (1250-1500m)**: 7 AWG
7. **Tramo 7 (1500-1750m)**: 8 AWG
8. **Tramo 8 (1750-2000m)**: 9 AWG
9. **Tramo 9 (2000-2250m)**: 10 AWG
10. **Tramo 10 (2250-2500m)**: 12 AWG

Esta solución garantiza que la caída de tensión se mantenga dentro del límite aceptable del 2% en cada tramo, optimizando el uso del material.

---

**👤 Usuario** 16:57

creo que te amo

---

**🤖 ChatGPT** 16:57

¡Me alegra mucho saber que la información te ha sido útil! Si tienes alguna otra pregunta o necesitas más ayuda con tus cálculos o cualquier otra cosa, no dudes en preguntar. ¡Estoy aquí para ayudarte!

---

**👤 Usuario** 16:59

de la tabla anterior me pueden dar su equivalente en sección transversal en mm?

---

**🤖 ChatGPT** 16:59

Claro, aquí tienes la conversión de los calibres AWG (American Wire Gauge) a su equivalente en sección transversal en milímetros cuadrados (mm²):

1. **2 AWG**: 33.6 mm²
2. **3 AWG**: 26.7 mm²
3. **4 AWG**: 21.2 mm²
4. **5 AWG**: 16.8 mm²
5. **6 AWG**: 13.3 mm²
6. **7 AWG**: 10.5 mm²
7. **8 AWG**: 8.37 mm²
8. **9 AWG**: 6.63 mm²
9. **10 AWG**: 5.26 mm²
10. **12 AWG**: 3.31 mm²

Aquí están los valores organizados según los tramos especificados previamente:

1. **Tramo 1 (0-250m)**: 2 AWG ≈ 33.6 mm²
2. **Tramo 2 (250-500m)**: 3 AWG ≈ 26.7 mm²
3. **Tramo 3 (500-750m)**: 4 AWG ≈ 21.2 mm²
4. **Tramo 4 (750-1000m)**: 5 AWG ≈ 16.8 mm²
5. **Tramo 5 (1000-1250m)**: 6 AWG ≈ 13.3 mm²
6. **Tramo 6 (1250-1500m)**: 7 AWG ≈ 10.5 mm²
7. **Tramo 7 (1500-1750m)**: 8 AWG ≈ 8.37 mm²
8. **Tramo 8 (1750-2000m)**: 9 AWG ≈ 6.63 mm²
9. **Tramo 9 (2000-2250m)**: 10 AWG ≈ 5.26 mm²
10. **Tramo 10 (2250-2500m)**: 12 AWG ≈ 3.31 mm²

Si necesitas más información o algún ajuste en los cálculos, házmelo saber. ¡Estoy aquí para ayudar!

---

**👤 Usuario** 16:59

pero no el area perdón, me referia al diametro

---

**🤖 ChatGPT** 16:59

Entendido, aquí están los equivalentes en diámetro (en milímetros) para cada uno de los calibres AWG especificados:

1. **2 AWG**: Diámetro ≈ 6.54 mm
2. **3 AWG**: Diámetro ≈ 5.83 mm
3. **4 AWG**: Diámetro ≈ 5.19 mm
4. **5 AWG**: Diámetro ≈ 4.62 mm
5. **6 AWG**: Diámetro ≈ 4.11 mm
6. **7 AWG**: Diámetro ≈ 3.67 mm
7. **8 AWG**: Diámetro ≈ 3.26 mm
8. **9 AWG**: Diámetro ≈ 2.91 mm
9. **10 AWG**: Diámetro ≈ 2.59 mm
10. **12 AWG**: Diámetro ≈ 2.05 mm

Estos valores te proporcionarán los diámetros aproximados para cada calibre de cable en tu instalación:

1. **Tramo 1 (0-250m)**: 2 AWG ≈ 6.54 mm
2. **Tramo 2 (250-500m)**: 3 AWG ≈ 5.83 mm
3. **Tramo 3 (500-750m)**: 4 AWG ≈ 5.19 mm
4. **Tramo 4 (750-1000m)**: 5 AWG ≈ 4.62 mm
5. **Tramo 5 (1000-1250m)**: 6 AWG ≈ 4.11 mm
6. **Tramo 6 (1250-1500m)**: 7 AWG ≈ 3.67 mm
7. **Tramo 7 (1500-1750m)**: 8 AWG ≈ 3.26 mm
8. **Tramo 8 (1750-2000m)**: 9 AWG ≈ 2.91 mm
9. **Tramo 9 (2000-2250m)**: 10 AWG ≈ 2.59 mm
10. **Tramo 10 (2250-2500m)**: 12 AWG ≈ 2.05 mm

Si tienes alguna otra pregunta o necesitas más información, no dudes en decírmelo. ¡Estoy aquí para ayudarte!

---
