00 — Entorno base
> **Laboratorio:** CentOS Stream, usuario `francisco`, hostname `srv-morillo`, IP de referencia `192.168.100.137`. Verificar IP, interfaz y dominio antes de ejecutar. Los comandos son una guía de nueva implementación; no se afirma que ya hayan sido ejecutados. Guardar capturas reales de las pruebas.
01 Arquitectura y Requisitos
CentOS Stream en máquina virtual con red en modo puente o configuración que permita acceso desde Windows. Confirmar que la IP es accesible desde el cliente. Paquetes de diagnóstico: `bind-utils`, `curl`, `policycoreutils-python-utils`.
02 Despliegue y Configuración
```bash
hostnamectl
ip -4 addr
ip route
ping -c 10 1.1.1.1
sudo hostnamectl set-hostname srv-morillo
sudo dnf install -y bind-utils curl policycoreutils-python-utils
sudo mkdir -p /root/backups_interciclo
sudo chmod 700 /root/backups_interciclo
hostnamectl
ip -4 addr
```Antes de cada cambio de archivo existente, guardar copia con fecha, por ejemplo:
```bash
sudo cp -a /etc/hosts /root/backups_interciclo/hosts.$(date +%Y%m%d-%H%M%S)
```La IP de las capturas anteriores era dinámica; actualizar las referencias si cambia.

## 03 Aseguramiento Seguridad SELinux/Firewall

```bash
getenforce
sudo systemctl enable --now firewalld
sudo firewall-cmd --state
sudo firewall-cmd --list-all
```Mantener SELinux activo. No abrir puertos innecesarios.

## 04 Pruebas de Aceptación y Troubleshooting

```bash
whoami
hostname
hostname -f
ip -4 addr
ping -c 10 1.1.1.1
```**Evidencias:** captura del prompt `francisco@srv-morillo`, IP y diez paquetes enviados. **Incidente posible:** sin conectividad desde Windows; revisar adaptador puente, ruta, firewall y red de la VM
