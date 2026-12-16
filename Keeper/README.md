# Keeper — Hack The Box

## Información de la máquina

- Plataforma: Hack The Box
- Sistema operativo: Linux
- Dificultad: Easy
- IP del laboratorio: `10.10.11.227`

## Técnicas utilizadas

- Enumeración de puertos y servicios con Nmap.
- Enumeración web y descubrimiento de subdominios.
- Identificación de credenciales por defecto.
- Acceso remoto mediante SSH.
- Análisis de un volcado de memoria de KeePass.
- Análisis de una base de datos KDBX y formatos de claves SSH.

## 1. Enumeración

Empezamos con un escaneo de puertos mediante Nmap. Encontramos los puertos 22 (SSH) y 80 (HTTP) abiertos.

![Escaneo de puertos](images/01-nmap.png)

Configuramos la resolución local de nombres en `/etc/hosts` para acceder a `keeper.htb`.

![Resolución local](images/02-hosts.png)

## 2. Análisis de la aplicación web

La página principal nos dirige al subdominio `tickets.keeper.htb`, donde encontramos un panel de autenticación de Request Tracker.

![Página principal](images/03-web.png)

![Panel de autenticación](images/04-login.png)

Comprobamos que la aplicación conserva credenciales por defecto. En el menú de administración encontramos las cuentas root y lnorgaard. El perfil de este último contiene una contraseña inicial.

![Enumeración de usuarios](images/05-users.png)

## 3. Acceso inicial

Las credenciales del usuario lnorgaard permiten acceder mediante SSH. En su directorio personal encontramos `user.txt`, un volcado de memoria de KeePass y una base de datos de contraseñas.

![Acceso como usuario](images/06-user-access.png)

## 4. Escalada de privilegios

El análisis del volcado de memoria permitió recuperar parcialmente la contraseña maestra de KeePass. Una búsqueda de la expresión recuperada ayudó a identificar los caracteres que faltaban.

Transferimos la base de datos KDBX al equipo de laboratorio y comprobamos su integridad mediante una suma MD5.

![Transferencia del archivo](images/07-transfer.png)

Al abrir la base de datos con KeePassXC encontramos una entrada de root que contenía una clave privada en formato PuTTY. La clave se convirtió al formato OpenSSH mediante PuTTYgen y se utilizó para verificar el acceso administrativo al laboratorio.

## 5. Máquina comprometida

La sesión SSH final confirma el acceso como root. El documento original también indica que se localizó la flag de root, aunque no incluye una captura de su contenido.

![Acceso como root](images/08-root-access.png)

Máquina completada.
