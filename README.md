# LACASITA 13X

Adaptación independiente de LACASITA 13X para instalar el panel desde archivos locales, sin solicitar la key del antiguo proveedor.

Basada en los archivos recuperados de una instalación original de la versión 13X. Se conservan los créditos de los componentes originales.

## Requisitos

- Ubuntu 22.04.
- Arquitectura x86_64 / AMD64.
- Acceso root o permisos sudo.
- Conexión a Internet.

## Instalación

Ejecuta estos comandos en la VPS:

```bash
wget -O LACASITA-13X.tar.gz https://raw.githubusercontent.com/Camila-ssh/mxv13/main/LACASITA-13X.tar.gz &&
tar -xzf LACASITA-13X.tar.gz &&
cd LACASITA-13X &&
bash install.sh --check &&
sudo bash install.sh --install
```

Cuando termine, abre el panel:

```bash
sudo menu
```

Los protocolos se instalan y activan individualmente desde el menú.

## Funciones incluidas

El panel conserva las opciones de administración de usuarios SSH/HWID/TOKEN y protocolos de la versión recuperada, incluyendo:

- UDP Custom.
- HCR Server.
- BHTTP Server.
- BadVPN.
- SOCKS Python.
- SSL/TLS.
- Dropbear.
- Squid.
- OpenVPN.
- SlowDNS.
- WireGuard.
- V2Ray y otras herramientas del menú.

Que una opción esté incluida no significa que todas sus funciones estén verificadas.

## Estado de las pruebas

| Componente | Estado |
|---|---|
| Instalación del panel en Ubuntu 22.04 | Comprobada |
| Acceso al menú sin key del proveedor | Comprobado |
| UDP Custom | Conexión real comprobada |
| HCR Server | Menú y ejecución del binario comprobados; conexión pendiente |
| BHTTP Server | Menú, compilación y pruebas internas comprobados; conexión pendiente |
| Otros protocolos | Pendientes de pruebas completas |

Las pruebas se irán ampliando con el uso.

## Notas

- Algunos protocolos necesitan descargar paquetes o componentes adicionales.
- Cada protocolo requiere sus propios puertos y configuración del cliente.
- Las claves de TLS, SlowDNS o WireGuard siguen siendo necesarias para su funcionamiento; son distintas de la key del proveedor.
- La opción «Actualizar» no descarga automáticamente nuevas versiones del panel. Las actualizaciones se distribuyen mediante nuevos paquetes.
- El instalador guarda una copia de los archivos anteriores afectados en `/var/backups/lacasita-13x/`.
- Se recomienda probar primero en una VPS de pruebas y conservar un respaldo antes de modificar un servidor en uso.

Esta es una adaptación independiente y no representa una publicación oficial del proyecto original.