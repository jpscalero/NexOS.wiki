# 🌐 Servidores y Servicios de NexOS

NexOS incluye un stack de servidor completo preinstalado y preconfigurado para desarrollo, pruebas y aprendizaje.

---

## 📊 Servicios Incluidos

| Servicio | Puerto | Estado por defecto | Descripción |
|----------|--------|-------------------|-------------|
| **SSH** | 22 | Habilitado | Acceso remoto seguro |
| **Nginx** | 80/443 | Habilitado | Servidor web de alto rendimiento |
| **MariaDB** | 3306 | Habilitado | Base de datos relacional |
| **UFW** | — | Pre-configurado | Firewall (activar manualmente) |
| **Fail2ban** | — | Instalado | Protección contra fuerza bruta |

---

## 🔐 SSH (Secure Shell)

### Conectarse a NexOS por SSH
```bash
ssh nexos@IP_DE_TU_MAQUINA
```

### Banner de Seguridad
NexOS muestra un **banner de advertencia legal** a cada conexión SSH entrante. Este banner se encuentra en `/etc/ssh/nexos-banner` y está activado en `/etc/ssh/sshd_config`.

### Gestión del Servicio
```bash
sudo systemctl status ssh    # Ver estado
sudo systemctl restart ssh   # Reiniciar
sudo systemctl stop ssh      # Detener
```

### Seguridad Recomendada (Post-instalación)
```bash
# Desactivar login por contraseña (usar claves SSH)
sudo sed -i 's/#PasswordAuthentication yes/PasswordAuthentication no/' /etc/ssh/sshd_config
sudo systemctl restart ssh
```

---

## 🌍 Nginx (Servidor Web)

### Verificar que funciona
```bash
curl http://localhost    # Debería devolver HTML
```

### Archivos Importantes
| Ruta | Descripción |
|------|-------------|
| `/etc/nginx/nginx.conf` | Configuración principal |
| `/etc/nginx/sites-available/` | Sitios disponibles |
| `/etc/nginx/sites-enabled/` | Sitios activos (symlinks) |
| `/var/www/html/` | Raíz web por defecto |

### Crear un Nuevo Sitio Web
```bash
# 1. Crear directorio
sudo mkdir -p /var/www/miproyecto

# 2. Crear configuración del sitio
sudo nano /etc/nginx/sites-available/miproyecto

# 3. Contenido del archivo:
# server {
#     listen 80;
#     server_name miproyecto.local;
#     root /var/www/miproyecto;
#     index index.html;
# }

# 4. Activar el sitio
sudo ln -s /etc/nginx/sites-available/miproyecto /etc/nginx/sites-enabled/
sudo nginx -t          # Verificar configuración
sudo systemctl reload nginx
```

---

## 🗄️ MariaDB (Base de Datos)

### Acceso Inicial
```bash
sudo mariadb    # Acceso root directo
```

### Comandos Básicos
```sql
-- Ver bases de datos
SHOW DATABASES;

-- Crear una base de datos
CREATE DATABASE miproyecto;

-- Crear un usuario
CREATE USER 'developer'@'localhost' IDENTIFIED BY 'password123';
GRANT ALL PRIVILEGES ON miproyecto.* TO 'developer'@'localhost';
FLUSH PRIVILEGES;

-- Ver tablas
USE miproyecto;
SHOW TABLES;
```

### Asegurar la Instalación
```bash
sudo mariadb-secure-installation
```

---

## 🛡️ UFW (Firewall)

NexOS viene con las reglas de UFW **pre-configuradas** pero **no activadas** (porque la activación requiere acceso al kernel).

### Activar el Firewall
```bash
sudo ufw --force enable
sudo ufw status verbose
```

### Reglas Pre-configuradas
| Regla | Descripción |
|-------|-------------|
| `allow ssh` | Puerto 22 abierto |
| `allow http` | Puerto 80 abierto |
| `allow https` | Puerto 443 abierto |
| `deny incoming` | Todo lo demás bloqueado |
| `allow outgoing` | Tráfico saliente permitido |

### Gestión de Reglas
```bash
sudo ufw allow 3306    # Permitir MySQL
sudo ufw deny 8080     # Bloquear puerto
sudo ufw delete allow 3306  # Eliminar regla
```

---

## 🚨 Fail2ban

Protección automática contra ataques de fuerza bruta.
```bash
sudo systemctl enable fail2ban
sudo systemctl start fail2ban
sudo fail2ban-client status    # Ver estado
sudo fail2ban-client status sshd  # Ver IPs bloqueadas
```