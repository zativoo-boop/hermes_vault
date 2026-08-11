---
title: "Resumen: Formato Condicional Suma"
date: 2024-04-11T22:13:55.994553
model: text-davinci-002-render-sha
chatgpt_id: fc877c35-bb6e-4e7d-9a61-edf244362e92
starred: None
archived: False
tags: [chatgpt]
---

# Resumen: Formato Condicional Suma

**👤 Usuario** 22:13

tengo una planilla de resumen de ventas, en las ultimas 2 celdas de la linea se indica si hay o no factura, quiero que toda la linea se ponga roja cuandos estas celdas enten vacias, como la hago amigo chat?

---

**🤖 ChatGPT** 22:14

¡Claro! Puedes hacerlo utilizando formato condicional en tu planilla. Aquí te explico cómo hacerlo en Microsoft Excel:

1. Selecciona la fila o filas que deseas aplicar el formato condicional.
2. Ve a la pestaña "Inicio" en la cinta de opciones.
3. Haz clic en "Formato Condicional" en el grupo de "Estilos".
4. Selecciona "Nueva Regla".
5. En el cuadro de diálogo que aparece, elige "Usar una fórmula para determinar qué celdas deben ser formateadas".
6. En el campo "Formato los valores donde esta fórmula es verdadera", ingresa la siguiente fórmula (suponiendo que estás aplicando la regla a la fila 1, y las columnas de las celdas de factura son A y B):

```
=O($A1="", $B1="")
```

7. Haz clic en el botón "Formato" y selecciona el formato que desees para la fila (en este caso, el color rojo).
8. Finalmente, haz clic en "Aceptar" para aplicar la regla.

Ahora, si alguna de las dos últimas celdas de la fila está vacía, toda la fila se volverá roja.

---

**👤 Usuario** 22:17

en mi caso seria la fila cuatro desde A4 hasta H4 y las celdas vacias son E4 y F4

---

**🤖 ChatGPT** 22:17

Entendido. Puedes aplicar el formato condicional de la siguiente manera:

1. Selecciona la fila 4, desde la celda A4 hasta la celda H4.
2. Sigue los pasos del 2 al 6 descritos anteriormente.
3. Para la fórmula, utiliza:

```
=O($E4="", $F4="")
```

4. Continúa con los pasos 7 y 8 para seleccionar el formato rojo que deseas aplicar.

Con estos pasos, si las celdas E4 y F4 están vacías, toda la fila 4 se volverá roja.

---

**👤 Usuario** 22:18

me da error, me dice que 1+1 es 2

---

**🤖 ChatGPT** 22:18

Mis disculpas por la confusión. Parece que hubo un error en la interpretación de la fórmula. Vamos a corregir eso.

En lugar de utilizar la función `O()` (que en inglés es `OR()`), usaremos la función `Y()` (que en inglés es `AND()`). Aquí está la fórmula corregida:

```
=Y($E4="", $F4="")
```

Esta fórmula verificará si ambas celdas E4 y F4 están vacías. Por favor, inténtalo de nuevo siguiendo los pasos anteriores y utilizando esta fórmula.

---

**👤 Usuario** 22:19

no entiendo ingles, pero logro decifrar que el error es por el simbolo =

---

**🤖 ChatGPT** 22:19

Mis disculpas por la confusión. Parece que la fórmula necesita un ajuste. En español, en lugar de `OR()` y `AND()`, usamos `O()` y `Y()` respectivamente. Sin embargo, parece que el problema es con el signo de igualdad.

Intentemos con la fórmula corregida utilizando el operador de igualdad en español (`=`):

```
=Y($E4=""; $F4="")
```

Este cambio debería solucionar el problema. Por favor, inténtalo siguiendo los pasos anteriores con esta fórmula corregida.

---
