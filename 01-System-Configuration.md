# Configuración del Sistema - Zabbix Server v1.5

## Sistema Operativo

**Distribución:** Debian GNU/Linux 13  
**Kernel:** Linux  
**Arquitectura:** amd64

---

## Paquetes Instalados

### Zabbix Components

```bash
zabbix-agent2                1:8.0.0~alpha1-1+debian13
zabbix-frontend-php          1:8.0.0~alpha1-1+debian13
zabbix-nginx-conf            1:8.0.0~alpha1-1+debian13
zabbix-release               1:7.0-2+debian13
zabbix-server-pgsql          1:8.0.0~alpha1-1+debian13
zabbix-sql-scripts           1:8.0.0~alpha1-1+debian13
```

### Base de Datos

```bash
# MariaDB
mariadb-client               1:11.8.3-0+deb13u1
mariadb-client-core          1:11.8.3-0+deb13u1
mariadb-common               1:11.8.3-0+deb13u1
mariadb-server               1:11.8.3-0+deb13u1
mariadb-server-core          1:11.8.3-0+deb13u1
mariadb-plugin-provider-bzip2    1:11.8.3-0+deb13u1
mariadb-plugin-provider-lz4      1:11.8.3-0+deb13u1
mariadb-plugin-provider-lzma     1:11.8.3-0+deb13u1
mariadb-plugin-provider-lzo      1:11.8.3-0+deb13u1
mariadb-plugin-provider-snappy   1:11.8.3-0+deb13u1

# PostgreSQL (Backend de Zabbix)
# Versión 17 (postgresql@17-main.service)
```

### Python y Librerías

```bash
# Python Core
python3                      3.13.5-1
python3-minimal              3.13.5-1
python3.13                   3.13.5-2
python3.13-minimal           3.13.5-2
python3.13-dev               3.13.5-2
python3.13-venv              3.13.5-2

# Python Development
python3-dev                  3.13.5-1
python3-pip                  25.1.1+dfsg-1
python3-venv                 3.13.5-1
python3-setuptools-whl       78.1.1-0.1
python3-wheel                0.46.1-2

# Librerías de Zabbix y NetBox
python3-pyzabbix             1.3.1-1
python3-pynetbox             7.4.1-1

# Librerías de Red y HTTP
python3-requests             2.32.3+dfsg-5
python3-urllib3              2.3.0-3
python3-certifi              2025.1.31+ds-1
python3-idna                 3.10-1
python3-charset-normalizer   3.4.2-1

# Utilidades Python
python3-click                8.2.0+0.really.8.1.8-1
python3-packaging            25.0-1
python3-platformdirs         4.3.7-1
python3-psutil               7.0.0-2
python3-userpath             1.9.2-1

# Otras librerías
python3-apt                  3.0.0
python3-dbus                 1.4.0-1
python3-debian               1.0.1
python3-distro               1.9.0-1
```

---

## Servicios del Sistema

### Servicios Activos

```bash
# Zabbix Server
systemctl status zabbix-server2.service
# Estado: loaded active running

# PostgreSQL Database
systemctl status postgresql@17-main.service
# Estado: loaded active running

# Nginx (Reverse Proxy)
systemctl status nginx.service
# Estado: loaded active running
```

### Configuración de Servicios

```bash
# Habilitar servicios al inicio
systemctl enable zabbix-server2
systemctl enable postgresql@17-main
systemctl enable nginx
systemctl enable php8.2-fpm  # o la versión correspondiente
```

---

## Usuarios y Permisos

### Usuario Zabbix

```bash
# Usuario del sistema para Zabbix
Usuario: zabbix
Home: /home/zabbix
Shell: /bin/bash
```

### Permisos de Directorios

```bash
# Directorios de Zabbix
/etc/zabbix/              # Configuraciones (root:zabbix)
/var/log/zabbix/          # Logs (zabbix:zabbix)
/run/zabbix/              # Runtime files (zabbix:zabbix)
/var/log/snmptrap/        # SNMP traps (zabbix:zabbix)
```

---

## Configuración de Red

### Puertos Utilizados

```bash
# Zabbix Server
10051/tcp    # Zabbix trapper
10050/tcp    # Zabbix agent

# Web Interface
80/tcp       # HTTP (Nginx)
443/tcp      # HTTPS (si está configurado)

# Database
5432/tcp     # PostgreSQL
3306/tcp     # MariaDB (si se usa)
```

### Firewall (si aplica)

```bash
# UFW o iptables
# Permitir tráfico Zabbix
ufw allow 10051/tcp
ufw allow 10050/tcp
ufw allow 80/tcp
ufw allow 443/tcp
```

---

## Dependencias del Sistema

### Herramientas de Monitoreo

```bash
# SNMP
snmptrapd                    # Daemon de SNMP traps

# Ping utilities
fping                        # Fast ping utility
fping6                       # IPv6 fast ping
```

### Ubicaciones de Binarios

```bash
# Configurado en zabbix_server.conf
FpingLocation=/usr/bin/fping
Fping6Location=/usr/bin/fping6
```

---

## Variables de Entorno

### Python Virtual Environment

```bash
# Si se usa un entorno virtual
/opt/venv/                   # Ubicación del venv
source /opt/venv/bin/activate
```

### PATH

```bash
# Asegurar que Python y utilidades estén en PATH
export PATH="/usr/local/bin:/usr/bin:/bin:$PATH"
```

---

## Comandos de Instalación Base

### Actualizar Sistema

```bash
apt update
apt upgrade -y
```

### Instalar Zabbix Repository

```bash
wget https://repo.zabbix.com/zabbix/8.0/debian/pool/main/z/zabbix-release/zabbix-release_latest+debian13_all.deb
dpkg -i zabbix-release_latest+debian13_all.deb
apt update
```

### Instalar Componentes Zabbix

```bash
apt install -y zabbix-server-pgsql zabbix-frontend-php zabbix-nginx-conf zabbix-sql-scripts zabbix-agent2
```

### Instalar PostgreSQL

```bash
apt install -y postgresql postgresql-contrib
```

### Instalar Python y Dependencias

```bash
apt install -y python3 python3-pip python3-venv python3-dev
pip3 install pyzabbix==1.3.1
pip3 install pynetbox==7.4.1
pip3 install requests
```

### Instalar MariaDB (opcional)

```bash
apt install -y mariadb-server mariadb-client
```

---

## Verificación de Instalación

```bash
# Verificar versiones
zabbix_server --version
python3 --version
pip3 list | grep -E "pyzabbix|pynetbox"
psql --version

# Verificar servicios
systemctl status zabbix-server2
systemctl status postgresql@17-main
systemctl status nginx
```

---

## Logs del Sistema

```bash
# Logs de Zabbix
tail -f /var/log/zabbix/zabbix_server.log

# Logs de PostgreSQL
tail -f /var/log/postgresql/postgresql-17-main.log

# Logs de Nginx
tail -f /var/log/nginx/access.log
tail -f /var/log/nginx/error.log

# Logs del sistema
journalctl -u zabbix-server2 -f
journalctl -u postgresql@17-main -f
```

---

## Notas Importantes

> [!IMPORTANT]
> - Esta configuración usa Zabbix 8.0.0 alpha1, considerar versión estable para producción
> - PostgreSQL es el backend de base de datos principal
> - Python 3.13.5 es una versión muy reciente, verificar compatibilidad

> [!TIP]
> - Mantener un snapshot del sistema antes de actualizaciones mayores
> - Documentar cualquier cambio en configuraciones personalizadas
> - Realizar backups regulares de la base de datos PostgreSQL
