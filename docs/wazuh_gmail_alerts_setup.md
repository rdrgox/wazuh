# Configuracion de correos Gmail para alertas criticas en Wazuh

Este documento resume la configuracion realizada para enviar correos desde Wazuh usando Gmail como SMTP, mediante Postfix como relay local.

## Objetivo

Configurar Wazuh para enviar notificaciones por correo solo cuando se generen alertas criticas, utilizando una cuenta Gmail para el envio.

Flujo esperado:

```text
Agente Windows -> Wazuh Manager -> Postfix local -> Gmail SMTP -> Correo destino
```

## 1. Instalar paquetes requeridos

En el servidor Ubuntu donde se encuentra Wazuh:

```bash
sudo apt update
sudo apt install postfix mailutils libsasl2-modules
```

Durante la instalacion de Postfix, si aparece el asistente de configuracion, se puede seleccionar `Internet Site` o `No configuration`.

## 2. Configurar Postfix para Gmail

Editar el archivo principal de Postfix:

```bash
sudo nano /etc/postfix/main.cf
```

Agregar o validar las siguientes lineas:

```conf
relayhost = [smtp.gmail.com]:587
smtp_sasl_auth_enable = yes
smtp_sasl_password_maps = hash:/etc/postfix/sasl_passwd
smtp_sasl_security_options = noanonymous
smtp_tls_security_level = encrypt
smtp_tls_CAfile = /etc/ssl/certs/ca-certificates.crt
smtp_use_tls = yes
```

Nota: Gmail requiere autenticacion SMTP. Wazuh no autentica directamente contra Gmail, por eso se utiliza Postfix como relay local.

## 3. Configurar credenciales de Gmail

Primero se debe crear una contrasena de aplicacion en la cuenta de Gmail. Para esto, la cuenta debe tener habilitada la verificacion en dos pasos.

Luego, crear o editar el archivo:

```bash
sudo nano /etc/postfix/sasl_passwd
```

El contenido debe quedar de la siguiente forma:

```conf
[smtp.gmail.com]:587 correo@gmail.com:CONTRASENA_DE_APLICACION
```

Ejemplo:

```conf
[smtp.gmail.com]:587 wazuhsocn1@gmail.com:abcdefghijklmnop
```

Importante: no se debe escribir `echo` dentro del archivo. El archivo debe contener solamente la linea de credenciales.

Incorrecto:

```conf
echo [smtp.gmail.com]:587 wazuhsocn1@gmail.com:abcdefghijklmnop
```

Correcto:

```conf
[smtp.gmail.com]:587 wazuhsocn1@gmail.com:abcdefghijklmnop
```

Aplicar permisos y generar la base hash de Postfix:

```bash
sudo chmod 600 /etc/postfix/sasl_passwd
sudo postmap /etc/postfix/sasl_passwd
sudo systemctl restart postfix
```

Validar que Postfix puede leer la credencial:

```bash
sudo postmap -q "[smtp.gmail.com]:587" hash:/etc/postfix/sasl_passwd
```

Resultado esperado:

```text
wazuhsocn1@gmail.com:xxxxxxxxxxxxxxxx
```

No se recomienda compartir esta salida completa, ya que contiene la contrasena de aplicacion.

## 4. Probar envio de correo desde Postfix

Antes de probar con Wazuh, validar que Postfix puede enviar correos:

```bash
echo "Correo de prueba desde Postfix" | mail -s "Prueba Gmail Postfix" wazuhsocn1@gmail.com
```

Revisar los logs:

```bash
sudo tail -n 40 /var/log/mail.log
```

Resultado esperado:

```text
status=sent
```

Si aparece el siguiente error:

```text
530-5.7.0 Authentication Required
```

Significa que Postfix no esta autenticando contra Gmail. Revisar especialmente:

- Que `/etc/postfix/sasl_passwd` no tenga texto extra como `echo`.
- Que exista `/etc/postfix/sasl_passwd.db`.
- Que se haya ejecutado `sudo postmap /etc/postfix/sasl_passwd`.
- Que la clave `[smtp.gmail.com]:587` coincida exactamente con el valor de `relayhost`.
- Que se haya reiniciado Postfix.

## 5. Configurar Wazuh para enviar correos

Editar la configuracion principal de Wazuh:

```bash
sudo nano /var/ossec/etc/ossec.conf
```

Agregar o validar la configuracion global:

```xml
<global>
  <email_notification>yes</email_notification>
  <email_to>wazuhsocn1@gmail.com</email_to>
  <smtp_server>localhost</smtp_server>
  <email_from>wazuhsocn1@gmail.com</email_from>
</global>
```

Configurar el nivel minimo para envio de correos:

```xml
<alerts>
  <log_alert_level>3</log_alert_level>
  <email_alert_level>15</email_alert_level>
</alerts>
```

Con esta configuracion, Wazuh enviara correos solo para alertas de nivel 15 o superior.

Reiniciar el manager:

```bash
sudo systemctl restart wazuh-manager
```

## 6. Crear regla temporal para alerta critica

Editar las reglas locales:

```bash
sudo nano /var/ossec/etc/rules/local_rules.xml
```

Agregar la siguiente regla:

```xml
<group name="local,test,">
  <rule id="100100" level="15">
    <match>WAZUH_CRITICAL_EMAIL_TEST</match>
    <description>Prueba controlada de alerta critica para validar notificacion por correo</description>
    <group>critical_email_test,</group>
  </rule>
</group>
```

Reiniciar Wazuh:

```bash
sudo systemctl restart wazuh-manager
```

## 7. Generar alerta desde el agente Windows

En el agente Windows, abrir PowerShell como administrador.

Crear la fuente de eventos si no existe:

```powershell
New-EventLog -LogName Application -Source "WazuhTest"
```

Generar evento de prueba:

```powershell
Write-EventLog `
  -LogName Application `
  -Source "WazuhTest" `
  -EventId 9001 `
  -EntryType Error `
  -Message "WAZUH_CRITICAL_EMAIL_TEST - Prueba controlada $(Get-Date -Format o)"
```

## 8. Validar evento en Wazuh

En el dashboard de Wazuh, buscar:

```text
rule.id:100100
```

Campos esperados:

```text
rule.id: 100100
rule.level: 15
```

Si el evento aparece con `rule.level: 15`, Wazuh deberia enviar el correo porque cumple con:

```xml
<email_alert_level>15</email_alert_level>
```

## 9. Logs utiles para diagnostico

Revisar envio de correos por Postfix:

```bash
sudo tail -n 80 /var/log/mail.log
```

Revisar eventos y errores de Wazuh:

```bash
sudo tail -n 80 /var/ossec/logs/ossec.log
```

## 10. Limpieza recomendada

Cuando termine la prueba, se recomienda eliminar o comentar la regla temporal `100100` si solo fue creada para validar el envio de correos.

Tambien se recomienda proteger el archivo de credenciales:

```bash
sudo chmod 600 /etc/postfix/sasl_passwd
sudo chmod 600 /etc/postfix/sasl_passwd.db
```

## Resumen rapido de pruebas

| Prueba | Comando o validacion | Resultado esperado |
| --- | --- | --- |
| Validar credencial Postfix | `sudo postmap -q "[smtp.gmail.com]:587" hash:/etc/postfix/sasl_passwd` | Devuelve usuario y contrasena de aplicacion |
| Probar Postfix | `echo "Correo de prueba desde Postfix" \| mail -s "Prueba Gmail Postfix" correo@gmail.com` | Correo recibido y `status=sent` |
| Probar alerta Wazuh | Buscar `rule.id:100100` | Evento con `rule.level: 15` |
| Validar correo Wazuh | Generar evento desde Windows | Correo recibido por Gmail |

