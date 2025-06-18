![banner](https://github.com/user-attachments/assets/d62c8361-340c-4139-98d6-6050bff728eb)

<h1 align="center">Quick Start</h1>

It is possible to get started with Plasma easily if you are able
to use one of the pre-built images.

Pre-built image support:
* AMD with `radeon` (legacy) or `amdgpu` drivers
* NVIDIA with the 2 latest drivers (legacy and latest)

## Pre-requisites

Make sure to follow the instructions in [Host Setup](Host-Setup) before running
the docker images. 

This will ensure your host machine is ready to run Plasma.

Host setup is particularly important for Nvidia graphic cards, which,
statistically represent 70% of you.

Make sure you check the [First time setup](First-time-setup).

## AMD
```sh
sudo docker run -it --rm \
	--entrypoint bash \
	--shm-size 1g \
	-v /dev/input:/dev/input \
	-v /dev/uinput:/dev/uinput \
	-v /dev/dri:/dev/dri \
	-p 47984-47990:47984-47990/tcp \
	-p 48010:48010 \
	-p 47998-48000:47998-48000/udp \
	--privileged \
	-v <some directory>:/home/<your user> \
	jsmrcaga/plasma:v1.0.0-AMD-4.0
```

## NVIDIA

> [!TIP]
> Notice the `--gpus all` and `--runtime nvidia`. This works thanks to the NVIDIA Container Toolkit

```sh
sudo docker run -it --rm \
	--entrypoint bash \
	--runtime nvidia  \
	--gpus all \
	--shm-size 1g \
	-v /dev/input:/dev/input \
	-v /dev/uinput:/dev/uinput \
	-p 47984-47990:47984-47990/tcp \
	-p 48010:48010 \
	-p 47998-48000:47998-48000/udp \
	--privileged \
	-v <some directory>:/home/<your user> \
	jsmrcaga/plasma:v1.0.0-NVIDIA-577.135
```
