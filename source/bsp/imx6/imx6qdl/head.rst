.. Download links
.. |dlpage-bsp| replace:: our BSP
.. _dlpage-bsp: https://www.phytec.de/bsp-download/?bsp=BSP-Yocto-Ampliphy-i.MX6-PD26.1.0
.. |dlpage-bsp-link| replace:: |dlpage-bsp|_
.. |dlpage-product| replace:: https://www.phytec.de/produkte/single-board-computer/phyboard-mira-imx6/#downloads
.. |dl-server| replace:: BSP downloads
.. _dl-server: https://download.phytec.de/Software/Linux/BSP-Yocto-i.MX6/
.. |dl-server-link| replace:: |dl-server|_
.. |dl-sdk| replace:: SDK downloads
.. _dl-sdk: https://download.phytec.de/Software/Linux/BSP-Yocto-i.MX6/BSP-Yocto-Ampliphy-i.MX6-PD26.1.0/sdk/ampliphy/
.. |dl-sdk-link| replace:: |dl-sdk|_
.. |link-image| replace:: https://download.phytec.de/Software/Linux/BSP-Yocto-i.MX6/BSP-Yocto-Ampliphy-i.MX6-PD26.1.0/images/ampliphy/phyboard-mira-imx6-3/phytec-qt6demo-image-phyboard-mira-imx6-3.rootfs.wic
.. |link-partup-package| replace:: https://download.phytec.de/Software/Linux/BSP-Yocto-i.MX6/BSP-Yocto-Ampliphy-i.MX6-PD26.1.0/images/ampliphy/phyboard-mira-imx6-3/phytec-qt6demo-image-phyboard-mira-imx6-3.rootfs.partup
.. |link-bsp-images| replace:: https://download.phytec.de/Software/Linux/BSP-Yocto-i.MX6/BSP-Yocto-Ampliphy-i.MX6-PD26.1.0/images/ampliphy/phyboard-mira-imx6-3/
.. _`static-pdf-dl`: ../../../_static/imx6-head.pdf

.. General Substitutions
.. |kit| replace:: **phyCORE-i.MX 6 Kit**
.. |sbc| replace:: phyBOARD-Mira
.. |soc| replace:: i.MX 6
.. |socfamily| replace:: i.MX 6
.. |som| replace:: phyCORE-|soc|
.. |led-names| replace:: phycore:green, user-led1, user-led2 and user-led3
.. |led-example| replace:: user-led1
.. |debug-uart| replace:: ttymxc1
.. |serial-uart| replace:: ttymxc2
.. |bluetooth-uart| replace:: UART3
.. |can0-interface| replace:: can0
.. |can-network-file| replace:: 11-can.network
.. |gpu-model| replace:: Vivante GC2000 (Dual/Quad) or GC880 (Solo/DualLite)

.. Linux Kernel
.. |kernel-defconfig| replace:: imx6_phytec_defconfig
.. |kernel-primary-ethernet| replace:: end0
.. |kernel-recipe-path| replace:: meta-phytec/recipes-kernel/linux/linux-phytec_*.bb
.. |kernel-repo-name| replace:: linux-phytec
.. |kernel-repo-url| replace:: https://github.com/phytec/linux-phytec
.. |kernel-socname| replace:: imx6
.. |kernel-tag| replace:: v6.18.58-phy1
.. |emmcdev| replace:: mmcblk3
.. |sdcarddev| replace:: mmcblk0

.. Bootloader
.. |bootloader-offset| replace:: 1
.. |barebox-hostname| replace:: phyCORE-i.MX6
.. |barebox-recipe-path| replace:: meta-phytec/recipes-bsp/barebox/barebox_*.bb
.. |barebox-repo-url| replace:: git://git.phytec.de/barebox
.. |barebox-tag| replace:: v2026.08.0-phy2
.. |barebox-defconfig| replace:: imx_v7_defconfig
.. |barebox-image| replace:: barebox-phytec-phycore-imx6q-som-nand-1gib
.. |emmcdev-barebox| replace:: mmc3
.. |sdcarddev-barebox| replace:: mmc0

.. RAUC
.. |rauc-manual| replace:: :ref:`RAUC Update & Device Management Manual <rauc-man-wrynose>`

.. Devicetree
.. |dt-carrierboard| replace:: imx6q-phytec-mira-rdk-nand
.. |dt-som| replace:: imx6qdl-phytec-phycore-som
.. |dt-somnetwork| replace:: :linux-phytec:`tree/v6.18.58-phy1/arch/arm/boot/dts/nxp/imx/imx6qdl-phytec-phycore-som.dtsi#L57`
.. |sbc-network| replace::
   The board-specific Ethernet configuration of the |sbc| can be found here:
   :linux-phytec:`tree/v6.18.58-phy1/arch/arm/boot/dts/nxp/imx/imx6q-phytec-mira-rdk-nand.dts#L30`.
   The module device tree describes the KSZ9031 Ethernet PHY. For modules
   populated with a KSZ9131 or ADIN1300 PHY, barebox automatically applies
   the matching device tree overlay (see
   :ref:`Device Tree Overlay <imx6-head-dt-overlays>`). This is not done
   when booting from SPI NOR Flash.

.. Yocto
.. |yocto-bsp-name| replace:: BSP-Yocto-i.MX6
.. _yocto-bsp-name: `dl-server`_
.. |yocto-codename| replace:: Wrynose
.. |yocto-distro| replace:: ampliphy
.. |yocto-imagename| replace:: phytec-qt6demo-image
.. |yocto-imageext| replace:: rootfs.wic
.. |yocto-machinename| replace:: phyboard-mira-imx6-3
.. |yocto-manifestname| replace:: BSP-Yocto-Ampliphy-i.MX6-PD26.1.0
.. |yocto-manifestname-y| replace:: BSP-Yocto-Ampliphy-i.MX6-PD26.1.y
.. |yocto-sdk-rev| replace:: BSP-Yocto-Ampliphy-i.MX6-PD26.1.0
.. |yocto-sdk-a-core| replace:: cortexa9t2hf-neon
.. |yocto-ref-manual| replace:: :ref:`Yocto Reference Manual (wrynose) <yocto-man-wrynose>`
.. |yocto-ref-manual-kernel-and-bootloader-conf| replace:: :ref:`Yocto Reference Manual <yocto-man-wrynose-kernel-and-bootloader-conf>`

.. Ref Substitutions
.. |ref-bootswitch| replace:: :ref:`bootmode switch (S2) <imx6-head-bootswitch>`
.. |ref-bsp-images| replace:: :ref:`BSP Images <imx6-head-images>`
.. |ref-emmc| replace:: :ref:`e.MMC Devices <imx6-head-emmc>`
.. |ref-dt| replace:: :ref:`device tree <imx6-head-device-tree>`
.. |ref-getting-started| replace:: :ref:`Getting Started <imx6-head-getting-started>`
.. |ref-supported-hardware| replace:: :ref:`Supported Hardware <imx6-head-supported-hardware>`
.. |ref-installing-os| replace:: :ref:`imx6-head-installing-os`
.. |ref-booting-usb| replace:: :ref:`imx6-head-booting-usb`
.. |ref-booting-spi-nor| replace:: :ref:`imx6-head-booting-spi-nor`
.. |ref-flash-nand| replace:: :ref:`imx6-head-flash-nand`
.. |ref-flash-nand-usb| replace:: :ref:`imx6-head-flash-nand-usb`
.. |ref-flash-nand-sd-card| replace:: :ref:`imx6-head-flash-nand-sd-card`
.. |ref-flash-nand-dfu| replace:: :ref:`imx6-head-flash-nand-dfu`
.. |ref-flash-emmc| replace:: :ref:`imx6-head-flash-emmc`
.. |ref-emmc-barebox-linux| replace:: :ref:`imx6-head-emmc-barebox-linux`
.. |ref-flash-spi-nor| replace:: :ref:`imx6-head-flash-spi-nor`
.. |ref-setup-network-host| replace:: :ref:`imx6-head-setup-network-host`
.. |ref-booting-network| replace:: :ref:`imx6-head-booting-network`
.. |ref-target-network| replace:: :ref:`imx6-head-target-network`
.. |ref-format-sd| replace:: :ref:`imx6-head-format-sd`
.. |ref-booting-custom| replace:: :ref:`imx6-head-booting-custom`
.. |ref-dt-expansions| replace:: :ref:`imx6-head-dt-expansions`
.. |ref-dt-overlays| replace:: :ref:`Device Tree Overlay <imx6-head-dt-overlays>`
.. |ref-leds| replace:: :ref:`imx6-head-leds`
.. |ref-display-resolution| replace:: :ref:`imx6-head-display-resolution`
.. |ref-mtd-partitions| replace:: :ref:`imx6-head-mtd-partitions`

.. _bsp-man-imx6-head:

======================
|yocto-manifestname-y|
======================

.. sectnum::

.. only:: html

   Documentation in pdf format: `Download <static-pdf-dl_>`_

The table below shows the Compatible BSPs for this manual:

==================== ================ ================ ================ ==============
Compatible BSPs      BSP Release Type Yocto Version    BSP Release Date BSP Status

==================== ================ ================ ================ ==============
|yocto-manifestname| Major            |yocto-codename| 2026/12/07       Released
==================== ================ ================ ================ ==============

.. include:: /bsp/intro.rsti
   :end-before: .. intro-prompt-note-marker

.. note::

   This document contains code examples that describe the communication with the
   board over the serial shell. The code examples lines begin with ``host:~$``,
   ``target:~$`` or ``barebox:/``. This describes where the commands are to be
   executed. Only after these keywords must the actual command be copied.

.. include:: /bsp/intro.rsti
   :start-after: .. intro-phytec-documentation-marker

.. _imx6-head-supported-hardware:

Supported Hardware
------------------

On our web page, you can see all supported Machines with the available Article
Numbers for this release: |yocto-manifestname| `download <dlpage-bsp_>`_.

If you choose a specific **Machine Name** in the section **Supported Machines**,
you can see which **Article Numbers** are available under this machine and also
a short description of the hardware information. In case you only have
the **Article Number** of your hardware, you can leave the **Machine
Name** drop-down menu empty and only choose your **Article Number**. Now it
should show you the necessary **Machine Name** for your specific hardware.

This release supports the following machines:

======================== ==================================================
Machine Name             Description
======================== ==================================================
phyboard-mira-imx6-3     phyBOARD-Mira full-featured i.MX 6 Quad, 1 GB RAM,
                         NAND
phyboard-mira-imx6-5     phyBOARD-Mira full-featured i.MX 6 Quad, 2 GB RAM,
                         8 GB e.MMC
phyboard-mira-imx6-14    phyBOARD-Mira full-featured i.MX 6 DualLite, 1 GB
                         RAM, 4 GB e.MMC
======================== ==================================================

The machine configuration files can also be found in the BSP under
``meta-phytec/conf/machine/*.conf``. They list the article numbers of the
supported hardware, e.g. ``phyboard-mira-imx6-3.conf``:

.. code-block::

   #@TYPE: Machine
   #@NAME: phyboard-mira-imx6-3
   #@DESCRIPTION: PHYTEC phyBOARD-Mira full-featured i.MX6 Quad, 1GB RAM, NAND
   #@ARTICLENUMBERS: PB-01501-002.A2, PBA-C-06-002.A2, PCM-058-33230C0I.A3

The machine ``phyboard-mira-imx6-3`` represents the PBA-C-06-002.A2 (Kit)
carrier board with the PCM-058-33230C0I.A3 SoM.

.. +---------------------------------------------------------------------------+
.. Getting Started
.. +---------------------------------------------------------------------------+

.. _imx6-head-getting-started:

Getting Started
===============

The |som| boots from its on-board flash (NAND Flash or e.MMC) by default. You
can get all images from the |dl-server-link| page. This chapter explains how to
flash a BSP image to an SD card and how to start the board from it.

.. include:: /bsp/getting-started.rsti
   :start-after: .. getting-started-intro-marker
   :end-before: .. getting-started-bmaptool-warning-marker

.. warning::
   *bmaptool* only overwrites the areas of an SD card where image data is
   located. This means that a previously written barebox environment may still
   be available after writing the image.

.. include:: /bsp/getting-started.rsti
   :start-after: .. getting-started-partup-marker
   :end-before: .. getting-started-partup-note-marker

.. note::
   The partup packages of this BSP do not erase a previously written barebox
   environment either. To start with the default environment, erase it in
   barebox:

   .. code-block::
      :substitutions:

      barebox:/ erase /dev/|sdcarddev-barebox|.barebox-environment

.. include:: /bsp/getting-started.rsti
   :start-after: .. getting-started-dd-marker

First Start-up
--------------

*  To boot from an SD card, the |ref-bootswitch| needs to be set to the
   following position:

   .. image:: /bsp/images/dipswitch-1-1.svg
      :scale: 400%

*  Insert the SD card.
*  Connect the target and the host with the debug UART (|debug-uart|).
*  Power up the board.

.. +---------------------------------------------------------------------------+
.. Building the BSP
.. +---------------------------------------------------------------------------+

.. include:: /bsp/building-bsp.rsti

.. _imx6-head-images:

*  **barebox.bin**: barebox bootloader image
*  **barebox.config**: barebox configuration
*  **zImage**: Linux kernel image
*  **zImage.config**: Kernel configuration
*  **oftree**: Default kernel device tree
*  **imx6\*-phytec-\*.dtb**: Kernel device tree files
*  **imx6\*-phytec-\*.dtbo**: Kernel device tree overlay files
*  **phytec-qt6demo-image-phyboard-mira-imx6-3.rootfs.tar.gz**: Root filesystem
*  **phytec-qt6demo-image-phyboard-mira-imx6-3.rootfs.ubifs**: Root filesystem
   image for NAND Flash
*  **phytec-qt6demo-image-phyboard-mira-imx6-3.rootfs.wic**: SD card image
*  **phytec-qt6demo-image-phyboard-mira-imx6-3.rootfs.partup**: partup package

.. +---------------------------------------------------------------------------+
.. Installing the OS
.. +---------------------------------------------------------------------------+

.. _imx6-head-installing-os:

.. include:: ../installing-os.rsti
   :end-before: .. installing-os-bootmode-switch-marker

Bootmode Switch (S2)
--------------------

The |sbc| features a boot switch with a single port to select the |som|
bootsource.

.. _imx6-head-bootswitch:
.. include:: bootmode-switch.rsti

.. include:: ../installing-os.rsti
   :start-after: .. installing-os-bootmode-switch-marker
   :end-before: .. installing-os-booting-usb-marker

.. _imx6-head-booting-usb:

.. include:: ../installing-os.rsti
   :start-after: .. installing-os-booting-usb-marker
   :end-before: .. installing-os-booting-spi-nor-marker

.. _imx6-head-booting-spi-nor:

.. include:: ../installing-os.rsti
   :start-after: .. installing-os-booting-spi-nor-marker
   :end-before: .. installing-os-flash-nand-marker

.. _imx6-head-flash-nand:

.. include:: ../installing-os.rsti
   :start-after: .. installing-os-flash-nand-marker
   :end-before: .. installing-os-flash-nand-usb-marker

.. _imx6-head-flash-nand-usb:

.. include:: ../installing-os.rsti
   :start-after: .. installing-os-flash-nand-usb-marker
   :end-before: .. installing-os-flash-nand-sd-card-marker

.. _imx6-head-flash-nand-sd-card:

.. include:: ../installing-os.rsti
   :start-after: .. installing-os-flash-nand-sd-card-marker
   :end-before: .. installing-os-flash-nand-dfu-marker

.. _imx6-head-flash-nand-dfu:

.. include:: ../installing-os.rsti
   :start-after: .. installing-os-flash-nand-dfu-marker
   :end-before: .. installing-os-flash-emmc-marker

.. _imx6-head-flash-emmc:

.. include:: ../installing-os.rsti
   :start-after: .. installing-os-flash-emmc-marker
   :end-before: .. installing-os-emmc-barebox-linux-marker

.. _imx6-head-emmc-barebox-linux:

.. include:: ../installing-os.rsti
   :start-after: .. installing-os-emmc-barebox-linux-marker
   :end-before: .. installing-os-flash-spi-nor-marker

.. _imx6-head-flash-spi-nor:

.. include:: ../installing-os.rsti
   :start-after: .. installing-os-flash-spi-nor-marker

.. +---------------------------------------------------------------------------+
.. Development
.. +---------------------------------------------------------------------------+

.. _imx6-head-development:

Development
===========

.. include:: ../development.rsti
   :end-before: .. development-setup-network-host-marker

.. _imx6-head-setup-network-host:

.. include:: ../development.rsti
   :start-after: .. development-setup-network-host-marker
   :end-before: .. development-booting-network-marker

.. _imx6-head-booting-network:

.. include:: ../development.rsti
   :start-after: .. development-booting-network-marker
   :end-before: .. development-target-network-marker

.. _imx6-head-target-network:

.. include:: ../development.rsti
   :start-after: .. development-target-network-marker
   :end-before: .. development-manifests-marker

.. include:: /bsp/development/development_manifests.rsti

.. _imx6-head-format-sd:

.. include:: ../development.rsti
   :start-after: .. development-manifests-marker
   :end-before: .. development-booting-custom-marker

.. _imx6-head-booting-custom:

.. include:: ../development.rsti
   :start-after: .. development-booting-custom-marker

.. +---------------------------------------------------------------------------+
.. DEVICE TREE
.. +---------------------------------------------------------------------------+

.. _imx6-head-device-tree:

.. include:: /bsp/device-tree.rsti

.. _imx6-head-dt-overlays:

.. code-block::

   imx6-phytec-mira-cam-lvds.dtbo
   imx6-phytec-mira-leds-gpio.dtbo
   imx6-phytec-mira-leds-pca9533.dtbo
   imx6-phytec-mira-vm009.dtbo
   imx6-phytec-mira-vm010-bw.dtbo
   imx6-phytec-mira-vm010-col.dtbo
   imx6-phytec-mira-vm011-bw.dtbo
   imx6-phytec-mira-vm011-col.dtbo
   imx6-phytec-mira-vm016.dtbo
   imx6-phytec-phycore-phy-adin1300.dtbo
   imx6-phytec-phycore-phy-ksz9131.dtbo
   imx6dl-phytec-mira-peb-av-18.dtbo
   imx6q-phytec-mira-peb-av-18.dtbo

.. include:: ../dt-overlays.rsti

.. _imx6-head-dt-expansions:

.. include:: device-tree.rsti

.. +---------------------------------------------------------------------------+
.. ACCESSING PERIPHERALS
.. +---------------------------------------------------------------------------+

.. include:: /bsp/peripherals/introduction.rsti
   :end-before: .. peripherals-intro-dt-path-marker

To achieve maximum software reuse, the Linux kernel offers a sophisticated
infrastructure that layers software components into board-specific parts. The
BSP tries to modularize the kit features as much as possible. When a customized
baseboard or even a customer-specific module is developed, most of the software
support can be reused without error-prone copy-and-paste. The kernel code
corresponding to the boards can be found in device trees (DT) in the kernel
repository under ``arch/arm/boot/dts/nxp/imx/*.dts*``.

.. include:: /bsp/peripherals/introduction.rsti
   :start-after: .. peripherals-intro-dt-path-end-marker

.. include:: /bsp/imx-common/peripherals/pin-muxing.rsti

Refer to the NXP |soc| Reference Manuals for the Solo/DualLite
(https://www.nxp.com/docs/en/reference-manual/IMX6SDLRM.pdf) and the Dual/Quad
(https://www.nxp.com/docs/en/reference-manual/IMX6DQRM.pdf) variants.

The following is an example of the pin muxing of the UART2 device in
``imx6qdl-phytec-mira.dtsi``:

.. code-block:: dts

   pinctrl_uart2: uart2grp {
           fsl,pins = <
                   MX6QDL_PAD_EIM_D26__UART2_TX_DATA       0x1b0b1
                   MX6QDL_PAD_EIM_D27__UART2_RX_DATA       0x1b0b1
           >;
   };

The first part of the string MX6QDL_PAD_EIM_D26__UART2_TX_DATA names the pad
(in this example EIM_D26). The second part of the string (UART2_TX_DATA) is the
desired muxing option for this pad. The pad setting value (hex value on the
right) is explained in
``Documentation/devicetree/bindings/pinctrl/fsl,imx35-pinctrl.yaml`` of the
Linux kernel. In this example, the pad setting value 0x1b0b1 configures the pin
with PAD_CTL_HYS, PAD_CTL_SRE_FAST, PAD_CTL_DSE_40ohm, PAD_CTL_SPEED_MED,
PAD_CTL_PUS_100K_UP, PAD_CTL_PUE and PAD_CTL_PKE.

The muxing options are defined in ``arch/arm/boot/dts/nxp/imx/imx6q-pinfunc.h``
for the |soc| Dual/Quad and in ``arch/arm/boot/dts/nxp/imx/imx6dl-pinfunc.h``
for the |soc| Solo/DualLite.

The device tree representation for UART2 pinmuxing:
:linux-phytec:`tree/v6.18.58-phy1/arch/arm/boot/dts/nxp/imx/imx6qdl-phytec-mira.dtsi#L385`

.. include:: ../peripherals/serial.rsti

The device tree representation for UART2 (|debug-uart|):
:linux-phytec:`tree/v6.18.58-phy1/arch/arm/boot/dts/nxp/imx/imx6qdl-phytec-mira.dtsi#L244`

.. note::

   The RS-232 and RS-485 examples below use UART3 (|serial-uart|). UART3 is
   also used for Bluetooth on the PEB-WLBT-05. When the PEB-WLBT-05 expansion
   is enabled, UART3 is not available as RS-232 or RS-485 interface.

.. include:: /bsp/peripherals/rs232.rsti

The device tree representation for RS232:
:linux-phytec:`tree/v6.18.58-phy1/arch/arm/boot/dts/nxp/imx/imx6qdl-phytec-mira.dtsi#L250`

RS485
.....

The |sbc| can also provide an RS-485 interface derived from UART3. Up to BSP
PD25, the kernel provided the device tree
``imx6q-phytec-mira-ff-rdk-nand-rs485.dts`` for this. It is not available in
kernel 6.18, and there is no device tree overlay for RS-485. To use RS-485, add
the configuration shown below (taken from that device tree) to your own board
device tree, e.g. based on ``imx6q-phytec-mira-rdk-nand.dts``. In RS-485 mode,
the pin EIM_D23 (CTS in the default UART3 configuration) is used as a GPIO to
control the transceiver direction (``rts-gpios``).

The default UART3 configuration in ``imx6qdl-phytec-mira.dtsi``:

.. code-block:: dts

   &iomuxc {
           pinctrl_uart3: uart3grp {
                   fsl,pins = <
                           MX6QDL_PAD_EIM_EB3__UART3_RTS_B         0x1b0b1
                           MX6QDL_PAD_EIM_D23__UART3_CTS_B         0x1b0b1
                           MX6QDL_PAD_EIM_D24__UART3_TX_DATA       0x1b0b1
                           MX6QDL_PAD_EIM_D25__UART3_RX_DATA       0x1b0b1
                   >;
           };
   };

   &uart3 {
           pinctrl-names = "default";
           pinctrl-0 = <&pinctrl_uart3>;
           uart-has-rtscts;
           status = "disabled";
   };

The RS-485 configuration for your own board device tree:

.. code-block:: dts

   &iomuxc {
           pinctrl_uart3: uart3grp {
                   fsl,pins = <
                           MX6QDL_PAD_EIM_D23__GPIO3_IO23          0x1a0b1
                           MX6QDL_PAD_EIM_D24__UART3_TX_DATA       0x1b0b1
                           MX6QDL_PAD_EIM_D25__UART3_RX_DATA       0x1b0b1
                   >;
           };
   };

   &uart3 {
           rts-gpios = <&gpio3 23 GPIO_ACTIVE_HIGH>;
           linux,rs485-enabled-at-boot-time;
           rs485-rts-active-high;
           status = "okay";
   };

For easy testing, configure the RS-485 port:

.. code-block:: console
   :substitutions:

   target:~$ stty -F /dev/|serial-uart| raw -echo -echoe -echok -echoctl -echoke 115200

Now you can ``echo`` and ``cat`` data to and from /dev/|serial-uart|.

.. _imx6-head-network:

Ethernet
--------

The |sbc| provides one Gigabit Ethernet interface.

.. include:: /bsp/peripherals/network.rsti
   :end-before: .. u-boot-network-environment-marker

.. include:: ../peripherals/barebox-network.rsti

.. include:: /bsp/peripherals/network.rsti
   :start-after: .. kernel-network-environment-marker

.. include:: /bsp/peripherals/ntp.rsti

WLAN/Bluetooth
--------------

The BSP supports the Ezurio (formerly Laird Connectivity) Sterling-LWB
Bluetooth and Wi-Fi combo module in client and Access Point (AP) mode using WEP,
WPA and WPA2 encryption. More information about the module can be found at
https://www.ezurio.com/wireless-modules/wifi-modules-bluetooth/sterling-lwb-24-ghz-wifi-4-bt-51-module

This BSP uses the firmware provided by the module vendor Ezurio. The firmware is
installed by the recipe *ezurio-sterling-firmware* (meta-phytec) and can be
downloaded as an archive from:
https://github.com/Ezurio/SonaIF-Release-Packages/releases/download/LRD-REL-12.103.0.5/summit-lwb-etsi-firmware-12.103.0.5.tar.bz2

The following binaries are used:

.. code-block::

   BCM43430A1.hcd
   brcmfmac43430-sdio.txt
   brcmfmac43430-sdio.bin
   brcmfmac43430-sdio.clm_blob

The Linux kernel driver selects the right firmware. The radio chipset settings
are defined in the ``brcmfmac43430-sdio.txt`` file and are read and set to the
radio's internal NVRAM.

PEB-WLBT-05 on |sbc|
....................

The current BSP supports the expansion board PEB-WLBT-05 with the Sterling-LWB
Bluetooth and Wi-Fi combo module on the |sbc|.

.. warning::

   To use the expansion board PEB-WLBT-05 on the |sbc|, hardware modifications
   are required. These are implemented on the |sbc| with article number
   PB-01501-1201I.

To enable the Wi-Fi expansion board on the |sbc|, perform the following steps:

*  Start the board and stop in the bootloader shell.
*  Edit the file ``/env/config-expansions``:

   .. code-block::

      barebox:/ edit /env/config-expansions

*  In the file, remove the ``#`` character in the line:

   .. code-block::

      . /env/expansions/imx6qdl-phytec-peb-wlbt-05

*  Press **CTRL+D** and save the environment:

   .. code-block::

      barebox:/ saveenv

*  Now boot the kernel:

   .. code-block::

      barebox:/ boot

After enabling the Wi-Fi module on the expansion board and booting the kernel,
you should see output on your console similar to the following:

.. code-block::

   brcmfmac: brcmf_fw_alloc_request: using brcm/brcmfmac43430-sdio for chip BCM43430/1
   brcmfmac: brcmf_c_preinit_dcmds: Firmware: BCM43430/1 wl0: Nov 22 2023 02:59:44 version 7.45.98.132 (9648780 CY) FWID 01-60cc8ea6

.. include:: /bsp/peripherals/wireless-network.rsti
   :end-before: .. bluetooth_chapter_start_label

The Sterling-LWB supports Bluetooth 5.1. The Bluetooth firmware
(``BCM43430A1.hcd``) is provided by Ezurio together with the Wi-Fi firmware.

The DT representation of the Bluetooth UART on the PEB-WLBT-05 can be found
here:
:linux-phytec:`tree/v6.18.58-phy1/arch/arm/boot/dts/nxp/imx/imx6qdl-phytec-mira-peb-wlbt-05.dtsi#L25`

.. include:: /bsp/peripherals/wireless-network.rsti
   :start-after: .. bluetooth_chapter_start_label

Adapt Bluetooth Settings
........................

*  To change the name of the HCI device:

   .. code-block:: console

      target:~$ hciconfig hci0 name <name>

*  To change the device class of the Bluetooth device:

   .. code-block:: console

      target:~$ hciconfig hci0 class <hex number>

.. include:: ../peripherals/sd-card.rsti

DT configuration for the MMC (SD card and e.MMC) interfaces can be found here:

*  SD card:
   :linux-phytec:`tree/v6.18.58-phy1/arch/arm/boot/dts/nxp/imx/imx6qdl-phytec-mira.dtsi#L271`
*  e.MMC:
   :linux-phytec:`tree/v6.18.58-phy1/arch/arm/boot/dts/nxp/imx/imx6qdl-phytec-phycore-som.dtsi#L218`

.. _imx6-head-emmc:

.. include:: /bsp/peripherals/emmc.rsti
   :end-before: .. emmc_boot_partitions_layout_label

.. include:: ../peripherals/emmc-barebox.rsti
   :end-before: .. emmc-barebox-boot-partitions-marker

.. include:: /bsp/peripherals/emmc.rsti
   :start-after: .. emmc_boot_partitions_redundant_label

.. include:: ../peripherals/emmc-barebox.rsti
   :start-after: .. emmc-barebox-boot-partitions-marker

.. include:: ../peripherals/emmc-tools.rsti

.. include:: ../peripherals/nand.rsti

The kernel device tree configuration of the NAND Flash interface can be found
here:
:linux-phytec:`tree/v6.18.58-phy1/arch/arm/boot/dts/nxp/imx/imx6qdl-phytec-phycore-som.dtsi#L79`

.. _imx6-head-mtd-partitions:

.. include:: ../peripherals/mtd-partitions.rsti

.. include:: ../peripherals/spi-nor.rsti

The definition of the SPI master node in the kernel device tree can be found
here:
:linux-phytec:`tree/v6.18.58-phy1/arch/arm/boot/dts/nxp/imx/imx6qdl-phytec-phycore-som.dtsi#L43`

.. include:: ../peripherals/gpios.rsti

The following example shows the muxing of GPIO4_15 in the ``pinctrl_hog``
group:

.. code-block:: dts

   &iomuxc {
           pinctrl-names = "default";
           pinctrl-0 = <&pinctrl_hog>;

           pinctrl_hog: hoggrp {
                   fsl,pins = <
                           MX6QDL_PAD_KEY_ROW4__GPIO4_IO15         0x1b0b0
                   >;
           };
   };

.. include:: ../peripherals/keys.rsti

The device tree configuration of the keys on the PEB-EVAL-01 can be found here:
:linux-phytec:`tree/v6.18.58-phy1/arch/arm/boot/dts/nxp/imx/imx6qdl-phytec-mira-peb-eval-01.dtsi#L10`

.. _imx6-head-leds:

.. include:: /bsp/peripherals/leds.rsti

.. include:: leds.rsti

.. include:: /bsp/imx-common/peripherals/i2c-bus.rsti

General I²C3 bus configuration (|dt-som|.dtsi):
:linux-phytec:`tree/v6.18.58-phy1/arch/arm/boot/dts/nxp/imx/imx6qdl-phytec-phycore-som.dtsi#L86`

General I²C1 bus configuration (imx6qdl-phytec-mira.dtsi):
:linux-phytec:`tree/v6.18.58-phy1/arch/arm/boot/dts/nxp/imx/imx6qdl-phytec-mira.dtsi#L157`

EEPROM
------

The |som| is populated with an I²C EEPROM (bus: I²C3, address: 0x50).

I²C EEPROM access
.................

.. warning::

   With RAUC, the EEPROM is used to hold the barebox state information. In this
   case, the first 256 bytes of the EEPROM (partition *update-eeprom*) are
   reserved and can no longer be used for user-specific purposes.

EEPROM reading and writing in barebox
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

In barebox, the EEPROM is available as the device ``/dev/eeprom0``. To print
its first 32 bytes, use:

.. code-block::

   barebox:/ md -s /dev/eeprom0 0+0x20

.. include:: /bsp/peripherals/eeprom.rsti
   :start-after: .. eeprom-linux-marker
   :end-before: .. eeprom-som-detection-marker

On the |som|, the sysfs path of the EEPROM is
``/sys/class/i2c-dev/i2c-2/device/2-0050/eeprom``.

DT representation of the EEPROM in |dt-som|.dtsi:
:linux-phytec:`tree/v6.18.58-phy1/arch/arm/boot/dts/nxp/imx/imx6qdl-phytec-phycore-som.dtsi#L95`

.. include:: /bsp/peripherals/rtc.rsti
   :end-before: .. rtc_name_example_start_label

*  You will get:

   .. code-block::

      rtc-m41t80 0-0068
      da9063-rtc da9062-rtc
      snvs_rtc 20cc000.snvs:snvs-rtc-lp

.. include:: /bsp/peripherals/rtc.rsti
   :start-after: .. rtc_name_example_end_label
   :end-before: .. rtc_wakealarm_start_label

As the time is set according to the value of ``rtc0`` during system boot,
``rtc0`` should always be the RTC that is backed up. On the |sbc|, ``rtc0`` is
the RV-4162 I²C RTC on the carrier board. The RTC of the PMIC on the |som| is
``rtc1`` and the RTC of the SoC is ``rtc2``.

The RTC aliases are defined in |dt-som|.dtsi:
:linux-phytec:`tree/v6.18.58-phy1/arch/arm/boot/dts/nxp/imx/imx6qdl-phytec-phycore-som.dtsi#L11`
and imx6qdl-phytec-mira.dtsi:
:linux-phytec:`tree/v6.18.58-phy1/arch/arm/boot/dts/nxp/imx/imx6qdl-phytec-mira.dtsi#L9`

DT representation for I²C RTCs:
:linux-phytec:`tree/v6.18.58-phy1/arch/arm/boot/dts/nxp/imx/imx6qdl-phytec-mira.dtsi#L191`

USB Host Controller
-------------------

The USB controller of the |soc| SoC provides a low-cost connectivity solution
for numerous consumer portable devices by providing a mechanism for data
transfer between USB devices with a line/bus speed of up to 480 Mbps (HighSpeed
'HS'). The |sbc| uses two of its USB controller cores, each connected to a USB
2.0 PHY: an On-The-Go (OTG) core, capable of acting as a USB peripheral device
or a USB host, and a host-only core.

.. include:: /bsp/peripherals/usb-host.rsti
   :end-before: .. usb-host-u-boot-marker

DT representation for USB Host:
:linux-phytec:`tree/v6.18.58-phy1/arch/arm/boot/dts/nxp/imx/imx6qdl-phytec-mira.dtsi#L257`

.. include:: ../peripherals/usb-host-barebox.rsti

.. include:: /bsp/peripherals/usb-otg.rsti

DT representation for USB OTG:
:linux-phytec:`tree/v6.18.58-phy1/arch/arm/boot/dts/nxp/imx/imx6qdl-phytec-mira.dtsi#L263`

.. include:: ../peripherals/can.rsti

Device Tree CAN configuration of |dt-carrierboard|.dts:
:linux-phytec:`tree/v6.18.58-phy1/arch/arm/boot/dts/nxp/imx/imx6q-phytec-mira-rdk-nand.dts#L26`

.. include:: /bsp/peripherals/pcie.rsti

Device Tree PCIe configuration of imx6qdl-phytec-mira.dtsi:
:linux-phytec:`tree/v6.18.58-phy1/arch/arm/boot/dts/nxp/imx/imx6qdl-phytec-mira.dtsi#L230`

Audio
-----

The |sbc| supports audio playback via HDMI. The ALSA command line tools
(``aplay``, ``amixer``, ``alsamixer`` and others) are not part of the BSP
images. To use the examples below, add the package *alsa-utils* to your image,
e.g. in your ``local.conf``:

.. code-block::

   IMAGE_INSTALL:append = " alsa-utils"

.. include:: /bsp/peripherals/audio.rsti
   :end-before: .. audio_recording_devices_start_label

.. include:: /bsp/peripherals/audio.rsti
   :start-after: .. audio_playback_start_label
   :end-before: .. audio_capture_start_label

.. include:: ../peripherals/video.rsti

Display
-------

The |sbc| supports displays connected via HDMI, LVDS and the parallel display
interface of the PHYTEC display adapters (e.g. PEB-AV-02, PEB-AV-18). Displays
other than HDMI need to be enabled first (see |ref-dt-expansions| and
|ref-dt-overlays|).

.. include:: ../peripherals/display.rsti
   :end-before: .. display-resolution-marker

.. _imx6-head-display-resolution:

.. include:: ../peripherals/display.rsti
   :start-after: .. display-resolution-marker

.. include:: /bsp/qt6.rsti

.. include:: /bsp/imx-common/peripherals/display.rsti

.. include:: ../peripherals/touchscreen.rsti
   :end-before: .. touchscreen-resistive-marker

The DT representation of the touchscreen on the PEB-AV-02 can be found here:
:linux-phytec:`tree/v6.18.58-phy1/arch/arm/boot/dts/nxp/imx/imx6qdl-phytec-mira-peb-av-02.dtsi#L58`

.. include:: ../peripherals/touchscreen.rsti
   :start-after: .. touchscreen-resistive-marker

.. include:: /bsp/peripherals/gpu.rsti
   :end-before: .. gpu-platform-specific-marker

The 3D GPU is supported by the open-source *etnaviv* kernel driver and Mesa,
which provide OpenGL ES 2.0. The 2D GPU (GC320) is also bound by *etnaviv*. The
OpenVG GPU (GC355) of the |soc| Dual/Quad is not supported.

.. include:: /bsp/peripherals/gpu.rsti
   :start-after: .. gpu-platform-specific-marker

The benchmark prints the GPU used, e.g. on an |soc| Quad:

.. code-block::

   GL_VENDOR:      Mesa
   GL_RENDERER:    Vivante GC2000 rev 5108
   GL_VERSION:     OpenGL ES 2.0 Mesa 26.0.5

.. include:: ../peripherals/pm.rsti

.. include:: ../peripherals/tm.rsti

.. include:: ../peripherals/watchdog.rsti

.. include:: ../peripherals/ocotp-ctrl.rsti
