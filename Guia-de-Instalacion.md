# 📥 Guía de Instalación de NexOS

Esta guía cubre todos los métodos de instalación de NexOS Vanguard Edition.

---

## 📋 Requisitos del Sistema

| Componente | Mínimo | Recomendado |
|-----------|--------|-------------|
| **RAM** | 2 GB | 4 GB+ |
| **Disco** | 20 GB | 40 GB+ |
| **CPU** | x86_64 (64-bit) | Multi-core |
| **Red** | Opcional | Recomendada |

---

## 🖥️ Opción 1: VMware Workstation Pro

### Paso 1: Descargar la ISO
Descarga la última versión desde [Releases](https://github.com/jpscalero/NexOS/releases).

### Paso 2: Crear la Máquina Virtual
1. Abre VMware → **File → New Virtual Machine**
2. Selecciona **Typical** → **Next**
3. Selecciona **Installer disc image file (ISO)** y busca tu `nexos-v1-amd64.iso`
4. Guest OS: **Linux → Debian 12.x 64-bit** (o la más reciente)
5. Asigna al menos **4 GB de RAM** y **40 GB de disco**
6. Finaliza el asistente

### Paso 3: Configuración Importante
- **Firmware**: Asegúrate de que está en **UEFI** o **BIOS** (NexOS soporta ambos)
- **Display**: Habilita **3D Acceleration** para mejor rendimiento gráfico

### Paso 4: Arrancar
1. Inicia la VM → aparecerá el menú GRUB de NexOS
2. Selecciona **"NexOS Live Desktop (Vanguard)"**
3. Espera a que cargue el escritorio KDE Plasma

---

## 📦 Opción 2: VirtualBox

1. Crea una nueva VM con tipo **Linux / Debian 64-bit**
2. Asigna **4 GB RAM** y **40 GB disco**
3. En **Configuración → Sistema**: activa **EFI** si lo deseas
4. En **Almacenamiento**: monta la ISO de NexOS
5. Arranca la VM

---

## 💾 Opción 3: USB Bootable (Hardware Real)

### Con Rufus (Windows)
1. Descarga [Rufus](https://rufus.ie/)
2. Selecciona tu USB (mínimo 4 GB)
3. Selecciona la ISO de NexOS
4. Esquema de partición: **GPT** para UEFI o **MBR** para BIOS
5. Haz click en **START**

### Con Etcher (Linux/macOS)
1. Descarga [balenaEtcher](https://www.balena.io/etcher/)
2. Selecciona la ISO → selecciona el USB → Flash

---

## 🔑 Credenciales por Defecto

| Campo | Valor |
|-------|-------|
| Usuario | `nexos` |
| Contraseña | `nexos` |
| Root | Usa `sudo` (sin contraseña en sesión live) |

---

## ❓ Solución de Problemas

### La pantalla se queda en negro al arrancar
- Selecciona **"NexOS Live (failsafe)"** en el menú GRUB
- Esto desactiva los drivers gráficos avanzados

### No arranca en VMware
- Ve a **VM Settings → Options → Advanced → Firmware type** y cambia entre BIOS/UEFI

### No detecta red WiFi
- NexOS incluye firmware para Intel (iwlwifi) y Realtek
- Para otros chipsets, conecta por Ethernet y usa `apt install firmware-xxx`

### El teclado está en inglés
- Abre **System Settings → Input Devices → Keyboard → Layouts**
- Añade tu layout (ej: Spanish)