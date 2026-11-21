# 03 — SSH en puerto personalizado y SCP

> **Guía de laboratorio / Wiki de GitHub.** Comandos para CentOS Stream 9/10. Ejecutar por orden y sustituir los valores de ejemplo si cambian. Las capturas son evidencia histórica del proceso; no certifican que la instalación nueva esté terminada. No publicar contraseñas ni claves privadas.

**Datos observados en las capturas anteriores:** usuario `francisco`, hostname `srv-morillo` (dominio local observado `srv-morillo.morillo.lab`), IP `192.168.100.137`, interfaz `enp0s3`. Esta IP se observó como dinámica; verificarla de nuevo antes de ejecutar.

## 01 Arquitectura y Requisitos

Paquete `openssh-server`, servicio **`sshd`** (no `ssh` ni `openssh` en CentOS), archivo `/etc/ssh/sshd_config`, puerto personalizado de ejemplo `2222/TCP`. Cliente Windows PowerShell, dominio `ssh.morillo.lab`.

## 02 Despliegue y Configuración

```bash
sudo dnf install -y openssh-server policycoreutils-python-utils
sudo mkdir -p /root/backups_interciclo
sudo cp -a /etc/ssh/sshd_config /root/backups_interciclo/sshd_config.$(date +%Y%m%d-%H%M%S).bak
sudo systemctl enable --now sshd
sudo nano /etc/ssh/sshd_config
```

Agregar o modificar **una sola directiva efectiva**:

```conf
Port 2222
```

**Mantener abierta la sesión SSH actual** y comprobar configuración antes de reiniciar:

```bash
sudo sshd -t
sudo semanage port -a -t ssh_port_t -p tcp 2222
# Si ya existe, comprobar con: sudo semanage port -l | grep ssh_port_t
sudo firewall-cmd --permanent --add-port=2222/tcp
sudo firewall-cmd --reload
sudo systemctl restart sshd
sudo systemctl status sshd
sudo ss -lntp | grep 2222
```

En Windows:

```powershell
ssh -p 2222 francisco@ssh.morillo.lab
```

**Solo después de confirmar el nuevo acceso** y si no se necesita el puerto anterior, retirar el servicio SSH estándar del firewall según las normas del laboratorio:

```bash
sudo firewall-cmd --permanent --remove-service=ssh
sudo firewall-cmd --reload
```

## 03 Aseguramiento: SELinux y Firewall

```bash
getenforce
sudo semanage port -l | grep ssh_port_t
sudo firewall-cmd --list-all
sudo sshd -T | grep '^port '
```

No desactivar SELinux ni cerrar el puerto 22 antes de comprobar el 2222. Para un puerto ya registrado con otro tipo SELinux, no sobrescribir sin investigar.

## 04 Pruebas de Aceptación y Troubleshooting

En Windows, con DNS del cliente configurado:

```powershell
nslookup ssh.morillo.lab
ssh -p 2222 francisco@ssh.morillo.lab
```

**SCP (actividad complementaria, NO obligatoria en modalidad individual):**

```powershell
scp -P 2222 "$env:USERPROFILE\Downloads\logo.jpg" francisco@ssh.morillo.lab:/home/francisco/
scp -P 2222 francisco@ssh.morillo.lab:/home/francisco/logo.jpg "$env:USERPROFILE\Downloads\logo-descargado.jpg"
```

**Incidente real:** `Unit ssh.service could not be found` y `Unit openssh.service could not be found`. **Solución:** en CentOS el servicio es `sshd`: `sudo systemctl status sshd`. Otro incidente: `scp` buscó `logo.jpg` en Escritorio, pero estaba en Descargas. **Solución:** localizarlo con `Get-ChildItem "$env:USERPROFILE" -Filter 'logo.jpg' -Recurse -File` y usar la ruta correcta.


## Capturas reales de la práctica

> Estas capturas proceden de la práctica anterior. Algunas muestran errores o configuraciones temporales y no sustituyen las evidencias finales de la instalación limpia.

### Reglas de firewalld observadas

<img width="578" height="301" alt="evidencia-03-01" src="https://github.com/user-attachments/assets/bc89d4fb-8555-4ce4-ba55-98e477ef38bb" />

### Incidente de transferencia SCP: archivo no encontrado

<img width="1346" height="146" alt="evidencia-03-02" src="https://github.com/user-attachments/assets/4ef82554-6bcc-45d1-add1-e925e5983604" />


