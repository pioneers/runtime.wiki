# Raspberry Pi Setup and Provisioning

This page will go over how to set up and provision the Raspberry Pi, or any other microprocessor that PiE is using. As long as the microprocessor is capable of running some distro of Linux that uses `apt-get` as the package manager (Raspbian, Ubuntu, Debian, and many others), this setup will apply.

When preparing a set of Raspberry Pi's to distribute to the students during competition, there are two distinct steps: setup and provisioning. **Setup** refers to getting Runtime working on a singular Raspberry Pi from a clean installation of the OS that will be used on the Raspberry Pi. **Provisioning** refers to copying the micro SD card of the fully setup Raspberry Pi onto many other Raspberry Pis, one for each team that will be participating in the competition, plus a few extra as backup and/or testing.

Setting up the Raspberry Pi (or any microprocessor) involves the following steps:
1) Downloading the image of an appropriate OS for the Raspberry Pi onto your computer
2) Flashing an 8 GB micro SD card with the image downloaded in step 1
3) Opening a terminal into the computer (with Raspberry Pi, this can be done immediately using `ssh`)
4) Installing Runtime's dependencies
5) Cloning the Runtime Github repo onto the Raspberry Pi
6) Building Runtime
7) Setting up `systemd` to start Runtime on boot

Provisioning the Raspberry Pi's involves the following steps:
1) Copying the contents of the micro SD card in an already-setup Raspberry Pi onto your computer (this requires 8 GB of space)
2) Flashing the contents of that micro SD card onto additional micro SD cards
3) Deleting and re-cloning the Runtime Github repo
4) Building Runtime
5) Performing any additional setup operations for a specific team, such as setting the team router network SSID and password