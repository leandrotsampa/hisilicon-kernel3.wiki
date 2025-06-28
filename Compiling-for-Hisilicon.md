## Set Environment
```shell
# Set Kernel Arch
export ARCH=arm

# Set Compiler
export CROSS_COMPILE=arm-linux-gnueabi-

# Enable Hisilicon
export CONFIG_MSP=y
```

## Set Config
```shell
make hi3798cv200_linux_defconfig
```

## Include DVB-HISI Driver
Make sure you run this command at the root of your Hisilicon kernel source folder:
```shell
git clone https://github.com/leandrotsampa/dvb-hisi drivers/msp/drv/dvb-hisi
```

## Compile
```shell
make uImage
```