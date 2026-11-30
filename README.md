# Proyecto 2 - Servidor web Linux

## Objetivo

Instalar, configurar y mantener un servidor web Nginx en Ubuntu.

## Comandos básicos de Linux

- `mkdir`: crear directorios.
- `cd`: cambiar de directorio.
- `pwd`: mostrar la ruta actual.
- `ls -l`: listar archivos y permisos.
- `nano`: editar archivos.
- `sudo`: ejecutar comandos como administrador.

## Instalación de Nginx

- `sudo apt update`: actualizar el listado de paquetes.
- `sudo apt install nginx`: instalar Nginx.
- `nginx -v`: consultar la versión.

## Gestión del servidor

- `systemctl status nginx`: comprobar el estado.
- `sudo systemctl start nginx`: iniciar el servicio.
- `sudo systemctl stop nginx`: detener el servicio.
- `sudo systemctl restart nginx`: reiniciar el servicio.

## Permisos

- `chmod 644`: lectura y escritura para el propietario y lectura para los demás.
- `chmod 755`: permisos completos para el propietario y lectura y ejecución para los demás.

## Diagnóstico de incidencias

- `sudo ss -tlnp`: consultar puertos en escucha.
- `curl -i http://localhost`: comprobar la respuesta HTTP.
- `sudo tail -n 10 /var/log/nginx/error.log`: consultar los últimos errores.

## Rutas importantes

- `/var/www/html/`: archivos de la web.
- `/var/log/nginx/`: registros del servidor.
- `/etc/nginx/`: configuración de Nginx.

## Consultar documentación

- `history`: consultar comandos anteriores.
- `man`: consultar manuales.
- `--help`: consultar ayuda de un comando.

## Resultado

Servidor web funcionando en el puerto 80 y respuesta HTTP 200 OK. Incidencias de servicio y permisos resueltas.
