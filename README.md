# Docker Web App 🐳

Aplicación web personal desplegada en un contenedor Docker
con servidor Nginx sobre Alpine Linux.

## ¿Qué es?
Una página web estática que corre dentro de un contenedor Docker.
Demuestra el flujo completo: Dockerfile → build → run → acceso web.

## Tecnologías
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat&logo=nginx&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)

## Cómo ejecutar
```bash
docker build -t mi-web-app .
docker run -d -p 8080:80 --name web-cristian mi-web-app
```
Luego abre http://localhost:8080

## Autor
Cristian Robledo Macleood — [LinkedIn](https://www.linkedin.com/in/cristian-robledo-macleood-7538331b5/)
