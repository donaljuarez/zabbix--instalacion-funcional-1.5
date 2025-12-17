# Configuración de Base de Datos - Zabbix Server v1.5

## Información General

El servidor Zabbix utiliza **PostgreSQL 17** como backend principal de base de datos.

---

## PostgreSQL Configuration

### Información de Conexión

```
Host: localhost
Port: 5432 (default)
Database: zabbix
User: zabbix
Password: Admin!6508
Schema: public (default)
```

> [!WARNING]
> Cambiar la contraseña en producción

---

## Instalación de PostgreSQL

### Paso 1: Instalar PostgreSQL

```bash
# Actualizar repositorios
apt update

# Instalar PostgreSQL
apt install -y postgresql postgresql-contrib

# Verificar instalación
psql --version
# Salida esperada: psql (PostgreSQL) 17.x
```

### Paso 2: Configurar PostgreSQL para Zabbix

```bash
# Cambiar a usuario postgres
sudo -u postgres psql

# Crear usuario zabbix
CREATE USER zabbix WITH PASSWORD 'Admin!6508';

# Crear base de datos
CREATE DATABASE zabbix OWNER zabbix;

# Otorgar privilegios
GRANT ALL PRIVILEGES ON DATABASE zabbix TO zabbix;

# Salir
\q
```

### Paso 3: Importar Esquema de Zabbix

```bash
# Descomprimir y cargar esquema inicial
zcat /usr/share/zabbix-sql-scripts/postgresql/server.sql.gz | sudo -u zabbix psql zabbix

# Verificar tablas creadas
sudo -u zabbix psql -d zabbix -c "\dt" | wc -l
# Debería mostrar más de 100 tablas
```

---

## Configuración de PostgreSQL

### Archivo postgresql.conf

**Ubicación:** `/etc/postgresql/17/main/postgresql.conf`

#### Parámetros Recomendados para Zabbix

```ini
# Memory Settings
shared_buffers = 256MB              # 25% de RAM disponible
effective_cache_size = 1GB          # 50-75% de RAM disponible
work_mem = 16MB                     # Para operaciones de ordenamiento
maintenance_work_mem = 128MB        # Para VACUUM y CREATE INDEX

# Connection Settings
max_connections = 100               # Suficiente para Zabbix
listen_addresses = 'localhost'      # Solo conexiones locales

# Write Ahead Log (WAL)
wal_buffers = 16MB
checkpoint_completion_target = 0.9

# Query Planning
random_page_cost = 1.1              # Para SSD
effective_io_concurrency = 200      # Para SSD

# Logging
log_line_prefix = '%t [%p]: [%l-1] user=%u,db=%d,app=%a,client=%h '
log_checkpoints = on
log_connections = on
log_disconnections = on
log_duration = off
log_lock_waits = on
```

### Archivo pg_hba.conf

**Ubicación:** `/etc/postgresql/17/main/pg_hba.conf`

```conf
# TYPE  DATABASE        USER            ADDRESS                 METHOD

# Local connections
local   all             postgres                                peer
local   all             all                                     peer

# IPv4 local connections
host    zabbix          zabbix          127.0.0.1/32            md5
host    all             all             127.0.0.1/32            md5

# IPv6 local connections
host    zabbix          zabbix          ::1/128                 md5
host    all             all             ::1/128                 md5
```

### Aplicar Cambios

```bash
# Reiniciar PostgreSQL
systemctl restart postgresql@17-main

# Verificar estado
systemctl status postgresql@17-main
```

---

## Mantenimiento de Base de Datos

### Backup Completo

```bash
# Backup manual
sudo -u postgres pg_dump zabbix > /backup/zabbix_$(date +%Y%m%d_%H%M%S).sql

# Backup comprimido
sudo -u postgres pg_dump zabbix | gzip > /backup/zabbix_$(date +%Y%m%d_%H%M%S).sql.gz

# Backup con formato custom (más rápido para restaurar)
sudo -u postgres pg_dump -Fc zabbix > /backup/zabbix_$(date +%Y%m%d_%H%M%S).dump
```

### Script de Backup Automatizado

```bash
#!/bin/bash
# /usr/local/bin/backup_zabbix_db.sh

BACKUP_DIR="/backup/zabbix"
RETENTION_DAYS=30
DATE=$(date +%Y%m%d_%H%M%S)

# Crear directorio si no existe
mkdir -p $BACKUP_DIR

# Realizar backup
sudo -u postgres pg_dump -Fc zabbix > $BACKUP_DIR/zabbix_$DATE.dump

# Comprimir backup SQL adicional
sudo -u postgres pg_dump zabbix | gzip > $BACKUP_DIR/zabbix_$DATE.sql.gz

# Eliminar backups antiguos
find $BACKUP_DIR -name "zabbix_*.dump" -mtime +$RETENTION_DAYS -delete
find $BACKUP_DIR -name "zabbix_*.sql.gz" -mtime +$RETENTION_DAYS -delete

# Log
echo "$(date): Backup completado - $BACKUP_DIR/zabbix_$DATE.dump" >> /var/log/zabbix/backup.log
```

### Programar Backup con Cron

```bash
# Editar crontab
crontab -e

# Backup diario a las 2 AM
0 2 * * * /usr/local/bin/backup_zabbix_db.sh
```

### Restaurar Backup

```bash
# Desde archivo .sql
sudo -u postgres psql zabbix < /backup/zabbix_20251210_020000.sql

# Desde archivo .sql.gz
gunzip -c /backup/zabbix_20251210_020000.sql.gz | sudo -u postgres psql zabbix

# Desde archivo .dump (formato custom)
sudo -u postgres pg_restore -d zabbix /backup/zabbix_20251210_020000.dump

# Restaurar eliminando base de datos existente
sudo -u postgres dropdb zabbix
sudo -u postgres createdb -O zabbix zabbix
sudo -u postgres pg_restore -d zabbix /backup/zabbix_20251210_020000.dump
```

---

## Optimización de Base de Datos

### VACUUM y ANALYZE

```bash
# VACUUM completo (libera espacio)
sudo -u postgres psql -d zabbix -c "VACUUM FULL;"

# ANALYZE (actualiza estadísticas)
sudo -u postgres psql -d zabbix -c "ANALYZE;"

# VACUUM ANALYZE (combinado)
sudo -u postgres psql -d zabbix -c "VACUUM ANALYZE;"
```

### Configurar Auto-Vacuum

```sql
-- En postgresql.conf
autovacuum = on
autovacuum_max_workers = 3
autovacuum_naptime = 1min
```

### Reindexar Base de Datos

```bash
# Reindexar toda la base de datos
sudo -u postgres reindexdb -d zabbix

# Reindexar tabla específica
sudo -u postgres psql -d zabbix -c "REINDEX TABLE history;"
```

---

## Monitoreo de Base de Datos

### Verificar Tamaño de Base de Datos

```sql
-- Conectar a PostgreSQL
sudo -u postgres psql

-- Tamaño de base de datos
SELECT pg_size_pretty(pg_database_size('zabbix'));

-- Tamaño de tablas
SELECT 
    schemaname,
    tablename,
    pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) AS size
FROM pg_tables
WHERE schemaname = 'public'
ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC
LIMIT 20;
```

### Consultas Activas

```sql
-- Ver consultas en ejecución
SELECT 
    pid,
    usename,
    application_name,
    client_addr,
    state,
    query,
    query_start
FROM pg_stat_activity
WHERE datname = 'zabbix'
ORDER BY query_start;

-- Matar consulta lenta
SELECT pg_terminate_backend(pid);
```

### Estadísticas de Tablas

```sql
-- Estadísticas de acceso a tablas
SELECT 
    schemaname,
    tablename,
    seq_scan,
    seq_tup_read,
    idx_scan,
    idx_tup_fetch,
    n_tup_ins,
    n_tup_upd,
    n_tup_del
FROM pg_stat_user_tables
ORDER BY seq_scan DESC
LIMIT 20;
```

---

## Particionamiento de Tablas (Opcional)

### Tablas Candidatas para Particionamiento

Las tablas de historial de Zabbix crecen rápidamente:

- `history` - Datos numéricos
- `history_str` - Datos de texto
- `history_uint` - Datos numéricos sin signo
- `history_text` - Datos de texto largo
- `trends` - Datos de tendencias
- `trends_uint` - Tendencias sin signo

### Ejemplo de Particionamiento por Fecha

```sql
-- Crear tabla particionada (ejemplo para history)
CREATE TABLE history_partitioned (
    itemid bigint NOT NULL,
    clock integer NOT NULL,
    value numeric(16,4) NOT NULL,
    ns integer NOT NULL
) PARTITION BY RANGE (clock);

-- Crear particiones mensuales
CREATE TABLE history_2025_12 PARTITION OF history_partitioned
    FOR VALUES FROM (1733011200) TO (1735689600);

-- Índices en particiones
CREATE INDEX ON history_2025_12 (itemid, clock);
```

---

## Housekeeping

### Configuración de Housekeeping en Zabbix

El housekeeping elimina datos antiguos automáticamente:

```
Configuration → Housekeeping

History storage period: 90 days
Trend storage period: 365 days
```

### Housekeeping Manual

```sql
-- Eliminar historia antigua (más de 90 días)
DELETE FROM history WHERE clock < EXTRACT(EPOCH FROM NOW() - INTERVAL '90 days');
DELETE FROM history_uint WHERE clock < EXTRACT(EPOCH FROM NOW() - INTERVAL '90 days');
DELETE FROM history_str WHERE clock < EXTRACT(EPOCH FROM NOW() - INTERVAL '90 days');
DELETE FROM history_text WHERE clock < EXTRACT(EPOCH FROM NOW() - INTERVAL '90 days');

-- Eliminar tendencias antiguas (más de 1 año)
DELETE FROM trends WHERE clock < EXTRACT(EPOCH FROM NOW() - INTERVAL '365 days');
DELETE FROM trends_uint WHERE clock < EXTRACT(EPOCH FROM NOW() - INTERVAL '365 days');
```

---

## Migración de Base de Datos

### Exportar Base de Datos Completa

```bash
# Exportar con pg_dump
sudo -u postgres pg_dump -Fc -f /tmp/zabbix_migration.dump zabbix

# Copiar a servidor de producción
scp /tmp/zabbix_migration.dump user@production-server:/tmp/
```

### Importar en Servidor de Producción

```bash
# En servidor de producción
# Crear base de datos
sudo -u postgres createdb -O zabbix zabbix

# Importar datos
sudo -u postgres pg_restore -d zabbix /tmp/zabbix_migration.dump

# Verificar
sudo -u postgres psql -d zabbix -c "SELECT COUNT(*) FROM hosts;"
```

---

## Troubleshooting

### Conexión Rechazada

```bash
# Verificar que PostgreSQL esté corriendo
systemctl status postgresql@17-main

# Verificar puerto
netstat -tlnp | grep 5432

# Verificar logs
tail -f /var/log/postgresql/postgresql-17-main.log
```

### Problemas de Rendimiento

```sql
-- Identificar consultas lentas
SELECT 
    query,
    calls,
    total_time,
    mean_time,
    max_time
FROM pg_stat_statements
ORDER BY mean_time DESC
LIMIT 20;
```

### Espacio en Disco

```bash
# Verificar espacio usado por PostgreSQL
du -sh /var/lib/postgresql/17/main/

# Tablas más grandes
sudo -u postgres psql -d zabbix -c "
SELECT 
    tablename,
    pg_size_pretty(pg_total_relation_size('public.'||tablename)) AS size
FROM pg_tables
WHERE schemaname = 'public'
ORDER BY pg_total_relation_size('public.'||tablename) DESC
LIMIT 10;
"
```

---

## Comandos Útiles

```bash
# Conectar a base de datos
sudo -u postgres psql -d zabbix

# Listar bases de datos
\l

# Listar tablas
\dt

# Describir tabla
\d table_name

# Ver usuarios
\du

# Salir
\q

# Ejecutar query desde línea de comandos
sudo -u postgres psql -d zabbix -c "SELECT version();"

# Ejecutar script SQL
sudo -u postgres psql -d zabbix -f script.sql
```

---

## Notas Importantes

> [!IMPORTANT]
> - PostgreSQL 17 es la versión utilizada en el servidor de pruebas
> - El housekeeping automático debe estar habilitado para evitar crecimiento excesivo
> - Realizar backups diarios de la base de datos
> - Monitorear el tamaño de las tablas de historial regularmente

> [!TIP]
> - Usar formato custom (.dump) para backups más rápidos
> - Configurar auto-vacuum para mantener rendimiento
> - Considerar particionamiento para tablas grandes
> - Mantener estadísticas actualizadas con ANALYZE

> [!CAUTION]
> - No ejecutar VACUUM FULL en producción sin ventana de mantenimiento
> - Los backups pueden ser grandes (varios GB)
> - Verificar espacio en disco antes de operaciones de mantenimiento
