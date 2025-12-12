# Comandos Básicos

Una referencia rápida de los comandos más utilizados en la terminal.

## Ejecutar Contenedores

El comando principal es `docker run`.

```bash
# Ejecuta un contenedor 'hola-mundo' (lo descarga si no existe localmente)
docker run hello-world

# Ejecuta un contenedor de Nginx en segundo plano (-d) mapeando el puerto 8080 al 80 (-p)
docker run -d -p 8080:80 --name mi-servidor nginx