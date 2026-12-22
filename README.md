# Moodle en openSUSE Leap 16.0 con Ansible

Proyecto de Aplicaciones de Sistemas Operativos. Un controlador instala Moodle 5.3.2 en una segunda VM por SSH. El sitio usa PostgreSQL 17 en la misma máquina, Apache con HTTPS, PHP-FPM y cron. La instalación crea la cuenta inicial `admin` y conserva los valores predeterminados de Moodle.

## Laboratorio

| VM | Requisitos |
| --- | --- |
| Controlador | openSUSE Leap 16.0, Git, Ansible Core 2.18 y acceso al repositorio privado y a Ansible Galaxy |
| Servidor | openSUSE Leap 16.0 x86_64, hostname `moodle-server`, IP estable, SSH, Python 3.13 y un usuario con sudo |
| Equipo del alumno | Navegador con acceso a la red de las VM |

Usa una VM dedicada con los repositorios de Leap activos y acceso a download.moodle.org. Guarda una instantánea antes de instalar. En el laboratorio de VMware se llama `ASO-base-antes-de-Moodle`.

## 0. Preparar las dos VM desde cero

En VMware conecta ambas VM a la misma red NAT con acceso a Internet. Usa una cuenta con permisos de `sudo` en cada máquina. Los ejemplos usan `bruno` en el servidor. Si has clonado una VM, comprueba que cada una tenga su propia MAC, IP, `machine-id` y claves de host SSH.

Antes de empezar puedes guardar una instantánea de cada instalación limpia. Hazlo con la VM apagada, porque encendida también se guarda la RAM y puede tardar varios minutos. El playbook se encargará de PostgreSQL, Apache, PHP y Moodle.

### VM Main · Controlador Ansible

Ejecuta en la terminal de la primera VM.

```bash
sudo hostnamectl set-hostname ansible-controller
sudo zypper refresh
sudo zypper install -y ansible-core git openssh-clients python3
hostnamectl --static
hostname -I
ansible --version
git --version
python3 --version
```

### VM Server · Destino de Moodle

Ejecuta en la consola de la segunda VM. El playbook comprueba que el nombre sea exactamente `moodle-server`.

```bash
sudo hostnamectl set-hostname moodle-server
sudo zypper refresh
sudo zypper install -y python3 openssh-server
sudo systemctl enable --now sshd
```

Si Firewalld está activo, permite el servicio SSH en la zona de la interfaz de red del laboratorio.

```bash
if systemctl is-active --quiet firewalld; then
    interfaz=$(ip -4 route show default | awk 'NR == 1 {print $5}')
    zona=$(sudo firewall-cmd --get-zone-of-interface="$interfaz") || zona=$(sudo firewall-cmd --get-default-zone)
    sudo firewall-cmd --zone="$zona" --permanent --add-service=ssh
    sudo firewall-cmd --zone="$zona" --add-service=ssh
fi
```

Comprueba que SSH esté activo y anota la IPv4 de la interfaz NAT y la huella SHA-256 del servidor.

```bash
hostnamectl --static
hostname -I
command -v python3
python3 --version
sudo systemctl status sshd --no-pager
sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

### VM Server · Identidad propia si es un clon

Omite este apartado si instalaste el servidor desde la ISO. Un clon conserva el `machine-id` y las claves de host SSH de la VM original. Ejecuta en la consola del servidor.

```bash
systemd-id128 new | sudo tee /etc/machine-id
sudo sh -c 'rm -f /etc/ssh/ssh_host_*'
sudo ssh-keygen -A
```

### VM Server · Fijar la IP

El certificado y la URL de Moodle usan la IP del servidor, así que no debe cambiar. Consulta la puerta de enlace (`default via`) y el nombre de la conexión.

```bash
ip -4 route
nmcli connection show
```

Sustituye los tres valores del ejemplo. Elige una IP libre de la misma red NAT y fuera del rango DHCP de VMware, que suele ir de `.128` a `.254`.

```bash
conexion="Wired connection 1"
ip_fija=192.0.2.10
puerta=192.0.2.2

sudo nmcli connection modify "$conexion" ipv4.method manual \
  ipv4.addresses "$ip_fija/24" ipv4.gateway "$puerta" ipv4.dns "$puerta"
sudo reboot
```

Tras el reinicio comprueba la IP y anota la huella definitiva.

```bash
hostname -I
sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

### VM Main · Autorizar la conexión SSH

Vuelve al controlador y usa tu usuario habitual. Sustituye `192.0.2.10` por la IPv4 del **servidor**. Ejecuta los siguientes bloques en la misma terminal. Si ya preparaste la clave del laboratorio, se reutilizará.

```bash
servidor=192.0.2.10
usuario=bruno
clave="$HOME/.ssh/id_ed25519_moodle_aso"
hosts="$HOME/.ssh/known_hosts_moodle_aso"

mkdir -p "$HOME/.ssh"
chmod 700 "$HOME/.ssh"
if [ ! -f "$clave" ]; then
    ssh-keygen -t ed25519 -f "$clave" -C moodle-aso
fi
```

Copia la clave pública. En la primera conexión compara la huella con la que anotaste en la VM Server. Si coincide, acepta y escribe la contraseña del usuario del servidor cuando se solicite.

```bash
ssh-copy-id -i "$clave.pub" \
  -o HostKeyAlgorithms=ssh-ed25519 \
  -o UserKnownHostsFile="$hosts" \
  "$usuario@$servidor"
```

Si protegiste la clave privada con una frase de paso, cárgala en el agente SSH antes de ejecutar Ansible.

```bash
eval "$(ssh-agent -s)"
ssh-add "$clave"
```

Comprueba la conexión por clave con las mismas opciones que usará el inventario.

```bash
ssh -i "$clave" -o IdentitiesOnly=yes -o BatchMode=yes \
  -o StrictHostKeyChecking=yes -o UserKnownHostsFile="$hosts" \
  "$usuario@$servidor" 'hostnamectl --static && python3 --version'
```

La respuesta debe mostrar `moodle-server` y la versión de Python. El comando termina en la terminal del controlador. Este es un buen momento para guardar las instantáneas `01-Controlador-Preparado` y `01-Servidor-Limpio` en VMware.

## 1. Clonar el proyecto y configurar el inventario

Ejecuta los comandos en el controlador. Para clonar por HTTPS necesitas una cuenta con acceso al repositorio privado. Cuando Git pida la contraseña, pega un [token de acceso personal](https://github.com/settings/tokens) con permiso de lectura del repositorio. GitHub no acepta la contraseña de la cuenta.

```bash
git clone https://github.com/BrunoSC32/Moodle-automatization.git
cd Moodle-automatization
ansible-galaxy collection install -r requirements.yml
cp -n inventory/hosts.example.yml inventory/hosts.yml
```

Si ya lo clonaste, entra al directorio y ejecuta `git pull --ff-only` en lugar de volver a clonarlo. Ejecuta el resto desde la raíz del proyecto.

Edita `inventory/hosts.yml`. Sustituye `192.0.2.10` por la IPv4 del servidor y ajusta `moodle_admin_email`. Si usas una copia del inventario anterior, añade ese campo siguiendo el ejemplo.

El laboratorio usa el usuario `bruno`, la clave privada `~/.ssh/id_ed25519_moodle_aso` y el archivo `~/.ssh/known_hosts_moodle_aso` del controlador. Para otra instalación ajusta las rutas, el usuario y el intérprete de Python. La clave pública debe estar autorizada en el servidor y su clave de host verificada para la IP elegida.

```bash
ansible moodle --list-hosts
ansible moodle -m ansible.builtin.ping
```

Comprueba que solo aparece `moodle-server` y que devuelve `pong` antes de continuar.

## 2. Crear las credenciales una vez

```bash
ansible-vault create inventory/secrets.yml
```

Elige una contraseña para abrir Vault. En el editor, crea estas dos entradas y reemplaza los valores vacíos por dos contraseñas distintas de al menos 12 caracteres. Para el administrador combina mayúsculas, minúsculas, números y símbolos.

```yaml
moodle_db_password: ''
moodle_admin_password: ''
```

Conserva el archivo y la contraseña de Vault para las siguientes ejecuciones. Git ignora el inventario local y los secretos. Usa `ansible-vault edit inventory/secrets.yml` para corregir las entradas antes de instalar. Las claves iniciales se usan al crear las cuentas. La repetición del playbook conserva las contraseñas existentes.

## 3. Instalar

El instalador de Moodle acepta la [licencia de Moodle](https://moodledev.io/general/license) mediante `--agree-license`. Ejecuta el despliegue si estás de acuerdo con sus términos.

```bash
ansible-playbook site.yml --syntax-check --ask-vault-pass
ansible-playbook site.yml --ask-vault-pass --ask-become-pass
```

`Vault password` abre los secretos y `BECOME password` es la contraseña que solicita sudo en el servidor.

| Componente | Función |
| --- | --- |
| [site.yml](site.yml) | Comprueba destino y variables, ejecuta los roles y valida el formulario de acceso. |
| [postgresql](roles/postgresql/tasks/main.yml) | Inicializa el clúster local y crea la base UTF-8 y su propietario. |
| [web](roles/web/tasks/main.yml) | Configura PHP-FPM, Apache, los permisos de SELinux y el certificado de laboratorio. |
| [moodle](roles/moodle/tasks/main.yml) | Verifica el paquete con SHA-256, instala por consola y programa cron cada minuto. |

Apache publica únicamente `/srv/www/moodle/public` en el sitio HTTPS. Los datos están en `/var/lib/moodledata` y la configuración privada en `/srv/www/moodle/config.php`. La última tarea muestra la URL y la huella SHA-256 del certificado autofirmado. Comprueba que la huella que presenta el navegador coincide con la impresa por Ansible. El certificado está asociado a la IP elegida y tiene una vigencia de 365 días.

## 4. Demostrar el resultado

1. Abre la URL desde el equipo físico. Entra como `admin` con la contraseña inicial de Moodle.
2. Cambia una preferencia del perfil. Comprueba en la administración del sitio que se ejecutan las tareas programadas.
3. Repite `ansible-playbook site.yml --ask-vault-pass --ask-become-pass` con los mismos archivos. El objetivo es `changed=0`, `failed=0` y `unreachable=0`. Verifica que sigue tu preferencia.
4. Reinicia el servidor y vuelve a entrar para comprobar el arranque de los servicios.

El playbook está diseñado para instalar una versión fija sobre un servidor limpio. Si detecta tablas incompletas o una versión incompatible, se detiene. Revisa el estado antes de reintentar. Si se detuvo antes de crear las tablas, corrige la causa y ejecuta el mismo comando otra vez. Restaurar la instantánea inicial descarta todos los cambios posteriores en la VM, incluidos los datos de Moodle.

[Requisitos de Moodle 5.3](https://moodledev.io/general/releases/5.3) · [Instalación por consola](https://docs.moodle.org/503/en/Administration_via_command_line) · [Cron](https://docs.moodle.org/503/en/Cron)
