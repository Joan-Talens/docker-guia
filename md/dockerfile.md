# Construyendo Imágenes: El Dockerfile

Un `Dockerfile` es un documento de texto simple que contiene todas las instrucciones (comandos) que un usuario podría llamar en la línea de comandos para ensamblar una imagen.

## Ejemplo de Dockerfile para Node.js

Vamos a crear una imagen para una aplicación simple de Node.js.

Crea un archivo llamado **Dockerfile** (sin extensión) en la raíz de tu proyecto de aplicación:

```dockerfile
# 1. Usar una imagen base oficial de Node (versión LTS en su variante ligera 'alpine')
FROM node:18-alpine

# 2. Establecer el directorio de trabajo dentro del contenedor
WORKDIR /app

# 3. Copiar los archivos de definición de dependencias primero
# Esto es crucial para aprovechar la caché de Docker.
COPY package*.json ./

# 4. Instalar dependencias
RUN npm install --only=production

# 5. Copiar el resto del código de la aplicación
COPY . .

# 6. Documentar qué puerto expone la aplicación
EXPOSE 3000

# 7. Definir el comando para iniciar la aplicación
CMD ["node", "app.js"]