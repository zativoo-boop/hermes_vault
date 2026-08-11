---
title: "Frecuencias tarjetas proximidad"
date: 2024-11-26T19:40:21.963976
model: auto
chatgpt_id: 67464e55-b3f4-8013-8272-f0ef5bea0ad3
starred: None
archived: False
tags: [chatgpt]
---

# Frecuencias tarjetas proximidad

**👤 Usuario** 19:40

Recuerdas que una vez te consulté por las frecuencias de tarjetas de proximidad? 

---

**🤖 ChatGPT** 19:40

Sí, recuerdo que mencionaste que tienes tres tarjetas: Dahua, ZK y una genérica. Las Dahua y ZK son reconocidas por el sensor NFC de tu celular como **MIFARE Classic**, mientras que la tarjeta genérica no. Sin embargo, al usar un lector de proximidad ZK, la tarjeta genérica es reconocida, pero las Dahua y ZK no. ¿Necesitas más detalles sobre frecuencias o algo relacionado con esas tarjetas?

---

**👤 Usuario** 19:42

Instalé un sistema biometrico específicamente lectores zk MA500 para los accesos exteriores de un edificio, no obstante los deptos tienen sistema dorma kaba y la administración quiere que los residentes utilicen la misma tarjeta del depto en exterior pero el Lector zk no la reconoce 

---

**🤖 ChatGPT** 19:42

Es posible que las tarjetas de los sistemas Dorma Kaba utilicen una tecnología o frecuencia diferente a las que el lector **ZK MA500** puede manejar de forma nativa. Los sistemas Dorma Kaba suelen trabajar con estándares como **LEGIC** o **MIFARE DESFire**, mientras que el ZK MA500 típicamente soporta tarjetas **MIFARE Classic** o **125 kHz (Proximidad)**.

### Pasos para solucionar el problema:
1. **Identificar la tecnología de las tarjetas Dorma Kaba**: 
   - Usa un lector de tarjetas NFC (como un celular compatible) o una herramienta de diagnóstico de proximidad para determinar si las tarjetas trabajan en **13.56 MHz** (MIFARE, LEGIC) o **125 kHz** (Proximidad estándar).
   - Si la tarjeta es **MIFARE DESFire** o **LEGIC**, el ZK MA500 no será compatible sin un lector adicional.

2. **Verificar compatibilidad del ZK MA500**: 
   - El MA500 soporta tecnologías limitadas de tarjetas. Consulta si es posible actualizar el firmware o adquirir un módulo adicional para manejar otros estándares (como **DESFire** o **LEGIC**).

3. **Implementar un lector compatible**:
   - Si el ZK MA500 no puede ser adaptado, considera instalar un lector adicional compatible con las tarjetas Dorma Kaba que pueda integrarse con el sistema de control de acceso existente.

4. **Usar tarjetas duales**:
   - Existen tarjetas que soportan múltiples tecnologías (por ejemplo, **MIFARE Classic** + **LEGIC**) y pueden ser utilizadas tanto en los sistemas Dorma Kaba como en el ZK MA500. Este enfoque requiere reemplazar las tarjetas actuales.

5. **Revisar una integración con Dorma Kaba**:
   - Algunos sistemas Dorma Kaba permiten exportar las credenciales de sus tarjetas a plataformas de control de acceso externas, lo que podría evitar el cambio de hardware en los accesos exteriores.

¿Quieres profundizar en alguna de estas soluciones o consultar sobre un hardware específico?

---

**👤 Usuario** 19:44

El lector ma 500 tiene una entrada 485 para un lector esclavo, podria buscar un lector legic y que este reconosca las tarjetas dorma kaba en zk cb access

---

**🤖 ChatGPT** 19:44

Sí, aprovechar la entrada RS-485 del ZK MA500 para conectar un lector esclavo compatible con **LEGIC** es una solución viable y eficiente. Esto permitiría que el sistema ZK reconozca las tarjetas Dorma Kaba sin reemplazar todo el hardware.

### Pasos para implementar la solución:

1. **Identifica un lector LEGIC compatible con RS-485**: 
   - Busca un lector LEGIC que pueda conectarse como esclavo y transmitir los datos de las tarjetas al ZK MA500. Ejemplos de marcas conocidas incluyen HID, Idesco o lectores Dorma Kaba con salida RS-485.

2. **Configura el lector esclavo**:
   - Asegúrate de que el lector LEGIC pueda trabajar como un dispositivo esclavo y transmitir el ID de las tarjetas en un formato compatible con el sistema **ZKAccess**.
   - Configura la comunicación RS-485 para que coincida con los parámetros de la entrada del MA500.

3. **Integración en el sistema ZKAccess**:
   - Accede al software de administración ZKAccess para configurar el lector esclavo como una entrada adicional. Esto puede requerir mapear el número de tarjeta capturado por el lector LEGIC con los permisos de acceso ya configurados en el sistema.

4. **Pruebas de funcionamiento**:
   - Prueba el sistema con varias tarjetas Dorma Kaba para confirmar que el lector LEGIC puede leerlas correctamente y que el MA500 procesa la información según las reglas de acceso configuradas.

5. **Documentación y soporte**:
   - Asegúrate de documentar la configuración para futuras referencias y coordina con el soporte técnico de ZK y del fabricante del lector LEGIC si encuentras problemas de compatibilidad.

### Alternativas:
Si no encuentras un lector LEGIC con salida RS-485, puedes buscar uno con salida Wiegand y utilizar un convertidor Wiegand a RS-485 para integrarlo con el ZK MA500.

¿Te gustaría que busque opciones de lectores LEGIC compatibles o que profundice en alguna parte de la configuración?

---
