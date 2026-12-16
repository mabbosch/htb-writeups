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

Se identificaron los servicios SSH y HTTP. El segundo escaneo permitió reconocer OpenSSH y nginx sobre Ubuntu.

![Escaneo de puertos](images/01.png)

![Versiones de servicios](images/02.png)

## 2. Análisis de la aplicación web

Se visitó el dominio del laboratorio y se enumeraron directorios y virtual hosts. Se identificó el subdominio de desarrollo y el panel de Joomla.

![Página principal](images/03.png)

![Enumeración de directorios](images/04.png)

![Respuesta 403](images/05.png)

![Enumeración de virtual hosts](images/06.png)

![Página de desarrollo](images/07.png)

![Directorios del subdominio](images/08.png)

![Panel de Joomla](images/09.png)

## 3. Explotación y acceso inicial

Se investigó la exposición de información de Joomla asociada a CVE-2023-23752. El documento registra el acceso al panel y la obtención de una sesión con permisos del servicio web.

![Investigación de la vulnerabilidad](images/10.png)

![Información de configuración](images/11.png)

![Información de usuarios](images/12.png)

![Editor de plantillas](images/13.png)

![Sesión inicial](images/14.png)

## 4. Acceso como usuario

Se examinó la base de datos MySQL y se identificaron hashes bcrypt. Se recuperó la contraseña de Logan y se comprobó el acceso mediante SSH.

![Bases de datos](images/15.png)

![Consulta de usuarios](images/16.png)

![Recuperación de contraseña](images/17.png)

![Acceso SSH](images/18.png)

![Evidencia de usuario](images/19.png)

## 5. Escalada de privilegios

La revisión de permisos sudo reveló el acceso privilegiado a Apport. Se investigó CVE-2023-1326 y se documentó la escalada.

![Permisos sudo](images/20.png)

![Apport](images/21.png)

![Informe de Apport](images/22.png)

## 6. Máquina comprometida

Se obtuvo acceso como root, tal como demuestra la captura final recuperada del PDF.

![Evidencia de root](images/23.png)

## Referencias

- Hack The Box — Devvortex.
- CVE-2023-23752.
- CVE-2023-1326.
