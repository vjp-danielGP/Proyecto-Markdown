# 02. Diseño de la infraestructura

## 1. Propuesta general

Se propone una infraestructura inicial con un servidor Ubuntu Server 21.04 que aloja Apache, PHP y el motor de base de datos.

Se incorpora HAProxy como balanceador de carga delante del servidor Apache. Su función es recibir las peticiones HTTP y HTTPS de los usuarios y distribuirlas hacia los servidores web disponibles.

El acceso administrativo se realiza mediante SSH y el tráfico se controla con UFW.

## 2. Diagrama de red

```mermaid
flowchart TD
    Internet((Internet))
    Usuarios[Usuarios de la empresa y visitantes]
    Router[Router / cortafuegos]
    HAProxy[HAProxy - Balanceador de carga]
    Server[Servidor Ubuntu Server 21.04]
    Apache[Apache + PHP]
    DB[(MySQL / MariaDB)]
    SSH[Administración SSH]
    Monitor[Netdata]
    Backup[Almacenamiento de copias]

    Internet --> Router
    Usuarios --> Router
    Administrador[Administrador] --> Router
    Router -->|SSH (22)| SSH
    Router -->|HTTP (80) / HTTPS (443)| HAProxy
    HAProxy -->|Peticiones web| Apache
    SSH --> Server
    Server --> Apache
    Server --> DB
    Server --> Monitor
    DB -->|Copias programadas| Backup
```

La base de datos solo permitirá conexiones internas desde el servidor web Apache. No estará expuesta directamente a Internet, evitando así accesos externos no autorizados.

HAProxy estará situado delante de Apache y será el punto de entrada del tráfico web. De esta forma, podrá distribuir las peticiones entre los servidores web disponibles y comprobar su estado para evitar enviar tráfico a servidores que no estén funcionando correctamente.

## 3. Tabla de componentes

| Componente | Función |
|---|---|
| Ubuntu Server 21.04 | Sistema operativo del servidor. |
| HAProxy | Balanceador de carga que distribuye las peticiones web. |
| Apache | Servidor web que atiende las peticiones recibidas. |
| PHP | Procesamiento de aplicaciones web. |
| MySQL / MariaDB | Gestión de las bases de datos. |
| SSH | Administración remota del servidor. |
| UFW | Control del tráfico de red mediante reglas de firewall. |
| Netdata | Monitorización del estado y rendimiento del servidor. |
| Almacenamiento de copias | Conservación de las copias de seguridad. |