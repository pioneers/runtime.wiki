# Raspberry Pi Setup and Provisioning

This page will go over how to set up and provision the Raspberry Pi, or any other microprocessor that PiE is using. As long as the microprocessor is capable of running some distro of Linux that uses `apt-get` as the package manager (Raspbian, Ubuntu, Debian, and many others), this setup will apply.

When preparing a set of Raspberry Pi's to distribute to the students during competition, there are two distinct steps: setup and provisioning. *Setup* refers to getting Runtime working on a singular Raspberry Pi from a clean installation of the OS that will be used on the Raspberry Pi. *Provisioning* refers to copying the micro SD card of the fully setup Raspberry Pi onto many other Raspberry Pis, one for each team that will be participating in the competition, plus a few extra as backup and/or testing.

Setting up the Raspberry Pi generally involves the following steps:
1) Downloading the image of an appropriate OS
2) Flashing an 8 GB micro SD card with 