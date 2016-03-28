Welcome to the linux-mx6-3.14-h3d wiki!

### Branch

* master
 - Based on https://github.com/n-aizu/linux-linaro-stable-mx6/linux-linaro-lsk-v3.14-mx6-picam

### Compilation

    export ARCH=arm
    export CROSS_COMPILE=/usr/bin/arm-linux-gnueabihf-
    make imx_v7_cbi_hb_defconfig
    make zImage imx6q-cubox-i.dtb imx6dl-cubox-i.dtb imx6dl-hummingboard.dtb imx6q-hummingboard.dtb
    make modules
    make modules_install INSTALL_MOD_PATH=<install path of the modules>

### Reference

https://github.com/n-aizu/linux-linaro-stable-mx6/wiki


