### Introduction

This wiki explains how to use variscite-amx3-prolog-common layer created to
improve origin layer from Variscite (meta-variscite-amx3).

The variscite-amx3-prolog-common has following additions to the origin layer:
* machines with RT pathed linux kernel
* WIC images - the recovery image which can be copied and launched from SD card.
* sftp via openssh
* machines that use 1G NAND with 512 and 256 kib erase blok

### Machines Description

* varsomam33 and varsomam43 - original machines from Variscite
* varsomam33c - customer machines with addons
* varsomam33crt - copy of varsomam33c with RT patched linux.
* varsomam33cv1 - copy of varsomam33c with NAND 1G 512 KiB erase block.
* varsomam33cv1rt - copy of varsomam33cv1 with RT patched linux.
* varsomam33cv2 - copy of varsomam33c with NAND 1G 256 KiB erase block.
* varsomam33cv2rt - copy of varsomam33cv2 with RT patched linux.


### Installation

First you need to install and setup a Development Environment (DE). The DE is
the Ubuntu 16.04 host with essential tools. There is the docker container of the
DE includes all the necessary tools ready to use straight "out of the box", or
you can install and setup DE step by step manually using VAR-SOM-AM33 Yocto
Krogoth documentation (see links below).

This document describes how to build firmware images for VAR-SOM-AM33 using
Yocto in the docker.

To use docker image of DE first you need to instal [docker](https://docs.docker.com/engine/install/). 
The instruction will be slightly different for Windows or Mac host machines.
There are setup instructions for using Windows and Mac (see links below).

Once the initial setup has been done using the instructions referenced above, the following containers are available to use.



https://hub.docker.com/repository/docker/variscite/varsomam33-yocto

### Runing the container

* **Create workdir or volume**
	* **Linux**

		The workdir will be used for all output from the Yocto build system, as well
		as where whole workspace including the final result will be saved.    

		Create a new directory or use an existing one.
		```
		mkdir -p /home/myuser/DockerDisk
		```
	    *It is important that you are the owner of the directory.*
	  
	    For the rest of the current instruction we'll assume the workdir chosen was
	    `/home/myuser/DockerDisk`.

	* **Windows/Mac**
		On Windows or Mac a workdir isn't needed. Instead the volume called *myvolume*
		will be used (see links below).

* **The docker command**

	To run a container use the following command:
	```
	docker run --rm -it -v /home/myuser/DockerDisk/:/workdir variscite/varsomam33-yocto --workdir=/workdir
	```
	For the first time will take time for download all the necessary components from the Docker Hub.
		
		You should see output similar to the following:
	```
	Unable to find image 'variscite/varsomam33-yocto:latest' locally
	latest: Pulling from variscite/varsomam33-yocto
	fe703b657a32: Pull complete 
	f9df1fafd224: Pull complete 
	a645a4b887f9: Pull complete 
	57db7fe0b522: Pull complete 
	27a19c39006d: Pull complete 
	cb601c621770: Pull complete 
	5d4ba7b3b275: Pull complete 
	d74cf9a7accf: Pull complete 
	1a44a3454965: Pull complete 
	3742460500a9: Pull complete 
	e1aa3f09d39d: Pull complete 
	c50df9fde8d9: Pull complete 
	3ddcaf11ac45: Pull complete 
	c9d07c3f93cf: Pull complete 
	7ef65c5ab534: Pull complete 
	e06ff3410d58: Pull complete 
	94481ceeab66: Pull complete 
	8f1ba2319a67: Pull complete 
	e37c89448672: Pull complete 
	Digest: sha256:771615f810cc2c2627a7522cda929db737bdb421a8081af1113ad35258f2c5d1
	Status: Downloaded newer image for variscite/varsomam33-yocto:latest
	pokyuser@37b601ca8d7b:/workdir$
	```

	The "pokyuser@37b601ca8d7b" means you are in the docker console under user with
	name pokyuser. This user has all required rights. 
	For the rest of section we'll assume commands must be executed in the docker console.

* **Install and setup Yocto for VAR-SOM-AM33**

	In the launched docker can be used for the different Yocto systems but is
	tuned for the Yocto (Krogoth) of VAR-SOM-AM33 by default. To install the
	default Yocto version use the following command:
	```
	/workdir$ install-yocto.sh
	```

	Once the script has been done the Yocto is installed and tisdk folder is
	available in the workdir. You should see tail of output like the following:

	```
	################################################################################
	A setenv file has been created for you in the conf directory.  Please verify
	The contents of this file.  Once you have verified the contents please source
	this file to configure your environment for building:

		. conf/setenv

	You can then start building using the bitbake command.  You will likely want
	to set the MACHINE option if you have not done so in your local.conf file.

	For example:
	    MACHINE=xxxxx bitbake <target>

	Common targets are:
	    core-image-minimal
	    core-image-sato
	    meta-toolchain
	    meta-toolchain-sdk
	    adt-installer
	    meta-ide-support
	pokyuser@37b601ca8d7b:/workdir$
	```

	It means the system ready to build target's firmware images.

* **Run building target's firmware images**
	After installing Yocto the building machines will be available.
	To start building use following commands in the docker container command line:

	Switch to the build directory 
	```
	/workdir$ cd tisdk/build
	```

	Set environment variables
	```
	/workdir/tisdk/build$ . conf/setenv
	```

	Run building
	```
	/workdir/tisdk/build$ MACHINE=varsomam33c bitbake core-image-minimal
	```

	After the build is complete, results will be located in:
	/workdir/tisdk/build/arago-tmp-external-linaro-toolchain/deploy/images/

	Where workdir is /home/myuser/DockerDisk in the host (not docker) OS. 

	After the building you may exit from docker console using command:
	```
	/workdir/tisdk/build$ exit
	```

	Let's discuss the options:
	The building command has format:
	```
	MACHINE=[platform name] bitbake [image name]
	```
	The list of available platforms name (machines) is described in the top of document [Machines
	Description].

	Image name is a set of recipes that provides the target's firmware image with a specific set of
	tools.
	There are a lot of images that come with the Yocto Project and with additional layers.
	Here we will describe a few:
	
	- **core-image-minimal**: The minimal recipe provides an image with the least number of packages to
	be a bootable image for a given platform (MACHINE) from a stock Yocto Project distribution. It
	is not necessarily the smallest image that can be created, as many size reductions can be made
	with kernel changes, etc. When first starting a project, this is the fastest complete build, and
	it is also a good place to start to create a custom image.
	- **tisdk-rootfs-image**: This is the complete filesystem image, that contains standard Linux
	commands and features. This also contains the TI component libraries, binaries and out of box
	examples.

### Create a bootable SD-Card
The results of building have a wic file. It is an image of bootable SD-Card.
Insert 4G+ SD-Card into your host OS and umount its partitions if they are automounted.
Copy the wic file with the name of built image to the device file of SD-Card using following command
as example in the host OS (not docker):
```
$cd ~/DockerDisk/tisdk/build/arago-tmp-external-linaro-toolchain/deploy/images/varsomam33c
$ cp core-image-minimal-varsomam33c.wic /dev/mmcblk0
```
*administrator rights are required (use sudo for example)*

### Flash firmware to NAND
There are a few ways to flash NAND. The easiest one is to start OS from previously prepared SD-Card
and via RS232 or SSH terminal flash using following command:
```
$ nand-recovery.sh
```
You've got to remember that VAR-SOM_AM33 has 3 variants of NAND - 126, 256 and 512KiB of erase
block. It should be noted that the firmwares of that options are not mutually compatible.
There are machines for each option:
- varsomam33c - 126 KiB
- varsomam33cv1 - 512 Kib
- varsoman33cv2 - 256 Rib

*If a SOM is flashed by the wrong version of the firmware then nand erase chip must be implemented
in Uboot menu.*

### Links:
* VAR-SOM-AM33 Yocto Krogoth documentation - http://variwiki.com/index.php?title=VAR-SOM-AM33_Yocto_Krogoth
* Windows/Mac docker setup instructions - https://github.com/crops/docker-win-mac-docs/wiki




