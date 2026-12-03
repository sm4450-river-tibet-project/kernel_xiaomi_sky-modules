# SPDX-License-Identifier: GPL-2.0-only

# CONFIG_ARCH_PARROT was renamed to CONFIG_ARCH_RAVELIN; only the new name
# exists in this tree. Accept either.
ifneq ($(filter y,$(CONFIG_ARCH_PARROT) $(CONFIG_ARCH_RAVELIN)),)
include $(WLAN_PLATFORM_ROOT)/cnss_genl/parrot_gki_defconfig
endif

ccflags-y += -Wmissing-prototypes

ifeq ($(CONFIG_CNSS_OUT_OF_TREE),y)
ccflags-y += -I$(WLAN_PLATFORM_ROOT)/inc
endif

obj-$(CONFIG_CNSS_GENL) := cnss_nl.o
