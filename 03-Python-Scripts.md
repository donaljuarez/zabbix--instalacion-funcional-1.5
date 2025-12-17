# Scripts de Python - Zabbix Server v1.5

## Resumen de Scripts

Esta documentación cubre todos los scripts de Python identificados en el servidor Zabbix de pruebas, su propósito, uso y configuración.

---

## 1. organize_templates.py

**Ubicación:** `/home/zabbix/organize_templates.py`  
**Líneas de código:** 76  
**Propósito:** Organizar y crear grupos de plantillas en Zabbix mediante la API

### Descripción

Este script se conecta a la API de Zabbix para crear automáticamente grupos de plantillas organizados por tipo de dispositivo y fecha. Es útil para mantener una estructura ordenada de plantillas en el servidor Zabbix.

### Configuración

```python
# Configuración del servidor
ZABBIX_SERVER = "http://localhost"
ZABBIX_USER = "Admin"
ZABBIX_PASSWORD = "Admin!6508"
```

> [!WARNING]
> Cambiar las credenciales en producción

### Grupos de Plantillas Creados

El script crea los siguientes grupos:

1. **Plantillas Actualizaciones** - Grupo general de actualizaciones
2. **Actualizaciones_{fecha}** - Grupo con fecha actual (formato YYYY-MM-DD)
3. **MikroTik_Updates** - Actualizaciones específicas de MikroTik
4. **Cisco_Updates** - Actualizaciones específicas de Cisco
5. **Generic_Updates** - Actualizaciones genéricas

### Código Completo

```python
import requests
from datetime import datetime

# Configuración
ZABBIX_SERVER = "http://localhost"
ZABBIX_USER = "Admin"
ZABBIX_PASSWORD = "Admin!6508"

def zabbix_login(server, user, password):
    """Autenticación en Zabbix API"""
    data = {
        "jsonrpc": "2.0",
        "method": "user.login",
        "params": {
            "username": user,
            "password": password
        },
        "id": 1
    }
    response = requests.post(f"{server}/api_jsonrpc.php", json=data)
    result = response.json()
    return result.get("result")

def create_template_group(server, auth_token, group_name):
    """Crear un grupo de plantillas en Zabbix"""
    data = {
        "jsonrpc": "2.0",
        "method": "templategroup.create",
        "params": {
            "name": group_name
        },
        "auth": auth_token,
        "id": 1
    }
    response = requests.post(f"{server}/api_jsonrpc.php", json=data)
    result = response.json()
    if "result" in result:
        print(f"✓ Grupo '{group_name}' creado")
        return True
    else:
        if "already exists" in str(result.get('error', '')):
            print(f"• Grupo '{group_name}' ya existe")
            return True
        print(f"✗ Error creando grupo '{group_name}': {result.get('error', 'Unknown')}")
        return False

def main():
    print("=== Configuración de Estructura de Plantillas ===")
    
    # Grupos a crear
    today = datetime.now().strftime("%Y-%m-%d")
    groups = [
        "Plantillas Actualizaciones",
        f"Actualizaciones_{today}",
        "MikroTik_Updates",
        "Cisco_Updates",
        "Generic_Updates",
    ]
    
    # Autenticar
    auth_token = zabbix_login(ZABBIX_SERVER, ZABBIX_USER, ZABBIX_PASSWORD)
    if not auth_token:
        print("Error de autenticación")
        return
    
    print("\n=== Estructura creada exitosamente ===")
    print("Grupos disponibles:")
    for group in groups:
        print(f"  📁 {group}")
    
    # Crear grupos
    for group in groups:
        create_template_group(ZABBIX_SERVER, auth_token, group)

if __name__ == "__main__":
    main()
```

### Uso

```bash
# Ejecutar el script
cd /home/zabbix
python3 organize_templates.py

# Salida esperada:
# === Configuración de Estructura de Plantillas ===
# === Estructura creada exitosamente ===
# Grupos disponibles:
#   📁 Plantillas Actualizaciones
#   📁 Actualizaciones_2025-12-10
#   📁 MikroTik_Updates
#   📁 Cisco_Updates
#   📁 Generic_Updates
# ✓ Grupo 'Plantillas Actualizaciones' creado
# ...
```

### Dependencias

```bash
pip3 install requests
```

---

## 2. Otros Scripts Identificados

### dm.py

**Ubicación:** `/home/zabbix/community-templates/Unsorted/template_domainmonitor/6.2/files/dm.py`  
**Propósito:** Monitor de dominios  
**Descripción:** Script para monitorear el estado y expiración de dominios

### makemd.py

**Ubicación:** Similar a dm.py en community-templates  
**Propósito:** Generación de documentación en formato Markdown  
**Descripción:** Utilidad para crear documentación automática

### postfix_ge (scripts)

**Ubicación:** `/home/zabbix/community-templates/.../postfix_ge*`  
**Propósito:** Monitoreo de Postfix  
**Descripción:** Scripts para monitorear el servicio de correo Postfix

### make_mo.sh

**Ubicación:** `/home/zabbix/.../make_mo.sh`  
**Propósito:** Compilación de archivos de localización  
**Descripción:** Script bash para compilar archivos .po a .mo para internacionalización

---

## Integración con Zabbix API

### Métodos de API Utilizados

#### 1. user.login

```python
# Autenticación
data = {
    "jsonrpc": "2.0",
    "method": "user.login",
    "params": {
        "username": "Admin",
        "password": "Admin!6508"
    },
    "id": 1
}
```

#### 2. templategroup.create

```python
# Crear grupo de plantillas
data = {
    "jsonrpc": "2.0",
    "method": "templategroup.create",
    "params": {
        "name": "Nombre del Grupo"
    },
    "auth": "token_de_autenticacion",
    "id": 1
}
```

### Otros Métodos Útiles de la API

```python
# Obtener plantillas
{
    "jsonrpc": "2.0",
    "method": "template.get",
    "params": {
        "output": "extend"
    },
    "auth": "token",
    "id": 1
}

# Exportar plantilla
{
    "jsonrpc": "2.0",
    "method": "configuration.export",
    "params": {
        "options": {
            "templates": ["10001"]
        },
        "format": "xml"
    },
    "auth": "token",
    "id": 1
}

# Importar plantilla
{
    "jsonrpc": "2.0",
    "method": "configuration.import",
    "params": {
        "format": "xml",
        "rules": {
            "templates": {
                "createMissing": true,
                "updateExisting": true
            }
        },
        "source": "XML_CONTENT_HERE"
    },
    "auth": "token",
    "id": 1
}
```

---

## Integración con NetBox

### Librería pynetbox

**Versión instalada:** 7.4.1

### Uso Básico

```python
import pynetbox

# Conectar a NetBox
nb = pynetbox.api(
    url='http://netbox-server',
    token='your-api-token'
)

# Obtener dispositivos
devices = nb.dcim.devices.all()

# Sincronizar con Zabbix
for device in devices:
    # Lógica de sincronización
    pass
```

---

## Script de Exportación de Plantillas

### export_templates.py (Crear para producción)

```python
#!/usr/bin/env python3
"""
Script para exportar todas las plantillas de Zabbix
"""

import requests
import json
import os
from datetime import datetime

# Configuración
ZABBIX_SERVER = "http://localhost"
ZABBIX_USER = "Admin"
ZABBIX_PASSWORD = "Admin!6508"
EXPORT_DIR = "/home/zabbix/template_exports"

def zabbix_login(server, user, password):
    """Autenticación en Zabbix API"""
    data = {
        "jsonrpc": "2.0",
        "method": "user.login",
        "params": {
            "username": user,
            "password": password
        },
        "id": 1
    }
    response = requests.post(f"{server}/api_jsonrpc.php", json=data)
    result = response.json()
    return result.get("result")

def get_all_templates(server, auth_token):
    """Obtener todas las plantillas"""
    data = {
        "jsonrpc": "2.0",
        "method": "template.get",
        "params": {
            "output": ["templateid", "host", "name"]
        },
        "auth": auth_token,
        "id": 1
    }
    response = requests.post(f"{server}/api_jsonrpc.php", json=data)
    result = response.json()
    return result.get("result", [])

def export_template(server, auth_token, template_id):
    """Exportar una plantilla específica"""
    data = {
        "jsonrpc": "2.0",
        "method": "configuration.export",
        "params": {
            "options": {
                "templates": [template_id]
            },
            "format": "xml"
        },
        "auth": auth_token,
        "id": 1
    }
    response = requests.post(f"{server}/api_jsonrpc.php", json=data)
    result = response.json()
    return result.get("result", "")

def main():
    # Crear directorio de exportación
    os.makedirs(EXPORT_DIR, exist_ok=True)
    
    # Autenticar
    print("Autenticando en Zabbix...")
    auth_token = zabbix_login(ZABBIX_SERVER, ZABBIX_USER, ZABBIX_PASSWORD)
    if not auth_token:
        print("Error de autenticación")
        return
    
    # Obtener plantillas
    print("Obteniendo lista de plantillas...")
    templates = get_all_templates(ZABBIX_SERVER, auth_token)
    print(f"Encontradas {len(templates)} plantillas")
    
    # Exportar cada plantilla
    timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
    for template in templates:
        template_id = template['templateid']
        template_name = template['host']
        
        print(f"Exportando: {template_name}...")
        xml_content = export_template(ZABBIX_SERVER, auth_token, template_id)
        
        # Guardar archivo
        filename = f"{EXPORT_DIR}/{template_name}_{timestamp}.xml"
        with open(filename, 'w', encoding='utf-8') as f:
            f.write(xml_content)
        
        print(f"  ✓ Guardado en: {filename}")
    
    print(f"\n=== Exportación completada ===")
    print(f"Total de plantillas exportadas: {len(templates)}")
    print(f"Ubicación: {EXPORT_DIR}")

if __name__ == "__main__":
    main()
```

### Uso del Script de Exportación

```bash
# Crear el script
nano /home/zabbix/export_templates.py

# Dar permisos de ejecución
chmod +x /home/zabbix/export_templates.py

# Ejecutar
python3 /home/zabbix/export_templates.py
```

---

## Variables de Entorno

### Configuración Recomendada

```bash
# Crear archivo .env
cat > /home/zabbix/.env << 'EOF'
ZABBIX_SERVER=http://localhost
ZABBIX_USER=Admin
ZABBIX_PASSWORD=Admin!6508
ZABBIX_API_URL=http://localhost/api_jsonrpc.php
NETBOX_URL=http://netbox-server
NETBOX_TOKEN=your-netbox-token
EOF

# Proteger el archivo
chmod 600 /home/zabbix/.env
```

### Uso en Scripts

```python
import os
from dotenv import load_dotenv

# Cargar variables de entorno
load_dotenv('/home/zabbix/.env')

ZABBIX_SERVER = os.getenv('ZABBIX_SERVER')
ZABBIX_USER = os.getenv('ZABBIX_USER')
ZABBIX_PASSWORD = os.getenv('ZABBIX_PASSWORD')
```

---

## Automatización con Cron

### Programar Ejecución de Scripts

```bash
# Editar crontab
crontab -e

# Ejecutar organize_templates.py diariamente a las 2 AM
0 2 * * * /usr/bin/python3 /home/zabbix/organize_templates.py >> /var/log/zabbix/organize_templates.log 2>&1

# Exportar plantillas semanalmente (domingos a las 3 AM)
0 3 * * 0 /usr/bin/python3 /home/zabbix/export_templates.py >> /var/log/zabbix/export_templates.log 2>&1
```

---

## Logging

### Configuración de Logs para Scripts

```python
import logging

# Configurar logging
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    handlers=[
        logging.FileHandler('/var/log/zabbix/script.log'),
        logging.StreamHandler()
    ]
)

logger = logging.getLogger(__name__)

# Uso
logger.info("Script iniciado")
logger.error("Error en la ejecución")
```

---

## Notas Importantes

> [!IMPORTANT]
> - Todos los scripts usan la librería `pyzabbix` versión 1.3.1
> - La integración con NetBox usa `pynetbox` versión 7.4.1
> - Los scripts deben ejecutarse con Python 3.13.5 o compatible

> [!TIP]
> - Mantener copias de seguridad de todos los scripts personalizados
> - Documentar cualquier modificación a los scripts
> - Usar variables de entorno para credenciales sensibles

> [!CAUTION]
> - No commitear archivos con credenciales a repositorios públicos
> - Cambiar todas las credenciales en producción
> - Validar scripts en entorno de pruebas antes de producción
