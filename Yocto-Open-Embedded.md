http://downloads.yoctoproject.org/releases/yocto/

## Build Info
To include /etc/build in your image, modify local.conf or layer.conf with

INHERIT += "image-buildinfo"

MAGE_BUILDINFO_VARS = "DISTRO DISTRO_VERSION MACHINE IMAGE_NAME USER".

https://mender.io/blog/build-info-yocto-2

