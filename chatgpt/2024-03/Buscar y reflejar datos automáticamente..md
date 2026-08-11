---
title: "Buscar y reflejar datos automáticamente."
date: 2024-03-30T20:38:25.402769
model: text-davinci-002-render-sha
chatgpt_id: e0481cba-79b8-4346-8564-f698d00eca97
starred: None
archived: False
tags: [chatgpt]
---

# Buscar y reflejar datos automáticamente.

**👤 Usuario** 20:38

tengo 2 hojas de excel, en la primera hoja tengo el listado de gastos de depaertamentos, en la hoja 2 tengo el consumo individual de algunos departamentos, como puedo hacer que se reflejen estos resultados en la hoja 1 sin ingresar los datos de a 1? buscar por ejemplo?

---

**🤖 ChatGPT** 20:38

Para reflejar los resultados del consumo individual de los departamentos de la hoja 2 en la hoja 1 sin tener que ingresar los datos uno por uno, puedes utilizar una función de búsqueda como VLOOKUP o INDEX-MATCH en Excel. Aquí te muestro cómo puedes hacerlo con ambas funciones:

### Utilizando VLOOKUP:

Supongamos que en la hoja 1, la columna A contiene los nombres de los departamentos y la columna B contiene los gastos. En la hoja 2, la columna A contiene los nombres de los departamentos y la columna B contiene los consumos individuales.

En la hoja 1, en la celda B2 (o cualquier celda donde quieras que aparezca el consumo individual correspondiente), puedes utilizar la función VLOOKUP de la siguiente manera:

```excel
=VLOOKUP(A2, 'Hoja2'!A:B, 2, FALSE)
```

Esto buscará el nombre del departamento en la celda A2 de la hoja 1 en la columna A de la hoja 2, y devolverá el valor correspondiente de la columna B (consumo individual).

### Utilizando INDEX y MATCH:

Puedes hacer lo mismo utilizando las funciones INDEX y MATCH de la siguiente manera:

```excel
=INDEX('Hoja2'!B:B, MATCH(A2, 'Hoja2'!A:A, 0))
```

Esta fórmula busca el valor en la columna B de la hoja 2 utilizando el resultado de MATCH, que busca la posición del departamento en la columna A de la hoja 2.

Ambas fórmulas buscarán automáticamente el nombre del departamento en la hoja 2 y devolverán el consumo individual correspondiente en la hoja 1. Puedes arrastrar estas fórmulas hacia abajo en la columna B de la hoja 1 para aplicarlas a todos los departamentos.

---

**👤 Usuario** 21:00

me funcionó gracias, pero los departamentos que no tienen consumo el resultado me lo arroja como "#N/A"

---

**🤖 ChatGPT** 21:00

Si deseas evitar que aparezca `#N/A` cuando un departamento no tiene un consumo registrado en la hoja 2, puedes usar una función IFERROR() en combinación con las funciones VLOOKUP() o INDEX() y MATCH() que te mencioné anteriormente. Aquí te muestro cómo hacerlo:

### Utilizando IFERROR con VLOOKUP:

```excel
=IFERROR(VLOOKUP(A2, 'Hoja2'!A:B, 2, FALSE), "")
```

Esta fórmula buscará el nombre del departamento en la celda A2 de la hoja 1 en la columna A de la hoja 2. Si encuentra el departamento, devolverá el consumo individual correspondiente de la columna B. Si no lo encuentra, devolverá una cadena vacía "" en lugar de `#N/A`.

### Utilizando IFERROR con INDEX y MATCH:

```excel
=IFERROR(INDEX('Hoja2'!B:B, MATCH(A2, 'Hoja2'!A:A, 0)), "")
```

Esta fórmula buscará el consumo individual del departamento utilizando INDEX() y MATCH(). Si no encuentra el departamento, devolverá una cadena vacía "" en lugar de `#N/A`.

Simplemente coloca estas fórmulas en la columna donde deseas mostrar los consumos individuales en la hoja 1, y ahora los departamentos sin consumo no mostrarán `#N/A`.

---

**👤 Usuario** 21:08

uno de los deptos tiene 2 consumos, como puedo reflejar esto en la hoja 1 y que los 2 consumos se sumen?

---

**🤖 ChatGPT** 21:08

Si un departamento tiene múltiples consumos y deseas sumarlos para mostrar el total en la hoja 1, puedes usar una combinación de la función SUMIFS() junto con INDEX() y MATCH(), o también puedes usar SUMPRODUCT() con IF() en conjunto con VLOOKUP(). Aquí te muestro ambas opciones:

### Utilizando SUMIFS() con INDEX() y MATCH():

En la hoja 1, en la celda B2 (o donde quieras que aparezca la suma de los consumos), puedes usar la siguiente fórmula:

```excel
=SUMIFS('Hoja2'!B:B, 'Hoja2'!A:A, A2)
```

Esta fórmula suma todos los consumos individuales de la columna B de la hoja 2, donde el nombre del departamento (columna A) coincide con el nombre del departamento en la celda A2 de la hoja 1.

### Utilizando SUMPRODUCT() con IF() y VLOOKUP():

En la hoja 1, en la celda B2 (o donde quieras que aparezca la suma de los consumos), puedes usar la siguiente fórmula:

```excel
=SUMPRODUCT(IF('Hoja2'!A:A=A2, VLOOKUP(A2, 'Hoja2'!A:B, 2, FALSE), 0))
```

Esta fórmula utiliza VLOOKUP() para buscar los consumos individuales de cada departamento en la hoja 2. Si el nombre del departamento coincide con el de la celda A2 en la hoja 1, entonces se toma el consumo individual, de lo contrario, se toma el valor 0. Luego, SUMPRODUCT() suma todos estos valores para obtener el total de los consumos del departamento.

Elige la opción que prefieras y colócala en la hoja 1 para calcular la suma de los consumos individuales de cada departamento, incluso si tienen múltiples consumos registrados en la hoja 2.

---

**👤 Usuario** 21:10

esta es mi formula =IFERROR(VLOOKUP(B4;'Agua Caliente'!$A$9:$F$28;6);" ") 

B4 corresponde al deptos que estoy analizando, es que tiene 2 consumos en la hoja Agua caliente es el deptos 101

---

**🤖 ChatGPT** 21:10

Para sumar los dos consumos del departamento 101 en la hoja 'Agua Caliente' y reflejarlos en la hoja 1, puedes ajustar la fórmula para utilizar SUMIFS() en lugar de VLOOKUP(), ya que necesitas sumar los consumos que coinciden con el departamento 101. Aquí te muestro cómo puedes hacerlo:

```excel
=IFERROR(SUMIFS('Agua Caliente'!$F$9:$F$28, 'Agua Caliente'!$A$9:$A$28, B4), "")
```

Esta fórmula suma los consumos (en la columna F de la hoja 'Agua Caliente') donde los departamentos (en la columna A de la hoja 'Agua Caliente') coinciden con el departamento especificado en la celda B4 de la hoja 1.

Simplemente coloca esta fórmula en la celda donde deseas que aparezca la suma de los consumos del departamento 101 en la hoja 1. Si el departamento 101 tiene múltiples consumos en la hoja 'Agua Caliente', esta fórmula sumará todos esos consumos y mostrará el resultado en la hoja 1.

---
