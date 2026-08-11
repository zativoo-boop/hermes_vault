---
title: "Requisitos servidor HikCentral"
date: 2025-02-14T13:11:09.842676
model: auto
chatgpt_id: 67af6b1d-6d2c-8013-9553-7133c3ca526f
starred: None
archived: False
tags: [chatgpt]
---

# Requisitos servidor HikCentral

**👤 Usuario** 13:11

que caracteristicas debe tener un servidor para alojar el sistema Hikcentral? el cual manejará 20 puertas mas el modulo de visitante con QR, no manejará cámaras

---

**🤖 ChatGPT** 13:11

Para alojar **HikCentral** con **20 puertas de control de acceso** y el **módulo de visitantes con QR**, sin cámaras, necesitas un servidor con las siguientes características mínimas:

### **Requisitos del Servidor**
#### **Hardware Recomendado:**
- **Procesador:** Intel Xeon E5 o superior (mínimo 4 núcleos, recomendado 6-8 núcleos)
- **RAM:** 16 GB mínimo (recomendado 32 GB para mejor rendimiento)
- **Almacenamiento:**  
  - SSD de al menos **500 GB** (para el sistema y base de datos)  
  - HDD adicional si se requiere almacenamiento extendido para logs o reportes
- **Tarjeta de Red:** 1 Gbps mínimo

#### **Software y Sistema Operativo:**
- **Sistema Operativo:** Windows Server 2016/2019/2022 (64 bits)
- **Base de Datos:** Microsoft SQL Server 2016 o superior (Express puede ser suficiente, pero Standard o Enterprise se recomienda para crecimiento)
- **Middleware:** .NET Framework 4.7 o superior  
- **Otros:** IIS habilitado, compatibilidad con HikCentral Control Client y Web Client

#### **Requisitos de Red:**
- IP fija para el servidor
- Puertos abiertos según la guía de Hikvision (HTTPS, HTTP, Base de Datos, etc.)
- Red interna estable con **baja latencia** y **redundancia en la conexión**

### **Consideraciones Adicionales:**
1. **Licencias:**  
   - HikCentral requiere licencias para **puertas de acceso** y el **módulo de visitantes**.
2. **Usuarios Concurrentes:**  
   - Si varios operadores usan el sistema simultáneamente, aumenta la RAM y revisa el rendimiento del CPU.
3. **Respaldo y Seguridad:**  
   - Configurar **backups automáticos** para la base de datos y registros de acceso.
   - Implementar **UPS** para evitar cortes de energía que afecten la operación.

Si el sistema puede crecer en el futuro (más puertas o integración con CCTV), considera un servidor escalable con más capacidad de procesamiento y almacenamiento.

---

**👤 Usuario** 13:41

encontré este en a buen precio me servirá:

HPE ProLiant DL360 4314 2x32GB- 2x960GB SATA SSD

---

**🤖 ChatGPT** 13:42

Sí, el **HPE ProLiant DL360** con las siguientes especificaciones:  

- **Procesador:** Intel Xeon Silver 4314 (16 núcleos / 32 hilos) ✅ **(Más que suficiente)**  
- **Memoria RAM:** 2x32GB (64GB en total) ✅ **(Supera lo recomendado, excelente para crecimiento futuro)**  
- **Almacenamiento:** 2x960GB SSD SATA ✅ **(Suficiente y rápido para base de datos y logs)**  

Este servidor es más potente de lo necesario para tu escenario de **HikCentral con 20 puertas y módulo de visitantes con QR**, lo que te dará **rendimiento fluido y margen para crecimiento** si en el futuro agregas más dispositivos o módulos.  

### **Recomendaciones Adicionales:**  
1. **RAID 1 o 5:** Si quieres **redundancia**, usa RAID 1 (espejo) entre los SSD para evitar pérdida de datos en caso de falla de un disco.  
2. **Sistema Operativo:** Asegúrate de tener una licencia de **Windows Server 2019/2022** para compatibilidad.  
3. **Base de Datos:** Considera **SQL Server Standard** si manejarás **múltiples usuarios concurrentes** o alta cantidad de registros.  

🔹 **Conclusión:** **Sí, te servirá sin problemas** y es una excelente opción con capacidad extra para futuro crecimiento. 🚀

---

**👤 Usuario** 13:55

vale, ademas, tengo 2 work station funcionando en paralelo con IVMS 4200, la primera corriendo con 70 camaras y la segunda corriendo con 20   controles de acceso, a futuro planeamos migrar esta instalación al nuevo servidor hikcentral, es factible? teniendo en cuenta el hardware del servidor? las workstation se mentendran solo para monitorear

---

**🤖 ChatGPT** 13:56

Sí, la migración de **iVMS-4200** a **HikCentral** en el **HPE ProLiant DL360** que mencionaste es factible, pero con algunas consideraciones clave.  

## **Evaluación del Servidor para la Migración**  

Dado que tu instalación actual tiene:  
1. **70 cámaras en una Workstation**  
2. **20 puertas de control de acceso en otra Workstation**  
3. **Futuro crecimiento** en dispositivos y usuarios  

El **HPE ProLiant DL360** con **Xeon Silver 4314 (16 núcleos), 64GB RAM y 2x960GB SSD** es un servidor potente, pero para garantizar una migración sin problemas, aquí está el análisis:  

### **Cámaras** (70 actualmente)  
- HikCentral maneja cámaras **según la capacidad del servidor y las licencias**.  
- El servidor debería poder soportarlas, pero el **rendimiento dependerá del bitrate** de cada cámara.  
- Se recomienda agregar más almacenamiento si los videos se guardarán en el servidor.  

### **Control de Acceso** (20 puertas actualmente)  
- Tu servidor **soporta sin problemas** esta cantidad de puertas.  
- La migración de eventos y configuraciones de iVMS-4200 a HikCentral puede requerir **reconfiguración manual**.  

### **Análisis del Hardware para HikCentral con Video y Acceso**  
#### **Procesador (Xeon Silver 4314 - 16 núcleos / 32 hilos)**  
✅ **Adecuado** para manejar tanto video como control de acceso.  

#### **Memoria RAM (64GB)**  
✅ **Suficiente** para un entorno mixto de video + control de acceso.  
📌 **Podrías necesitar más RAM** si agregas más cámaras o usuarios concurrentes.  

#### **Almacenamiento (2x960GB SSD SATA)**  
⚠ **Insuficiente para grabación de video** a largo plazo.  
📌 **Solución:**  
- Mantener un **NVR separado** para grabaciones prolongadas.  
- Agregar discos HDD adicionales si planeas **grabar en el servidor**.  

#### **Tarjeta de Red (1Gbps)**  
⚠ **Podría ser un cuello de botella** si muchas cámaras transmiten a 1080p o 4K.  
📌 **Solución:**  
- Si HikCentral manejará video, considera **una segunda tarjeta de red** para balancear tráfico.  

---

## **Recomendaciones para una Migración Exitosa**  
✅ **HikCentral soportará cámaras y control de acceso** si se optimiza la red y el almacenamiento.  
✅ **Las Workstations seguirán funcionando como clientes para monitoreo**, lo que alivia la carga del servidor.  
⚠ **Agregar almacenamiento adicional** (HDD de alta capacidad en RAID) si piensas grabar video en el servidor.  
⚠ **Considerar una segunda interfaz de red** para optimizar el flujo de video.  

---

## **Conclusión**  
🟢 **Es factible la migración a HikCentral en este servidor**, pero si decides grabar video en él, **necesitarás más almacenamiento y posiblemente mejorar la red**. Para control de acceso, el servidor es más que suficiente. 🚀

---

**👤 Usuario** 13:57

para el almacenamiento planeo adicionar un QNAP

---

**🤖 ChatGPT** 13:57

Excelente decisión. Un **QNAP** como almacenamiento externo es una solución ideal para la grabación de video en **HikCentral**, ya que permite **descentralizar la carga del servidor** y **optimizar el rendimiento**.  

### **Consideraciones para la Integración del QNAP con HikCentral**  

#### **1. Capacidad y Tipo de Discos**  
- 📌 **Capacidad recomendada:** Mínimo **8TB** (según el tiempo de retención de video).  
- 📌 **Tipo de discos:** **HDD NAS** (WD Red, Seagate IronWolf) o **Enterprise HDD** (mejor rendimiento).  
- 📌 **RAID recomendado:**  
  - **RAID 5** (balance entre rendimiento, capacidad y redundancia).  
  - **RAID 6** (más seguro, pero con menos capacidad útil).  

#### **2. Conectividad y Ancho de Banda**  
- **Puerto Ethernet de 1Gbps mínimo** (recomendado 10Gbps si la carga de video es alta).  
- Conectar el QNAP y el servidor **en la misma VLAN** para reducir latencia.  
- **Activar agregación de enlaces (LACP)** si el QNAP y el switch lo soportan para mejorar rendimiento.  

#### **3. Configuración en HikCentral**  
- Utilizar el QNAP como **almacenamiento en red (NAS o iSCSI)** dentro de HikCentral.  
- **Formato de almacenamiento:**  
  - **NFS** si solo necesitas acceso desde HikCentral.  
  - **iSCSI** si prefieres que el servidor lo maneje como un disco local.  
- Definir reglas de grabación en HikCentral para optimizar el uso del almacenamiento.  

#### **4. Monitoreo y Mantenimiento**  
- Configurar **alertas de salud del NAS** para prevenir fallas de discos.  
- **Realizar backups periódicos** en otro almacenamiento si es necesario.  

---

### **Conclusión**  
🔹 **La combinación del HPE ProLiant DL360 con un QNAP es una excelente estrategia** para dividir carga entre el procesamiento y el almacenamiento.  
🔹 Si el QNAP tiene **buena conectividad y discos adecuados**, soportará sin problemas la grabación de video desde HikCentral.  
🔹 **Clave:** Configurar correctamente **RAID, conectividad y almacenamiento en red** para un rendimiento óptimo. 🚀

---

**👤 Usuario** 14:07

respecto de el licenciamiento, sabes si lo que tengo esta correto? solo para la primera etapa que te comenté en un principio,
01 HIK-CENTRAL LICENCIA BASE DE CONTROL DE ACCESO C/16 PUERTAS 1785698132 Hikvision
04 Licencia ACS 1 Puerta al Software HikCentral-P-ACS-1Door Hikvision
01 HIKCENTRAL-P-VISITOR-MODULE

---

**🤖 ChatGPT** 14:07

Sí, tu licenciamiento parece **correcto** para la **primera etapa** de tu implementación de **HikCentral** con **20 puertas y módulo de visitantes con QR**. Aquí está el desglose:  

### **1️⃣ Licencia Base de Control de Acceso**  
✅ **HIK-CENTRAL LICENCIA BASE DE CONTROL DE ACCESO C/16 PUERTAS (1785698132)**  
- Esta licencia permite gestionar **hasta 16 puertas**.  

### **2️⃣ Licencias Adicionales para las 4 Puertas Faltantes**  
✅ **04 Licencias ACS 1 Puerta (HikCentral-P-ACS-1Door)**  
- Como la base solo cubre **16 puertas**, necesitas 4 adicionales.  
- Cada licencia **ACS 1 Puerta** agrega **una puerta extra**.  
- Con esto, llegas a **20 puertas en total**.  

### **3️⃣ Módulo de Visitantes con QR**  
✅ **HIKCENTRAL-P-VISITOR-MODULE**  
- Este módulo permite gestionar **visitantes y códigos QR** para ingreso.  
- Es clave para el acceso temporal sin credenciales físicas.  

---

### **📌 Verificación Final**  
🔹 **Sí, las licencias cubren exactamente lo que necesitas**:  
✅ **20 puertas de control de acceso.**  
✅ **Gestión de visitantes con QR.**  
✅ **Sin cámaras en esta etapa, por lo que no necesitas licencias de video.**  

📌 **Recomendación**: Antes de la compra, verifica con el proveedor que el **Visitor Module** cubre **todos los tipos de QR que necesitas (entrada/salida, programables, etc.)** para asegurarte de que cumple con tu requerimiento.  

🟢 **¡Estás listo para comenzar con HikCentral!** 🚀

---

**👤 Usuario** 15:44

que licencias ubieses considerado tu?

---

**🤖 ChatGPT** 15:44

Tu selección de licencias es **correcta y funcional**, pero si yo lo hubiese configurado, habría considerado una **alternativa más optimizada** para reducir la cantidad de licencias individuales y simplificar la administración.  

---

### **🔹 Alternativa Optimizada de Licenciamiento**  

1️⃣ **Licencia Base de Control de Acceso de 32 Puertas**  
✅ **HIKCENTRAL-P-ACS-32Door** *(En lugar de la de 16 puertas + 4 individuales)*  
- Esta licencia cubre **hasta 32 puertas**, dejando margen para crecimiento sin comprar más licencias individuales.  
- **Evita comprar licencias individuales de 1 puerta**, que pueden ser más costosas y difíciles de gestionar.  

2️⃣ **Módulo de Visitantes con QR**  
✅ **HIKCENTRAL-P-VISITOR-MODULE** *(Mismo que en tu configuración, necesario para los códigos QR)*  

---

### **🔹 Ventajas de esta Alternativa**  
🔹 **Reduces la cantidad de licencias individuales**, evitando la compra de 4 adicionales de 1 puerta cada una.  
🔹 **Dejas espacio para expansión** sin preocuparte por comprar más licencias en el futuro inmediato.  
🔹 **Simplificas la administración**, ya que no tienes múltiples claves de licencia separadas.  

---

### **📌 ¿Cuál es la mejor opción?**  
- **Si el costo de la licencia de 32 puertas no es significativamente mayor**, la opción de **32 puertas es la mejor** por flexibilidad y facilidad de gestión.  
- **Si ya tienes las licencias individuales y la base de 16 puertas a buen precio, tu configuración actual sigue siendo válida y funcional.**  

🔹 **Conclusión:** Si no has comprado aún, revisaría el precio de la licencia de **32 puertas** para ver si conviene más en costos y administración. 🚀

---

**👤 Usuario** 16:02

hikcentral es entorno windows?? deberia considerar el costo de windows server? o con 11 pro me basta?

---

**🤖 ChatGPT** 16:02

Sí, **HikCentral es un software basado en Windows**, y **requiere Windows Server** para su instalación en un entorno de producción.  

---

### **🔹 Requisitos del Sistema Operativo para HikCentral**  
✅ **Windows Server 2016, 2019 o 2022** (Recomendado)  
⚠️ **Windows 11 Pro no es compatible oficialmente** para una instalación estable en un entorno de producción.  

📌 **Razones para usar Windows Server en lugar de Windows 11 Pro:**  
🔹 **Windows 11 Pro no está optimizado para servidores**, lo que puede causar problemas de estabilidad y compatibilidad.  
🔹 **HikCentral requiere IIS (Internet Information Services)** y otros componentes que funcionan mejor en Windows Server.  
🔹 **Gestión de múltiples usuarios y accesos remotos** es más eficiente en Windows Server.  
🔹 **Soporte y seguridad a largo plazo**: Windows Server tiene ciclos de vida más largos y parches de seguridad más predecibles.  

---

### **🔹 ¿Debes considerar el costo de Windows Server?**  
✅ **Sí, si aún no tienes una licencia de Windows Server, debes incluirlo en el presupuesto.**  

### **Opciones de Licenciamiento de Windows Server**  
- **Windows Server 2019/2022 Standard** (Recomendado para tu caso)  
- **Windows Server 2019/2022 Datacenter** (Si planeas virtualización masiva, probablemente no sea necesario)  

📌 **Licencia por CALs:**  
- Si varios usuarios accederán al servidor de forma remota, considera comprar **Client Access Licenses (CALs)**.  
- Las CALs pueden ser por usuario o por dispositivo, según lo que más te convenga.  

---

### **🔹 Alternativa sin costo de Windows Server**  
Si no quieres comprar Windows Server, podrías evaluar usar **Windows Server 2022 Evaluation** (prueba gratuita de 180 días) para validarlo antes de comprar la licencia final.  

---

### **📌 Conclusión Final**  
🔹 **Windows 11 Pro no es adecuado** para HikCentral en un entorno productivo.  
🔹 **Windows Server 2019 o 2022 Standard** es la mejor opción.  
🔹 **Debes considerar el costo de la licencia + CALs si hay múltiples usuarios accediendo.**  

Si necesitas ayuda con la configuración, dime y te guío. 🚀

---
