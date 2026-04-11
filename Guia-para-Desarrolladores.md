# Guía para Desarrolladores de NexOS

NexOS está construido sobre el robusto ecosistema de **Debian Live Build**. Esta guía explica cómo funciona el proyecto internamente para que puedas modificarlo o ampliarlo.

## 📂 Estructura del Proyecto
- `build_nexos.sh`: El script maestro que limpia el entorno, configura los parámetros de la ISO (`lb config`) y lanza la compilación (`lb build`).
- `config/`: Directorio esencial que contiene la configuración de la distribución.
  - `package-lists/`: Archivos `.list.chroot` con los paquetes que se instalarán.
  - `hooks/live/`: Scripts `.chroot` que se ejecutan al final del proceso para personalizar el sistema (configurar usuarios, servicios, etc.).
  - `includes.chroot/`: Archivos que se copiarán directamente al sistema de archivos de la ISO (ej. `/etc/hostname`).

## 🛠️ Personalización
### Añadir Paquetes
Simplemente añade el nombre del paquete en uno de los archivos dentro de `config/package-lists/`.

### Crear Scripts de Personalización (Hooks)
Si necesitas realizar una tarea compleja (como configurar un tema o descargar un binario externo), crea un script `.chroot` en `config/hooks/live/`. Asegúrate de que tenga permisos de ejecución (`chmod +x`).

## 🤖 Automatización en GitHub
El archivo `.github/workflows/build_nexos.yml` utiliza **Docker** con una imagen de `debian:trixie` para asegurar que el entorno de compilación sea idéntico al sistema objetivo. También gestiona la creación automática de **Releases** cuando detecta una nueva etiqueta de versión.