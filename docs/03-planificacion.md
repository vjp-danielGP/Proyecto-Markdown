# 03. Planificación del proyecto

## 1. Objetivo

Organizar las tareas necesarias para desplegar y documentar la infraestructura LAMP de la empresa, incluyendo el nuevo requisito de incorporar HAProxy como balanceador de carga delante de Apache.

## 2. Fases del proyecto

| Fase | Tareas |
|---|---|
| 1. Análisis | Identificación de necesidades y requisitos de la empresa. |
| 2. Diseño | Diseño de la infraestructura, diagrama de red y selección de componentes. |
| 3. Instalación | Instalación y configuración de Ubuntu Server, Apache, PHP y MySQL/MariaDB. |
| 4. Seguridad | Configuración de SSH y UFW. |
| 5. Balanceo de carga | Instalación y configuración de HAProxy delante de Apache. |
| 6. Monitorización | Instalación y configuración de Netdata. |
| 7. Copias de seguridad | Configuración de copias automáticas y rotación. |
| 8. Operación | Documentación de las tareas de mantenimiento. |
| 9. Recuperación | Documentación de los procedimientos de recuperación. |
| 10. Revisión final | Comprobación de la documentación y preparación de la entrega. |

## 3. Diagrama de Gantt

```mermaid
gantt
    title Planificación del proyecto de infraestructura
    dateFormat YYYY-MM-DD
    axisFormat %d/%m

    section Análisis y diseño
    Análisis de requisitos          :a1, 2026-12-01, 2d
    Diseño de infraestructura       :a2, after a1, 3d

    section Instalación
    Instalación de Ubuntu y LAMP    :b1, after a2, 4d
    Configuración SSH y UFW         :b2, after b1, 2d

    section Balanceador
    Diseño de HAProxy               :c1, after b2, 1d
    Configuración de HAProxy        :c2, after c1, 2d

    section Servicios adicionales
    Monitorización                  :d1, after c2, 2d
    Copias de seguridad             :d2, after d1, 2d

    section Documentación y entrega
    Operación y recuperación        :e1, after d2, 3d
    Revisión y entrega final        :e2, after e1, 2d
```

## 4. Consideraciones

- Las tareas se realizarán siguiendo el orden de las fases del proyecto.
- La incorporación de HAProxy supone una modificación del diseño inicial y requiere actualizar la documentación de instalación y mantenimiento.
- Las tareas podrán repartirse entre los integrantes del equipo.
- La planificación podrá modificarse si aparecen nuevos requisitos durante el desarrollo.