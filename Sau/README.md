# Sau

## Información de la máquina

- Plataforma: Hack The Box
- Sistema: Linux
- Dificultad: Easy

## Técnicas utilizadas

- Enumeración de puertos y servicios con Nmap.
- SSRF en Request Baskets (CVE-2023-27163).
- Inyección de comandos en Maltrail v0.53.
- Escalada de privilegios mediante sudo y el paginador de systemctl.

## 1. Enumeración

Tras conectar la VPN de HTB, comprobamos la conectividad y realizamos un escaneo con Nmap. Se identificaron los puertos 22 (SSH) y 55555, que devolvía respuestas HTTP. Un escaneo adicional mostró los puertos 80 y 8338 como filtrados.

![Evidencia 01](images/01.png)

![Evidencia 02](images/02.png)

![Evidencia 03](images/03.png)

![Evidencia 07](images/07.png)

## 2. Análisis de la aplicación web

En el puerto 55555 encontramos Request Baskets. La revisión de la aplicación y su versión permitió identificar CVE-2023-27163, una vulnerabilidad SSRF que permite al servidor realizar solicitudes hacia otros recursos.

![Evidencia 04](images/04.png)

![Evidencia 05](images/05.png)

![Evidencia 06](images/06.png)

## 3. Explotación

En el laboratorio comprobamos el funcionamiento de las cestas y el reenvío de solicitudes. La prueba permitió identificar un servicio interno, Maltrail v0.53. El análisis del servicio reveló una inyección de comandos en el inicio de sesión. Se obtuvo acceso como el usuario `puma`, se estabilizó la terminal y se localizó la flag de usuario.

![Evidencia 09](images/09.png)

![Evidencia 10](images/10.png)

![Evidencia 11](images/11.png)

![Evidencia 12](images/12.png)

![Evidencia 13](images/13.png)

![Evidencia 14](images/14.png)

![Evidencia 15](images/15.png)

![Evidencia 16](images/16.png)

![Evidencia 17](images/17.png)

## 4. Escalada de privilegios

Se revisaron la versión del sistema y los permisos de sudo. El usuario podía consultar el estado de trail.service con privilegios elevados. El paginador asociado permitió obtener una sesión con privilegios de root.

![Evidencia 19](images/19.png)

![Evidencia 20](images/20.png)

## 5. Máquina comprometida

Se consiguió acceso como root y se completó la máquina. Las flags no se publican.

![Evidencia 22](images/22.png)

