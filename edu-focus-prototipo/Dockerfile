# Usaremos la imagen estándar de Nginx, que es más robusta
FROM --platform=linux/amd64 nginx:latest
# Copia todo el contenido de tu carpeta actual al directorio por defecto de Nginx
# que es donde se sirven los archivos HTML.
COPY . /usr/share/nginx/html

# Expone el puerto 80, que es el puerto estándar para HTTP.
EXPOSE 80