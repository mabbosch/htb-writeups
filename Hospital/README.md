# Hospital

## Información de la máquina

- Plataforma: Hack The Box
- Dificultad: Medium
- Entorno: Windows y servidor web Linux

## Técnicas utilizadas

- Enumeración de puertos y directorios web.
- Validación insuficiente de archivos subidos.
- Escalada local en Linux (GameOver(lay)).
- Auditoría de hashes con John the Ripper.
- Análisis del correo y de Ghostscript (CVE-2023-36664).
- Revisión de permisos de XAMPP y escalada a SYSTEM.

## 1. Enumeración

Tras conectarnos a la VPN, comprobamos la conectividad y organizamos los directorios de trabajo. Realizamos un escaneo inicial con Nmap.

![Evidencia 1](images/01.png)

El escaneo muestra numerosos puertos abiertos. Mientras se identifican los servicios, revisamos la aplicación web.

Encontramos un panel de inicio de sesión.

![Evidencia 2](images/02.png)

Realizamos una búsqueda de directorios con Dirsearch.

![Evidencia 3](images/03.png)

## 2. Análisis de la aplicación web

Encontramos un formulario de registro y, tras acceder, un panel de subida de archivos.

![Evidencia 4](images/04.png)

## 3. Explotación

Las pruebas muestran que el filtro de extensiones rechaza PHP, pero acepta PHAR. Esta validación insuficiente permitió obtener ejecución de comandos en el servidor web del laboratorio.

![Evidencia 5](images/05.png)

La sesión inicial se obtuvo como www-data.

![Evidencia 6](images/06.png)

Se estabilizó la terminal para continuar con la enumeración local.

## 4. Escalada de privilegios en Linux

Identificamos el sistema operativo: Ubuntu 23.04 (Lunar Lobster).

![Evidencia 7](images/07.png)

La investigación del sistema llevó a GameOver(lay), asociado a CVE-2023-2640 y CVE-2023-32629.

![Evidencia 8](images/08.png)

La prueba de escalada local permitió obtener privilegios root en el servidor Linux. En una ejecución anterior se produjo un conflicto con un directorio existente.

![Evidencia 9](images/09.png)

## 5. Acceso al correo y transición a Windows

La revisión de /etc/shadow permitió identificar el hash de la cuenta del doctor Williams.

John the Ripper recuperó la contraseña de laboratorio a partir de un hash SHA512crypt.

Las credenciales resultaron válidas en el correo web. Un mensaje mencionaba archivos EPS y Ghostscript, lo que orientó la siguiente fase.

![Evidencia 10](images/10.png)

## 6. Explotación de Ghostscript

Identificamos CVE-2023-36664, una vulnerabilidad de Ghostscript relacionada con la ejecución de comandos al procesar archivos PostScript.

La prueba documentada con Ghostscript permitió obtener una sesión en Windows como el doctor Brown.

![Evidencia 11](images/11.png)

Se localizó la primera flag, cuyo valor no se reproduce.

## 7. Escalada de privilegios en Windows

Identificamos una instalación de XAMPP y revisamos los permisos del directorio htdocs.

La salida de icacls mostró permisos de escritura en el directorio web.

![Evidencia 12](images/12.png)

La configuración de permisos permitió demostrar una escalada de privilegios en el servidor web Windows.

La comprobación de identidad confirmó la ejecución como NT AUTHORITY\SYSTEM.

![Evidencia 13](images/13.png)

## 8. Máquina comprometida

Se localizó la flag final. Máquina comprometida.

