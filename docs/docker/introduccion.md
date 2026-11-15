# Introducción a Docker

Hasta ahora, hemos visto cómo desplegar aplicaciones web en un servidor de aplicaciones como Tomcat. Sin embargo, este enfoque tiene algunas limitaciones, como la necesidad de configurar y mantener el servidor de aplicaciones, así como la dificultad para garantizar que la aplicación se ejecute de manera consistente en diferentes entornos.

Existen otros enfoques para desplegar aplicaciones web, como el uso de contenedores. Los contenedores permiten empaquetar una aplicación junto con todas sus dependencias en un solo paquete que se puede ejecutar en cualquier entorno que tenga un motor de contenedores compatible.

A diferencia de las máquinas virtuales, los contenedores comparten el mismo sistema operativo subyacente, lo que los hace más ligeros y rápidos de iniciar. Además, los contenedores proporcionan un aislamiento más fuerte entre aplicaciones, lo que mejora la seguridad y la estabilidad del sistema.

En este tema, exploraremos cómo utilizar Docker, una plataforma de contenedores muy popular, para desplegar aplicaciones web de manera más eficiente y consistente. Aprenderemos a crear contenedores, construir imágenes personalizadas y utilizar Docker Compose para orquestar múltiples contenedores.

<figure>
  <img src="../../img/dockerlogo.png" alt="Logo de Docker" width="400">
  <figcaption>Logo de Docker</figcaption>
</figure>

Aunque existen otras plataformas de contenedores, como Podman, Docker es una excelente opción para comenzar debido a su simplicidad y amplia adopción en la industria. A medida que avancemos en este tema, también discutiremos algunas de las mejores prácticas para trabajar con contenedores y cómo integrarlos en un flujo de trabajo de desarrollo moderno.

<figure>
  <img src="../../img/podman.png" alt="Logo de Podman" width="400">
  <figcaption>Logo de Podman</figcaption>
</figure>