# Docker


## Instalacíon  docker en Kali

https://www.kali.org/docs/containers/installing-docker-on-kali/


## Portainer.io

Para levantar el portainer y los contenedores introducir el comando: 

```
docker volume create portainer_data
docker run -d -p 8000:8000 -p 9000:9000 -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer
```

![image](https://github.com/amgomar/Seguridad-Informatica/assets/108897474/bf1fa338-f2be-42bb-9c2d-1f2b78e9a375)

## Instalación  

https://websploit.org/




