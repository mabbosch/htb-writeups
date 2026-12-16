# Analytics

## Información de la máquina

- **Plataforma:** Hack The Box
- **Sistema operativo:** Linux
- **IP del laboratorio:** `10.10.11.233`

## Técnicas utilizadas

- Enumeración de puertos y servicios con Nmap.
- Identificación de dominios y subdominios web.
- Análisis de una vulnerabilidad de ejecución remota de código en Metabase.
- Identificación de credenciales expuestas en variables de entorno.
- Acceso mediante SSH.
- Escalada de privilegios mediante una vulnerabilidad del kernel de Linux.

## 1. Enumeración

Empezamos con un escaneo de puertos abiertos mediante Nmap. Encontramos los puertos 22 (SSH) y 80 (HTTP).

![Escaneo de puertos](images/01.png)

A continuación, identificamos las versiones de los servicios: OpenSSH 8.9p1 y nginx 1.18.0 sobre Ubuntu. El servicio web redirige a `analytical.htb`.

![Versiones de los servicios](images/02.png)

## 2. Análisis de la aplicación web

Tras configurar la resolución local de nombres, accedemos a la aplicación web. Encontramos un panel de inicio de sesión de Metabase en el subdominio `data.analytical.htb`.

![Panel de Metabase](images/03.png)

Metabase es una plataforma de código abierto para explorar y visualizar datos. Investigamos las vulnerabilidades de la aplicación y localizamos un módulo de Metasploit relacionado con la ejecución remota de código mediante el token de configuración.

![Identificación del módulo](images/04.png)

## 3. Explotación y acceso inicial

Durante la práctica conseguimos una sesión en el entorno de Metabase. Al revisar las variables de entorno, encontramos credenciales de una cuenta del laboratorio. Posteriormente comprobamos que permitían acceder al sistema mediante SSH como el usuario `metalytics` y obtener la flag de usuario.

## 4. Escalada de privilegios

Una vez dentro del sistema, identificamos la versión del kernel mediante `uname -a`. El equipo utilizaba Ubuntu con el kernel 6.2.0-25-generic.

![Versión del kernel](images/08.png)

La investigación de vulnerabilidades del kernel permitió identificar una vía de escalada relacionada con OverlayFS. En la práctica conseguimos ejecutar comandos con UID 0.

## 5. Máquina comprometida

Tras comprobar los privilegios de root, localizamos la flag final y completamos la máquina.


![Comprobación de acceso como root](images/09.png)
