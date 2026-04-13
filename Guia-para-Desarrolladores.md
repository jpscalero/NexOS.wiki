# 👨💻 Guía para Desarrolladores de NexOS

Esta guía te enseña a compilar, modificar y contribuir al proyecto NexOS.

---

## 🏗️ Arquitectura del Repositorio

```
NexOS/
├── build_nexos.sh              # Script maestro de compilación
├── verify_integrity.sh         # Verificación pre-build (v2.0)
├── config/
│   ├── package-lists/
│   │   ├── desktop.list.chroot     # KDE, xorg, firmware
│   │   ├── general.list.chroot     # Firefox, Python, ffmpeg
│   │   ├── server.list.chroot      # Nginx, MariaDB, SSH, UFW
│   │   └── pentesting.list.chroot  # Nmap, Wireshark, Hydra...
│   ├── hooks/live/
│   │   ├── 00-system-branding.chroot   # os-release, motd, hostname
│   │   ├── 01-metasploit.chroot        # Instalación Metasploit
│   │   ├── 02-user-setup.chroot        # Usuario nexos, sudo, grupos
│   │   ├── 03-service-config.chroot    # SSH banner, servicios, UFW
│   │   ├── 04-kde-custom.chroot        # SDDM tema, wallpaper, KDE
│   │   └── 99-cleanup.chroot           # Limpieza de caché y locales
│   ├── includes.chroot/
│   │   ├── etc/hostname
│   │   ├── etc/hosts
│   │   ├── etc/ssh/nexos-banner        # Banner legal SSH
│   │   └── etc/skel/                   # Perfil de usuario
│   │       ├── .bashrc                 # Prompt y banner
│   │       ├── .bash_profile           # Login shell
│   │       └── .config/               # KDE, Konsole, wallpaper
│   ```
NexOS/
├── build_nexos.sh              # Script maestro de compilación
├── verify_integrity.sh         # Verificación pre-build (v2.0)
├── config/
│   ├── package-lists/
│   │   ├── desktop.list.chroot     # KDE, xorg, firmware
│   │   ├── general.list.chroot     # Firefox, Python, ffmpeg
│   │   ├── server.list.chroot      # Nginx, MariaDB, SSH, UFW
│   │   └── pentesting.list.chroot  # Nmap, Wireshark, Hydra...
│   ├── hooks/live/
│   │   ├── 00-system-branding.chroot   # os-release, motd, hostname
│   │   ├── 01-metasploit.chroot        # Instalación Metasploit
│   │   ├── 02-user-setup.chroot        # Usuario nexos, sudo, grupos
│   │   ├── 03-service-config.chroot    # SSH banner, servicios, UFW
│   │   ├── 04-kde-custom.chroot        # SDDM tema, wallpaper, KDE
│   │   └── 99-cleanup.chroot           # Limpieza de caché y locales
│   ├── includes.chroot/
│   │   ├── etc/hostname
│   │   ├── etc/hosts
│   │   ├── etc/ssh/nexos-banner        # Banner legal SSH
│   │   └── etc/skel/                   # Perfil de usuario
│   │       ├── .bashrc                 # Prompt y banner
│   │       ├── .bash_profile           # Login shell
│   │       └── .config/               # KDE, Konsole, wallpaper
│   └── includes.binary/
│       └── boot/grub/
│           ├── grub.cfg                # Menú de arranque
│           └── splash.png              # Fondo GRUB
├── assets/wallpaper.png
├── docs/
│   ├── ARCHITECTURE.md
│   ├── BUILD_GUIDE.md
│   └── img/
└── .github/workflows/build_nexos.yml   # CI/CD
```

---

## 🔧 Compilación Local

### Requisitos
- **SO**: Debian 13 (Trixie) o Ubuntu 24.04+
- **RAM**: Mínimo 4 GB
- **Disco**: 20 GB libres
- **Permisos**: Root (sudo)

### Pasos
```bash
# 1. Clonar el repositorio
git clone https://github.com/jpscalero/NexOS.git
cd NexOS

# 2. Verificar integridad
sudo ./verify_integrity.sh

# 3. Compilar (20-45 minutos)
sudo ./build_nexos.sh

# 4. El resultado será: nexos-v1-amd64.iso
```

---

## 📦 Cómo Añadir un Paquete Nuevo

### Paquete estándar de Debian
Añádelo a la lista correspondiente:
```bash
# Para herramientas de pentesting:
echo "nombre-del-paquete" >> config/package-lists/pentesting.list.chroot

# Para software general:
echo "nombre-del-paquete" >> config/package-lists/general.list.chroot
```

### Paquete que requiere instalación especial
Crea un nuevo hook en `config/hooks/live/`:
```bash
#!/bin/bash
set -e
echo "Instalando mi-herramienta..."
# Tu lógica de instalación aquí
echo "Instalación completa."
```
Nombres deben seguir el formato: `XX-nombre.chroot` (XX = prioridad numérica).

---

## 🪝 Cómo Funcionan los Hooks

Los hooks son scripts que se ejecutan **dentro del chroot** durante la compilación, en orden numérico:

| Orden | Hook | Función |
|-------|------|---------|
| 00 | system-branding | Identidad del SO |
| 01 | metasploit | Instalación Metasploit |
| 02 | user-setup | Crear usuario y grupos |
| 03 | service-config | SSH, Nginx, MariaDB, UFW |
| 04 | kde-custom | Tema SDDM y KDE |
| 99 | cleanup | Limpieza final |

### Reglas Importantes
- Siempre usar `set -e` al inicio
- Siempre usar `#!/bin/bash` como shebang
- No intentar `systemctl start` (no funciona en chroot)
- Sí se puede usar `systemctl enable`

---

## 🔀 Cómo Contribuir (Pull Request)

1. **Fork** del repositorio
2. Crea una rama descriptiva: `git checkout -b feature/mi-mejora`
3. Haz tus cambios y commitea: `git commit -m "feat: descripción"`
4. Push: `git push origin feature/mi-mejora`
5. Abre **Pull Request** en GitHub usando nuestra plantilla

### Convención de Commits
| Prefijo | Uso |
|---------|-----|
| `feat:` | Nueva funcionalidad |
| `fix:` | Corrección de bug |
| `docs:` | Cambios en documentación |
| `chore:` | Tareas de mantenimiento |

---

## 🤖 CI/CD con GitHub Actions

Cada push a `main` dispara automáticamente:
1. **Verificación de integridad** (`verify_integrity.sh`)
2. **Compilación de la ISO** (`build_nexos.sh`)
3. **Subida del artefacto** (ISO disponible en Actions)

Al crear un **Tag** (`v*`), además se crea un **Release** público con la ISO adjunta.