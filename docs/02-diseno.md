# 02. Diseño de la infraestructura

## 1. Propuesta general

Se propone una infraestructura inicial con un servidor Ubuntu Server 21.04 que aloja Apache, PHP y el motor de base de datos.

El acceso administrativo se realiza mediante SSH y el tráfico se controla con UFW.

## 2. Diagrama de red

```mermaid
flowchart TD
    Internet((Internet))
    Usuarios[Usuarios de la empresa y visitantes]
    Router[Router / cortafuegos]
    Server[Servidor Ubuntu Server 21.04]
    Certbot para SSL
    Apache[Apache + PHP]
    DB[(MySQL / MariaDB)]
    SSH[Administración SSH]
    Monitor[Netdata]
    Backup[Almacenamiento de copias]

    Internet --> Router
    Usuarios --> Router
    Administrador --> Router --> |SSH (22)| Servidor

    Router --> |HTTP (80) / HTTPS (443)| Apache
    Apache --> DB (conexión interna)
    SSH --> Server
    Server --> Apache
    Server --> DB
    Server --> Monitor
    DB -->|Copias programadas| Backup
```

La base de datos solo permitirá conexiones internas desde el servidor web Apache. No estará expuesta directamente a Internet, evitando así accesos externos no autorizados.