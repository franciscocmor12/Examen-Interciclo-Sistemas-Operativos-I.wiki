# 02 — HTTPD / Apache y página CentOS

> **Guía de laboratorio / Wiki de GitHub.** Comandos para CentOS Stream 9/10. Ejecutar por orden y sustituir los valores de ejemplo si cambian. Las capturas son evidencia histórica del proceso; no certifican que la instalación nueva esté terminada. No publicar contraseñas ni claves privadas.

**Datos observados en las capturas anteriores:** usuario `francisco`, hostname `srv-morillo` (dominio local observado `srv-morillo.morillo.lab`), IP `192.168.100.137`, interfaz `enp0s3`. Esta IP se observó como dinámica; verificarla de nuevo antes de ejecutar.

## 01 Arquitectura y Requisitos

Servicio Apache `httpd`, puerto TCP 80. Acceso desde Windows mediante `http://web.morillo.lab/`. Página predeterminada CentOS habitualmente ubicada en `/usr/share/httpd/noindex/index.html`, y raíz web `/var/www/html/`. El archivo `/usr/share/httpd/noindex/index.html` puede ser un **enlace simbólico** a `/usr/share/testpage/index.html`; comprobarlo antes de editar.

## 02 Despliegue y Configuración

### A. Respaldo y reinicio limpio del contenido web

**No es necesario desinstalar Apache para cambiar la página.** Si se quiere reinstalar, respaldar primero:

```bash
sudo mkdir -p /root/backups_interciclo
sudo cp -a /var/www/html /root/backups_interciclo/html.$(date +%Y%m%d-%H%M%S)
sudo cp -a /etc/httpd /root/backups_interciclo/httpd.$(date +%Y%m%d-%H%M%S)
sudo systemctl stop httpd
sudo dnf remove -y httpd httpd-core
sudo dnf install -y httpd centos-logos-httpd
sudo systemctl enable --now httpd
```

**Si el paquete `centos-logos-httpd` no existe**, comprobar `dnf search centos-logos` y los paquetes disponibles. No borrar `/usr/share/httpd` indiscriminadamente.

### B. Verificar qué archivo sirve Apache

```bash
ls -l /var/www/html/index.html
ls -l /usr/share/httpd/noindex/index.html
readlink -f /usr/share/httpd/noindex/index.html
curl -I http://localhost/
```

Si `/var/www/html/index.html` contiene una página vacía (en una captura anterior tenía 1 byte), Apache puede mostrar blanco. **Respaldarlo y renombrarlo**, no editar a ciegas:

```bash
sudo mv /var/www/html/index.html /root/backups_interciclo/index.html.anterior.$(date +%Y%m%d-%H%M%S)
```

Si la página predeterminada ya aparece, editar su destino real:

```bash
sudo cp -a "$(readlink -f /usr/share/httpd/noindex/index.html)" /root/backups_interciclo/testpage.$(date +%Y%m%d-%H%M%S).html
sudo nano "$(readlink -f /usr/share/httpd/noindex/index.html)"
```

### C. Cambiar solo el título y agregar logo sin reemplazar CentOS

Buscar el `h1` y cambiarlo por:

```html
<h1>Francisco Morillo Torres</h1>
```

Dentro del `<nav>`, conservar **íntegra** la etiqueta `<img src="data:image/svg+xml;base64,...">` original del logo CentOS y su enlace `</a>`. **Nunca escribir puntos suspensivos dentro del `src` real.** Después de `</a>` agregar:

```html
<img src="/logo.jpg" alt="Logo UCUENCATEC"
     style="width:110px;height:auto;margin-left:20px;background:white;padding:5px;vertical-align:middle;">
```

La imagen debe existir en `/var/www/html/logo.jpg` (desde Windows puede copiarse por SCP al directorio personal y luego instalarse):

```powershell
scp "$env:USERPROFILE\Downloads\logo.jpg" francisco@192.168.100.137:/home/francisco/
```

```bash
sudo install -m 644 /home/francisco/logo.jpg /var/www/html/logo.jpg
sudo restorecon -v /var/www/html/logo.jpg
curl -I http://localhost/logo.jpg
```

**Modalidad individual:** conservar la estructura de la página CentOS y añadir únicamente la identificación personal y el logo institucional, según el enunciado.

## 03 Aseguramiento: SELinux y Firewall

```bash
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
sudo restorecon -RFv /var/www/html
getenforce
sudo firewall-cmd --list-all
sudo httpd -t
sudo systemctl restart httpd
```

## 04 Pruebas de Aceptación y Troubleshooting

```bash
sudo systemctl status httpd
curl -I http://localhost/
curl -I http://localhost/logo.jpg
```

En Windows: abrir `http://web.morillo.lab/` y `http://web.morillo.lab/logo.jpg` tras configurar DNS. Presionar `Ctrl+Shift+R` para descartar caché.

**Incidentes reales observados:** `index.html` vacío de 1 byte provocó página blanca; la imagen original CentOS fue sustituida al modificar su etiqueta `img`; una URL con caracteres extra después de `logo.jpg` mostró 404. **Solución:** verificar ruta efectiva, restaurar `img` original completa desde respaldo/paquete, insertar una segunda `img` después de `</a>` y probar la URL exacta.

**Nota:** `curl -I` con `200 OK` verifica respuesta HTTP, no demuestra por sí solo que la página se vea bien; adjuntar captura del navegador.


## Capturas reales de la práctica

> Estas capturas proceden de la práctica anterior. Algunas muestran errores o configuraciones temporales y no sustituyen las evidencias finales de la instalación limpia.

### Página original de CentOS en navegador

<img width="1917" height="1078" alt="evidencia-02-01" src="https://github.com/user-attachments/assets/5a7cf783-55bd-4d1e-900a-bd842da0f6f2" />

### Página modificada con logotipos e identificación (prueba anterior)

<img width="1280" height="682" alt="image" src="https://github.com/user-attachments/assets/85c91d2f-5609-4fc8-8cdf-59d5e230a55c" />


### Edición de la barra de navegación y logotipos

<img width="1913" height="341" alt="evidencia-02-03" src="https://github.com/user-attachments/assets/33e705e8-3f8f-4d65-a3b1-c287f9aaf9e0" />

### Comprobaciones HTTP de Apache y archivo logo.jpg

<img width="1917" height="667" alt="evidencia-02-04" src="https://github.com/user-attachments/assets/1484019d-3582-4b60-b7fa-f74a8d9785fa" />

### Incidente: error 404 por dirección de imagen incorrecta

<img width="1917" height="1013" alt="evidencia-02-05" src="https://github.com/user-attachments/assets/24ce420e-1d29-4914-af23-b7257a14c8ef" />


