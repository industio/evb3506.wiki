# 1 Preface

LVGL is a popular free and open-source embedded graphics library that can draw beautiful UIs on MCUs, MPUs, and various screens. LVGL is fully open source and has no external dependencies except for some extended features, which makes porting it very simple. It can be used with any modern MCU or MPU and with any (RT)OS or bare-metal setup to drive e-paper, monochrome, OLED, or TFT displays, and even monitors. Therefore, UI interfaces can even be debugged on Windows and Linux. For some basic platform-independent UI debugging, repeatedly compiling and flashing firmware is very tedious. In this case, you can set up an environment on a PC for debugging, and then copy it to an embedded device for compilation and execution.

The main difference in LVGL configuration lies in the choice of rendering backend. Currently, DRM direct display output and SDL display output are available. The RK3506 platform currently has no GPU and cannot support SDL display output.

# 2 Configuring LVGL

## 2.1 Buildroot Configuration

The base configuration is saved at: `$sdk/buildroot/configs/rockchip_rk3506_defconfig`

```shell
# Buildroot related configuration

#include "base/base.config"
#include "chips/rk3506_arm.config"
#include "fs/vfat.config"
#include "wifibt/bt.config"
#include "wifibt/wireless.config"
#include "multimedia/audio.config"
#include "wifibt/bt.config"
#include "wifibt/wireless.config"
#include "lvgl/lvgl_rkadk.config"
#include "lvgl/rk_demo.config"
#include "fs/ntfs.config"
...
```

## 2.2 LVGL Configuration

The base configuration is saved at: `$sdk/buildroot/configs/rockchip/lvgl/v8`

```shell
$ ls buildroot/configs/rockchip/lvgl/v8
base.config  lvgl_drm.config  lvgl_rkadk.config  lvgl_sdl.config
```

# 3 lvgl_demo

## 3.1 Source Directory Structure

The source path is `<SDK>/app/lvgl_demo/`

```shell
$ tree -L 1
.
├── amp_monitor
├── cJSON			# cJSON source code
├── CMakeLists.txt
├── common
├── flexbus
├── gallery
├── lv_demo			# Basic example program, runs the official DEMO
├── lvgl8			# Uses lvgl8 by default
├── lvgl9
├── motor_demo
├── rk_demo			# RK display control DEMO, including smart home, home appliance display control, building intercom, system settings, etc.
├── sys				# Timestamps, trace debug, etc.
└── tools
```

## 3.2 rk_demo Code Description

The source path is `<SDK>/app/lvgl_demo/rk_demo`. It mainly serves as an example program demonstrating how to run the official DEMO. The following description omits some irrelevant code and only selects the code that needs attention.

```shell
static void lvgl_init(void)
{
/* Start of all LVGL applications */
    lv_port_init();
    ...
    check_scr();
}

...

int main(int argc, char **argv)
{
    signal(SIGINT, sigterm_handler);

    struct sched_param param;
    int max_priority;

    max_priority = sched_get_priority_max(SCHED_FIFO);

    param.sched_priority = max_priority;

    if (sched_setscheduler(0, SCHED_FIFO, &param) == -1)
    {
        perror("sched_setscheduler failed");
    }
/* Select the corresponding DEMO initialization according to the configuration and draw the corresponding UI */
#if ROCKIT_EN
    RK_MPI_SYS_Init();
#endif
#if WIFIBT_EN
    run_wifibt_server();
#endif
    lvgl_init();

    app_init();

    rk_demo_init();

    while (!quit)
    {
    /* Call the LVGL task handler; all LVGL events, drawing, display output, etc. are completed within this interface */
        lv_task_handler();
        usleep(100);
    }

#if ROCKIT_EN
    RK_MPI_SYS_Exit();
#endif

    return 0;
}
```

# 4 Source Compilation Instructions

After modifying the source code, delete the previous `lvgl_demo` before recompiling:

```shell
$ rm -rf <SDK>/buildroot/output/rockchip_rk3506/build/lvgl_demo/ -rf
```

Recompile buildroot:

```shell
$ ./build.sh buildroot
```

# 5 Demo Compilation Instructions

The LVGL demo is provided on Dorbox at path: `EVB3506/Linux/4. Software information/Demos/lvgl_demo.tar.gz`. The following describes the compilation and demo running methods.

## 5.1 Extract

```bash
$ tar -xf lvgl_demo.tar.gz
$ cd lvgl_demo/demo/lvgl_demo
```

## 5.2 Compile

### 5.2.1 Modify the Cross-Compilation Toolchain

```bash
$ cat Makefile 
#
# Makefile
#
#CC ?= gcc
CC = /home/rk3506/rk3506_linux-250211/rk3506_linux6.1/buildroot/output/rockchip_rk3506/host/bin/arm-buildroot-linux-gnueabihf-gcc
LVGL_DIR_NAME ?= lvgl
LVGL_DIR ?= ${shell pwd}
CFLAGS ?= -O3 -g0 -I$(LVGL_DIR)/ -Wall -Wshadow -Wundef -Wmissing-prototypes -Wno-discarded-qualifiers -Wall -Wextra -Wno-unused-function -Wno-error=strict-prototypes -Wpointer-arith -fno-strict-aliasing -Wno-error=cpp -Wuninitialized -Wmaybe-uninitialized -Wno-unused-parameter -Wno-missing-field-initializers -Wtype-limits -Wsizeof-pointer-memaccess -Wno-format-nonliteral -Wno-cast-qual -Wunreachable-code -Wno-switch-default -Wreturn-type -Wmultichar -Wformat-security -Wno-ignored-qualifiers -Wno-error=pedantic -Wno-sign-compare -Wno-error=missing-prototypes -Wdouble-promotion -Wclobbered -Wdeprecated -Wempty-body -Wtype-limits -Wshift-negative-value -Wstack-usage=2048 -Wno-unused-value -Wno-unused-parameter -Wno-missing-field-initializers -Wuninitialized -Wmaybe-uninitialized -Wall -Wextra -Wno-unused-parameter -Wno-missing-field-initializers -Wtype-limits -Wsizeof-pointer-memaccess -Wno-format-nonliteral -Wpointer-arith -Wno-cast-qual -Wmissing-prototypes -Wunreachable-code -Wno-switch-default -Wreturn-type -Wmultichar -Wno-discarded-qualifiers -Wformat-security -Wno-ignored-qualifiers -Wno-sign-compare
LDFLAGS ?= -lm
BIN = demo


#Collect the files to compile
MAINSRC = ./main.c

include $(LVGL_DIR)/lvgl/lvgl.mk
include $(LVGL_DIR)/lv_drivers/lv_drivers.mk

#CSRCS +=$(LVGL_DIR)/mouse_cursor_icon.c 

OBJEXT ?= .o

AOBJS = $(ASRCS:.S=$(OBJEXT))
COBJS = $(CSRCS:.c=$(OBJEXT))

MAINOBJ = $(MAINSRC:.c=$(OBJEXT))

SRCS = $(ASRCS) $(CSRCS) $(MAINSRC)
OBJS = $(AOBJS) $(COBJS)

## MAINOBJ -> OBJFILES

all: default

%.o: %.c
	@$(CC)  $(CFLAGS) -c $< -o $@
	@echo "CC $<"
    
default: $(AOBJS) $(COBJS) $(MAINOBJ)
	$(CC) -o $(BIN) $(MAINOBJ) $(AOBJS) $(COBJS) $(LDFLAGS)

clean: 
	rm -f $(BIN) $(AOBJS) $(COBJS) $(MAINOBJ)
```

**Note:** The parameter after `CC =` must be modified according to the actual path.

### 5.2.2 Modify the Demo

As shown below, in `main.c`, set the resolution displayed in the demo to correspond to the screen resolution.

![Image](https://github.com/industio/evb3506/blob/main/img/IDO-EVB3506-V1%20LVGL%20Application%20Development%20Manual/image01.png)

### 5.2.3 Compile

```bash
$ make
```

**Note:** Change the cross-compilation toolchain path according to the actual situation.

## 5.3 Run

Copy the compiled demo executable to the development board.

```bash
root@rk3506-buildroot:/# chmod a+x /demo
root@rk3506-buildroot:/# /demo
```

## 5.4 Auto-Start on Boot

### 5.4.1 Disable rk_demo

```bash
$ vi /etc/init.d/pre_init/S10lv_demo
#! /bin/sh
  
start() {
        set -a
        export LV_DRIVERS_SET_PLANE=CURSOR
        ulimit -n 1024
        set +a
        #rk_demo &
        sleep 1 # All processer help rk_demo output first UI.
}

case "$1" in
        start)
        start
        ;;
        *)
        echo "Usage: $0 {start}"
        exit 1
esac

exit $?
```

### 5.4.2 Set Auto-Start on Boot

```bash
$ vi /etc/init.d/pre_init/S10lv_demo
#! /bin/sh
  
start() {
        set -a
        export LV_DRIVERS_SET_PLANE=CURSOR
        ulimit -n 1024
        set +a
        #rk_demo &
        /usr/sbin/demo &
        sleep 1 # All processer help rk_demo output first UI.
}

case "$1" in
        start)
        start
        ;;
        *)
        echo "Usage: $0 {start}"
        exit 1
esac

exit $?
```

**Note:** `/usr/sbin/demo` is the LVGL demo. Users should modify it according to the actual path and name.

### 5.4.3 Result Display

![Image](https://github.com/industio/evb3506/blob/main/img/IDO-EVB3506-V1%20LVGL%20Application%20Development%20Manual/image02.png)