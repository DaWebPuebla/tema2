# Imagenes

Una imagen en Docker es un archivo que contiene las instrucciones necesarias para crear un contenedor. Las imágenes se construyen a partir de una serie de capas, donde cada capa representa un cambio en el sistema de archivos. Las imágenes pueden ser descargadas desde el registro de Docker o creadas localmente a partir de un archivo Dockerfile.

Las imágenes son la base de los contenedores en Docker. Cuando ejecutamos un contenedor, Docker utiliza la imagen correspondiente para crear una instancia del contenedor. Las imágenes pueden ser compartidas y utilizadas por diferentes usuarios y sistemas, lo que facilita el despliegue y la gestión de aplicaciones en entornos de microservicios.

Cuando se crea un contenedor a partir de una imagen, Docker utiliza la imagen como plantilla para crear el sistema de archivos del contenedor. Cada contenedor tiene su propio sistema de archivos aislado, que se basa en la imagen utilizada para crearlo. Esto permite que los contenedores sean ligeros y rápidos de iniciar, ya que no requieren un sistema operativo completo como en el caso de las máquinas virtuales.

Existen diferentes tipos de imágenes en Docker, incluyendo imágenes oficiales proporcionadas por Docker y la comunidad, así como imágenes personalizadas creadas por los usuarios. Las imágenes oficiales son mantenidas y actualizadas por Docker y proporcionan una base confiable para crear contenedores. Las imágenes personalizadas pueden ser creadas a partir de un archivo Dockerfile, que contiene las instrucciones necesarias para construir la imagen.

### Gestión de imágenes

Para poder ver las imágenes que tenemos en nuestro sistema, podemos utilizar el comando `docker images`. Este comando nos mostrará una lista de todas las imágenes disponibles en nuestro sistema, incluyendo el nombre de la imagen, la etiqueta, el ID de la imagen y el tamaño.

!!! warning

    Es importante tener en cuenta que las imágenes pueden ocupar espacio en disco, especialmente si tenemos muchas imágenes o si las imágenes son grandes. Por lo tanto, es recomendable eliminar las imágenes que ya no necesitamos para liberar espacio en disco. Para eliminar una imagen, podemos utilizar el comando `docker rmi <nombre_imagen>`, donde `<nombre_imagen>` es el nombre de la imagen que queremos eliminar.

Una imagen puede tener asociados diferentes tags o etiquetas, que permiten identificar diferentes versiones de la misma imagen. Por ejemplo, una imagen de Ubuntu puede tener diferentes tags para diferentes versiones del sistema operativo, como `ubuntu:18.04` o `ubuntu:20.04`. Esto nos permite utilizar la versión específica de la imagen que necesitamos para nuestra aplicación. Normalmente se establece la etiqueta `latest` para indicar la última versión de la imagen, pero es recomendable utilizar una etiqueta específica para garantizar que nuestra aplicación se ejecute de manera consistente en diferentes entornos.

### Creación de Imágenes a partir de Contenedores

Una de las características más interesantes de Docker es la posibilidad de crear imágenes a partir de contenedores en ejecución. Esto nos permite capturar el estado actual de un contenedor y guardarlo como una imagen que podemos utilizar para crear nuevos contenedores.

Para crear una imagen a partir de un contenedor, podemos utilizar el comando `docker commit <nombre_contenedor> <nombre_imagen>`, donde `<nombre_contenedor>` es el nombre del contenedor que queremos convertir en imagen y `<nombre_imagen>` es el nombre que queremos darle a la nueva imagen.

### Registro de Imágenes

Docker Hub es un registro público de imágenes de Docker que permite a los usuarios almacenar y compartir imágenes de manera sencilla. Podemos buscar imágenes en Docker Hub utilizando el comando `docker search <nombre_imagen>`, donde `<nombre_imagen>` es el nombre de la imagen que queremos buscar.

También podemos visitar la web de Docker Hub en [https://hub.docker.com/](https://hub.docker.com/) para buscar imágenes y obtener más información sobre ellas. En Docker Hub, podemos encontrar imágenes oficiales mantenidas por Docker, así como imágenes creadas por la comunidad.

En Docker Hub, podemos crear una cuenta gratuita para subir nuestras propias imágenes y compartirlas con otros usuarios. Para subir una imagen a Docker Hub, primero debemos iniciar sesión en nuestra cuenta utilizando el comando `docker login`, y luego podemos utilizar el comando `docker push <nombre_imagen>` para subir la imagen al registro.

Si creamos una imagen personalizada a partir de un contenedor, podemos subirla a Docker Hub para que otros usuarios puedan utilizarla. Esto nos permite compartir nuestras aplicaciones y configuraciones de manera sencilla y eficiente.