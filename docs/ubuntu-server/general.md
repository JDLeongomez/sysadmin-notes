---
icon: material/server
---

# Servidor Ubuntu: general

Lo que afecta a todo el servidor, no a un servicio en particular.

## 1. Red

```bash
# IP local: 192.168.1.17

# IP pública
curl -4 icanhazip.com
```

## 2. Cloudflare Tunnel

Los servicios que se abren desde internet ([DocuSeal](docuseal.md),
[Stirling-PDF](stirling-pdf.md)) pasan por un túnel de Cloudflare: el servicio `cloudflared`
conecta el servidor con Cloudflare, así que no hay puertos abiertos en el router. Las rutas
(qué dirección lleva a qué puerto) y Cloudflare Access se configuran en el panel de Cloudflare,
no en el servidor.

```bash
# Verificar que el servicio está activo
systemctl status cloudflared --no-pager

# Ver sus registros
journalctl -u cloudflared -n 50

# Si no funciona, desinstalar y volver a instalar el servicio
sudo cloudflared service uninstall
# Copiar el comando con el token desde el panel de Cloudflare
sudo cloudflared service install <token>
```

## 3. Pantalla de login en el monitor principal

Si el login aparece en el monitor incorrecto, copiar la configuración de monitores y reiniciar:

```bash
sudo cp ~/.config/monitors.xml /var/lib/gdm3/.config/
sudo reboot
```
