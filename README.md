# Documentación Zabbix Server - Version 1.5

## Información General

Esta documentación contiene toda la información necesaria para replicar el servidor de pruebas Zabbix en un entorno de producción.

**Fecha de documentación:** 10 de diciembre de 2025  
**Servidor de origen:** 10.9.8.59  
**Usuario:** zabbix

---

## Contenido de la Documentación

1. **[01-System-Configuration.md](01-System-Configuration.md)** - Configuración del sistema operativo y paquetes instalados
2. **[02-Zabbix-Server-Configuration.md](02-Zabbix-Server-Configuration.md)** - Configuración completa del servidor Zabbix
3. **[03-Python-Scripts.md](03-Python-Scripts.md)** - Documentación de todos los scripts Python utilizados
4. **[04-Database-Configuration.md](04-Database-Configuration.md)** - Configuración de base de datos PostgreSQL y MariaDB
5. **[05-Deployment-Guide.md](05-Deployment-Guide.md)** - Guía paso a paso para desplegar en producción
6. **[06-Template-Export-Guide.md](06-Template-Export-Guide.md)** - Guía para exportar e importar plantillas

---

## Stack Tecnológico

### Software Principal
- **Zabbix Server:** 8.0.0~alpha1-1+debian13 (PostgreSQL backend)
- **Zabbix Frontend:** 8.0.0~alpha1-1+debian13 (PHP)
- **Zabbix Agent2:** 8.0.0~alpha1-1+debian13
- **Sistema Operativo:** Debian GNU/Linux 13

### Base de Datos
- **PostgreSQL:** Backend principal de Zabbix
- **MariaDB:** 11.8.3-0+deb13u1 (Cliente y Servidor)

### Python y Librerías
- **Python:** 3.13.5
- **pyzabbix:** 1.3.1 (API de Zabbix)
- **pynetbox:** 7.4.1 (Integración con NetBox)
- **requests:** 2.32.3+dfsg-5
- **urllib3:** 2.3.0-3

### Servidor Web
- **Nginx:** Configurado como proxy reverso
- **PHP-FPM:** Para Zabbix Frontend

---

## Scripts Python Identificados

1. **organize_templates.py** - Organiza y crea grupos de plantillas en Zabbix
2. **dm.py** - Monitor de dominios
3. **makemd.py** - Utilidad para generación de documentación
4. **postfix_ge** - Scripts relacionados con Postfix
5. **make_mo.sh** - Script de compilación de localización

---

## Estructura de Directorios Importantes

```
/etc/zabbix/
├── zabbix_server.conf          # Configuración principal del servidor
├── zabbix_agent2.conf          # Configuración del agente
├── nginx.conf                  # Configuración de Nginx para Zabbix
├── php-fpm.conf               # Configuración de PHP-FPM
├── web/
│   └── zabbix.conf.php        # Configuración web de Zabbix
└── zabbix_server.d/           # Configuraciones adicionales

/home/zabbix/
├── organize_templates.py       # Script principal de organización
└── [otros scripts]

/var/log/zabbix/
└── zabbix_server.log          # Logs del servidor

/var/log/snmptrap/
└── snmptrap.log               # Logs de SNMP traps
```

---

## Servicios en Ejecución

- **zabbix-server2.service** - Servidor Zabbix
- **postgresql@17-main.service** - Base de datos PostgreSQL
- **nginx.service** - Servidor web y proxy reverso

---

## Próximos Pasos

1. Revisar cada documento de configuración
2. Exportar plantillas actuales desde Zabbix
3. Preparar servidor de producción
4. Seguir la guía de despliegue paso a paso
5. Importar plantillas y configuraciones
6. Verificar funcionamiento

---

## Notas Importantes

> [!WARNING]
> Las credenciales en esta documentación son del servidor de pruebas. **DEBEN SER CAMBIADAS** en el servidor de producción.

> [!IMPORTANT]
> Esta es una versión alpha de Zabbix (8.0.0~alpha1). Considerar usar una versión estable para producción.

---

## Soporte y Contacto

Para cualquier duda sobre esta documentación, referirse a los archivos individuales que contienen información detallada de cada componente.
