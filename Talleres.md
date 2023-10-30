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

## Instalacion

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

`/bin/systemctl start nessusd.service`   (nos pedira una paswword = kali)



5- Open up Firefox and goto the following URL:

`https://localhost:8834`

You may be prompted with a security risk alert.

Click Advanced... -> Accept the Risk and Continue

![image](https://github.com/amgomar/Seguridad-Informatica/assets/108897474/e71d308e-b99b-4064-8ec1-1dc23aa05675)

6- Accptamos registro offline

![image](https://github.com/amgomar/Seguridad-Informatica/assets/108897474/fcc83840-7329-4a68-8597-3b4dfe9c15d4)

7- Instalacomo la opcion --> Nessus

 
![image](https://github.com/amgomar/Seguridad-Informatica/assets/108897474/fa6089c0-aa2e-4504-86b3-6f8edcdd5387)

Pulsamos Skip

![image](https://github.com/amgomar/Seguridad-Informatica/assets/108897474/9f3697be-b4d0-4a71-83be-6b78b6917ada)

Ponemos el codigo recibido en el eamil , 

![image](https://github.com/amgomar/Seguridad-Informatica/assets/108897474/831f1ec1-1355-46b5-9ec0-817f568059b1)

Creamosa una cuenta con un nombres y usuario

![image](https://github.com/amgomar/Seguridad-Informatica/assets/108897474/81e3bc20-d9d8-4d35-85eb-343a2ceb7ff9)

Empiza la descarga

![image](https://github.com/amgomar/Seguridad-Informatica/assets/108897474/7d8ce344-5190-4a2a-83fe-1fb32942c1b1)

Ahora se abrira el programa de Nessus 

![image](https://github.com/amgomar/Seguridad-Informatica/assets/108897474/8e3be4ca-fcd3-490d-bbad-0790aa0bbae7)

## Primeros pasos

1- arrancar el servicio de nesuss

ejecutar en el terminal : 
`/bin/systemctl start nessusd.service`  pasword 'kali'

2  Realizar scanner 

Pilsar en 'mew Scan' y accederemos al menu

![image](https://github.com/amgomar/Seguridad-Informatica/assets/108897474/d93abdea-54a6-490c-a999-f8cb2da841b4)






