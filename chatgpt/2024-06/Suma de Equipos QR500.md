---
title: "Suma de Equipos QR500"
date: 2024-06-12T13:43:17.488958
model: auto
chatgpt_id: d74fb1b2-340d-484c-8718-746d7acc2e04
starred: None
archived: False
tags: [chatgpt]
---

# Suma de Equipos QR500

**👤 Usuario** 13:43

San Joaquin	
Equipo	cantidad
TS2000Pro	4
SBT1000S	1
FR1500-WP	9
QR500	9
ZK-SLK20R	1
ZKBS-AC-P10	1
	
Grajales 2550	
Equipo	cantidad
TS2000Pro	4
SBT1000S	1
FR1500-WP	9
QR500	9
ZK-SLK20R	1
ZKBS-AC-P10	1
 tengo un excel con esta tabla, que formula puedo utilizar para que me sume los item que son iguales? or ejemplo me que sume todos los QR500



---

**🤖 ChatGPT** 13:43

Para sumar todos los ítems que son iguales en tu tabla de Excel, puedes utilizar la función `SUMIF`. Dado que tu tabla está estructurada con nombres de equipos en una columna y cantidades en otra, puedes sumar las cantidades correspondientes a un equipo específico (por ejemplo, QR500) utilizando esta función.

Aquí te explico cómo hacerlo paso a paso:

1. **Identifica el rango de datos**:
   - Asumamos que tu tabla está en el rango `A2:C7` para "San Joaquin" y `A10:C15` para "Grajales 2550".

2. **Aplica la fórmula `SUMIF`**:
   - Para sumar todas las cantidades del equipo "QR500" en ambas tablas, puedes utilizar la siguiente fórmula:

```excel
=SUMIF(A2:C15, "QR500", C2:C15)
```

Sin embargo, debido a la estructura y el espacio entre las tablas, es mejor utilizar dos fórmulas separadas y luego sumarlas. Puedes poner estas fórmulas en celdas separadas y luego sumar sus resultados:

```excel
=SUMIF(A2:A7, "QR500", B2:B7) + SUMIF(A10:A15, "QR500", B10:B15)
```

Si necesitas la fórmula solo para una tabla específica, podrías hacer algo así:

- Para la tabla "San Joaquin":

```excel
=SUMIF(A2:A7, "QR500", B2:B7)
```

- Para la tabla "Grajales 2550":

```excel
=SUMIF(A10:A15, "QR500", B10:B15)
```

De esta forma, obtendrás la suma de todos los ítems "QR500" en cada una de las tablas. Puedes ajustar los rangos `A2:A7`, `B2:B7`, `A10:A15` y `B10:B15` según sea necesario para que coincidan con la ubicación exacta de tus datos en el archivo de Excel.

---
