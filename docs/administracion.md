# Administración del servidor de Náutica Bahía


## 1. Arquitectura del sistema

La práctica utiliza Docker Compose para ejecutar dos servicios:

| Servicio | Contenedor | Función | Puerto del equipo |
|---|---|---|---|
| Nginx | `web-herreros` | Servidor web de Náutica y Tienda | 8090 (HTTP) y 8453 (HTTPS) |
| SFTP | `sftp-herreros` | Transferencia segura de archivos | 2222 |

Los sitios web son:

- `nautica.local`: sitio corporativo servido mediante HTTPS.
- `tienda.local`: tienda servida mediante HTTP.

Nginx sirve los archivos de `sites/nautica` y `sites/tienda`. El servicio SFTP permite actualizar esos archivos mediante los usuarios `webnautica` y `webtienda`.

## 2. Configuración y mantenimiento

Los principales archivos de configuración son:

- `docker-compose.yml`: define los contenedores, puertos y volúmenes.
- `nginx/conf.d/sitios.conf`: configura los servidores virtuales y las redirecciones.
- `nginx/auth/htpasswd`: almacena el usuario y la contraseña cifrada para el acceso privado.
- `nginx/certs/nautica.crt`: certificado utilizado por HTTPS.
- `nginx/certs/nautica.key`: clave privada del certificado.
- `sites/nautica/` y `sites/tienda/`: contienen los archivos de las páginas web.

Para comprobar la configuración de Nginx:

```bash
docker compose exec web nginx -t
```

Para recargar Nginx después de modificar su configuración:

```bash
docker compose exec web nginx -s reload
```

Para consultar el estado de los contenedores:

```bash
docker compose ps
```

## 3. Sitios web y certificado

Los nombres configurados son `nautica.local` y `tienda.local`.

El sitio Náutica utiliza HTTPS y el certificado autofirmado tiene como fecha de caducidad el **3 de diciembre de 2027**.

Para renovarlo, se debe generar un nuevo certificado y su clave privada, actualizar los archivos correspondientes y recargar Nginx.

En un entorno real se utilizaría un certificado emitido por una autoridad certificadora de confianza.

## 4. Medidas de seguridad

Se han aplicado las siguientes medidas:

- Ocultación de la versión de Nginx mediante `server_tokens off`.
- Rechazo de solicitudes dirigidas a nombres de servidor desconocidos.
- Redirección del sitio Náutica de HTTP a HTTPS.
- Protección de `/admin/` mediante autenticación básica.
- Uso de SFTP para transferir archivos de forma cifrada.
- Autenticación mediante claves SSH.
- Separación de los usuarios mediante directorios chroot.
- La clave privada SSH no debe compartirse ni subirse a repositorios públicos.

## 5. Registros y monitorización

Los registros de Nginx se almacenan en la carpeta `logs/` del proyecto.

Se utilizan registros independientes para cada sitio:

- `logs/nautica.access.log`
- `logs/nautica.error.log`
- `logs/tienda.access.log`
- `logs/tienda.error.log`

Se pueden consultar las peticiones y los errores para detectar problemas, accesos no autorizados y rutas inexistentes.

También se ha generado un informe HTML con GoAccess en:

`logs/informe.html`

En las pruebas realizadas se registraron 7 peticiones: 5 respuestas 200, una respuesta 404 y una respuesta 401. La ruta inexistente probada fue `/no-existe` y el acceso sin credenciales a `/admin/` produjo el 401.

En producción convendría revisar los registros periódicamente y configurar alertas ante errores o accesos sospechosos.

## 6. Problemas encontrados y soluciones

Durante la práctica se encontraron varios problemas:

- **Conversión de rutas en Git Bash:** algunos comandos de Docker y OpenSSL interpretaban las rutas de Windows. Se solucionó utilizando `MSYS_NO_PATHCONV=1` cuando fue necesario.
- **Acceso a los sitios:** fue necesario enviar el encabezado `Host` correcto para que Nginx seleccionara el servidor virtual correspondiente.
- **Certificado autofirmado:** el navegador mostró una advertencia porque el certificado no está emitido por una autoridad certificadora reconocida.
- **Autenticación SFTP:** se comprobó que la autenticación mediante clave SSH funciona y que el acceso mediante contraseña está rechazado.
- **Aislamiento SFTP:** se comprobó que el usuario `webtienda` no puede acceder al directorio de `webnautica`.
- **Archivos web:** se prepararon los archivos de actualización fuera de las carpetas publicadas y se transfirieron mediante SFTP.

## 7. Requisitos para producción

Para utilizar este sistema en producción sería necesario:

1. Registrar un dominio real y configurar sus registros DNS.
2. Obtener un certificado HTTPS emitido por una autoridad certificadora de confianza.
3. Configurar el firewall para permitir únicamente los puertos necesarios.
4. Restringir el acceso SSH/SFTP a los usuarios autorizados.
5. Realizar copias de seguridad periódicas de las páginas, configuraciones y datos necesarios.
6. Proteger las claves privadas y evitar que se publiquen en repositorios.
7. Monitorizar los registros y actualizar periódicamente los contenedores y sus componentes.

