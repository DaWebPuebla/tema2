# Docker Compose y la orquestación de contenedores

Hasta ahora, hemos visto cómo ejecutar contenedores de manera individual utilizando Docker. Sin embargo, en aplicaciones más complejas, es común tener múltiples contenedores que necesitan comunicarse entre sí y trabajar juntos para proporcionar una funcionalidad completa.

Existen diferentes herramientas para orquestar y gestionar múltiples contenedores:

* **Docker Compose**: Es una herramienta que permite definir y ejecutar aplicaciones multi-contenedor utilizando un archivo de configuración en formato YAML. Con Docker Compose, podemos definir los servicios, redes y volúmenes necesarios para nuestra aplicación en un solo archivo, lo que facilita la gestión y el despliegue de aplicaciones complejas.
* **Kubernetes**: Es una plataforma de orquestación de contenedores más avanzada que permite gestionar aplicaciones en contenedores a gran escala. Kubernetes proporciona funcionalidades como escalado automático, balanceo de carga y recuperación ante fallos, lo que lo hace ideal para entornos de producción.
* **Docker Swarm**: Es una herramienta de orquestación nativa de Docker que permite gestionar clústeres de contenedores. Docker Swarm proporciona funcionalidades como escalado, balanceo de carga y alta disponibilidad, lo que lo hace adecuado para entornos de producción más pequeños.

Para nuestro caso, vamos a centrarnos en Docker Compose, ya que es una herramienta más sencilla y adecuada para aplicaciones de tamaño medio.

## Docker Compose

Docker Compose nos permite definir y ejecutar aplicaciones multi-contenedor utilizando un archivo de configuración en formato YAML. Este archivo, llamado `docker-compose.yml`, describe los servicios, redes y volúmenes necesarios para nuestra aplicación.

En un solo archivo `docker-compose.yml`, podemos definir múltiples servicios, cada uno representando un contenedor que forma parte de nuestra aplicación. Además, podemos especificar las dependencias entre los servicios, lo que permite que Docker Compose gestione el orden de inicio y la comunicación entre los contenedores.

La sintaxis de un archivo `docker-compose.yml` es bastante sencilla y fácil de entender. A continuación, se muestra un ejemplo básico de un archivo `docker-compose.yml` que define dos servicios: una aplicación web y una base de datos:

```yaml
version: '3'
services:
  web:
    image: my-web-app:latest
    ports:
      - "8080:80"
    depends_on:
      - db
  db:
    image: mysql:5.7
    environment:
      MYSQL_ROOT_PASSWORD: example
```

En este fichero podemos ver varios elementos importantes:

* **version**: Especifica la versión de la sintaxis de Docker Compose que estamos utilizando. En este caso, estamos utilizando la versión 3.
* **services**: Define los servicios que forman parte de nuestra aplicación. En este ejemplo, tenemos dos servicios: `web` y `db`. Cada uno de estos servicios representa un contenedor que se ejecutará como parte de nuestra aplicación.
* **image**: Especifica la imagen de Docker que se utilizará para crear el contenedor. En el servicio `web`, estamos utilizando una imagen personalizada llamada `my-web-app:latest`, mientras que en el servicio `db`, estamos utilizando la imagen oficial de MySQL versión 5.7.
* **ports**: Permite mapear los puertos del contenedor a los puertos del host. En el servicio `web`, estamos mapeando el puerto 80 del contenedor al puerto 8080 del host, lo que nos permite acceder a la aplicación web desde nuestro navegador.
* **depends_on**: Especifica las dependencias entre los servicios. En este caso, el servicio `web` depende del servicio `db`, lo que significa que Docker Compose se asegurará de iniciar el contenedor de la base de datos antes de iniciar el contenedor de la aplicación web. Esto garantiza que la base de datos esté disponible cuando la aplicación web intente conectarse a ella.
* **environment**: Permite establecer variables de entorno dentro del contenedor. En el servicio `db`, estamos estableciendo la variable de entorno `MYSQL_ROOT_PASSWORD` con el valor `example`, lo que configura la contraseña del usuario root de MySQL.

!!! warning

    Para este caso, es importante tener en cuenta que la contraseña de la base de datos se está estableciendo en texto plano dentro del archivo `docker-compose.yml`. En un entorno de producción, es recomendable utilizar mecanismos más seguros para gestionar las credenciales, como variables de entorno externas o servicios de gestión de secretos.

Para arrancar los contenedores definidos en el archivo `docker-compose.yml`, podemos utilizar el siguiente comando en la terminal:

```bash
docker-compose up
```

y para detenerlos, podemos utilizar el siguiente comando:

```bash
docker-compose down
```

Además si querenmos reiniciar los contenedores, podemos utilizar el siguiente comando:

```bash
docker-compose restart
```

### Ejemplo práctico de Docker Compose


Veamos un caso práctico de cómo utilizar Docker Compose para desplegar una aplicación web con una base de datos MySQL. En este ejemplo, vamos a crear una aplicación web simple que se conecte a una base de datos MySQL y muestre información en una página web.

```yaml
version: '3'
services:
  web:
    image: httpd:latest
    ports:
      - "8080:80"
    depends_on:
      - db
    environment:
      DB_HOST: ${DB_HOST}
      DB_USER: ${EXAMPLE_USER}
      DB_PASSWORD: ${EXAMPLE_PASSWORD}
  db:
    image: mysql:5.7
    environment:
        MYSQL_ROOT_PASSWORD: ${EXAMPLE_PASSWORD}
        MYSQL_DATABASE: ${EXAMPLE_DATABASE}
        MYSQL_USER: ${EXAMPLE_USER}
        MYSQL_PASSWORD: ${EXAMPLE_PASSWORD}
```

Habrás podido ver en este ejemplo que se han utilizado variables de entorno para configurar la conexión a la base de datos. Esto nos permite mantener las credenciales y la configuración sensible fuera del archivo `docker-compose.yml`, lo que mejora la seguridad y facilita la gestión de diferentes entornos (desarrollo, pruebas, producción).

Para poder añadir estas variables de entorno, podemos crear un archivo `.env` en el mismo directorio que el archivo `docker-compose.yml`. Este archivo contendrá las variables de entorno necesarias para nuestra aplicación. Por ejemplo:

```env
DB_HOST=db
EXAMPLE_USER=myuser
EXAMPLE_PASSWORD=mypassword
EXAMPLE_DATABASE=mydatabase
```

Esto es algo muy importante, ya que nos permite mantener las credenciales y la configuración sensible fuera del archivo `docker-compose.yml`, lo que mejora la seguridad y facilita la gestión de diferentes entornos (desarrollo, pruebas, producción).
