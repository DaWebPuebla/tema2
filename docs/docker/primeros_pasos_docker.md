# Primeros pasos con Docker

Una vez instalado Docker en nuestro sistema, podemos comenzar a utilizarlo para crear y ejecutar contenedores. En esta sección, aprenderemos los conceptos básicos de Docker y cómo realizar algunas operaciones fundamentales.

Vamos a ver paso a paso como crear un contenedor a partir de una imagen oficial de Docker, cómo ejecutar comandos dentro del contenedor y cómo gestionar los contenedores en ejecución.

Comenzaremos con un ejemplo sencillo utilizando la imagen oficial de Ubuntu. Para ello, abre una terminal y ejecuta el siguiente comando:

```bash
docker run hello-world
```

Veras en la consola que devuelve un mensaje de bienvenida que indica que Docker se ha instalado correctamente y que está funcionando. Este comando descarga la imagen `hello-world` desde el repositorio de Docker Hub y crea un contenedor a partir de ella.

Pero que significa realmente este comando? Vamos a desglosarlo:

- `docker`: Es el comando principal para interactuar con Docker.
- `run`: Es la acción que indica a Docker que queremos ejecutar un contenedor.
- `hello-world`: Es el nombre de la imagen que queremos utilizar para crear el contenedor

Habrás visto que hemos usado los conceptos de contenedor e imagen; los veremos más adelante en detalle. Pero vamos a ver que ha pasado al ejecutar un "contenedor".

## Arquitectura de Docker

Cuando ejecutamos el comando `docker run hello-world`, Docker realiza varias acciones detrás de escena:

1. Comprueba si la imagen `hello-world` está disponible localmente en nuestro sistema. Si no lo está, Docker la descarga desde el repositorio de Docker Hub.
2. Crea un contenedor a partir de la imagen descargada. Un contenedor es una instancia en ejecución de una imagen, que incluye el sistema de archivos, las bibliotecas y las dependencias necesarias para ejecutar la aplicación.
3. Ejecuta el contenedor, que en este caso muestra un mensaje de bienvenida en la consola. Una vez que el contenedor ha terminado de ejecutarse, se detiene automáticamente y se elimina, ya que no hemos especificado ninguna opción para mantenerlo en ejecución.

Docker se basa en el principio de crear un servicio ejecución de manera aislada; pero compartiendo el sistema Operativo subyacente. Esto permite que los contenedores sean ligeros y rápidos de iniciar, ya que no requieren un sistema operativo completo como en el caso de las máquinas virtuales.

<figure>
  <img src="../../img/dockervsvm.png" alt="Docker vs Máquinas Virtuales" width="600">
  <figcaption>Docker vs Máquinas Virtuales</figcaption>
</figure>

Esto nos permite ejecutar múltiples contenedores en el mismo sistema operativo, compartiendo recursos y mejorando la eficiencia en comparación con las máquinas virtuales tradicionales.

Pero realmente como funciona Docker? Vamos a ver la arquitectura de Docker y cómo interactúan sus componentes principales.

Docker se compone de varios componentes clave que trabajan juntos para crear, ejecutar y gestionar contenedores. Los principales componentes de Docker son:

**Docker Engine**: Es el núcleo de Docker y se encarga de crear, ejecutar y gestionar contenedores. El Docker Engine consta de tres partes principales:

  - **Docker Daemon**: Es un proceso en segundo plano que se ejecuta en el sistema operativo y gestiona los contenedores, imágenes y redes de Docker. El daemon escucha las solicitudes de la API de Docker y realiza las acciones correspondientes.
  - **Docker CLI (Command Line Interface)**: Es la interfaz de línea de comandos que permite a los usuarios interactuar con Docker mediante comandos. La CLI envía solicitudes al Docker Daemon para crear, ejecutar y gestionar contenedores.
  - **Docker API**: Es una interfaz de programación que permite a los desarrolladores interactuar con Docker mediante aplicaciones y scripts. La API proporciona acceso a todas las funcionalidades de Docker, como la creación de contenedores, la gestión de imágenes y la configuración de redes.

**Docker Hub**: Es un repositorio en línea donde los usuarios pueden almacenar y compartir imágenes de Docker. Docker Hub contiene una amplia variedad de imágenes oficiales y de la comunidad, que se pueden utilizar para crear contenedores. Los usuarios también pueden crear sus propias imágenes y subirlas a Docker Hub para compartirlas con otros. También podemos crear un repositorio privado en Docker Hub para almacenar imágenes que no queremos compartir públicamente e incluso nuestro propio Registry de Docker para almacenar imágenes de manera privada en nuestro propio servidor.

