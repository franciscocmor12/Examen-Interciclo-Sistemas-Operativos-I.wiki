<html>
<body>
<!--StartFragment--><h1 data-pm-slice="1 1 []"><span>00 - Entorno Base: CentOS Stream 10</span></h1><h2><span>01 Arquitectura y Requisitos</span></h2><h3><span>Descripción del entorno</span></h3><p><span>Se implementó una infraestructura de servicios de red utilizando CentOS Stream 10 como sistema operativo servidor, instalado en una máquina virtual de Oracle VirtualBox.</span></p><p><span>La máquina hospedadora utiliza Windows 11 y permite realizar pruebas de conectividad y acceso a los servicios configurados en Linux.</span></p>
Parámetro | Configuración
-- | --
Sistema operativo servidor | CentOS Stream 10
Plataforma de virtualización | Oracle VirtualBox
Sistema operativo cliente | Windows 11
Usuario Linux | francisco
Hostname | srv-morillo.morillo.lab
Dirección IPv4 del servidor | 192.168.100.137/24
Dirección IPv4 del cliente | 192.168.100.96/24
Puerta de enlace | 192.168.100.1
Interfaz de red Linux | enp0s3
Adaptador de red | Adaptador puente
Servicios del proyecto | DNS (BIND), HTTPD (Apache) y SSH

<h3><span>Identificación del servidor</span></h3><p><span>Para comprobar el usuario, hostname y direccionamiento IP se utilizan:</span></p><pre><code class="language-bash"><span>whoami
hostname
hostnamectl
ip -4 addr
ip route</span></code></pre><h2><span>02 Despliegue y Configuración</span></h2><h3><span>Configuración de red</span></h3><p><span>En VirtualBox se seleccionó el modo </span><strong><span>Adaptador puente</span></strong><span> para permitir la comunicación entre la máquina virtual y el equipo Windows.</span></p><p><span>Para verificar la configuración:</span></p><pre><code class="language-bash"><span>ip -4 addr show enp0s3
nmcli device status
ip route</span></code></pre><h3><span>Prueba de conectividad hacia Internet</span></h3><p><span>El examen solicita una prueba de 10 paquetes hacia un destino externo.</span></p><pre><code class="language-bash"><span>ping -c 10 8.8.8.8</span></code></pre><p><span>Se debe incorporar la captura del resultado para demostrar el número de paquetes enviados, recibidos y perdidos.</span></p><h3><span>Gestión de respaldos</span></h3><p><span>Antes de modificar los archivos de configuración de DNS, HTTPD y SSH se deben generar copias de seguridad.</span></p><p><span>Directorio propuesto para los respaldos:</span></p><pre><code class="language-bash"><span>sudo mkdir -p /root/backups_interciclo</span></code></pre><p><span>Comprobación del directorio:</span></p><pre><code class="language-bash"><span>sudo ls -lah /root/backups_interciclo/</span></code></pre><p><span>Los comandos de respaldo y sus evidencias se documentarán en las páginas correspondientes a cada servicio.</span></p><h2><span>03 Aseguramiento Seguridad SELinux/Firewall</span></h2><h3><span>SELinux</span></h3><p><span>Se verificó el estado de SELinux mediante:</span></p><pre><code class="language-bash"><span>getenforce</span></code></pre><p><span>Resultado observado:</span></p><pre><code class="language-text"><span>Enforcing</span></code></pre><p><span>Esto indica que SELinux mantiene activa su política de seguridad.</span></p><h3><span>Firewall</span></h3><p><span>Para comprobar el estado del firewall y las reglas configuradas:</span></p><pre><code class="language-bash"><span>sudo systemctl is-active firewalld
sudo firewall-cmd --list-all
sudo firewall-cmd --list-services</span></code></pre><p><span>Durante las verificaciones se observaron los servicios:</span></p><pre><code class="language-text"><span>cockpit dhcpv6-client dns http ssh</span></code></pre><p><span>Las reglas específicas de seguridad se documentarán en las páginas de DNS, HTTPD y SSH.</span></p><h2><span>04 Pruebas de Aceptación y Troubleshooting</span></h2><h3><span>Prueba de conectividad entre Windows y CentOS</span></h3><p><span>Desde Windows se ejecutó:</span></p><pre><code class="language-powershell"><span>ping 192.168.100.137</span></code></pre><p><span>Se comprobó posteriormente una comunicación exitosa con cuatro respuestas y 0 % de pérdida.</span></p><h3><span>Incidente 1: Problemas de conectividad Ethernet</span></h3><p><strong><span>Problema:</span></strong><span> El adaptador Ethernet físico aparecía conectado, pero inicialmente no tenía una configuración IPv4 funcional para acceder a la red.</span></p><p><strong><span>Diagnóstico:</span></strong><span> Se utilizaron comandos de PowerShell para revisar el adaptador y sus protocolos:</span></p><pre><code class="language-powershell"><span>Get-NetAdapter
Get-NetIPInterface -AddressFamily IPv4
Get-NetAdapterBinding -Name "Ethernet"</span></code></pre><p><strong><span>Solución aplicada:</span></strong><span> Se revisó la configuración de red, se reinició el adaptador y se recuperó la interfaz IPv4.</span></p><p><strong><span>Resultado:</span></strong><span> El adaptador Ethernet obtuvo la dirección </span><code dir="ltr"><span>192.168.100.96</span></code><span> y la puerta de enlace </span><code dir="ltr"><span>192.168.100.1</span></code><span>.</span></p><h3><span>Incidente 2: Falta de comunicación con la máquina virtual</span></h3><p><strong><span>Problema:</span></strong><span> Windows inicialmente mostraba el mensaje </span><code dir="ltr"><span>Host de destino inaccesible</span></code><span> al intentar comunicarse con </span><code dir="ltr"><span>192.168.100.137</span></code><span>.</span></p><p><strong><span>Diagnóstico:</span></strong><span> Se revisó el adaptador puente de VirtualBox y el estado de la interfaz de red de CentOS.</span></p><p><strong><span>Solución aplicada:</span></strong><span> Se restableció el enlace de red de la máquina virtual y se comprobó nuevamente la conectividad.</span></p><p><strong><span>Resultado:</span></strong><span> Windows logró comunicarse con el servidor CentOS.</span></p><h3><span>Verificación de servicios</span></h3><p><span>Desde Windows se ejecutaron:</span></p><pre><code class="language-powershell"><span>Test-NetConnection 192.168.100.137 -Port 80
Test-NetConnection 192.168.100.137 -Port 22</span></code></pre><p><span>Ambas comprobaciones devolvieron:</span></p><pre><code class="language-text"><span>TcpTestSucceeded : True</span></code></pre><p><span>Esto confirmó la accesibilidad de los puertos 80 y 22 en el momento de las pruebas.</span></p><h3><span>Evidencias</span></h3><p><span>Las capturas de pantalla se encuentran en el directorio </span><code dir="ltr"><span>evidencias/</span></code><span> del repositorio.</span></p><p><span>Se incluyen comprobaciones del direccionamiento IP, fallos iniciales de conectividad, restablecimiento del enlace, pruebas de ping y accesibilidad de los servicios.</span></p><!--EndFragment-->
<h3>Referencias y evidencias</h3>

<p><strong>Configuración de Ethernet:</strong></p>
<img src="https://github.com/franciscocomor12/Examen-Interciclo-Sistemas-Operativos-I/blob/main/evidencias/01-ethernet-ip.png?raw=true" width="650">

<p><strong>Error inicial de conectividad:</strong></p>
<img src="https://github.com/franciscocomor12/Examen-Interciclo-Sistemas-Operativos-I/blob/main/evidencias/02-ping-fallido.png?raw=true" width="650">

<p><strong>Conectividad restablecida:</strong></p>
<img src="https://github.com/franciscocomor12/Examen-Interciclo-Sistemas-Operativos-I/blob/main/evidencias/05-enlace-restablecido.png?raw=true" width="650">
</body>
</html>