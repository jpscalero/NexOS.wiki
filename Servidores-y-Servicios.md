# Servidores y Servicios en NexOS

A diferencia de otras distribuciones de seguridad, NexOS está optimizado para funcionar también como un servidor ligero y seguro.

## 🌐 Servicios Integrados
- **SSH (OpenSSH)**: Configurado para acceso remoto seguro. Puedes activarlo con:
  `sudo systemctl enable --now ssh`
- **Nginx**: Servidor web rápido y eficiente. Pre-configurado para servir contenido en `/var/www/html`.
- **MariaDB**: Un motor de base de datos relacional robusto.

## 🛡️ Seguridad y Firewall
NexOS incluye **UFW** (Uncomplicated Firewall) para gestionar el tráfico de red de forma sencilla.

**Configuración por defecto:**
- Denegar todo el tráfico entrante.
- Permitir todo el tráfico saliente.
- Puertos abiertos explícitamente: 22 (SSH), 80 (HTTP), 443 (HTTPS).

**Comandos útiles:**
- Ver estado: `sudo ufw status`
- Permitir nuevo puerto: `sudo ufw allow 8080`

## ⚙️ Gestión de Servicios
Para gestionar cualquier servicio en NexOS, usa los comandos estándar de `systemctl`:
- Iniciar: `sudo systemctl start <nombre>`
- Detener: `sudo systemctl stop <nombre>`
- Habilitar en cada inicio: `sudo systemctl enable <nombre>`