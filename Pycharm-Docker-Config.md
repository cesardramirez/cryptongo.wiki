A continuación se explicará cómo configurar el acceso remoto a los contenedores por medio de SSH para correr y realizar debug en la aplicación.

### App Python
1. Ingresar a `File > Settings > Project: cryptongo > Project Interpreter` , dar clic en el engranaje y luego en `Add...`
2. Se selecciona al lado izquierdo la opción `SSH Interpreter`
3. Se selecciona la opción _New server configuration_ con los siguientes valores:
    >Host: localhost <br>
    >Port: 100   _(puerto asignado en las variables de entorno .env)_  <br>
    >Username: root