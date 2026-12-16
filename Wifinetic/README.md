# Wifinetic

![Wifinetic](images/17.png)

## Información de la máquina

- **Plataforma:** Hack The Box
- **Sistema operativo:** Linux
- **Dificultad:** Easy
- **IP del laboratorio:** `10.10.11.247`

## Técnicas utilizadas

- Enumeración de servicios con Nmap.
- Acceso anónimo mediante FTP.
- Análisis de copias de seguridad de OpenWrt.
- Identificación de reutilización de credenciales.
- Enumeración de interfaces inalámbricas y servicios Linux.
- Análisis de WPS con Reaver en un entorno simulado.

## 1. Enumeración

Empezamos con un escaneo de puertos. Encontramos tres servicios: FTP (21), SSH (22) y DNS (53).

![Puertos abiertos](images/10.png)

El análisis de servicios confirmó que FTP permitía el acceso anónimo.

![Servicios](images/08.png)

## 2. Análisis de FTP y de la copia de seguridad

Accedimos al servicio FTP y encontramos varios documentos y una copia de seguridad comprimida.

![Listado FTP](images/11.png)

Descargamos los archivos para analizarlos localmente.

![Descarga](images/02.png)

Al descomprimir la copia de seguridad de OpenWrt encontramos archivos de configuración del sistema.

![Contenido de la copia](images/12.png)

El archivo `/etc/passwd` permitió identificar las cuentas del sistema. La configuración inalámbrica contenía una contraseña en texto claro.

![Cuentas del sistema](images/09.png)

## 3. Acceso inicial

La reutilización de credenciales permitió acceder mediante SSH como `netadmin`. Una vez dentro, encontramos la primera flag.

![Acceso como usuario](images/04.png)

## 4. Escalada de privilegios

Como la máquina estaba relacionada con redes inalámbricas, examinamos las interfaces disponibles.

![Interfaces](images/07.png)

Revisamos el estado de los servicios y comprobamos que `wpa_supplicant` estaba activo.

![Servicios del sistema](images/05.png)

![Estado del servicio](images/01.png)

La configuración inalámbrica mostraba un punto de acceso y varias interfaces en modo cliente y monitor.

![Configuración inalámbrica](images/13.png)

Entre las herramientas instaladas encontramos Reaver. El análisis de WPS en el laboratorio permitió recuperar una contraseña que también se utilizaba para la cuenta root.

![Herramientas instaladas](images/06.png)

## 5. Máquina comprometida

Finalmente conseguimos acceso como root y localizamos el archivo `root.txt`.

![Acceso como root](images/03.png)

**¡Máquina comprometida!**
