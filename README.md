# Moodle en openSUSE Leap 16.0 con Ansible

Proyecto de Aplicaciones de Sistemas Operativos. Un controlador instala Moodle 5.3.2 en una segunda VM por SSH. El sitio usa PostgreSQL 17 en la misma máquina, Apache con HTTPS, PHP-FPM y cron. La instalación crea la cuenta inicial `admin` y conserva los valores predeterminados de Moodle.

## Laboratorio

| VM | Requisitos |
| --- | --- |
| Controlador | openSUSE Leap 16.0, Git, Ansible Core 2.18 y acceso al repositorio privado y a Ansible Galaxy |
| Servidor | openSUSE Leap 16.0 x86_64, hostname `moodle-server`, IP estable, SSH, Python 3.13 y un usuario con sudo |
| Equipo del alumno | Navegador con acceso a la red de las VM |

Usa una VM dedicada con los repositorios de Leap activos y acceso a download.moodle.org. Guarda una instantánea antes de instalar. En el laboratorio de VMware se llama `ASO-base-antes-de-Moodle`.

## 1. Preparar el controlador

Ejecuta los comandos en el controlador. Para clonar por HTTPS necesitas una cuenta con acceso al repositorio privado.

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

El playbook está diseñado para instalar una versión fija sobre un servidor limpio. Si detecta tablas incompletas o una versión incompatible, se detiene. Revisa el estado antes de reintentar. Restaurar la instantánea inicial descarta todos los cambios posteriores en la VM, incluidos los datos de Moodle.

[Requisitos de Moodle 5.3](https://moodledev.io/general/releases/5.3) · [Instalación por consola](https://docs.moodle.org/503/en/Administration_via_command_line) · [Cron](https://docs.moodle.org/503/en/Cron)
