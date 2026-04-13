# 🚀 NexOS Wiki — Centro de Documentación Oficial

Bienvenido a la documentación técnica de **NexOS Vanguard Edition**, un sistema operativo educativo y experimental basado en **Debian 13 (Trixie)** con entorno KDE Plasma y suite completa de pentesting.

---

## 📋 Índice General

| Sección | Descripción |
|---------|-------------|
| [[Guía de Instalación]] | Cómo instalar NexOS en VMware, VirtualBox o USB |
| [[Herramientas de Pentesting]] | Lista completa de herramientas con categorías y uso |
| [[Servidores y Servicios]] | Configuración de Nginx, MariaDB, SSH y firewall |
| [[Guía para Desarrolladores]] | Arquitectura del repo, compilación y contribución |
| [[Personalización del Escritorio]] | Temas, wallpaper, terminal y atajos |

---

## ⚡ Inicio Rápido

| Dato | Valor |
|------|-------|
| **Usuario** | `nexos` |
| **Contraseña** | `nexos` |
| **Hostname** | `nexos` |
| **Escritorio** | KDE Plasma (Breeze Dark + Papirus) |
| **Base** | Debian 13 Trixie |

### Descarga
👉 [Última versión estable (Releases)](https://github.com/jpscalero/NexOS/releases)

---

## 🏗️ Arquitectura del Sistema

```
NexOS/
├── build_nexos.sh           # Script principal de compilación
├── verify_integrity.sh      # Verificación pre-build
├── config/
│   ├── package-lists/       # Listas de paquetes por categoría
│   ├── hooks/live/          # Scripts de personalización
│   ├── includes.chroot/     # Archivos inyectados al sistema
│   └── includes.binary/     # Archivos del bootloader (GRUB)
├── assets/                  # Recursos gráficos
├── docs/                    # Documentación técnica
└── .github/workflows/       # CI/CD con GitHub Actions
```

---

## 🤝 Comunidad
- 💬 [Discusiones](https://github.com/jpscalero/NexOS/discussions)
- 🐞 [Reportar Bug](https://github.com/jpscalero/NexOS/issues/new?template=bug_report.md)
- 💡 [Sugerir Idea](https://github.com/jpscalero/NexOS/issues/new?template=feature_request.md)
- 📜 [Código de Conducta](https://github.com/jpscalero/NexOS/blob/main/CODE_OF_CONDUCT.md)