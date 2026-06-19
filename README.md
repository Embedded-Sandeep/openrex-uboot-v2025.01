# openrex_uboot_v2015_10
mx6q/dl/s/spl openrex u-boot v2025.01 

# Download repository
    git clone https://github.com/Embedded-Sandeep/openrex-uboot-v2025.01.git
    cd openrex-uboot-v2025.01 

# Install cross compiler
    apt-get install gcc-arm-linux-gnueabihf 

# Setup cross compiler
    export CROSS_COMPILE=arm-linux-gnueabihf-
    export ARCH=arm

# Build (imx6q)

    make distclean
    make mx6openrex_config
    make
    cp u-boot.imx /tftp/uboot-mx6openrex.imx 

# Build (imx6dl)
    TODO

# Build (imx6s)
    TODO
