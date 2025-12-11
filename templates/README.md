## Explicación breve docker compose

Docker Compose permite definir y levantar servicios multi-contenedor de forma sencilla.
En este caso, define un servicio llamado catapp que construye la imagen desde el Dockerfile, monta el código local y expone el puerto 5000 al host.
Al ejecutar docker compose up, la aplicación se levanta automáticamente sin necesidad de ejecutar manualmente docker run.

![alt text](image.png)