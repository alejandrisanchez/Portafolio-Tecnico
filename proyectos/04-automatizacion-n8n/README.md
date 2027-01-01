# Proyecto 04 — Automatización de Flujos con n8n (Puerto 5678)

## 1. Objetivo
Desplegar, validar y documentar una instancia local de `n8n` en Docker Compose sobre el puerto `5678` para automatizar tareas y flujos de trabajo (incluyendo manejo de archivos locales), integrándola bajo la plantilla estándar de 7 puntos en `portafolio-tecnico`.

## 2. Problema que buscabas resolver
Centralizar automatizaciones en un entorno autohospedado y liviano en Linux Mint Xfce (4 GB de RAM) sin depender de servicios externos pagos ni colisionar con el puerto `80` (Apache2 nativo), `8080` (`nexotech_apache`) o los puertos del stack FTP (`21`, `21100-21110`, `8085`).

## 3. Arquitectura utilizada
- Host: Linux Mint 22.3 Xfce (64-bit) con Docker Engine y Docker Compose.
- Servicio: contenedor `n8n` (`docker.n8n.io/n8nio/n8n:latest`) exponiendo `0.0.0.0:5678->5678/tcp` y `[::]:5678->5678/tcp`.
- Persistencia y soporte: directorio de orquestación `~/n8n-docker/` (con `docker-compose.yml` y respaldos `.backup-*`), directorio de archivos `~/n8n-files/`, y documentación en `proyectos/04-automatizacion-n8n/`.

## 4. Tecnologías
- Docker Engine & Docker Compose
- `n8n` (`docker.n8n.io/n8nio/n8n:latest`)
- Linux Mint 22.3 Xfce (Bash), `curl`
- Git y GitHub (`alejandrisanchez/portafolio-tecnico`)

## 5. Procedimiento de instalación
1. Verificar el estado del contenedor con `docker ps --filter "name=n8n"`.
2. Validar la respuesta HTTP en `http://localhost:5678` mediante `curl -I`.
3. Revisar los directorios locales `~/n8n-docker/` y `~/n8n-files/`.
4. Crear `~/portafolio-tecnico/proyectos/04-automatizacion-n8n/capturas/`, copiar `docker-compose.yml` y documentar este `README.md`.

## 6. Problemas encontrados y soluciones
- Sin incidencias críticas durante la validación: el contenedor `n8n` permaneció en estado `Up` respondiendo `HTTP/1.1 200 OK` en el puerto `5678`.
- Precaución aplicada: no se subieron archivos personales de `~/n8n-files/` ni posibles credenciales sensibles al repositorio público.

## 7. Capturas de pantalla y resultados
- Contenedor `n8n` (`56c710954ad5`, `docker.n8n.io/n8nio/n8n:latest`) validado en estado `Up 19 hours` mapeando `5678->5678/tcp`.
- Respuesta HTTP confirmada: `HTTP/1.1 200 OK` en `http://localhost:5678`.
- Configuración copiada en `proyectos/04-automatizacion-n8n/docker-compose.yml` (respaldos previos conservados en `~/n8n-docker/`).
- Evidencia visual guardada en `capturas/n8n.png` (95K).
