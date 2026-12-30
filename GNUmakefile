# eucalypt-distro
#
# Top-level orchestration for the eucalypt OS.
#
# Pipeline: tools (cross-compiler) -> mlibc (C library, cross-compiled)
#           -> userland binaries -> kernel -> initramfs -> ISO.
#
#   make          build everything up to the bootable ISO
#   make run      build everything, then boot the ISO in QEMU
#   make sync     pull the newest commits in all submodules, then build
#   make clean    remove build artifacts
#   make distclean remove build artifacts, toolchain and mlibc staging

.DEFAULT_GOAL := all

ifeq ($(shell id -u),0)
$(error Do not run make as root; use your regular user so build files remain writable)
endif

ROOT := $(CURDIR)

TOOLS_DIR   := tools
CROSS       := x86_64-eucalypt-elf
CROSS_PREFIX := $(ROOT)/$(TOOLS_DIR)/cross/bin
GCC         := $(CROSS_PREFIX)/$(CROSS)-gcc
STRIP       := $(CROSS_PREFIX)/$(CROSS)-strip

MLIBC_SRC   := eucalypt-mlibc
MLIBC_BUILD := $(MLIBC_SRC)/build
MLIBC_STAGE := $(MLIBC_BUILD)/install/src
MLIBC_INSTALL := $(abspath $(MLIBC_STAGE))/usr/local
MLIBC_INC   := $(MLIBC_INSTALL)/include
MLIBC_LIB   := $(MLIBC_INSTALL)/lib

# Kept for parity: some makefiles expect an `mlibc` wrapper name.
MLIBC_LINK  := mlibc

USERLAND_DIR  := eucalypt-userland
USERLAND_SRC  := $(USERLAND_DIR)/src
USERLAND_BIN  := build/userland/bin

# Build Nano-X applications and their shared server against the Eucalypt toolchain.
MICROWINDOWS_SRC := microwindows/src
MICROWINDOWS_CONFIG := config/microwindows.config
MICROWINDOWS_BUILD := build/microwindows
MICROWINDOWS_OUT := $(MICROWINDOWS_BUILD)/bin/tmterm
MICROWINDOWS_SERVER := $(MICROWINDOWS_BUILD)/bin/nano-X
MICROWINDOWS_LAUNCHER := $(MICROWINDOWS_BUILD)/bin/nxstart
MICROWINDOWS_GAME_NAMES := nxeyes nxroach nxtetris nxmine nxslider nxworld nxtux
MICROWINDOWS_GAME_BINS := $(addprefix $(MICROWINDOWS_BUILD)/bin/,$(MICROWINDOWS_GAME_NAMES))
MICROWINDOWS_APP_NAMES := nxclock nxcalc demo-aafont demo-hello nxkbd nxmag
MICROWINDOWS_APP_BINS := $(addprefix $(MICROWINDOWS_BUILD)/bin/,$(MICROWINDOWS_APP_NAMES))
MICROWINDOWS_ASSETS := $(addprefix $(MICROWINDOWS_BUILD)/bin/,nxslider.bmp nxworld.map tux.gif)
MICROWINDOWS_BUILD_NAMES := \
	nano-X demo-arc demo-blit demo-composite demo-monobitmap demo-dash \
	demo-polygon demo-region demo-tilestipple demo-grabkey demo-ttfont \
	demo-font demo-aafont demo-hello nxeyes nxroach nxtetris nxmine \
	nxslider nxworld nxtux nxmag nxcalc nxclock nxview nxlsclients nxev \
	nxcal nxsetportrait show-font show-ppm screenshot-ppm nxlaunch \
	nxsaver nxstart nxkbd nxterm tmterm
MICROWINDOWS_SOURCES := $(shell find $(MICROWINDOWS_SRC)/drivers \
	$(MICROWINDOWS_SRC)/engine $(MICROWINDOWS_SRC)/fonts \
	$(MICROWINDOWS_SRC)/images $(MICROWINDOWS_SRC)/include \
	$(MICROWINDOWS_SRC)/nanox $(MICROWINDOWS_SRC)/demos/nanox \
	-type f \( -name '*.c' -o -name '*.cpp' -o -name '*.h' \
		-o -name 'Makefile' -o -name '*.rules' \) -print)
MICROWINDOWS_CFLAGS := -O2 -ffreestanding -fno-stack-protector -fno-stack-check \
	-fno-asynchronous-unwind-tables -mno-red-zone -m64 -mcmodel=small \
	-D_DEFAULT_SOURCE -I$(MLIBC_INC) \
	-I$(abspath $(MLIBC_SRC)/options/glibc/include) \
	-DMW_EUCALYPT \
	-DBIN_NANOX=\\\"/ram/bin/nano-X\\\"
MICROWINDOWS_CXXFLAGS := $(MICROWINDOWS_CFLAGS) -fno-exceptions -fno-rtti
MICROWINDOWS_LDLIBS := $(MLIBC_LIB)/crt1.o \
	$(shell $(GCC) -print-file-name=crtbegin.o) \
	$(MLIBC_LIB)/libc.a $(MLIBC_LIB)/libssp_nonshared.a \
	$(MLIBC_LIB)/libssp.a $(MLIBC_LIB)/libpthread.a $(MLIBC_LIB)/libm.a \
	$(MLIBC_LIB)/libutil.a $(shell $(GCC) -print-file-name=crtend.o) \
	-T$(abspath $(USERLAND_SRC)/linker.ld)
MICROWINDOWS_FLAGS := MW_DIR_SRC=$(abspath $(MICROWINDOWS_SRC)) \
                      MW_DIR_BIN=$(abspath $(MICROWINDOWS_BUILD)/bin) \
                      MW_DIR_LIB=$(abspath $(MICROWINDOWS_BUILD)/lib) \
                      MW_DIR_OBJ=$(abspath $(MICROWINDOWS_BUILD)/obj) \
                      CONFIG=$(abspath $(MICROWINDOWS_CONFIG)) \
                      NATIVETOOLSPREFIX=$(CROSS_PREFIX)/$(CROSS)- \
                      MLIBC_INC=$(MLIBC_INC) MLIBC_LIB=$(MLIBC_LIB) \
                      CFLAGS="$(MICROWINDOWS_CFLAGS)" \
                      CXXFLAGS="$(MICROWINDOWS_CXXFLAGS)" \
                      LDFLAGS="-nostdlib -static -L$(MLIBC_LIB) -z max-page-size=0x1000 -z noexecstack" \
                      LDLIBS="$(MICROWINDOWS_LDLIBS)"

KERNEL_DIR   := Eucalypt-Kernel
KERNEL_ARCH  := x86_64
KERNEL_BIN   := $(KERNEL_DIR)/kernel/bin-$(KERNEL_ARCH)/kernel
LIMINE_BIN   := $(KERNEL_DIR)/limine-binary/limine
OVMF         := $(KERNEL_DIR)/edk2-ovmf-bins/ovmf-code-$(KERNEL_ARCH).fd

INITRAMFS    := build/initramfs
LIMINE_CONF  := build/limine.conf
ISO_ROOT     := build/iso_root
ISO          := build/eucalypt.iso

JOBS := $(shell nproc 2>/dev/null || echo 1)

# ------- userland ----------

CFLAGS  := -O2 -ffreestanding -fno-stack-protector -fno-stack-check \
           -fno-asynchronous-unwind-tables -mno-red-zone -m64 -mcmodel=small \
           -Wall -Wextra
LDFLAGS := -nostdlib -static -z max-page-size=0x1000 -z noexecstack

LIBS := $(MLIBC_LIB)/libc.a $(MLIBC_LIB)/libssp_nonshared.a \
        $(MLIBC_LIB)/libssp.a $(MLIBC_LIB)/libpthread.a \
        $(MLIBC_LIB)/libm.a $(MLIBC_LIB)/libutil.a

USERLAND_SRCS := $(filter-out $(USERLAND_SRC)/dso_stub.c,$(wildcard $(USERLAND_SRC)/*.c))
USERLAND_BINS := $(patsubst $(USERLAND_SRC)/%.c,$(USERLAND_BIN)/%,$(USERLAND_SRCS))

.PHONY: all run sync update clean distclean tools mlibc userland microwindows kernel

all: $(ISO)

run: $(ISO) $(OVMF)
	qemu-system-x86_64 \
		-M q35,i8042=on \
		-drive if=pflash,unit=0,format=raw,file=$(OVMF),readonly=on \
		-cdrom $(ISO) \
		-display sdl,show-cursor=off \
		-m 2G -device isa-debugcon,chardev=debug \
		-chardev stdio,id=debug

# Pull new commits from every submodule's remote, then build.
sync update:
	git submodule sync --recursive
	git submodule update --init --recursive
	git submodule update --recursive --remote
	$(MAKE) all

# ------- userland bins ----------

userland: $(USERLAND_BINS)

$(USERLAND_BIN)/%: $(USERLAND_SRC)/%.c $(USERLAND_SRC)/linker.ld $(MLIBC_LIB)/libc.a
	@mkdir -p $(dir $@)
	$(GCC) $(CFLAGS) -I$(MLIBC_INC) -c $< -o $@.o
	$(GCC) $(LDFLAGS) -T $(USERLAND_SRC)/linker.ld \
		$(MLIBC_LIB)/crt1.o $(shell $(GCC) -print-file-name=crtbegin.o) $@.o \
		$(LIBS) $(shell $(GCC) -print-file-name=crtend.o) \
		-o $@
	$(STRIP) --strip-debug $@
	rm -f $@.o

# ------- MicroWindows ----------

microwindows: $(MICROWINDOWS_OUT)

$(MICROWINDOWS_OUT): GNUmakefile $(LIBS) $(MLIBC_LIB)/crt1.o \
                     $(USERLAND_SRC)/linker.ld \
                     $(MICROWINDOWS_SRC)/Makefile \
                     $(MICROWINDOWS_SRC)/Makefile.rules \
                     $(MICROWINDOWS_SRC)/Path.rules \
                     $(MICROWINDOWS_SRC)/Arch.rules \
                     $(MICROWINDOWS_CONFIG) \
                     $(MICROWINDOWS_SRC)/Configs/config.linux-fb \
                     $(MICROWINDOWS_SRC)/images/demos/nanox/nxslider.bmp \
                     $(MICROWINDOWS_SRC)/images/demos/nanox/nxworld.map \
                     $(MICROWINDOWS_SRC)/images/demos/nanox/tux.gif \
                     $(MICROWINDOWS_SOURCES)
	mkdir -p $(MICROWINDOWS_BUILD)/bin $(MICROWINDOWS_BUILD)/lib $(MICROWINDOWS_BUILD)/obj
	$(MAKE) -C $(MICROWINDOWS_SRC) $(MICROWINDOWS_FLAGS) default
	rm -f $(addprefix $(MICROWINDOWS_BUILD)/bin/,$(MICROWINDOWS_BUILD_NAMES)) \
		$(MICROWINDOWS_BUILD)/obj/demos/nanox/*.o
	$(MAKE) -j1 -C $(MICROWINDOWS_SRC)/nanox $(MICROWINDOWS_FLAGS) all
	$(MAKE) -j1 -C $(MICROWINDOWS_SRC)/demos/nanox $(MICROWINDOWS_FLAGS) all
	$(STRIP) --strip-debug $(addprefix $(MICROWINDOWS_BUILD)/bin/,$(MICROWINDOWS_BUILD_NAMES))

$(MICROWINDOWS_SERVER): $(MICROWINDOWS_OUT)
	@test -x "$@" || $(MAKE) -j1 -C $(MICROWINDOWS_SRC)/nanox \
		$(MICROWINDOWS_FLAGS) $(abspath $@)

$(MICROWINDOWS_GAME_BINS) $(MICROWINDOWS_APP_BINS): $(MICROWINDOWS_OUT)
	@test -x "$@" || $(MAKE) -j1 -C $(MICROWINDOWS_SRC)/demos/nanox \
		$(MICROWINDOWS_FLAGS) $(abspath $@)

$(MICROWINDOWS_ASSETS): $(MICROWINDOWS_OUT)
	@test -f "$@" || { echo "Missing Nano-X asset: $@" >&2; exit 1; }

# Stage mlibc's libraries and CRT startup objects for programs such as TCC.
USERLAND_CRT1 := $(USERLAND_DIR)/src/usr/lib/crt1.o
$(USERLAND_CRT1): $(MLIBC_LIB)/libc.a $(USERLAND_DIR)/GNUmakefile
	PATH="$(CROSS_PREFIX):$$PATH" $(MAKE) -C $(USERLAND_DIR) usr \
		MLIBC=$(MLIBC_INSTALL)

# ------- in-guest TCC runtime ----------

# The prebuilt /ram/usr/bin/tcc (TCC 0.9.27) looks for its runtime archive at
# /ram/usr/lib/tcc/libtcc1.a. Build that archive from the matching upstream
# sources with the eucalypt cross compiler so TCC can link programs in-guest.
TCC_VERSION := 0.9.27
TCC_RELEASE := 0_9_27
TCC_SRC     := build/tcc-$(TCC_VERSION)
TCC_LIBTCC1 := $(TCC_SRC)/libtcc1.a
TCC_URL     := https://codeload.github.com/TinyCC/tinycc/tar.gz/refs/tags/release_$(TCC_RELEASE)

$(TCC_SRC)/libtcc1.c:
	@set -eu; \
	mkdir -p $(TCC_SRC); \
	tmp=$$(mktemp -d); \
	trap 'rm -rf "$$tmp"' EXIT; \
	curl -fLsS $(TCC_URL) -o "$$tmp/tcc.tar.gz"; \
	tar -xzf "$$tmp/tcc.tar.gz" -C $(TCC_SRC) --strip-components=2 \
		tinycc-release_$(TCC_RELEASE)/lib/libtcc1.c \
		tinycc-release_$(TCC_RELEASE)/lib/va_list.c \
		tinycc-release_$(TCC_RELEASE)/lib/alloca86_64.S \
		tinycc-release_$(TCC_RELEASE)/lib/alloca86_64-bt.S

$(TCC_LIBTCC1): $(TCC_SRC)/libtcc1.c $(TCC_SRC)/va_list.c \
                $(TCC_SRC)/alloca86_64.S $(TCC_SRC)/alloca86_64-bt.S \
                $(MLIBC_LIB)/libc.a
	@set -eu; \
	cd $(TCC_SRC); \
	for f in libtcc1.c va_list.c; do \
		$(GCC) $(CFLAGS) -I$(MLIBC_INC) -c $$f -o $${f%.c}.o; \
	done; \
	for f in alloca86_64.S alloca86_64-bt.S; do \
		$(GCC) -Wa,--noexecstack -c $$f -o $${f%.S}.o; \
	done; \
	$(CROSS_PREFIX)/$(CROSS)-ar rcs libtcc1.a \
		libtcc1.o va_list.o alloca86_64.o alloca86_64-bt.o

# ------- initramfs ----------

# POSIX ustar archive (what kernel/src/fs/ustar.c parses) of the userland
# binaries, served to the kernel as its first Limine module. The kernel
# mounts it at /ram and execs /ram/bin/init.
$(INITRAMFS): GNUmakefile $(USERLAND_BINS) $(USERLAND_CRT1) $(MICROWINDOWS_OUT) \
              $(MICROWINDOWS_SERVER) \
              $(MICROWINDOWS_LAUNCHER) \
              $(MICROWINDOWS_GAME_BINS) $(MICROWINDOWS_APP_BINS) \
              $(MICROWINDOWS_ASSETS) $(TCC_LIBTCC1)
	rm -rf build/initramfs_root
	mkdir -p build/initramfs_root/bin
	cp $(USERLAND_BINS) build/initramfs_root/bin/
	cp $(MICROWINDOWS_OUT) build/initramfs_root/bin/tmterm
	cp $(MICROWINDOWS_SERVER) build/initramfs_root/bin/nano-X
	cp $(MICROWINDOWS_LAUNCHER) build/initramfs_root/bin/nxstart
	cp $(MICROWINDOWS_GAME_BINS) $(MICROWINDOWS_APP_BINS) build/initramfs_root/bin/
	mkdir -p build/initramfs_root/images/demos/nanox
	cp $(MICROWINDOWS_BUILD)/bin/nxslider.bmp build/initramfs_root/bin/
	cp $(MICROWINDOWS_BUILD)/bin/nxworld.map $(MICROWINDOWS_BUILD)/bin/tux.gif \
		build/initramfs_root/images/demos/nanox/
	if [ -d $(USERLAND_DIR)/src/usr ]; then \
		mkdir -p build/initramfs_root/usr; \
		cp -r $(USERLAND_DIR)/src/usr/. build/initramfs_root/usr/; \
		mkdir -p build/initramfs_root/usr/lib build/initramfs_root/usr/lib/tcc; \
		cp $(MLIBC_LIB)/crt1.o $(MLIBC_LIB)/libc.a $(MLIBC_LIB)/libm.a $(MLIBC_LIB)/libpthread.a $(MLIBC_LIB)/libutil.a $(MLIBC_LIB)/libssp.a $(MLIBC_LIB)/libssp_nonshared.a $(MLIBC_LIB)/libdl.a $(MLIBC_LIB)/libresolv.a $(MLIBC_LIB)/librt.a build/initramfs_root/usr/lib/; \
		cp $(TCC_LIBTCC1) build/initramfs_root/usr/lib/tcc/libtcc1.a; \
	fi
	tar --format=ustar -C build/initramfs_root -cf $@ .
	rm -rf build/initramfs_root

# ------- kernel + ISO ----------

# The kernel consumes userland via a Limine module (initramfs), but its own
# GNUmakefile's iso target does not add modules. Assemble the ISO here.
$(LIMINE_CONF): config/limine.conf
	@mkdir -p $(dir $@)
	cp $< $@

# kernel/GNUmakefile requires cloned deps (git-ignored in the submodule) but
# the kernel repo no longer ships its get-deps script; mirror it here.
KERNEL_DEPS  := $(KERNEL_DIR)/kernel/.deps-obtained
FREESTANDING_HDRS := $(KERNEL_DIR)/kernel/freestanding-c-hdrs
CC_RUNTIME        := $(KERNEL_DIR)/kernel/cc-runtime
LIMINE_PROTOCOL   := $(KERNEL_DIR)/kernel/limine-protocol

$(KERNEL_DEPS): $(FREESTANDING_HDRS) $(CC_RUNTIME) $(LIMINE_PROTOCOL)
	touch $@

$(FREESTANDING_HDRS):
	git clone https://github.com/osdev0/freestanding-c-hdrs.git $@
	git -C $@ checkout 38fed4e1e3365733ddbfa03b0a28936243ad31e9

$(CC_RUNTIME):
	git clone https://github.com/osdev0/cc-runtime.git $@
	git -C $@ checkout dae79833b57a01b9fd3e359ee31def69f5ae899b

$(LIMINE_PROTOCOL):
	git clone https://github.com/Limine-Bootloader/limine-protocol.git $@
	git -C $@ checkout 80ef54bed402b8c0b672a707c1df4c532f3428ad

$(KERNEL_BIN): $(KERNEL_DEPS)
	$(MAKE) -C $(KERNEL_DIR) kernel

$(LIMINE_BIN):
	$(MAKE) -C $(KERNEL_DIR) limine-binary/limine

$(OVMF):
	$(MAKE) -C $(KERNEL_DIR) edk2-ovmf-bins

kernel: $(KERNEL_BIN)

$(ISO): $(KERNEL_BIN) $(LIMINE_BIN) $(INITRAMFS) $(LIMINE_CONF)
	rm -rf $(ISO_ROOT)
	mkdir -p $(ISO_ROOT)/boot/limine $(ISO_ROOT)/EFI/BOOT
	cp $(KERNEL_BIN) $(ISO_ROOT)/boot/kernel
	cp $(INITRAMFS) $(ISO_ROOT)/boot/initramfs
	cp $(LIMINE_CONF) $(ISO_ROOT)/boot/limine/limine.conf
	cp $(KERNEL_DIR)/limine-binary/limine-bios.sys \
	   $(KERNEL_DIR)/limine-binary/limine-bios-cd.bin \
	   $(KERNEL_DIR)/limine-binary/limine-uefi-cd.bin $(ISO_ROOT)/boot/limine/
	cp $(KERNEL_DIR)/limine-binary/BOOTX64.EFI \
	   $(KERNEL_DIR)/limine-binary/BOOTIA32.EFI $(ISO_ROOT)/EFI/BOOT/
	rm -f $@
	xorriso -as mkisofs -R -r -J -b boot/limine/limine-bios-cd.bin \
		-no-emul-boot -boot-load-size 4 -boot-info-table -hfsplus \
		-apm-block-size 2048 --efi-boot boot/limine/limine-uefi-cd.bin \
		-efi-boot-part --efi-boot-image --protective-msdos-label \
		$(ISO_ROOT) -o $@
	$(LIMINE_BIN) bios-install $@
	rm -rf $(ISO_ROOT)

# ------- mlibc + toolchain ----------

mlibc: $(MLIBC_LIB)/libc.a

# mlibc's sysdeps/eucalypt/include/abi/*.h symlinks target ../../../../../kernel/...
# i.e. a `kernel` directory alongside the `mlibc` directory. In this distro the
# kernel lives in Eucalypt-Kernel/kernel, so provide that compatibility symlink.
KERNEL_LINK := kernel

$(KERNEL_LINK):
	ln -sfn $(KERNEL_DIR)/kernel $@

$(MLIBC_LIB)/libc.a: $(MLIBC_BUILD)/build.ninja $(KERNEL_LINK) \
                     $(MLIBC_SRC)/sysdeps/eucalypt/sysdeps.cpp \
                     $(MLIBC_SRC)/sysdeps/eucalypt/include/mlibc/sysdeps.hpp
	ln -sfn $(MLIBC_SRC) $(MLIBC_LINK)
	PATH="$(CROSS_PREFIX):$$PATH" meson compile -C $(MLIBC_BUILD)
	meson install -C $(MLIBC_BUILD) --destdir=$(abspath $(MLIBC_STAGE))

$(MLIBC_BUILD)/build.ninja: tools $(KERNEL_LINK)
	ln -sfn $(MLIBC_SRC) $(MLIBC_LINK)
	PATH="$(CROSS_PREFIX):$$PATH" meson setup $(MLIBC_BUILD) $(MLIBC_SRC) \
		--cross-file $(MLIBC_SRC)/crossfile \
		-Dbuildtype=release \
		-Ddefault_library=static \
		-Duse_freestnd_hdrs=enabled

# GCC's generated match/insn translation units can use ~1 GiB each, so cap
# toolchain parallelism on low-memory hosts (override with TOOLS_JOBS=N).
TOOLS_JOBS ?= 2

tools: $(TOOLS_DIR)/gcc-14.1.0/mpfr $(BINUTILS_SYSROFF)
	$(MAKE) -C $(TOOLS_DIR) JOBS=$(TOOLS_JOBS)

# GCC 14 ships no bundled GMP/MPFR/MPC. Download them into the source tree
# (like GCC's own `download_prerequisites` helper) once, so `configure`
# picks them up without system dev packages.
$(TOOLS_DIR)/gcc-14.1.0/mpfr:
	cd $(TOOLS_DIR)/gcc-14.1.0 && ./contrib/download_prerequisites

# binutils/sysroff.info ships in the release tarball but is git-ignored in
# the tools submodule, so fresh checkouts are missing it and the binutils
# build fails on sysroff.h. Extract it from the official tarball when absent.
BINUTILS_SYSROFF := $(TOOLS_DIR)/binutils-2.42/binutils/sysroff.info
$(BINUTILS_SYSROFF):
	@set -eu; \
	tmp=$$(mktemp -d); \
	trap 'rm -rf "$$tmp"' EXIT; \
	curl -fLsS https://ftp.gnu.org/gnu/binutils/binutils-2.42.tar.xz -o "$$tmp/b.tar.xz"; \
	tar -xJf "$$tmp/b.tar.xz" -C "$$tmp" binutils-2.42/binutils/sysroff.info; \
	cp "$$tmp/binutils-2.42/binutils/sysroff.info" "$@"

# ------- cleanup ----------

clean:
	$(MAKE) -C $(TOOLS_DIR) clean
	rm -rf $(MLIBC_BUILD) $(MLIBC_LINK)
	rm -rf build
	$(MAKE) -C $(KERNEL_DIR) clean

distclean: clean
	$(MAKE) -C $(TOOLS_DIR) distclean
	rm -rf $(KERNEL_DIR)/iso_root $(KERNEL_DIR)/*.iso $(KERNEL_DIR)/*.hdd \
		$(KERNEL_DIR)/limine-binary $(KERNEL_DIR)/edk2-ovmf-bins