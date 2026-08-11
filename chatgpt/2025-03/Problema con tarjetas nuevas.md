---
title: "Problema con tarjetas nuevas"
date: 2025-03-05T17:16:40.517091
model: auto
chatgpt_id: 67c8b128-1c94-8013-b33f-78742a700df6
starred: None
archived: False
tags: [chatgpt]
---

# Problema con tarjetas nuevas

**👤 Usuario** 17:16

tengo el siguente dilema, en un sistema ZK que esta funcionando hace un par de años hoy se nos presentó un problema al momento de enrrolar usuarios, el usuario sep uede crear con normalidad, se ingresa con su numero de tarjeta correspondiente pero al pasar la tarjeta por el lector este no desbloquea la puerta, no obstante en el software aparece la tarjeta nueva indicando un acceso correcto, lo que me hace pensar que el problema es de hardware, no obstante cuando paso una tarjeta creada meses atras, esta si logra abrir, ya sincronicé de manera manual y el mismo resultado

---

**🤖 ChatGPT** 17:16

Parece que el sistema reconoce las tarjetas nuevas, pero el lector no las está autorizando para abrir la puerta. Dado que las tarjetas antiguas sí funcionan, el problema podría estar en uno de estos puntos:

1. **Formato de las tarjetas nuevas:**  
   - ¿Las tarjetas nuevas son del mismo tipo y formato que las antiguas?  
   - Si son MIFARE Classic, verifica que sean del mismo sector y clave de acceso.  

2. **Configuración del panel ZK:**  
   - ¿El panel tiene restricciones de acceso por fecha u horario?  
   - ¿Los usuarios nuevos están en el mismo grupo de acceso que los anteriores?  

3. **Comunicación entre el software y el panel:**  
   - Aunque el software registre el acceso, el panel puede no estar enviando la orden de desbloqueo.  
   - Intenta reiniciar el panel de control.  

4. **Hardware del lector:**  
   - Si el lector está fallando, podría reconocer las tarjetas pero no enviar la señal de apertura.  
   - Prueba con otro lector o con el mismo lector en otra puerta.  

Si después de esto sigue sin funcionar, prueba con una tarjeta vieja asignada a un nuevo usuario. Si esa abre la puerta, el problema está en las tarjetas nuevas.

---
