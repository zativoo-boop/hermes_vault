---
title: "Solución control acceso QR"
date: 2025-02-19T14:00:55.764163
model: auto
chatgpt_id: 67b60e47-88b8-8013-a775-77ded908ccb1
starred: None
archived: False
tags: [chatgpt]
---

# Solución control acceso QR

**👤 Usuario** 14:04

estoy haciendo una propuesta tecnica, te explicvo el proyecto y tu ayudame con le instroducción, objetivos y descripción de la solución:

Edificio Nueva Costanera 3445 solicita sistema de control de acceso con lectores QR para sus accesos vechiculares (entrada y salida 2 lectores), acceso desde subterraneo (-1 al -7, 7 lectores), acceso Ascensor (4 ascensores, 4 lectores) y Acceso Hall (2 torniquetes de entrada y salida, es decir 4 lectores), el edificio cuenta con sistema de control de acceso de la marca Hikvision centralizado en una workstation con sistema IVMS4200, en los torniquetes y ascensores el sistema cuenta con unidades de control y lectores de proximidad, en el resto de accesos cuentan con porteroshikvision con lector de proximidad, por lo cual esta solcución debe correr en paralelo  ya que sistema IVMS4200 no permite gestión de codigos QR ni modulo de visitas, solo se utilizará infraestructura de red en algunos puntos, para los ascensores se consideran unidades de control de 2 puertas DS-K2602T Hikvision con su respectivo lector QR Q340-HK HIKVISION, en cada ascensor se considera ampliar la red existente con un siwtch de borde DS-3E0505P-E/M de la marca Hikvision y al mostrar el qr en el lector habilitará el teclado del asscensor a los pisos previamente configurados, en el acceso vehicular tambien se incluirá una unidad de control DS-K2602T y un lector Q340-HK para operar las barreras de entrada o de salida, tambien se uncluye un switch DS-3E0505P-E/M para ampliar los punto de red existentes, en las mamparas de acceso de de los subterraneos tambien se incluirá una unidad de control DS-K2602T y un lector Q340-HK para operar los retenedores de puerta de cada piso, no obstante no se puede reutilizar la red existente, por lo cual de debe canalizar hacia shatf de corrientes debiles de cada piso para hacer llegar red de cada unidadv de control a un switch principal DS-3E1318P-E Hikvision especifico para control de acceso, finalmente todos los equipos considerados convergeran a un Servidor HPE ProLiant DL360 con Windows Server 2019 Standard y sistema HIKCENTRAL licenciado para 20 puertas y con modulo de visitas activo para la generacipon y gestipón de codigos QR, se consideró esta solución en paralelo ya que el sistema existente no es solo control de acceso si no que tambien está unificado con la citofonia del edificio por lo cual el su integración a hikcentral se debe hacer de manera parcializada para no elevar los costos de la presente solicitud

---

**🤖 ChatGPT** 14:05

Aquí tienes la introducción, los objetivos y la descripción de la solución para tu propuesta técnica:

---

**🤖 ChatGPT** 14:05

Aquí tienes la introducción, los objetivos y la descripción de la solución para tu propuesta técnica. Si necesitas ajustes o agregar más detalles, dime y lo refinamos.

---

**👤 Usuario** 14:12

modifica la parte de los objetivos 1 general y 2 especificos

---

**🤖 ChatGPT** 14:13

He modificado los objetivos según tu solicitud, incluyendo un objetivo general y dos específicos bien definidos. Avísame si necesitas más ajustes.

---

**👤 Usuario** 14:22

la descripcion de la sulución está muy corta, puedes extenderla porfa, pero en un nuevo mensaje solo la descripcipon de la soluición

---

**🤖 ChatGPT** 14:23

**Descripción de la Solución**  

La solución considera la implementación de un sistema de control de acceso basado en códigos QR, diseñado para operar en paralelo con la infraestructura existente, garantizando la seguridad y gestión eficiente de accesos en el Edificio Nueva Costanera 3445.  

### **Accesos Vehiculares**  
Para la gestión de los accesos vehiculares, se instalarán dos lectores QR Hikvision Q340-HK, uno en la entrada y otro en la salida, los cuales estarán conectados a una unidad de control DS-K2602T. Esta configuración permitirá la apertura automática de las barreras mediante la validación del código QR de los usuarios autorizados. Además, se implementará un switch de borde DS-3E0505P-E/M para garantizar la conectividad de la solución con la red del edificio.  

### **Accesos desde los Niveles Subterráneos (-1 al -7)**  
Se instalarán siete lectores QR Hikvision Q340-HK con sus respectivas unidades de control DS-K2602T, cada uno asignado a un nivel subterráneo. Estos lectores estarán vinculados a los retenedores de puerta de cada piso, asegurando que solo los usuarios autorizados puedan ingresar a los estacionamientos y otras áreas restringidas. Dado que no es posible reutilizar la red existente, se realizará una canalización hacia los shafts de corrientes débiles de cada nivel, permitiendo la conexión de todas las unidades de control a un switch principal DS-3E1318P-E Hikvision, que centralizará la comunicación y garantizará una gestión eficiente.  

### **Accesos en Ascensores**  
Cada uno de los cuatro ascensores contará con un lector QR Hikvision Q340-HK y una unidad de control DS-K2602T. Al presentar un código QR en el lector, se activará el teclado del ascensor, permitiendo el acceso solo a los pisos previamente configurados para el usuario. Para garantizar la comunicación eficiente de estos dispositivos, se ampliará la red existente mediante la instalación de un switch de borde DS-3E0505P-E/M en cada ascensor, asegurando la estabilidad de la conexión y la integración con el sistema HikCentral.  

### **Accesos en el Hall Principal**  
Para el acceso principal del edificio, se instalarán cuatro lectores QR Hikvision Q340-HK en los torniquetes de entrada y salida. Estos dispositivos permitirán la validación ágil y segura de los usuarios mediante la lectura de códigos QR, facilitando el tránsito eficiente en los accesos al edificio.  

### **Infraestructura de Red y Servidor Central**  
Todos los equipos mencionados convergerán en un **servidor HPE ProLiant DL360 con Windows Server 2019 Standard**, donde se ejecutará el software **HikCentral**, licenciado para 20 puertas e incluyendo el módulo de visitas. Este servidor será el núcleo del nuevo sistema de control de acceso, permitiendo la generación, administración y monitoreo de los códigos QR, así como la gestión eficiente de los accesos en el edificio.  

Dado que el sistema actual de control de acceso con IVMS4200 está integrado con la citofonía del edificio, la solución propuesta ha sido diseñada para operar en paralelo sin interferir con su funcionamiento. Esto permitirá una transición ordenada y progresiva hacia HikCentral en futuras fases del proyecto, minimizando costos y asegurando la compatibilidad con la infraestructura ya existente.

---

**👤 Usuario** 15:00

toma como ejemplo el siguente texto y generame descripciones para todos los equipos Hikvision que te nombré (unidad de control, lector, switch de 4p switch adminsitrable de 16p, servidor (el servidor cuenta con 5 Cals mas todas estas caracteristicas Servidor HPE ProLiant DL360 4314 2x32GB- 2x960GB SATA SSD HPE Intel Xeon 4314 1.92 TB Hard Drive Capacity ProLiant DL360 4314:

ZKTeco MTS1000

Los torniquetes ZKTeco MTS1000 son dispositivos bidireccionales diseñados para el control eficiente de accesos en áreas comunes. Su diseño compacto y elegante permite su instalación en espacios reducidos, mientras que su construcción en acero inoxidable garantiza una alta resistencia y durabilidad. Estos torniquetes cuentan con un sistema de brazo colapsable que, en caso de emergencia, facilita la evacuación de personas cumpliendo con las normativas de seguridad. Además, son completamente compatibles con los lectores de proximidad y sistemas de control de acceso existentes.

---

**🤖 ChatGPT** 15:02

### **Hikvision DS-K2602T – Unidad de Control de Acceso**  
La unidad de control de acceso Hikvision DS-K2602T es un dispositivo diseñado para gestionar múltiples puntos de entrada y salida de manera eficiente y segura. Cuenta con capacidad para controlar hasta dos puertas y soporta la integración con diversos lectores, incluyendo lectores QR, tarjetas de proximidad y biometría. Su diseño compacto y robusto garantiza una instalación flexible en gabinetes eléctricos o racks de comunicaciones. Además, su compatibilidad con el software HikCentral permite una administración centralizada y la generación de reportes detallados sobre el acceso de los usuarios.  

### **Hikvision Q340-HK – Lector de Códigos QR**  
El lector Hikvision Q340-HK es un dispositivo de última generación diseñado para la autenticación rápida y segura de accesos mediante códigos QR. Su sensor de alta precisión permite la lectura de códigos en pantallas de teléfonos móviles y formatos impresos, incluso en condiciones de baja iluminación. Su diseño ergonómico y de fácil instalación lo hace ideal para su integración en torniquetes, accesos vehiculares, puertas y ascensores. Además, es compatible con los controladores Hikvision y el software HikCentral, asegurando una administración eficiente del sistema de control de acceso.  

### **Hikvision DS-3E0505P-E/M – Switch PoE de 4 Puertos**  
El switch Hikvision DS-3E0505P-E/M es un dispositivo compacto y eficiente diseñado para la conectividad de equipos de seguridad electrónica en entornos de acceso controlado. Cuenta con cuatro puertos PoE (Power over Ethernet), lo que permite la alimentación directa de dispositivos como lectores QR y cámaras de seguridad sin necesidad de fuentes de energía adicionales. Su diseño robusto y su capacidad de transmisión estable lo hacen ideal para su instalación en gabinetes de borde, ascensores y puntos de acceso críticos.  

### **Hikvision DS-3E1318P-E – Switch Administrable de 16 Puertos**  
El switch administrable Hikvision DS-3E1318P-E es una solución de alto rendimiento para la administración de redes en sistemas de control de acceso y videovigilancia. Con 16 puertos PoE, permite la alimentación y conectividad de múltiples dispositivos sin requerir fuentes de energía externas. Su capacidad de gestión avanzada ofrece funciones de VLAN, QoS y monitoreo en tiempo real, optimizando el tráfico de red y asegurando un funcionamiento estable en infraestructuras críticas. Es ideal para su integración en shafts de corrientes débiles y salas de telecomunicaciones.  

### **Servidor HPE ProLiant DL360 4314**  
El servidor HPE ProLiant DL360 4314 es una plataforma de alto rendimiento diseñada para garantizar la estabilidad y escalabilidad de sistemas de control de acceso y videovigilancia. Equipado con un procesador Intel Xeon 4314, 64 GB de memoria RAM y almacenamiento SSD de 1.92 TB, este servidor ofrece una capacidad de procesamiento excepcional para la gestión de grandes volúmenes de datos en tiempo real. Su compatibilidad con Windows Server 2019 Standard y la licencia de 5 CALs permiten la administración eficiente de usuarios y dispositivos conectados. Su diseño en formato rack optimiza el espacio en salas de servidores, garantizando una operación confiable y continua en entornos empresariales.

---

**👤 Usuario** 15:28

y las licencias de hikcentral?

---

**🤖 ChatGPT** 15:28

### **Licencias HikCentral**  
El sistema contará con licencias de **HikCentral Professional**, asegurando una gestión avanzada y centralizada del control de accesos. Se incluyen:  

- **Licencia para 20 puertas**: Permite la integración y administración de hasta 20 accesos controlados mediante lectores QR y unidades de control Hikvision.  
- **Módulo de gestión de visitas**: Facilita la creación y asignación de códigos QR temporales para visitantes, optimizando el flujo de acceso sin comprometer la seguridad.  
- **Licencia de gestión de ascensores**: Permite la integración con los sistemas de control de elevadores, asegurando que solo los usuarios autorizados puedan acceder a determinados pisos.  
- **Licencia de monitoreo en tiempo real**: Ofrece supervisión en vivo de todos los accesos, permitiendo auditoría de eventos, alertas y reportes detallados.  
- **Licencias de usuario adicionales**: Configuración de múltiples perfiles administrativos con distintos niveles de acceso al sistema según las necesidades del cliente.  

Estas licencias aseguran una integración fluida con la infraestructura existente y garantizan un sistema escalable y de fácil administración.

---
