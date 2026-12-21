# Instalación remota de Moodle con Ansible

Proyecto de Aplicaciones de Sistemas Operativos para desplegar Moodle en openSUSE Leap 16.0. Esta primera etapa comprueba que Ansible puede ejecutar módulos de Python en el servidor por SSH.

| Máquina virtual | Función | Requisitos |
| --- | --- | --- |
| Controlador | Ejecuta Ansible desde el repositorio | Git, Ansible y cliente SSH |
| Servidor | Recibirá la instalación de Moodle | SSH activo, Python 3.13 y una cuenta con sudo |

## Preparar el inventario

Ejecuta los comandos en el controlador. Para clonar el repositorio privado por HTTPS, usa una cuenta con acceso a GitHub.

```bash
git clone https://github.com/BrunoSC32/Moodle-automatization.git
cd Moodle-automatization
cp -n inventory/hosts.example.yml inventory/hosts.yml
```

Edita `inventory/hosts.yml`. Sustituye `192.0.2.10` por la IP de la VM servidor. Puedes consultarla con `ip -4 addr` en esa máquina.

El ejemplo usa la cuenta `bruno`, la clave privada del controlador `~/.ssh/id_ed25519_moodle_aso` y el archivo de identidad del servidor `~/.ssh/known_hosts_moodle_aso` preparados en el laboratorio. Si tu entorno usa otras rutas o usuario, ajusta esos valores. La clave pública correspondiente debe estar autorizada en el servidor y la clave de host debe estar verificada para la IP indicada.

## Comprobar la conexión

Desde la raíz del repositorio, ejecuta estos comandos en orden.

```bash
ansible moodle --list-hosts
ansible moodle -m ansible.builtin.ping
```

El primer comando debe mostrar un único destino, `moodle-server`. El segundo debe devolver `SUCCESS`, `"ping": "pong"` y `"changed": false`. Esta prueba comprueba la autenticación SSH y la ejecución de Python en el destino.

Si el intérprete está en otra ruta, consulta `command -v python3` en el servidor y actualiza `ansible_python_interpreter` en el inventario local.
