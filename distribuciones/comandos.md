# Distribuciones de Linux

| Imagen | Gestor | Instalar curl |
|---|---|---|
| ubuntu:24.04 | apt | apt update && apt install -y curl |
| debian:trixie | apt | apt update && apt install -y curl |
| alpine:3.22 | apk | apk add curl |
| rockylinux/rockylinux:9 | dnf | dnf install -y --allowerasing curl |

Abrir una terminal: `docker run -it --rm <imagen> sh`

Al salir con `exit`, el contenedor se borra (por `--rm`) y curl se pierde,
porque solo se instaló en la capa de escritura del contenedor, no en la imagen.
