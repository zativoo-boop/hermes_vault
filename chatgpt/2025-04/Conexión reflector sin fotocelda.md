---
title: "Conexión reflector sin fotocelda"
date: 2025-04-12T18:59:29.921392
model: auto
chatgpt_id: 67faf051-7384-8013-a955-c60aeeb95b00
starred: None
archived: False
tags: [chatgpt]
---

# Conexión reflector sin fotocelda

**👤 Usuario** 18:59

tengo un reflector con fotocelda, la fotocelda murio y ya no funciona bien, lo desmonté y retiré la fotocelda, quiero dejarlo directo, salen 3 cables, blanco, café y azul, cuales debo unir o cortar para dejarlo directo

---

**🤖 ChatGPT** 18:59

Perfecto, estás tratando de dejar un reflector directo (sin fotocelda), y tienes tres cables: blanco, café y azul.

Lo más importante es identificar correctamente cuál es **fase (L), neutro (N)** y, si aplica, **retorno de la fotocelda**. Normalmente los colores de los cables varían según el fabricante, pero hay algunas convenciones comunes que pueden ayudarte:

### En muchos reflectores con fotocelda:
- **Café** = **Fase** (L)
- **Azul** = **Neutro** (N)
- **Blanco** = **Retorno** de la fotocelda (va al driver o a la lámpara)

Cuando la fotocelda funciona, lo que hace es **abrir o cerrar** el paso de corriente por el cable blanco según detecte luz o no.

---

### ¿Cómo dejarlo directo?
Lo que quieres hacer es **eliminar la fotocelda y alimentar el reflector directamente**. Para eso:

1. **Une el café (fase) con el blanco (retorno)**.
2. El azul (neutro) lo dejas como está, va directo al neutro de tu red.

---

### Conexión final:
- **Café + Blanco** = Fase directa al reflector.
- **Azul** = Neutro.

---

### Recomendaciones:
- Antes de hacer la conexión definitiva, **verifica con un tester** o multímetro la continuidad si tienes dudas sobre la función de los cables.
- Asegúrate de **aislar bien** la conexión, usa cinta aislante o mejor aún, conectores WAGO o terminales seguros.
- Haz la prueba con el reflector desconectado de la corriente y luego enciende para probar.

¿Quieres que te ayude a identificar con fotos o un esquema rápido?

---

**👤 Usuario** 19:00

lo cables que van a la red, sales por otro sector, lo colores que te comenté eran solo de la fotocelda

---

**🤖 ChatGPT** 19:00

¡Perfecto! Entonces aclarando:  
- Ya desmontaste la **fotocelda**, y los cables **blanco, café y azul** eran **los que iban desde la fotocelda hacia el reflector**.  
- El reflector tiene **otros cables** que van hacia la red eléctrica, por otro sector.

Entonces, lo que hay que hacer ahora es **puentear o conectar correctamente los cables que iban desde la fotocelda hacia el reflector**, para que reciba energía directa, como si la fotocelda estuviera siempre encendida.

---

### Usualmente, en este tipo de fotoceldas:
- **Café** = Entrada de fase desde la red (L)
- **Azul** = Neutro (N) desde la red
- **Blanco** = Salida controlada por la fotocelda (retorno) hacia el reflector

Por tanto, si quitaste la fotocelda, **debes conectar el cable de fase directo al cable blanco** para que el reflector reciba corriente.

---

### Qué hacer:
1. **Une el cable café con el blanco** → Así llevas la fase directa al reflector.
2. El **cable azul** (neutro) lo dejas conectado como estaba.

Con eso, el reflector debería encender apenas reciba energía.

---

### Resumen:
| Cable | Función original (fotocelda) | Qué hacer |
|-------|-------------------------------|-----------|
| Café  | Entrada de fase               | Conectar al blanco |
| Azul  | Neutro                        | Mantener igual |
| Blanco| Salida hacia reflector        | Conectar al café |

---

¿Te gustaría que te dibuje un esquemita rápido para más claridad?

---

**👤 Usuario** 19:03

en la fotocxelda n=azul  l=cafe y A=blanco

---

**🤖 ChatGPT** 19:03

¡Excelente! Esa info es clarísima. Entonces en tu fotocelda tenías:

- **N (Azul)** = Neutro de red  
- **L (Café)** = Fase de red (entrada)  
- **A (Blanco)** = "Load" o **Salida hacia el reflector** (fase controlada por la fotocelda)

---

### Entonces, para dejar el reflector directo:

1. **Une L (Café) con A (Blanco)** → Así el reflector recibe fase directa.  
2. **N (Azul)** lo dejas tal como está, conectado al neutro.

---

### Resultado:
| Cable | Conexión final |
|-------|----------------|
| Café (L) | Fase de red |
| Azul (N) | Neutro de red |
| Blanco (A) | Unido con Café (fase directa al reflector) |

---

Con esto, el reflector quedará **encendido siempre que tenga corriente**, como si la fotocelda estuviera permanentemente activada.

¿Vas a ponerle un interruptor para controlarlo o lo dejarás siempre encendido?

---

**👤 Usuario** 19:04

el azul ya no se conecta a nada, ya que eliminé la fotocelda

---

**🤖 ChatGPT** 19:04

¡Perfecto! Entonces ahora sí, ya con todo claro:

Como **el azul (N)** era el **neutro que iba a la fotocelda**, y tú **eliminaste la fotocelda**, ese cable **ya no se usa**.

---

### Conexión final para dejar el reflector directo:
- **Une Café (L) con Blanco (A)** → Así llevas la fase directa al reflector.
- **Deja el Azul (N) desconectado**, con su punta bien aislada para seguridad.

---

### Importante:
- Asegúrate de que el **reflector sí reciba neutro por otro cable**, directamente desde la red (como mencionaste, eso va por otro lado).
- El reflector necesita **fase + neutro** para encender, y aquí lo estarás alimentando **con fase directa** a través del blanco, y el neutro por su ruta normal.

---

Con eso, el reflector debería encenderse sin problemas cada vez que tenga energía. ¿Lo probaste ya? ¿Funcionó como esperabas?

---
