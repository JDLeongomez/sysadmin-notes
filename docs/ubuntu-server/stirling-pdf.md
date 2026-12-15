---
icon: material/file-pdf-box
---

# Stirling-PDF

Herramienta web para trabajar con PDF (unir, dividir, convertir, OCR, firmar, etc.), alojada en
el servidor Ubuntu. Corre en un contenedor de Docker.

Referencia: <https://docs.stirlingpdf.com>

## 1. Cómo está instalado

```text
Navegador → Cloudflare Access (código por email) → Cloudflare (HTTPS) → cloudflared (servidor)
         → localhost:8080 → contenedor stirling-pdf (puerto 8080) → login propio de Stirling-PDF
```

| Elemento | Detalle |
| --- | --- |
| Método | Docker, con `docker-compose` 1.29 (con guion) |
| Imagen | `stirlingtools/stirling-pdf:latest` |
| Contenedor | `stirling-pdf` |
| Carpeta | `~/docker/stirling-pdf` (`docker-compose.yml` y datos) |
| Datos | `stirling-data/`: idiomas de OCR (`tessdata`), configuración, registros y *pipelines* |
| Puerto | `127.0.0.1:8080`: no se puede abrir desde la red local, solo por el túnel |
| HTTPS | Lo pone Cloudflare; no hay certificados ni puertos abiertos en el router |
| Arranque | Automático con el servidor (`restart: unless-stopped`) |

Variables de entorno del `docker-compose.yml`:

| Variable | Valor | Efecto |
| --- | --- | --- |
| `SECURITY_ENABLELOGIN` | `true` | Activa el login propio de Stirling-PDF |
| `DISABLE_ADDITIONAL_FEATURES` | `false` | Mantiene activas las funciones adicionales |
| `LANGS` | `es_ES` | Idioma de la interfaz |

La dirección pública se consulta en el panel de Cloudflare, en las rutas del túnel. Para revisar
el servicio `cloudflared`, ver
[Cloudflare Tunnel](general.md#2-cloudflare-tunnel).

!!! info "Dos capas de acceso"
    Desde internet, primero hay que pasar **Cloudflare Access**, que envía un código al email
    (solo mi email está autorizado), y después el **login propio** de Stirling-PDF.

    Cloudflare Access está bien aquí, pero **no** debe ponerse en [DocuSeal](docuseal.md).

!!! warning "Los datos están en `stirling-data/`"
    El contenedor es desechable: se puede borrar y recrear sin perder nada, siempre que se
    conserve esa carpeta.

## 2. Uso diario

```bash
cd ~/docker/stirling-pdf

# Iniciar
docker-compose up -d

# Reiniciar (sin actualizar)
docker-compose restart

# Apagar
docker-compose down

# Verificar que está corriendo
docker ps --filter name=stirling-pdf

# Ver los registros en vivo (salir con Ctrl+C)
docker logs -f stirling-pdf

# Comprobar que responde en el servidor, sin pasar por Cloudflare
curl -I http://localhost:8080
```

Si responde en `localhost:8080` pero no desde el navegador, el problema está en el túnel o en
Cloudflare Access.

## 3. Copia de seguridad

```bash
cd ~/docker/stirling-pdf
docker-compose stop
sudo tar -czf ~/stirling-pdf-$(date +%F).tar.gz -C ~/docker stirling-pdf
docker-compose up -d
```

## 4. Actualizar

No se actualiza solo: `latest` solo se descarga al ejecutar `pull`. El orden importa:
`pull` → `down` → `up`; no recrear el contenedor sin hacer `down` antes.

```bash
cd ~/docker/stirling-pdf
docker-compose pull
docker-compose down
docker-compose up -d
```

!!! warning "`latest` puede traer una versión mayor"
    Cada `pull` puede saltar a una versión mayor nueva. Si algo se rompe después de actualizar,
    revisar el [changelog de Stirling-PDF](https://github.com/Stirling-Tools/Stirling-PDF/releases).

## 5. Mover a otro equipo

1. Detener el contenedor con `docker-compose stop`.
2. Copiar la carpeta `~/docker/stirling-pdf` completa al equipo nuevo.
3. Ejecutar allí `docker-compose up -d`, desde esa carpeta.
4. Hacer que la ruta de Cloudflare (y la aplicación de Cloudflare Access) lleguen al equipo nuevo.
