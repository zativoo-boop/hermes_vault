---
title: "Cambiar nombre carpeta usuario"
date: 2024-10-13T23:36:25.728376
model: auto
chatgpt_id: 670c83a9-90d0-8013-909f-107c90b42866
starred: None
archived: False
tags: [chatgpt]
---

# Cambiar nombre carpeta usuario

**👤 Usuario** 23:36

Compré un pc en oferta en el Lider, estaba barato puesto que era de muestra, ya venia activado y funcional por lo que decidí utilizarlo tal cual, no obstante el usuario creado se llama "Lider" por tanto la carpeta de de usuario también se llama asi ej: Windows/usuarios/lider, como puedo cambiar este nombre? Le cambié el nombre a la cuenta pero la carpeta se mantuvo 

---

**🤖 ChatGPT** 23:36

Para cambiar el nombre de la carpeta de usuario en Windows, el proceso no es tan simple como cambiar el nombre de la cuenta, ya que Windows no permite modificar directamente la carpeta de perfil del usuario activo. Sin embargo, puedes solucionar esto siguiendo estos pasos:

### 1. **Crear una nueva cuenta de administrador temporal:**
   - Ve a **Configuración** > **Cuentas** > **Familia y otros usuarios**.
   - Haz clic en **Agregar otra persona a este PC**.
   - Sigue las instrucciones para crear una nueva cuenta con privilegios de administrador (puedes eliminar esta cuenta después).

### 2. **Cerrar sesión y entrar con la nueva cuenta:**
   - Cierra la sesión de tu cuenta principal y entra con la nueva cuenta de administrador que acabas de crear.

### 3. **Cambiar el nombre de la carpeta de usuario:**
   - Abre el **Explorador de archivos** y navega a `C:\Usuarios`.
   - Cambia el nombre de la carpeta "Lider" al nombre que desees.

### 4. **Modificar el registro de Windows:**
   - Pulsa `Windows + R`, escribe `regedit` y presiona **Enter** para abrir el **Editor del Registro**.
   - Navega hasta:
     ```
     HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ProfileList
     ```
   - Busca la clave correspondiente a tu cuenta. Puedes identificarla mirando el valor de `ProfileImagePath`, que debería apuntar a la carpeta `C:\Usuarios\Lider`.
   - Haz doble clic en `ProfileImagePath` y cambia la ruta para que apunte al nuevo nombre de la carpeta.

### 5. **Reiniciar el PC:**
   - Cierra el **Editor del Registro** y reinicia tu computadora.

### 6. **Eliminar la cuenta temporal:**
   - Una vez que hayas confirmado que todo funciona correctamente con el nuevo nombre, puedes eliminar la cuenta de administrador temporal que creaste en el paso 1.

Este método te permitirá cambiar tanto el nombre de la cuenta como el de la carpeta de usuario sin problemas adicionales.

---

**👤 Usuario** 23:37

Ufff me sale mas rápido formatear 🤣

---

**🤖 ChatGPT** 23:37

¡Jajaja, sí, es cierto! A veces formatear es la opción más rápida cuando se trata de ajustes complicados en Windows. Si ya tienes todo respaldado y no te importa empezar de nuevo, ¡adelante! Te ahorras todos esos pasos engorrosos.

Si decides formatear, cualquier duda durante el proceso, aquí estaré para ayudar.

---
