# Devvortex — Hack The Box

- **Plataforma:** Hack The Box
- **Sistema operativo:** Linux (Ubuntu)
- **Dificultad:** Easy

## Técnicas utilizadas

- Enumeración de puertos y servicios con Nmap.
- Enumeración de directorios y virtual hosts con Gobuster y Wfuzz.
- Análisis de exposición de información en Joomla (CVE-2023-23752).
- Acceso inicial mediante el editor de plantillas de Joomla.
- Análisis de MySQL y recuperación de contraseñas bcrypt con John the Ripper.
- Acceso mediante SSH y escalada de privilegios con Apport (CVE-2023-1326).

## 1. Enumeración

Se realizó un escaneo de puertos y se identificaron los servicios SSH (22) y HTTP (80).

![Escaneo de puertos](images/09.png)

El segundo escaneo identificó OpenSSH y nginx sobre Ubuntu.

![Versiones de servicios](images/12.png)

## 2. Análisis de la aplicación web

Se añadió el dominio del laboratorio al archivo `/etc/hosts` y se visitó la página principal.

![Página principal](images/23.png)

La enumeración inicial de directorios no proporcionó resultados relevantes.

![Gobuster](images/15.png)

![Respuesta 403](images/18.png)

La enumeración de virtual hosts permitió identificar el subdominio de desarrollo.

![Enumeración de virtual hosts](images/16.png)

![Página de desarrollo](images/14.png)

Una nueva enumeración reveló el panel de administración de Joomla.

![Directorios](images/20.png)

![Panel Joomla](images/22.png)

## 3. Explotación y acceso inicial

Se investigó CVE-2023-23752, una vulnerabilidad de Joomla que permite la exposición de información de configuración sin autenticación. La información obtenida permitió acceder al panel de administración con una cuenta privilegiada. Se modificó una plantilla del CMS en el laboratorio y se obtuvo una sesión con los permisos del servicio web.

![Sesión inicial](images/13.png)

## 4. Acceso como usuario

Se examinó la base de datos MySQL de Joomla y se identificaron hashes bcrypt. Durante la práctica se observaron dificultades con la salida interactiva del cliente MySQL. Finalmente se recuperó la contraseña de Logan mediante John the Ripper y se accedió por SSH.

## 5. Escalada de privilegios

La revisión de permisos sudo reveló que Logan podía ejecutar Apport con privilegios elevados. Se investigó CVE-2023-1326, relacionada con la escalada de privilegios a través de esta herramienta. El documento original registra la obtención de acceso como root.

## 6. Máquina comprometida

Se completaron las fases de acceso como usuario y escalada a root. Las capturas finales no están disponibles en el DOCX original, por lo que no se incluyen evidencias gráficas de esas dos fases.

## Referencias

- Hack The Box — Devvortex.
- CVE-2023-23752.
- CVE-2023-1326.
