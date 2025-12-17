# Guía de Despliegue - Zabbix Server v1.5

## Resumen

Esta guía proporciona instrucciones paso a paso para desplegar un servidor Zabbix en producción basado en la configuración del servidor de pruebas (10.9.8.59).

---

## Requisitos Previos

### Hardware Mínimo Recomendado

```
CPU: 4 cores
RAM: 8 GB
Disco: 100 GB SSD
Red: 1 Gbps
```

### Software Base

```
Sistema Operativo: Debian 13 (o compatible)
Acceso root o sudo
Conexión a Internet
```

---

## Fase 1: Preparación del Sistema

### 1.1 Actualizar Sistema

```bash
# Actualizar repositorios
apt update

# Actualizar paquetes
apt upgrade -y

# Reiniciar si es necesario
reboot
```

### 1.2 Configurar Hostname y Red

```bash
# Configurar hostname
hostnamectl set-hostname zabbix-production

# Verificar
hostnamectl

# Configurar IP estática (si es necesario)
nano /etc/network/interfaces
```

### 1.3 Configurar Zona Horaria

```bash
# Configurar zona horaria
timedatectl set-timezone America/Mexico_City

# Verificar
timedatectl
```

### 1.4 Instalar Herramientas Básicas

```bash
apt install -y \
    wget \
    curl \
    vim \
    git \
    net-tools \
    htop \
    iotop \
    fping \
    snmp \
    snmpd \
    snmptrapd
```

---

## Fase 2: Instalación de PostgreSQL

### 2.1 Instalar PostgreSQL

```bash
# Instalar PostgreSQL 17
apt install -y postgresql postgresql-contrib

# Verificar instalación
psql --version

# Verificar servicio
systemctl status postgresql
systemctl enable postgresql
```

### 2.2 Configurar PostgreSQL

```bash
# Cambiar a usuario postgres
sudo -u postgres psql

# Ejecutar en psql:
CREATE USER zabbix WITH PASSWORD 'NUEVA_CONTRASEÑA_SEGURA';
CREATE DATABASE zabbix OWNER zabbix;
GRANT ALL PRIVILEGES ON DATABASE zabbix TO zabbix;
\q
```

### 2.3 Optimizar PostgreSQL

```bash
# Editar configuración
nano /etc/postgresql/17/main/postgresql.conf

# Agregar/modificar:
shared_buffers = 256MB
effective_cache_size = 1GB
work_mem = 16MB
maintenance_work_mem = 128MB
max_connections = 100
listen_addresses = 'localhost'

# Reiniciar PostgreSQL
systemctl restart postgresql
```

---

## Fase 3: Instalación de Zabbix

### 3.1 Agregar Repositorio de Zabbix

```bash
# Descargar repositorio
wget https://repo.zabbix.com/zabbix/8.0/debian/pool/main/z/zabbix-release/zabbix-release_latest+debian13_all.deb

# Instalar repositorio
dpkg -i zabbix-release_latest+debian13_all.deb

# Actualizar repositorios
apt update
```

> [!WARNING]
> **Nota:** Zabbix 8.0 es una versión alpha. Para producción, considerar usar Zabbix 7.0 LTS o 6.0 LTS:
> ```bash
> # Para Zabbix 7.0 LTS
> wget https://repo.zabbix.com/zabbix/7.0/debian/pool/main/z/zabbix-release/zabbix-release_7.0-2+debian13_all.deb
> ```

### 3.2 Instalar Componentes de Zabbix

```bash
# Instalar Zabbix Server, Frontend, Agent
apt install -y \
    zabbix-server-pgsql \
    zabbix-frontend-php \
    zabbix-nginx-conf \
    zabbix-sql-scripts \
    zabbix-agent2

# Verificar instalación
dpkg -l | grep zabbix
```

### 3.3 Importar Esquema de Base de Datos

```bash
# Importar esquema inicial
zcat /usr/share/zabbix-sql-scripts/postgresql/server.sql.gz | sudo -u zabbix psql zabbix

# Verificar (puede tardar varios minutos)
sudo -u zabbix psql -d zabbix -c "\dt" | wc -l
# Debe mostrar más de 100 tablas
```

---

## Fase 4: Configuración de Zabbix Server

### 4.1 Configurar zabbix_server.conf

```bash
# Editar configuración
nano /etc/zabbix/zabbix_server.conf

# Configurar parámetros principales:
DBHost=localhost
DBName=zabbix
DBUser=zabbix
DBPassword=NUEVA_CONTRASEÑA_SEGURA

# Performance
CacheSize=128M
HistoryCacheSize=16M
TrendCacheSize=4M
ValueCacheSize=8M

# Logging
LogFile=/var/log/zabbix/zabbix_server.log
LogFileSize=0
LogSlowQueries=3000

# Security
EnableGlobalScripts=0
EnableRemoteCommands=1

# SNMP
SNMPTrapperFile=/var/log/snmptrap/snmptrap.log

# Tools
FpingLocation=/usr/bin/fping
Fping6Location=/usr/bin/fping6
```

### 4.2 Configurar Permisos

```bash
# Crear directorios necesarios
mkdir -p /var/log/snmptrap
chown zabbix:zabbix /var/log/snmptrap

# Verificar permisos
ls -la /var/log/zabbix/
ls -la /run/zabbix/
```

---

## Fase 5: Configuración de Nginx y PHP

### 5.1 Instalar Nginx y PHP

```bash
# Instalar Nginx y PHP-FPM
apt install -y nginx php-fpm php-pgsql php-gd php-bcmath php-mbstring php-xml php-ldap

# Verificar versión de PHP
php -v
```

### 5.2 Configurar Nginx para Zabbix

```bash
# Editar configuración de Nginx
nano /etc/zabbix/nginx.conf

# Verificar configuración:
server {
    listen 80;
    server_name _;
    
    root /usr/share/zabbix;
    index index.php;
    
    location / {
        try_files $uri $uri/ =404;
    }
    
    location ~ \.php$ {
        fastcgi_pass unix:/run/php/php8.2-fpm.sock;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
        fastcgi_param PHP_VALUE "
            max_execution_time = 300
            memory_limit = 128M
            post_max_size = 16M
            upload_max_filesize = 2M
            max_input_time = 300
            date.timezone = America/Mexico_City
        ";
    }
}

# Habilitar configuración
ln -s /etc/zabbix/nginx.conf /etc/nginx/sites-enabled/zabbix.conf

# Deshabilitar sitio default
rm /etc/nginx/sites-enabled/default

# Verificar configuración
nginx -t

# Reiniciar Nginx
systemctl restart nginx
systemctl enable nginx
```

### 5.3 Configurar PHP-FPM

```bash
# Editar configuración PHP para Zabbix
nano /etc/zabbix/php-fpm.conf

# Verificar parámetros:
php_value[max_execution_time] = 300
php_value[memory_limit] = 128M
php_value[post_max_size] = 16M
php_value[upload_max_filesize] = 2M
php_value[max_input_time] = 300
php_value[date.timezone] = America/Mexico_City

# Reiniciar PHP-FPM
systemctl restart php8.2-fpm
systemctl enable php8.2-fpm
```

---

## Fase 6: Iniciar Servicios

### 6.1 Iniciar Zabbix Server

```bash
# Iniciar servicio
systemctl start zabbix-server

# Habilitar al inicio
systemctl enable zabbix-server

# Verificar estado
systemctl status zabbix-server

# Ver logs
tail -f /var/log/zabbix/zabbix_server.log
```

### 6.2 Iniciar Zabbix Agent

```bash
# Configurar agent
nano /etc/zabbix/zabbix_agent2.conf

# Modificar:
Server=127.0.0.1
ServerActive=127.0.0.1
Hostname=zabbix-production

# Iniciar servicio
systemctl start zabbix-agent2
systemctl enable zabbix-agent2
systemctl status zabbix-agent2
```

### 6.3 Verificar Todos los Servicios

```bash
# Verificar servicios activos
systemctl status postgresql
systemctl status zabbix-server
systemctl status zabbix-agent2
systemctl status nginx
systemctl status php8.2-fpm

# Verificar puertos
netstat -tlnp | grep -E "80|10050|10051|5432"
```

---

## Fase 7: Configuración Web Inicial

### 7.1 Acceder a la Interfaz Web

```
1. Abrir navegador
2. Ir a: http://IP_DEL_SERVIDOR
3. Seguir el asistente de instalación
```

### 7.2 Pasos del Asistente

```
1. Welcome → Next
2. Check of pre-requisites → Verificar que todo esté OK → Next
3. Configure DB connection:
   - Database type: PostgreSQL
   - Database host: localhost
   - Database port: 5432
   - Database name: zabbix
   - User: zabbix
   - Password: [CONTRASEÑA_CONFIGURADA]
   → Next
4. Settings:
   - Name: [Nombre del servidor, ej: "Producción Zabbix"]
   - Default time zone: America/Mexico_City
   → Next
5. Pre-installation summary → Revisar → Next
6. Install → Finish
```

### 7.3 Primer Login

```
Usuario: Admin
Contraseña: zabbix

⚠️ CAMBIAR CONTRASEÑA INMEDIATAMENTE
```

---

## Fase 8: Instalación de Python y Scripts

### 8.1 Instalar Python y Dependencias

```bash
# Instalar Python
apt install -y python3 python3-pip python3-venv python3-dev

# Verificar versión
python3 --version

# Instalar librerías de Zabbix
pip3 install pyzabbix==1.3.1

# Instalar librerías de NetBox (si se usa)
pip3 install pynetbox==7.4.1

# Otras dependencias
pip3 install requests urllib3

# Verificar instalación
pip3 list | grep -E "pyzabbix|pynetbox"
```

### 8.2 Copiar Scripts de Python

```bash
# Crear directorio para scripts
mkdir -p /home/zabbix/scripts

# Copiar organize_templates.py
nano /home/zabbix/scripts/organize_templates.py
# [Pegar contenido del script desde 03-Python-Scripts.md]

# Dar permisos
chmod +x /home/zabbix/scripts/organize_templates.py
chown -R zabbix:zabbix /home/zabbix/scripts

# Probar script
sudo -u zabbix python3 /home/zabbix/scripts/organize_templates.py
```

### 8.3 Configurar Variables de Entorno

```bash
# Crear archivo .env
nano /home/zabbix/.env

# Agregar:
ZABBIX_SERVER=http://localhost
ZABBIX_USER=Admin
ZABBIX_PASSWORD=[CONTRASEÑA_NUEVA]
ZABBIX_API_URL=http://localhost/api_jsonrpc.php

# Proteger archivo
chmod 600 /home/zabbix/.env
chown zabbix:zabbix /home/zabbix/.env
```

---

## Fase 9: Importar Plantillas

### 9.1 Exportar Plantillas del Servidor de Pruebas

```bash
# En servidor de pruebas (10.9.8.59)
# Crear script de exportación
nano /home/zabbix/export_templates.py
# [Usar script de 03-Python-Scripts.md]

# Ejecutar exportación
python3 /home/zabbix/export_templates.py

# Comprimir exportaciones
cd /home/zabbix/template_exports
tar -czf templates_$(date +%Y%m%d).tar.gz *.xml

# Copiar a servidor de producción
scp templates_*.tar.gz user@production-server:/tmp/
```

### 9.2 Importar Plantillas en Producción

```bash
# En servidor de producción
# Extraer plantillas
cd /tmp
tar -xzf templates_*.tar.gz

# Importar vía interfaz web:
# 1. Configuration → Templates
# 2. Import
# 3. Seleccionar archivo XML
# 4. Rules: Create new / Update existing
# 5. Import

# O importar vía API con script Python
```

---

## Fase 10: Configuración de Seguridad

### 10.1 Firewall

```bash
# Instalar UFW
apt install -y ufw

# Configurar reglas
ufw allow 22/tcp    # SSH
ufw allow 80/tcp    # HTTP
ufw allow 443/tcp   # HTTPS (si se usa)
ufw allow 10050/tcp # Zabbix Agent
ufw allow 10051/tcp # Zabbix Trapper

# Habilitar firewall
ufw enable

# Verificar estado
ufw status
```

### 10.2 Cambiar Contraseñas

```bash
# Cambiar contraseña de Admin en interfaz web
# User settings → Change password

# Cambiar contraseña de base de datos
sudo -u postgres psql
ALTER USER zabbix WITH PASSWORD 'NUEVA_CONTRASEÑA_SUPER_SEGURA';
\q

# Actualizar en zabbix_server.conf
nano /etc/zabbix/zabbix_server.conf
# DBPassword=NUEVA_CONTRASEÑA_SUPER_SEGURA

# Actualizar en zabbix.conf.php
nano /etc/zabbix/web/zabbix.conf.php
# $DB['PASSWORD'] = 'NUEVA_CONTRASEÑA_SUPER_SEGURA';

# Reiniciar Zabbix
systemctl restart zabbix-server
```

### 10.3 Configurar HTTPS (Recomendado)

```bash
# Instalar Certbot
apt install -y certbot python3-certbot-nginx

# Obtener certificado
certbot --nginx -d zabbix.tudominio.com

# Verificar renovación automática
certbot renew --dry-run
```

---

## Fase 11: Configuración de Backups

### 11.1 Script de Backup de Base de Datos

```bash
# Crear script
nano /usr/local/bin/backup_zabbix_db.sh

# [Usar script de 04-Database-Configuration.md]

# Dar permisos
chmod +x /usr/local/bin/backup_zabbix_db.sh

# Crear directorio de backups
mkdir -p /backup/zabbix
chown postgres:postgres /backup/zabbix
```

### 11.2 Programar Backups Automáticos

```bash
# Editar crontab
crontab -e

# Agregar:
# Backup diario de base de datos a las 2 AM
0 2 * * * /usr/local/bin/backup_zabbix_db.sh

# Backup semanal de configuraciones
0 3 * * 0 tar -czf /backup/zabbix/config_$(date +\%Y\%m\%d).tar.gz /etc/zabbix /home/zabbix/scripts
```

### 11.3 Backup de Archivos de Configuración

```bash
# Crear backup manual
tar -czf /backup/zabbix_config_$(date +%Y%m%d).tar.gz \
    /etc/zabbix/ \
    /home/zabbix/scripts/ \
    /etc/nginx/sites-enabled/ \
    /etc/postgresql/17/main/
```

---

## Fase 12: Monitoreo y Verificación

### 12.1 Verificar Logs

```bash
# Zabbix Server
tail -f /var/log/zabbix/zabbix_server.log

# PostgreSQL
tail -f /var/log/postgresql/postgresql-17-main.log

# Nginx
tail -f /var/log/nginx/access.log
tail -f /var/log/nginx/error.log
```

### 12.2 Verificar Rendimiento

```bash
# Procesos de Zabbix
ps aux | grep zabbix

# Uso de recursos
htop

# Conexiones de red
netstat -tlnp | grep zabbix

# Tamaño de base de datos
sudo -u postgres psql -d zabbix -c "SELECT pg_size_pretty(pg_database_size('zabbix'));"
```

### 12.3 Pruebas de Funcionalidad

```
1. Agregar un host de prueba
2. Agregar items de monitoreo
3. Verificar que se recopilen datos
4. Crear un trigger de prueba
5. Verificar notificaciones (si están configuradas)
```

---

## Fase 13: Optimización Post-Instalación

### 13.1 Configurar Housekeeping

```
1. Administration → Housekeeping
2. Events and alerts:
   - Enable internal housekeeping: Yes
   - Trigger data storage period: 90 days
   - Internal data storage period: 90 days
3. Services:
   - Enable internal housekeeping: Yes
   - Data storage period: 365 days
4. Audit:
   - Enable internal housekeeping: Yes
   - Data storage period: 365 days
5. User sessions:
   - Enable internal housekeeping: Yes
   - Data storage period: 90 days
6. History:
   - Override item history period: No (usar configuración por item)
7. Trends:
   - Override item trend period: No
```

### 13.2 Optimizar PostgreSQL

```bash
# Ejecutar ANALYZE
sudo -u postgres psql -d zabbix -c "ANALYZE;"

# Configurar auto-vacuum
nano /etc/postgresql/17/main/postgresql.conf

# Agregar:
autovacuum = on
autovacuum_max_workers = 3
autovacuum_naptime = 1min

# Reiniciar PostgreSQL
systemctl restart postgresql
```

---

## Checklist de Verificación Final

```
✓ Sistema operativo actualizado
✓ PostgreSQL instalado y configurado
✓ Zabbix Server instalado y corriendo
✓ Zabbix Agent instalado y corriendo
✓ Nginx configurado y corriendo
✓ PHP-FPM configurado y corriendo
✓ Interfaz web accesible
✓ Contraseñas cambiadas
✓ Firewall configurado
✓ HTTPS configurado (opcional pero recomendado)
✓ Backups automáticos configurados
✓ Scripts de Python instalados
✓ Plantillas importadas
✓ Housekeeping configurado
✓ Logs verificados sin errores
✓ Host de prueba monitoreando correctamente
```

---

## Troubleshooting Común

### Problema: Zabbix Server no inicia

```bash
# Verificar logs
tail -100 /var/log/zabbix/zabbix_server.log

# Verificar configuración
zabbix_server -c /etc/zabbix/zabbix_server.conf -t

# Verificar conexión a BD
sudo -u zabbix psql -h localhost -U zabbix -d zabbix -c "SELECT 1;"
```

### Problema: Interfaz web no carga

```bash
# Verificar Nginx
nginx -t
systemctl status nginx

# Verificar PHP-FPM
systemctl status php8.2-fpm

# Verificar permisos
ls -la /usr/share/zabbix/
```

### Problema: No se recopilan datos

```bash
# Verificar comunicación con agente
zabbix_get -s 127.0.0.1 -k agent.ping

# Verificar logs del agente
tail -f /var/log/zabbix/zabbix_agent2.log

# Verificar firewall
ufw status
```

---

## Contacto y Soporte

Para problemas durante el despliegue, consultar:

1. [01-System-Configuration.md](01-System-Configuration.md) - Configuración del sistema
2. [02-Zabbix-Server-Configuration.md](02-Zabbix-Server-Configuration.md) - Configuración de Zabbix
3. [03-Python-Scripts.md](03-Python-Scripts.md) - Scripts de Python
4. [04-Database-Configuration.md](04-Database-Configuration.md) - Configuración de base de datos

---

## Próximos Pasos

Después del despliegue exitoso:

1. Configurar usuarios y permisos
2. Configurar notificaciones (email, SMS, etc.)
3. Importar hosts desde NetBox (si aplica)
4. Configurar dashboards personalizados
5. Configurar mapas de red
6. Configurar SLA y reportes
7. Integrar con sistemas externos

---

> [!IMPORTANT]
> Esta guía asume un despliegue limpio. Si está migrando desde un servidor existente, realizar pruebas exhaustivas antes de poner en producción.

> [!CAUTION]
> Siempre mantener backups actualizados antes de hacer cambios mayores en producción.
