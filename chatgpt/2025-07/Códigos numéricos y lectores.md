---
title: "Códigos numéricos y lectores"
date: 2025-07-03T13:59:01.938380
model: auto
chatgpt_id: 6866c4e5-3a18-8013-9102-5847172373cd
starred: None
archived: False
tags: [chatgpt]
---

# Códigos numéricos y lectores

**👤 Usuario** 13:59

Estoy programando tarjetas con cnodigos numericos de 8 dígitos, pero el pc las toma como letras y números 

---

**🤖 ChatGPT** 13:59

Esto suele ocurrir por una de las siguientes razones:

---

### 🔎 Posibles causas

#### 1. **El lector está configurado en modo de teclado (HID) y no interpreta como número**
Muchos lectores de tarjetas funcionan como un teclado USB. Si la tarjeta tiene un código binario que representa letras y números, el lector puede "traducirlo" como texto alfanumérico.

#### 2. **El formato de tarjeta no es numérico puro**
Aunque tú estés programando un código de 8 dígitos numéricos (ej: `12345678`), la tarjeta podría estar grabada en un formato hexadecimal, Wiegand, o MIFARE con estructura de bloques que genera algo como `1A3F9B2C`, que incluye letras.

#### 3. **El software de lectura/interfaz está interpretando mal el dato**
Algunos programas pueden transformar automáticamente el número que reciben desde el lector (por ejemplo, pasándolo a ASCII o hexadecimal) y mostrar letras.

---

### ✅ Qué puedes hacer

#### ✔️ 1. **Verifica el formato de grabación**
- Asegúrate de que estás grabando el código como *decimal* puro.
- Si usas software de codificación, revisa que no esté convirtiendo el número a hexadecimal.

#### ✔️ 2. **Usa un lector que permita cambiar el modo de salida**
- Algunos lectores permiten elegir si la salida es **decimal**, **hexadecimal**, o **ASCII**.
- Revisa el manual o software de configuración del lector para ajustarlo a decimal puro.

#### ✔️ 3. **Prueba con un software de lectura de tarjetas (diagnóstico)**
- Usa herramientas como **CardPeek**, **RFID Tools** o el **NFC Tools** en Android para ver el UID real y el contenido grabado.
- Así puedes comparar lo que tú grabaste vs lo que el lector interpreta.

---

### 🛠 Ejemplo práctico

Supón que grabas `12345678`, pero el lector lanza `B4 6C 2E` o algo como `A1B2C3D4`, entonces:

- Estás grabando en binario o hexadecimal.
- El lector lo interpreta como un UID de tarjeta y no como un código de acceso numérico.
  
En ese caso, necesitas usar un formato más controlado como:

- **Wiegand 26 bits con Facility Code + ID**
- **Decimal codificado en sector específico (si es MIFARE)**

---

Si me das más detalles sobre:

- El modelo de tarjetas (MIFARE, EM, etc.)
- El modelo de lector
- Cómo estás grabando (software y hardware)
- Qué ves exactamente en pantalla al leer la tarjeta

Te puedo dar una solución más precisa.

---
