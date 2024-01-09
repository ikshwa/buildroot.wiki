Welcome to the buildroot wiki!
This repo  provides basic skeleton to build linux with buildroot.
It has used external device tree and buildroot path to build externally.

Make sure you have buildroot as per mk_test.sh path
`make -C ~/opt/buildroot-2020.02/ BR2_EXTERNAL=~/Projects/test O=~/Projects/test \
	BR2_DL_DIR=~/Projects/test/downloads test_defconfig`

To run it:
`./mk_test.sh`

This file create and set necessary variables to build extrnal device tree.

then make it.
`make`

To change run
`make menuconfig`

More custom packages and patches will be added later in to respective folder.

