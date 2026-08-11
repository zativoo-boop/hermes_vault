---
title: "Determinar radio curva cubo"
date: 2025-01-10T21:40:19.431247
model: auto
chatgpt_id: 6781bdf3-2c84-8013-8817-d3b1722e5d7d
starred: None
archived: False
tags: [chatgpt]
---

# Determinar radio curva cubo

**👤 Usuario** 21:40

estoy tratando de dibujar en cad un cubo, pero en sus vertices tiene una curva, exisrte alguna manera de determinar el radio de esa curva?

---

**🤖 ChatGPT** 21:40

Sí, para determinar el radio de las curvas (esquinas redondeadas o filetes) en los vértices de un cubo en AutoCAD, puedes seguir estos pasos:

### Método para definir el radio en un cubo con filetes:
1. **Dibujar el cubo**:
   - Crea un cubo usando líneas o la herramienta de polilínea para las caras 2D.
   - Si estás trabajando en 3D, usa el comando `BOX` para crear el cubo.

2. **Agregar filetes a los bordes (2D)**:
   - Usa el comando `FILLET` para redondear las esquinas.
   - Cuando inicies el comando, AutoCAD te pedirá que especifiques el **radio**. Ingresa el valor deseado (ej., 5 unidades).

3. **Agregar filetes a los bordes (3D)**:
   - Si estás trabajando en 3D, utiliza el comando `FILLETEDGE`:
     - Selecciona los bordes del cubo que quieres redondear.
     - Especifica el radio deseado.

4. **Calcular un radio específico**:
   - Si el radio depende de la proporción o diseño, asegúrate de medir el tamaño del cubo y determinar cuánto deseas redondear en relación con sus dimensiones. Por ejemplo:
     - Un cubo de 100x100x100 mm con esquinas redondeadas al 10% tendría radios de 10 mm.

5. **Modificar o ajustar el radio**:
   - Si el radio no es el correcto, selecciona los filetes y edítalos con el comando `PROPERTIES`, o elimina los bordes redondeados y aplica un nuevo `FILLET` o `FILLETEDGE`.

### ¿No tienes un radio específico y necesitas calcularlo?
- Si ya tienes un diseño con curvas y necesitas medir su radio, usa el comando `DIMRADIUS` o `DIM` para dimensionar el radio de un arco en las esquinas.

Con estos pasos puedes determinar y aplicar un radio a las curvas en los vértices de un cubo. Si necesitas ayuda con un ejemplo específico, ¡puedo orientarte más!

---

**👤 Usuario** 21:41

si mido en horizontal el cubo mide 18x18mm pero en diagonal mide 21mm

---

**🤖 ChatGPT** 21:41

Si tienes un cubo con medidas horizontales de **18x18 mm** y una diagonal de **21 mm**, las esquinas del cubo están redondeadas. El radio de esas curvas se puede determinar a partir de la geometría del cuadrado y sus arcos.

### **Cálculo del radio de las esquinas curvas**
Para un cuadrado con bordes redondeados, la diagonal depende de la longitud del lado y del radio de las curvas en las esquinas. El cálculo del radio se basa en la relación entre el lado y la diagonal.

1. **Fórmula general de la diagonal de un cuadrado sin redondeo**:
   \[
   d = \sqrt{2} \cdot L
   \]
   Donde \(L = 18\), entonces:
   \[
   d_{sin\ curva} = \sqrt{2} \cdot 18 \approx 25.46 \, \text{mm}
   \]

   Sin embargo, en tu caso, la diagonal es de **21 mm**, lo que implica que las esquinas están redondeadas.

2. **Geometría del radio**:
   El radio afecta la diagonal al recortar las esquinas. Para determinar el radio, usamos la relación entre la diagonal teórica (\(d_{sin\ curva}\)) y la diagonal medida (\(d_{real}\)).

3. **Fórmula aproximada para el radio**:
   Si el lado del cuadrado es \(L\) y la diagonal medida es \(d_{real}\), el radio \(R\) se calcula como:
   \[
   R = \frac{\left(d_{sin\ curva} - d_{real}\right)}{2}
   \]

4. **Cálculo con tus valores**:
   \[
   d_{sin\ curva} = 25.46 \, \text{mm}, \, d_{real} = 21 \, \text{mm}
   \]
   \[
   R = \frac{25.46 - 21}{2} = \frac{4.46}{2} = 2.23 \, \text{mm}
   \]

### **Resultado**:
El radio de las curvas en los vértices del cubo es aproximadamente **2.23 mm**.

Puedes usar este valor para redondear las esquinas en AutoCAD utilizando el comando `FILLET` con un radio de 2.23 mm para replicar la forma del cubo.

---
