# Política de copias de seguridad

## 1. Objetivo

Establecer un procedimiento para proteger las bases de datos y los archivos importantes del servidor, y permitir su recuperación ante fallos o pérdidas de información.

## 2. Información que se debe copiar

- Base de datos `empresa_web`.
- Base de datos `empresa_gestion`.
- Archivos de la página web.
- Archivos de configuración necesarios para reconstruir los servicios.
- Documentación específica del servidor.

No se deben incluir contraseñas en texto claro dentro de las copias almacenadas en el repositorio Git.

## 3. Frecuencia y retención propuesta

| Tipo de copia | Frecuencia | Retención inicial |
|---|---|---|
| Bases de datos | Diaria | 7 copias diarias. |
| Archivos web | Diaria | 7 copias diarias. |
| Copia completa | Semanal | 4 copias semanales. |

### Justificación de la periodicidad

Se establece una frecuencia diaria para las bases de datos y los archivos web porque contienen información que puede cambiar durante la actividad habitual de la empresa.

De esta forma, se dispone de una copia reciente y se reduce la posible pérdida de información ante un fallo.

También se realizan copias completas semanales para conservar versiones de referencia de toda la infraestructura y facilitar su recuperación.

Esta combinación permite disponer de copias recientes y de otras que cubren periodos más amplios.

Esta política es una propuesta inicial. El cliente deberá confirmar los periodos de retención, el horario y el tiempo máximo aceptable de pérdida de datos.

## 4. Exportar las bases de datos

Ejemplo de exportación de las dos bases de datos:

```bash
mkdir -p "$HOME/copias"

mysqldump --single-transaction empresa_web > "$HOME/copias/empresa_web.sql"

mysqldump --single-transaction empresa_gestion > "$HOME/copias/empresa_gestion.sql"
```

En un entorno real, la autenticación se configurará de forma segura. No se recomienda escribir contraseñas directamente en la línea de comandos.

## 5. Copiar los archivos

Ejemplo de copia del directorio web:

```bash
rsync -a --delete /var/www/ "$HOME/copias/www/"
```

La opción `--delete` elimina del destino los archivos que ya no existen en el origen. Debe utilizarse únicamente cuando el destino sea exclusivo para esa copia y se haya comprobado la ruta.

## 6. Almacenamiento y protección

- Mantener al menos una copia fuera del servidor principal.
- Restringir los permisos de lectura de las copias.
- Cifrar las copias cuando contengan información sensible.
- Evitar que un fallo del servidor afecte también a todas las copias.
- Comprobar periódicamente que los archivos generados no están vacíos ni dañados.

## 7. Restauración de ejemplo

Para restaurar una base de datos, primero debe existir la base de datos de destino y debe comprobarse que se está utilizando el archivo correcto.

```bash
mariadb empresa_web < "$HOME/copias/empresa_web.sql"
```

La restauración puede modificar los datos existentes. Debe realizarse con autorización y, preferiblemente, en un entorno de prueba.

## 8. Automatización

La ejecución diaria podrá programarse mediante `cron` o un temporizador de `systemd`.

El proceso deberá registrar su resultado y avisar al administrador si falla.

La automatización definitiva debe incluir:

- Directorio de destino controlado.
- Gestión segura de credenciales.
- Rotación de copias antiguas.
- Registro de errores y resultados.
- Copia externa y comprobaciones de integridad.

### Política de conservación y eliminación

Se establece inicialmente el siguiente periodo de conservación:

- Copias diarias: se conservarán durante 7 días.
- Copias semanales: se conservarán durante 4 semanas.

Cuando se supere el periodo establecido, se eliminarán las copias más antiguas para liberar espacio de almacenamiento.

La eliminación se realizará durante el proceso de rotación, comprobando previamente que existen copias más recientes y válidas.

## 9. Pruebas

Una copia no se considera válida únicamente porque el comando haya terminado.

Se debe realizar una restauración de prueba y verificar que la aplicación puede consultar los datos recuperados.

Después de restaurar una copia de seguridad se comprobará:

- Que los archivos se han recuperado correctamente.
- Que las bases de datos contienen la información esperada.
- Que los servicios necesarios funcionan correctamente.
- Que la aplicación puede acceder a las bases de datos.
- Que la página web funciona correctamente.