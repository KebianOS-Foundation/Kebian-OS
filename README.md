# Kebian OS

Kebian OS es una distribución de escritorio basada en **Debian GNU/Linux 13 (Trixie)**. Este repositorio contiene la configuración de `live-build` para producir la imagen live; los ajustes del escritorio, el instalador y varias aplicaciones se mantienen en repositorios separados de la organización.

## Qué incluye

- Imagen live híbrida para `amd64`.
- Escritorio KDE Plasma y el instalador Calamares.
- BTRFS como opción predeterminada del instalador, con `compress=zstd:4`; también se ofrece ext4.
- Configuración de montaje BTRFS adaptada al tipo de disco: `autodefrag` en discos rotacionales y `ssd,discard=async` en SSD/NVMe.
- `zram-tools` en la selección de paquetes de la imagen.
- Una política APT para preferir el kernel de Debian Trixie Backports; para que surta efecto, la fuente de backports debe estar habilitada en el sistema.
- Paquetes propios para valores predeterminados, escritorio, codecs, repositorio APT y configuración de Calamares.

La suite del archivo de KebianOS se llama `penguin`; no es el nombre en clave de Debian. El repositorio APT del proyecto está en [apt.kebianos.com](https://apt.kebianos.com/).

## Compilar la imagen

El proyecto usa `live-build`. Compila desde un host Debian compatible, con las herramientas de construcción instaladas, conexión a Internet y permisos de `sudo` para las operaciones de live-build. El paquete `kebianos-dev-tools` declara varias de las herramientas usadas por el proyecto.

```sh
# Configurar live-build sin compilar
bash build.sh -c

# Compilar sin limpiar primero
bash build.sh -b

# Limpiar y compilar de nuevo (opción recomendada para una compilación limpia)
bash build.sh -l

# Purgar el estado de live-build y volver a compilar
bash build.sh -p
```

El script configura Debian Trixie para `amd64`. La imagen generada no se publica desde este repositorio; consulta [kebianos.com](https://kebianos.com/) para la información y las descargas que estén disponibles.

## Paquetes y documentación

- [Wiki: inicio y primeros pasos](https://github.com/KebianOS-Fundation/Kebian-OS/wiki)
- [Wiki: paquetes Debian y APT](https://github.com/KebianOS-Fundation/Kebian-OS/wiki/paquetes-deb)
- [Paquetes y herramientas de la organización](https://github.com/KebianOS-Fundation)

## Estado y contribuciones

KebianOS está en desarrollo activo. Las versiones de los paquetes incluidos en una ISO pueden diferir de las versiones actuales publicadas en sus repositorios. Para reportar problemas o proponer cambios, abre un issue en este repositorio e incluye la versión de la ISO, el hardware y los pasos para reproducir el problema.
