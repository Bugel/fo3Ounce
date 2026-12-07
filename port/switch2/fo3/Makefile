#---------------------------------------------------------------------------------
# fo3.nro: Fallout 3 recompiled for the Switch 2. The lifted shards (out/recomp/recomp_NN.cpp, tools/recomp.py), the
# platform layer, host_posix.cpp in its __SWITCH__ form, host_window_switch2.cpp and the Vulkan renderer, linked with
# vkd3d-shader (tools/switch2/build_vkd3d.sh) and libounce/OunceVK. -O2 with link-time optimization across the 64
# shards; the LTO link runs 16 partitions in parallel and needs several GB of memory.
#
# Build in the toolchain container (shards are large: GCC needs ~1-2 GB per job, so keep -j modest):
#   sh tools/switch2/build.sh port/switch2/fo3 make -j8
# The game files are not inside the NRO: put fo3.nro next to Fallout3.exe and Data/ in sdmc:/switch/fo3/.
#---------------------------------------------------------------------------------
.SUFFIXES:

ifeq ($(strip $(DEVKITPRO)),)
$(error "Please set DEVKITPRO in your environment. export DEVKITPRO=<path to>/devkitpro")
endif

TOPDIR ?= $(CURDIR)
include $(DEVKITPRO)/libounce/switch2_rules

APP_TITLE	:=	Fallout 3 (native port)
APP_AUTHOR	:=	Buges85
APP_VERSION	:=	1.11
TARGET		:=	fo3
BUILD		:=	build
INCLUDES	:=

REPO	:=	$(abspath $(TOPDIR)/../../..)
RECOMP	:=	$(REPO)/out/recomp
PORTSRC	:=	$(REPO)/port/recomp
VKD3D	:=	$(REPO)/local/dl/vkd3d/switch2/vkd3d-1.19

SOURCES	:=	$(RECOMP) $(PORTSRC)
SHARDS	:=	$(notdir $(wildcard $(RECOMP)/recomp_[0-9][0-9].cpp))
PORT	:=	fnv_recomp_rt.cpp fnv_intrinsics.cpp pal_kernel.cpp fo3_memmgr.cpp pal_fs_std.cpp pal_com.cpp pal_user.cpp \
			pal_input.cpp pal_start.cpp pal_dsound.cpp pal_d3d9.cpp pal_d3dx.cpp pal_dshow.cpp pal_bink.cpp \
			guest_heap.cpp host_posix.cpp host_window_switch2.cpp renderer_vk.cpp

OPT		?=	-O2 -flto=16
EXTRA	?=
export TSO	?=	1
ARCH	:=	$(SWITCH2_CPU) -mtp=soft -fPIE
CFLAGS	:=	$(OPT) -ffunction-sections -fdata-sections $(ARCH) -w \
			-fno-strict-aliasing -fwrapv -fno-delete-null-pointer-checks \
			-DFNV_GUEST_BASE_RUNTIME -DFNV_HAVE_VORBIS -DFNV_HAVE_MPG123 -DFNV_HAVE_FFMPEG -DFNV_TSO_BUILD=$(TSO) $(EXTRA)
CFLAGS	+=	$(INCLUDE) -D__SWITCH__ -I$(PORTSRC) -I$(VKD3D)/include
CXXFLAGS	:= $(CFLAGS) -std=gnu++17
ASFLAGS	:=	$(ARCH)
LDFLAGS	=	-specs=$(DEVKITPRO)/libnx/switch.specs $(ARCH) $(OPT) -Wl,--gc-sections -Wl,-Map,$(notdir $*.map)
LIBS	:=	$(VKD3D)/.libs/libvkd3d-shader.a -lvulkan -lvorbisfile -lvorbis -logg -lmpg123 -lavformat -lavcodec -lswresample -lavutil -ldav1d -lbz2 -lz -lnx
LIBDIRS	:=	$(PORTLIBS) $(LIBNX)

ifneq ($(BUILD),$(notdir $(CURDIR)))
export OUTPUT	:=	$(CURDIR)/$(TARGET)
export TOPDIR	:=	$(CURDIR)
export VPATH	:=	$(SOURCES)
export DEPSDIR	:=	$(CURDIR)/$(BUILD)
export LD	:=	$(CXX)
export OFILES	:=	$(SHARDS:.cpp=.o) $(PORT:.cpp=.o)
export INCLUDE	:=	$(foreach dir,$(LIBDIRS),-I$(dir)/include) -I$(CURDIR)/$(BUILD)
export LIBPATHS	:=	$(foreach dir,$(LIBDIRS),-L$(dir)/lib)
export APP_ICON	:=	$(CURDIR)/icon.jpg
export NROFLAGS	+=	--icon=$(APP_ICON) --nacp=$(CURDIR)/$(TARGET).nacp

.PHONY: $(BUILD) clean all
all: $(BUILD)
$(BUILD):
	@[ -n "$(SHARDS)" ] || { echo "no lifted shards in $(RECOMP): run tools/recomp.py first"; exit 1; }
	@[ -d $@ ] || mkdir -p $@
	@$(MAKE) --no-print-directory -C $(BUILD) -f $(CURDIR)/Makefile
clean:
	@rm -fr $(BUILD) $(TARGET).nro $(TARGET).nacp $(TARGET).elf
else
DEPENDS	:=	$(OFILES:.o=.d)
all	:	$(OUTPUT).nro
$(OUTPUT).nro	:	$(OUTPUT).elf $(OUTPUT).nacp
$(OUTPUT).elf	:	$(OFILES)
-include $(DEPENDS)
# x86 store order for the game's own code (fnv_recomp.h FNV_TSO_STORES): its spinlocks release with plain stores, and
# without this the FNV port crashed after ~8 min on the Switch. `make TSO=0` builds without it.
ifeq ($(TSO),1)
recomp_%.o: CXXFLAGS += -DFNV_TSO_STORES
endif
endif
