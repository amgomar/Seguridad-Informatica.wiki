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

#  Nessus 

1- Goto https://www.tenable.com/products/nessus/nessus-essentials and register an account. 

Registrarse - (despues de registrarse nos dara un link de descarga)


![image](https://github.com/amgomar/Seguridad-Informatica/assets/108897474/366d734f-0b9b-44b6-8444-4220317e449e)


2- Download and install Nessus 

![image](https://github.com/amgomar/Seguridad-Informatica/assets/108897474/392323a3-a32c-4dca-9841-92976f96a608)

3- In the terminal we will navigate to that folder and run the following command:

`sudo dpkg -i package_file.deb`

Remember to replace package_file.deb with the file name you downloaded.

![image](https://github.com/amgomar/Seguridad-Informatica/assets/108897474/6da49ca7-c0a8-4b53-94c7-ab228df63e28)


4-  We will now start the Nessus Service with the command:

`sudo /bin/systemctl start nessusd.service`


