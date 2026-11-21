# 00 — Entorno base y respaldos

> **Guía de laboratorio / Wiki de GitHub.** Comandos para CentOS Stream 9/10. Ejecutar por orden y sustituir los valores de ejemplo si cambian. Las capturas son evidencia histórica del proceso; no certifican que la instalación nueva esté terminada. No publicar contraseñas ni claves privadas.

**Datos observados en las capturas anteriores:** usuario `francisco`, hostname `srv-morillo` (dominio local observado `srv-morillo.morillo.lab`), IP `192.168.100.137`, interfaz `enp0s3`. Esta IP se observó como dinámica; verificarla de nuevo antes de ejecutar.

## 01 Arquitectura y Requisitos

Servidor virtual CentOS Stream, cliente Windows, adaptador puente (si la red del laboratorio lo permite). Hostname `srv-morillo`; IP observada `192.168.100.137/24`. Antes de fijar IP, consultar gateway y DNS reales.

## 02 Despliegue y Configuración

```bash
hostnamectl
ip -4 addr show enp0s3
ip route
nmcli con show --active
sudo hostnamectl set-hostname srv-morillo
hostnamectl
ping -c 10 1.1.1.1
sudo mkdir -p /root/backups_interciclo
sudo chmod 700 /root/backups_interciclo
```

### IP fija (solo con valores confirmados)

```bash
nmcli -f NAME,DEVICE con show --active
ip route | grep default
# Sustituir CONEXION, IP, GATEWAY y DNS por los datos verificados de la red
sudo nmcli con mod 'CONEXION' ipv4.method manual ipv4.addresses 'IP/24' ipv4.gateway 'GATEWAY' ipv4.dns 'DNS'
sudo nmcli con up 'CONEXION'
ip -4 addr
```

**Atención:** cambiar la IP de forma remota puede cerrar SSH. Hacerlo desde la consola de VirtualBox y confirmar que la IP está libre y autorizada.

## 03 Aseguramiento: SELinux y Firewall

```bash
getenforce
sudo systemctl enable --now firewalld
sudo firewall-cmd --state
sudo firewall-cmd --list-all
```

Mantener SELinux activo. No abrir puertos que no se utilizan.

## 04 Pruebas de Aceptación y Troubleshooting

```bash
whoami
hostname -f
ip -4 a
ping -c 10 1.1.1.1
```

**Incidente frecuente:** la IP cambia al reiniciar por DHCP. **Solución:** confirmar los parámetros del laboratorio y configurar perfil de NetworkManager con dirección estática; verificar conectividad antes de continuar.

**Capturas pendientes:** hostname, IP, ping de 10 paquetes, carpeta de respaldos, `getenforce` y firewall.


## Capturas reales de la práctica

> Estas capturas proceden de la práctica anterior. Algunas muestran errores o configuraciones temporales y no sustituyen las evidencias finales de la instalación limpia.

### Instalación de CentOS y nombre del equipo

![Instalación de CentOS y nombre del equipo](imagenes/evidencia-00-01.png)

### Identificación de red y conectividad en terminal

![Identificación de red y conectividad en terminal](imagenes/evidencia-00-02.png)

### Directorio de respaldos creado

![Directorio de respaldos creado](imagenes/evidencia-00-03.png)

