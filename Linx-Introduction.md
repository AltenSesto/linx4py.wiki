# Linx Introduction

## What is Linx?

Linx is a distributed communication protocol for message passing based interprocess communication. It is built to support both homogeneous and heterogeneous systems. It currently has support for Linux, Enea OSE and OSEck. 

### Layered Architecture
Linx has a layered architecture consisting of two layers, namely the RLNH layer and the Connection Manager layer. The RLNH layer corresponds to the session layer in the OSI model and implements IPC functions such as name name resolution of endpoints [\[1\]](http://linx.sourceforge.net/linxdoc/doc/linxprotocols/book-linx-protocols-html/index.html). The Connection Manager layer handles the link layer of the OSI model. There are several available connection managers for Linx which each provide support for various different communication media. 

## Useful Links

You can download Linx at the following site:

http://sourceforge.net/projects/linx/

The Linx user guide provides the most detailed description on how to use and configure Linx. It might be too detailed for regular users, but is a useful reference when troubleshooting problems:

http://linx.sourceforge.net/linxdoc/doc/usersguide/UsersGuide_LINX_for_Linux.html

The Linx protocol book is a good reference for understanding the various components within Linx:

http://linx.sourceforge.net/linxdoc/doc/linxprotocols/book-linx-protocols-html/index.html