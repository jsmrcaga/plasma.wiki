![banner](https://github.com/user-attachments/assets/d62c8361-340c-4139-98d6-6050bff728eb)

<h1 align="center">Setting up your Host machine</h1>

> [!CAUTION]
> Plasma has only been tested in Debian

It is important to properly setup your host machine for Plasma
to work correctly.

The most important parts are
- making sure you're running an amd64 machine (ie: x64, not arm)
- making sure you've got your GPU drivers installed

## All

Independently of the graphic card you have, you will need a container
runtime to run Plasma.

For most of you this will mean either
- Installing Docker
- Or installing Kubernetes (or a k8s variant like [k3s](https://k3s.io/))

## NVIDIA

- 1. Install your preferred Nvidia drivers
	- Our recommendation is to use the `.run` files you can find [here](https://www.nvidia.com/en-us/drivers/unix/).
	  For example the [570.153.02 file](https://www.nvidia.com/en-us/drivers/details/245669/) (or [direct download](https://us.download.nvidia.com/XFree86/Linux-x86_64/570.153.02/NVIDIA-Linux-x86_64-570.153.02.run))

- 2. Install the Nvidia Container Toolkit
	- [Installation instructions](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html)

	- 2.1/ Configure the toolkit
		- If using kubernetes [configure `containerd`](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html#configuring-containerd-for-kubernetes)
		- If using Docker [configure docker runtime](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html#configuring-docker)

- 3. Setup Nvidia & Blacklist `nouveau`
	- 3.1/ Blacklist `nouveau`
		- Create a file `/etc/modprobe.d/blacklist-nouveau.conf`
		- Insert `options nouveau modeset=0` in the file
	- 3.2/ Nvidia modeset
		- Create a file `/etc/modprobe.d/nvidia.conf`
		- Insert `options nvidia-drm modeset=1` in the file
	- 3.3/ Reboot your host machine
	- 3.4/ Testing everything is configured correctly
		- `cat /sys/module/nvidia_drm/parameters/modeset` should return `Y`


## AMD

> [!IMPORTANT]
> For AMD only 2 drivers exist, `radeon` and `amdgpu`. If your card is using
> GCN versions 1.0 or 1.1, you'll need the `radeon` drivers.
>
> You can consult the GCN version in the official specs, or a site like
> [Tech PowerUp](https://www.techpowerup.com/gpu-specs/radeon-pro-wx-2100.c2979)

- 1/ Install the AMD drivers corresponding to the GCN version of your graphics card:
	- See: https://wiki.debian.org/AtiHowTo#gcn1011

## Intel

> [!CAUTION]
> Intel has not been tested, and thus is considered not supported
