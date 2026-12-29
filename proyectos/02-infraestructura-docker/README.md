# Proyecto 02 — Infraestructura Docker (Apache httpd:2.4)

## 1. Objetivo
Desplegar y documentar un servidor web Apache (`httpd:2.4`) en Docker Compose sobre el puerto `8080`, sincronizado con GitHub y aislado de otros servicios del laboratorio.

## 2. Problema que buscabas resolver
Evitar conflictos con el Apache2 nativo del puerto `80` (Proyecto 01) y con `n8n` en el `5678`, manteniendo un entorno reproducible y fácil de levantar/detener.

## 3. Arquitectura utilizada
- Host: Linux Mint 22.3 Xfce con motor Docker (`dockerd`).
- Orquestación: `docker-compose.yml` en `~/proyecto-apache-github` mapeando `8080:80` y volumen `web/`.
- Integración con portafolio: copia de `docker-compose.yml` y evidencias en `proyectos/02-infraestructura-docker/`.

## 4. Tecnologías
- Docker Engine & Docker Compose
- Imagen oficial `httpd:2.4`
- Git / GitHub (`servidor-apache-en-doker` y `portafolio-tecnico`)
- `curl`

## 5. Procedimiento de instalación
1. Entrar a `~/proyecto-apache-github` y verificar `docker-compose.yml`.
2. Levantar el servicio con `docker compose up -d`.
3. Comprobar estado con `docker compose ps` y respuesta HTTP con `curl -I http://localhost:8080`.
4. Copiar `docker-compose.yml` a `~/portafolio-tecnico/proyectos/02-infraestructura-docker/`.

## 6. Problemas encontrados y soluciones
- `curl: (7) Failed to connect to localhost port 8080`: el contenedor estaba detenido al iniciar la sesión; se resolvió levantando el stack con `docker compose up -d`.
- `no configuration file provided: not found`: se ejecutó `docker compose` desde `~/portafolio-tecnico` en lugar de `~/proyecto-apache-github`.
- `curl: (2) no URL specified`: se ejecutó `curl -I` sin indicar `http://localhost:8080`.

## 7. Capturas de pantalla y resultados
- Contenedor `nexotech_apache` (`httpd:2.4`) validado en estado `Up 15 minutes` mapeando `0.0.0.0:8080->80/tcp` y `[::]:8080->80/tcp`.
- Respuesta HTTP validada con `HTTP/1.1 200 OK` (`Apache/2.4.71 (Unix)`).
- Evidencia guardada en `capturas/Captura de pantalla_2026-12-29_15-15-38.png`.
