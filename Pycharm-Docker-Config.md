A continuación se explicará cómo configurar el acceso remoto a los contenedores por medio de SSH para correr y realizar debug en la aplicación.

### App Python
1. Ingresar a `File > Settings > Project: cryptongo > Project Interpreter` , dar clic en el engranaje y luego en `Add...`
2. Se selecciona al lado izquierdo la opción `SSH Interpreter`
3. Se selecciona la opción `New server configuration` con los siguientes valores:
    >Host: localhost <br>
    >Port: 100   _(puerto asignado en las variables de entorno .env)_  <br>
    >Username: root
  
    Al terminar dar clic en `Next`
4. Para la autenticación se selecciona la opción `Key pair (OpenSSH or PuTTY)` con los siguientes valores:
    >Private key file: /home/desarrollo/.ssh/id_rsa

    Al terminar dar clic en `Next`  <br>
    **Nota:** Si aparece el mensaje _Connection to root@localhost:100 failed: connection is closed by foreign host_ indica que el archivo _Dockefile_ sólo debe estar la definición del ingreso por SSH, por lo cuál se debe comentar la línea `command: /bin/sh -c "python3 main.py"` para el servicio **agent** del archivo _docker-compose.yml_
5. Se define el interprete y la sincronización de carpetas con los siguientes valores:
    >Interpreter: /usr/bin/python3  <br>
    >Sync folders: <br>
    >  Local Path: /home/desarrollo/Documents/cryptongo
    >  Remote Path: /opt/app
