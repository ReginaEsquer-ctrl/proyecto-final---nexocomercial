# Proyecto Final: Administración de Servidores - NexoComercial

**Estudiante:** Regina Esquer Domínguez
**Matrícula:** 240104
**Materia:** Administración de Servidores LITI 7-A-11
**Maestro:** Froylan Alonso Pérez Alanis

## Descripción del Proyecto
Este repositorio contiene la documentación técnica y los scripts de implementación de la infraestructura de servidores para la organización ficticia **NexoComercial**. El objetivo fue proveer servicios de red, archivos, base de datos, web, seguridad y contenedores en un entorno virtualizado (VirtualBox) utilizando Ubuntu Server 22.04 LTS.

## Arquitectura de la Infraestructura
*   **Hypervisor:** Oracle VirtualBox
*   **Sistema Operativo:** Ubuntu Server 22.04 LTS
*   **Hostname:** `nexocomercial-srv`
*   **Red (Adaptador 1):** NAT (Acceso a Internet)
*   **Red (Adaptador 2):** Host-Only (`192.168.56.20/24` - Administración)
*   **Cliente:** Windows (Acceso vía SSH y Samba)

## Servicios Implementados
1.  **SSH (22):** Administración remota segura.
2.  **UFW:** Firewall con política restrictiva (Deny incoming).
3.  **Samba (445):** Compartición de archivos en `/srv/nexocompartido`.
4.  **MariaDB (3306):** Base de datos `nexocomercial_db`.
5.  **Apache (80):** Servidor web institucional.
6.  **Docker (8080):** Contenedor con Nginx para pruebas web.

## Guía de Despliegue (Reproducibilidad)

Si necesitas reconstruir este entorno desde cero, sigue estos pasos:

### 4.1. Configuración de Red Estática (Netplan)
Editar el archivo `/etc/netplan/50-cloud-init.yaml`:
```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true
    enp0s8:
      dhcp4: false
      addresses: [192.168.56.20/24]

Aplicar cambios: sudo netplan apply

### 4.2. Seguridad y Usuarios
bash
# Configurar Firewall UFW
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow ssh
sudo ufw allow 'Apache Full'
sudo ufw allow samba
sudo ufw allow 8080/tcp
sudo ufw enable

# Crear Usuarios y Grupos
sudo groupadd sysadmin
sudo adduser soporte
sudo usermod -aG sudo,sysadmin soporte
sudo adduser usuario1

###4.3. Servidor de Archivos (Samba)
bash
sudo apt install samba -y
sudo mkdir -p /srv/nexocompartido
sudo chown root:sysadmin /srv/nexocompartido
sudo chmod 770 /srv/nexocompartido

# Editar /etc/samba/smb.conf y agregar al final:
# [NexoCompartido]
#    path = /srv/nexocompartido
#    valid users = @sysadmin
#    read only = no

sudo smbpasswd -a soporte
sudo systemctl restart smbd

###4.4. Base de Datos (MariaDB)
bash
sudo apt install mariadb-server -y
sudo mysql_secure_installation

# Crear DB y usuario (Reemplazar <PASSWORD> por una contraseña segura)
sudo mysql -e "CREATE DATABASE nexocomercial_db;"
sudo mysql -e "CREATE USER 'app_user'@'localhost' IDENTIFIED BY '<PASSWORD>';"
sudo mysql -e "GRANT SELECT, INSERT, UPDATE, DELETE ON nexocomercial_db.* TO 'app_user'@'localhost';"

###4.5. Servidor Web (Apache) y Contenedores (Docker)
bash
# Apache
sudo apt install apache2 -y
# (Crear archivo index.html en /var/www/html/)

# Docker
sudo apt install docker.io -y
sudo docker run -d -p 8080:80 --name mi_nginx nginx
4.6. Respaldos y Restauración
bash
# Generar respaldo
sudo mysqldump nexocomercial_db > /home/admin/backup_nexo.sql

# Restaurar respaldo
sudo mysql nexocomercial_db < /home/admin/backup_nexo.sql



##6. Notas de Seguridad
No se almacenan contraseñas reales en este repositorio.

Se aplicó el principio de mínimo privilegio.

El firewall UFW bloquea conexiones no autorizadas.
