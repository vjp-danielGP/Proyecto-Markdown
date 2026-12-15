# Instalación y configuración del servidor web

## 1. Objetivo

Documentar la preparación de Apache y PHP en Ubuntu Server 22.04 para alojar la página web de la empresa.

## 2. Requisitos previos

- Ubuntu Server 22.04 actualizado.
- Acceso a una cuenta con permisos `sudo`.
- Conectividad de red.
- Nombre de dominio, si la web va a publicarse con uno.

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

## 7. HTTPS

La web debe utilizar HTTPS.

Una opción habitual es obtener un certificado TLS mediante Let's Encrypt y Certbot. Antes de hacerlo se necesita un dominio válido que apunte al servidor.

## 8. Comprobaciones

- Apache aparece como activo.
- La página de prueba se muestra correctamente.
- PHP se ejecuta correctamente.
- El VirtualHost apunta al directorio esperado.
- No quedan archivos de diagnóstico como `info.php`.
- El acceso HTTPS está previsto antes de publicar la web.

## 9. Mantenimiento

Consultar los registros de Apache en `/var/log/apache2/` y aplicar actualizaciones de seguridad periódicamente.