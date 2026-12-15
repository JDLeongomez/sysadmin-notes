---
icon: simple/rstudioide
---

# Shiny Server & RStudio Server

![RStudio](../assets/logos/rstudio.svg){ width="64" align="right" } ![R](../assets/logos/r.svg){ width="64" align="right" }

Shiny Server publica las apps Shiny; RStudio Server da acceso a RStudio desde el navegador. Los
dos están instalados directamente en el sistema (paquetes `.deb` de Posit), no en Docker, y
usan el mismo R del sistema.

Referencias:

- Shiny Server: <https://docs.posit.co/shiny-server/>
- RStudio Server: <https://docs.posit.co/ide/server-pro/> (la mayoría aplica también a la versión libre)

## 1. Cómo está instalado

| Elemento | Shiny Server | RStudio Server |
| --- | --- | --- |
| Servicio | `shiny-server` | `rstudio-server` |
| Puerto | `3838` | `8787` |
| Configuración | `/etc/shiny-server/shiny-server.conf` | `/etc/rstudio/rserver.conf` |
| Registros | `/var/log/shiny-server/` | `journalctl -u rstudio-server` |
| Apps / archivos | `/srv/shiny-server/` | Carpeta personal de cada usuario |
| Corre como | Usuario `shiny` | El usuario que inicia sesión |

Los paquetes de R instalados como `root` quedan disponibles para los dos: Shiny Server los
necesita así, porque el usuario `shiny` no tiene biblioteca propia.

## 2. Uso diario

```bash
# Estado
systemctl status shiny-server --no-pager
systemctl status rstudio-server --no-pager

# Reiniciar (también: start, stop)
sudo systemctl restart shiny-server
sudo systemctl restart rstudio-server

# Comprobar que responden en el servidor
curl -I http://localhost:3838
curl -I http://localhost:8787
```

Hay que reiniciar Shiny Server después de cambiar `shiny-server.conf`. Para que una app tome
los cambios del código no hace falta: basta con recargarla en el navegador.

## 3. Paquetes de R

Instalar y actualizar siempre como `root`, para que Shiny Server los vea.

```bash
# Instalar un paquete (ejemplo: shiny)
sudo su - -c "R -e \"install.packages('shiny', repos='https://cran.rstudio.com/')\""

# Actualizar todos los paquetes
sudo su - -c "R -e \"update.packages(ask = FALSE, repos='https://cran.rstudio.com/')\""

# Alternativa si el anterior falla
sudo su - -c "R -e \"update.packages(oldPkgs = old.packages(), ask = FALSE, repos='https://cran.rstudio.com/')\""

# Abrir una consola de R como root (para instalar varios paquetes o probar)
sudo -i R
```

Si un paquete no compila, casi siempre falta una librería del sistema: ver
[dependencias del sistema](#62-dependencias-del-sistema).

## 4. Apps Shiny

Cada app es una carpeta dentro de `/srv/shiny-server/` y se abre en
`http://<servidor>:3838/<nombre-carpeta>/`. Casi todas son repositorios de GitHub.

```bash
cd /srv/shiny-server

# Añadir una app desde GitHub
sudo git clone https://github.com/JDLeongomez/ProbDnD

# Actualizar una app (desde su carpeta)
sudo git pull

# Actualizar todas las apps
ls | sudo xargs -I{} git -C {} pull

# Descartar los cambios locales y dejar una app igual que en GitHub (desde su carpeta)
sudo git fetch
sudo git reset --hard '@{u}'
```

Descargar una app del servidor al PC (ejecutar en el PC, no en el servidor):

```bash
scp -r jdlsvr:/srv/shiny-server/Palabras_SS ~/Palabras_SS
```

### 4.1 Apps que guardan datos

Las apps corren como el usuario `shiny`, así que solo pueden escribir en archivos o carpetas que
sean suyos:

```bash
# Un archivo
sudo chown shiny /srv/shiny-server/<app>/Data/Dominancia_Prestigio.csv

# Una carpeta completa
sudo chown -R shiny:shiny /srv/shiny-server/<app>/Data
```

Ojo: `git pull` o `git reset --hard` pueden sobrescribir esos archivos si también están en el
repositorio.

### 4.2 Cuando una app no carga

1. Revisar el registro de la app en `/var/log/shiny-server/`. Hay un archivo por cada vez que
   arranca, con el nombre de la app al principio:

    ```bash
    ls -t /var/log/shiny-server/ | head
    sudo tail -n 50 /var/log/shiny-server/<archivo>.log
    ```

2. Las causas más comunes: falta un paquete de R ([instalarlo como root](#3-paquetes-de-r)), o la
   app intenta escribir en un archivo que no es de `shiny` ([ver arriba](#41-apps-que-guardan-datos)).

Si la app termina sin error, Shiny Server borra su registro. Para conservarlos todos, añadir
`preserve_logs true;` al principio de `shiny-server.conf` y reiniciar el servicio (quitarlo
después: los registros se acumulan).

## 5. Usuarios de RStudio Server

Los usuarios de RStudio Server son los usuarios del sistema: cualquiera con cuenta en el servidor
puede entrar con su usuario y contraseña. Para crearlos, cambiar su contraseña o eliminarlos, ver
[Comandos de Linux → Usuarios y grupos](../linux/comandos.md#7-usuarios-y-grupos).

## 6. Instalación en un servidor nuevo

Las versiones de los paquetes `.deb` de abajo son las que se usaron en su momento; antes de
instalar, consultar la versión actual en la página de Posit.

### 6.1 R

```bash
sudo apt-get install r-base r-base-dev
```

### 6.2 Dependencias del sistema

Librerías que necesitan algunos paquetes de R para compilar:

```bash
sudo nala install cmake libharfbuzz-dev libfribidi-dev libxml2-dev \
  libfreetype6-dev libpng-dev libtiff5-dev libjpeg-dev \
  libcurl4-openssl-dev libfontconfig1-dev libmpfr-dev libarchive-dev \
  libmagick++-dev libpoppler-cpp-dev libgsl-dev libudunits2-dev cargo
```

### 6.3 RStudio Server

Instrucciones actualizadas: <https://posit.co/download/rstudio-server/>

```bash
sudo apt-get install gdebi-core
wget https://download2.rstudio.org/server/jammy/amd64/rstudio-server-2024.09.0-375-amd64.deb
sudo gdebi rstudio-server-2024.09.0-375-amd64.deb
```

### 6.4 Shiny Server

Instrucciones actualizadas: <https://posit.co/download/shiny-server/>

```bash
# Antes, instalar el paquete shiny como root (ver la sección 3)
sudo apt-get install gdebi-core
wget https://download3.rstudio.org/ubuntu-18.04/x86_64/shiny-server-1.5.22.1017-amd64.deb
sudo gdebi shiny-server-1.5.22.1017-amd64.deb

# Verificar que está escuchando
sudo ss -plut | grep -i shiny

# Abrir el puerto en el cortafuegos
sudo ufw allow 3838
```
