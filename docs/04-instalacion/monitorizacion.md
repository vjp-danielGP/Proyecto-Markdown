# Monitorización del sistema

## 1. Objetivo

Definir una solución para supervisar el estado del servidor, sus recursos y los servicios principales.

## 2. Herramienta propuesta

Se propone Netdata por su panel web y sus gráficos de uso de CPU, memoria, disco y red.

La herramienta permite detectar comportamientos anómalos y consultar la actividad del sistema.

## 3. Datos que se deben supervisar

| Elemento | Qué revisar | Posible incidencia |
|---|---|---|
| CPU | Porcentaje de uso y procesos | Carga elevada. |
| Memoria RAM | Memoria utilizada y disponible | Falta de memoria. |
| Disco | Espacio libre y actividad | Disco lleno. |
| Red | Tráfico entrante y saliente | Saturación. |
| Apache | Estado del servicio y peticiones | Web caída. |
| MariaDB | Estado del servicio y conexiones | Aplicación sin acceso a datos. |

## 4. Instalación

La instalación de Netdata debe realizarse siguiendo la documentación oficial correspondiente a la versión elegida.

En una implantación real se verificará el método recomendado para Ubuntu Server 22.04 y se revisarán los permisos necesarios.

## 5. Acceso al panel

Netdata utiliza habitualmente el puerto TCP 19999 para su panel web.

El acceso debe limitarse a la red interna o a los equipos administrativos autorizados.

No se debe publicar el panel de monitorización directamente en Internet sin protección adicional.

## 6. Revisiones periódicas

- Comprobar que el agente de monitorización está activo.
- Revisar el uso de CPU y memoria.
- Vigilar el espacio libre del disco.
- Comprobar el estado de Apache y MariaDB.
- Investigar picos de consumo o errores repetidos.
- Revisar que la herramienta no exponga información a usuarios no autorizados.

## 7. Respuesta ante alertas

Cuando se detecte una anomalía, el administrador debe registrar la fecha, el servicio afectado, los datos observados y las acciones realizadas.

Si la incidencia afecta a la disponibilidad, se seguirá el procedimiento de recuperación de `06-recuperacion.md`.