# Guía de Exportación e Importación de Plantillas - Zabbix v1.5

## Resumen

Esta guía explica cómo exportar plantillas del servidor de pruebas e importarlas en el servidor de producción.

---

## Métodos de Exportación

### Método 1: Interfaz Web (Manual)

#### Exportar Plantilla Individual

```
1. Iniciar sesión en Zabbix Web
2. Ir a: Configuration → Templates
3. Seleccionar la plantilla a exportar (checkbox)
4. Click en "Export" en la parte inferior
5. Formato: XML
6. Guardar archivo .xml
```

#### Exportar Múltiples Plantillas

```
1. Configuration → Templates
2. Seleccionar múltiples plantillas (checkboxes)
3. Click en "Export"
4. Se descargará un archivo XML con todas las plantillas
```

### Método 2: API de Zabbix (Automatizado)

#### Script de Exportación Completa

**Ubicación:** `/home/zabbix/scripts/export_all_templates.py`

```python
#!/usr/bin/env python3
"""
Script para exportar todas las plantillas de Zabbix
Versión: 1.5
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

def zabbix_api_call(server, method, params, auth_token=None):
    """Llamada genérica a la API de Zabbix"""
    data = {
        "jsonrpc": "2.0",
        "method": method,
        "params": params,
        "id": 1
    }
    if auth_token:
        data["auth"] = auth_token
    
    response = requests.post(f"{server}/api_jsonrpc.php", json=data)
    result = response.json()
    
    if "error" in result:
        raise Exception(f"API Error: {result['error']}")
    
    return result.get("result")

def zabbix_login(server, user, password):
    """Autenticación en Zabbix API"""
    return zabbix_api_call(server, "user.login", {
        "username": user,
        "password": password
    })

def get_all_templates(server, auth_token):
    """Obtener todas las plantillas"""
    return zabbix_api_call(server, "template.get", {
        "output": ["templateid", "host", "name", "description"]
    }, auth_token)

def get_template_groups(server, auth_token):
    """Obtener grupos de plantillas"""
    return zabbix_api_call(server, "templategroup.get", {
        "output": ["groupid", "name"]
    }, auth_token)

def export_template(server, auth_token, template_id):
    """Exportar una plantilla específica en formato XML"""
    return zabbix_api_call(server, "configuration.export", {
        "options": {
            "templates": [template_id]
        },
        "format": "xml"
    }, auth_token)

def export_template_group(server, auth_token, group_id):
    """Exportar un grupo completo de plantillas"""
    return zabbix_api_call(server, "configuration.export", {
        "options": {
            "templateGroups": [group_id]
        },
        "format": "xml"
    }, auth_token)

def sanitize_filename(name):
    """Limpiar nombre de archivo"""
    return "".join(c if c.isalnum() or c in (' ', '-', '_') else '_' for c in name)

def main():
    print("=" * 60)
    print("Exportación de Plantillas Zabbix - Version 1.5")
    print("=" * 60)
    
    # Crear directorio de exportación
    timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
    export_path = f"{EXPORT_DIR}/{timestamp}"
    os.makedirs(export_path, exist_ok=True)
    
    print(f"\n📁 Directorio de exportación: {export_path}")
    
    # Autenticar
    print("\n🔐 Autenticando en Zabbix...")
    try:
        auth_token = zabbix_login(ZABBIX_SERVER, ZABBIX_USER, ZABBIX_PASSWORD)
        print("✓ Autenticación exitosa")
    except Exception as e:
        print(f"✗ Error de autenticación: {e}")
        return
    
    # Obtener grupos de plantillas
    print("\n📋 Obteniendo grupos de plantillas...")
    try:
        groups = get_template_groups(ZABBIX_SERVER, auth_token)
        print(f"✓ Encontrados {len(groups)} grupos")
    except Exception as e:
        print(f"✗ Error obteniendo grupos: {e}")
        groups = []
    
    # Exportar grupos
    if groups:
        groups_path = f"{export_path}/groups"
        os.makedirs(groups_path, exist_ok=True)
        
        print("\n📦 Exportando grupos de plantillas...")
        for group in groups:
            group_name = group['name']
            group_id = group['groupid']
            
            try:
                xml_content = export_template_group(ZABBIX_SERVER, auth_token, group_id)
                filename = f"{groups_path}/{sanitize_filename(group_name)}.xml"
                
                with open(filename, 'w', encoding='utf-8') as f:
                    f.write(xml_content)
                
                print(f"  ✓ {group_name}")
            except Exception as e:
                print(f"  ✗ Error en {group_name}: {e}")
    
    # Obtener plantillas individuales
    print("\n📋 Obteniendo lista de plantillas...")
    try:
        templates = get_all_templates(ZABBIX_SERVER, auth_token)
        print(f"✓ Encontradas {len(templates)} plantillas")
    except Exception as e:
        print(f"✗ Error obteniendo plantillas: {e}")
        return
    
    # Exportar cada plantilla
    templates_path = f"{export_path}/templates"
    os.makedirs(templates_path, exist_ok=True)
    
    print("\n📦 Exportando plantillas individuales...")
    success_count = 0
    error_count = 0
    
    for i, template in enumerate(templates, 1):
        template_id = template['templateid']
        template_name = template['host']
        template_display = template.get('name', template_name)
        
        try:
            xml_content = export_template(ZABBIX_SERVER, auth_token, template_id)
            
            # Guardar archivo
            filename = f"{templates_path}/{sanitize_filename(template_name)}.xml"
            with open(filename, 'w', encoding='utf-8') as f:
                f.write(xml_content)
            
            print(f"  [{i}/{len(templates)}] ✓ {template_display}")
            success_count += 1
            
        except Exception as e:
            print(f"  [{i}/{len(templates)}] ✗ Error en {template_display}: {e}")
            error_count += 1
    
    # Crear archivo de índice
    index_file = f"{export_path}/INDEX.txt"
    with open(index_file, 'w', encoding='utf-8') as f:
        f.write("=" * 60 + "\n")
        f.write("Exportación de Plantillas Zabbix - Version 1.5\n")
        f.write("=" * 60 + "\n\n")
        f.write(f"Fecha de exportación: {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}\n")
        f.write(f"Servidor: {ZABBIX_SERVER}\n")
        f.write(f"Total de plantillas: {len(templates)}\n")
        f.write(f"Exportadas exitosamente: {success_count}\n")
        f.write(f"Errores: {error_count}\n")
        f.write(f"Total de grupos: {len(groups)}\n\n")
        
        f.write("PLANTILLAS EXPORTADAS:\n")
        f.write("-" * 60 + "\n")
        for template in sorted(templates, key=lambda x: x['host']):
            f.write(f"- {template['host']}\n")
            if template.get('description'):
                f.write(f"  Descripción: {template['description'][:100]}\n")
        
        if groups:
            f.write("\n\nGRUPOS EXPORTADOS:\n")
            f.write("-" * 60 + "\n")
            for group in sorted(groups, key=lambda x: x['name']):
                f.write(f"- {group['name']}\n")
    
    # Crear archivo comprimido
    print("\n📦 Creando archivo comprimido...")
    import tarfile
    archive_name = f"{EXPORT_DIR}/zabbix_templates_{timestamp}.tar.gz"
    
    with tarfile.open(archive_name, "w:gz") as tar:
        tar.add(export_path, arcname=os.path.basename(export_path))
    
    print(f"✓ Archivo creado: {archive_name}")
    
    # Resumen final
    print("\n" + "=" * 60)
    print("RESUMEN DE EXPORTACIÓN")
    print("=" * 60)
    print(f"📁 Directorio: {export_path}")
    print(f"📦 Archivo comprimido: {archive_name}")
    print(f"✓ Plantillas exportadas: {success_count}/{len(templates)}")
    print(f"✓ Grupos exportados: {len(groups)}")
    if error_count > 0:
        print(f"⚠️  Errores: {error_count}")
    print("=" * 60)
    
    print(f"\n📝 Ver detalles en: {index_file}")

if __name__ == "__main__":
    main()
```

#### Uso del Script

```bash
# Crear directorio de exportación
mkdir -p /home/zabbix/template_exports

# Ejecutar script
cd /home/zabbix/scripts
python3 export_all_templates.py

# Salida esperada:
# ============================================================
# Exportación de Plantillas Zabbix - Version 1.5
# ============================================================
# 
# 📁 Directorio de exportación: /home/zabbix/template_exports/20251210_150000
# 🔐 Autenticando en Zabbix...
# ✓ Autenticación exitosa
# ...
```

---

## Transferir Plantillas a Producción

### Método 1: SCP (Secure Copy)

```bash
# Desde servidor de pruebas
cd /home/zabbix/template_exports
scp zabbix_templates_*.tar.gz user@production-server:/tmp/

# En servidor de producción
cd /tmp
tar -xzf zabbix_templates_*.tar.gz
```

### Método 2: USB/Almacenamiento Externo

```bash
# Copiar a USB
cp zabbix_templates_*.tar.gz /media/usb/

# En servidor de producción
cp /media/usb/zabbix_templates_*.tar.gz /tmp/
cd /tmp
tar -xzf zabbix_templates_*.tar.gz
```

---

## Importar Plantillas en Producción

### Método 1: Interfaz Web (Manual)

#### Importar Plantilla Individual

```
1. Iniciar sesión en Zabbix Web (Producción)
2. Ir a: Configuration → Templates
3. Click en "Import" (esquina superior derecha)
4. Click en "Choose File"
5. Seleccionar archivo .xml
6. Configurar reglas de importación:
   ✓ Create new
   ✓ Update existing
   ✓ Delete missing
7. Click en "Import"
8. Verificar mensaje de éxito
```

#### Reglas de Importación Recomendadas

```
Templates:
  ✓ Create new
  ✓ Update existing
  □ Delete missing (usar con precaución)

Template groups:
  ✓ Create new
  ✓ Update existing

Items:
  ✓ Create new
  ✓ Update existing
  □ Delete missing

Triggers:
  ✓ Create new
  ✓ Update existing
  □ Delete missing

Graphs:
  ✓ Create new
  ✓ Update existing
  □ Delete missing

Discovery rules:
  ✓ Create new
  ✓ Update existing
  □ Delete missing

Value mappings:
  ✓ Create new
  ✓ Update existing
```

### Método 2: API de Zabbix (Automatizado)

#### Script de Importación Masiva

**Ubicación:** `/home/zabbix/scripts/import_all_templates.py`

```python
#!/usr/bin/env python3
"""
Script para importar plantillas a Zabbix
Versión: 1.5
"""

import requests
import os
import glob

# Configuración
ZABBIX_SERVER = "http://localhost"
ZABBIX_USER = "Admin"
ZABBIX_PASSWORD = "NUEVA_CONTRASEÑA_PRODUCCION"
IMPORT_DIR = "/tmp/20251210_150000/templates"

def zabbix_api_call(server, method, params, auth_token=None):
    """Llamada genérica a la API de Zabbix"""
    data = {
        "jsonrpc": "2.0",
        "method": method,
        "params": params,
        "id": 1
    }
    if auth_token:
        data["auth"] = auth_token
    
    response = requests.post(f"{server}/api_jsonrpc.php", json=data)
    result = response.json()
    
    if "error" in result:
        raise Exception(f"API Error: {result['error']}")
    
    return result.get("result")

def zabbix_login(server, user, password):
    """Autenticación en Zabbix API"""
    return zabbix_api_call(server, "user.login", {
        "username": user,
        "password": password
    })

def import_template(server, auth_token, xml_content):
    """Importar plantilla desde XML"""
    return zabbix_api_call(server, "configuration.import", {
        "format": "xml",
        "rules": {
            "templates": {
                "createMissing": True,
                "updateExisting": True
            },
            "templateGroups": {
                "createMissing": True,
                "updateExisting": True
            },
            "items": {
                "createMissing": True,
                "updateExisting": True
            },
            "triggers": {
                "createMissing": True,
                "updateExisting": True
            },
            "graphs": {
                "createMissing": True,
                "updateExisting": True
            },
            "discoveryRules": {
                "createMissing": True,
                "updateExisting": True
            },
            "valueMaps": {
                "createMissing": True,
                "updateExisting": True
            }
        },
        "source": xml_content
    }, auth_token)

def main():
    print("=" * 60)
    print("Importación de Plantillas Zabbix - Version 1.5")
    print("=" * 60)
    
    # Autenticar
    print("\n🔐 Autenticando en Zabbix...")
    try:
        auth_token = zabbix_login(ZABBIX_SERVER, ZABBIX_USER, ZABBIX_PASSWORD)
        print("✓ Autenticación exitosa")
    except Exception as e:
        print(f"✗ Error de autenticación: {e}")
        return
    
    # Obtener archivos XML
    xml_files = glob.glob(f"{IMPORT_DIR}/*.xml")
    
    if not xml_files:
        print(f"\n⚠️  No se encontraron archivos XML en {IMPORT_DIR}")
        return
    
    print(f"\n📋 Encontrados {len(xml_files)} archivos XML")
    
    # Importar cada plantilla
    print("\n📦 Importando plantillas...")
    success_count = 0
    error_count = 0
    
    for i, xml_file in enumerate(xml_files, 1):
        filename = os.path.basename(xml_file)
        
        try:
            # Leer contenido XML
            with open(xml_file, 'r', encoding='utf-8') as f:
                xml_content = f.read()
            
            # Importar
            import_template(ZABBIX_SERVER, auth_token, xml_content)
            
            print(f"  [{i}/{len(xml_files)}] ✓ {filename}")
            success_count += 1
            
        except Exception as e:
            print(f"  [{i}/{len(xml_files)}] ✗ Error en {filename}: {e}")
            error_count += 1
    
    # Resumen
    print("\n" + "=" * 60)
    print("RESUMEN DE IMPORTACIÓN")
    print("=" * 60)
    print(f"✓ Plantillas importadas: {success_count}/{len(xml_files)}")
    if error_count > 0:
        print(f"⚠️  Errores: {error_count}")
    print("=" * 60)

if __name__ == "__main__":
    main()
```

#### Uso del Script de Importación

```bash
# Ejecutar script
cd /home/zabbix/scripts
python3 import_all_templates.py
```

---

## Verificación Post-Importación

### Verificar Plantillas Importadas

```
1. Configuration → Templates
2. Verificar que las plantillas aparezcan en la lista
3. Abrir algunas plantillas y verificar:
   - Items
   - Triggers
   - Graphs
   - Discovery rules
```

### Verificar Grupos de Plantillas

```
1. Configuration → Template groups
2. Verificar que los grupos estén creados
3. Verificar que las plantillas estén asignadas correctamente
```

### Script de Verificación

```python
#!/usr/bin/env python3
"""
Verificar plantillas importadas
"""

import requests

ZABBIX_SERVER = "http://localhost"
ZABBIX_USER = "Admin"
ZABBIX_PASSWORD = "CONTRASEÑA"

def zabbix_login(server, user, password):
    data = {
        "jsonrpc": "2.0",
        "method": "user.login",
        "params": {"username": user, "password": password},
        "id": 1
    }
    response = requests.post(f"{server}/api_jsonrpc.php", json=data)
    return response.json().get("result")

def get_templates(server, auth_token):
    data = {
        "jsonrpc": "2.0",
        "method": "template.get",
        "params": {
            "output": ["templateid", "host", "name"],
            "selectItems": "count",
            "selectTriggers": "count",
            "selectGraphs": "count"
        },
        "auth": auth_token,
        "id": 1
    }
    response = requests.post(f"{server}/api_jsonrpc.php", json=data)
    return response.json().get("result", [])

# Autenticar
auth_token = zabbix_login(ZABBIX_SERVER, ZABBIX_USER, ZABBIX_PASSWORD)

# Obtener plantillas
templates = get_templates(ZABBIX_SERVER, auth_token)

# Mostrar resumen
print(f"\nTotal de plantillas: {len(templates)}\n")
print(f"{'Plantilla':<40} {'Items':<10} {'Triggers':<10} {'Graphs':<10}")
print("-" * 70)

for template in sorted(templates, key=lambda x: x['host']):
    print(f"{template['host']:<40} {template['items']:<10} {template['triggers']:<10} {template['graphs']:<10}")
```

---

## Plantillas Personalizadas

### Crear Plantilla Personalizada

```
1. Configuration → Templates
2. Click en "Create template"
3. Configurar:
   - Template name: Nombre técnico (sin espacios)
   - Visible name: Nombre descriptivo
   - Groups: Seleccionar grupo(s)
   - Description: Descripción detallada
4. Agregar Items, Triggers, Graphs según necesidad
5. Save
```

### Exportar Plantilla Personalizada

```
1. Seleccionar la plantilla
2. Export
3. Guardar XML
4. Documentar en control de versiones
```

---

## Mejores Prácticas

### Organización de Plantillas

```
1. Usar nombres descriptivos y consistentes
2. Agrupar por tipo de dispositivo/servicio
3. Usar prefijos para identificación rápida:
   - Template_OS_Linux
   - Template_Net_Cisco
   - Template_App_MySQL
```

### Control de Versiones

```bash
# Crear repositorio Git para plantillas
cd /home/zabbix/template_exports
git init
git add .
git commit -m "Backup plantillas $(date +%Y-%m-%d)"

# Crear tag de versión
git tag -a v1.5 -m "Version 1.5 - Producción"
```

### Documentación de Cambios

```
Mantener un archivo CHANGELOG.md:

# Changelog Plantillas Zabbix

## [1.5] - 2025-12-10
### Agregado
- Template_Net_MikroTik_Updates
- Template_Net_Cisco_Updates

### Modificado
- Template_OS_Linux: Agregado monitoreo de disco

### Eliminado
- Template_Old_Deprecated
```

---

## Troubleshooting

### Error: "Cannot import template"

```
Posibles causas:
1. Formato XML inválido
2. Dependencias faltantes
3. Conflictos de nombres
4. Permisos insuficientes

Solución:
- Verificar formato XML
- Importar dependencias primero
- Revisar logs: /var/log/zabbix/zabbix_server.log
```

### Error: "Template already exists"

```
Solución:
- Marcar "Update existing" en reglas de importación
- O eliminar plantilla existente primero
```

### Plantilla Importada pero sin Datos

```
Verificar:
1. Items están habilitados
2. Host está vinculado a la plantilla
3. Zabbix agent está corriendo en el host
4. No hay errores en items (Configuration → Hosts → Items)
```

---

## Automatización

### Cron Job para Exportación Automática

```bash
# Editar crontab
crontab -e

# Exportar plantillas semanalmente (domingos a las 3 AM)
0 3 * * 0 /usr/bin/python3 /home/zabbix/scripts/export_all_templates.py >> /var/log/zabbix/export_templates.log 2>&1
```

### Script de Sincronización

```bash
#!/bin/bash
# sync_templates.sh
# Sincronizar plantillas entre servidores

SOURCE_SERVER="10.9.8.59"
DEST_SERVER="production-server"

# Exportar desde pruebas
ssh zabbix@$SOURCE_SERVER "python3 /home/zabbix/scripts/export_all_templates.py"

# Copiar a producción
scp zabbix@$SOURCE_SERVER:/home/zabbix/template_exports/zabbix_templates_*.tar.gz /tmp/

# Importar en producción
ssh zabbix@$DEST_SERVER "cd /tmp && tar -xzf zabbix_templates_*.tar.gz && python3 /home/zabbix/scripts/import_all_templates.py"
```

---

## Checklist de Exportación/Importación

```
Exportación:
✓ Ejecutar script de exportación
✓ Verificar archivos XML generados
✓ Revisar INDEX.txt
✓ Crear archivo comprimido
✓ Verificar integridad del archivo

Transferencia:
✓ Copiar archivo a servidor de producción
✓ Verificar integridad después de copia
✓ Extraer archivos

Importación:
✓ Verificar conexión a Zabbix
✓ Configurar reglas de importación
✓ Ejecutar importación
✓ Verificar logs de errores
✓ Verificar plantillas en interfaz web

Post-Importación:
✓ Verificar items
✓ Verificar triggers
✓ Verificar graphs
✓ Probar con host de prueba
✓ Documentar cambios
```

---

## Notas Importantes

> [!IMPORTANT]
> - Siempre hacer backup antes de importar plantillas
> - Verificar compatibilidad de versiones de Zabbix
> - Probar en entorno de pruebas primero
> - Documentar todas las plantillas personalizadas

> [!TIP]
> - Usar nombres consistentes para plantillas
> - Mantener control de versiones
> - Exportar regularmente como backup
> - Documentar dependencias entre plantillas

> [!CAUTION]
> - No usar "Delete missing" sin verificar primero
> - Cuidado al sobrescribir plantillas en producción
> - Verificar que no haya hosts usando plantillas antes de eliminar
