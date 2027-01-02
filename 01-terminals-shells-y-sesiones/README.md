Laboratorio práctico de hardening y auditoría en Linux (Ubuntu- Rocky Linux): gestión de identidades y PAM, sandboxing de servicios en systemd, permisos/ACLs/SUID, perfiles AppArmor y scripts de auditoría en Bash.

1-1. Identificar tu terminal

Consigna: Inicia sesión en un sistema Linux, abre una línea de comandos y determina cuál es su terminal.

Cómo resolverlo: Ejecuta el comando:

tty

<img width="660" height="504" alt="Identificar_Terminal" src="https://github.com/user-attachments/assets/640a3426-7bef-489f-9a3b-f01b96359396" />

Conclusión : Si se esta en unca consola fisica sin entorno grafico, devolvera lo siguiente /dev/tty3 . Casto contrario si es una terminal grafica o en WSL, devolvera una pseudoterminal como /dev/pts/0

//////////////////////////////////////////////////////////// 1-2. ¿Qué TTY usa Rocky?

ESPACIO VACIO PARA CAPTURA DE ROCKY LINUX ///////////////////////////////////////////////////////////

1-3. Identificar tres usuarios en distintas terminales

Podemos agregar 2 usuarios mas aparte del que tenemos nosotros, el cual se agregan con el siguiente comando en Ubuntu.

sudo adduser user2 sudo adduser user3

Posterior a agregar los usuarios hay que configurar la contraseña para ambos nuevos usuarios no es necesario algo extenso, tambien cabe recordar que les saldran otros datos para agregar (No es necesario llenarlos)

Primera Sesion : Interfaz Grafica

Estando con tu usuario principal dentro de escritorio grafico de Ubuntu, deja abierta la terminal

Segunda Sesion : Otra TTY (Consola Fisica)

Presiona CTRL + ALT + F3 , se pondra la pantalla negra en cual figura login, es cuando le pones el user2 luego de presionar enter el mismo te pide la contraseña, colca la contraseña y ya tendras iniciada la segunda sesion.

Tercera Sesion : Conexión por SSH como tercer usuario

Si aún no tienes el servidor SSH activo en tu Ubuntu, instálalo y actívalo desde la terminal gráfica:

sudo apt update && sudo apt install openssh-server -y Con el comando se instala openssh server

sudo systemctl enable --now ssh aca habilitas ssh

ya luego te conectas con el siguiente comando

ssh user3@localhost

Si te pregunta Are you sure you want to continue connecting?, escribe yes y presiona Enter. ingresas contraseña de user3 y dejas la terminal abierta

<img width="1007" height="539" alt="ssh login" src="https://github.com/user-attachments/assets/bb126081-6d48-4ef6-8585-b239b425f61b" />


Verificar las 3 sesiones como administrador

abrimos una nueva pestaña en la terminal grafica y ejecutamos

who Luego tambien probamos w

<img width="1007" height="539" alt="who-w" src="https://github.com/user-attachments/assets/787de328-2341-453e-bb9d-b3047325b61b" />
