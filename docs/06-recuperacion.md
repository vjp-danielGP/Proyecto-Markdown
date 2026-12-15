# Plan de recuperación ante desastres

## 1. Objetivo

Establecer una guía inicial para recuperar los servicios de la empresa ante una avería, pérdida de datos o compromiso de seguridad.

## 2. Servicios prioritarios

| Prioridad | Servicio | Motivo |
|---|---|---|
| Alta | Base de datos | La web y la gestión interna dependen de los datos. |
| Alta | Apache y PHP | Permiten publicar la página web. |
| Alta | Acceso administrativo | Necesario para diagnosticar y recuperar el servidor. |
| Media | Monitorización | Facilita el seguimiento tras la recuperación. |

## 3. Tipos de incidente

- Fallo del servidor o del disco.
- Pérdida o corrupción de una base de datos.
- Error de configuración de Apache, PHP o UFW.
- Indisponibilidad de la red.
- Acceso no autorizado.
- Eliminación accidental de archivos.

## 4. Procedimiento general

1. Registrar la incidencia y la hora de detección.
2. Determinar qué servicios y usuarios están afectados.
3. Avisar al responsable de la empresa.
4. Evitar acciones que puedan empeorar la pérdida de datos.
5. Identificar una copia de seguridad válida.
6. Recuperar primero los componentes prioritarios.
7. Verificar los servicios y la integridad de los datos.
8. Documentar las acciones y comunicar la recuperación.

## 5. Recuperar las bases de datos

Antes de restaurar, identificar la copia correcta y conservar, si es posible, una copia del estado actual.

Ejemplo para restaurar la base de datos web:

```bash
mariadb empresa_web < /ruta/de/copia/empresa_web.sql
```

Repetir el procedimiento para `empresa_gestion` utilizando su propio archivo de copia.

Comprobar después que las aplicaciones pueden conectarse y consultar los datos.

## 6. Recuperar los archivos web

Restaurar los archivos desde la copia seleccionada.

Ejemplo orientativo con `rsync`:

```bash
rsync -a /ruta/de/copia/www/ /var/www/
```

Comprobar los propietarios, permisos y configuración de Apache antes de volver a publicar el servicio.

## 7. Comprobaciones posteriores

- Apache está activo y responde.
- PHP se ejecuta correctamente.
- Las dos bases de datos están disponibles.
- Las aplicaciones acceden a sus respectivas bases de datos.
- SSH funciona desde el origen autorizado.
- UFW mantiene únicamente las reglas necesarias.
- Netdata vuelve a mostrar métricas.
- Se genera una nueva copia después de recuperar el servicio.

## 8. Seguridad tras un incidente

Si existe sospecha de acceso no autorizado:

- Aislar el sistema afectado cuando sea necesario.
- Cambiar las credenciales comprometidas.
- Revisar usuarios, claves SSH y registros.
- Corregir la vulnerabilidad antes de volver a exponer el servicio.
- No restaurar una copia potencialmente comprometida sin analizarla.

## 9. Datos pendientes de acordar con el cliente

| Parámetro | Descripción |
|---|---|
| RPO | Pérdida máxima de datos aceptable. |
| RTO | Tiempo máximo objetivo para recuperar el servicio. |
| Responsable | Persona que autoriza y coordina la recuperación. |
| Ubicación de copias | Ubicación donde se almacenan. |
| Contactos | Personas a las que se debe avisar durante una incidencia. |

Estos valores deben acordarse con la empresa.

## 10. Revisión del plan

El plan debe revisarse cuando cambie la infraestructura y después de cada incidente importante.

También se realizarán pruebas periódicas de restauración para comprobar que los procedimientos siguen siendo válidos.