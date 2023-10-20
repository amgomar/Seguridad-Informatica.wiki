¿ QUE son y para que sirven los contenedores como Docker?
[Doker que es y para que sirve ](https://www.youtube.com/watch?v=kkfZs0vJFyU&ab_channel=VidaMRR-Programacionweb)
 
Web oficial 
https://www.kali.org/docs/containers/installing-docker-on-kali/#installing-docker-ce-on-kali-linux

Para instalar Docker en Kali necesitas recordar que ya existe un paquete llamado "docker", por lo tanto Docker tiene que ser instalado bajo un nombre diferente. Si instalas docker no terminarás con la versión del contenedor. La versión que instalaremos se llama docker.io. Sin embargo, todos los comandos son iguales, por lo que ejecutar docker en la línea de comandos será el comando apropiado:

> ````kali@kali:~$ sudo apt update````
> ````kali@kali:~$````
> ````kali@kali:~$ sudo apt install -y docker.io````
> ````kali@kali:~$````
> ````kali@kali:~$ sudo systemctl enable docker --now````
> ````kali@kali:~$````
> ````kali@kali:~$ docker````
> ````kali@kali:~$````

Ahora puedes empezar a usar docker, con sudo. Si quieres añadirte al grupo docker para usar docker sin sudo, es necesario un paso adicional:

> ```kali@kali:~$ sudo usermod -aG docker $USER```

> ```kali@kali:~$```

Lo último es cerrar la sesión y volver a entrar.

Si desea utilizar una imagen Docker Kali, tenemos una página doc para eso aquí.

Instalando docker-ce en Kali Linux

docker-ce puede ser instalado desde el repositorio Docker. Una cosa a tener en cuenta, Kali Linux se basa en Debian, por lo que tenemos que utilizar la versión estable actual de Debian (a pesar de que Kali Linux es una distribución rodante). En el momento de escribir esto (Dic. 2021), su "diana":

> ```kali@kali:~$ printf '%s\n' "deb https://download.docker.com/linux/debian bullseye stable" |```
>  ```sudo tee /etc/apt/sources.list.d/docker-ce.list```

Import the gpg key:

> ```kali@kali:~$ curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/docker-ce-archive-keyring.gpg```


Install the latest version of docker-ce:

> ```kali@kali:~$ sudo apt update kali@kali:~$ sudo apt install -y docker-ce docker-ce-cli containerd.io```








¿ QUE son y para que sirven los contenedores como Docker?
[Doker que es y para que sirve ](https://www.youtube.com/watch?v=kkfZs0vJFyU&ab_channel=VidaMRR-Programacionweb)
 
Web oficial 
https://www.kali.org/docs/containers/installing-docker-on-kali/#installing-docker-ce-on-kali-linux

Para instalar Docker en Kali necesitas recordar que ya existe un paquete llamado "docker", por lo tanto Docker tiene que ser instalado bajo un nombre diferente. Si instalas docker no terminarás con la versión del contenedor. La versión que instalaremos se llama docker.io. Sin embargo, todos los comandos son iguales, por lo que ejecutar docker en la línea de comandos será el comando apropiado:

> ````kali@kali:~$ sudo apt update````
> ````kali@kali:~$````
> ````kali@kali:~$ sudo apt install -y docker.io````
> ````kali@kali:~$````
> ````kali@kali:~$ sudo systemctl enable docker --now````
> ````kali@kali:~$````
> ````kali@kali:~$ docker````
> ````kali@kali:~$````

Ahora puedes empezar a usar docker, con sudo. Si quieres añadirte al grupo docker para usar docker sin sudo, es necesario un paso adicional:

> ```kali@kali:~$ sudo usermod -aG docker $USER```

> ```kali@kali:~$```

Lo último es cerrar la sesión y volver a entrar.

Si desea utilizar una imagen Docker Kali, tenemos una página doc para eso aquí.

Instalando docker-ce en Kali Linux

docker-ce puede ser instalado desde el repositorio Docker. Una cosa a tener en cuenta, Kali Linux se basa en Debian, por lo que tenemos que utilizar la versión estable actual de Debian (a pesar de que Kali Linux es una distribución rodante). En el momento de escribir esto (Dic. 2021), su "diana":

> ```kali@kali:~$ printf '%s\n' "deb https://download.docker.com/linux/debian bullseye stable" |```
>  ```sudo tee /etc/apt/sources.list.d/docker-ce.list```

Import the gpg key:

> ```kali@kali:~$ curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/docker-ce-archive-keyring.gpg```


Install the latest version of docker-ce:

> ```kali@kali:~$ sudo apt update kali@kali:~$ sudo apt install -y docker-ce docker-ce-cli containerd.io```








































