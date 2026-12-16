# TwoMillion

![TwoMillion](images/01.png)

## Información de la máquina

- Plataforma: Hack The Box
- Sistema operativo: Linux
- Dificultad: Easy

## Técnicas utilizadas

- Enumeración de puertos y servicios con Nmap.
- Enumeración web con Dirsearch.
- Análisis de JavaScript ofuscado y Base64.
- Análisis de API REST con Burp Suite.
- Control de acceso incorrecto e inyección de comandos.
- Reutilización de credenciales y acceso SSH.
- Escalada de privilegios mediante OverlayFS (CVE-2023-0386).

## 1. Enumeración

Tras conectarnos a la VPN de HTB, realizamos un escaneo con Nmap. Se identificaron los puertos 22 (SSH) y 80 (HTTP).

![Evidencia 1](images/02.png)

Se añadió el dominio `2million.htb` a `/etc/hosts` y se inspeccionó la web, que presentaba formularios de acceso e invitación.

![Evidencia 2](images/03.png)

![Evidencia 3](images/04.png)

![Evidencia 4](images/05.png)

La enumeración con Dirsearch permitió identificar la API y el formulario de registro.

![Evidencia 5](images/06.png)

![Evidencia 6](images/07.png)

## 2. Análisis de la aplicación web

En el código fuente del portal de invitación se identificó un archivo JavaScript ofuscado. Se utilizó un formateador para analizar su contenido.

![Evidencia 7](images/08.png)

![Evidencia 8](images/09.png)

![Evidencia 9](images/10.png)

El análisis permitió obtener un código de invitación codificado en Base64 y completar el registro.

Una vez dentro del portal, se analizaron las peticiones HTTP con Burp Suite y se identificaron las rutas de la API REST.

![Evidencia 10](images/11.png)

![Evidencia 11](images/12.png)

![Evidencia 12](images/13.png)

![Evidencia 13](images/14.png)

## 3. Explotación

### 3.1. Control de acceso

Las respuestas de la API mostraron un control de autorización insuficiente en la gestión de usuarios. Se comprobó que era posible obtener permisos administrativos.

![Evidencia 14](images/15.png)

![Evidencia 15](images/16.png)

![Evidencia 16](images/17.png)

### 3.2. Acceso inicial

La funcionalidad de generación de VPN presentaba una inyección de comandos. Las pruebas en el laboratorio confirmaron la ejecución de comandos y el acceso como `www-data`.

![Evidencia 17](images/18.png)

![Evidencia 18](images/19.png)

![Evidencia 19](images/20.png)

![Evidencia 20](images/21.png)

Se estabilizó la terminal para facilitar la interacción con el sistema.

![Evidencia 21](images/22.png)

### 3.3. Acceso como usuario

Durante la revisión de los archivos de la aplicación se encontró un fichero `.env` con credenciales. Se comprobó su reutilización mediante SSH y se obtuvo la flag de usuario.

![Evidencia 22](images/23.png)

![Evidencia 23](images/24.png)

![Evidencia 24](images/25.png)

## 4. Escalada de privilegios

Se identificó la versión del kernel mediante `uname -a`. El documento original muestra el uso de CVE-2023-0386, una vulnerabilidad de OverlayFS relacionada con el mapeo de identificadores de usuario.

![Evidencia 25](images/26.png)

La máquina no disponía de acceso a Internet, por lo que se transfirieron los archivos de prueba desde el equipo del laboratorio. Las evidencias muestran que la escalada tuvo éxito.

![Evidencia 26](images/27.png)

![Evidencia 27](images/28.png)

![Evidencia 28](images/29.png)

![Evidencia 29](images/30.png)

## 5. Máquina comprometida

Se confirmó el acceso como `root` y se localizó la flag final. Ambas flags se han ocultado para la publicación.

![Evidencia 30](images/31.png)
