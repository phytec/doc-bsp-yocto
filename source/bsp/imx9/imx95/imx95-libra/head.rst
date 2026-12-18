.. Download links
.. |dlpage-bsp| replace:: our BSP
.. _dlpage-bsp: https://download.phytec.de/Software/Linux/BSP-Yocto-i.MX95/BSP-Yocto-NXP-i.MX95-PD26.1.0/
.. |dlpage-bsp-link| replace:: |dlpage-bsp|_
.. |dlpage-product| replace:: https://www.phytec.de/produkte/system-on-modules/phyflex-imx-95x-fpsc/
.. |dl-server| replace:: BSP downloads
.. _dl-server: https://download.phytec.de/Software/Linux/BSP-Yocto-i.MX95/
.. |dl-server-link| replace:: |dl-server|_
.. |dl-sdk| replace:: SDK downloads
.. _dl-sdk: https://download.phytec.de/Software/Linux/BSP-Yocto-i.MX95/BSP-Yocto-NXP-i.MX95-PD26.1.0/sdk/ampliphy-vendor/
.. |dl-sdk-link| replace:: |dl-sdk|_
.. |link-image| replace:: https://download.phytec.de/Software/Linux/BSP-Yocto-i.MX95/BSP-Yocto-NXP-i.MX95-PD26.1.0/images/ampliphy-vendor/imx95-phyflex-libra-rdk-2/phytec-qt6demo-image-imx95-phyflex-libra-rdk-2.rootfs.wic.xz
.. |link-partup-package| replace:: https://download.phytec.de/Software/Linux/BSP-Yocto-i.MX95/BSP-Yocto-NXP-i.MX95-PD26.1.0/images/ampliphy-vendor/imx95-phyflex-libra-rdk-2/phytec-qt6demo-image-imx95-phyflex-libra-rdk-2.rootfs.partup
.. |link-boot-tools| replace:: https://download.phytec.de/Software/Linux/BSP-Yocto-i.MX95/BSP-Yocto-NXP-i.MX95-PD26.1.0/images/ampliphy-vendor/imx95-phyflex-libra-rdk-2/imx-boot-tools/
.. |link-bsp-images| replace:: https://download.phytec.de/Software/Linux/BSP-Yocto-i.MX95/BSP-Yocto-NXP-i.MX95-PD26.1.0/images/ampliphy-vendor/imx95-phyflex-libra-rdk-2/
.. _releasenotes: https://git.phytec.de/phy2octo/tree/releasenotes?h=imx95
.. _`static-pdf-dl`: ../../../../_static/imx95-libra-head.pdf

.. General Substitutions
.. |kit| replace:: **phyFLEX-i.MX 95 Libra Rapid Development Kit**
.. |kit-ram-size| replace:: 8GiB
.. |sbc| replace:: phyFLEX Libra RDK
.. |soc| replace:: i.MX 95
.. |socfamily| replace:: i.MX 9
.. |soc-rev| replace:: b0
.. |soc-rev-cap| replace:: B0
.. |som| replace:: phyFLEX-|soc| FPSC
.. |debug-uart| replace:: ttyLP3
.. |serial-uart| replace:: ttyLP1
.. |bluetooth-uart| replace:: UART1
.. |expansion-connector| replace:: X56
.. |netboot-script| replace:: net_boot_fit.scr.uimg
.. |can0-interface| replace:: fcan1
.. |can-network-file| replace:: 11-fcan.network

.. Linux Kernel
.. |kernel-defconfig| replace:: imx9_phytec_defconfig
.. |kernel-primary-ethernet| replace:: end1
.. |kernel-recipe-path| replace:: meta-phytec/recipes-kernel/linux/linux-phytec-imx_*.bb
.. |kernel-repo-name| replace:: linux-phytec-imx
.. |kernel-repo-url| replace:: https://github.com/phytec/linux-phytec-imx
.. |kernel-socname| replace:: imx95
.. |kernel-tag| replace:: v6.18.20-2.0.0-phy7
.. |emmcdev| replace:: mmcblk0
.. |led-names| replace:: red:status, green:status and blue:status
.. |led-example| replace:: red:status

.. Bootloader
.. |u-boot-defconfig| replace:: imx95-phyflex-libra-rdk_defconfig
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
.. |u-boot-socname-config| replace:: IMX95_PHYFLEX_LIBRA_RDK
.. |u-boot-tag| replace:: v2026.04_2.0.0-phy4

.. RAUC
.. |rauc-manual| replace:: RAUC Update & Device Management Manual (wrynose)
.. _rauc-manual: https://phytec.github.io/doc-bsp-yocto/rauc/wrynose.html

.. Devicetree
.. |dt-carrierboard| replace:: imx95-phyflex-libra-rdk
.. |dt-som| replace:: imx95-phyflex-fpsc-g-som
.. |dtbo-peb-av-10| replace:: imx95-phyflex-libra-rdk-peb-av-10-ph128800t006-zhc01.dtbo

.. IMX95 specific
.. |dt-somnetwork| replace:: :linux-phytec-imx:`tree/v6.18.20-2.0.0-phy7/arch/arm64/boot/dts/freescale/imx95-phyflex-fpsc-g-som.dtsi#L123`

.. Yocto
.. |yocto-bootenv-link| replace:: :yocto-bootenv:`wrynose`
.. |yocto-bsp-name| replace:: BSP-Yocto-IMX95
.. _yocto-bsp-name: `dl-server`_
.. |yocto-codename| replace:: Wrynose
.. |yocto-distro| replace:: ampliphy-vendor
.. |yocto-imagename| replace:: phytec-qt6demo-image
.. |yocto-imageext| replace:: rootfs.wic.xz
.. |yocto-machinename| replace:: imx95-phyflex-libra-rdk-2
.. |yocto-manifestname| replace:: BSP-Yocto-NXP-i.MX95-PD26.1.0
.. |yocto-manifestname-master| replace:: BSP-Yocto-Ampliphy-i.MX95-master
.. |yocto-manifestname-y| replace:: BSP-Yocto-NXP-i.MX95-PD26.1.y
.. |yocto-ref-manual| replace:: :ref:`Yocto Reference Manual (wrynose) <yocto-man-wrynose>`
.. |yocto-ref-manual-kernel-and-bootloader-conf| replace:: :ref:`Yocto Reference Manual <yocto-man-wrynose-kernel-and-bootloader-conf>`
.. |yocto-sdk-rev| replace::  6.0
.. |yocto-sdk-a-core| replace:: cortexa55-crypto

.. Ref Substitutions
.. |ref-bootswitch| replace:: :ref:`bootmode switch (S1) <imx95-libra-head-bootswitch>`
.. |ref-bsp-images| replace:: :ref:`BSP Images <imx95-libra-head-images>`
.. |ref-debugusbconnector| replace:: :ref:`(X14) <imx95-libra-head-components>`
.. |ref-dt| replace:: :ref:`device tree <imx95-libra-head-device-tree>`
.. |ref-supported-hardware| replace:: :ref:`Supported Hardware <imx95-libra-head-supported-hardware>`
.. |ref-getting-started| replace:: :ref:`Getting Started <imx95-libra-head-getting-started>`
.. |ref-network| replace:: :ref:`Network Environment Customization <imx95-libra-head-network>`
.. |ref-setup-network-host| replace:: :ref:`Setup Network Host <imx95-libra-head-development>`
.. |ref-usb-otg| replace:: :ref:`X18 (upper connector) <imx95-libra-head-components>`
.. |ref-build-uboot| replace:: :ref:`Build U-Boot <imx95-libra-head-development-build-uboot>`
.. |ref-format-sd| replace:: :ref:`Resizing ext4 Root Filesystem  <imx95-libra-head-format-sd>`

.. IMX95 specific
.. |gpu-model| replace:: MALI G310
.. |sbc-network| replace::
   The device tree set up for the ethernet where the PHY is populated on the |sbc|
   can be found here:
   :linux-phytec-imx:`tree/v6.18.20-2.0.0-phy7/arch/arm64/boot/dts/freescale/imx95-phyflex-libra-rdk.dts#L196`.

.. |ref-serial| replace:: :ref:`X27 <imx95-libra-head-components>`
.. |ref-S5| replace:: :ref:`S5 <imx95-libra-head-components>`
.. |ubootexternalenv| replace:: U-boot External Environment subsection of the
   :ref:`device tree overlay section <imx95-libra-head-ubootexternalenv>`

.. |jtag-target-interface| replace:: S
.. |jtag-soc-doc-link| replace:: https://kb.segger.com/NXP_i.MX_95

.. Powerkey specific
.. |powerkey-driver| replace:: scmi_bbm
.. |systemd-logind-conf-path-powerkey| replace:: ``/usr/lib/systemd/logind.conf.d/00-systemd-conf-imx.conf``
.. |powerkey-input-dev| replace:: arm-scmi.0.auto
.. |powerkey-keycode-property| replace:: linux,keycode

.. _imx95-libra-head-bsp-manual:

======================
|yocto-manifestname-y|
======================

.. sectnum::

.. only:: html

   Documentation in pdf format: `Download <static-pdf-dl_>`_

The table below shows the Compatible BSPs for this manual:

==================== ================ ================ ================ ==========
Compatible BSPs      BSP Release Type Yocto Version    BSP Release Date BSP Status

==================== ================ ================ ================ ==========
|yocto-manifestname| Major            |yocto-codename| 2026-10-01       Released
==================== ================ ================ ================ ==========

.. include:: /bsp/intro.rsti

.. _imx95-libra-head-supported-hardware:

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

.. _imx95-libra-head-components:
.. include:: components.rsti

.. +---------------------------------------------------------------------------+
.. Getting Started
.. +---------------------------------------------------------------------------+

.. _imx95-libra-head-getting-started:
.. include:: /bsp/getting-started.rsti

First Start-up
--------------

*  To boot from an SD card, the |ref-bootswitch| needs to be set to the
   following position:

   .. list-table::
      :header-rows: 1
      :stub-columns: 1

      *  -  PCB Revision

         -  1618.2

         -  1618.3 and later

      *  -  SD card

         -  .. image:: /bsp/images/dipswitch-tristate-4-mmpm.svg
               :scale: 300%

         -  .. image:: /bsp/images/dipswitch-tristate-4-ppmp.svg
               :scale: 300%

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

.. _imx95-libra-head-images:

*  **u-boot.bin**: Binary compiled U-boot bootloader (U-Boot). Not the final
   Bootloader image!
*  **oftree**: Default kernel device tree
*  **u-boot-spl.bin**: Secondary program loader (SPL)
*  **imx-boot-tools/bl31-imx95.bin**: ARM Trusted Firmware binary
*  **imx-boot-tools/lpddr5_dmem_qb_v202409.bin,
   imx-boot-tools/lpddr5_dmem_v202409.bin,
   imx-boot-tools/lpddr5_imem_qb_v202409.bin,
   imx-boot-tools/lpddr5_imem_v202409.bin**: DDR PHY firmware images
*  **imx-boot-tools/oei-m33-ddr.bin,
   oei-m33-tcm.bin**: OEI images
*  **imx-boot-tools/m33_image-mx95libra.bin**: System Manager image
*  **imx-boot**: Bootloader build by imx-mkimage which includes SPL, U-Boot, ARM
   Trusted Firmware and DDR firmware. This is the final bootloader image which
   is bootable.
*  **fitImage**: Linux kernel FIT image
*  **fitImage.its**
*  **Image**: Linux kernel image
*  **Image.config**: Kernel configuration
*  **imx95-phyflex-libra-rdk*.dtb**: Kernel device tree file
*  **imx95-phyflex-fpsc\*.dtbo,
   imx95-phyflex-libra-rdk\*.dtbo**: Kernel device tree overlay files
*  **phytec-qt6demo-image\*.tar.gz**: Root file system
*  **phytec-qt6demo-image\*.rootfs.wic.xz**: compressed SD card image
*  **\*.scr.uimg**: compiled bootscripts

.. +---------------------------------------------------------------------------+
.. INSTALLING THE OS
.. +---------------------------------------------------------------------------+

Installing the OS
=================

Bootmode Switch (S1)
--------------------

The |sbc| features a boot switch with four individually switchable ports to
select the |som| default bootsource.

.. _imx95-libra-head-bootswitch:
.. include:: bootmode-switch.rsti

.. include:: /bsp/imx-common/installing-os.rsti
   :end-before: .. flash-emmc-from-usb-stick-in-uboot-marker

.. include:: /bsp/imx-common/installing-os.rsti
   :start-after: .. flash-emmc-from-sdcard-marker
   :end-before: .. flash-spi-nor-flash-marker

.. include:: /bsp/imx-common/installing-os.rsti
   :start-after: .. rauc-marker

.. +---------------------------------------------------------------------------+
.. DEVELOPMENT
.. +---------------------------------------------------------------------------+

.. _imx95-libra-head-development:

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

.. _imx95-libra-head-development-build-uboot:
.. include:: ../development/standalone_build_u-boot_imxmkimage.rsti
.. include:: /bsp/imx-common/development/standalone_build_kernel_fit.rsti
.. include:: /bsp/imx-common/development/uuu.rsti
   :end-before: .. uuu-flash-spinor-marker

.. include:: /bsp/development/host_network_setup.rsti
.. include:: /bsp/imx-common/development/netboot_fit.rsti
.. include:: /bsp/development/pxe_boot.rsti

.. include:: /bsp/development/development_manifests.rsti

.. _imx95-libra-head-format-sd:

.. include:: /bsp/imx-common/development/format_sd-card.rsti

.. include:: /bsp/development/ampliphy-boot.rsti
   :end-before: .. ampliphy-boot-supported-bootscripts-marker

.. code-block::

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
           bootdev-order = "mmc0", "mmc1", "ethernet";

           script {
                   compatible = "u-boot,script";
           };
   };

The filename-prefixes property describes the paths that will be searched for
the bootscripts. In this case this is the root of the partition as well as the
boot folder. The bootdev-order property sets the default value for the
boot_targets variable. The supported bootmeths will also be named. In this case
only the script method is supported.

.. include:: /bsp/development/fitImages.rsti

.. +---------------------------------------------------------------------------+
.. DEVICE TREE
.. +---------------------------------------------------------------------------+

.. _imx95-libra-head-device-tree:
.. include:: /bsp/device-tree.rsti

.. code-block::

   imx95-phyflex-fpsc-g-som-temperature.dtbo
   imx95-phyflex-libra-rdk-bluetooth-88w8987.dtbo
   imx95-phyflex-libra-rdk-lvds-ph128800t006-zhc01.dtbo
   imx95-phyflex-libra-rdk-neoisp.dtbo
   imx95-phyflex-libra-rdk-peb-av-10.dtbo
   imx95-phyflex-libra-rdk-peb-av-10-ph128800t006-zhc01.dtbo
   imx95-phyflex-libra-rdk-sfp.dtbo
   imx95-phyflex-libra-rdk-vm016-csi1.dtbo
   imx95-phyflex-libra-rdk-vm016-csi2.dtbo
   imx95-phyflex-libra-rdk-vm016-fpdlink-port0-csi1.dtbo
   imx95-phyflex-libra-rdk-vm016-fpdlink-port0-csi2.dtbo
   imx95-phyflex-libra-rdk-vm016-fpdlink-port1-csi1.dtbo
   imx95-phyflex-libra-rdk-vm016-fpdlink-port1-csi2.dtbo
   imx95-phyflex-libra-rdk-vm017-csi1.dtbo
   imx95-phyflex-libra-rdk-vm017-csi2.dtbo
   imx95-phyflex-libra-rdk-vm017-fpdlink-port0-csi1.dtbo
   imx95-phyflex-libra-rdk-vm017-fpdlink-port0-csi2.dtbo
   imx95-phyflex-libra-rdk-vm017-fpdlink-port1-csi1.dtbo
   imx95-phyflex-libra-rdk-vm017-fpdlink-port1-csi2.dtbo
   imx95-phyflex-libra-rdk-vm020-csi1.dtbo
   imx95-phyflex-libra-rdk-vm020-csi2.dtbo
   imx95-phyflex-libra-rdk-vm020-fpdlink-port0-csi1.dtbo
   imx95-phyflex-libra-rdk-vm020-fpdlink-port0-csi2.dtbo
   imx95-phyflex-libra-rdk-vm020-fpdlink-port1-csi1.dtbo
   imx95-phyflex-libra-rdk-vm020-fpdlink-port1-csi2.dtbo
   imx95-phyflex-libra-rdk-vm024-csi1.dtbo
   imx95-phyflex-libra-rdk-vm024-csi2.dtbo

.. _imx95-libra-head-ubootexternalenv:
.. include:: /bsp/dt-overlays-ampliphy-boot.rsti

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
:linux-phytec-imx:`tree/v6.18.20-2.0.0-phy7/arch/arm64/boot/dts/freescale/imx95-phyflex-fpsc-g-som.dtsi#L299`

.. _imx95-libra-head-network:

Ethernet
--------

|sbc|-|soc| provides three ethernet interfaces. Gigabit Ethernet is provided
by our module and board. Additionally there is a 10Gbit Ethernet. Currently
only the Gigabit Ethernet ports are supported (Ethernet1 and Ethernet2).

.. include:: /bsp/peripherals/network.rsti

.. include:: peripherals/wireless-network.rsti

.. include:: /bsp/peripherals/wireless-network.rsti

.. include:: ../peripherals/fuse.rsti
.. include:: /bsp/imx-common/peripherals/sd-card.rsti

DT configuration for the MMC (SD card slot) interface can be found here:
:linux-phytec-imx:`tree/v6.18.20-2.0.0-phy7/arch/arm64/boot/dts/freescale/imx95-phyflex-fpsc-g-som.dtsi#L738`

DT configuration for the eMMC interface can be found here:
:linux-phytec-imx:`tree/v6.18.20-2.0.0-phy7/arch/arm64/boot/dts/freescale/imx95-phyflex-fpsc-g-som.dtsi#L725`

.. include:: /bsp/peripherals/emmc.rsti

.. include:: /bsp/imx-common/peripherals/gpios.rsti

.. include:: /bsp/imx-common/peripherals/i2c-bus.rsti

General I²C bus configuration from SoM (e.g. |dt-som|.dtsi):
:linux-phytec-imx:`tree/v6.18.20-2.0.0-phy7/arch/arm64/boot/dts/freescale/imx95-phyflex-fpsc-g-som.dtsi#L179`

General I²C bus configuration from carrierboard (e.g. |dt-carrierboard|.dts)
:linux-phytec-imx:`tree/v6.18.20-2.0.0-phy7/arch/arm64/boot/dts/freescale/imx95-phyflex-libra-rdk.dts#L248`

.. include:: /bsp/peripherals/leds.rsti

CAN FD
------

The |sbc| has two flexCAN interfaces supporting CAN FD. They are supported by the
Linux standard CAN framework which builds upon the Linux network layer. Using
this framework, the CAN interfaces behave like an ordinary Linux network device,
with some additional features special to CAN. More information can be found in
the Linux Kernel
documentation: https://www.kernel.org/doc/html/latest/networking/can.html

.. include:: /bsp/peripherals/canfd.rsti

Device Tree CAN configuration of |dt-carrierboard|.dts:
:linux-phytec-imx:`tree/v6.18.20-2.0.0-phy7/arch/arm64/boot/dts/freescale/imx95-phyflex-libra-rdk.dts#L213`

RS232/RS485
-----------

.. include:: /bsp/peripherals/rs232.rsti

.. include:: /bsp/peripherals/rs485.rsti
.. include:: /bsp/peripherals/rs485-halfduplex.rsti

EEPROM
------

The system features three I2C EEPROM devices distributed across the SoM and
carrier board:

On the |som| SoM:

*  SoM Detection EEPROM (write-protected)

   *  Bus: I2C-5
   *  Address: 0x51
   *  Purpose: Factory configuration for SoM identification

*  User EEPROM

   *  Bus: I2C-5
   *  Address: 0x50
   *  Purpose: Available for user applications

Device Tree Reference for SoM EEPROMs:
:linux-phytec-imx:`tree/v6.18.20-2.0.0-phy7/arch/arm64/boot/dts/freescale/imx95-phyflex-fpsc-g-som.dtsi#L215`

And on the |sbc| carrier board:

*  Board Detection EEPROM

   *  Bus: I2C-2
   *  Address: 0x51
   *  Purpose: Reserved for carrier board identification

*  User EEPROM

   *  Bus: I2C-2
   *  Address: 0x52
   *  Purpose: Available for user applications

Device Tree Reference for Carrier Board:
:linux-phytec-imx:`tree/v6.18.20-2.0.0-phy7/arch/arm64/boot/dts/freescale/imx95-phyflex-libra-rdk.dts#L357`

.. include:: /bsp/imx-common/peripherals/eeprom.rsti

.. include:: /bsp/peripherals/rtc.rsti

DT representation for I²C RTCs:
:linux-phytec-imx:`tree/v6.18.20-2.0.0-phy7/arch/arm64/boot/dts/freescale/imx95-phyflex-fpsc-g-som.dtsi#L232`

And the additions on the carrierboard:
:linux-phytec-imx:`tree/v6.18.20-2.0.0-phy7/arch/arm64/boot/dts/freescale/imx95-phyflex-libra-rdk.dts#L454`

USB
---

The |kit| has two USB 2.0 type A ports (X16) that are configured as USB host
interface and one USB-C 3.0 DRP (Dual Role Port) (X18) that can act
as device or host. In Linux, the USB-C port will switch the role automatically
depending on what is plugged into the port. In U-Boot, the port will be
initialized as device or as host depending on the command that is used.

DT representation for USB-A Host Ports:
:linux-phytec-imx:`tree/v6.18.20-2.0.0-phy7/arch/arm64/boot/dts/freescale/imx95-phyflex-libra-rdk.dts#L519`

DT representation for USB-C DRP:
:linux-phytec-imx:`tree/v6.18.20-2.0.0-phy7/arch/arm64/boot/dts/freescale/imx95-phyflex-libra-rdk.dts#L524`

USB-Host
........

.. include:: /bsp/peripherals/usb-host.rsti

.. include:: /bsp/peripherals/usb-device.rsti

.. include:: /bsp/peripherals/usb-device-uboot.rsti

Audio
-----

The |sbc| supports audio playback via the TI TLV320AIC3007 audio codec on the
PEB-AV-10 expansion board. On the AV-Connector there is a 3.5mm headset jack
with OMTP-standard and an 8-pin header. The 8-pin header contains a mono
speaker, headphones, and line in signals.

.. include:: /bsp/peripherals/audio.rsti

Device Tree Audio configuration:
:linux-phytec-imx:`tree/v6.18.20-2.0.0-phy7/arch/arm64/boot/dts/freescale/imx95-phyflex-libra-rdk-peb-av-10.dtsi#L50`

.. include:: /bsp/peripherals/video.rsti

.. include:: peripherals/display.rsti

.. include:: /bsp/peripherals/qt6.rsti

.. include:: /bsp/imx-common/peripherals/display.rsti

.. note::

   On current hardware (1618.2) the backlight brightness 0 will not turn off the
   backlight enable. Therefore the backlight will be set to max brightness on
   brightness level 0.

Device tree description of LVDS-1 can be found here:
:linux-phytec-imx:`tree/v6.18.20-2.0.0-phy7/arch/arm64/boot/dts/freescale/imx95-phyflex-libra-rdk-lvds.dtsi#L30`

.. include:: /bsp/imx8/peripherals/pm.rsti

.. include:: ../peripherals/tm.rsti

.. include:: /bsp/peripherals/pwm-fan.rsti

.. include:: /bsp/peripherals/tpm.rsti

.. include:: /bsp/peripherals/gpu.rsti
   :end-before: .. gpu-platform-specific-marker

.. include:: ../peripherals/gpu.rsti

.. include:: /bsp/peripherals/gpu.rsti
   :start-after: .. gpu-platform-specific-marker

.. include:: /bsp/peripherals/watchdog.rsti

.. include:: /bsp/imx-common/peripherals/power-key.rsti

.. include:: /bsp/peripherals/jtag.rsti
   :end-before: .. jtag-basic-functions-marker

.. warning::

   There are some limitations:

   -  Connecting to A55 core only works in U-Boot not in Linux
   -  Booting Linux will fail when J-Link is connected
   -  J-Link needs to be reconnected after board reset
   -  Connecting to M7 core does not work, as there is currently not running any
      application on it
   -  Need to use SWD target protocol for connecting (at least for M33 core).
      This is also used in |soc| example from Segger website.

.. include:: /bsp/peripherals/jtag.rsti
   :start-after: .. jtag-basic-functions-marker

.. warning::

   There are some limitations:

   -  According to Segger |soc| documentation, reset command does not actually
      trigger a core reset.
   -  Writing to memory does not work from M33 core.

.. +---------------------------------------------------------------------------+
.. | NXP Demos                                                                 |
.. +---------------------------------------------------------------------------+

.. include:: /bsp/imx-common/GoPoint/introduction.rsti

.. include:: /bsp/imx-common/GoPoint/ML_Benchmark.rsti
