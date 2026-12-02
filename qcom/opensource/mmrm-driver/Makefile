KBUILD_OPTIONS+= MMRM_ROOT=$(KERNEL_SRC)/$(M)

all: modules
# `all` needs a recipe: without one GNU make falls back to the `%:`
# catch-all below and forwards the literal goal `all` to kbuild, which
# then tries to build the in-tree `Image` target.
	@:

modules:
	$(MAKE) -C $(KERNEL_SRC) M=$(M) modules $(KBUILD_OPTIONS)

modules_install:
	$(MAKE) INSTALL_MOD_STRIP=1 -C $(KERNEL_SRC) M=$(M) modules_install

%:
	$(MAKE) -C $(KERNEL_SRC) M=$(M) $@ $(KBUILD_OPTIONS)

clean:
	rm -f *.o *.ko *.mod.c *.mod.o *~ .*.cmd Module.symvers
	rm -rf .tmp_versions