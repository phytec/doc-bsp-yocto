.. Download links
.. |dlpage-bsp| replace:: our BSP
.. _dlpage-bsp: https://www.phytec.de/bsp-download/?bsp=BSP-Yocto-NXP-i.MX95-ALPHA1
.. |dlpage-bsp-link| replace:: |dlpage-bsp|_
.. |dlpage-product| replace:: https://www.phytec.de/produkte/system-on-modules/phyflex-imx-95x-fpsc/
.. |dl-server| replace:: BSP downloads
.. _dl-server: https://download.phytec.de/Software/Linux/BSP-Yocto-i.MX95/
.. |dl-server-link| replace:: |dl-server|_
.. |dl-sdk| replace:: SDK downloads
.. _dl-sdk: none
.. |dl-sdk-link| replace:: |dl-sdk|_
.. |link-image| replace:: https://download.phytec.de/Software/Linux/BSP-Yocto-i.MX95/BSP-Yocto-NXP-i.MX95-ALPHA1/images/ampliphy-vendor/imx95-libra-fpsc-1/phytec-qt6demo-image-imx95-libra-fpsc-1.rootfs.wic.xz
.. |link-partup-package| replace:: none
.. |link-boot-tools| replace:: https://download.phytec.de/Software/Linux/BSP-Yocto-i.MX95/BSP-Yocto-NXP-i.MX95-ALPHA1/images/ampliphy-vendor/imx95-libra-fpsc-1/imx-boot-tools/
.. |link-bsp-images| replace:: https://download.phytec.de/Software/Linux/BSP-Yocto-i.MX95/BSP-Yocto-NXP-i.MX95-ALPHA1/images/ampliphy-vendor/imx95-libra-fpsc-1/
.. _releasenotes: https://git.phytec.de/phy2octo/tree/releasenotes?h=imx95
.. _`static-pdf-dl`: ../../../../_static/imx95-libra-alpha1.pdf

.. General Substitutions
.. |kit| replace:: **phyCORE-i.MX 95 FPSC Kit**
.. |kit-ram-size| replace:: 8GiB
.. |sbc| replace:: Libra FPSC
.. |soc| replace:: i.MX 95
.. |socfamily| replace:: i.MX 9
.. |soc-rev| replace:: a0
.. |soc-rev-cap| replace:: A0
.. |som| replace:: phyCORE-|soc| FPSC
.. |debug-uart| replace:: ttyLP6
.. |serial-uart| replace:: ttyLP7
.. |bluetooth-uart| replace:: UART3
.. |expansion-connector| replace:: X56
.. |netboot-script| replace:: boot.scr.uimg

.. Linux Kernel
.. |kernel-defconfig| replace:: imx9_phytec_defconfig
.. |kernel-primary-ethernet| replace:: eth0
.. |kernel-recipe-path| replace:: meta-phytec/recipes-kernel/linux/linux-phytec-imx_*.bb
.. |kernel-repo-name| replace:: linux-phytec-imx
.. |kernel-repo-url| replace:: https://github.com/phytec/linux-phytec-imx
.. |kernel-socname| replace:: imx95
.. |kernel-tag| replace:: v6.6.52-2.2.0-phy13
.. |emmcdev| replace:: mmcblk0

.. Bootloader
.. |u-boot-defconfig| replace:: imx95-libra-fpsc_defconfig
.. |bootloader-offset| replace:: 32
.. |bootloader-offset-boot-part| replace:: 0
.. |u-boot-mmc-flash-offset| replace:: 0x40
.. |u-boot-emmc-devno| replace:: 0
.. |u-boot-recipe-path| replace:: meta-phytec/recipes-bsp/u-boot/u-boot-phytec-imx_*.bb
.. |u-boot-repo-name| replace:: u-boot-phytec-imx
.. |u-boot-repo-url| replace:: https://github.com/phytec/u-boot-phytec-imx
.. |emmcdev-uboot| replace:: mmc 0
.. |sdcarddev-uboot| replace:: mmc 1

.. IMX95 specific
.. |u-boot-socname-config| replace:: IMX95_LIBRA_FPSC
.. |u-boot-tag| replace:: v2024.04_2.0.0-phy14

.. RAUC
.. |rauc-manual| replace:: L-1006e.A6 RAUC Update & Device Management Manual
.. _rauc-manual: https://www.phytec.de/cdocuments/?doc=F4DiM

.. Devicetree
.. |dt-carrierboard| replace:: imx95-libra-rdk-fpsc
.. |dt-som| replace:: imx95-phycore-fpsc

.. IMX95 specific
.. |dt-somnetwork| replace:: :linux-phytec-imx:`tree/v6.6.52-2.2.0-phy13/arch/arm64/boot/dts/freescale/imx95-phycore-fpsc.dtsi#L229`

.. Yocto
.. |yocto-bootenv-link| replace:: :yocto-bootenv:`scarthgap`
.. |yocto-bsp-name| replace:: BSP-Yocto-IMX95
.. _yocto-bsp-name: `dl-server`_
.. |yocto-codename| replace:: Scarthgap
.. |yocto-distro| replace:: ampliphy-vendor
.. |yocto-imagename| replace:: phytec-qt6demo-image
.. |yocto-imageext| replace:: rootfs.wic.xz
.. |yocto-machinename| replace:: imx95-libra-fpsc-1
.. |yocto-manifestname| replace:: BSP-Yocto-NXP-i.MX95-ALPHA1
.. |yocto-manifestname-master| replace:: BSP-Yocto-Ampliphy-i.MX95-master
.. |yocto-manifestname-y| replace:: BSP-Yocto-NXP-i.MX95-PD25.1.y
.. |yocto-ref-manual| replace:: :ref:`Yocto Reference Manual (scarthgap) <yocto-man-scarthgap>`
.. |yocto-ref-manual-kernel-and-bootloader-conf| replace:: :ref:`Yocto Reference Manual <yocto-man-scarthgap-kernel-and-bootloader-conf>`
.. |yocto-sdk-rev| replace::  5.0.x
.. |yocto-sdk-a-core| replace:: cortexa55-crypto

.. Ref Substitutions
.. |ref-bootswitch| replace:: :ref:`bootmode switch (S1) <imx95-libra-alpha1-bootswitch>`
.. |ref-bsp-images| replace:: :ref:`BSP Images <imx95-libra-alpha1-images>`
.. |ref-debugusbconnector| replace:: :ref:`(X14) <imx95-libra-alpha1-components>`
.. |ref-dt| replace:: :ref:`device tree <imx95-libra-alpha1-device-tree>`
.. |ref-supported-hardware| replace:: :ref:`Supported Hardware <imx95-libra-alpha1-supported-hardware>`
.. |ref-getting-started| replace:: :ref:`Getting Started <imx95-libra-alpha1-getting-started>`
.. |ref-network| replace:: :ref:`Network Environment Customization <imx95-libra-alpha1-network>`
.. |ref-setup-network-host| replace:: :ref:`Setup Network Host <imx95-libra-alpha1-development>`
.. |ref-usb-otg| replace:: :ref:`X18 (upper connector) <imx95-libra-alpha1-components>`
.. |ref-build-uboot| replace:: :ref:`Build U-Boot <imx95-libra-alpha1-development-build-uboot>`
.. |ref-format-sd| replace:: :ref:`Resizing ext4 Root Filesystem  <imx95-libra-alpha1-format-sd>`

.. IMX95 specific
.. |gpu-model| replace:: MALI G310
.. |sbc-network| replace::
   The device tree set up for the ethernet where the PHY is populated on the |sbc|
   can be found here:
   :linux-phytec-imx:`tree/v6.6.52-2.2.0-phy13/arch/arm64/boot/dts/freescale/imx95-libra-rdk-fpsc.dts#L109`.

.. |ref-serial| replace:: :ref:`X27 <imx95-libra-alpha1-components>`
.. |ref-S5| replace:: :ref:`S5 <imx95-libra-alpha1-components>`
.. |ubootexternalenv| replace:: U-boot External Environment subsection of the
   :ref:`device tree overlay section <imx95-libra-alpha1-ubootexternalenv>`

.. _imx95-libra-alpha1-bsp-manual:

====================
|yocto-manifestname|
====================

.. sectnum::

.. only:: html

   Documentation in pdf format: `Download <static-pdf-dl_>`_

The table below shows the Compatible BSPs for this manual:

==================== ================ ================ ================ ==========
Compatible BSPs      BSP Release Type Yocto Version    BSP Release Date BSP Status

==================== ================ ================ ================ ==========
|yocto-manifestname| Alpha            |yocto-codename| 2025/06/02       Released
==================== ================ ================ ================ ==========

.. include:: /bsp/intro.rsti

.. _imx95-libra-alpha1-supported-hardware:

Supported Hardware
------------------

On our web page, you can see all supported Machines with the available Article
Numbers for this release: |yocto-manifestname| `download <dlpage-bsp_>`_.

If you choose a specific **Machine Name** in the section **Supported Machines**,
you can see which **Article Numbers** are available under this machine and also
a short description of the hardware information. In case you only have
the **Article Number** of your hardware, you can leave the **Machine
Name** drop-down menu empty and only choose your **Article Number**. Now it
should show you the necessary **Machine Name** for your specific hardware

.. _imx95-libra-alpha1-components:

|sbc| Components
................

.. figure:: images/imx95-Libra-1618-1-front-components.jpg
   :align: center
   :width: 90 %

   **Libra FPSC Components (top)**

.. figure:: images/imx95-Libra-1618-1-back-components.jpg
   :align: center
   :width: 90 %

   **Libra FPSC Components (bottom)**

.. +---------------------------------------------------------------------------+
.. Getting Started
.. +---------------------------------------------------------------------------+

.. _imx95-libra-alpha1-getting-started:
.. include:: /bsp/getting-started.rsti
   :end-before: .. using-partup-marker

.. hint::
   There is no partup support in i.MX95 ALPHA1 release. partup will be supported
   in upcoming releases.

.. include:: /bsp/getting-started.rsti
   :start-after: .. using-partup-marker

First Start-up
--------------

*  To boot from an SD card, the |ref-bootswitch| needs to be set to the
   following position:

   .. image:: /bsp/images/dipswitch-4-1001.svg
      :scale: 400%

*  Insert the SD card
*  Connect the target and the host with **USB-C** on |ref-debugusbconnector|
   debug USB
*  Power up the board

.. +---------------------------------------------------------------------------+
.. Building the BSP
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

.. _imx95-libra-alpha1-images:

*  **u-boot.bin**: Binary compiled U-boot bootloader (U-Boot). Not the final
   Bootloader image!
*  **oftree**: Default kernel device tree
*  **u-boot-spl.bin**: Secondary program loader (SPL)
*  **bl31-imx95.bin**: ARM Trusted Firmware binary
*  **lpddr5_dmem_qb_v202311.bin,
   lpddr5_dmem_v202311.bin,
   lpddr5_imem_qb_v202311.bin,
   lpddr5_imem_v202311.bin**: DDR PHY firmware images
*  **oei-m33-ddr.bin,
   oei-m33-tcm.bin**: OEI images
*  **m33_image-mx95libra.bin**: System Manager image
*  **imx-boot**: Bootloader build by imx-mkimage which includes SPL, U-Boot, ARM
   Trusted Firmware and DDR firmware. This is the final bootloader image which
   is bootable.
*  **fitImage**: Linux kernel FIT image
*  **fitImage-its\*.its**
*  **Image**: Linux kernel image
*  **Image.config**: Kernel configuration
*  **imx95-libra-rdk-fpsc*.dtb**: Kernel device tree file
*  **imx95-phycore-fpsc\*.dtbo,
   imx95-libra-rdk-fpsc\*.dtbo**: Kernel device tree overlay files
*  **phytec-qt6demo-image\*.tar.gz**: Root file system
*  **phytec-qt6demo-image\*.rootfs.wic.xz**: compressed SD card image

.. +---------------------------------------------------------------------------+
.. INSTALLING THE OS
.. +---------------------------------------------------------------------------+

Installing the OS
=================

Bootmode Switch (S1)
--------------------

The |sbc| features a boot switch with four individually switchable ports to
select the |som| default bootsource.

.. _imx95-libra-alpha1-bootswitch:
.. list-table::

   *  -  .. figure:: /bsp/images/dipswitch-4-0001.svg
            :scale: 400%

            eMMC

      -  .. figure:: /bsp/images/dipswitch-4-0101.svg
            :scale: 400%

            Internal Fuses

      -  .. figure:: /bsp/images/dipswitch-4-0101.svg
            :scale: 400%

            SPI NOR

   *  -  .. figure:: /bsp/images/dipswitch-4-1101.svg
            :scale: 400%

            USB Serial Download

      -  .. figure:: /bsp/images/dipswitch-4-1001.svg
            :scale: 400%

            SD Card

      -

.. include:: /bsp/imx-common/installing-os.rsti
   :end-before: .. flash-emmc-from-usb-stick-in-uboot-marker

.. include:: /bsp/imx-common/installing-os.rsti
   :start-after: .. flash-emmc-from-sdcard-marker
   :end-before: .. flash-emmc-from-sdcard-in-linux-marker

.. note::
   There is no partup support in imx95 ALPHA1 release yet.

.. include:: /bsp/imx-common/installing-os.rsti
   :start-after: .. flash-emmc-from-sdcard-in-linux-marker
   :end-before: .. flash-spi-nor-flash-marker

.. +---------------------------------------------------------------------------+
.. DEVELOPMENT
.. +---------------------------------------------------------------------------+

.. _imx95-libra-alpha1-development:

Development
===========

.. include:: /bsp/imx-common/development/standalone_build_preface.rsti
   :end-before: .. get-sdk-marker

Build the SDK
.............

You can build the SDK yourself with Yocto:

*  Move to the Yocto build directory:

   .. code-block:: console
      :substitutions:

      host:~$ source sources/poky/oe-init-build-env
      host:~$ bitbake -c populate_sdk |yocto-imagename| # or another image

.. include:: /bsp/imx-common/development/standalone_build_preface.rsti
   :start-after: .. install-sdk-marker

.. _imx95-libra-alpha1-development-build-uboot:

.. include:: ../development/standalone_build_u-boot_imxmkimage.rsti

.. include:: /bsp/imx-common/development/standalone_build_kernel_fit.rsti
.. include:: /bsp/imx-common/development/uuu.rsti
   :end-before: .. uuu-flash-emmc-marker

.. include:: /bsp/development/host_network_setup.rsti

.. warning::

   Using netboot with standard boot and static IPs does not work yet in this
   release. Standardboot will always use dhcp.

.. include:: /bsp/imx-common/development/netboot_fit.rsti
   :end-before: .. network-settings-on-target-marker

Set the bootenv.txt for Netboot
...............................

Create a bootenv.txt file in your tftp directory and write the following variables into it.

.. code-block::

   nfsroot=/srv/nfs
   overlays=<overlayconfignames>

<overlayconfignames> has to be replaced with the devicetree overlay config names that you want to use.
Separate the config names by hashtag. For example:

.. code-block::

   overlays=conf-example-overlay1.dtbo#conf-example-overlay2.dtbo

.. Tip::

   All supported devicetree overlays are in the |ref-dt| chapter. Or can be printed with:

   .. code-block::

      host:~$ dumpimage -l fitImage

Network Settings on Target
..........................

To customize the targets ethernet configuration, please follow the description
here: |ref-network|

Booting from an Embedded Board
..............................

*  Boot the board into the U-boot prompt and press any key to hold.

*  To boot from a network, call:

   .. code-block:: console

      u-boot=> setenv boot_targets ethernet
      u-boot=> bootflow scan -lb

*  To persistently boot from network, save the environment after setting
   ``boot_targets`` to ethernet.

   .. code-block:: console

      u-boot=> env set boot_targets "ethernet"
      u-boot=> env save

*  To use DHCP for booting from a network:

   .. code-block:: console

      u-boot=> env set ip_dyn true
      u-boot=> env save

*  When not using DHCP (``ip_dyn`` set to false), U-Boot needs ``ipaddr`` and ``serverip`` to
   be set. If addresses different from the PHYTEC provided defaults are desired,
   they can be set in the U-Boot environment:

   .. code-block:: console

      u-boot=> env set ipaddr <xxx.xxx.xxx.xxx>
      u-boot=> env set serverip <xxx.xxx.xxx.xxx>
      u-boot=> env save

.. include:: /bsp/development/development_manifests.rsti

.. _imx95-libra-alpha1-format-sd:

.. include:: /bsp/imx-common/development/format_sd-card.rsti

.. +---------------------------------------------------------------------------+
.. DEVICE TREE
.. +---------------------------------------------------------------------------+

.. _imx95-libra-alpha1-device-tree:
.. include:: /bsp/device-tree.rsti

.. code-block::
   :substitutions:

   imx95-libra-rdk-fpsc-lvds-ph128800t006-zhc01.dtbo
   imx95-libra-rdk-fpsc-neoisp.dtbo
   imx95-libra-rdk-fpsc-vm016-csi1.dtbo
   imx95-libra-rdk-fpsc-vm016-fpdlink-port0-csi1.dtbo
   imx95-libra-rdk-fpsc-vm016-fpdlink-port1-csi1.dtbo
   imx95-libra-rdk-fpsc-vm016-csi2.dtbo
   imx95-libra-rdk-fpsc-vm016-fpdlink-port0-csi2.dtbo
   imx95-libra-rdk-fpsc-vm016-fpdlink-port1-csi2.dtbo
   imx95-libra-rdk-fpsc-vm017-csi1.dtbo
   imx95-libra-rdk-fpsc-vm017-fpdlink-port0-csi1.dtbo
   imx95-libra-rdk-fpsc-vm017-fpdlink-port1-csi1.dtbo
   imx95-libra-rdk-fpsc-vm017-csi2.dtbo
   imx95-libra-rdk-fpsc-vm017-fpdlink-port0-csi2.dtbo
   imx95-libra-rdk-fpsc-vm017-fpdlink-port1-csi2.dtbo
   imx95-libra-rdk-fpsc-vm020-csi1.dtbo
   imx95-libra-rdk-fpsc-vm020-fpdlink-port0-csi1.dtbo
   imx95-libra-rdk-fpsc-vm020-fpdlink-port1-csi1.dtbo
   imx95-libra-rdk-fpsc-vm020-csi2.dtbo
   imx95-libra-rdk-fpsc-vm020-fpdlink-port0-csi2.dtbo
   imx95-libra-rdk-fpsc-vm020-fpdlink-port1-csi2.dtbo

.. _imx95-libra-alpha1-ubootexternalenv:
.. include:: /bsp/dt-overlays.rsti

.. +---------------------------------------------------------------------------+
.. ACCESSING PERIPHERALS
.. +---------------------------------------------------------------------------+

.. include:: /bsp/peripherals/introduction.rsti

.. include:: /bsp/imx-common/peripherals/pin-muxing.rsti

The following is an example of the pin muxing of the lpuart7 device in
|dt-som|.dtsi:

.. code-block::

   pinctrl_lpuart7: lpuart7grp {
           fsl,pins = <
                   IMX95_PAD_GPIO_IO37__LPUART7_RX	0x31e	/* UART3_RXD */
                   IMX95_PAD_GPIO_IO36__LPUART7_TX	0x31e	/* UART3_TXD */
           >;
   };

The first part of the string IMX95_PAD_GPIO_IO37__LPUART7_RX names the pad
(in this example IMX95_PAD_GPIO_IO37). The second part of the string
(LPUART7_RX) is the desired muxing option for this pad. The pad setting value
(hex value on the right) defines different modes of the pad, for example, if
internal pull resistors are activated or not. In this case, the internal
resistors are enabled.

The device tree representation for UART1 pinmuxing:
:linux-phytec-imx:`tree/v6.6.52-2.2.0-phy13/arch/arm64/boot/dts/freescale/imx95-phycore-fpsc.dtsi#L438`

.. _imx95-libra-alpha1-network:

Ethernet
--------

|sbc|-|soc| provides three ethernet interfaces. A gigabit Ethernet is provided
by our module and board. Additionally there is a 10Gbit Ethernet. Currently
only the one Gigabit Ethernet ports are supported (ETH0 and ETH1).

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

.. include:: /bsp/imx-common/peripherals/sd-card.rsti

DT configuration for the MMC (SD card slot) interface can be found here:
:linux-phytec-imx:`tree/v6.6.52-2.2.0-phy13/arch/arm64/boot/dts/freescale/imx95-phycore-fpsc.dtsi#L632`

DT configuration for the eMMC interface can be found here:
:linux-phytec-imx:`tree/v6.6.52-2.2.0-phy13/arch/arm64/boot/dts/freescale/imx95-phycore-fpsc.dtsi#L619`

.. include:: /bsp/peripherals/emmc.rsti

.. include:: /bsp/imx-common/peripherals/gpios.rsti

.. include:: /bsp/imx-common/peripherals/i2c-bus.rsti

General I²C bus configuration from SoM (e.g. |dt-som|.dtsi):
:linux-phytec-imx:`tree/v6.6.52-2.2.0-phy13/arch/arm64/boot/dts/freescale/imx95-phycore-fpsc.dtsi#L117`

General I²C bus configuration from carrierboard (e.g. |dt-carrierboard|.dts)
:linux-phytec-imx:`tree/v6.6.52-2.2.0-phy13/arch/arm64/boot/dts/freescale/imx95-libra-rdk-fpsc.dts#L166`

EEPROM
------

The system features three I2C EEPROM devices distributed across the SoM and
carrier board:

On the |som| SoM:

*  SoM Detection EEPROM (write-protected)

   *  Bus: I2C-0
   *  Address: 0x51
   *  Purpose: Factory configuration for SoM identification

*  User EEPROM

   *  Bus: I2C-0
   *  Address: 0x50
   *  Purpose: Available for user applications

Device Tree Reference for SoM EEPROMs:
:linux-phytec-imx:`tree/v6.6.52-2.2.0-phy13/arch/arm64/boot/dts/freescale/imx95-phycore-fpsc.dtsi#L125`

And on the |sbc| carrier board:

*  Board Detection EEPROM

   *  Bus: I2C-4
   *  Address: 0x51
   *  Purpose: Reserved for carrier board identification

Device Tree Reference for Carrier Board:
:linux-phytec-imx:`tree/v6.6.52-2.2.0-phy13/arch/arm64/boot/dts/freescale/imx95-libra-rdk-fpsc.dts#L231`

.. include:: /bsp/peripherals/rtc.rsti

DT representation for I²C RTCs:
:linux-phytec-imx:`tree/v6.6.52-2.2.0-phy13/arch/arm64/boot/dts/freescale/imx95-phycore-fpsc.dtsi#L139`

And the addions on the carrierboard:
:linux-phytec-imx:`tree/v6.6.52-2.2.0-phy13/arch/arm64/boot/dts/freescale/imx95-libra-rdk-fpsc.dts#L292`

USB Host Controller
-------------------

The USB controller of the |soc| SoC provides a low-cost connectivity solution
for numerous consumer portable devices by providing a mechanism for data
transfer between USB devices with a line/bus speed of up to 4 Gbit/s (SuperSpeed
'SS'). The USB subsystem has two independent USB controller cores. Both cores
are capable of acting as a USB peripheral device or a USB host. Each is
connected to a USB 3.0 PHY.

.. include:: /bsp/peripherals/usb-host.rsti

DT representation for USB Host:
:linux-phytec-imx:`tree/v6.6.52-2.2.0-phy13/arch/arm64/boot/dts/freescale/imx95-libra-rdk-fpsc.dts#L383`

.. include:: /bsp/peripherals/video.rsti

.. include:: peripherals/display.rsti
   :end-before: .. supported-display-interfaces-marker-start

The |sbc| supports up to 3 different display outputs. The following table shows
the required extensions and devicetree overlays for the different interfaces.
For the alpha release, we have included overlays for two different LVDS displays.
These displays are ``edt,etml1010g3dra`` or ``powertip,ph128800t006-zhc01``.
The name can be found on the back of the display.

.. note::
   Currently only LVDS1 (onboard LVDS) is supported

========= ======================== ======================================
Interface Expansion                devicetree overlay
========= ======================== ======================================
LVDS1     |sbc|                    imx95-libra-rdk-fpsc-lvds-etml1010g3dra.dtbo
                                   imx95-libra-rdk-fpsc-lvds-ph128800t006-zhc01.dtbo
========= ======================== ======================================

.. include:: peripherals/display.rsti
   :start-after: .. supported-display-interfaces-marker-end

.. include:: /bsp/peripherals/qt6.rsti

.. include:: /bsp/imx-common/peripherals/display.rsti

Device tree description of LVDS-1 can be found here:
:linux-phytec-imx:`tree/v6.6.52-2.2.0-phy13/arch/arm64/boot/dts/freescale/imx95-libra-rdk-fpsc-lvds.dtsi#L35`

.. include:: /bsp/imx8/peripherals/pm.rsti

Thermal Management
------------------

U-Boot
......

There is no Thermal Management support in the first ALPHA release for the
i.MX95 in U-Boot.

Kernel
......

The Linux kernel has integrated thermal management that is capable of monitoring
SoC temperatures, reducing the CPU frequency, driving fans, advising other
drivers to reduce the power consumption of devices, and – worst-case – shutting
down the system gracefully
(https://www.kernel.org/doc/Documentation/thermal/sysfs-api.txt).

This section describes how the thermal management kernel API is used for the
|soc| SoC platform.

There are nine temperature sensors on the SoM that are readable from Linux.
The |socfamily| has two internal temperature sensors for the SoC.
Three internal sensors for the PMICs and four I²C temperature sensors located
close to DRAM, eMMC, ethernet PHY and PMIC.

*  The current temperatures of the system can be read in milli celsius over

   .. code-block:: console

      target:~$ cat /sys/class/hwmon/hwmon*/temp*_input

*  You will get, for example:

   .. code-block::

      48590
      48510
      105000
      105000
      105000
      43562
      43812
      43062
      44875

.. note::

   The PMIC temperature sensors return only the last triggered threshold values and not the
   actual temperature values. The thresholds are 110°C, 125°C, 140°C and 155°C.
   All temperatures lower than 110°C are shown as 105°C as seen in the example.

There are two trip points registered in the device tree. These may
differ depending on the CPU variant. A distinction is made between Commercial,
Industrial and Extended Industrial. For the ALPHA1 i.MX95 release there is only the
Automotive/Extended Industrial temperature range available.

=================== ===================
trip point          Extended Industrial
=================== ===================
passive (warning)   105°C
critical (shutdown) 125°C
=================== ===================

(see kernel sysfs folder ``/sys/class/thermal/thermal_zone0/``)

The kernel thermal management uses these trip points to trigger events and
change the cooling behavior. The following thermal policies (also named thermal
governors) are available in the kernel: Step Wise and Power Allocator. The
default policy used in the BSP is step_wise.

.. tip::

   If the value of the SoC temperature in the sysfs file temp reaches
   *trip_point_1* (critical), the board immediately shuts down to avoid any heat damage.

.. include:: /bsp/peripherals/gpu.rsti
   :end-before: .. gpu-platform-specific-marker

.. include:: ../peripherals/gpu.rsti

.. include:: /bsp/peripherals/gpu.rsti
   :start-after: .. gpu-platform-specific-marker

.. include:: /bsp/peripherals/watchdog.rsti

.. +---------------------------------------------------------------------------+
.. | NXP Demos                                                                 |
.. +---------------------------------------------------------------------------+

.. include:: /bsp/imx-common/GoPoint/introduction.rsti

.. include:: /bsp/imx-common/GoPoint/ML_Benchmark.rsti
