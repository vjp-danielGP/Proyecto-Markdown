# Instalación y configuración del servidor web

## 1. Objetivo

Documentar la preparación de Apache y PHP en Ubuntu Server 22.04 para alojar la página web de la empresa, incorporando HAProxy como balanceador de carga delante del servidor web.

## 2. Requisitos previos

- Ubuntu Server 22.04 actualizado.
- Acceso a una cuenta con permisos `sudo`.
- Conectividad de red.
- Nombre de dominio, si la web va a publicarse con uno.
- HAProxy instalado y configurado en el servidor que actuará como balanceador.

## 3. Actualizar el sistema

```bash
sudo apt update
sudo apt upgrade -y
```

## 4. Instalar Apache y PHP

```bash
sudo apt install apache2 php libapache2-mod-php -y
```

Comprobar el estado del servicio:

```bash
sudo systemctl status apache2
```

Habilitarlo al arrancar:

```bash
sudo systemctl enable --now apache2
```

## 5. Comprobar PHP

Crear un archivo de prueba:

```bash
echo "<?php phpinfo(); ?>" | sudo tee /var/www/html/info.php
```

Abrir `http://IP_DEL_SERVIDOR/info.php` desde un navegador autorizado.

**Importante:** eliminar el archivo de prueba al terminar, porque muestra información del entorno.

```bash
sudo rm /var/www/html/info.php
```

## 6. Directorio de la web

La ruta predeterminada de Apache en Ubuntu es `/var/www/html`.

Para un proyecto real se recomienda crear un directorio específico y configurar un VirtualHost.

Ejemplo de archivo `/etc/apache2/sites-available/empresa.conf`:

```apache
<VirtualHost *:80>
    ServerName www.ejemplo.com
    DocumentRoot /var/www/empresa

    <Directory /var/www/empresa>
        AllowOverride None
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/empresa-error.log
    CustomLog ${APACHE_LOG_DIR}/empresa-access.log combined
</VirtualHost>
```

Activar el sitio y comprobar la configuración:

```bash
sudo a2ensite empresa.conf
sudo apache2ctl configtest
sudo systemctl reload apache2
```

El dominio `www.ejemplo.com` es un ejemplo y debe sustituirse por el dominio real.

## 7. Instalación y configuración de HAProxy

HAProxy actuará como balanceador de carga delante de Apache. Recibirá las peticiones de los usuarios y las distribuirá entre los servidores web disponibles.

Instalar HAProxy:

```bash
sudo apt update
sudo apt install haproxy -y
```

Habilitar el servicio:

```bash
sudo systemctl enable --now haproxy
```

Editar su archivo de configuración:

```bash
sudo nano /etc/haproxy/haproxy.cfg
```

Añadir una configuración básica de frontend y backend:

```haproxy
frontend servidor_web
    bind *:80
    default_backend servidores_apache

backend servidores_apache
    balance roundrobin
    option httpchk GET /
    server apache1 192.168.1.20:80 check
    server apache2 192.168.1.21:80 check
```

En esta configuración:

- `frontend` recibe las peticiones HTTP en el puerto 80.
- `backend` identifica los servidores Apache disponibles.
- `balance roundrobin` distribuye las peticiones de forma rotativa.
- `option httpchk GET /` permite comprobar el estado de los servidores.
- `server` indica la dirección IP y el puerto de cada servidor Apache.

Las direcciones IP son ejemplos y deben sustituirse por las de los servidores reales.

Comprobar la configuración y reiniciar HAProxy:

```bash
sudo haproxy -c -f /etc/haproxy/haproxy.cfg
sudo systemctl restart haproxy
sudo systemctl status haproxy
```

Los servidores Apache deben permitir las conexiones procedentes del balanceador.

## 8. HTTPS

La web debe utilizar HTTPS.

Una opción habitual es obtener un certificado TLS mediante Let's Encrypt y Certbot. Antes de hacerlo se necesita un dominio válido que apunte al balanceador.

La configuración de HTTPS deberá realizarse en HAProxy cuando este actúe como punto de entrada del tráfico seguro.

## 9. Comprobaciones

- Apache aparece como activo.
- La página de prueba se muestra correctamente.
- PHP se ejecuta correctamente.
- El VirtualHost apunta al directorio esperado.
- No quedan archivos de diagnóstico como `info.php`.
- HAProxy aparece como activo.
- La configuración de HAProxy no presenta errores.
- Las peticiones llegan a los servidores Apache.
- El acceso HTTPS está previsto antes de publicar la web.

## 10. Mantenimiento

Consultar los registros de Apache en `/var/log/apache2/` y aplicar actualizaciones de seguridad periódicamente.

También se debe comprobar el estado de HAProxy, revisar sus registros y verificar que los servidores Apache configurados en el backend siguen disponibles.