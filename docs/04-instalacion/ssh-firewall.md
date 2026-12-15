# Acceso remoto SSH y cortafuegos UFW

## 1. Objetivo

Documentar el acceso administrativo remoto mediante SSH y el filtrado de conexiones con UFW en Ubuntu Server 22.04.

## 2. Instalar y activar SSH

```bash
sudo apt update
sudo apt install openssh-server -y
sudo systemctl enable --now ssh
sudo systemctl status ssh
```

SSH utiliza normalmente el puerto TCP 22.

## 3. Recomendaciones de seguridad para SSH

Editar la configuración:

```bash
sudo nano /etc/ssh/sshd_config
```

Para un entorno real se recomienda:

- Permitir el acceso únicamente a usuarios autorizados.
- Preferir autenticación mediante claves SSH.
- Deshabilitar el acceso directo de `root`.
- Restringir el origen de las conexiones administrativas.
- Mantener OpenSSH actualizado.

Comprobar la sintaxis y recargar el servicio:

```bash
sudo sshd -t
sudo systemctl reload ssh
```

No se debe deshabilitar la autenticación por contraseña hasta haber comprobado que el acceso mediante claves funciona.

## 4. Configurar UFW

Instalar UFW si no está disponible:

```bash
sudo apt install ufw -y
```

Establecer políticas predeterminadas:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

Permitir SSH desde la red administrativa de ejemplo:

```bash
sudo ufw allow from 192.168.1.0/24 to any port 22 proto tcp
```

Permitir tráfico web:

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

La red `192.168.1.0/24` es un ejemplo. Debe sustituirse por la red o IP administrativa real.

Activar y consultar el cortafuegos:

```bash
sudo ufw enable
sudo ufw status verbose
```

## 5. Reglas y puertos

| Puerto | Servicio | Regla prevista |
|---|---|---|
| 22/TCP | SSH | Solo red administrativa autorizada. |
| 80/TCP | HTTP | Permitir si se necesita acceso o redirección. |
| 443/TCP | HTTPS | Permitir acceso web seguro. |
| 3306/TCP | MySQL/MariaDB | No abrir a Internet. |
| 19999/TCP | Netdata | No abrir públicamente. |

## 6. Precauciones

- Añadir y comprobar la regla SSH antes de activar UFW.
- Mantener abierta la sesión SSH actual mientras se prueba una segunda conexión.
- No abrir puertos innecesarios.
- Revisar las reglas después de cada cambio.
- Disponer de acceso alternativo o consola de recuperación antes de modificar el cortafuegos en un servidor remoto.

## 7. Comprobaciones

```bash
sudo ufw status numbered
sudo systemctl status ssh
```

La administración remota debe funcionar desde el origen autorizado y quedar bloqueada desde orígenes no permitidos.

## Reglas UFW
- Permitir SSH solo desde IP de la oficina: `ufw allow from 192.168.1.0/24 to any port 22`
- Permitir tráfico web: `ufw allow 80/tcp` y `ufw allow 443/tcp`
## Configuración de firewall con UFW
- `ufw default deny incoming`
- `ufw allow 22/tcp`   # SSH para administración
- `ufw allow 80,443/tcp`  # Web
- `ufw enable`
