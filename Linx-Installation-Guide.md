# Linx Introduction

## What is Linx?

Linx is a distributed communication protocol for message passing based interprocess communication. It is built to support both homogeneous and heterogeneous systems. It currently has support for Linux, Enea OSE and OSEck. 

### Layered Architecture
Linx has a layered architecture consisting of two layers, namely the RLNH layer and the Connection Manager layer. The RLNH layer corresponds to the session layer in the OSI model and implements IPC functions such as name name resolution of endpoints [\[1\]](http://linx.sourceforge.net/linxdoc/doc/linxprotocols/book-linx-protocols-html/index.html). The Connection Manager layer handles the link layer of the OSI model. There are several available connection managers for Linx which each provide support for various different communication media. 

## Installation

Linux Kernel 3.2 Patch


Installation on Ubuntu

Linx has been confirmed to compile and run on Ubuntu 12.04 with kernel version 3.2.0-55-generic. For Linux kernel version 3.2 you will have to download the LINX kernel patch. The patch is included in the linx4py source code.

To install the linux kernel required to run linx, run the following commands

```
sudo apt-get install linux-headers-3.2.0-55-generic
sudo apt-get install linux-image-3.2.0-55-generic
```

Change grub, so that the new kernel is started at system boot. Restart the computer when the new kernel has been installed.

### Installation on ubuntu
The following steps will install LINX on Ubuntu 12.04:
Download LINX v2.5.1 from http://sourceforge.net/projects/linx/
Unpack the source files and change into the linx-2.5.1 folder
Run the following commands in the folder:
```
patch -p1 < linx kernel 3.2.patch
./configure
make
cd net/linx
make
```
## Useful Links

You can download Linx at the following site:

http://sourceforge.net/projects/linx/

The Linx user guide provides the most detailed description on how to use and configure Linx. It might be too detailed for regular users, but is a useful reference when troubleshooting problems:

http://linx.sourceforge.net/linxdoc/doc/usersguide/UsersGuide_LINX_for_Linux.html

The Linx protocol book is a good reference for understanding the various components within Linx:

http://linx.sourceforge.net/linxdoc/doc/linxprotocols/book-linx-protocols-html/index.html