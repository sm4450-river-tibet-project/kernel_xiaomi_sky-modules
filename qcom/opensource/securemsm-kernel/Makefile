M=$(PWD)
SSG_MODULE_ROOT=$(KERNEL_SRC)/$(M)
ifeq ($(TARGET_MACHINE), pebble)
    SSG_MODULE_ROOT=$(M)
endif
INC=-I/$(M)/linux/*
KBUILD_OPTIONS+=SSG_MODULE_ROOT=$(SSG_MODULE_ROOT)
KBUILD_OPTIONS+=CONFIG_DISABLE_TEST_MODULES=y

all: modules
# `all` needs a recipe: without one GNU make falls back to the `%:`
# catch-all below and forwards the literal goal `all` to kbuild, which
# then tries to build the in-tree `Image` target.
	@:

clean:
	rm -f *.cmd *.d *.mod *.o *.ko *.mod.c *.mod.o Module.symvers modules.order

%:
	$(MAKE) -C $(KERNEL_SRC) M=$(M) $(INC) $@ $(KBUILD_OPTIONS)
