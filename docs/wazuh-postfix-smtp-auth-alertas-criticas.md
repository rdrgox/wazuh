# Configuración de alertas críticas Wazuh con Postfix y SMTP autenticado

## Objetivo

Configurar el envío de correos personalizados para alertas críticas de Wazuh mediante un relay local con Postfix y un servidor SMTP autenticado por puerto 587.

Flujo esperado:

```text
Wazuh -> Integración personalizada Python -> sendmail/Postfix -> SMTP autenticado -> Destinatarios
```

## Entorno utilizado

Sistema operativo:

```bash
cat /etc/os-release
```

Referencia del entorno:

```text
NAME="Amazon Linux"
VERSION="2023"
ID_LIKE="fedora"
VERSION_ID="2023"
```

## Datos requeridos

Antes de comenzar, se deben tener los siguientes datos:

```text
Servidor SMTP: smtp.example.cl
Puerto: 587
Usuario SMTP: usuario_smtp
Contraseña SMTP: ********
Remitente autorizado: no-reply@example.cl
Destinatarios: usuario1@example.cl, usuario2@example.cl
```

> Nota: no dejar credenciales reales en documentación, repositorios o archivos compartidos.

## 1. Instalar Postfix y dependencias

En Amazon Linux 2023:

```bash
sudo dnf update -y
sudo dnf install -y postfix mailx cyrus-sasl cyrus-sasl-plain cyrus-sasl-lib
```

Habilitar e iniciar Postfix:

```bash
sudo systemctl enable postfix
sudo systemctl start postfix
sudo systemctl status postfix
```

## 2. Configurar Postfix como relay SMTP autenticado

Editar el archivo principal de Postfix:

```bash
sudo nano /etc/postfix/main.cf
```

Agregar o ajustar las siguientes líneas:

```conf
inet_interfaces = loopback-only
relayhost = [smtp.example.cl]:587

smtp_sasl_auth_enable = yes
smtp_sasl_password_maps = hash:/etc/postfix/sasl_passwd
smtp_sasl_security_options = noanonymous

smtp_tls_security_level = encrypt
smtp_tls_CAfile = /etc/pki/tls/certs/ca-bundle.crt
smtp_use_tls = yes
```

La opción `inet_interfaces = loopback-only` evita que Postfix quede expuesto como relay abierto, permitiendo solo envíos locales desde el propio servidor.

Si existe más de una línea `smtp_tls_security_level`, validar con:

```bash
sudo grep -n "smtp_tls_security_level" /etc/postfix/main.cf
```

Para SMTP por puerto 587 con STARTTLS, dejar activa solo:

```conf
smtp_tls_security_level = encrypt
```

## 3. Configurar credenciales SMTP

Crear el archivo de credenciales:

```bash
sudo nano /etc/postfix/sasl_passwd
```

Contenido:

```text
[smtp.example.cl]:587 usuario_smtp:password_smtp
```

Generar el mapa de Postfix y proteger los archivos:

```bash
sudo postmap /etc/postfix/sasl_passwd
sudo chmod 600 /etc/postfix/sasl_passwd /etc/postfix/sasl_passwd.db
sudo chown root:root /etc/postfix/sasl_passwd /etc/postfix/sasl_passwd.db
sudo systemctl restart postfix
```

Validar configuración efectiva:

```bash
sudo postconf -n | egrep 'relayhost|smtp_sasl|smtp_tls|inet_interfaces'
```

## 4. Probar envío SMTP desde el servidor

Ejecutar una prueba usando el remitente autorizado:

```bash
echo "Prueba SMTP autenticado desde Amazon Linux 2023" | mail -r no-reply@example.cl -s "Prueba Postfix Wazuh" usuario1@example.cl
```

Revisar logs:

```bash
sudo journalctl -u postfix --since "10 minutes ago"
```

Una entrega correcta debería mostrar algo similar a:

```text
status=sent
dsn=2
removed
```

También validar la cola:

```bash
mailq
```

Si la cola está vacía y el log muestra `dsn=2`, Postfix entregó el mensaje al relay SMTP.

## 5. Configurar Wazuh para usar solo la integración personalizada

Editar la configuración de Wazuh:

```bash
sudo nano /var/ossec/etc/ossec.conf
```

Desactivar el correo nativo de Wazuh para evitar correos duplicados:

```xml
<global>
  <email_notification>no</email_notification>
</global>
```

Agregar la integración personalizada:

```xml
<integration>
  <name>custom-alert-email.py</name>
  <level>15</level>
  <alert_format>json</alert_format>
</integration>
```

Con `level` en `15`, solo se enviarán alertas críticas.

## 6. Crear integración personalizada Python

Crear el archivo:

```bash
sudo nano /var/ossec/integrations/custom-alert-email.py
```

Contenido:

```python
#!/usr/bin/env python3

import json
import subprocess
import sys
from email.message import EmailMessage

EMAIL_FROM = "no-reply@example.cl"

EMAIL_TO = [
    "usuario1@example.cl",
    "usuario2@example.cl",
]

def get_value(data, *keys, default="No disponible"):
    current = data
    for key in keys:
        if not isinstance(current, dict) or key not in current:
            return default
        current = current[key]
    return current

def main():
    if len(sys.argv) < 2:
        raise ValueError("No se recibio el archivo de alerta desde Wazuh")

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

    subject = f"[WAZUH CRITICAL] - {agent_name}"

    body = f"""ALERTA CRITICA - WAZUH

Se ha detectado un evento critico en el entorno monitoreado.

Resumen
--------------------
Severidad: Critica
Fecha: {timestamp}
Equipo afectado: {agent_name}
IP del equipo: {agent_ip}

Detalle de la alerta
--------------------
{description}

Referencia tecnica
------------------
Regla Wazuh: {rule_id}
Nivel Wazuh: {level}
ID agente: {agent_id}
Origen del evento: {location}

Detalle del evento
------------------
{full_log}

Accion sugerida
---------------
Revisar el evento en la consola de Wazuh y validar el origen de la actividad.
"""

    msg = EmailMessage()
    msg["From"] = EMAIL_FROM
    msg["To"] = ", ".join(EMAIL_TO)
    msg["Subject"] = subject
    msg.set_content(body)

    subprocess.run(
        ["/usr/sbin/sendmail", "-f", EMAIL_FROM, "-t", "-oi"],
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

Asignar permisos:

```bash
sudo chmod 750 /var/ossec/integrations/custom-alert-email.py
sudo chown root:wazuh /var/ossec/integrations/custom-alert-email.py
```

Validar sintaxis:

```bash
sudo python3 -m py_compile /var/ossec/integrations/custom-alert-email.py
```

Si el comando no muestra salida, la sintaxis es correcta.

## 7. Crear regla de prueba crítica

Editar reglas locales:

```bash
sudo nano /var/ossec/etc/rules/local_rules.xml
```

Agregar al final:

```xml
<group name="local,wazuh_test,">

  <rule id="100100" level="15">
    <match>WAZUH_CRITICAL_EMAIL_TEST</match>
    <description>Prueba controlada de alerta critica para validar notificacion por correo</description>
  </rule>

</group>
```

No agregar `<options>alert_by_email</options>` si se usará solo la integración personalizada, ya que podría generar correos duplicados si el envío nativo está activo.

## 8. Crear archivo monitoreado para pruebas

Crear archivo de prueba:

```bash
sudo touch /var/ossec/logs/wazuh-critical-test.log
sudo chmod 644 /var/ossec/logs/wazuh-critical-test.log
```

Agregar el monitoreo en `ossec.conf`:

```xml
<localfile>
  <log_format>syslog</log_format>
  <location>/var/ossec/logs/wazuh-critical-test.log</location>
</localfile>
```

Reiniciar Wazuh:

```bash
sudo systemctl restart wazuh-manager
```

## 9. Generar alerta crítica controlada

Ejecutar:

```bash
echo "$(date '+%Y-%m-%d %H:%M:%S') WAZUH_CRITICAL_EMAIL_TEST - Prueba controlada de alerta critica" | sudo tee -a /var/ossec/logs/wazuh-critical-test.log
```

Validar que la alerta se generó:

```bash
sudo grep "WAZUH_CRITICAL_EMAIL_TEST" /var/ossec/logs/alerts/alerts.log
```

Validar integración:

```bash
sudo grep -iE "custom-alert-email|integration|error|failed|Traceback" /var/ossec/logs/ossec.log | tail -n 50
```

Validar envío por Postfix:

```bash
sudo journalctl -u postfix --since "5 minutes ago"
```

## 10. Troubleshooting

### El correo no llega, pero `mailq` está vacío

Revisar logs:

```bash
sudo journalctl -u postfix --since "30 minutes ago"
```

Si aparece `dsn=2` o `status=sent`, Postfix entregó el correo al relay SMTP. Revisar spam, cuarentena, remitente autorizado o configuración del proveedor SMTP.

### Error de integración en Wazuh

Revisar:

```bash
sudo grep -iE "custom-alert-email|integration|error|failed|Traceback" /var/ossec/logs/ossec.log | tail -n 50
```

Ejemplos comunes:

```text
name 'severity' is not defined
```

Solución: definir la variable usada o dejar el valor fijo, por ejemplo `Severidad: Critica`.

### El remitente no coincide

Probar envío manual con `-r`:

```bash
echo "Prueba" | mail -r no-reply@example.cl -s "Prueba remitente" usuario1@example.cl
```

En la integración Python, usar:

```python
subprocess.run(
    ["/usr/sbin/sendmail", "-f", EMAIL_FROM, "-t", "-oi"],
    input=msg.as_bytes(),
    check=True
)
```

Esto fuerza el remitente usado por Postfix.

### Llegan correos duplicados

Validar que el correo nativo de Wazuh esté desactivado:

```xml
<global>
  <email_notification>no</email_notification>
</global>
```

También validar que la regla local no tenga:

```xml
<options>alert_by_email</options>
```

## 11. Consideraciones finales

- Mantener `email_notification` en `no` si se usará solo la integración personalizada.
- Mantener la integración con `level` en `15` para alertas críticas.
- Usar un remitente autorizado por el proveedor SMTP.
- No almacenar credenciales SMTP en repositorios.
- Validar cambios con `py_compile` antes de reiniciar Wazuh.
- Revisar logs de Wazuh y Postfix ante cualquier error.

