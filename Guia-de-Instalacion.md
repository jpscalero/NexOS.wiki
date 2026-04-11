# Guía de Instalación de NexOS

Existen varias formas de desplegar NexOS según tus necesidades (físico o virtual).

## 💿 Grabación en USB (Hardware Real)
Para usar NexOS en una computadora real, recomendamos estas herramientas:
- **Ventoy (Recomendado)**: Solo copia la ISO a tu USB.
- **Rufus**: Usa el modo "DD" si el modo ISO falla.
- **BalenaEtcher**: Sencillo y compatible con Windows/Linux/Mac.

## 💻 Máquinas Virtuales
Asigna al menos **2 GB de RAM** y **2 núcleos de CPU** para una experiencia fluida con KDE Plasma.
- **VirtualBox**: Tipo "Linux", Versión "Debian (64-bit)". Habilita la aceleración 3D si es posible.
- **VMware**: Selecciona "Debian 12/13 64-bit".

## 🧪 Prueba Rápida con QEMU (Linux)
Si estás en un sistema Linux, puedes probar la ISO sin instalar nada:
```bash
qemu-system-x86_64 -enable-kvm -m 2G -cdrom nexos-v1-amd64.iso
```