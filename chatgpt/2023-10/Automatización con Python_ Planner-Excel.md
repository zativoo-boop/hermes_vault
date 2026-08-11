---
title: "Automatización con Python: Planner-Excel"
date: 2023-10-11T16:50:42.527870
model: None
chatgpt_id: 732f0a74-cc92-4609-91f5-88c53822eb73
starred: None
archived: False
tags: [chatgpt]
---

# Automatización con Python: Planner-Excel

**👤 Usuario** 16:50

como puedo automatizar un archivo de forcast en excel extrayendo la información desde planner, se puede con pyton?

---

**🤖 ChatGPT** 16:50

Sí, puedes automatizar la extracción de información desde Planner a un archivo de Excel utilizando Python. Para lograrlo, necesitarás usar la API de Microsoft Graph, que te permite interactuar con servicios de Microsoft, incluido Planner. Aquí hay una guía general de los pasos que debes seguir:

1. Configura una aplicación en el portal de desarrollo de Microsoft:
   - Ve a https://apps.dev.microsoft.com y crea una nueva aplicación para obtener las credenciales necesarias (client ID y client secret).

2. Instala las bibliotecas necesarias:
   - Utiliza las bibliotecas `requests` y `openpyxl` para hacer solicitudes HTTP y trabajar con archivos Excel en Python. Puedes instalarlas usando `pip`:

   ```bash
   pip install requests openpyxl
   ```

3. Autentica tu aplicación:
   - Utiliza las credenciales de la aplicación que creaste para obtener un token de acceso. Puedes usar la autenticación OAuth2 para esto.

4. Accede a los datos de Planner:
   - Utiliza el token de acceso para realizar solicitudes a la API de Microsoft Graph y recuperar la información de Planner, como las tareas y detalles de los planes.

5. Procesa los datos y escríbelos en un archivo Excel:
   - Utiliza la biblioteca `openpyxl` para crear un archivo Excel y escribir los datos de Planner en las hojas correspondientes.

Aquí tienes un ejemplo de código para ayudarte a comenzar:

```python
import requests
import openpyxl

# Configuración de autenticación
client_id = 'TU_CLIENT_ID'
client_secret = 'TU_CLIENT_SECRET'
token_endpoint = 'https://login.microsoftonline.com/TU_TENANT_ID/oauth2/token'
scope = 'https://graph.microsoft.com/.default'
grant_type = 'password'
username = 'TU_USUARIO'
password = 'TU_CONTRASEÑA'

# Obtener el token de acceso
token_data = {
    'grant_type': grant_type,
    'client_id': client_id,
    'scope': scope,
    'client_secret': client_secret,
    'username': username,
    'password': password
}

token_response = requests.post(token_endpoint, data=token_data)
token = token_response.json().get('access_token')

# Hacer una solicitud para obtener datos de Planner desde Microsoft Graph API
planner_endpoint = 'https://graph.microsoft.com/v1.0/planner/plans'
headers = {
    'Authorization': 'Bearer ' + token
}
response = requests.get(planner_endpoint, headers=headers)
planner_data = response.json()

# Procesar los datos y escribirlos en un archivo Excel
workbook = openpyxl.Workbook()
sheet = workbook.active

for plan in planner_data['value']:
    sheet.append([plan['title'], plan['createdDateTime'], plan['owner']['userPrincipalName']])

workbook.save('planner_data.xlsx')
```

Asegúrate de que tengas permisos adecuados para acceder a Planner y de que tu organización permita la autenticación mediante contraseñas. Además, ten en cuenta que este es un ejemplo simple y que la implementación real puede requerir más configuración y manejo de errores.

---

**👤 Usuario** 17:00

como puedo instalar pyton por cmd

---

**🤖 ChatGPT** 17:00

Para instalar Python a través del símbolo del sistema (CMD) en Windows, sigue estos pasos:

1. Descarga Python:

   Visita el sitio web oficial de Python en https://www.python.org/downloads/ y descarga la última versión estable de Python para Windows. Asegúrate de seleccionar la versión adecuada (Python 3.x) y si tu sistema es de 64 bits o 32 bits.

2. Ejecuta el instalador:

   Una vez que se complete la descarga, ejecuta el archivo de instalación que descargaste. Durante la instalación, asegúrate de marcar la opción "Add Python X.Y to PATH" (donde "X.Y" es la versión de Python que estás instalando). Esto te permitirá ejecutar Python desde cualquier ubicación en el símbolo del sistema.

3. Completa la instalación:

   Sigue las instrucciones del instalador y completa la instalación de Python en tu sistema. Puedes aceptar las opciones de configuración predeterminadas, a menos que tengas razones específicas para modificarlas.

4. Verifica la instalación:

   Una vez que se haya completado la instalación, puedes verificar que Python se ha instalado correctamente. Abre el símbolo del sistema (CMD) y escribe el siguiente comando:

   ```shell
   python --version
   ```

   Esto debería mostrar la versión de Python que instalaste.

5. Comienza a usar Python:

   Ahora puedes ejecutar scripts de Python desde el símbolo del sistema o utilizar el IDLE de Python, un entorno interactivo para escribir y ejecutar código Python.

Recuerda que, a partir de este punto, puedes instalar bibliotecas adicionales usando `pip`, que viene incluido con Python. Para instalar una biblioteca, puedes ejecutar un comando como:

```shell
pip install nombre-de-la-biblioteca
```

Reemplaza "nombre-de-la-biblioteca" con el nombre de la biblioteca que desees instalar.

---
