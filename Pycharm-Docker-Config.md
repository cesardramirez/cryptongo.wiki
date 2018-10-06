A continuación se explicará cómo configurar el acceso remoto a los contenedores de Docker por medio de SSH para correr y realizar debug en la aplicación.

### App Python
#### Project Interpreter
1. Ingresar a `File > Settings > Project: cryptongo > Project Interpreter` , dar clic en el engranaje y luego en `Add...`
2. Se selecciona al lado izquierdo la opción `SSH Interpreter`
3. Se selecciona la opción `New server configuration` con los siguientes valores:

    >**Host:** localhost <br>
    >**Port:** 100   _(puerto asignado en el archivo .env)_  <br>
    >**Username:** root
  
    Al terminar dar clic en `Next`
4. Para la autenticación se selecciona la opción `Key pair (OpenSSH or PuTTY)` con los siguientes valores:

    >**Private key file:** /home/desarrollo/.ssh/id_rsa

    Al terminar dar clic en `Next`  <br>
    **Nota:** Si aparece el mensaje _Connection to root@localhost:100 failed: connection is closed by foreign host_ indica que el archivo _Dockefile_ sólo debe estar la definición del ingreso por SSH, por lo cuál se debe comentar la línea `command: /bin/sh -c "python3 main.py"` para el servicio **agent** del archivo _docker-compose.yml_
5. Se define el interprete y la sincronización de carpetas con los siguientes valores:

    >**Interpreter:** /usr/bin/python3  <br>
    >**Sync folders:** <br>
    >  **_Local Path:_** /home/desarrollo/Documents/cryptongo  <br>
    >  **_Remote Path:_** /opt/app  <br>
    > **[unchecked]** Automatically upload Project files to the server

    ![Pycharm - SSH Interpreter](https://github.com/cesardramirez/cryptongo/wiki/img/pycharm_ssh_interpreter.png)

#### Run/Debug Configurations
1. Clic en el botón **más** (o Alt + Insert) para añadir una nueva configuración y se selecciona la opción de Python.
2. En la pestaña _Configuration_ se definen las siguientes variables:

    >**Name:** Cryptongo  <br>
    >**Script path:** /home/desarrollo/Documents/cryptongo/agent/main.py  <br>
    >**Python interpreter:** Cryptongo Agent (sftp://root@localhost:100/usr/bin/python3)  <br>
    >**Working directory:** /opt/app
    >**Path mappings:** /home/desarrollo/Documents/cryptongo/agent=/opt/app
3. Ingresar a `File > Settings > Plugins` , buscar **Env File** e instalarlo. Solicitará reiniciar el IDE.
4. En la pestaña _EnvFile_ se definen las siguientes variables:

   >**Path:** /home/desarrollo/Documents/development/cryptongo/.env  <br>

   **Nota:** Para poder visualizar el archivo _.env_ se debe dar clic en ojo _(Show hidden Files and Directories)_.

   ![Pycharm - Python - Docker](https://github.com/cesardramirez/cryptongo/wiki/img/pycharm_python_docker.png)