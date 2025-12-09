# Final Ingenieria – Nahuel Reymundo

Este es un proyecto mínimo solicitado en la consigna:
- App HTML con el nombre y DNI
- Contenerización con Docker
- Versionado con Git
- Subida a repositorio remoto

# Consigna:
```bash
11. Consigna: crear proyecto local, contenerizarlo con Docker, versionarlo con Git y subirlo a un repositorio remoto. Incluí la URL del repositorio en la entrega. NO USAR EL MISMO APLICATIVO DEL TP.
Proyecto local: crear la carpeta final-ingenieria-apellido-nombre, armar una app mínima (HTML o servicio) con tu nombre y legajo, y agregar un README.

Docker: crear un Dockerfile, construir la imagen, exponer el puerto y comprobar que funcione. Documentar los comandos utilizados.

Git + Repositorio remoto: inicializar Git, realizar al menos tres commits, crear un repositorio remoto y subir el proyecto a la rama main.

Entrega: incluir la URL del repositorio y, opcionalmente, capturas mostrando el contenedor Docker en ejecución.
```

## Comandos Docker utilizados

Construir la imagen:
```bash
docker build -t final-ingenieria:v1 .
```

Ejecutar el contenedor:
```bash
docker run -d -p 8080:80 --name final-ingenieria final-ingenieria:v1
```

Abrir en navegador:
```bash
http://localhost:8080
```