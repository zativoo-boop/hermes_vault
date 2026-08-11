---
title: "Crear cajas de registro automáticas"
date: 2023-09-04T15:33:10.974603
model: None
chatgpt_id: c775e823-f03e-4c89-81da-638232b0a99f
starred: None
archived: False
tags: [chatgpt]
---

# Crear cajas de registro automáticas

**👤 Usuario** 15:33

chat dibujé la canalización por el perímetro de una obra en autocad con una polilinea, tengo que dibujar cajas de registro cada 50 metros siguiendo este circuito, hay algún comando para hacerlo de manera automático o debo copiar y pegar 1 por 1?

---

**🤖 ChatGPT** 15:33

En AutoCAD, hay varias formas de crear cajas de registro a lo largo de una polilínea de manera automática, en lugar de copiar y pegar una por una. Puedes utilizar el comando "Array" para lograr esto. Aquí tienes una forma de hacerlo:

1. Asegúrate de que tu dibujo con la polilínea que representa la canalización esté abierto en AutoCAD.

2. Primero, dibuja una caja de registro en el lugar donde quieras que comience la serie de cajas.

3. Luego, selecciona la caja de registro que acabas de dibujar.

4. Ahora, usa el comando "Array". Puedes hacerlo de varias formas, pero uno de los métodos más sencillos es escribir "ARRAY" en la línea de comandos y presionar Enter.

5. AutoCAD te pedirá seleccionar el objeto que deseas copiar (en este caso, la caja de registro). Selecciona la caja de registro que dibujaste.

6. Luego, AutoCAD te pedirá especificar el tipo de arreglo que deseas. En tu caso, quieres crear una serie de cajas de registro a lo largo de la polilínea, por lo que selecciona la opción "Rectangular" (en inglés, "Rectangular").

7. A continuación, AutoCAD te pedirá seleccionar la dirección del arreglo. En este caso, selecciona la opción "Path" (en inglés, "Path").

8. AutoCAD te pedirá seleccionar el camino o la polilínea a lo largo de la cual deseas crear las copias de la caja de registro. Selecciona la polilínea que representa la canalización.

9. A continuación, AutoCAD te pedirá especificar la distancia entre las cajas de registro. Ingresa 50 metros o la distancia que desees entre cada caja.

10. AutoCAD generará automáticamente una serie de cajas de registro a lo largo de la polilínea, separadas por la distancia que especificaste.

Este método te permitirá crear las cajas de registro de manera rápida y automática a lo largo de la polilínea, en lugar de tener que copiar y pegar cada una individualmente. Ten en cuenta que los nombres de comandos y las opciones pueden variar según la versión de AutoCAD que estés utilizando, pero la función principal de "Array" debería estar disponible en la mayoría de las versiones.

---

**👤 Usuario** 15:33

vale lo intentaré, si no me funciona me cambio a Bard de google xdd

---

**🤖 ChatGPT** 15:33

¡Buena suerte con el intento! Si tienes alguna pregunta adicional o necesitas más ayuda con AutoCAD, no dudes en preguntar. También puedes considerar utilizar otras herramientas de diseño asistido por computadora (CAD) como Google SketchUp, si eso se adapta mejor a tus necesidades. Estoy aquí para ayudarte en lo que necesites, ya sea con AutoCAD u otras herramientas. ¡Éxito en tu proyecto!

---

**👤 Usuario** 15:40

tengo autocad lt, no veo donde ingresar la distancia de separación

---

**🤖 ChatGPT** 15:40

El comando "Array" en AutoCAD LT puede ser un poco limitado en comparación con la versión completa de AutoCAD, y es posible que no ofrezca la opción de ingresar directamente la distancia de separación entre los elementos. En AutoCAD LT, es más comúnmente utilizado para crear arreglos rectangulares o polares simples.

Si no ves la opción para ingresar la distancia de separación, aquí hay una alternativa que puedes considerar:

1. Dibuja una caja de registro en el lugar donde deseas que comience la serie.

2. Luego, utiliza el comando "Copy" (CO) para hacer una copia de la caja de registro que acabas de dibujar.

3. Coloca la copia a la distancia deseada (en este caso, 50 metros) a lo largo de la polilínea que representa la canalización.

4. Repite el comando "Copy" para hacer más copias a lo largo del recorrido de la canalización, asegurándote de que cada copia esté espaciada a la misma distancia.

Este método puede ser un poco más manual, pero debería funcionar en AutoCAD LT para crear cajas de registro a intervalos regulares a lo largo de la polilínea. Asegúrate de utilizar "Ortho" (F8) o "Polar" (F10) para mantener las distancias y ángulos precisos mientras realizas las copias.

Si encuentras que este enfoque todavía es inconveniente, considera la posibilidad de explorar complementos de terceros o extensiones específicas para AutoCAD LT que podrían proporcionar herramientas adicionales para la creación de patrones o disposiciones repetitivas en tus dibujos.

---

**👤 Usuario** 17:47

tengo una columna en excel con los totales de un presupuesto y una segunda columna con los tipos de articular, debo sumar segun tipo de articulo, cual seria la formula? sumar.si o sumar.si.conjunto

---

**🤖 ChatGPT** 17:47

Para sumar valores en Excel según un criterio específico, puedes utilizar la función `SUMAR.SI` o `SUMAR.SI.CONJUNTO`, dependiendo de tu versión de Excel y de la complejidad de tu situación. Aquí te explico ambas opciones:

### 1. `SUMAR.SI` (para un único criterio):

Si deseas sumar valores en función de un único criterio (por ejemplo, un tipo de artículo), puedes usar `SUMAR.SI`. Supongamos que tus totales de presupuesto están en la columna A y los tipos de artículo en la columna B. Si quieres sumar los valores en A que corresponden a un tipo de artículo específico, puedes usar la siguiente fórmula:

```excel
=SUMAR.SI(B:B, "Tipo de Artículo", A:A)
```

Esta fórmula sumará todos los valores en la columna A donde la columna B coincida con "Tipo de Artículo". Solo necesitas reemplazar "Tipo de Artículo" con el tipo de artículo específico que deseas sumar.

### 2. `SUMAR.SI.CONJUNTO` (para múltiples criterios):

Si necesitas sumar valores basados en múltiples criterios (por ejemplo, sumar solo los valores para un tipo de artículo específico y un año específico), puedes utilizar `SUMAR.SI.CONJUNTO`. Supongamos que además de los tipos de artículo en la columna B, tienes años en la columna C. Puedes usar la siguiente fórmula:

```excel
=SUMAR.SI.CONJUNTO(B:B, "Tipo de Artículo", C:C, "Año", A:A)
```

Esta fórmula suma los valores en la columna A donde la columna B coincide con "Tipo de Artículo" y la columna C coincide con "Año". Nuevamente, puedes personalizar los criterios según tus necesidades.

Elige la fórmula que mejor se adapte a tus requerimientos, ya sea `SUMAR.SI` para un solo criterio o `SUMAR.SI.CONJUNTO` para múltiples criterios.

---
