# Práctica 8. Lenguajes y sistemas operativos en contenedores

Yocelin Vanessa Gonzalez Santiago (23130017)

## Estructura

- `versiones/`: `hola.py` ejecutado con Python 3.13, 3.9 y 3.14.
- `lenguajes/`: programas "Hola" en Node.js, Go, PHP y Java.
- `imagenes/node/` e `imagenes/php/`: dos Dockerfile propios.
- `distribuciones/`: notas de Ubuntu, Debian, Alpine y Rocky Linux.

## Comandos

```bash
# Versiones de Python (en versiones/)
docker run --rm -v "${PWD}:/app:Z" -w /app python:3.13-slim python hola.py

# Otros lenguajes (en lenguajes/)
docker run --rm -v "${PWD}:/app:Z" -w /app node:24-alpine node hola.js
docker run --rm -v "${PWD}:/app:Z" -w /app golang:1.26-alpine go run hola.go
docker run --rm -v "${PWD}:/app:Z" -w /app php:8.4-cli-alpine php hola.php
docker run --rm -v "${PWD}:/app:Z" -w /app eclipse-temurin:25-jdk java Hola.java

# Imágenes propias
docker build -t hola-node imagenes/node
docker build -t hola-php imagenes/php
docker run --rm hola-node
docker run --rm hola-php
```

El sufijo `:Z` en `-v` es necesario en Rocky Linux por SELinux.
