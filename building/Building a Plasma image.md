![banner](https://github.com/user-attachments/assets/d62c8361-340c-4139-98d6-6050bff728eb)

<h1 align="center">Building a Plasma image</h1>

## Using GitHub Actions

This is the easiest way to get started with Plasma

## Building an image manually

It's also absolutely possible to build the image manually.
To do this you can simply clone this repo and run the 
docker build commands.

> [!IMPORTANT]
> Plasma is built in 2 steps
>
> The first step is building the base image. This image contains the base system, libraries and tools. These include Sunshine and Steam
>
> The second step is building the GPU-specific image. This one will install specific drivers that are not necessary otherwise


## Image options

### Plasma configuration

| Option | Description | Default | GitHub Actions | Manual |
|:------:|:-----------:|:-------:|:--------------:|:------:|
| `USERNAME` | The username of the main user of the system (not `root`) | `plasma` | `username` | `--build-arg USERNAME=<username>` |
| `LOCALE` | The locale to use in the system | `en_US.UTF-8` | `locale` | `--build-arg LOCALE=<locale>` |
| `PUID` | The Linux ID of the main user (described by Username) | `1000` | `puid` | `--build-arg PUID=<puid>` |
| `PGID` | The Linux ID of the main group (will be named the same as the user) | `1000` | `pgid` | `--build-arg PGID=<pgid>` |
| `SUNSHINE_USERNAME` | Username to use in Sunshine's UI | N/A |`sunshine-username` | `--build-arg SUNSHINE_USERNAME=<username>`
| `SUNSHINE_PASSWORD` | Password to use in Sunshine's UI | N/A |`sunshine-password` | `--build-arg SUNSHINE_PASSWORD=<password>`

#### Image specifics
| Option | Description | Default | GitHub Actions | Manual |
|:------:|:-----------:|:-------:|:--------------:|:------:|
| `AUTHOR` | The author of the image | me :) | `author` | `--build-arg AUTHOR=<author>` |
| `VERSION` | The version of the image | `v0.0.0-dev` | `version` | `--build-arg VERSION=<version>` |

#### Example Base Plasma command
```sh
docker build \
	--build-arg USERNAME=gabe \
	--build-arg LOCALE=fr_FR.UTF-8 \
	--build-arg SUNSHINE_USERNAME=gabe \
	--build-arg SUNSHINE_PASSWORD=secret123 \
	-t plasma:base
```

### NVIDIA

| Option | Description | Default | GitHub Actions | Manual |
|:------:|:-----------:|:-------:|:--------------:|:------:|
| `NVIDIA_DRIVER_CAPABILITIES` | The capabilites the Container toolkit will allow on the container | `all` | `nvidia-driver-capabilities` | `--build-arg NVIDIA_DRIVER_CAPABILITIES=<capabilities>` |
| `NVIDIA_VISIBLE_DEVICES` | The GPUs the Container toolkit will show to the container | `all` | `nvidia-visible-devices` | `--build-arg NVIDIA_VISIBLE_DEVICES=<devices>` |
| `NVIDIA_DRIVER_VERSION` | The version of the driver to download <br/>⚠️ This should be the same as in the host | `570.144` | `nvidia-driver-version` | `--build-arg NVIDIA_DRIVER_VERSION=<nvidia-driver-version>` |

#### Image specifics

| Option | Description | Default | GitHub Actions | Manual |
|:------:|:-----------:|:-------:|:--------------:|:------:|
| `PLASMA_BASE` | The _name_ of the base Plasma image | `plasma` | `plasma-base` | `--build-arg PLASMA_BASE=<name>` |
| `PLASMA_VERSION` | The _version_ of the base Plasma image | `latest` | `plasma-version` | `--build-arg PLASMA_VERSION=<version>` |
| `VERSION` | The version of the Nvidia image | `v0.0.0-dev-nvidia` | `version` | `--build-arg VERSION=<version>` |

#### Example NVIDIA command

### AMD

| Option | Description | Default | GitHub Actions | Manual |
|:------:|:-----------:|:-------:|:--------------:|:------:|

#### Image specifics

| Option | Description | Default | GitHub Actions | Manual |
|:------:|:-----------:|:-------:|:--------------:|:------:|
| `PLASMA_BASE` | The _name_ of the base Plasma image | `plasma` | `plasma-base` | `--build-arg PLASMA_BASE=<name>` |
| `PLASMA_VERSION` | The _version_ of the base Plasma image | `latest` | `plasma-version` | `--build-arg PLASMA_VERSION=<version>` |
| `VERSION` | The version of the AMD image | `v0.0.0-dev-amd` | `version` | `--build-arg VERSION=<version>` |

#### Example AMD command

### Intel

| Option | Description | Default | GitHub Actions | Manual |
|:------:|:-----------:|:-------:|:--------------:|:------:|

#### Example Intel command
