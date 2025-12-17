# Configuración del Servidor Zabbix - Version 1.5

## Información del Servidor

**Versión:** Zabbix 8.0.0~alpha1-1+debian13  
**Backend:** PostgreSQL  
**IP del Servidor:** 10.9.8.59  
**Nombre del Servidor:** Mucivaga

---

## Archivo de Configuración Principal

**Ubicación:** `/etc/zabbix/zabbix_server.conf`

### Configuración Activa (sin comentarios)

```ini
# Logging
LogFile=/var/log/zabbix/zabbix_server.log
LogFileSize=0

# Process Management
PidFile=/run/zabbix/zabbix_server.pid
SocketDir=/run/zabbix

# Database Configuration
DBName=zabbix
DBUser=zabbix
DBPassword=Admin!6508

# SNMP Configuration
SNMPTrapperFile=/var/log/snmptrap/snmptrap.log

# Performance Tuning
CacheSize=128M
Timeout=4

# Network Tools
FpingLocation=/usr/bin/fping
Fping6Location=/usr/bin/fping6

# Monitoring
LogSlowQueries=3000
StatsAllowedIP=127.0.0.1

# Security
EnableGlobalScripts=0
EnableRemoteCommands=1

# Additional Configurations
Include=/etc/zabbix/zabbix_server.d/*.conf
```

---

## Configuración de Base de Datos

### PostgreSQL

```bash
# Información de conexión
Host: localhost (por defecto)
Port: 5432 (por defecto)
Database: zabbix
User: zabbix
Password: Admin!6508
```

### Creación de Base de Datos (Comandos de Instalación)

```bash
# Crear usuario de base de datos
sudo -u postgres createuser --pwprompt zabbix

# Crear base de datos
sudo -u postgres createdb -O zabbix zabbix

# Importar esquema inicial
zcat /usr/share/zabbix-sql-scripts/postgresql/server.sql.gz | sudo -u zabbix psql zabbix
```

### Backup de Base de Datos

```bash
# Backup completo
sudo -u postgres pg_dump zabbix > zabbix_backup_$(date +%Y%m%d_%H%M%S).sql

# Backup comprimido
sudo -u postgres pg_dump zabbix | gzip > zabbix_backup_$(date +%Y%m%d_%H%M%S).sql.gz

# Restaurar backup
sudo -u postgres psql zabbix < zabbix_backup_YYYYMMDD_HHMMSS.sql
```

---

## Configuración Web (Frontend)

**Ubicación:** `/etc/zabbix/web/zabbix.conf.php`

### Configuración Principal

```php
<?php
// Database Configuration
$DB['TYPE']     = 'POSTGRESQL';
$DB['SERVER']   = '127.0.0.1';
$DB['PORT']     = '5432';
$DB['DATABASE'] = 'zabbix';
$DB['USER']     = 'zabbix';
$DB['PASSWORD'] = 'Admin!6508';

// Schema
$DB['SCHEMA'] = '';

// Vault Configuration
$DB['VAULT_KEY_FILE'] = '';

// Server Configuration
$ZBX_SERVER      = 'localhost';
$ZBX_SERVER_PORT = '10051';
$ZBX_SERVER_NAME = 'Mucivaga';

// Image Format
$IMAGE_FORMAT_DEFAULT = IMAGE_FORMAT_PNG;

// Elasticsearch (si se usa)
// $HISTORY['url'] = [
//     'uint' => 'http://localhost:9200',
//     'text' => 'http://localhost:9200'
// ];
// $HISTORY['types'] = ['uint', 'text'];
?>
```

---

## Configuración de Nginx

**Ubicación:** `/etc/zabbix/nginx.conf`

### Configuración del Servidor Web

```nginx
server {
    listen 80;
    server_name _;

    root /usr/share/zabbix;
    index index.php;

    location / {
        try_files $uri $uri/ =404;
    }

    location ~ \.php$ {
        fastcgi_pass unix:/run/php/php-fpm.sock;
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

    location ~ /\.ht {
        deny all;
    }
}
```

---

## Configuración de PHP-FPM

**Ubicación:** `/etc/zabbix/php-fpm.conf`

### Parámetros PHP para Zabbix

```ini
php_value[max_execution_time] = 300
php_value[memory_limit] = 128M
php_value[post_max_size] = 16M
php_value[upload_max_filesize] = 2M
php_value[max_input_time] = 300
php_value[date.timezone] = America/Mexico_City
```

---

## Configuración del Agente Zabbix

**Ubicación:** `/etc/zabbix/zabbix_agent2.conf`

### Configuración Básica del Agente

```ini
# Server Configuration
Server=127.0.0.1
ServerActive=127.0.0.1
Hostname=Mucivaga

# Logging
LogFile=/var/log/zabbix/zabbix_agent2.log
LogFileSize=0

# Plugins Directory
Include=/etc/zabbix/zabbix_agent2.d/plugins.d/*.conf
```

### Plugins Disponibles

```bash
/etc/zabbix/zabbix_agent2.d/plugins.d/
├── ceph.conf
├── docker.conf
├── memcached.conf
├── modbus.conf
├── mqtt.conf
├── mysql.conf
├── oracle.conf
├── redis.conf
└── smart.conf
```

---

## Optimización de Rendimiento

### Parámetros de Cache

```ini
# En zabbix_server.conf
CacheSize=128M              # Cache de configuración
HistoryCacheSize=16M        # Cache de historial
HistoryIndexCacheSize=4M    # Índice de historial
TrendCacheSize=4M           # Cache de tendencias
ValueCacheSize=8M           # Cache de valores
```

### Parámetros de Procesos

```ini
StartPollers=5              # Procesos de polling
StartPollersUnreachable=1   # Polling de hosts inalcanzables
StartTrappers=5             # Procesos de trapper
StartPingers=1              # Procesos de ping
StartDiscoverers=1          # Procesos de descubrimiento
StartHTTPPollers=1          # Polling HTTP
StartTimers=1               # Procesos de timer
StartEscalators=1           # Procesos de escalación
```

---

## Archivos de Backup Identificados

```bash
/etc/zabbix/zabbix_server.conf.dpkg-old
/etc/zabbix/zabbix_server.conf.backup_20251112_160208
/etc/zabbix/nginx.conf.dpkg-dist
/etc/zabbix/nginx.conf.backup
```

> [!TIP]
> Estos archivos de backup pueden contener configuraciones anteriores útiles

---

## Comandos de Gestión del Servidor

### Iniciar/Detener Servicios

```bash
# Zabbix Server
systemctl start zabbix-server2
systemctl stop zabbix-server2
systemctl restart zabbix-server2
systemctl status zabbix-server2

# Zabbix Agent
systemctl start zabbix-agent2
systemctl stop zabbix-agent2
systemctl restart zabbix-agent2

# Nginx
systemctl restart nginx

# PostgreSQL
systemctl restart postgresql@17-main
```

### Verificar Configuración

```bash
# Verificar sintaxis de configuración
zabbix_server -c /etc/zabbix/zabbix_server.conf -t

# Ver logs en tiempo real
tail -f /var/log/zabbix/zabbix_server.log

# Verificar conexión a base de datos
sudo -u zabbix psql -h localhost -U zabbix -d zabbix -c "SELECT version();"
```

---

## Credenciales de Acceso

### Interfaz Web

```
URL: http://10.9.8.59
Usuario: Admin
Contraseña: Admin!6508
```

### Base de Datos

```
Host: localhost
Puerto: 5432
Base de Datos: zabbix
Usuario: zabbix
Contraseña: Admin!6508
```

> [!WARNING]
> **IMPORTANTE:** Estas credenciales son del servidor de pruebas.  
> **DEBEN SER CAMBIADAS** en el servidor de producción por seguridad.

---

## Integración con API

### Endpoint de API

```
URL: http://10.9.8.59/api_jsonrpc.php
Método: POST
Content-Type: application/json-rpc
```

### Ejemplo de Autenticación

```json
{
    "jsonrpc": "2.0",
    "method": "user.login",
    "params": {
        "username": "Admin",
        "password": "Admin!6508"
    },
    "id": 1
}
```

---

## Monitoreo y Troubleshooting

### Verificar Estado del Servidor

```bash
# Ver procesos de Zabbix
ps aux | grep zabbix

# Ver conexiones de red
netstat -tlnp | grep zabbix

# Ver uso de recursos
top -u zabbix
```

### Logs Importantes

```bash
# Log principal del servidor
/var/log/zabbix/zabbix_server.log

# Log del agente
/var/log/zabbix/zabbix_agent2.log

# SNMP traps
/var/log/snmptrap/snmptrap.log

# Logs de Nginx
/var/log/nginx/access.log
/var/log/nginx/error.log
```

### Consultas Lentas

```ini
# Configurado en zabbix_server.conf
LogSlowQueries=3000  # Log de queries > 3 segundos
```

---

## Notas de Configuración

> [!IMPORTANT]
> - El servidor usa PostgreSQL como backend (no MySQL/MariaDB)
> - Cache configurado en 128M para mejor rendimiento
> - Scripts globales deshabilitados por seguridad (EnableGlobalScripts=0)
> - Comandos remotos habilitados (EnableRemoteCommands=1)
> - Timeout configurado en 4 segundos

> [!CAUTION]
> - Esta es una versión alpha (8.0.0~alpha1)
> - No recomendada para producción sin pruebas exhaustivas
> - Considerar usar Zabbix 7.0 LTS o 6.0 LTS para producción
