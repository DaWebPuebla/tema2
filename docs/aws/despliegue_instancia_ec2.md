# Despliegue de una Instancia EC2 en AWS

En este tutorial, aprenderás cómo desplegar una instancia EC2 en AWS. En este caso, utilizaremos el laboratorio de AWS Academy que hemos iniciado en la sección anterior. A través de este laboratorio, podrás acceder a los servicios de AWS y realizar prácticas en un entorno seguro y controlado.

Para acceder a los servicios de AWS, puedes pulsar en el enlace de la parte superior izquierda del laboratorio (en estado Verde) y acceder a la consola de AWS. Una vez dentro, podrás crear y administrar instancias EC2, así como otros recursos de AWS.

<figure>
    <img src="../../img/accesoaws.png" alt="Consola de AWS" width="800">
    <figcaption>Consola de AWS</figcaption>
</figure>

## Instancia EC2

Las instancias EC2 son servidores virtuales que se ejecutan en la nube de AWS. Estas instancias pueden ser utilizadas para ejecutar aplicaciones, almacenar datos y realizar otras tareas relacionadas con la computación en la nube.

Es importante tener en cuenta que las instancias EC2 pueden ser configuradas con diferentes tipos de hardware, sistemas operativos y configuraciones de red, lo que permite a los usuarios personalizar sus instancias según sus necesidades específicas.

!!! warning
    El uso de instancias EC2 puede generar costos adicionales en tu cuenta de AWS. Asegúrate de revisar los precios y las políticas de facturación de AWS antes de crear y utilizar instancias EC2. Además, es importante seguir las mejores prácticas de seguridad al configurar y administrar tus instancias EC2 para proteger tus datos y aplicaciones en la nube.

Vamos a ver como crear una instancia EC2 en AWS utilizando el laboratorio de AWS Academy.

### Creación de una instancia EC2

Como primer paso, vamos a crear una instancia EC2 en AWS. Para ello, sigue los siguientes pasos:

1. En la parte superior izquierda de la consola de AWS, haz clic en el enlace "Servicios" y selecciona "EC2" en la sección de "Computación".

!!! info
    Si no encuentras la opción de EC2, puedes utilizar la barra de búsqueda en la parte superior de la consola de AWS para buscar "EC2" y acceder al servicio.

2. En la página de EC2, haz clic en el botón "Launch Instance" (Lanzar Instancia) para iniciar el proceso de creación de una nueva instancia EC2.

<figure>
    <img src="../../img/lanzarinstancia.png" alt="Lanzar Instancia EC2" width="400">
    <figcaption>Lanzar Instancia EC2</figcaption>
</figure>

A continuación, vamos a ver alguna de las opciones de configuración que podemos seleccionar al crear una instancia EC2 en AWS.

* **Nombre de la instancia**: Puedes asignar un nombre a tu instancia EC2 para identificarla fácilmente en la consola de AWS.
* **Imagen de la máquina (AMI)**: Puedes seleccionar una imagen de máquina de Amazon (AMI) que contenga el sistema operativo y las aplicaciones que deseas ejecutar en tu instancia EC2. AWS ofrece una variedad de AMIs preconfiguradas, así como la opción de crear tus propias AMIs personalizadas.

Para nuestro caso, utilizaremos una imagen de máquina de Amazon (AMI) que contenga el sistema operativo Ubuntu Server 26.04 LTS. Además utiliza la arquitectura x86_64 y es de tipo HVM (Hardware Virtual Machine). Esta imagen de máquina de Amazon (AMI) es proporcionada por AWS y está disponible de forma gratuita para su uso en el laboratorio de AWS Academy.

* **Tipo de instancia**: Puedes seleccionar el tipo de instancia que deseas utilizar, que determina la cantidad de recursos de hardware (CPU, memoria, almacenamiento) asignados a tu instancia EC2. AWS ofrece una variedad de tipos de instancias para diferentes casos de uso y necesidades de rendimiento.

!!! warning
    Es importante seleccionar un tipo de instancia que se ajuste a tus necesidades y presupuesto, ya que los diferentes tipos de instancias tienen diferentes costos asociados. Asegúrate de revisar los precios y las políticas de facturación de AWS antes de seleccionar un tipo de instancia.

Para nuestro caso, utilizaremos el tipo de instancia "t3.micro", que es elegible para el nivel gratuito de AWS y proporciona un equilibrio entre rendimiento y costo para aplicaciones de baja a moderada carga de trabajo.

4. **Claves de acceso (Key Pair)**: Puedes seleccionar un par de claves existente o crear uno nuevo para acceder a tu instancia EC2 de forma segura. Las claves de acceso son utilizadas para autenticarte en tu instancia EC2 mediante SSH (Secure Shell) y garantizar la seguridad de tus datos y aplicaciones en la nube.

#### Claves de acceso

Las claves de acceso o "Key Pair" son un par de claves criptográficas utilizadas para autenticarte en tu instancia EC2 de forma segura. Estas claves consisten en una clave pública y una clave privada, que se utilizan para establecer una conexión segura mediante SSH (Secure Shell) con tu instancia EC2.

Es importante generar un nuevo par de claves para asegurarnos de que tenemos acceso seguro a nuestra instancia EC2. Para ello, sigue los siguientes pasos:

1. En la sección de "Claves de acceso" (Key Pair), selecciona la opción "Crear un nuevo par de claves" (Create a new key pair).
2. Ingresa un nombre para tu par de claves y selecciona el formato de archivo que deseas utilizar para descargar la clave privada (PEM o PPK).

!!! warning
    Es importante guardar la clave privada en un lugar seguro y no compartirla con nadie, ya que es necesaria para acceder a tu instancia EC2 de forma segura. Además, asegúrate de realizar una copia de seguridad de tu clave privada en caso de pérdida o daño del archivo.

En el caso de utilizar Linux o Windows es recomendable utilizar el formato PEM, mientras que en el caso de utilizar Windows con PuTTY es recomendable utilizar el formato PPK.

Una vez creada la clave y guardada en un lugar seguro, vamos a continuar con la creación de nuestra instancia EC2 en AWS. Asegúrate de tener la clave privada disponible para acceder a tu instancia EC2 una vez que esté en funcionamiento.

#### Configuración de red y seguridad

Para garantizar la seguridad de tu instancia EC2, es importante configurar adecuadamente las opciones de red y seguridad. AWS proporciona un conjunto de herramientas y configuraciones para proteger tus instancias EC2 y controlar el acceso a ellas.

* **Grupo de seguridad (Security Group)**: Puedes crear un grupo de seguridad para tu instancia EC2, que actúa como un firewall virtual y controla el tráfico de red entrante y saliente hacia tu instancia. Puedes definir reglas de seguridad para permitir o denegar el acceso a tu instancia desde direcciones IP específicas, puertos y protocolos. Es importante definir reglas de seguridad adecuadas para proteger tu instancia EC2 y garantizar que solo los usuarios autorizados puedan acceder a ella.

* **Redes y subredes (VPC y Subnet)**: Puedes seleccionar la red virtual (VPC) y la subred en la que deseas lanzar tu instancia EC2. AWS proporciona una red virtual aislada para cada cuenta de AWS, lo que permite a los usuarios crear y administrar sus propias redes privadas en la nube. Es importante seleccionar la red y subred adecuadas para tu instancia EC2, teniendo en cuenta factores como la disponibilidad, el rendimiento y la seguridad.

Para nuestro caso, utilizaremos la red virtual (VPC) predeterminada proporcionada por AWS y la subred predeterminada asociada a esa VPC. Esto nos permitirá lanzar nuestra instancia EC2 en un entorno seguro y controlado, sin necesidad de configurar redes adicionales. Además, utilizaremos un grupo de seguridad predeterminado que permite el acceso SSH (puerto 22) desde cualquier dirección IP, lo que nos permitirá conectarnos a nuestra instancia EC2 de forma segura.

También para nuestro caso, vamos a habilitar el acceso HTTP (puerto 80) y HTTPS (puerto 443) en nuestro grupo de seguridad, lo que nos permitirá acceder a nuestra instancia EC2 a través de un navegador web y utilizar aplicaciones web alojadas en nuestra instancia.

!!! warning
    Es importante mencionar que no es una buena práctica habilitar el acceso SSH desde cualquier dirección IP, ya que esto puede representar un riesgo de seguridad. En un entorno de producción, se recomienda restringir el acceso SSH a direcciones IP específicas o utilizar métodos de autenticación más seguros, como VPN o autenticación multifactor.

#### Configuración de almacenamiento

Para acabar, vamos a configurar el almacenamiento de nuestra instancia EC2. AWS proporciona diferentes opciones de almacenamiento para tus instancias EC2, como almacenamiento en bloque (EBS) y almacenamiento efímero (Instance Store). En nuestro caso, utilizaremos el almacenamiento en bloque (EBS) para nuestra instancia EC2.

En nuestro caso, vamos a utilizar un volumen de almacenamiento EBS de 8 GB con el tipo de volumen "General Purpose SSD (gp2)". Este tipo de volumen proporciona un buen equilibrio entre rendimiento y costo para aplicaciones de uso general.

Además, no vamos a añadir un sistema de archivos adicional, ya que el volumen raíz de nuestra instancia EC2 será suficiente para nuestras necesidades en este tutorial.

### Lanzar la instancia EC2

Una vez configuradas todas las opciones de nuestra instancia EC2, podemos proceder a lanzarla. Para ello, haz clic en el botón "Launch" (Lanzar) en la parte inferior de la página de configuración de la instancia.

<figure>
    <img src="../../img/iniciook.png" alt="Lanzar Instancia EC2" width="400">
    <figcaption>Lanzar Instancia EC2 con éxito</figcaption>
</figure>

## Acceso a la instancia EC2

Una vez lanzada nuestra instancia EC2, podemos acceder a ella utilizando la clave privada que generamos anteriormente y un cliente SSH. Para ello, sigue los siguientes pasos:

1. Abre un terminal en tu computadora y navega hasta el directorio donde guardaste la clave privada (archivo .pem o .ppk).
2. Cambia los permisos de la clave privada para que solo el propietario pueda leerla y escribirla. En Linux o macOS, puedes utilizar el siguiente comando:

```bash
chmod 400 nombre_de_tu_clave.pem
```
En Windows, si estás utilizando PuTTY, no es necesario cambiar los permisos de la clave privada.

3. Conéctate a tu instancia EC2 utilizando el cliente SSH y la clave privada. En Linux o macOS, puedes utilizar el siguiente comando:

```bash
ssh -i nombre_de_tu_clave.pem ubuntu@dirección_ip_de_tu_instancia
```

!!! info
    La dirección IP de tu instancia EC2 se puede encontrar en la consola de AWS, en la sección de "Instancias" (Instances) de EC2. Asegúrate de reemplazar "dirección_ip_de_tu_instancia" con la dirección IP pública de tu instancia EC2.

La primera vez que te conectes a tu instancia EC2, es posible que recibas un mensaje de advertencia sobre la autenticidad del host. Acepta la advertencia para continuar con la conexión.

<figure>
    <img src="../../img/conexionOK.png" alt="Conexión SSH a Instancia EC2" width="600">
    <figcaption>Conexión SSH a Instancia EC2</figcaption>
</figure>

A partir de aquí, ya estás conectado a tu instancia EC2 y puedes comenzar a administrar y configurar tu servidor virtual en la nube de AWS. Puedes instalar aplicaciones, configurar servicios y realizar otras tareas relacionadas con la computación en la nube.

## Cierre de la instancia EC2

Recuerda que una vez que hayas terminado de utilizar tu instancia EC2, es importante detenerla o terminarla para evitar costos adicionales en tu cuenta de AWS. Puedes detener tu instancia EC2 desde la consola de AWS, en la sección de "Instancias" (Instances) de EC2, seleccionando tu instancia y haciendo clic en el botón "Stop" (Detener) o "Terminate" (Terminar).

Además no olvides cerrar el laboratorio de AWS Academy una vez que hayas terminado de utilizar los servicios de AWS. Esto liberará los recursos utilizados en el laboratorio y permitirá a otros estudiantes acceder a ellos.