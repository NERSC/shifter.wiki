# udiRoot.conf reference

udiRoot.conf is read by shifter and most other related shifter utilities within
the udiRoot component.  Unless udiRoot is built enabling particular options
udiRoot.conf must be owned by root, but readable by all users, or at least
all users you want accessing shifter.

## Configuration File Format
The file configuration format is a basic key=value, however space seperated 
strings can be used for multiple options. Multiple lines can be used if the
final character on the line is '\'.  Items cannot be quoted to allow spaces
within the configuration option.

## Configuration File Options

### udiMount (required)
Absolute path to where shifter should generate a mount point for its own use.
This path to this should be writable by root and should not be in use for 
other purposes.

Recommended value:  /var/udiMount

### loopMount (required)
Absolute path to where shifter should mount loop device filesystems.  This
path should be writable by root and should not be in use for other purposes.

Recommended value: /var/udiLoopMount

### imagePath (required)
Absolute path to where shifter can find images.  This path should be readable
by root.  This path should be visible by all nodes in the system.  It may be
possible to use some kind of rsyncing method to have this path be local on
all systems, but that may prove problematic if a user attempts to use an image
while it is being rsynced.  Recommend using GPFS or lustre or similar.

### udiRootPath (required)
Absolute path (can be a symlink) to where current version of udiRoot is
installed.  This path is used to find all needed shifter-specific utilities
(shifter, shifterimg, setupRoot, unsetupRoot, mount, etc).

Recommended value: /opt/shifter/default

sitePreMountHook
sitePostMountHook
optUdiImage
etcPath
allowLocalChroot (0 or 1)
autoLoadKernelModel (0 or 1)
mountUdiRootWritable (0 or 1)
maxGroupCount  (int)
modprobePath
insmodPath
cpPath
mvPath
chmodPath
rootfsType
gatewayTimeout
kmodBasePath
kmodCacheFile (deprecated)
siteFs
siteEnv
siteEnvAppend
siteEnvPrepend
imageGateway
batchType
system
nodeContextPrefix
