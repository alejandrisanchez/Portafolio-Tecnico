# Proyecto 01 — Laboratorio de Administración Linux

## 1. Objetivo
Configurar, asegurar y documentar un entorno Linux nativo completo con gestión de usuarios y permisos, acceso remoto seguro, firewall, servidor web, resolución DNS y copias de seguridad automatizadas.

## 2. Problema que buscabas resolver
Centralizar y estandarizar la configuración base de un servidor Linux para simular un entorno real de soporte e infraestructura de TI, evitando configuraciones manuales sin respaldo ni trazabilidad.

## 3. Arquitectura utilizada
- **Entorno:** Linux Mint 22.3 Xfce (64-bit) / Servidor Linux nativo.
- **Servicios:** OpenSSH, UFW, Apache2 (puerto 80 nativo), DNS (BIND9 o `/etc/hosts` local), cron + tar/rsync para backups.
- **Nota de compatibilidad:** Este laboratorio usa Apache2 de forma nativa en el puerto 80 (a diferencia del Proyecto 02, que despliega Apache en Docker).

## 4. Tecnologías
- Linux (Bash)
- OpenSSH
- UFW (Uncomplicated Firewall)
- Apache2
- DNS
- Git & GitHub

## 5. Procedimiento de instalación

### 5.1 Usuarios y permisos
*(Pendiente de documentar)*

### 5.2 SSH
*(Pendiente de documentar)*

### 5.3 Firewall (UFW)
*(Pendiente de documentar)*

### 5.4 Apache
*(Pendiente de documentar)*

### 5.5 DNS
*(Pendiente de documentar)*

### 5.6 Backups
*(Pendiente de documentar)*

## 6. Problemas encontrados y soluciones
| Problema / Error | Causa | Solución aplicada |
| :--- | :--- | :--- |
| *(Pendiente de completar)* | | |

## 7. Capturas de pantalla y resultados
*(Guardar las capturas en `capturas/` y enlazarlas aquí)*

## Evidencia de cierre (Módulo 5.6 — Backups)
- Respaldo verificado en `/var/backups/proyecto01/lab-linux-YYYY-MM-DD.tar.gz`.
- Captura: ![Validación de backups](capturas/06-backups-validacion.png)
