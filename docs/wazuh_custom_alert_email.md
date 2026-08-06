# Wazuh: alerta personalizada por correo con `custom-alert-email`

Este documento resume una prueba controlada para generar una alerta personalizada en Wazuh desde un agente Windows y enviarla por correo mediante una integración custom llamada `custom-alert-email`.

## Objetivo

Configurar una alerta crítica personalizada en Wazuh y enviar una notificación por correo con un cuerpo de mensaje más ordenado, incluyendo información del agente, nivel de alerta, regla, ubicación del evento e IP del equipo monitoreado.

## Escenario de prueba

| Componente | Descripción |
| --- | --- |
| Wazuh Manager | Servidor Ubuntu con Wazuh |
| Agente | Windows 10 |
| Notificación | Correo mediante Postfix/Gmail |
| Integración | `custom-alert-email` |
| Regla de prueba | `100100` |
| Nivel | `15` |
| Archivo monitoreado | `C:\wazuh-test\critical.log` |
| Texto de prueba | `WAZUH_CRITICAL_EMAIL_TEST` |

## Regla personalizada en Wazuh

En el servidor Wazuh, editar el archivo:

```bash
sudo nano /var/ossec/etc/rules/local_rules.xml
```

Ejemplo de regla:

```xml
<group name="custom_alert_email,windows,">
  <rule id="100100" level="15">
    <match>WAZUH_CRITICAL_EMAIL_TEST</match>
    <description>Prueba controlada de alerta crítica para validar notificación por correo</description>
  </rule>
</group>
```

Validar configuración y reiniciar Wazuh:

```bash
sudo /var/ossec/bin/wazuh-analysisd -t
sudo systemctl restart wazuh-manager
```

## Configuración de integración personalizada

Editar el archivo principal de configuración:

```bash
sudo nano /var/ossec/etc/ossec.conf
```

Agregar el bloque dentro de `<ossec_config>`:

```xml
<integration>
  <name>custom-alert-email.py</name>
  <level>14</level>
  <alert_format>json</alert_format>
</integration>
```

Con esta configuración, Wazuh ejecutará la integración para alertas de nivel `14` o superior.

Si se desea ejecutar solo para la regla personalizada, se puede usar:

```xml
<integration>
  <name>custom-alert-email</name>
  <rule_id>100100</rule_id>
  <alert_format>json</alert_format>
</integration>
```

## Script `custom-alert-email.py`

Crear el archivo:

```bash
sudo nano /var/ossec/integrations/custom-alert-email.py
```

Aunque el script sea Python, el archivo no necesita extensión `.py`. El nombre debe coincidir exactamente con el valor configurado en `<name>`.

Contenido:

```python
#!/usr/bin/env python3

import json
import subprocess
import sys
from email.message import EmailMessage

EMAIL_FROM = "wazuhsocn1@gmail.com"
EMAIL_TO = "wazuhsocn1@gmail.com"

def get_value(data, *keys, default="No disponible"):
    current = data
    for key in keys:
        if not isinstance(current, dict) or key not in current:
            return default
        current = current[key]
    return current

def main():
    if len(sys.argv) < 2:
        raise ValueError("No se recibió el archivo de alerta desde Wazuh")

    alert_file = sys.argv[1]

    with open(alert_file, "r", encoding="utf-8") as file:
        alert = json.load(file)

    rule_id = get_value(alert, "rule", "id")
    level = get_value(alert, "rule", "level")
    description = get_value(alert, "rule", "description")

    agent_name = get_value(alert, "agent", "name", default="Wazuh Manager")
    agent_id = get_value(alert, "agent", "id", default="000")
    agent_ip = get_value(alert, "agent", "ip")

    location = get_value(alert, "location")
    timestamp = get_value(alert, "timestamp")
    full_log = str(get_value(alert, "full_log", default=""))

    if len(full_log) > 1500:
        full_log = full_log[:1500] + "..."

    subject = f"[WAZUH CRITICAL] Regla {rule_id} - {agent_name}"

    body = f"""ALERTA CRÍTICA - WAZUH

Se ha generado una alerta crítica en el entorno monitoreado.

Resumen de la alerta
--------------------
Nivel: {level}
Regla: {rule_id}
Descripción: {description}
Fecha: {timestamp}

Información del agente
----------------------
Nombre: {agent_name}
ID: {agent_id}
IP: {agent_ip}
Origen del evento: {location}

Detalle del evento
------------------
{full_log}

Acción sugerida
---------------
Revisar el evento en la consola de Wazuh, validar el origen de la actividad y confirmar si corresponde a una prueba controlada o a un evento real.
"""

    msg = EmailMessage()
    msg["From"] = EMAIL_FROM
    msg["To"] = EMAIL_TO
    msg["Subject"] = subject
    msg.set_content(body)

    subprocess.run(
        ["/usr/sbin/sendmail", "-t"],
        input=msg.as_bytes(),
        check=True
    )

if __name__ == "__main__":
    try:
        main()
    except Exception as error:
        print(f"Error en custom-alert-email: {error}", file=sys.stderr)
        sys.exit(1)
```

Aplicar permisos:

```bash
sudo chown root:wazuh /var/ossec/integrations/custom-alert-email
sudo chmod 750 /var/ossec/integrations/custom-alert-email
```

Validar y reiniciar:

```bash
sudo /var/ossec/bin/wazuh-analysisd -t
sudo systemctl restart wazuh-manager
```

## Prueba desde el agente Windows

En el agente Windows, crear el directorio de prueba si no existe:

```powershell
New-Item -ItemType Directory -Path "C:\wazuh-test" -Force
```

Luego generar el evento escribiendo en el archivo monitoreado:

```powershell
$path = "C:\wazuh-test\critical.log"
$msg = "WAZUH_CRITICAL_EMAIL_TEST - Prueba controlada $(Get-Date -Format o)"

$fs = $null
$sw = $null

try {
    $fs = [System.IO.File]::Open(
        $path,
        [System.IO.FileMode]::Append,
        [System.IO.FileAccess]::Write,
        [System.IO.FileShare]::ReadWrite
    )

    $sw = New-Object System.IO.StreamWriter($fs)
    $sw.WriteLine($msg)
}
finally {
    if ($sw) {
        $sw.Close()
    }

    if ($fs) {
        $fs.Close()
    }
}
```

Este método permite escribir en el archivo aunque Wazuh lo esté leyendo o monitoreando, ya que usa:

```powershell
[System.IO.FileShare]::ReadWrite
```

## Verificación en Wazuh

Revisar que la alerta aparezca en Wazuh Dashboard o validar desde el servidor:

```bash
sudo grep -n "WAZUH_CRITICAL_EMAIL_TEST" /var/ossec/logs/alerts/alerts.json | tail
```

Revisar ejecución de la integración:

```bash
sudo tail -f /var/ossec/logs/integrations.log
```

Revisar envío de correo mediante Postfix:

```bash
sudo tail -f /var/log/mail.log
```

## Resultado esperado

El correo debería llegar con un formato similar:

```text
ALERTA CRÍTICA - WAZUH

Se ha generado una alerta crítica en el entorno monitoreado.

Resumen de la alerta
--------------------
Nivel: 15
Regla: 100100
Descripción: Prueba controlada de alerta crítica para validar notificación por correo
Fecha: 2026-08-06T20:35:29.307+0000

Información del agente
----------------------
Nombre: WS01
ID: 001
IP: 192.168.1.50
Origen del evento: C:\wazuh-test\critical.log

Detalle del evento
------------------
WAZUH_CRITICAL_EMAIL_TEST - Prueba controlada 2026-08-06T16:35:10.2947579-04:00

Acción sugerida
---------------
Revisar el evento en la consola de Wazuh, validar el origen de la actividad y confirmar si corresponde a una prueba controlada o a un evento real.
```

## Notas

- Para pruebas por nivel, usar `<level>14</level>` o `<level>15</level>`.
- Para pruebas por regla específica, usar `<rule_id>100100</rule_id>`.
- El archivo de integración debe llamarse igual que el valor de `<name>`.
- Aunque el script sea Python, no es necesario usar extensión `.py`.
- La primera línea `#!/usr/bin/env python3` indica el intérprete que ejecutará el script.
- Si el correo nativo de Wazuh funciona, pero la integración personalizada no, revisar principalmente nombre del archivo, permisos, errores en `integrations.log` y salida de Postfix en `/var/log/mail.log`.
