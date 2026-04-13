# 🎨 Personalización del Escritorio de NexOS

NexOS viene con un escritorio KDE Plasma cuidadosamente configurado con un tema oscuro profesional.

---

## 🖥️ Configuración Predeterminada

| Componente | Valor |
|------------|-------|
| **Entorno de escritorio** | KDE Plasma |
| **Tema global** | Breeze Dark |
| **Iconos** | Papirus-Dark |
| **Cursores** | Breeze Cursors |
| **Wallpaper** | NexOS Vanguard (personalizado) |
| **Panel** | Centrado, 44px de alto |
| **Tipografía** | Cantarell 10pt |
| **Login Manager** | SDDM con tema NexOS |

---

## 🌙 Tema Breeze Dark

NexOS usa Breeze Dark como tema global. Es el tema más refinado de KDE y reduce la fatiga visual en sesiones largas de trabajo.

### Cambiar de tema
```bash
# Abrir configuración
systemsettings5

# Ir a: Appearance → Global Theme
```

### Archivo de configuración
```
~/.config/kdeglobals
```

---

## 📁 Iconos Papirus-Dark

Papirus es un pack de iconos moderno con más de 8000 iconos SVG vectoriales.

### Cambiar pack de iconos
```bash
# Abrir configuración
systemsettings5

# Ir a: Appearance → Icons → Papirus-Dark
```

### Otros temas disponibles
- `Papirus` (claro)
- `Papirus-Dark` (oscuro, por defecto en NexOS)
- `Papirus-Light` (extra claro)

---

## 🖼️ Wallpaper

### Cambiar el wallpaper
1. Click derecho en el escritorio → **Configure Desktop and Wallpaper**
2. Selecciona la imagen que prefieras
3. O usa la terminal:
```bash
# Ubicación del wallpaper por defecto
/usr/share/wallpapers/nexos/wallpaper.png
```

---

## 🖥️ Terminal (Konsole)

NexOS incluye Konsole preconfigurado con un perfil personalizado.

### Características del Terminal
- **Banner ASCII** de NexOS al iniciar
- **Prompt personalizado** con colores azul/cyan
- **Fastfetch** muestra info del sistema al abrir
- **Aliases útiles**: `ll`, `la`, `update-nexos`

### El Prompt PS1
```
[nexos@nexos:~/directorio]$
```
Colores: usuario en blanco, host en blanco, directorio en cyan, corchetes en azul.

### Aliases Disponibles
| Alias | Comando real |
|-------|-------------|
| `ll` | `ls -alF` |
| `la` | `ls -A` |
| `l` | `ls -CF` |
| `update-nexos` | `sudo apt update && sudo apt upgrade` |

### Personalizar el prompt
Edita `~/.bashrc` y modifica la variable `PS1`.

---

## 🔐 Pantalla de Login (SDDM)

NexOS crea un tema SDDM personalizado basado en el tema Debian Plasma, renombrado como `nexos-plasma`.

### Características
- Logo de NexOS en la pantalla de login
- Wallpaper NexOS como fondo
- Nombre del sistema: "NexOS" en lugar de "Debian"

### Archivo de configuración
```
/etc/sddm.conf.d/nexos.conf
```

---

## ⌨️ Atajos de Teclado Útiles (KDE Plasma)

| Atajo | Acción |
|-------|--------|
| `Meta` | Abrir menú de aplicaciones |
| `Meta + E` | Abrir Dolphin (archivos) |
| `Meta + L` | Bloquear pantalla |
| `Ctrl + Alt + T` | Abrir terminal (si configurado) |
| `Alt + Tab` | Cambiar ventanas |
| `Alt + F2` | KRunner (lanzador rápido) |
| `Meta + Tab` | Cambiar escritorios virtuales |