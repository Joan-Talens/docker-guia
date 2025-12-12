# Conceptos Clave de Docker

Para entender Docker, es crucial diferenciar entre sus dos componentes principales.

## Imágenes y Contenedores

Podemos pensar en Docker utilizando una analogía de programación orientada a objetos:

* **Imagen (Image):** Es como una *clase*. Es una plantilla inmutable de solo lectura que contiene el código fuente, librerías, dependencias, herramientas y demás archivos necesarios para que una aplicación funcione.
* **Contenedor (Container):** Es como una *instancia* (objeto) de esa clase. Es una imagen en ejecución. A diferencia de las imágenes, los contenedores son efímeros y se pueden crear, iniciar, detener, mover y eliminar.

### Ciclo de vida básico

1. **Build**: Creas una Imagen a partir de un `Dockerfile`.
2. **Pull**: Descargas una Imagen existente de un registro (como Docker Hub).
3. **Run**: Ejecutas una Imagen, lo que crea un Contenedor.

!!! note "Analogía del mundo real"
    Piensa en una **Imagen** como la receta de un pastel y un **Contenedor** como el pastel ya cocinado. Puedes hacer tantos pasteles como quieras siguiendo la misma receta.

## Visualización del Flujo

A continuación se muestra una representación gráfica del flujo de trabajo entre el Dockerfile, la Imagen y el Contenedor.

![Flujo de Docker](Imagenes/DockerProyecto.png)