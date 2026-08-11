---
title: "Arreglar SD en Ubuntu"
date: 2026-01-11T15:30:59.192718
model: auto
chatgpt_id: 6963ec2f-de6c-832d-af0b-38ec9997b69b
starred: None
archived: False
tags: [chatgpt]
---

# Arreglar SD en Ubuntu

**👤 Usuario** 15:30

Como arreglo una tarjeta sd en ubuntu 18, no tengo conectado este pc a internet, lee la tarjeta pero no la monta, la use como disco de booteo de ubuntu 

---

**🤖 ChatGPT** 15:30

Perfecto, eso pasa muchísimo cuando una SD se usa como **disco booteable**: queda con tabla de particiones, flags y FS que Ubuntu luego no puede montar “normalmente”. Se arregla 100% offline.

Vamos paso a paso, sin perder tiempo.

---

## 1️⃣ Identifica el dispositivo correcto  
Conecta la SD y ejecuta:

```bash
lsblk
```

Busca algo tipo:
```
sdb      14.9G
 ├─sdb1   256M
 └─sdb2   14.6G
```

⚠️ **Muy importante:**  
NO debe ser `sda` (tu disco del sistema).  
Anota el nombre: por ejemplo `sdb`.

---

## 2️⃣ Desmonta cualquier cosa de la SD

```bash
sudo umount /dev/sdb*
```

(usa el nombre real, ej: `/dev/sdc*`)

---

## 3️⃣ Borra completamente la tabla de particiones vieja

Esto elimina el bootloader y todo lo que dejó Ubuntu Live:

```bash
sudo wipefs -a /dev/sdb
```

Si `wipefs` no existe en tu Ubuntu 18:

```bash
sudo dd if=/dev/zero of=/dev/sdb bs=1M count=50
sync
```

---

## 4️⃣ Crea una nueva tabla de particiones limpia

Abre fdisk:

```bash
sudo fdisk /dev/sdb
```

Dentro escribe:

```
o     (crea tabla DOS nueva)
n     (nueva partición)
p     (primaria)
1
Enter
Enter
w
```

---

## 5️⃣ Formatea la SD a FAT32 (lo más compatible)

```bash
sudo mkfs.vfat -F32 /dev/sdb1
```

O si la quieres para Linux:

```bash
sudo mkfs.ext4 /dev/sdb1
```

---

## 6️⃣ Forzar montaje

```bash
sudo mkdir -p /mnt/sd
sudo mount /dev/sdb1 /mnt/sd
```

Si no da error, la tarjeta ya está recuperada.

---

## 7️⃣ (Opcional) Verificación rápida

```bash
df -h
```

Debe aparecer `/dev/sdb1` montada.

---

## ¿Por qué pasó esto?

Cuando usaste la SD como booteo de Ubuntu:
- Se creó una **tabla GPT o híbrida**
- Se marcaron flags `boot`, `esp`
- Se creó un **filesystem squashfs o iso9660**
  
Eso rompe el auto-montaje normal.

---

Si quieres, mándame el resultado de:
```bash
lsblk -f
```
y te digo exactamente qué tenía esa SD antes de romperse 😉

---

**🤖 ChatGPT** 15:32

Perfecto, la foto lo deja clarísimo 👍  
Estás en una **NVIDIA Jetson** y tu SD es:

```
sda   29,7G   (RM=1 → removible)
```

Y quedó exactamente como una SD booteable de Linux:  
muchas particiones chiquitas (`sda1 … sda14`).  
Por eso **no se monta**.

La vamos a dejar como SD normal en 2 minutos.

---

# 🔥 PASOS EXACTOS (NO TOQUES mmcblk0)

⚠️ **mmcblk0 es tu sistema**, no lo toques.  
Solo trabajamos con **sda**.

---

## 1️⃣ Desmontar todo de la SD

```bash
sudo umount /dev/sda*
```

---

## 2️⃣ Borrar TODA la estructura de booteo

Esto borra el sistema Linux de la SD:

```bash
sudo wipefs -a /dev/sda
```

Si da error:

```bash
sudo dd if=/dev/zero of=/dev/sda bs=1M count=100
sync
```

---

## 3️⃣ Crear tabla de particiones limpia

```bash
sudo fdisk /dev/sda
```

Dentro escribe **exacto**:

```
o
n
p
1
(enter)
(enter)
w
```

---

## 4️⃣ Formatear la SD

Para que funcione en cualquier PC, cámara, Windows, etc:

```bash
sudo mkfs.vfat -F32 /dev/sda1
```

(O si solo la usarás en Linux: `mkfs.ext4 /dev/sda1`)

---

## 5️⃣ Montarla

```bash
sudo mkdir -p /mnt/sd
sudo mount /dev/sda1 /mnt/sd
```

---

## 6️⃣ Verifica

```bash
df -h
```

Debe aparecer algo como:

```
/dev/sda1   29G   /mnt/sd
```

---

# 🧠 Qué pasó realmente

Esa SD fue grabada como **imagen de arranque de Ubuntu**  
y quedó con:

- Particiones EFI
- Bootloader
- Particiones de firmware Jetson

Linux no la puede montar como almacenamiento normal.

Lo que hicimos fue **devolverla a estado de fábrica**.

---

Si después quieres volver a usarla como booteable Jetson, se puede regrabar sin problema 😉

---

**👤 Usuario** 15:48

Me dio error en ubuntu, le puse en un celu Android y se formateo y corrigió 

---

**🤖 ChatGPT** 15:48

Perfecto — y tiene toda la lógica 👍  

Android, al detectar una SD con:
- tabla de particiones corrupta  
- flags de booteo Linux  
- o geometría rara (como la tuya con 14 particiones)

la **reconstruye desde cero automáticamente** (crea MBR + FAT32 limpio).  
Es básicamente un *wipefs + fdisk + mkfs* todo en uno.

En tu caso:
👉 El celular hizo exactamente lo que Ubuntu no logró por software.

Ahora tu SD quedó:
- Una sola partición  
- FAT32  
- Sin flags de arranque  
- 100% compatible con cámaras, PCs, Jetson, Windows, etc.

Si la vuelves a poner en la Jetson ahora, debería aparecer como:

```
sda
└─sda1   vfat
```
y montarse sola.

Buen truco el del teléfono 😎  
En campo es la forma más rápida de revivir SDs booteadas.

---
