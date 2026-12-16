# Codify — Hack The Box

## Información de la máquina

- Plataforma: Hack The Box
- Sistema operativo: Linux
- Dificultad: Easy
- IP del laboratorio: `10.10.11.239`

## Técnicas utilizadas

- Enumeración de puertos y servicios con Nmap.
- Análisis de aplicaciones Node.js y sandbox vm2.
- Enumeración local y análisis de SQLite.
- Identificación de hashes bcrypt.
- Acceso SSH.
- Análisis de permisos sudo y comparación de patrones en Bash.

![Ficha de la máquina](images/image07.png)

## 1. Enumeración

El reconocimiento con Nmap identificó los puertos TCP 22, 80 y 3000. El análisis de servicios confirmó Apache 2.4.52 y Node.js Express; el puerto 3000 no correspondía a PPP.

![Escaneo inicial](images/image15.png)

![Identificación de servicios](images/image05.png)

## 2. Análisis de la aplicación web

La aplicación Codify ofrecía un editor para ejecutar JavaScript en una sandbox. En About us se identificó la biblioteca vm2, cuya separación del entorno de ejecución presentaba una vulnerabilidad.

![Página principal](images/image18.png)

![Editor JavaScript](images/image01.png)

## 3. Explotación y acceso inicial

La prueba de escape de la sandbox permitió obtener acceso al entorno Linux como svc. La enumeración local mostró la existencia de otro usuario, joshua.

![Sesión inicial](images/image21.png)

![Enumeración local](images/image08.png)

![Directorios web](images/image03.png)

## 4. Acceso como usuario

En el directorio de la aplicación se localizó tickets.db, una base de datos SQLite con información de usuarios. El análisis del hash bcrypt permitió recuperar una credencial del laboratorio y acceder mediante SSH como joshua. Se obtuvo la flag de usuario.

![Acceso SSH](images/image17.png)

## 5. Escalada de privilegios

La revisión de permisos sudo reveló un script de copias de seguridad MySQL ejecutado con privilegios de root. Su comparación de cadenas en Bash interpretaba la entrada como un patrón en lugar de exigir una coincidencia literal. La prueba documentada permitió recuperar la contraseña y confirmar el acceso como root.

![Permisos sudo](images/image13.png)

## 6. Máquina comprometida

Se confirmó el acceso privilegiado y se obtuvo la flag final. ¡Máquina resuelta!

![Codify completada](images/image12.png)

