# Ejemplo de despliegue de aplicaciones con Docker

Vamos a ver un ejemplo de despliegue de aplicación web usando Tomcat y Docker. Para ello, vamos a crear un contenedor de Docker que ejecute Tomcat y desplegar nuestra aplicación web en él.

Puedes usar la aplicación web que hemos creado en el tema anterior, o cualquier otra aplicación web que tengas disponible. Asegúrate de tener el archivo WAR de la aplicación web listo para ser desplegado.

Vamos a comenzar creando un archivo `Dockerfile` que defina la imagen de Docker que vamos a utilizar para ejecutar Tomcat y desplegar nuestra aplicación web. El contenido del archivo `Dockerfile` será el siguiente:

```dockerfile
# Utilizamos la imagen oficial de Tomcat como base
# Esta imagen viene del repositorio oficial de Docker Hub y contiene Tomcat con Java 25.
FROM tomcat:jre25-temurin-noble 
# Copiamos el archivo WAR de la aplicación web al directorio webapps de Tomcat
COPY webservlets-1.0-SNAPSHOT.war /usr/local/tomcat/webapps/
# Exponemos el puerto 8080 para acceder a la aplicación web desde fuera del contenedor
EXPOSE 8080
```

Generamos la imagen de Docker a partir del `Dockerfile` utilizando el siguiente comando en la terminal:

```bash
docker build -t mi_aplicacion_web .
```

Podemos comprobar que la imagen se ha creado correctamente ejecutando el siguiente comando:

```bash
docker images
```

Ahora, vamos a crear un docker compose.yml para definir los servicios que vamos a utilizar en nuestro despliegue. El contenido del archivo `docker-compose.yml` será el siguiente:

```yaml
version: '3'
services:
  web:
    image: mi_aplicacion_web:latest
    ports:
      - "8080:8080"
  db:
    image: mysql:5.7
    environment:
      MYSQL_ROOT_PASSWORD: example
```

Por último, podemos iniciar los contenedores definidos en el archivo `docker-compose.yml` utilizando el siguiente comando en la terminal:

```bash
docker-compose up -d
```

Comprobamos que los contenedores se han iniciado correctamente ejecutando el siguiente comando:

```bash
docker ps
```

La aplicación web estará disponible en la URL `http://localhost:8080/webservlets-1.0-SNAPSHOT/myservlet`. Puedes acceder a esta URL desde tu navegador para verificar que la aplicación web se ha desplegado correctamente y está funcionando dentro del contenedor de Docker.
