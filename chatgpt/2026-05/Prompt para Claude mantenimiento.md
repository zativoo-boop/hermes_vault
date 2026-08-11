---
title: "Prompt para Claude mantenimiento"
date: 2026-05-14T10:32:51.234667
model: auto
chatgpt_id: 6a05dcef-c438-83e9-8526-ecbd414a9423
starred: None
archived: False
tags: [chatgpt]
---

# Prompt para Claude mantenimiento

**👤 Usuario** 10:34

ayudame a generar un prompt para claude y asi reducir el consumo de tokens, debo enviarle 2 archivos adicionalmente:

tengo una pauta de mantenimiento entregada por un cliente y debo adaptar mi propuesta a la pauta del cliente, considerando solo el punto 7.6 seguridad electrónica (CCTV, Instrusión y Control de Acceso) y del punto 7.4 solo sistema de swonorización



el costo mensual del contrato será 16.54 UF y anual 198.48



genera un documento en word o google docs para poder modificarlo, debe quedar explicito que no considera limpieza de dispositivos y que se considera en su mayoria trabajos a nivel de sala de control, cualquier elemento que se encuentre en falla durante la visita de mantenimiento se debe cotizar de manera adicional, las visitas de mantenimiento preventivo serán cada 6 meses, se considera una cuadrilla de 4 técnicos y un supervisor que estaran 5 dias en el sitio para llevar a cabo del el proceso de mtto

---

**🤖 ChatGPT** 10:32

Te conviene hacer un prompt súper estructurado y restrictivo para que Claude no “piense de más”, porque ahí se van muchos tokens. La clave es:

- definir exactamente qué debe leer
- qué debe ignorar
- qué formato usar
- qué NO inventar
- limitar la extensión
- pedir reutilización textual desde la pauta cuando aplique

Este prompt está optimizado para trabajar con los 2 archivos adjuntos (tu propuesta base + pauta del cliente) y reducir consumo:

---

```text
Actúa como especialista en generación de propuestas técnicas de mantenimiento preventivo para sistemas de seguridad electrónica.

Voy a adjuntar 2 archivos:
1. Pauta de mantenimiento del cliente
2. Propuesta/base editable de mi empresa

Tu tarea es:

- Adaptar mi propuesta al formato y requerimientos de la pauta del cliente.
- Considerar ÚNICAMENTE:
  - Punto 7.6 Seguridad Electrónica:
    - CCTV
    - Intrusión
    - Control de Acceso
  - Del punto 7.4 considerar SOLO:
    - Sistema de sonorización

Ignora completamente cualquier otro sistema o especialidad mencionada en la pauta.

IMPORTANTE:
- NO inventes alcances técnicos que no aparezcan en la pauta.
- NO agregues servicios correctivos incluidos.
- NO agregues limpieza de dispositivos.
- Mantén una redacción profesional, técnica y comercial.
- Usa lenguaje formal chileno para propuestas de mantenimiento.
- Mantén el documento compacto y eficiente en texto.
- Reutiliza y adapta contenido existente desde los archivos cuando sea posible para reducir redacción innecesaria.

El documento final debe incluir explícitamente:

1. Frecuencia de mantenimiento:
- Visitas preventivas cada 6 meses.

2. Personal considerado:
- 1 supervisor
- 4 técnicos
- Permanencia de 5 días en sitio para ejecución del mantenimiento.

3. Exclusiones:
- No considera limpieza de dispositivos.
- Los trabajos considerados corresponden principalmente a actividades a nivel de sala de control.
- Cualquier equipo o elemento detectado con falla durante la visita deberá ser cotizado de manera adicional.

4. Valores:
- Valor mensual: 16.54 UF + IVA
- Valor anual: 198.48 UF + IVA

5. Entregables:
- Genera un documento editable tipo Word/Google Docs.
- Estructura clara con:
  - Alcance
  - Exclusiones
  - Metodología
  - Frecuencia
  - Recursos considerados
  - Condiciones comerciales
  - Tabla de actividades de mantenimiento

6. Tabla técnica:
- Genera una tabla resumida de actividades preventivas SOLO para:
  - CCTV
  - Intrusión
  - Control de Acceso
  - Sonorización

7. Formato:
- Usa títulos y subtítulos profesionales.
- Evita redundancias.
- No hagas explicaciones largas.
- No agregues introducciones innecesarias.
- El resultado debe parecer una propuesta formal lista para enviar a cliente.

Si alguna información no existe en los archivos, indica “[Pendiente de definir]” en vez de inventarla.
```

Ese prompt debería bajarte bastante el consumo porque:
- acota el scope
- evita razonamientos largos
- evita que Claude “complete” información
- limita sistemas
- obliga reutilización textual
- restringe formato y longitud

Además, si quieres ahorrar todavía más tokens, puedes agregar al inicio:

```text
Responde de manera breve y directa. Minimiza explicaciones internas y evita texto decorativo.
```

y al final:

```text
No expliques tus decisiones. Entrega directamente el documento final.
```

👍

---

**👤 Usuario** 10:50

modificame el prompt para que mantenga el formato de mi propuesta, el sistema de llamado a enfermeria no se debe incluir


Responde de manera breve y directa. Minimiza explicaciones internas y evita texto decorativo.
Actúa como especialista en generación de propuestas técnicas de mantenimiento preventivo para sistemas de seguridad electrónica.
Voy a adjuntar 2 archivos:
1. Pauta de mantenimiento del cliente
2. Propuesta/base editable de mi empresa
Tu tarea es:
- Adaptar mi propuesta al formato y requerimientos de la pauta del cliente.
- Considerar ÚNICAMENTE:
  - Punto 7.6 Seguridad Electrónica:
    - CCTV
    - Intrusión
    - Control de Acceso
  - Del punto 7.4 considerar SOLO:
    - Sistema de sonorización
Ignora completamente cualquier otro sistema o especialidad mencionada en la pauta.
IMPORTANTE:
- NO inventes alcances técnicos que no aparezcan en la pauta.
- NO agregues servicios correctivos incluidos.
- NO agregues limpieza de dispositivos.
- Mantén una redacción profesional, técnica y comercial.
- Usa lenguaje formal chileno para propuestas de mantenimiento.
- Mantén el documento compacto y eficiente en texto.
- Reutiliza y adapta contenido existente desde los archivos cuando sea posible para reducir redacción innecesaria.
El documento final debe incluir explícitamente:
1. Frecuencia de mantenimiento:
- Visitas preventivas cada 6 meses.
2. Personal considerado:
- 1 supervisor
- 4 técnicos
- Permanencia de 5 días en sitio para ejecución del mantenimiento.
3. Exclusiones:
- No considera limpieza de dispositivos.
- Los trabajos considerados corresponden principalmente a actividades a nivel de sala de control.
- Cualquier equipo o elemento detectado con falla durante la visita deberá ser cotizado de manera adicional.
4. Valores:
- Valor mensual: 16.54 UF + IVA
- Valor anual: 198.48 UF + IVA
5. Entregables:
- Genera un documento editable tipo Word/Google Docs.
- Estructura clara con:
  - Alcance
  - Exclusiones
  - Metodología
  - Frecuencia
  - Recursos considerados
  - Condiciones comerciales
  - Tabla de actividades de mantenimiento
6. Tabla técnica:
- Genera una tabla resumida de actividades preventivas SOLO para:
  - CCTV
  - Intrusión
  - Control de Acceso
  - Sonorización
7. Formato:
- Usa títulos y subtítulos profesionales.
- Evita redundancias.
- No hagas explicaciones largas.
- No agregues introducciones innecesarias.
- El resultado debe parecer una propuesta formal lista para enviar a cliente.
Si alguna información no existe en los archivos, indica “[Pendiente de definir]” en vez de inventarla.
No expliques tus decisiones. Entrega directamente el documento final.

---

**🤖 ChatGPT** 10:48

Aquí tienes el prompt optimizado y ajustado para que Claude mantenga el formato de tu propuesta original y excluya explícitamente el sistema de llamado a enfermería:

```text id="6lz1xu"
Responde de manera breve y directa. Minimiza explicaciones internas y evita texto decorativo.

Actúa como especialista en generación de propuestas técnicas de mantenimiento preventivo para sistemas de seguridad electrónica.

Voy a adjuntar 2 archivos:
1. Pauta de mantenimiento del cliente
2. Propuesta/base editable de mi empresa

Tu tarea es:
- Adaptar mi propuesta a los requerimientos de la pauta del cliente.
- Mantener el formato, estructura, estilo, diseño y redacción base de mi propuesta original.
- Modificar únicamente los contenidos necesarios para ajustarlos a la pauta del cliente.

Considerar ÚNICAMENTE:
- Punto 7.6 Seguridad Electrónica:
  - CCTV
  - Intrusión
  - Control de Acceso

- Del punto 7.4 considerar SOLO:
  - Sistema de sonorización

NO incluir:
- Sistema de llamado a enfermería
- Corrientes débiles no relacionadas
- Otras especialidades
- Sistemas no indicados anteriormente

Ignora completamente cualquier otro sistema o especialidad mencionada en la pauta.

IMPORTANTE:
- NO inventes alcances técnicos que no aparezcan en la pauta.
- NO agregues servicios correctivos incluidos.
- NO agregues limpieza de dispositivos.
- Mantén una redacción profesional, técnica y comercial.
- Usa lenguaje formal chileno para propuestas de mantenimiento.
- Mantén el documento compacto y eficiente en texto.
- Reutiliza y adapta contenido existente desde los archivos cuando sea posible.
- Conserva tablas, formato, distribución y estructura de mi propuesta original siempre que sea posible.

El documento final debe incluir explícitamente:

1. Frecuencia de mantenimiento:
- Visitas preventivas cada 6 meses.

2. Personal considerado:
- 1 supervisor
- 4 técnicos
- Permanencia de 5 días en sitio para ejecución del mantenimiento.

3. Exclusiones:
- No considera limpieza de dispositivos.
- Los trabajos considerados corresponden principalmente a actividades a nivel de sala de control.
- Cualquier equipo o elemento detectado con falla durante la visita deberá ser cotizado de manera adicional.

4. Valores:
- Valor mensual: 16.54 UF + IVA
- Valor anual: 198.48 UF + IVA

5. Entregables:
- Genera un documento editable tipo Word o Google Docs.
- Mantén la estructura base de mi propuesta original.
- Incluye:
  - Alcance
  - Exclusiones
  - Metodología
  - Frecuencia
  - Recursos considerados
  - Condiciones comerciales
  - Tabla de actividades de mantenimiento

6. Tabla técnica:
- Genera una tabla resumida de actividades preventivas SOLO para:
  - CCTV
  - Intrusión
  - Control de Acceso
  - Sonorización

7. Formato:
- Usa títulos y subtítulos profesionales.
- Evita redundancias.
- No hagas explicaciones largas.
- No agregues introducciones innecesarias.
- El resultado debe parecer una propuesta formal lista para enviar a cliente.
- Mantén coherencia visual y estructural con la propuesta original adjunta.

Si alguna información no existe en los archivos, indica “[Pendiente de definir]” en vez de inventarla.

No expliques tus decisiones. Entrega directamente el documento final.
```

---
