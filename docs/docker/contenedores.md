# Contenedores

Como hemos podido ver en la sección anterior, los contenedores son una forma de empaquetar y ejecutar aplicaciones de manera aislada y consistente. En esta sección, profundizaremos en el concepto de contenedores y cómo funcionan en el ecosistema de Docker.

## ¿Qué es un contenedor?

Un contenedor es una unidad de software que empaqueta una aplicación y todas sus dependencias, incluyendo bibliotecas, configuraciones y archivos necesarios para su ejecución. A diferencia de las máquinas virtuales, los contenedores comparten el mismo sistema operativo subyacente, lo que los hace más ligeros y rápidos de iniciar.

Un contenedor se ejecuta en un entorno aislado, lo que significa que no interfiere con otras aplicaciones o contenedores en el mismo sistema. Esto permite que los desarrolladores y administradores de sistemas puedan ejecutar múltiples contenedores en el mismo host sin conflictos.

La configuración de un contenedor se define mediante una imagen, que es una plantilla inmutable que contiene todo lo necesario para ejecutar la aplicación. Cuando se crea un contenedor a partir de una imagen, se genera una instancia en ejecución de esa imagen.

Cuando se ejecuta un contenedor, se asigna un espacio de usuario aislado, un sistema de archivos y una red virtual. Esto permite que los contenedores se ejecuten de manera independiente y segura, sin afectar al sistema operativo subyacente ni a otros contenedores.

!!! warning

    Es importante tener en cuenta que los contenedores no son máquinas virtuales completas. Aunque proporcionan aislamiento y portabilidad, comparten el mismo kernel del sistema operativo subyacente. Esto significa que los contenedores no pueden ejecutar sistemas operativos diferentes al del host, y algunas aplicaciones que requieren acceso a hardware específico pueden no funcionar correctamente dentro de un contenedor.

## Configuración de contenedores

La configuración de un contenedor se realiza mediante la creación de una imagen, que es una plantilla que define cómo se debe ejecutar la aplicación. Cada imagen especifica el sistema operativo base, las dependencias necesarias y los archivos de configuración requeridos para la aplicación.

Cuando creamos un contenedor a partir de una imagen, se genera una instancia en ejecución de esa imagen. Podemos personalizar la configuración del contenedor mediante variables de entorno, volúmenes y redes.

Algunas de las configuraciones más comunes que podemos realizar en un contenedor incluyen:

* **Variables de entorno**: Permiten pasar información de configuración a la aplicación en tiempo de ejecución. Por ejemplo, podemos establecer variables de entorno para definir la configuración de la base de datos o las credenciales de acceso.
* **Volúmenes**: Permiten montar directorios del host en el contenedor, lo que facilita el intercambio de datos entre el contenedor y el sistema operativo subyacente. Esto es útil para almacenar datos persistentes o compartir archivos entre contenedores.
* **Redes**: Permiten configurar la conectividad entre contenedores y con el mundo exterior. Podemos crear redes personalizadas para aislar contenedores o permitir la comunicación entre ellos.
* **Puertos**: Permiten exponer servicios del contenedor al host, lo que facilita el acceso a la aplicación desde fuera del contenedor. Podemos mapear puertos del contenedor a puertos del host para permitir la comunicación con otros servicios o usuarios.

### Ejecutar un contenedor

Veamos un ejemplo sencillo de cómo ejecutar un contenedor a partir de una imagen oficial de Docker. Para ello, abrimos una terminal y ejecutamos el siguiente comando:

```bash
docker run -d -p 8080:80 httpd
```

Este comando ejecuta un contenedor en segundo plano (`-d`) a partir de la imagen oficial de Apache HTTP Server (`httpd`). Además, mapea el puerto 80 del contenedor al puerto 8080 del host (`-p 8080:80`), lo que permite acceder al servidor web desde el navegador.

Dependiendo de la imagen que utilicemos, el contenedor puede ejecutar diferentes aplicaciones y servicios. Por ejemplo, podemos ejecutar contenedores con bases de datos, servidores web, aplicaciones de backend o cualquier otra aplicación que necesitemos.

### Manejo de contenedores

Existen diferentes comandos para gestionar los contenedores en ejecución. Algunos de los comandos más comunes son:

* `docker ps`: Muestra la lista de contenedores en ejecución.
* `docker stop <nombre_contenedor>`: Detiene un contenedor en ejecución.
* `docker start <nombre_contenedor>`: Inicia un contenedor detenido.
* `docker rm <nombre_contenedor>`: Elimina un contenedor detenido.

!!! info

    Cuando se crea un contenedor a partir de una imagen, se genera un identificador único para ese contenedor. Podemos utilizar este identificador o el nombre del contenedor para realizar operaciones de gestión, como detener, iniciar o eliminar el contenedor.
    
Puedes ver todos los contenedores creados con la orden:

```bash
docker ps -a
```

Por otro lado, podemos ejecutar diferentes comandos dentro de un contenedor en ejecución utilizando el comando `docker exec`. Por ejemplo, podemos abrir una terminal interactiva dentro del contenedor ejecutando el siguiente comando:

```bash
docker exec -it <nombre_contenedor> /bin/bash
```

Esto nos permite acceder al sistema de archivos del contenedor y ejecutar comandos como si estuviéramos dentro del contenedor.

## Persistencia de datos en contenedores

Hemos hablado de que un contenedor, al ser efímero, no mantiene los datos una vez que se detiene o elimina. Para solucionar este problema, Docker ofrece la posibilidad de utilizar volúmenes, que son directorios persistentes en el host que se pueden montar en el contenedor.

Podemos usar volúmenes de diferentes formas:

* **Volúmenes gestionados por Docker**: Docker se encarga de crear y gestionar los volúmenes, lo que facilita su uso y evita conflictos con otros contenedores. Podemos crear un volumen gestionado con el comando `docker volume create <nombre_volumen>` y montarlo en un contenedor utilizando la opción `-v <nombre_volumen>:<ruta_contenedor>`.
* **Volúmenes bind**: Permiten montar un directorio del host en el contenedor, lo que facilita el intercambio de datos entre el contenedor y el sistema operativo subyacente. Podemos montar un volumen bind utilizando la opción `-v <ruta_host>:<ruta_contenedor>` al ejecutar el contenedor.

Por ejemplo:

```bash
docker run -d -p 8080:80 -v /ruta/del/host:/usr/local/apache2/htdocs/ httpd
```

En este caso, se mostrará el contenido del directorio `/ruta/del/host` en el contenedor, permitiendo que los cambios realizados en el host se reflejen en el contenedor y viceversa. Esto es especialmente útil para el desarrollo de aplicaciones web, ya que permite modificar los archivos de la aplicación sin necesidad de reconstruir la imagen o reiniciar el contenedor.