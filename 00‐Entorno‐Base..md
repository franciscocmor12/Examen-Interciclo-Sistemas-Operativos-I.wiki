
# 00 - Entorno Base

## Examen Práctico de Interciclo
### Infraestructura de Servicios de Red en Linux

**Asignatura:** Sistemas Operativos I  
**Modalidad:** Individual  
**Estudiante:** Francisco Xavier Morillo Torres  
**Sistema operativo servidor:** CentOS Stream 10  
**Sistema operativo cliente:** Windows 11  
**Virtualizador:** Oracle VirtualBox  

---

## 01 Arquitectura y Requisitos

### 1.1 Descripción del entorno

La práctica consiste en implementar una infraestructura de servicios de red utilizando una máquina virtual con CentOS Stream 10 y un equipo anfitrión con Windows 11.

Se utiliza Oracle VirtualBox para la virtualización del servidor y un adaptador de red en modo puente para permitir la comunicación entre ambos sistemas.

Los servicios contemplados en el examen son:

- DNS mediante BIND.
- Servidor web mediante Apache HTTPD.
- Acceso remoto seguro mediante SSH.

### 1.2 Identificación del servidor

| Parámetro | Configuración |
|---|---|
| Sistema operativo | CentOS Stream 10 |
| Hostname | srv-morillo.morillo.lab |
| Usuario | francisco |
| Dirección IPv4 | 192.168.100.137 |
| Máscara de red | 255.255.255.0 |
| Interfaz de red | enp0s3 |
| Virtualización | Oracle VirtualBox |
| Tipo de conexión | Adaptador puente |

### 1.3 Identificación del cliente

| Parámetro | Configuración |
|---|---|
| Sistema operativo | Windows 11 |
| Dirección IPv4 | 192.168.100.96 |
| Puerta de enlace | 192.168.100.1 |
| Adaptador | Realtek Gaming GbE Family Controller |
| Tipo de conexión | Ethernet |

### 1.4 Arquitectura de red

La computadora anfitriona y el servidor virtual se encuentran en la red `192.168.100.0/24`.

```text
          ROUTER
      192.168.100.1
             |
             |
       WINDOWS 11
     192.168.100.96
             |
      ORACLE VIRTUALBOX
       Adaptador puente
             |
       CENTOS STREAM 10
      192.168.100.137
             |
       Servicios de red
       DNS / HTTP / SSH
```

### 1.5 Requisitos técnicos

- Máquina virtual con CentOS Stream 10.
- Hostname personalizado.
- Dirección IPv4 identificada.
- Conectividad hacia Internet.
- Herramientas de administración de red.
- Firewall activo.
- SELinux habilitado.
- Respaldos previos de archivos modificados.

---

## 02 Despliegue y Configuración

### 2.1 Identificación del usuario

Para identificar al usuario que administra el servidor:

```bash
whoami
```

Para verificar el nombre del equipo:

```bash
hostname
```

Para consultar la información completa del hostname:

```bash
hostnamectl
```

El hostname utilizado durante la práctica fue:

```text
srv-morillo.morillo.lab
```

### 2.2 Configuración del hostname

El comando para establecer el hostname es:

```bash
sudo hostnamectl set-hostname srv-morillo.morillo.lab
```

Para comprobarlo:

```bash
hostnamectl
```

### 2.3 Identificación de la dirección IP

Se utilizó el siguiente comando:

```bash
ip -4 addr
```

La interfaz identificada fue:

```text
enp0s3
```

Dirección IPv4 observada:

```text
192.168.100.137/24
```

### 2.4 Configuración de VirtualBox

Se utilizó la siguiente configuración:

| Parámetro | Valor |
|---|---|
| Adaptador | Adaptador 1 |
| Conexión | Adaptador puente |
| Interfaz física | Realtek Gaming GbE Family Controller |
| Cable virtual | Conectado |

Esta configuración permite que CentOS participe en la misma red local que Windows.

### 2.5 Comprobación de Internet

El examen solicita comprobar la salida a Internet mediante el envío de 10 paquetes hacia un destino externo.

Comando de verificación:

```bash
ping -c 10 8.8.8.8
```

**Evidencia pendiente:** Adjuntar la captura del resultado de los 10 paquetes. Las capturas disponibles confirman conectividad local, pero no esta prueba específica hacia Internet.

### 2.6 Gestión de respaldos

Antes de modificar archivos de configuración, el examen exige realizar copias de seguridad.

Directorio propuesto para respaldos:

```bash
sudo mkdir -p /root/backups_interciclo
```

Ejemplo de respaldo del archivo de configuración SSH:

```bash
sudo cp -p /etc/ssh/sshd_config \
/root/backups_interciclo/sshd_config.bak
```

Para verificar los respaldos:

```bash
sudo ls -lh /root/backups_interciclo/
```

**Nota:** Los comandos anteriores documentan el procedimiento. Se debe comprobar que los respaldos se realizaron antes de las modificaciones y adjuntar la evidencia correspondiente.

---

## 03 Aseguramiento Seguridad SELinux/Firewall

### 3.1 Comprobación de SELinux

Se ejecutó:

```bash
getenforce
```

Resultado obtenido:

```text
Enforcing
```

Esto confirma que SELinux estaba funcionando en modo de aplicación de políticas de seguridad.

### 3.2 Comprobación del firewall

Para verificar los servicios permitidos:

```bash
sudo firewall-cmd --list-services
```

Durante la práctica se obtuvo:

```text
cockpit dhcpv6-client dns http ssh
```

### 3.3 Comprobación de reglas

Para mostrar la configuración de la zona activa:

```bash
sudo firewall-cmd --list-all
```

Este comando permite verificar los servicios y puertos autorizados.

### 3.4 Consideraciones de seguridad

Durante la práctica se mantuvo SELinux en modo `Enforcing`.

Los servicios de red deben contar únicamente con los permisos y puertos necesarios para su funcionamiento.

Las configuraciones específicas de DNS, HTTPD y SSH se documentan en sus respectivas páginas de la Wiki.

---

## 04 Pruebas de Aceptación y Troubleshooting

### 4.1 Verificación de conectividad desde Windows

Desde Windows PowerShell se ejecutó:

```powershell
ping 192.168.100.137
```

Resultado observado:

```text
Paquetes: enviados = 4
Recibidos = 4
Perdidos = 0
```

La prueba confirmó que Windows podía comunicarse con el servidor CentOS.

### 4.2 Verificación de conectividad desde CentOS

Se ejecutó:

```bash
ping -c 4 192.168.100.96
```

En una prueba inicial se obtuvo:

```text
4 packets transmitted
0 received
100% packet loss
```

Este resultado indicó que Windows no respondió a las solicitudes ICMP enviadas desde CentOS durante esa prueba.

### 4.3 Incidente: Ethernet sin conectividad

**Problema:**

Windows detectaba el adaptador Ethernet, pero inicialmente no obtenía conectividad IP correctamente.

**Diagnóstico:**

Se utilizaron los comandos:

```powershell
Get-NetAdapter
Get-NetIPInterface -AddressFamily IPv4
Get-NetAdapterBinding -Name "Ethernet"
```

**Solución aplicada:**

Se revisó la configuración IPv4 y se reinició el adaptador:

```powershell
Restart-NetAdapter -Name "Ethernet"
```

**Resultado:**

El adaptador Ethernet obtuvo la dirección `192.168.100.96` y la puerta de enlace `192.168.100.1`.

### 4.4 Incidente: Comunicación con la máquina virtual

**Problema:**

Inicialmente, Windows mostraba el mensaje:

```text
Host de destino inaccesible
```

**Diagnóstico:**

Se revisó la configuración del adaptador puente de VirtualBox y la dirección IP de CentOS.

**Solución aplicada:**

Se restableció el enlace de red de la máquina virtual.

**Resultado:**

La comunicación desde Windows hacia CentOS se realizó correctamente.

### 4.5 Verificación de puertos de servicio

Desde Windows se ejecutaron:

```powershell
Test-NetConnection 192.168.100.137 -Port 80
```

```powershell
Test-NetConnection 192.168.100.137 -Port 22
```

Ambas pruebas mostraron:

```text
TcpTestSucceeded : True
```

Esto confirmó la accesibilidad de los puertos HTTP y SSH desde Windows.


### 4.6 Evidencias

Las siguientes capturas documentan la configuración de red, los errores encontrados y las pruebas de conectividad realizadas durante la práctica.

#### Configuración de Ethernet

![Configuración Ethernet](https://raw.githubusercontent.com/franciscocmor12/Examen-Interciclo-Sistemas-Operativos-I/main/evidencias/01-ethernet-ip.png)

#### Error inicial de conectividad

![Error de conectividad](https://raw.githubusercontent.com/franciscocmor12/Examen-Interciclo-Sistemas-Operativos-I/main/evidencias/02-ping-fallido.png)

#### Dirección IP de CentOS

![Dirección IP CentOS](https://raw.githubusercontent.com/franciscocmor12/Examen-Interciclo-Sistemas-Operativos-I/main/evidencias/03-ip-centos.png)

#### Configuración del adaptador puente

![Adaptador puente](https://raw.githubusercontent.com/franciscocmor12/Examen-Interciclo-Sistemas-Operativos-I/main/evidencias/04-puente-wifi.png)

#### Conectividad restablecida

![Enlace restablecido](https://raw.githubusercontent.com/franciscocmor12/Examen-Interciclo-Sistemas-Operativos-I/main/evidencias/05-enlace-restablecido.png)

#### Comunicación Windows hacia CentOS

![Ping Windows CentOS](https://raw.githubusercontent.com/franciscocmor12/Examen-Interciclo-Sistemas-Operativos-I/main/evidencias/08-ping-windows-centos.png)

---

## Conclusión

La configuración del entorno base permitió establecer una infraestructura virtualizada con CentOS Stream 10 y Windows 11.

Se identificaron las direcciones IP del servidor y del equipo cliente, se configuró el adaptador puente de VirtualBox y se restableció la conectividad entre ambos equipos.

También se verificó que SELinux se encontraba en modo `Enforcing` y que el firewall tenía habilitados los servicios de red utilizados durante la práctica.

Las pruebas realizadas permitieron comprobar la comunicación desde Windows hacia CentOS y la accesibilidad de los puertos TCP 80 y 22.

---

## Referencias

1. [Red Hat Enterprise Linux - Documentación oficial](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/)
2. [Oracle VirtualBox - Manual oficial](https://www.virtualbox.org/manual/)
3. [Microsoft Learn - PowerShell](https://learn.microsoft.com/en-us/powershell/)
