# Building udiRoot on a Cray Machine

Building and installing on a Cray system requires that you install Shifter into the same path both on the mainframe as well as any external login servers you might have.

## CLE 5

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
1. Building kernel modules for a compute node from an internal login node (as root)

  ```bash
cd extras
./build_cray_kernel_modules.sh ari # by default it builds compute node packages
cd ${SHIFTER_INSTALL_DIR}          # this is an example, it needs to be located where udiRoot.conf specifies
mkdir -p kmod/$(uname -r |sed 's/ari_s/ari_c/g') # this is to make sure we generate the correct kernel version folder structure
cd kmod/$(uname -r |sed 's/ari_s/ari_c/g')
tar xf ${OLDPWD}/modules.tar
```
1. Optional: building kernel modules for an internal node (as root). This is only required if you wish to run shifter locally on an internal login node.

  ```bash
cd extras
./build_cray_kernel_modules.sh ari # by default it builds compute node packages
cd ${SHIFTER_INSTALL_DIR}          # this is an example, it needs to be located where udiRoot.conf specifies
mkdir -p kmod/$(uname -r) 
cd kmod/$(uname -r)
tar xf ${OLDPWD}/modules.tar
```

### Enabling the ```/etc/init.d/shifter_prep``` on the compute nodes
This script generates the proper loop devices on the compute nodes needed to create multiple containers per node. Make sure it exists on the compute nodes, it's executable and it's started at boot time. 

### Configuring udiRoot on the Cray
1. Set the ```etc_files/passwd```, ```etc_files/group``` and ```etc_files/nsswitch.conf``` base files:

   ```bash
cp etc_files/nsswitch.conf ${SHIFTER_INSTALL_DIR}/etc_files 
```
1. Make sure your ```etc_files/group``` contains correct entries for groups, some LDAP implementations provide inconsistent data (i.e. your username is on groups A, B and C, but the groups file shows that your username only belongs to group C).
