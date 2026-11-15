# DockerFile

En este documento, aprenderemos sobre Dockerfile, un archivo de texto que contiene una serie de instrucciones para construir una imagen de Docker personalizada. Un Dockerfile nos permite definir el entorno y las dependencias necesarias para nuestra aplicación, así como los pasos para configurar y ejecutar la aplicación dentro de un contenedor.

Si queremos crear una imagen personalizada de Docker, podemos escribir un Dockerfile que contenga las instrucciones necesarias para construir la imagen. Luego, podemos utilizar el comando `docker build` para construir la imagen a partir del Dockerfile.

### Estructura de un Dockerfile

Un dockerfile está compuesto por una serie de instrucciones que se ejecutan en orden para construir la imagen. Algunas de las instrucciones más comunes en un Dockerfile incluyen:

* `FROM`: Especifica la imagen base que se utilizará para construir la nueva imagen. Por ejemplo, podemos utilizar una imagen oficial de Ubuntu como base para nuestra imagen personalizada.
* `RUN`: Ejecuta comandos dentro de la imagen durante el proceso de construcción. Por ejemplo, podemos utilizar `RUN` para instalar paquetes o dependencias necesarias para nuestra aplicación.
* `COPY`: Copia archivos o directorios desde el sistema host al sistema de archivos de la imagen. Esto nos permite incluir archivos de configuración, scripts o cualquier otro recurso necesario para nuestra aplicación
* `WORKDIR`: Establece el directorio de trabajo dentro de la imagen. Esto nos permite definir el directorio en el que se ejecutarán los comandos posteriores.
* `CMD`: Especifica el comando que se ejecutará cuando se inicie un contenedor a partir de la imagen. Podemos utilizar `CMD` para definir el punto de entrada de nuestra aplicación.
* `EXPOSE`: Indica los puertos que la aplicación dentro del contenedor utilizará. Esto nos permite exponer los puertos necesarios para acceder a la aplicación desde fuera del contenedor.
* `ENV`: Permite establecer variables de entorno dentro de la imagen. Esto nos permite configurar parámetros de la aplicación o del entorno de ejecución.
* `ENTRYPOINT`: Define el comando principal que se ejecutará cuando se inicie un contenedor a partir de la imagen. A diferencia de `CMD`, `ENTRYPOINT` no puede ser sobrescrito al ejecutar el contenedor.
* `VOLUME`: Permite crear un punto de montaje para un volumen dentro del contenedor. Esto nos permite almacenar datos persistentes fuera del contenedor.

Existen muchas más instrucciones que se pueden utilizar en un Dockerfile, pero estas son algunas de las más comunes y útiles para construir imágenes personalizadas de Docker. Puedes encontrar una lista completa de instrucciones en la documentación oficial de Docker: [https://docs.docker.com/engine/reference/builder/](https://docs.docker.com/engine/reference/builder/)

### Ejemplo de Dockerfile

Veamos el siguiente ejemplo de un Dockerfile que crea una imagen personalizada basada en Ubuntu y que instala Apache HTTP Server:

```dockerfile
# Utiliza la imagen oficial de Ubuntu como base
FROM ubuntu:20.04
# Establece el directorio de trabajo
WORKDIR /var/apache2/htdocs
# Instala Apache HTTP Server
RUN apt-get update && apt-get install -y apache2
# Copia los archivos de la aplicación al contenedor
COPY . /var/apache2/htdocs
# Expone el puerto 80 para acceder al servidor web
EXPOSE 80
# Define el comando que se ejecutará al iniciar el contenedor
CMD ["apache2ctl", "-D", "FOREGROUND"]
```

Este Dockerfile realiza las siguientes acciones:
1. Utiliza la imagen oficial de Ubuntu 20.04 como base.
2. Establece el directorio de trabajo en `/var/apache2/htdocs`.
3. Actualiza la lista de paquetes e instala Apache HTTP Server.
4. Copia los archivos de la aplicación desde el sistema host al contenedor.
5. Expone el puerto 80 para permitir el acceso al servidor web desde fuera del contenedor.
6. Define el comando que se ejecutará al iniciar el contenedor, en este caso, se ejecuta Apache en primer plano para mantener el contenedor en ejecución.

Para construir la imagen a partir de este Dockerfile, podemos utilizar el siguiente comando en la terminal:

```bash
docker build -t mi_imagen_apache .
```

Donde `-t mi_imagen_apache` especifica el nombre de la imagen que estamos construyendo y `.` indica que el Dockerfile se encuentra en el directorio actual.

El uso de Dockerfile nos permite automatizar la creación de imágenes personalizadas y garantizar que nuestra aplicación se ejecute de manera consistente en diferentes entornos.

Es importante tener en cuenta que cada instrucción en un Dockerfile crea una nueva capa en la imagen resultante. Por lo tanto, es recomendable optimizar el Dockerfile para reducir el número de capas y mejorar el rendimiento de la imagen final. Esto se puede lograr combinando comandos `RUN` en una sola instrucción o utilizando técnicas de caché para evitar la reconstrucción innecesaria de capas.

