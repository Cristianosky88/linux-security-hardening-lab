# linux-security-hardening-lab
Laboratorio práctico de hardening y auditoría en Linux (Ubuntu Server): gestión de identidades y PAM, sandboxing de servicios en systemd, permisos/ACLs/SUID, perfiles AppArmor y scripts de auditoría en Bash.

# Lab 01 — Auditoría de Terminales, TTYs y Sesiones SSH en Linux

## Objetivo
Identificar y diferenciar sesiones activas simultáneas de múltiples usuarios en Ubuntu (interfaz gráfica, consola virtual local y conexión remota SSH) utilizando herramientas nativas de administración.

## Entorno utilizado
- **SO:** Ubuntu Linux
- **Servicios:** `openssh-server`
- **Usuarios de prueba:** usuario principal, `user2`, `user3`

## Pasos realizados
1. **Creación de usuarios de prueba:**
   ```bash
   sudo adduser user2
   sudo adduser user3
