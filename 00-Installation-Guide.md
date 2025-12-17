# Guía de Instalación - Zabbix Server, Frontend y Agente Local

## Índice

1. [Introducción](#introducción)
2. [Requisitos del Sistema](#requisitos-del-sistema)
3. [Preparación del Sistema](#preparación-del-sistema)
4. [Instalación de PostgreSQL](#instalación-de-postgresql)
5. [Instalación de Zabbix Server](#instalación-de-zabbix-server)
6. [Instalación del Frontend Web](#instalación-del-frontend-web)
7. [Configuración del Agente Local](#configuración-del-agente-local)
8. [Configuración Inicial del Sistema](#configuración-inicial-del-sistema)
9. [Verificación de la Instalación](#verificación-de-la-instalación)
10. [Troubleshooting](#troubleshooting)

---

## Introducción

Esta guía proporciona instrucciones detalladas para instalar y configurar un servidor Zabbix completo desde cero, incluyendo:

- **Zabbix Server**: El servidor principal de monitoreo
- **Frontend Web**: La interfaz gráfica de usuario
- **Zabbix Agent**: El agente local para monitorear el propio servidor

### Arquitectura de Componentes

```
┌─────────────────────────────────────────┐
│         Servidor Zabbix                 │
│                                         │
│  ┌──────────────┐    ┌──────────────┐  │
│  │   Frontend   │◄───┤    Nginx     │  │
│  │   (PHP)      │    │  (Port 80)   │  │
│  └──────┬───────┘    └──────────────┘  │
│         │                               │
│  ┌──────▼───────────────────────────┐  │
│  │      Zabbix Server               │  │
│  │      (Port 10051)                │  │
│  └──────┬───────────────────────────┘  │
│         │                               │
│  ┌──────▼───────┐    ┌──────────────┐  │
│  │  PostgreSQL  │    │ Zabbix Agent │  │
│  │  (Port 5432) │    │ (Port 10050) │  │
│  └──────────────┘    └──────────────┘  │
└─────────────────────────────────────────┘
```

---

## Requisitos del Sistema

### Hardware Mínimo

| Componente | Mínimo | Recomendado |
|------------|--------|-------------|
| CPU | 2 cores | 4+ cores |
| RAM | 4 GB | 8+ GB |
| Disco | 50 GB | 100+ GB SSD |
| Red | 100 Mbps | 1 Gbps |

### Software Base

- **Sistema Operativo**: Debian 12/13 o Ubuntu 22.04/24.04 LTS
- **Acceso**: Usuario con privilegios sudo o root
- **Red**: Conexión a Internet para descargar paquetes

### Puertos Requeridos

| Puerto | Protocolo | Servicio | Descripción |
|--------|-----------|----------|-------------|
| 80 | TCP | HTTP | Interfaz web |
| 443 | TCP | HTTPS | Interfaz web (opcional) |
| 10050 | TCP | Zabbix Agent | Agente pasivo |
| 10051 | TCP | Zabbix Server | Servidor/Trapper |
| 5432 | TCP | PostgreSQL | Base de datos (local) |

---

## Preparación del Sistema

### Paso 1: Actualizar el Sistema

```bash
# Actualizar lista de paquetes
sudo apt update

# Actualizar paquetes instalados
sudo apt upgrade -y

# Limpiar paquetes obsoletos
sudo apt autoremove -y

# Reiniciar si hay actualizaciones de kernel
# sudo reboot
```

### Paso 2: Configurar Hostname

```bash
# Establecer nombre del servidor
sudo hostnamectl set-hostname zabbix-server

# Verificar el cambio
hostnamectl

# Editar /etc/hosts
sudo nano /etc/hosts

# Agregar la línea:
# 127.0.1.1    zabbix-server
```

### Paso 3: Configurar Zona Horaria

```bash
# Ver zona horaria actual
timedatectl

# Listar zonas horarias disponibles
timedatectl list-timezones | grep Mexico

# Configurar zona horaria (ejemplo: México)
sudo timedatectl set-timezone America/Mexico_City

# Verificar
timedatectl
```

### Paso 4: Instalar Herramientas Básicas

```bash
sudo apt install -y \
    wget \
    curl \
    vim \
    nano \
    git \
    net-tools \
    htop \
    iotop \
    fping \
    snmp \
    snmpd \
    ca-certificates \
    gnupg \
    lsb-release
```

**Verificación:**

```bash
# Verificar instalación de fping
which fping
fping -v

# Verificar SNMP
snmpwalk -v 2c -c public localhost system
```

---

## Instalación de PostgreSQL

PostgreSQL es la base de datos recomendada para Zabbix por su rendimiento y estabilidad.

### Paso 1: Instalar PostgreSQL

```bash
# Instalar PostgreSQL y herramientas
sudo apt install -y postgresql postgresql-contrib

# Verificar versión instalada
psql --version

# Verificar que el servicio esté activo
sudo systemctl status postgresql

# Habilitar inicio automático
sudo systemctl enable postgresql
```

### Paso 2: Crear Base de Datos y Usuario

```bash
# Cambiar al usuario postgres
sudo -i -u postgres

# Crear usuario de Zabbix
createuser --pwprompt zabbix
# Ingresar contraseña cuando se solicite (ejemplo: Admin!6508)

# Crear base de datos
createdb -O zabbix -E Unicode -T template0 zabbix

# Salir del usuario postgres
exit
```

### Paso 3: Verificar Creación

```bash
# Conectar a la base de datos
sudo -u postgres psql -d zabbix -c "\l" | grep zabbix
sudo -u postgres psql -d zabbix -c "\du" | grep zabbix
```

### Paso 4: Configurar PostgreSQL (Opcional)

```bash
# Editar configuración para optimización
sudo nano /etc/postgresql/15/main/postgresql.conf

# Parámetros recomendados para Zabbix:
# shared_buffers = 256MB
# effective_cache_size = 1GB
# work_mem = 16MB
# maintenance_work_mem = 128MB
# max_connections = 100

# Reiniciar PostgreSQL
sudo systemctl restart postgresql
```

---

## Instalación de Zabbix Server

### Paso 1: Agregar Repositorio de Zabbix

Para **Debian 13**:

```bash
# Descargar paquete del repositorio
wget https://repo.zabbix.com/zabbix/7.0/debian/pool/main/z/zabbix-release/zabbix-release_7.0-2+debian13_all.deb

# Instalar repositorio
sudo dpkg -i zabbix-release_7.0-2+debian13_all.deb

# Actualizar lista de paquetes
sudo apt update
```

Para **Debian 12**:

```bash
wget https://repo.zabbix.com/zabbix/7.0/debian/pool/main/z/zabbix-release/zabbix-release_7.0-2+debian12_all.deb
sudo dpkg -i zabbix-release_7.0-2+debian12_all.deb
sudo apt update
```

Para **Ubuntu 24.04**:

```bash
wget https://repo.zabbix.com/zabbix/7.0/ubuntu/pool/main/z/zabbix-release/zabbix-release_7.0-2+ubuntu24.04_all.deb
sudo dpkg -i zabbix-release_7.0-2+ubuntu24.04_all.deb
sudo apt update
```

> [!NOTE]
> Esta guía usa **Zabbix 7.0 LTS** (Long Term Support) para producción.
> Si necesitas Zabbix 6.0 LTS, cambia `7.0` por `6.0` en las URLs.

### Paso 2: Instalar Componentes de Zabbix

```bash
# Instalar Zabbix Server con soporte PostgreSQL
sudo apt install -y \
    zabbix-server-pgsql \
    zabbix-sql-scripts

# Verificar instalación
dpkg -l | grep zabbix-server
```

### Paso 3: Importar Esquema de Base de Datos

```bash
# Importar esquema inicial (puede tardar varios minutos)
zcat /usr/share/zabbix-sql-scripts/postgresql/server.sql.gz | \
    sudo -u zabbix psql zabbix

# Verificar importación
sudo -u postgres psql -d zabbix -c "\dt" | wc -l
# Debe mostrar más de 100 tablas
```

> [!TIP]
> Si la importación falla, verifica:
> - Que la base de datos esté vacía
> - Que el usuario zabbix tenga permisos correctos
> - Que PostgreSQL esté ejecutándose

### Paso 4: Configurar Zabbix Server

```bash
# Editar archivo de configuración
sudo nano /etc/zabbix/zabbix_server.conf
```

**Configuración mínima requerida:**

```ini
# Base de Datos
DBHost=localhost
DBName=zabbix
DBUser=zabbix
DBPassword=Admin!6508

# Logging
LogFile=/var/log/zabbix/zabbix_server.log
LogFileSize=0

# Performance
CacheSize=128M
HistoryCacheSize=16M
TrendCacheSize=4M
ValueCacheSize=8M

# Timeout
Timeout=4

# SNMP
SNMPTrapperFile=/var/log/snmptrap/snmptrap.log

# Herramientas de red
FpingLocation=/usr/bin/fping
Fping6Location=/usr/bin/fping6

# Seguridad
EnableGlobalScripts=0
EnableRemoteCommands=1

# Monitoring
LogSlowQueries=3000
```

**Guardar y cerrar** (Ctrl+O, Enter, Ctrl+X)

### Paso 5: Crear Directorio para SNMP Traps

```bash
# Crear directorio
sudo mkdir -p /var/log/snmptrap

# Asignar permisos
sudo chown zabbix:zabbix /var/log/snmptrap
sudo chmod 755 /var/log/snmptrap
```

### Paso 6: Iniciar Zabbix Server

```bash
# Iniciar servicio
sudo systemctl start zabbix-server

# Habilitar inicio automático
sudo systemctl enable zabbix-server

# Verificar estado
sudo systemctl status zabbix-server

# Ver logs en tiempo real
sudo tail -f /var/log/zabbix/zabbix_server.log
```

**Salida esperada:**

```
● zabbix-server.service - Zabbix Server
     Loaded: loaded (/lib/systemd/system/zabbix-server.service; enabled)
     Active: active (running)
```

---

## Instalación del Frontend Web

El frontend web de Zabbix requiere un servidor web (Nginx) y PHP.

### Paso 1: Instalar Nginx y PHP

```bash
# Instalar Nginx
sudo apt install -y nginx

# Instalar PHP y módulos requeridos
sudo apt install -y \
    php-fpm \
    php-pgsql \
    php-gd \
    php-bcmath \
    php-mbstring \
    php-xml \
    php-ldap \
    php-curl

# Verificar versión de PHP
php -v
# Anotar la versión (ejemplo: 8.2)
```

### Paso 2: Instalar Frontend de Zabbix

```bash
# Instalar paquetes del frontend
sudo apt install -y \
    zabbix-frontend-php \
    zabbix-nginx-conf

# Verificar instalación
dpkg -l | grep zabbix-frontend
```

### Paso 3: Configurar Nginx para Zabbix

```bash
# Editar configuración de Nginx
sudo nano /etc/zabbix/nginx.conf
```

**Contenido del archivo:**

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

    location ~ /\.ht {
        deny all;
    }
}
```

> [!IMPORTANT]
> Cambia `php8.2-fpm.sock` por la versión de PHP que tengas instalada.
> Verifica con: `ls /run/php/`

**Guardar y cerrar**

### Paso 4: Habilitar Configuración de Nginx

```bash
# Crear enlace simbólico
sudo ln -sf /etc/zabbix/nginx.conf /etc/nginx/sites-enabled/zabbix.conf

# Deshabilitar sitio por defecto
sudo rm -f /etc/nginx/sites-enabled/default

# Verificar configuración
sudo nginx -t

# Reiniciar Nginx
sudo systemctl restart nginx
sudo systemctl enable nginx
```

### Paso 5: Configurar PHP-FPM

```bash
# Editar configuración PHP para Zabbix
sudo nano /etc/zabbix/php-fpm.conf
```

**Verificar parámetros:**

```ini
[zabbix]
user = www-data
group = www-data
listen = /run/php/php8.2-fpm-zabbix.sock
listen.owner = www-data
listen.group = www-data

php_value[max_execution_time] = 300
php_value[memory_limit] = 128M
php_value[post_max_size] = 16M
php_value[upload_max_filesize] = 2M
php_value[max_input_time] = 300
php_value[date.timezone] = America/Mexico_City
```

**Reiniciar PHP-FPM:**

```bash
# Reiniciar servicio (ajustar versión)
sudo systemctl restart php8.2-fpm
sudo systemctl enable php8.2-fpm

# Verificar estado
sudo systemctl status php8.2-fpm
```

### Paso 6: Configurar Frontend vía Web

1. **Abrir navegador** y acceder a: `http://IP_DEL_SERVIDOR`

2. **Pantalla de Bienvenida**
   - Click en **Next step**

3. **Check of pre-requisites**
   - Verificar que todos los requisitos estén en verde ✓
   - Click en **Next step**

4. **Configure DB connection**
   ```
   Database type: PostgreSQL
   Database host: localhost
   Database port: 5432
   Database name: zabbix
   User: zabbix
   Password: [TU_CONTRASEÑA]
   Database schema: (dejar vacío)
   ```
   - Click en **Next step**

5. **Zabbix server details**
   ```
   Host: localhost
   Port: 10051
   Name: [Nombre descriptivo, ej: "Servidor Producción"]
   ```
   - Click en **Next step**

6. **Pre-installation summary**
   - Revisar configuración
   - Click en **Next step**

7. **Install**
   - Esperar confirmación
   - Click en **Finish**

8. **Login**
   ```
   Username: Admin
   Password: zabbix
   ```

> [!WARNING]
> **IMPORTANTE**: Cambiar la contraseña del usuario Admin inmediatamente después del primer login.

### Paso 7: Cambiar Contraseña de Admin

1. Hacer click en el icono de usuario (esquina superior derecha)
2. Seleccionar **User settings**
3. Click en **Change password**
4. Ingresar:
   - Current password: `zabbix`
   - New password: `[CONTRASEÑA_SEGURA]`
   - Confirm password: `[CONTRASEÑA_SEGURA]`
5. Click en **Update**

---

## Configuración del Agente Local

El agente Zabbix permite monitorear el propio servidor donde está instalado Zabbix Server.

### Paso 1: Instalar Zabbix Agent

```bash
# Instalar Zabbix Agent 2
sudo apt install -y zabbix-agent2

# Verificar instalación
dpkg -l | grep zabbix-agent2
```

### Paso 2: Configurar Zabbix Agent

```bash
# Editar configuración
sudo nano /etc/zabbix/zabbix_agent2.conf
```

**Configuración básica:**

```ini
# Servidor Zabbix que puede conectarse a este agente
Server=127.0.0.1

# Servidor Zabbix para modo activo
ServerActive=127.0.0.1

# Nombre del host (debe coincidir con el configurado en Zabbix)
Hostname=zabbix-server

# Logging
LogFile=/var/log/zabbix/zabbix_agent2.log
LogFileSize=0

# Plugins
Include=/etc/zabbix/zabbix_agent2.d/plugins.d/*.conf
```

**Guardar y cerrar**

### Paso 3: Iniciar Zabbix Agent

```bash
# Iniciar servicio
sudo systemctl start zabbix-agent2

# Habilitar inicio automático
sudo systemctl enable zabbix-agent2

# Verificar estado
sudo systemctl status zabbix-agent2
```

### Paso 4: Verificar Comunicación

```bash
# Instalar herramienta de prueba (si no está instalada)
sudo apt install -y zabbix-get

# Probar comunicación con el agente
zabbix_get -s 127.0.0.1 -k agent.ping

# Debe responder: 1
```

**Otras pruebas útiles:**

```bash
# Obtener versión del agente
zabbix_get -s 127.0.0.1 -k agent.version

# Obtener hostname
zabbix_get -s 127.0.0.1 -k agent.hostname

# Obtener carga del sistema
zabbix_get -s 127.0.0.1 -k system.cpu.load[all,avg1]
```

### Paso 5: Agregar Host en Zabbix Frontend

1. **Login** en la interfaz web de Zabbix

2. **Ir a**: Configuration → Hosts

3. **Click** en **Create host** (esquina superior derecha)

4. **Pestaña Host**:
   ```
   Host name: zabbix-server
   Visible name: Servidor Zabbix (Localhost)
   Groups: Linux servers
   Interfaces:
     - Type: Agent
     - IP address: 127.0.0.1
     - DNS name: localhost
     - Connect to: IP
     - Port: 10050
   ```

5. **Pestaña Templates**:
   - Click en **Select**
   - Buscar y seleccionar: `Linux by Zabbix agent`
   - Click en **Add**

6. **Click** en **Add** (parte inferior)

7. **Verificar**:
   - El host debe aparecer con icono verde (ZBX) en unos segundos
   - Esto indica que la comunicación es exitosa

---

## Configuración Inicial del Sistema

### Configurar Firewall (UFW)

```bash
# Instalar UFW si no está instalado
sudo apt install -y ufw

# Permitir SSH (IMPORTANTE: hacer esto primero)
sudo ufw allow 22/tcp

# Permitir HTTP
sudo ufw allow 80/tcp

# Permitir HTTPS (si se usa)
sudo ufw allow 443/tcp

# Permitir Zabbix Agent
sudo ufw allow 10050/tcp

# Permitir Zabbix Server/Trapper
sudo ufw allow 10051/tcp

# Habilitar firewall
sudo ufw enable

# Verificar estado
sudo ufw status verbose
```

### Configurar Backups Automáticos

```bash
# Crear directorio para backups
sudo mkdir -p /backup/zabbix
sudo chown postgres:postgres /backup/zabbix

# Crear script de backup
sudo nano /usr/local/bin/backup_zabbix.sh
```

**Contenido del script:**

```bash
#!/bin/bash

# Configuración
BACKUP_DIR="/backup/zabbix"
DATE=$(date +%Y%m%d_%H%M%S)
RETENTION_DAYS=7

# Backup de base de datos
sudo -u postgres pg_dump zabbix | gzip > "$BACKUP_DIR/zabbix_db_$DATE.sql.gz"

# Backup de configuraciones
tar -czf "$BACKUP_DIR/zabbix_config_$DATE.tar.gz" \
    /etc/zabbix/ \
    /usr/share/zabbix/conf/

# Eliminar backups antiguos
find "$BACKUP_DIR" -name "zabbix_*.gz" -mtime +$RETENTION_DAYS -delete

echo "Backup completado: $DATE"
```

**Dar permisos:**

```bash
sudo chmod +x /usr/local/bin/backup_zabbix.sh
```

**Programar backup diario:**

```bash
# Editar crontab
sudo crontab -e

# Agregar línea (backup diario a las 2 AM):
0 2 * * * /usr/local/bin/backup_zabbix.sh >> /var/log/zabbix_backup.log 2>&1
```

### Configurar Housekeeping

1. **Login** en Zabbix Frontend

2. **Ir a**: Administration → Housekeeping

3. **Configurar retención de datos**:
   ```
   Events and alerts:
     - Enable internal housekeeping: ✓
     - Trigger data storage period: 90 days
     - Internal data storage period: 90 days
   
   Services:
     - Enable internal housekeeping: ✓
     - Data storage period: 365 days
   
   Audit:
     - Enable internal housekeeping: ✓
     - Data storage period: 365 days
   
   User sessions:
     - Enable internal housekeeping: ✓
     - Data storage period: 90 days
   
   History:
     - Override item history period: No
   
   Trends:
     - Override item trend period: No
   ```

4. **Click** en **Update**

---

## Verificación de la Instalación

### Checklist de Verificación

```
✓ Sistema operativo actualizado
✓ PostgreSQL instalado y ejecutándose
✓ Base de datos 'zabbix' creada
✓ Zabbix Server instalado y ejecutándose
✓ Nginx instalado y ejecutándose
✓ PHP-FPM instalado y ejecutándose
✓ Frontend web accesible
✓ Configuración inicial completada
✓ Contraseña de Admin cambiada
✓ Zabbix Agent instalado y ejecutándose
✓ Host local agregado y monitoreando
✓ Firewall configurado
✓ Backups automáticos configurados
```

### Verificar Servicios

```bash
# Verificar todos los servicios
sudo systemctl status postgresql
sudo systemctl status zabbix-server
sudo systemctl status zabbix-agent2
sudo systemctl status nginx
sudo systemctl status php8.2-fpm

# Verificar puertos en escucha
sudo netstat -tlnp | grep -E "80|5432|10050|10051"
```

**Salida esperada:**

```
tcp  0  0 0.0.0.0:80      0.0.0.0:*  LISTEN  [nginx]
tcp  0  0 127.0.0.1:5432  0.0.0.0:*  LISTEN  [postgres]
tcp  0  0 0.0.0.0:10050   0.0.0.0:*  LISTEN  [zabbix_agent2]
tcp  0  0 0.0.0.0:10051   0.0.0.0:*  LISTEN  [zabbix_server]
```

### Verificar Logs

```bash
# Zabbix Server (no debe haber errores críticos)
sudo tail -50 /var/log/zabbix/zabbix_server.log

# Zabbix Agent
sudo tail -50 /var/log/zabbix/zabbix_agent2.log

# Nginx
sudo tail -50 /var/log/nginx/error.log

# PostgreSQL
sudo tail -50 /var/log/postgresql/postgresql-*-main.log
```

### Verificar Recolección de Datos

1. **Login** en Zabbix Frontend

2. **Ir a**: Monitoring → Hosts

3. **Click** en el host `zabbix-server`

4. **Ir a**: Latest data

5. **Verificar** que se estén recolectando métricas:
   - CPU usage
   - Memory usage
   - Disk usage
   - Network traffic

### Verificar Conectividad

```bash
# Desde el servidor Zabbix
curl -I http://localhost

# Debe responder: HTTP/1.1 200 OK
```

### Verificar Base de Datos

```bash
# Conectar a PostgreSQL
sudo -u postgres psql -d zabbix

# Ejecutar consultas de verificación
SELECT COUNT(*) FROM hosts;
SELECT COUNT(*) FROM items;
SELECT COUNT(*) FROM history;

# Salir
\q
```

---

## Troubleshooting

### Problema: Zabbix Server no inicia

**Síntomas:**
```bash
sudo systemctl status zabbix-server
# Estado: failed
```

**Solución:**

```bash
# 1. Revisar logs
sudo tail -100 /var/log/zabbix/zabbix_server.log

# 2. Verificar configuración
sudo zabbix_server -c /etc/zabbix/zabbix_server.conf -t

# 3. Verificar conexión a base de datos
sudo -u zabbix psql -h localhost -U zabbix -d zabbix -c "SELECT 1;"

# 4. Verificar permisos
ls -la /var/log/zabbix/
ls -la /run/zabbix/

# 5. Reiniciar servicio
sudo systemctl restart zabbix-server
```

### Problema: Frontend no carga (Error 502)

**Síntomas:**
- Navegador muestra "502 Bad Gateway"

**Solución:**

```bash
# 1. Verificar Nginx
sudo nginx -t
sudo systemctl status nginx

# 2. Verificar PHP-FPM
sudo systemctl status php8.2-fpm

# 3. Verificar socket de PHP
ls -la /run/php/

# 4. Verificar logs de Nginx
sudo tail -50 /var/log/nginx/error.log

# 5. Reiniciar servicios
sudo systemctl restart php8.2-fpm
sudo systemctl restart nginx
```

### Problema: No se puede conectar a la base de datos

**Síntomas:**
- Frontend muestra error de conexión a BD
- Zabbix Server no inicia

**Solución:**

```bash
# 1. Verificar que PostgreSQL esté ejecutándose
sudo systemctl status postgresql

# 2. Verificar credenciales
sudo -u postgres psql -d zabbix -c "\du"

# 3. Verificar configuración en zabbix_server.conf
sudo grep -E "^DB" /etc/zabbix/zabbix_server.conf

# 4. Verificar configuración en zabbix.conf.php
sudo cat /etc/zabbix/web/zabbix.conf.php | grep DB

# 5. Resetear contraseña de usuario zabbix
sudo -u postgres psql
ALTER USER zabbix WITH PASSWORD 'NuevaContraseña';
\q

# 6. Actualizar configuraciones con la nueva contraseña
```

### Problema: Agente no responde

**Síntomas:**
```bash
zabbix_get -s 127.0.0.1 -k agent.ping
# Error: Get value from agent failed: cannot connect to [[127.0.0.1]:10050]
```

**Solución:**

```bash
# 1. Verificar que el agente esté ejecutándose
sudo systemctl status zabbix-agent2

# 2. Verificar configuración
sudo grep -E "^(Server|Hostname)" /etc/zabbix/zabbix_agent2.conf

# 3. Verificar puerto
sudo netstat -tlnp | grep 10050

# 4. Verificar firewall
sudo ufw status | grep 10050

# 5. Revisar logs
sudo tail -50 /var/log/zabbix/zabbix_agent2.log

# 6. Reiniciar agente
sudo systemctl restart zabbix-agent2
```

### Problema: Host en estado gris (no disponible)

**Síntomas:**
- El host aparece sin icono ZBX verde

**Solución:**

1. **Verificar interfaz del host**:
   - Configuration → Hosts → [Host] → Interfaces
   - Verificar IP/DNS y puerto

2. **Verificar conectividad**:
   ```bash
   zabbix_get -s [IP_DEL_HOST] -k agent.ping
   ```

3. **Verificar configuración del agente**:
   - Parámetro `Server` debe incluir la IP del Zabbix Server
   - Parámetro `Hostname` debe coincidir exactamente

4. **Verificar firewall** en el host monitoreado

### Problema: No se recopilan datos

**Síntomas:**
- Latest data está vacío o sin datos recientes

**Solución:**

```bash
# 1. Verificar que Zabbix Server esté ejecutándose
sudo systemctl status zabbix-server

# 2. Verificar logs del servidor
sudo tail -100 /var/log/zabbix/zabbix_server.log | grep -i error

# 3. Verificar items del host
# En Frontend: Configuration → Hosts → [Host] → Items
# Verificar que los items estén habilitados

# 4. Verificar triggers
# Monitoring → Problems
# Ver si hay alertas de items no soportados

# 5. Probar item manualmente
zabbix_get -s [IP] -k [item_key]
```

### Problema: Rendimiento lento

**Síntomas:**
- Frontend carga lentamente
- Gráficos tardan en generarse

**Solución:**

```bash
# 1. Verificar uso de recursos
htop
iotop

# 2. Verificar tamaño de base de datos
sudo -u postgres psql -d zabbix -c "SELECT pg_size_pretty(pg_database_size('zabbix'));"

# 3. Optimizar PostgreSQL
sudo -u postgres psql -d zabbix -c "VACUUM ANALYZE;"

# 4. Revisar configuración de cache en zabbix_server.conf
sudo grep -E "CacheSize|HistoryCacheSize|ValueCacheSize" /etc/zabbix/zabbix_server.conf

# 5. Aumentar cache si es necesario
# Editar /etc/zabbix/zabbix_server.conf
# CacheSize=256M
# HistoryCacheSize=32M
# ValueCacheSize=16M

# 6. Reiniciar Zabbix Server
sudo systemctl restart zabbix-server
```

---

## Comandos de Referencia Rápida

### Gestión de Servicios

```bash
# Zabbix Server
sudo systemctl start|stop|restart|status zabbix-server

# Zabbix Agent
sudo systemctl start|stop|restart|status zabbix-agent2

# PostgreSQL
sudo systemctl start|stop|restart|status postgresql

# Nginx
sudo systemctl start|stop|restart|status nginx

# PHP-FPM
sudo systemctl start|stop|restart|status php8.2-fpm
```

### Logs

```bash
# Ver logs en tiempo real
sudo tail -f /var/log/zabbix/zabbix_server.log
sudo tail -f /var/log/zabbix/zabbix_agent2.log
sudo tail -f /var/log/nginx/error.log
sudo tail -f /var/log/postgresql/postgresql-*-main.log

# Ver últimas 100 líneas
sudo tail -100 /var/log/zabbix/zabbix_server.log

# Buscar errores
sudo grep -i error /var/log/zabbix/zabbix_server.log
```

### Base de Datos

```bash
# Conectar a PostgreSQL
sudo -u postgres psql -d zabbix

# Backup manual
sudo -u postgres pg_dump zabbix | gzip > zabbix_backup_$(date +%Y%m%d).sql.gz

# Restaurar backup
gunzip < zabbix_backup_YYYYMMDD.sql.gz | sudo -u postgres psql zabbix

# Ver tamaño de BD
sudo -u postgres psql -d zabbix -c "SELECT pg_size_pretty(pg_database_size('zabbix'));"

# Optimizar BD
sudo -u postgres psql -d zabbix -c "VACUUM ANALYZE;"
```

### Pruebas de Conectividad

```bash
# Probar agente local
zabbix_get -s 127.0.0.1 -k agent.ping

# Probar agente remoto
zabbix_get -s [IP] -k agent.ping

# Verificar puertos
sudo netstat -tlnp | grep -E "80|5432|10050|10051"

# Probar frontend
curl -I http://localhost
```

---

## Próximos Pasos

Después de completar la instalación básica, considera:

1. **Configurar HTTPS** con certificados SSL/TLS
   - Ver: [Configuración de HTTPS con Let's Encrypt](#)

2. **Configurar notificaciones**
   - Email, SMS, Telegram, etc.
   - Ver: `02-Zabbix-Server-Configuration.md`

3. **Importar plantillas personalizadas**
   - Ver: `06-Template-Export-Guide.md`

4. **Configurar scripts de Python**
   - Ver: `03-Python-Scripts.md`

5. **Integrar con NetBox** (si aplica)
   - Sincronización automática de hosts

6. **Configurar usuarios y permisos**
   - Crear grupos de usuarios
   - Asignar permisos granulares

7. **Configurar dashboards personalizados**
   - Crear vistas personalizadas
   - Configurar mapas de red

8. **Implementar alta disponibilidad** (opcional)
   - Configurar cluster de Zabbix
   - Replicación de base de datos

---

## Recursos Adicionales

### Documentación Oficial

- [Zabbix Documentation](https://www.zabbix.com/documentation/current/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Nginx Documentation](https://nginx.org/en/docs/)

### Documentación del Proyecto

- [README.md](README.md) - Visión general del proyecto
- [01-System-Configuration.md](01-System-Configuration.md) - Configuración del sistema
- [02-Zabbix-Server-Configuration.md](02-Zabbix-Server-Configuration.md) - Configuración avanzada
- [03-Python-Scripts.md](03-Python-Scripts.md) - Scripts de automatización
- [04-Database-Configuration.md](04-Database-Configuration.md) - Configuración de base de datos
- [05-Deployment-Guide.md](05-Deployment-Guide.md) - Guía de despliegue en producción
- [06-Template-Export-Guide.md](06-Template-Export-Guide.md) - Exportación de plantillas

### Comunidad

- [Zabbix Forums](https://www.zabbix.com/forum/)
- [Zabbix GitHub](https://github.com/zabbix/zabbix)

---

## Notas Finales

> [!IMPORTANT]
> - Esta guía instala **Zabbix 7.0 LTS** para estabilidad en producción
> - Todas las contraseñas de ejemplo **DEBEN** ser cambiadas
> - Realizar backups regulares de la base de datos
> - Mantener el sistema actualizado con parches de seguridad

> [!TIP]
> - Documenta cualquier cambio personalizado que hagas
> - Mantén un registro de cambios (changelog)
> - Prueba los backups regularmente
> - Monitorea el rendimiento del servidor Zabbix

> [!WARNING]
> - No exponer el servidor directamente a Internet sin medidas de seguridad
> - Usar HTTPS en producción
> - Implementar autenticación de dos factores si es posible
> - Revisar logs regularmente en busca de actividad sospechosa

---

**Versión del Documento:** 1.0  
**Última Actualización:** Diciembre 2025  
**Autor:** Documentación Zabbix v1.5  
**Servidor de Referencia:** 10.9.8.59 (Mucivaga)
