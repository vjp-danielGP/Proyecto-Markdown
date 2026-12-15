# Guía de operación y mantenimiento

## 1. Objetivo

Definir las tareas habituales para mantener la infraestructura documentada en buen estado, incluyendo el balanceador de carga HAProxy.

## 2. Tareas diarias

- Comprobar que la página web responde.
- Revisar alertas de monitorización.
- Comprobar que las copias del día anterior se han generado.
- Revisar errores importantes en los registros.
- Comprobar que HAProxy está activo.
- Verificar que los servidores Apache del balanceador están disponibles.
- Anotar incidencias y actuaciones.

## 3. Tareas semanales

- Revisar el espacio libre del disco.
- Comprobar el estado de Apache, MariaDB, SSH y HAProxy.
- Revisar los intentos de acceso y los registros de seguridad.
- Verificar que las copias se almacenan correctamente.
- Revisar el consumo de CPU, memoria y red.
- Comprobar que HAProxy distribuye correctamente las peticiones entre los servidores web.

## 4. Tareas mensuales

- Planificar e instalar actualizaciones de seguridad.
- Revisar usuarios y permisos.
- Comprobar las reglas de UFW.
- Realizar una prueba de restauración.
- Revisar que la documentación sigue actualizada.
- Revisar la configuración de HAProxy y comprobar que las direcciones de los servidores Apache son correctas.

## 5. Comandos de consulta

Consultar el estado de los servicios:

```bash
sudo systemctl status apache2
sudo systemctl status mariadb
sudo systemctl status ssh
sudo systemctl status haproxy
```

Consultar el espacio de disco y la memoria:

```bash
df -h
free -h
```

Consultar las reglas del cortafuegos:

```bash
sudo ufw status verbose
```

Consultar los últimos mensajes del servicio Apache:

```bash
sudo journalctl -u apache2 -n 50
```

Consultar los últimos mensajes de HAProxy:

```bash
sudo journalctl -u haproxy -n 50
```

Comprobar la configuración de HAProxy:

```bash
sudo haproxy -c -f /etc/haproxy/haproxy.cfg
```

## 6. Gestión de actualizaciones

Antes de actualizar:

1. Revisar las actualizaciones disponibles.
2. Comprobar que existe una copia reciente.
3. Informar de la posible interrupción del servicio.
4. Aplicar las actualizaciones en una ventana de mantenimiento.
5. Comprobar que los servicios funcionan después del proceso, incluyendo HAProxy y Apache.

Comandos habituales:

```bash
sudo apt update
sudo apt list --upgradable
sudo apt upgrade
```

## 7. Gestión de incidencias

Cada incidencia debe registrar:

- Fecha y hora.
- Servicio afectado.
- Síntomas observados.
- Impacto para los usuarios.
- Diagnóstico realizado.
- Acción correctiva.
- Resultado y persona responsable.

Si HAProxy deja de funcionar, se debe comprobar su estado, revisar los registros y verificar su configuración.

Si alguno de los servidores Apache no responde, se debe revisar su disponibilidad y comprobar que HAProxy lo detecta correctamente.

Si no se puede recuperar el servicio siguiendo las tareas habituales, se aplicará el procedimiento de `06-recuperacion.md`.

## 8. Buenas prácticas

- No compartir cuentas administrativas.
- Utilizar contraseñas robustas y claves SSH.
- Aplicar el principio de mínimo privilegio.
- No modificar el servidor sin registrar el cambio.
- Mantener copias verificadas y externas.
- Proteger los registros y la información de los usuarios.
- Mantener actualizados HAProxy y Apache.
- Realizar copias de seguridad del archivo de configuración de HAProxy antes de modificarlo.