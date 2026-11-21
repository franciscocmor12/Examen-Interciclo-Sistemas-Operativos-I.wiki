# 01 — DNS con BIND (named)

> **Guía de laboratorio / Wiki de GitHub.** Comandos para CentOS Stream 9/10. Ejecutar por orden y sustituir los valores de ejemplo si cambian. Las capturas son evidencia histórica del proceso; no certifican que la instalación nueva esté terminada. No publicar contraseñas ni claves privadas.

**Datos observados en las capturas anteriores:** usuario `francisco`, hostname `srv-morillo` (dominio local observado `srv-morillo.morillo.lab`), IP `192.168.100.137`, interfaz `enp0s3`. Esta IP se observó como dinámica; verificarla de nuevo antes de ejecutar.

## 01 Arquitectura y Requisitos

Zona de ejemplo `morillo.lab`; servidor `ns1.morillo.lab`, alias `web.morillo.lab` y `ssh.morillo.lab`, todos apuntando a `192.168.100.137` **solo si esa sigue siendo la IP real**. Paquetes: `bind`, `bind-utils`; servicio `named`; puerto 53 TCP/UDP. Archivos: `/etc/named.conf`, `/var/named/morillo.lab.zone`.

## 02 Despliegue y Configuración

```bash
sudo dnf install -y bind bind-utils
sudo mkdir -p /root/backups_interciclo
sudo cp -a /etc/named.conf /root/backups_interciclo/named.conf.$(date +%Y%m%d-%H%M%S).bak
sudo nano /etc/named.conf
```

En `options`, ajustar `listen-on port 53` para incluir `127.0.0.1; 192.168.100.137;` (o la IP actual), y `allow-query` para la subred autorizada, por ejemplo `localhost; 192.168.100.0/24;`. **No duplicar las directivas existentes.** Agregar al final, fuera de `options`:

```conf
zone "morillo.lab" IN {
    type master;
    file "morillo.lab.zone";
    allow-update { none; };
};
```

```bash
sudo nano /var/named/morillo.lab.zone
```

```dns
$TTL 86400
@ IN SOA ns1.morillo.lab. admin.morillo.lab. (
  2026112101 3600 900 604800 86400 )
@   IN NS ns1.morillo.lab.
ns1 IN A 192.168.100.137
web IN A 192.168.100.137
ssh IN A 192.168.100.137
@   IN A 192.168.100.137
```

```bash
sudo chown root:named /var/named/morillo.lab.zone
sudo chmod 640 /var/named/morillo.lab.zone
sudo restorecon -v /var/named/morillo.lab.zone
sudo named-checkconf
sudo named-checkzone morillo.lab /var/named/morillo.lab.zone
sudo systemctl enable --now named
sudo systemctl status named
```

## 03 Aseguramiento: SELinux y Firewall

```bash
sudo firewall-cmd --permanent --add-service=dns
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
getenforce
ls -Z /var/named/morillo.lab.zone
```

No desactivar SELinux. Si la zona se mueve a otra ruta, revisar y restaurar contexto adecuado.

## 04 Pruebas de Aceptación y Troubleshooting

Desde CentOS:

```bash
dig @127.0.0.1 web.morillo.lab +short
dig @192.168.100.137 ssh.morillo.lab +short
```

Desde PowerShell de Windows:

```powershell
nslookup web.morillo.lab 192.168.100.137
nslookup ssh.morillo.lab 192.168.100.137
```

Para que el navegador y SSH resuelvan sin especificar servidor DNS, configurar **en Windows** la IP del servidor CentOS como DNS de la interfaz de laboratorio (o usar resolución configurada por el administrador). Comprobar con `nslookup web.morillo.lab`.

**Incidente posible:** `SERVFAIL` o `connection timed out`. **Diagnóstico:** `sudo journalctl -u named -n 40 --no-pager`, `named-checkconf`, `named-checkzone`, `firewall-cmd --list-all` y configuración DNS del cliente. Registrar el error real y la solución con captura.


## Capturas reales de la práctica

> Estas capturas proceden de la práctica anterior. Algunas muestran errores o configuraciones temporales y no sustituyen las evidencias finales de la instalación limpia.

### Declaración de la zona morillo.lab

<img width="238" height="120" alt="evidencia-01-01" src="https://github.com/user-attachments/assets/1689ad21-81d4-45f2-b879-029faaf19222" />

### Archivo de zona DNS editado en nano

<img width="1486" height="763" alt="evidencia-01-02" src="https://github.com/user-attachments/assets/667db083-98ad-43c8-93f7-b12d616ca531" />

### Resolución de web.morillo.lab con nslookup

<img width="847" height="242" alt="evidencia-01-03" src="https://github.com/user-attachments/assets/5f33da48-cdfe-4bd0-9a13-c46c435dd414" />

