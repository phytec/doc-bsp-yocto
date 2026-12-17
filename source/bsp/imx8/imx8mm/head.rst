.. Download links
.. |dlpage-bsp| replace:: our BSP
.. _dlpage-bsp: https://www.phytec.de/bsp-download/?bsp=BSP-Yocto-NXP-i.MX8MM-PD25.1.1
.. |dlpage-bsp-link| replace:: |dlpage-bsp|_
.. |dlpage-product| replace:: https://www.phytec.de/produkte/system-on-modules/phycore-imx-8m-mini/nano/#downloads
.. |dl-server| replace:: BSP downloads
.. _dl-server: https://download.phytec.de/Software/Linux/BSP-Yocto-i.MX8MM/
.. |dl-server-link| replace:: |dl-server|_
.. |dl-sdk| replace:: SDK downloads
.. _dl-sdk: https://download.phytec.de/Software/Linux/BSP-Yocto-i.MX8MM/BSP-Yocto-NXP-i.MX8MM-PD25.1.1/sdk/ampliphy-vendor/
.. |dl-sdk-link| replace:: |dl-sdk|_
.. |link-image| replace:: https://download.phytec.de/Software/Linux/BSP-Yocto-i.MX8MM/BSP-Yocto-NXP-i.MX8MM-PD25.1.1/images/ampliphy-vendor/phyboard-polis-imx8mm-5/phytec-qt6demo-image-phyboard-polis-imx8mm-5.rootfs.wic.xz
.. |link-partup-package| replace:: https://download.phytec.de/Software/Linux/BSP-Yocto-i.MX8MM/BSP-Yocto-NXP-i.MX8MM-PD25.1.1/images/ampliphy-vendor/phyboard-polis-imx8mm-5/phytec-qt6demo-image-phyboard-polis-imx8mm-5.rootfs.partup
.. |link-boot-tools| replace:: https://download.phytec.de/Software/Linux/BSP-Yocto-i.MX8MM/BSP-Yocto-NXP-i.MX8MM-PD25.1.1/images/ampliphy-vendor/phyboard-polis-imx8mm-5/imx-boot-tools/
.. |link-bsp-images| replace:: https://download.phytec.de/Software/Linux/BSP-Yocto-i.MX8MM/BSP-Yocto-NXP-i.MX8MM-PD25.1.1/images/ampliphy-vendor/phyboard-polis-imx8mm-5/
.. _releasenotes: https://git.phytec.de/phy2octo/tree/releasenotes?h=imx8mm
.. _`static-pdf-dl`: ../../../_static/imx8mm-head.pdf

.. IMX8(MM) specific
.. _overlaycallback: https://github.com/phytec/u-boot-phytec-imx/blob/v2024.04-2.2.0-phy25/board/phytec/phycore_imx8mm/phycore-imx8mm.c#L130

.. General Replacements
.. |kit| replace:: **phyCORE-i.MX8M Mini Kit**
.. |kit-ram-size| replace:: 2GiB
.. |sbc| replace:: phyBOARD-Polis
.. |soc| replace:: i.MX 8M Mini
.. |socfamily| replace:: i.MX 8
.. |som| replace:: phyCORE-|soc|
.. |debug-uart| replace:: ttymxc2
.. |serial-uart| replace:: ttymxc0
.. |bluetooth-uart| replace:: UART2
.. |expansion-connector| replace:: X8
.. |netboot-script| replace:: net_boot_fit.scr.uimg
.. |can0-interface| replace:: can0
.. |can-network-file| replace:: can0.network

.. Linux Kernel
.. |kernel-defconfig| replace:: imx8_phytec_defconfig
.. |kernel-primary-ethernet| replace:: end0
.. |kernel-recipe-path| replace:: meta-phytec/recipes-kernel/linux/linux-phytec-imx_*.bb
.. |kernel-repo-name| replace:: linux-phytec-imx
.. |kernel-repo-url| replace:: https://github.com/phytec/linux-phytec-imx
.. |kernel-socname| replace:: imx8mm
.. |kernel-tag| replace:: v6.6.52-2.2.0-phy26
.. |emmcdev| replace:: mmcblk2
.. |led-names| replace:: led-0, led-1 and led-2
.. |led-example| replace:: led-1

.. Bootloader
.. |bootloader-offset| replace:: 33
.. |bootloader-offset-boot-part| replace:: 33
.. |u-boot-mmc-flash-offset| replace:: 0x42
.. |u-boot-defconfig| replace:: phycore-imx8mm_defconfig
.. |u-boot-emmc-devno| replace:: 2
.. |u-boot-recipe-path| replace:: meta-phytec/recipes-bsp/u-boot/u-boot-imx_*.bb
.. |u-boot-repo-name| replace:: u-boot-imx
.. |u-boot-repo-url| replace:: https://github.com/phytec/u-boot-phytec-imx
.. |emmcdev-uboot| replace:: mmc 2
.. |sdcarddev-uboot| replace:: mmc 1

.. IMX8(MM) specific
.. |u-boot-socname-config| replace:: PHYCORE_IMX8MM
.. |u-boot-tag| replace:: v2024.04-2.2.0-phy25

.. RAUC
.. |rauc-manual| replace:: Scarthgap RAUC Update & Device Management Manual
.. _rauc-manual: ../../../rauc/scarthgap.html

.. Devicetree
.. |dt-carrierboard| replace:: imx8mm-phyboard-polis-rdk
.. |dt-som| replace:: imx8mm-phycore-som
.. |dtbo-rpmsg| replace:: imx8mm-phycore-rpmsg.dtbo

.. IMX8(MM) specific
.. |dt-somnetwork| replace:: :linux-phytec-imx:`blob/v6.6.52-2.2.0-phy25/arch/arm64/boot/dts/freescale/imx8mm-phycore-som.dtsi#L58`

.. Yocto
.. |yocto-bootenv-link| replace:: :yocto-bootenv:`scarthgap`
.. |yocto-bsp-name| replace:: BSP-Yocto-IMX8MM
.. _yocto-bsp-name: `dl-server`_
.. |yocto-codename| replace:: Scarthgap
.. |yocto-distro| replace:: ampliphy-vendor
.. |yocto-imagename| replace:: phytec-qt6demo-image
.. |yocto-imageext| replace:: rootfs.wic.xz
.. |yocto-machinename| replace:: phyboard-polis-imx8mm-5
.. |yocto-manifestname| replace:: BSP-Yocto-NXP-i.MX8MM-PD25.1.1
.. |yocto-manifestname-master| replace:: BSP-Yocto-Ampliphy-i.MX8MM-master
.. |yocto-manifestname-y| replace:: BSP-Yocto-NXP-i.MX8MM-PD25.1.y
.. |yocto-ref-manual| replace:: :ref:`Yocto Reference Manual (scarthgap) <yocto-man-scarthgap>`
.. |yocto-ref-manual-kernel-and-bootloader-conf| replace:: :ref:`Yocto Reference Manual <yocto-man-scarthgap-kernel-and-bootloader-conf>`
.. |yocto-sdk-rev| replace:: 5.0.x
.. |yocto-sdk-a-core| replace:: cortexa53-crypto

.. Refs
.. |ref-bootswitch| replace:: :ref:`bootmode switch (S1) <imx8mm-head-bootswitch>`
.. |ref-bsp-images| replace:: :ref:`BSP Images <imx8mm-head-images>`
.. |ref-debugusbconnector| replace:: :ref:`(X30) <imx8mm-head-components>`
.. |ref-dt| replace:: :ref:`device tree <imx8mm-head-device-tree>`
.. |ref-supported-hardware| replace:: :ref:`Supported Hardware <imx8mm-head-supported-hardware>`
.. |ref-getting-started| replace:: :ref:`Getting Started <imx8mm-head-getting-started>`
.. |ref-network| replace:: :ref:`Network Environment Customization <imx8mm-head-network>`
.. |ref-setup-network-host| replace:: :ref:`Setup Network Host <imx8mm-head-host-net-setup>`
.. |ref-usb-otg| replace:: :ref:`X2 <imx8mm-head-components>`
.. |ref-build-uboot| replace:: :ref:`Build U-Boot <imx8mm-head-development-build-uboot>`
.. |ref-format-sd| replace:: :ref:`Resizing ext4 Root Filesystem  <imx8mm-head-format-sd>`

.. IMX8(MM) specific replacements
.. |gpu-model| replace:: Vivante
.. |sbc-network| replace:: \
.. |pollux-fan-note| replace:: Only GPIO fan supported.
.. |ubootexternalenv| replace:: U-boot External Environment subsection of the
   :ref:`device tree overlay section <imx8mm-dt-overlays>`

.. M-Core specific
.. |mcore| replace:: M4 Core
.. |mcore-zephyr-docs| replace:: https://docs.zephyrproject.org/latest/boards/phytec/mimx8mm_phyboard_polis/doc/index.html
.. |mcore-jtag-dev| replace:: MIMX8MM6_M4
.. |mcore-sdk-version| replace:: 2.13.0

======================
|yocto-manifestname-y|
======================

.. sectnum::

.. only:: html

   Documentation in pdf format: `Download <static-pdf-dl_>`_

The table below shows the Compatible BSPs for this manual:

================ ================ ============= ================= ==========
Compatible BSPs  BSP Release Type Yocto Version BSP Release Date  BSP Status

================ ================ ============= ================= ==========
..
================ ================ ============= ================= ==========

.. include:: ../../intro.rsti

.. _imx8mm-head-supported-hardware:

Supported Hardware
------------------

The |sbc| populated with either the i.MX 8M Mini SoC or i.MX 8M Nano SoC, is
supported.

On our web page, you can see all supported Machines with the available Article
Numbers for this release: |yocto-manifestname| `download <dlpage-bsp_>`_.
If you choose a specific **Machine Name** in the section **Supported Machines**,
you can see which **Article Numbers** are available under this machine and also
a short description of the hardware information. In case you only have
the **Article Number** of your hardware, you can leave the **Machine
Name** drop-down menu empty and only choose your **Article Number**. Now it
should show you the necessary **Machine Name** for your specific hardware

.. _imx8mm-head-components:
.. include:: components.rsti

.. +---------------------------------------------------------------------------+
..                          Getting Started
.. +---------------------------------------------------------------------------+

.. _imx8mm-head-getting-started:
.. include:: /bsp/getting-started.rsti

First Start-up
--------------

*  To boot from an SD card, |ref-bootswitch| needs to be set to the following
   position:

   .. figure:: /bsp/images/dipswitch-6-100000.svg
      :scale: 400%

*  Insert the SD card
*  Connect the target and the host with **micro USB** on |ref-debugusbconnector|
   debug USB
*  Power up the board

.. +---------------------------------------------------------------------------+
..                          Building the BSP                                   |
.. +---------------------------------------------------------------------------+

.. include:: /bsp/building-bsp.rsti
   :end-before: .. nxp-eula-marker
*  Open the main configuration file and accept the GPU and VPU binary license
   agreements. Do this by uncommenting the corresponding line, as below.

   .. code-block:: console

      host:~/yocto/build$ vim conf/local.conf
      # Uncomment to accept NXP EULA
      # EULA can be found under ../sources/meta-freescale/EULA
      ACCEPT_FSL_EULA = "1"

.. include:: /bsp/building-bsp.rsti
   :start-after: .. nxp-eula-marker

.. _imx8mm-head-images:

*  **u-boot.bin**: Binary compiled U-boot bootloader (U-Boot). Not the final
   Bootloader image!
*  **oftree**: Default kernel device tree
*  **u-boot-spl.bin**: Secondary program loader (SPL)
*  **bl31-imx8mm.bin**: ARM Trusted Firmware binary
*  **lpddr4_pmu_train_2d_dmem_202006.bin,
   lpddr4_pmu_train_2d_imem_202006.bin**: DDR PHY firmware images
*  **imx-boot**: Bootloader build by imx-mkimage which includes SPL, U-Boot, ARM
   Trusted Firmware and DDR firmware. This is the final bootloader image which is
   bootable.
*  **fitImage**: Linux kernel FIT image
*  **fitImage-its\*.its**: FIT image configuration file
*  **Image**: Linux kernel image
*  **Image.config**: Kernel configuration
*  **imx8mm-phyboard-polis-rdk*.dtb**: Kernel device tree file
*  **imx8mm-phy*.dtbo**: Kernel device tree overlay files
*  **phytec-qt6demo-image\*.tar.gz**: Root file system
*  **phytec-qt6demo-image\*.rootfs.wic.xz**: SD card image
*  **\*.scr.uimg**: compiled bootscripts

.. +---------------------------------------------------------------------------+
..                          INSTALLING THE OS
.. +---------------------------------------------------------------------------+

Installing the OS
=================

Bootmode Switch (S1)
--------------------

The |sbc| features a boot switch with six individually switchable ports to
select the |som| default bootsource.

.. _imx8mm-head-bootswitch:
.. include:: bootmode-switch.rsti

.. include:: /bsp/imx-common/installing-os.rsti

.. include:: ../efi.rsti
.. include:: /bsp/installing-distro-efi.rsti

.. +---------------------------------------------------------------------------+
..                                DEVELOPMENT
.. +---------------------------------------------------------------------------+

.. _imx8mm-head-development:

Development
===========

Starting with this release, the boot behaviour in U-Boot changes. Before, kernel
and device tree came as separate blobs. Now, both will be included in a single
FIT image blob. Further, the logic for booting the PHYTEC ampliphy distributions
is moved to a boot script which itself is part of a separate FIT image blob.
To revert to the old style of booting, you may do

.. code-block:: console

   u-boot=> run legacyboot

.. note::

   This way of booting is deprecated and will be removed in the next release.
   By default, booting via this command will return an error as kernel and
   device tree are missing in the boot partition.

.. include:: /bsp/imx-common/development/standalone_build_preface.rsti

.. warning::
   Using the SDK on older host distributions (e.g., Ubuntu 20.04 LTS) with Scarthgap NXP-based BSPs
   can cause issues when building U-Boot or Linux kernel tools for host use. If you encounter an
   "undefined reference" error, a workaround is to prepend the host's binutils to the PATH.

   .. code-block:: console

      host$ export PATH=/usr/bin:$PATH

   Run this after sourcing the SDK *environment-setup* file.

   Note, SDK issue has not been observed on newer distributions, such as Ubuntu 22.04, which appear to work
   without requiring any modifications.

.. _imx8mm-head-development-build-uboot:
.. include:: /bsp/imx-common/development/standalone_build_u-boot_binman.rsti

Build U-Boot With a Fixed SOM revision
......................................

Starting with i.MX8MM PD25.1.1 phyCORE-i.MX8MM has optimized RAM timings for different
PCB revisions. During boot the correct revision is detected over the EEPROM data.
If this is not possible the PCB revision can be set fix during compile time.

Follow the steps to get the U-boot sources and check the correct branch in the
**Build U-Boot** section.

Edit the file configs/|u-boot-defconfig|:

.. code-block:: kconfig
   :substitutions:

   CONFIG_TARGET_|u-boot-socname-config|=y
   CONFIG_|u-boot-socname-config|_RAM_STATIC_SOM_REV=y
   # CONFIG_|u-boot-socname-config|_USE_SOM_REV_6=y
   # CONFIG_|u-boot-socname-config|_USE_SOM_REV_7=y

Choose the correct PCB revision as printed on the SoM and uncomment the line for
the revision.
After saving the changes, follow the remaining steps from |ref-build-uboot|.

.. include:: /bsp/imx-common/development/standalone_build_kernel_fit.rsti
.. include:: /bsp/imx-common/development/uuu.rsti

.. _imx8mm-head-host-net-setup:

.. include:: /bsp/development/host_network_setup.rsti
.. include:: /bsp/imx-common/development/netboot_fit.rsti

.. include:: /bsp/development/development_manifests.rsti

.. include:: /bsp/imx-common/development/master_manifest.rsti

.. _imx8mm-head-format-sd:

.. include:: /bsp/imx-common/development/format_sd-card.rsti

.. include:: /bsp/development/ampliphy-boot.rsti
   :end-before: .. ampliphy-boot-supported-bootscripts-marker

.. code-block::

   mmc_boot
   mmc_boot_fit
   net_boot_fit

.. include:: /bsp/development/ampliphy-boot.rsti
   :start-after: .. ampliphy-boot-supported-bootscripts-marker

For the |kit|, the default values are defined in the U-Boot devicetree
(e.g. arch/arm/dts/|dt-carrierboard|-u-boot.dtsi):

.. code-block::

   bootstd {
           bootph-verify;
           compatible = "u-boot,boot-std";

           filename-prefixes = "/", "/boot/";
           bootdev-order = "mmc2", "mmc1", "ethernet";

           rauc {
                   compatible = "u-boot,distro-rauc";
           };

           script {
                   compatible = "u-boot,script";
           };
   };

The filename-prefixes property describes the paths that will be searched for
the bootscripts. In this case this is the root of the partition as well as the
boot folder. The bootdev-order property sets the default value for the
boot_targets variable. The supported bootmeths will also be named. In this case
the script and rauc bootmethods are supported.

.. include:: /bsp/development/fitImages.rsti

.. +---------------------------------------------------------------------------+
..                               DEVICE TREE
.. +---------------------------------------------------------------------------+

.. _imx8mm-head-device-tree:
.. include:: /bsp/device-tree.rsti

.. code-block::
   :substitutions:

   imx8mm-phyboard-polis-peb-av-10-etml1010g3dra.dtbo
   imx8mm-phyboard-polis-peb-av-10-ph128800t006.dtbo
   imx8mm-phyboard-polis-peb-av-10.dtbo
   imx8mm-phyboard-polis-peb-eval-01.dtbo
   imx8mm-phyboard-polis-vm016-fpdlink-port0.dtbo
   imx8mm-phyboard-polis-vm016-fpdlink-port1.dtbo
   imx8mm-phyboard-polis-vm016.dtbo
   imx8mm-phyboard-polis-vm017-fpdlink-port0.dtbo
   imx8mm-phyboard-polis-vm017-fpdlink-port1.dtbo
   imx8mm-phyboard-polis-vm017.dtbo
   imx8mm-phyboard-polis-vm020-fpdlink-port0.dtbo
   imx8mm-phyboard-polis-vm020-fpdlink-port1.dtbo
   imx8mm-phyboard-polis-vm020.dtbo
   imx8mm-phycore-no-eth.dtbo
   imx8mm-phycore-no-spiflash.dtbo
   imx8mm-phycore-rpmsg.dtbo

.. _imx8mm-dt-overlays:
.. include:: /bsp/dt-overlays-ampliphy-boot.rsti

.. +---------------------------------------------------------------------------+
..                        ACCESSING PERIPHERALS
.. +---------------------------------------------------------------------------+

.. include:: /bsp/peripherals/introduction.rsti

.. include:: /bsp/imx-common/peripherals/pin-muxing.rsti

The following is an example of the pin muxing of the UART1 device in
|dt-carrierboard|.dts:

.. code-block::

   pinctrl_uart1: uart1grp {
           fsl,pins = <
                   MX8MM_IOMUXC_SAI2_RXFS_UART1_DCE_TX     0x00
                   MX8MM_IOMUXC_SAI2_RXC_UART1_DCE_RX      0x00
                   MX8MM_IOMUXC_SAI2_RXD0_UART1_DCE_RTS_B  0x00
                   MX8MM_IOMUXC_SAI2_TXFS_UART1_DCE_CTS_B  0x00
           >;
   };

The first part of the string MX8MM_IOMUXC_SAI2_RXFS_UART1_DCE_TX names the pad
(in this example SAI2_RXFS). The second part of the string (UART1_DCE_RX) is
the desired muxing option for this pad.
The pad setting value (hex value on the right) defines different modes of the
pad, for example, if internal pull resistors are activated or not.
In this case, the internal resistors are disabled.

RS232/RS485
-----------

The |soc| SoC provides up to 4 UART units. PHYTEC boards support different
numbers of these UART units. UART1 can also be used as RS-485. For this,
|ref-bootswitch| needs to be set correctly:

.. list-table:: Switch between UART1 RS485/RS232

   *  -  .. figure:: /bsp/images/dipswitch-6-000100.svg
            :scale: 400%

            **UART1 RS485**

      -  .. figure:: /bsp/images/dipswitch-6-000000.svg
            :scale: 400%

            **UART1 RS232**

.. include:: /bsp/peripherals/rs232.rsti
.. include:: /bsp/peripherals/rs485.rsti
.. include:: /bsp/peripherals/rs485-halfduplex.rsti

The device tree representation for RS232 and RS485:
:linux-phytec-imx:`blob/v6.6.52-2.2.0-phy25/arch/arm64/boot/dts/freescale/imx8mm-phyboard-polis-rdk.dts#L296`

.. _imx8mm-head-network:

Ethernet
--------

|sbc|-|soc| provides one Gigabit Ethernet interface.

.. include:: /bsp/peripherals/network.rsti
   :end-before: .. uboot-multiple-network-interfaces-marker

.. tip::

   Variables like nfsroot and netargs can be overwritten by the U-boot External
   Environment. For netboot, the external environment will be loaded from tftp.
   For example, to locally set the nfsroot variable in a ``bootenv.txt`` file,
   locate the tftproot directory:

   .. code-block::

      nfsroot=/home/user/nfssrc

   There is no need to store the info on the target. Please note that this does
   not work for variables like ipaddr or serveraddr as they need to be already
   set when the external environment is being loaded.

.. include:: /bsp/peripherals/network.rsti
   :start-after: .. uboot-multiple-network-interfaces-marker

WLAN/Bluetooth
--------------

For WLAN and Bluetooth support, we use the Sterling-LWB module from LSR. This
module supports 2,4 GHz bandwidth and can be run in several modes, like client
mode, Access Point (AP) mode using WEP, WPA, WPA2 encryption, and more. More
information about the module can be found at
https://connectivity-staging.s3.us-east-2.amazonaws.com/2019-09/CS-DS-SterlingLWB%20v7_2.pdf

.. include:: ../../peripherals/wireless-network.rsti

.. note::

   If the connection fails with the error message: "Failed to connect:
   org.bluez.Error.Failed" try restarting PulseAudio with:

   .. code-block:: console

      target:~$ pulseaudio --start

.. include:: /bsp/imx-common/peripherals/sd-card.rsti

DT configuration for the MMC (SD card slot) interface can be found here:
:linux-phytec-imx:`blob/v6.6.52-2.2.0-phy25/arch/arm64/boot/dts/freescale/imx8mm-phyboard-polis-rdk.dts#L382`

DT configuration for the eMMC interface can be found here:
:linux-phytec-imx:`blob/v6.6.52-2.2.0-phy25/arch/arm64/boot/dts/freescale/imx8mm-phycore-som.dtsi#L336`

.. include:: /bsp/peripherals/emmc.rsti

.. include:: ../peripherals/spi-master.rsti

The definition of the SPI master node in the device tree can be found here:

:linux-phytec-imx:`blob/v6.6.52-2.2.0-phy25/arch/arm64/boot/dts/freescale/imx8mm-phycore-som.dtsi#L86`

.. include:: /bsp/imx-common/peripherals/gpios.rsti

Pinmuxing of some GPIO pins in the device tree |dt-carrierboard|.dts:

.. code-block::

   pinctrl_leds: leds1grp {
           fsl,pins = <
                   MX8MM_IOMUXC_GPIO1_IO01_GPIO1_IO1       0x16
                   MX8MM_IOMUXC_GPIO1_IO14_GPIO1_IO14      0x16
                   MX8MM_IOMUXC_GPIO1_IO15_GPIO1_IO15      0x16
           >;
   };

.. include:: /bsp/peripherals/leds.rsti

Device tree configuration for the User I/O configuration can be found here:
:linux-phytec-imx:`blob/v6.6.52-2.2.0-phy25/arch/arm64/boot/dts/freescale/imx8mm-phyboard-polis-rdk.dts#L46`

.. include:: /bsp/imx-common/peripherals/i2c-bus.rsti

General I²C1 bus configuration (e.g. |dt-som|.dtsi):
:linux-phytec-imx:`blob/v6.6.52-2.2.0-phy25/arch/arm64/boot/dts/freescale/imx8mm-phycore-som.dtsi#L114`

General I²C4 bus configuration (e.g. |dt-carrierboard|.dts):
:linux-phytec-imx:`blob/v6.6.52-2.2.0-phy25/arch/arm64/boot/dts/freescale/imx8mm-phyboard-polis-rdk.dts#L245`

EEPROM
------

On the |som| there is an i2c EEPROM flash populated. It has two addresses. The
main EEPROM space (bus: I2C-0 address: 0x51) can be accessed via the sysfs
interface in Linux. The first 256 bytes of the main EEPROM and the ID-page
(bus: I2C-0 address: 0x59) are used for board detection and must not be
overwritten. Therefore the ID-page can not be accessed via the sysfs interface.
Overwriting reserved spaces will result in boot issues.

.. note::

   If you deleted reserved EEPROM spaces, please contact our support!

.. include:: ../peripherals/eeprom.rsti

DT representation, e.g. in |som| file |dt-som|.dtsi can be
found in our PHYTEC git:
:linux-phytec-imx:`blob/v6.6.52-2.2.0-phy25/arch/arm64/boot/dts/freescale/imx8mm-phycore-som.dtsi#L316`

.. include:: /bsp/peripherals/rtc.rsti

DT representation for I²C RTCs:
:linux-phytec-imx:`blob/v6.6.52-2.2.0-phy25/arch/arm64/boot/dts/freescale/imx8mm-phycore-som.dtsi#L324`

USB Host Controller
-------------------

The USB controller of the |soc| SoC provides a low-cost connectivity solution
for numerous consumer portable devices by providing a mechanism for data
transfer between USB devices with a line/bus speed up to 480 Mbps (HighSpeed
'HS'). The USB subsystem has two independent USB controller cores. Both cores
are On-The-Go (OTG) controller cores and are capable of acting as a USB
peripheral device or a USB host. Each is connected to a USB 2.0 PHY.

.. include:: /bsp/peripherals/usb-host.rsti

User USB2 (host) configuration is in the kernel device tree
|dt-carrierboard|.dts:

.. code-block::

   &usbotg2 {
           dr_mode = "host";
           picophy,pre-emp-curr-control = <3>;
           picophy,dc-vol-level-adjust = <7>;
           status = "okay";
   };

DT representation for USB Host:
:linux-phytec-imx:`blob/v6.6.52-2.2.0-phy25/arch/arm64/boot/dts/freescale/imx8mm-phyboard-polis-rdk.dts#L354`

.. include:: /bsp/peripherals/usb-otg.rsti

DT representation for USB Device:
:linux-phytec-imx:`blob/v6.6.52-2.2.0-phy25/arch/arm64/boot/dts/freescale/imx8mm-phyboard-polis-rdk.dts#L341`

CAN FD
------

The |sbc| has one CAN interface supporting CAN FD. It is supported by the
Linux standard CAN framework which builds upon then the Linux network layer.
Using this framework, the CAN interfaces behave like an ordinary Linux network
device, with some additional features special to CAN. More information can be
found in the Linux Kernel
documentation: https://www.kernel.org/doc/html/latest/networking/can.html

.. Hint::

   phyBOARD-Polis has an external CANFD chip MCP2518FD connected over SPI.
   There are different interfaces involved, which limits the datarate
   capabilities of CANFD.

.. Hint::

   On phyBOARD-Polis-i.MX8MM a terminating resistor can be enabled by setting
   S5 to ON if required.

.. include:: /bsp/peripherals/canfd.rsti

.. warning::

   The mcp2518fd SPI to CANfd supports only baudrates starting from 125kB/s.
   Slower rates can be selected but may not work correctly.

Device Tree CAN configuration of |dt-carrierboard|.dts:
:linux-phytec-imx:`blob/v6.6.52-2.2.0-phy25/arch/arm64/boot/dts/freescale/imx8mm-phyboard-polis-rdk.dts#L184`

.. include:: /bsp/peripherals/pcie.rsti

Device Tree PCIe configuration of |dt-carrierboard|.dts:
:linux-phytec-imx:`blob/v6.6.52-2.2.0-phy25/arch/arm64/boot/dts/freescale/imx8mm-phyboard-polis-rdk.dts#L260`

Audio
-----

The PEB-AV-10 expansion board is populated with a TI TLV320AIC3007 audio codec.
Audio support is done via the I2S interface and controlled via I2C.

There is a 3.5mm headset jack with OMTP standard and an 8-pin header to connect
audio devices with the AV-Connector.  The 8-pin header contains a mono speaker,
headphones, and line-in signals.

.. include:: /bsp/peripherals/audio.rsti

Device Tree Audio configuration:
:linux-phytec-imx:`blob/v6.6.52-2.2.0-phy25/arch/arm64/boot/dts/freescale/imx8mm-phyboard-polis-peb-av-10.dtsi#L45`

.. include:: /bsp/peripherals/video.rsti

Display
-------

Two different displays are supported on the PEB-AV-10 audio/video adapter.
By default, the ETML1010G3DRA is active. Other options may be selected with
the :ref:`device tree overlays.<imx8mm-dt-overlays>`.

.. list-table:: PEB-AV-10 Display Options and Device Tree Overlays
   :header-rows: 1
   :widths: 30 70

   * - Display
     - Device Tree Overlay
   * - AC200 EDT ETML1010G3DRA (default)
     - imx8mm-phyboard-polis-peb-av-10-etml1010g3dra.dtbo
   * - AC209 POWERTIP PH128800T006
     - imx8mm-phyboard-polis-peb-av-10-ph128800t006.dtbo
   * - Audio only (no display)
     - imx8mm-phyboard-polis-peb-av-10.dtbo

If the PEB-AV-Adapter is not connected, an error message may occur at boot.

.. include:: /bsp/peripherals/qt6.rsti

.. include:: /bsp/imx-common/peripherals/display.rsti

The device tree of PEB-AV-10 can be found here:
:linux-phytec-imx:`blob/v6.6.52-2.2.0-phy25/arch/arm64/boot/dts/freescale/imx8mm-phyboard-polis-peb-av-10.dtso`

.. include:: /bsp/peripherals/gpu.rsti

.. include:: ../peripherals/pm.rsti

.. include:: ../peripherals/tm.rsti

.. include:: /bsp/peripherals/watchdog.rsti

.. include:: ../peripherals/ocotp-ctrl.rsti

.. +---------------------------------------------------------------------------+
..                                i.MX 8M Mini M4 Core
.. +---------------------------------------------------------------------------+

.. include:: ../mcu.rsti
