---
icon: material/file-sign
---

# DocuSeal

Plataforma de firma electrónica de documentos, alojada en el servidor Ubuntu. Corre en un solo
contenedor de Docker que incluye todo lo que necesita; no instala nada más en el sistema.

Referencia: <https://www.docuseal.com/docs>

## 1. Cómo está instalado

```text
Navegador → Cloudflare (HTTPS) → cloudflared (servidor) → localhost:3001 → contenedor docuseal (puerto 3000)
```

| Elemento | Detalle |
| --- | --- |
| Método | Docker, con `docker-compose` 1.29 (con guion) |
| Imagen | `docuseal/docuseal:latest` (3.4.2 al instalar, 2026-12-13) |
| Contenedor | Uno solo, `docuseal`; incluye la aplicación web, Redis y las tareas en segundo plano |
| Carpeta | `~/docker/docuseal` (`docker-compose.yml` y datos) |
| Datos | `docuseal-data/`, montada como `/data` en el contenedor |
| Base de datos | SQLite (no necesita un servidor aparte) |
| Puerto | `127.0.0.1:3001`: no se puede abrir desde la red local, solo por el túnel |
| HTTPS | Lo pone Cloudflare; no hay certificados ni puertos abiertos en el router |
| Arranque | Automático con el servidor (`restart: unless-stopped`) |

La dirección pública se consulta en el panel de Cloudflare, en las rutas del túnel. Para revisar
el servicio `cloudflared`, ver
[Cloudflare Tunnel](general.md#2-cloudflare-tunnel).

!!! danger "No poner Cloudflare Access en DocuSeal"
    A diferencia de [Stirling-PDF](stirling-pdf.md), DocuSeal **no** debe ir detrás de
    Cloudflare Access: las personas que firman abren los enlaces que reciben por email sin tener
    cuenta, y Access les bloquearía el paso. La protección la da el login propio de DocuSeal.

!!! warning "Los datos están en `docuseal-data/`"
    El contenedor es desechable: se puede borrar y recrear sin perder nada, siempre que se
    conserve esa carpeta.

## 2. Uso diario

```bash
cd ~/docker/docuseal

# Iniciar
docker-compose up -d

# Detener
docker-compose stop

# Reiniciar
docker-compose restart

# Verificar que está corriendo
docker ps --filter name=docuseal

# Ver los registros en vivo (salir con Ctrl+C)
docker-compose logs -f --tail=100

# Comprobar que responde en el servidor, sin pasar por Cloudflare
curl -I http://localhost:3001
```

Si responde en `localhost:3001` pero no desde el navegador, el problema está en el túnel.

## 3. Copia de seguridad

Detener el contenedor antes de copiar, para que la base de datos SQLite quede consistente.

```bash
cd ~/docker/docuseal
docker-compose stop
sudo tar -czf ~/docuseal-$(date +%F).tar.gz -C ~/docker docuseal
docker-compose up -d
```

El archivo contiene documentos firmados y datos personales: guardarlo en un lugar privado.

## 4. Actualizar

No se actualiza solo: `latest` solo se descarga al ejecutar `pull`. Hacer antes una
[copia de seguridad](#3-copia-de-seguridad).

```bash
cd ~/docker/docuseal
docker-compose pull
docker-compose down
docker-compose up -d
```

## 5. Mover a otro equipo

1. Detener el contenedor con `docker-compose stop`.
2. Copiar la carpeta `~/docker/docuseal` completa al equipo nuevo.
3. Ejecutar allí `docker-compose up -d`, desde esa carpeta.
4. Hacer que la ruta de Cloudflare llegue al equipo nuevo.
