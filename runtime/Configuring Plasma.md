![banner](https://github.com/user-attachments/assets/d62c8361-340c-4139-98d6-6050bff728eb)

<h1 align="center">Installing & Configuring Plasma</h1>

## Installing & Configuring

### Volumes

## First boot

During the first boot some startup elements will run:
- If the GPU requires it, some [startup scripts](Boot Scripts) will run
	- For example: NVIDIA's Xorg configuration
	- Note: these scripts should create a lock file to prevent running again. If you need to re-run them make sure to delete the file
