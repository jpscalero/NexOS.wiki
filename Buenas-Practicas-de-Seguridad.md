# Buenas Prácticas de Seguridad en NexOS

NexOS es una herramienta potente, pero la seguridad final depende de cómo la utilices. Aquí tienes algunas recomendaciones críticas:

## 🔐 Gestión de Credenciales
- **Cambia la contraseña por defecto**: El usuario `nexos` tiene la contraseña `nexos`. Cámbiala inmediatamente usando el comando `passwd`.
- **Usa SSH con llaves**: Si vas a acceder de forma remota, configura autenticación basada en llaves públicas y deshabilita el acceso por contraseña.

## 🛡️ Firewall y Red
- **Mantén UFW activo**: Por defecto, NexOS bloquea todas las conexiones entrantes excepto las necesarias. No abras puertos innecesarios.
- **Segmentación**: No utilices NexOS en redes críticas sin aislamiento adecuado.

## 🔄 Actualizaciones
- **Actualiza regularmente**: Ejecuta `sudo nexos-update` o `sudo apt update && sudo apt full-upgrade` para recibir parches de seguridad.

## 🚀 Uso Responsable
- **Ética**: NexOS está diseñado para aprendizaje y auditorías autorizadas. El uso de estas herramientas para actividades no autorizadas es ilegal y poco ético.