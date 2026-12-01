BUILDSYS_ROOT   ?=$(abspath ../../)

# Define this current target directory.
BUILDSYS_TARGET_CONF := $(abspath $(PWD))

TARGET:=$(shell basename $(BUILDSYS_TARGET_CONF))

# Pull in the main makefile for packages
include $(BUILDSYS_ROOT)/build-common/Makefile

-include packages/*

dtb: linux-dtbs

all: dtb overlays linux

$(eval $(call fram,debix,debix@lab.linuxembedded.co.uk))

# dtbs need to copied to the correct place in the linux source
# and added to the makefile
# workround for lack of dtbo 
OVERLAYS= $(LINUX_BUILD)/arch/arm64/boot/dts/freescale
overlays:
	cp $(OVERLAYS)/imx8mp-isp0.dtbo .
	cp $(OVERLAYS)/imx8mp-isp1.dtbo .
	cp $(OVERLAYS)/imx8mp-debix-model-a-io-csi0-imx219.dtbo .

LINUX_DTBS+= imx8mp-isp0.dtbo imx8mp-isp1.dtbo imx8mp-debix-model-a-io-csi0-imx219.dtbo

tftp-debix: $(BOOTSCRIPT) $(LINUX_IMAGE) $(LINUX_DTBS) 