he board defconfig file contains all options variable for buildroot to build the board.
It can be copied form .config file after running `make menuconfig`.
or use `make savedefconfig` to save the file at `buildroot/configs`.

More information

https://microchipdeveloper.com/xwiki/bin/view/software-tools/linux/buildroot-custom-project/



Based on this options buildroot will generate new image.