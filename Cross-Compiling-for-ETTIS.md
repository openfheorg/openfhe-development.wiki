# Note: this is an experimental feature 
One of our developers was working on on cross compilation to the ETTIS gnu radio system, but now is no longer with us. This feature is currently unsupported by the PALISADE group. 

Here are the instructions for cross compiling for ETTIS

# Download the shell script that installs the cross compiler.

`$ wget http://files.ettus.com/e3xx_images/e3xx-release-4/oecore-x86_64-armv7ahf-vfp-neon-toolchain-nodistro.0.sh`

# Execute this script.

This installed the SDK in /usr/local/oecore-x86_64

# Set up the environment.

`$ source  /usr/local/oecore-x86_64/environment-setup-armv7ahf-vfp-neon-oe-linux-gnueabi`

# Create a build directory

`$ cd ${your PALISADE source directory}
$ mkdir ettis
$ cd ettis`

# run CMake

Note you need the more recent vintage of CMake than is in the ettus toolchain

`$ /usr/bin/cmake ..`

# run make

`$ make`

# Use
Connect to the ettis device and scp the libraries and whatever demos you might want to run to the device.


The device is not big enough to store the entire build tree, so don't bother. Just copy the libs and the apps you want.


At the moment there's no install target, or at least I did not try one out, so on the ettus you need to set LD_LIBRARY_PATH to point to the libraries that you copied.