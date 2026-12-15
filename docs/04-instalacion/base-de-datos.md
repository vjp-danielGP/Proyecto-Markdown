# Instalación y configuración de la base de datos

## 1. Objetivo

Definir la instalación del motor MySQL o MariaDB y la creación de dos bases de datos independientes para la empresa.

## 2. Instalación

En Ubuntu se puede instalar MariaDB desde los repositorios:

```bash
sudo apt update
sudo apt install mariadb-server -y
```

Comprobar el servicio:

```bash
sudo systemctl status mariadb
```

Habilitarlo al inicio:

```bash
sudo systemctl enable --now mariadb
```

## 3. Configuración inicial

Ejecutar el asistente de seguridad:

```bash
sudo mysql_secure_installation
```

Seguir las opciones recomendadas para reforzar la instalación.

## 4. Crear las bases de datos y usuarios

Entrar en la consola:

```bash
sudo mariadb
```

Ejecutar las siguientes sentencias:

```sql
CREATE DATABASE empresa_web
    CHARACTER SET utf8mb4
    COLLATE utf8mb4_unicode_ci;

CREATE DATABASE empresa_gestion
    CHARACTER SET utf8mb4
    COLLATE utf8mb4_unicode_ci;

CREATE USER 'usuario_web'@'localhost'
IDENTIFIED BY 'CAMBIAR_CONTRASENA_WEB';

CREATE USER 'usuario_gestion'@'localhost'
IDENTIFIED BY 'CAMBIAR_CONTRASENA_GESTION';

GRANT ALL PRIVILEGES ON empresa_web.*
TO 'usuario_web'@'localhost';

GRANT ALL PRIVILEGES ON empresa_gestion.*
TO 'usuario_gestion'@'localhost';

FLUSH PRIVILEGES;
EXIT;
```

Los textos `CAMBIAR_CONTRASENA_WEB` y `CAMBIAR_CONTRASENA_GESTION` son marcadores. Deben sustituirse por contraseñas robustas y únicas.

Nunca se deben guardar contraseñas reales en el repositorio Git.

## 5. Seguridad

- No utilizar el usuario `root` desde las aplicaciones.
- Crear cuentas distintas para cada aplicación.
- Conceder únicamente los permisos necesarios.
- Mantener el servicio accesible solo desde localhost, salvo necesidad justificada.
- No publicar el puerto 3306 en Internet.
- Guardar las credenciales fuera del repositorio.

## 6. Comprobaciones

Desde la consola de MariaDB:

```sql
SHOW DATABASES;
SELECT User, Host FROM mysql.user;
```

Comprobar que aparecen las dos bases de datos y los usuarios previstos.

## 7. Copias de seguridad

Las bases de datos deberán incluirse en la política de copias descrita en `backups.md`.

Se debe comprobar periódicamente que las copias pueden restaurarse.