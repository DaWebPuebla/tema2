# Instalación de Docker

Antes de comenzar, necesitamos instalar Docker en nuestro sistema. Docker es compatible con varios sistemas operativos, incluyendo Windows, macOS y Linux. A continuación, se describen los pasos para instalar Docker en cada uno de estos sistemas operativos.

## Instalación en Windows

Para instalar Docker en Windows necesitarás tener instalado el WSL 2 (Windows Subsystem for Linux) y habilitar la virtualización en la BIOS de tu equipo. Una vez que hayas cumplido con estos requisitos, sigue estos pasos:

1. Descarga el instalador de Docker Desktop para Windows desde el sitio web oficial de Docker: [https://www.docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop)
2. Ejecuta el instalador y sigue las instrucciones en pantalla para completar la instalación.
3. Una vez que la instalación haya finalizado, reinicia tu equipo si es necesario.
4. Abre Docker Desktop desde el menú de inicio y verifica que se esté ejecutando correctamente. Deberías ver el icono de Docker en la bandeja del sistema.

## Instalación en macOS

Para instalar Docker en macOS, sigue estos pasos:

1. Descarga el instalador de Docker Desktop para macOS desde el sitio web oficial de Docker: [https://www.docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop)
2. Abre el archivo DMG descargado y arrastra el icono de Docker a la carpeta de Aplicaciones.
3. Abre Docker desde la carpeta de Aplicaciones y sigue las instrucciones en pantalla para completar la instalación.
4. Una vez que la instalación haya finalizado, verifica que Docker se esté ejecutando correctamente. Deberías ver el icono de Docker en la barra de menús.

## Instalación en Linux

Para instalar Docker en Linux, los pasos pueden variar según la distribución que estés utilizando. A continuación, se describen los pasos para instalar Docker en Ubuntu:

1. Abre una terminal y actualiza la lista de paquetes:
```bash
sudo apt update
```
2. Instala los paquetes necesarios para permitir que apt utilice repositorios a través de HTTPS:
```bash
sudo apt install apt-transport-https ca-certificates curl software-properties-common
```
3. Añade la clave GPG oficial de Docker:
```bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```
4. Añade el repositorio de Docker a las fuentes de APT:
```bash
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
```
5. Actualiza la lista de paquetes nuevamente:
```bash
sudo apt update
```
6. Asegúrate de que estás instalando Docker desde el repositorio de Docker en lugar del repositorio predeterminado de Ubuntu:
```bash
apt-cache policy docker-ce
```
7. Instala Docker:
```bash
sudo apt install docker-ce
```
8. Verifica que Docker se haya instalado correctamente ejecutando el siguiente comando:
```bash
sudo systemctl status docker
```

!!! info

    Si deseas ejecutar Docker sin necesidad de utilizar `sudo`, puedes añadir tu usuario al grupo `docker` con el siguiente comando:
    ```bash
    sudo usermod -aG docker ${USER}
    ```
    Luego, cierra la sesión y vuelve a iniciarla para que los cambios surtan efecto.

