---
title: "Acceso remoto con VPN"
date: 2024-12-09T10:50:15.408992
model: auto
chatgpt_id: 6756f597-2d4c-8013-81ed-381be81b965b
starred: None
archived: False
tags: [chatgpt]
---

# Acceso remoto con VPN

**👤 Usuario** 10:50

tengo un sistema de control de acceso en mantenimiento, cumo puedo acceder al servidor de manera remota sin anidesk o teamviewer? hay alguna manera de crear una vpn gratuita entre mi casa y el sitio para acceder por escritorio remoto?

---

**🤖 ChatGPT** 10:50

Sí, es posible crear una VPN gratuita para acceder al servidor del sistema de control de acceso de forma remota. A continuación, te detallo cómo hacerlo usando herramientas gratuitas y confiables:

---

### **1. Utilizar WireGuard**
WireGuard es una solución de VPN rápida, segura y gratuita. Puedes configurarla para establecer un túnel VPN entre tu casa y el sitio.

#### **Pasos:**
1. **Configura el servidor VPN en el sitio:**
   - Instala WireGuard en el servidor del sitio (puede ser en Windows, Linux, o un dispositivo compatible con VPN).
   - Genera las claves privadas y públicas necesarias.
   - Configura el archivo `wg0.conf` con los siguientes parámetros:
     ```txt
     [Interface]
     Address = 192.168.2.1/24  # Dirección IP local de la VPN
     PrivateKey = <clave_privada_del_servidor>
     ListenPort = 51820  # Puerto de escucha (puedes cambiarlo si está bloqueado)

     [Peer]
     PublicKey = <clave_pública_del_cliente>
     AllowedIPs = 192.168.2.2/32
     ```

2. **Configura tu cliente (tu casa):**
   - Instala WireGuard en tu computadora.
   - Crea un archivo de configuración para el cliente con este formato:
     ```txt
     [Interface]
     Address = 192.168.2.2/24  # Dirección IP local del cliente
     PrivateKey = <clave_privada_del_cliente>

     [Peer]
     PublicKey = <clave_pública_del_servidor>
     Endpoint = <ip_pública_o_dominio_del_servidor>:51820
     AllowedIPs = 0.0.0.0/0, ::/0
     PersistentKeepalive = 25
     ```

3. **Redirecciona el puerto 51820 en el router del sitio:**
   - Accede al router del sitio y redirige el puerto 51820 hacia la dirección IP del servidor.

4. **Prueba la conexión:**
   - Inicia WireGuard en ambos extremos y verifica que puedes hacer ping a la dirección IP de la VPN del servidor.

5. **Accede al escritorio remoto:**
   - Usa RDP (Escritorio remoto) para conectarte a la dirección IP local del servidor a través de la VPN.

---

### **2. Alternativa con OpenVPN**
Si prefieres una solución más ampliamente documentada, OpenVPN es otra opción gratuita:

#### **Pasos:**
1. Descarga e instala el servidor OpenVPN en el sitio.
2. Configura los archivos de servidor y cliente siguiendo las guías de OpenVPN.
3. Redirige el puerto de OpenVPN (por defecto, 1194/UDP) en el router del sitio.
4. Conecta el cliente OpenVPN en tu casa y accede al servidor usando su IP local.

---

### **Consejos:**
- **IP Estática o DynDNS:** Si el sitio no tiene una IP pública estática, usa un servicio de DynDNS para asociar un dominio dinámico a la IP pública.
- **Firewall:** Configura las reglas del firewall para permitir el tráfico VPN.
- **Seguridad:** Usa claves fuertes y restringe los accesos solo a las direcciones IP necesarias.

¿Quieres que profundice en alguno de los pasos o en un software específico?

---
