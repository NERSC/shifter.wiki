# Building udiRoot on a Cray Machine

Building and installing on a Cray system requires that you install Shifter into the same path both on the mainframe as well as any external login servers you might have.

### Install Dependencies
1. Install json-c (including devel packages)
1. Install munge (including devel packages)
1. Install curl (including devel packages)

For newer builds (after 2016.06) the following is also required:

1. autoconf > 2.64
1. automake > 1.10.1

### Mainframe Build
1. Download latest release of shifter/udiRoot and copy to /rr/current/software on your boot node
1. Switch into xtopview
1. untar/decompress shifter tar
1. Descend to the udiRoot directory
1. ./configure --prefix=/opt/shifter/udiRoot/<release> --sysconfdir=/etc/opt/shifter/udiRoot --with-json-c=/path/to/json-c --with-libcurl --with-munge [--with-slurm]
1. make
1. make install
1. cd /opt/shifter/udiRoot
1. ln -s <release> default

### Building Needed "extras" on the Cray
1. Building kernel modules

### Configuring udiRoot on the Cray

