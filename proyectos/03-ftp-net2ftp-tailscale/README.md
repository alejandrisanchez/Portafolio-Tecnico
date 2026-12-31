# Proyecto 03 — Servidor FTP (vsftpd), net2ftp y VPN Tailscale

## 1. Objetivo
Desplegar y documentar un servidor FTP (`vsftpd`) con cliente web (`net2ftp` v2.8.0) en Docker Compose y acceso remoto cifrado mediante Tailscale, sin exponer puertos directamente a Internet.

## 2. Problema que buscabas resolver
Permitir transferencias de archivos desde dispositivos móviles hacia Linux Mint sin abrir puertos FTP en texto plano a Internet ni colisionar con el puerto `80`, `8080` (`nexotech_apache`) o `5678` (`n8n`).

## 3. Arquitectura utilizada
- Host: Linux Mint 22.3 Xfce con Tailscale (`100.106.138.97`) y Docker Compose en `~/proyecto-ftp-net2ftp`.
- `ftp_vsftpd` (`fauria/vsftpd`): puerto `21/tcp` y pasivo `21100-21110/tcp`, volumen `./ftp-data:/home/vsftpd`.
- `ftp_net2ftp` (`php:8.2-apache` + `net2ftp` v2.8.0): puerto `8085:80`, volumen `./net2ftp:/var/www/html`.

## 4. Tecnologías
- Docker Engine & Docker Compose
- `fauria/vsftpd`, `php:8.2-apache`, `net2ftp` v2.8.0
- Tailscale VPN (WireGuard)

## 5. Procedimiento de instalación
1. Verificar conectividad en Tailscale (`tailscale status`) y estructura en `~/proyecto-ftp-net2ftp`.
2. Levantar el stack con `docker compose up -d` y comprobar estado con `docker compose ps`.
3. Copiar `docker-compose.yml` y evidencias en `~/portafolio-tecnico/proyectos/03-ftp-net2ftp-tailscale/`.

## 6. Problemas encontrados y soluciones
- `docker compose ps` no mostraba contenedores al iniciar la revisión: con `docker ps -a` se detectó que `ftp_net2ftp` estaba en `Exited (0)` y `ftp_vsftpd` en `Exited (137)`. Se resolvió levantando el stack con `docker compose up -d`.

## 7. Capturas de pantalla y resultados
- Contenedores `ftp_vsftpd` (`21/tcp`, `21100-21110/tcp`) y `ftp_net2ftp` (`8085->80/tcp`) validados en estado `Up`.
- Acceso vía Tailscale (`http://100.106.138.97:8085`).
- Evidencia visual guardada en `capturas/01-ftp-net2ftp-up.png`.
