.. Download links
.. |dlpage-bsp| replace:: our BSP
.. _dlpage-bsp: https://www.phytec.de/bsp-download/?bsp=BSP-Yocto-Ampliphy-AM62Lx-PD26.1.0
.. |dlpage-bsp-link| replace:: |dlpage-bsp|_
.. |dlpage-product| replace:: https://www.phytec.de/produkte/system-on-modules/phyflex-am62lx-fpsc/#downloads/
.. |dl-server| replace:: BSP downloads
.. _dl-server: https://download.phytec.de/Software/Linux/BSP-Yocto-AM62Lx/
.. |dl-server-link| replace:: |dl-server|_
.. |dl-sdk| replace:: SDK downloads
.. _dl-sdk: https://download.phytec.de/Software/Linux/BSP-Yocto-AM62Lx/BSP-Yocto-Ampliphy-AM62Lx-PD26.1.0/sdk/ampliphy-vendor/
.. |dl-sdk-link| replace:: |dl-sdk|_
.. |link-image| replace:: https://download.phytec.de/Software/Linux/BSP-Yocto-AM62Lx/BSP-Yocto-Ampliphy-AM62Lx-PD26.1.0/images/ampliphy-vendor/am62lxx-phyflex-libra-rdk-3/phytec-qt6demo-image-am62lxx-phyflex-libra-rdk-3.rootfs.wic.xz
.. |link-partup-package| replace:: https://download.phytec.de/Software/Linux/BSP-Yocto-AM62Lx/BSP-Yocto-Ampliphy-AM62Lx-PD26.1.0/images/ampliphy-vendor/am62lxx-phyflex-libra-rdk-3/phytec-qt6demo-image-am62lxx-phyflex-libra-rdk-3.rootfs.partup
.. |link-boot-tools| replace:: https://download.phytec.de/Software/Linux/BSP-Yocto-AM62Lx/BSP-Yocto-Ampliphy-AM62Lx-PD26.1.0/images/ampliphy-vendor/am62lxx-phyflex-libra-rdk-3/
.. |link-bsp-images| replace:: https://download.phytec.de/Software/Linux/BSP-Yocto-AM62Lx/BSP-Yocto-Ampliphy-AM62Lx-PD26.1.0/images/ampliphy-vendor/am62lxx-phyflex-libra-rdk-3/
.. _releasenotes: https://git.phytec.de/phy2octo/tree/releasenotes?h=am62lx
.. _`static-pdf-dl`: ../../../_static/am62l-fpsc-head.pdf

.. AM62Lx specific

.. General Substitutions
.. |kit| replace:: **phyFLEX-AM62L FPSC Kit**
.. |kit-ram-size| replace:: 2GiB
.. |sbc| replace:: Libra FPSC
.. |soc| replace:: AM62L
.. |socfamily| replace:: AM62
.. |som| replace:: phyFLEX-|soc| FPSC
.. |debug-uart| replace:: ttyS3
.. |serial-uart| replace:: ttyS1
.. |bluetooth-uart| replace:: UART3
.. |expansion-connector| replace:: X6
.. |vendor| replace:: TI

.. Linux Kernel
.. |kernel-defconfig| replace:: phytec_ti_defconfig
.. |kernel-primary-ethernet| replace:: end1
.. |kernel-recipe-path| replace:: meta-phytec/recipes-kernel/linux/linux-phytec-ti_*.bb
.. |kernel-repo-name| replace:: linux-phytec-ti
.. |kernel-repo-url| replace:: https://github.com/phytec/linux-phytec-ti
.. |kernel-socname| replace:: am62lx
.. |kernel-tag| replace:: v6.18.59-12.02.00.04-phy5
.. |emmcdev| replace:: mmcblk0
.. |led-names| replace:: blue, green and red
.. |led-example| replace:: red:

.. Bootloader
.. |u-boot-defconfig| replace:: am62lx_phyflex_fpsc_g_defconfig
.. |bootloader-offset| replace:: 32
.. |bootloader-offset-boot-part| replace:: 0
.. |u-boot-mmc-flash-offset| replace:: 0x40
.. |u-boot-emmc-devno| replace:: 0
.. |u-boot-recipe-path| replace:: meta-phytec/recipes-bsp/u-boot/u-boot-phytec-ti_*.bb
.. |u-boot-repo-name| replace:: u-boot-phytec-ti
.. |u-boot-repo-url| replace:: https://github.com/phytec/u-boot-phytec-ti
.. |emmcdev-uboot| replace:: mmc 0
.. |sdcarddev-uboot| replace:: mmc 1

.. AM62L specific
.. |u-boot-socname-config| replace:: PHYFLEX_AM62LX
.. |u-boot-tag| replace:: v2026.01-12.02.00.04-phy3

.. RAUC
.. |rauc-manual| replace:: L-1006e.A6 RAUC Update & Device Management Manual
.. _rauc-manual: https://www.phytec.de/cdocuments/?doc=F4DiM

.. Devicetree
.. |dt-carrierboard| replace:: k3-am62l3-phyflex-libra-rdk
.. |dt-vendor-dir| replace:: ``arch/arm64/boot/dts/ti/``
.. |dt-som| replace:: k3-am62l-phyflex-fpsc-g-som

.. AM62L specific
.. |dt-somnetwork| replace:: :linux-phytec-ti:`tree/v6.18.59-12.02.00.04-phy/arch/arm64/boot/dts/ti/k3-am62l-phyflex-fpsc-g-som.dtsi#L165`
.. |dt-gpio-expander| replace:: :linux-phytec-ti:`tree/v6.18.59-12.02.00.04-phy/arch/arm64/boot/dts/ti/k3-am62l3-phyflex-libra-rdk.dts#L329` (gpio_expander1)
   and :linux-phytec-ti:`tree/v6.18.59-12.02.00.04-phy/arch/arm64/boot/dts/ti/k3-am62l3-phyflex-libra-rdk.dts#L364` (gpio_expander2)

.. Yocto
.. |yocto-bootenv-link| replace:: :yocto-bootenv:`wrynose`
.. |yocto-bsp-name| replace:: BSP-Yocto-AM62Lx-FPSC
.. _yocto-bsp-name: `dl-server`_
.. |yocto-codename| replace:: Wrynose
.. |yocto-distro| replace:: ampliphy-vendor
.. |yocto-imagename| replace:: phytec-qt6demo-image
.. |yocto-imageext| replace:: rootfs.wic.xz
.. |yocto-machinename| replace:: am62lxx-phyflex-libra-rdk-3
.. |yocto-manifestname| replace:: BSP-Yocto-Ampliphy-AM62Lx-PD26.1.0
.. |yocto-manifestname-master| replace:: BSP-Yocto-Ampliphy-AM62Lx-master
.. |yocto-manifestname-y| replace:: BSP-Yocto-Ampliphy-AM62Lx-PD26.1.y
.. |yocto-ref-manual| replace:: :ref:`Yocto Reference Manual (wrynose) <yocto-man-wrynose>`
.. |yocto-ref-manual-kernel-and-bootloader-conf| replace:: :ref:`Yocto Reference Manual <yocto-man-wrynose-kernel-and-bootloader-conf>`
.. |yocto-sdk-rev| replace:: 6.0.5
.. |yocto-sdk-a-core| replace:: aarch64

.. Ref Substitutions
.. |ref-bootswitch| replace:: :ref:`bootmode switch (S1) <am62l-fpsc-head-bootswitch>`
.. |ref-bsp-images| replace:: :ref:`BSP Images <am62l-fpsc-head-images>`
.. |ref-debugusbconnector| replace:: :ref:`(X14) <am62l-fpsc-head-components>`
.. |ref-dt| replace:: :ref:`device tree <am62l-fpsc-head-device-tree>`
.. |ref-getting-started| replace:: :ref:`Getting Started <am62l-fpsc-head-getting-started>`
.. |ref-network| replace:: :ref:`Network Environment Customization <am62l-fpsc-head-network>`
.. |ref-setup-network-host| replace:: :ref:`Setup Network Host <am62l-fpsc-head-development>`
.. |ref-usb-otg| replace:: :ref:`X18 <am62l-fpsc-head-components>`
.. |ref-build-uboot| replace:: :ref:`Build U-Boot <am62l-fpsc-head-development-build-uboot>`
.. |ref-format-sd| replace:: :ref:`Resizing ext4 Root Filesystem  <am62l-fpsc-head-format-sd>`

.. AM62L specific
.. |sbc-network| replace::
   The device tree setup for the CPSW3G port where the PHY is populated
   on the |sbc| can be found here:
   :linux-phytec-ti:`tree/v6.18.59-12.02.00.04-phy/arch/arm64/boot/dts/ti/k3-am62l3-phyflex-libra-rdk.dts#L305`.

.. |ref-serial| replace:: :ref:`X27 <am62l-fpsc-head-components>`
.. |ref-S5| replace:: :ref:`S5 <am62l-fpsc-head-components>`
.. |ubootexternalenv| replace:: U-boot External Environment subsection of the
   :ref:`device tree overlay section <am62l-fpsc-head-ubootexternalenv>`
.. |weston-hdmi-mode| replace:: preferred
.. |eeprom-detect-bus| replace:: 1
.. |eeprom-detect-addr| replace:: 0x50
.. |eeprom-som-detect-area| replace:: 1024
.. |eeprom-som-detect-area-hex| replace:: 0x400

======================
|yocto-manifestname-y|
======================

.. sectnum::

.. only:: html

   Documentation in pdf format: `Download <static-pdf-dl_>`_

The table below shows the Compatible BSPs for this manual:

==================== ================ ================ ================= ==============
Compatible BSPs      BSP Release Type Yocto Version    BSP Release Date  BSP Status

==================== ================ ================ ================= ==============
|yocto-manifestname| Major            |yocto-codename| 2026/12/31        In Development
==================== ================ ================ ================= ==============

.. include:: /bsp/intro.rsti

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

.. _am62l-fpsc-head-components:
.. include:: components.rsti

.. +---------------------------------------------------------------------------+
.. Getting Started
.. +---------------------------------------------------------------------------+

.. _am62l-fpsc-head-getting-started:
.. include:: /bsp/getting-started.rsti

First Start-up
--------------

*  To boot from an SD card, the |ref-bootswitch| needs to be set to the following
   position:

   .. list-table::
      :header-rows: 1
      :stub-columns: 1

      *  -  PCB Revision

         -  1618.1a

         -  1618.3 and later

      *  -  SD card

         -  .. image:: /bsp/images/dipswitch-4-1000.svg
               :scale: 400%

         -  .. image:: /bsp/images/dipswitch-tristate-4-mpmp.svg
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
.. include:: /bsp/building-bsp.rsti
   :start-after: .. nxp-eula-marker

.. _am62l-fpsc-head-images:

*  **u-boot.img**: U-Boot bootloader image
*  **oftree**: Default kernel device tree
*  **tiboot3.bin**: First boot stage loaded by the ROM (TF-A BL1, DDR
   initialization)
*  **tispl.bin**: Second boot stage (TIFS, TF-A BL31, OP-TEE, U-Boot SPL)
*  **bl1.bin**: ARM Trusted Firmware binary
*  **bl31.bin**: ARM Trusted Firmware binary
*  **fitImage**: Linux kernel FIT image
*  **fitImage-its\*.its**
*  **Image**: Linux kernel image
*  **Image.config**: Kernel configuration
*  **k3-am62l3-phyflex-libra-rdk*.dtb**: Kernel device tree file
*  **phytec-qt6demo-image\*.tar.gz**: Root file system
*  **phytec-qt6demo-image\*.rootfs.wic.xz**: compressed SD card image

.. +---------------------------------------------------------------------------+
.. INSTALLING THE OS
.. +---------------------------------------------------------------------------+

Installing the OS
=================

Bootmode Switch (S1)
--------------------

.. tip::

   Hardware revision baseboard: 1618.3 (previous revision: 1618.1a)

The |sbc| features a boot switch with four individually switchable ports to
select the |som| default bootsource. From PCB revision 1618.3 the boot switch
is a tri-state switch; the previous revision 1618.1a used a two-position
switch.

.. _am62l-fpsc-head-bootswitch:
.. include:: bootmode-switch.rsti

.. include:: /bsp/ti-common/installing-os.rsti
   :end-before: .. rauc-marker

.. +---------------------------------------------------------------------------+
.. DEVELOPMENT
.. +---------------------------------------------------------------------------+

.. _am62l-fpsc-head-development:

Development
===========

.. include:: /bsp/ti-common/development/standalone_build_preface.rsti

.. warning::
   Using the SDK on older host distributions (e.g., Ubuntu 20.04 LTS) with Scarthgap TI-based BSPs
   can cause issues when building U-Boot or Linux kernel tools for host use. If you encounter an
   "undefined reference" error, a workaround is to prepend the host's binutils to the PATH.

   .. code-block:: console

      host$ export PATH=/usr/bin:$PATH

   Run this after sourcing the SDK *environment-setup* file.

   Note, SDK issue has not been observed on newer distributions, such as Ubuntu 22.04, which appear to work
   without requiring any modifications.

.. _am62l-fpsc-head-development-build-uboot:
.. include:: /bsp/ti-common/development/standalone_build_u-boot_binman.rsti
   :end-before: .. get-binaries-marker

Get the needed binaries
.......................

To build the bootloader, you need to **copy** these **files** to your |u-boot-repo-name|
**build directory**:

*  **Required binaries**:
      * bl1.bin
      * bl31.bin
      * TI firmware
      * tee.bin

If you already built our BSP with Yocto, you can get the
bl1.bin, bl31.bin, TI firmware and tee.bin from the directory mentioned
here: |ref-bsp-images|

Or you can download the files here: |link-boot-tools|

Build the bootloader
....................

Build tiboot3.bin, tispl.bin and u-boot.img:

   .. code-block:: console
      :substitutions:

      host:~/|u-boot-repo-name|$ make |u-boot-defconfig|
      host:~/|u-boot-repo-name|$ make BL1=/path/to/bl1.bin BL31=/path/to/bl31.bin TEE=/path/to/tee.bin BINMAN_INDIRS=/path/to/firmware

.. include:: /bsp/ti-common/development/standalone_build_u-boot_binman.rsti
   :start-after: .. get-binaries-marker
   :end-before: .. build-uboot-fixed-ram-size-marker
.. include:: /bsp/ti-common/development/standalone_build_kernel.rsti

.. include:: /bsp/development/host_network_setup.rsti
.. include:: /bsp/ti-common/development/netboot.rsti

.. include:: /bsp/development/development_manifests.rsti

.. _am62l-fpsc-head-format-sd:

.. include:: /bsp/development/format_sd-card.rsti

.. +---------------------------------------------------------------------------+
.. DEVICE TREE
.. +---------------------------------------------------------------------------+

.. _am62l-fpsc-head-device-tree:
.. include:: /bsp/device-tree.rsti

.. code-block::
   :substitutions:

   k3-am62l3-phyflex-libra-lvds-ac209.dtbo

.. _am62l-fpsc-head-ubootexternalenv:
.. include:: /bsp/dt-overlays.rsti

.. +---------------------------------------------------------------------------+
.. ACCESSING PERIPHERALS
.. +---------------------------------------------------------------------------+

.. include:: /bsp/peripherals/introduction.rsti

.. include:: /bsp/peripherals/pin-muxing.rsti

The following is an example of the pin muxing of the UART0 device in
|dt-carrierboard|.dts:

.. code-block::

   uart0_pins_default: uart0-default-pins {
      pinctrl-single,pins = <
         AM62LX_IOPAD(0x01b4, PIN_INPUT, 0)      /* (D13) UART0_RXD */
         AM62LX_IOPAD(0x01b8, PIN_OUTPUT, 0)     /* (C13) UART0_TXD */
      >;
      bootph-all;
   };

The first argument of the macro AM62LX_IOPAD(pa, val, muxmode) is the pad offset
address within the I/O controller (in this example 0x1b4, corresponding UART0_RXD).
The second argument (val) specifies the pad configuration, such as input/output
and pull-up/pull-down. Third argument (muxmode) selects the functional mux mode
for the pad, i.e. which peripheral signal is connected to it. In this case, 0
corresponds to the default mux option for UART0.

The device tree representation for UART0 pinmuxing:
:linux-phytec-ti:`tree/v6.18.59-12.02.00.04-phy/arch/arm64/boot/dts/ti/k3-am62l3-phyflex-libra-rdk.dts#L260`

RS232
-----

The FPSC Standard supports 3 UART units. On the |sbc|, TTL level signals
of UART0 (the standard console) and WKUP_UART0 are routed to a FT4232H UART
to USB converter expansion. This USB is brought out at USB-C connector X14.
UART4 is connected to a multi-protocol transceiver for RS-232 and RS-485,
available at pin header connector |ref-serial| at the RS-232 level,
or at the RS-485 level. The muxing of the used transceivers is done by switch
|ref-S5| on the baseboard.
For more information about the correct setup please refer to the |som|/|sbc|
Hardware Manual section UARTs. The switch |ref-S5| need to be set correctly.

*  Display the current settings of a terminal in a human-readable format:

   .. code-block:: console

      target:~$ stty -a

*  With a simple echo and cat, basic communication can be tested. Example:

   .. code-block:: console
      :substitutions:

      target:~$ echo 123 > /dev/|serial-uart|

   .. code-block:: console

      host:~$ cat /dev/ttyUSB2

The device tree representation for RS232:
:linux-phytec-ti:`tree/v6.18.59-12.02.00.04-phy/arch/arm64/boot/dts/ti/k3-am62l3-phyflex-libra-rdk.dts#L541`

.. _am62l-fpsc-head-network:

Network
-------

|sbc|-|soc| provides two ethernet interfaces. A gigabit Ethernet is provided by our
module and board.

The Ethernet interfaces ETH1 and ETH2 on the |sbc| correspond to the
network interfaces end1 and end2 in Linux.

.. include:: /bsp/peripherals/network.rsti
   :end-before: .. kernel-network-environment-marker

Secondary Ethernet Interface Configuration in U-Boot
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

By default, U-Boot utilizes the Ethernet PHY located on the module. To use the network connection
provided by the PHY on the carrier board, configuration changes are required.

To enable the secondary Ethernet interface in U-Boot, the active Ethernet connection must be
adjusted. The IP address configuration in U-Boot may also need modification.

Configure the development host with IP address 192.168.4.10 and netmask 255.255.255.0. The target
device must then be configured as follows:

.. code-block::

    u-boot=> setenv ethact eth1
    u-boot=> setenv ipaddr 192.168.4.11

.. include:: /bsp/peripherals/network.rsti
   :start-after: .. kernel-network-environment-marker

.. include:: /bsp/peripherals/sd-card.rsti

DT configuration for the MMC (SD card slot) interface can be found here:
:linux-phytec-ti:`tree/v6.18.59-12.02.00.04-phy/arch/arm64/boot/dts/ti/k3-am62l-phyflex-fpsc-g-som.dtsi#L200`
and
:linux-phytec-ti:`tree/v6.18.59-12.02.00.04-phy/arch/arm64/boot/dts/ti/k3-am62l3-phyflex-libra-rdk.dts#L484`

DT configuration for the e.MMC interface can be found here:
:linux-phytec-ti:`tree/v6.18.59-12.02.00.04-phy/arch/arm64/boot/dts/ti/k3-am62l-phyflex-fpsc-g-som.dtsi#L189`

.. include:: emmc.rsti

.. include:: ../peripherals/spi-master.rsti
  :end-before: .. peripherals-spi-nor-flash-marker

.. include:: ../peripherals/spi-nor-flash-no-boot.rsti
   :end-before: .. code-block-mtdinfo-all-marker

.. code-block:: console
   :substitutions:

   root@|yocto-machinename|:~$ mtdinfo --all
   Count of MTD devices:           5
   Present MTD devices:            mtd0, mtd1, mtd2, mtd3, mtd4
   Sysfs interface supported:      yes

   mtd0
   Name:                           ospi.tiboot3
   Type:                           nor
   Eraseblock size:                131072 bytes, 128.0 KiB
   Amount of eraseblocks:          4 (524288 bytes, 512.0 KiB)
   Minimum input/output unit size: 1 byte
   Sub-page size:                  1 byte
   Character device major/minor:   90:0
   Bad blocks are allowed:         false
   Device is writable:             true

   mtd1
   Name:                           ospi.tispl
   Type:                           nor
   Eraseblock size:                131072 bytes, 128.0 KiB
   Amount of eraseblocks:          16 (2097152 bytes, 2.0 MiB)
   Minimum input/output unit size: 1 byte
   Sub-page size:                  1 byte
   Character device major/minor:   90:2
   Bad blocks are allowed:         false
   Device is writable:             true

   mtd2
   Name:                           ospi.u-boot
   Type:                           nor
   Eraseblock size:                131072 bytes, 128.0 KiB
   Amount of eraseblocks:          32 (4194304 bytes, 4.0 MiB)
   Minimum input/output unit size: 1 byte
   Sub-page size:                  1 byte
   Character device major/minor:   90:4
   Bad blocks are allowed:         false
   Device is writable:             true

   mtd3
   Name:                           ospi.env
   Type:                           nor
   Eraseblock size:                131072 bytes, 128.0 KiB
   Amount of eraseblocks:          2 (262144 bytes, 256.0 KiB)
   Minimum input/output unit size: 1 byte
   Sub-page size:                  1 byte
   Character device major/minor:   90:6
   Bad blocks are allowed:         false
   Device is writable:             true

   mtd4
   Name:                           ospi.env.backup
   Type:                           nor
   Eraseblock size:                131072 bytes, 128.0 KiB
   Amount of eraseblocks:          2 (262144 bytes, 256.0 KiB)
   Minimum input/output unit size: 1 byte
   Sub-page size:                  1 byte
   Character device major/minor:   90:8
   Bad blocks are allowed:         false
   Device is writable:             true

.. include:: ../peripherals/spi-nor-flash-no-boot.rsti
   :start-after:  .. code-block-mtdinfo-all-marker

The definition of the SPI master node in the device tree can be found here:

:linux-phytec-ti:`tree/v6.18.59-12.02.00.04-phy/arch/arm64/boot/dts/ti/k3-am62l3-phyflex-libra-rdk.dts#L464`

.. include:: gpios.rsti

.. include:: /bsp/peripherals/adc.rsti

On |sbc| the ADC lines are accessible on X73 expansion connector:

========= ========
ADC input X73 pin
========= ========
ADC_IN0         3
ADC_IN1         5
ADC_IN2         7
ADC_IN3         9
ADC_IN4         4
ADC_IN5         6
ADC_IN6         8
ADC_IN7        10
========= ========

.. note::
   On AM62L, only ADC_IN0 to ADC_IN3 are available for use. ADC_IN4 to ADC_IN7
   are not connected internally. This limitation also applies to the
   current/voltage sensing functionality. The external SPI ADC is connected to
   all 8 channels.

.. include:: /bsp/peripherals/current_voltage_sensing_libra.rsti

.. include:: /bsp/peripherals/leds.rsti

Device tree configuration for the User I/O configuration can be found here:
:linux-phytec-ti:`tree/v6.18.59-12.02.00.04-phy/arch/arm64/boot/dts/ti/k3-am62l3-phyflex-libra-rdk.dts#L408`

.. include:: /bsp/peripherals/i2c-bus.rsti

General I²C bus configuration from SoM (e.g. |dt-som|.dtsi):
:linux-phytec-ti:`tree/v6.18.59-12.02.00.04-phy/arch/arm64/boot/dts/ti/k3-am62l-phyflex-fpsc-g-som.dtsi#L205`

General I²C bus configuration from carrierboard (e.g. |dt-carrierboard|.dts)
:linux-phytec-ti:`tree/v6.18.59-12.02.00.04-phy/arch/arm64/boot/dts/ti/k3-am62l3-phyflex-libra-rdk.dts#L324`

EEPROM
------

The system features two I2C EEPROM devices distributed across the SoM and
carrier board:

On the |som| SoM:

*  Board Detection EEPROM

   *  Bus: I2C-1
   *  Address: 0x50
   *  Purpose: Factory configuration for board identification

Device Tree Reference for SoM EEPROMs:
:linux-phytec-ti:`tree/v6.18.59-12.02.00.04-phy/arch/arm64/boot/dts/ti/k3-am62l-phyflex-fpsc-g-som.dtsi#L283`

And on the |sbc| carrier board:

*  Board Detection EEPROM

   *  Bus: I2C-2
   *  Address: 0x51
   *  Purpose: Reserved for carrier board identification

Device Tree Reference for Carrier Board:
:linux-phytec-ti:`tree/v6.18.59-12.02.00.04-phy/arch/arm64/boot/dts/ti/k3-am62l3-phyflex-libra-rdk.dts#L351`

.. include:: /bsp/peripherals/eeprom.rsti

.. include:: /bsp/peripherals/rtc.rsti
   :end-before: .. rtc_wakealarm_start_label

.. include:: /bsp/peripherals/rtc.rsti
   :start-after: .. rtc_parameter_start_label

DT representation for I²C RTCs:
:linux-phytec-ti:`tree/v6.18.59-12.02.00.04-phy/arch/arm64/boot/dts/ti/k3-am62l-phyflex-fpsc-g-som.dtsi#L291`

And the additions on the carrierboard:
:linux-phytec-ti:`tree/v6.18.59-12.02.00.04-phy/arch/arm64/boot/dts/ti/k3-am62l3-phyflex-libra-rdk.dts#L319`

USB Host Controller
-------------------

The USB controller of the |soc| SoC provides a low-cost connectivity solution
for numerous consumer portable devices by providing a mechanism for data
transfer between USB devices with a line/bus speed of up to 480 Mbit/s (High-Speed
'HS'). The USB subsystem has two independent USB controller cores. Both cores
are capable of acting as a USB peripheral device or a USB host. Each is
connected to a USB 2.0 PHY.

.. include:: /bsp/peripherals/usb-host.rsti

DT representation for USB Host:
:linux-phytec-ti:`tree/v6.18.59-12.02.00.04-phy/arch/arm64/boot/dts/ti/k3-am62l3-phyflex-libra-rdk.dts#L569`

CAN FD
------

The |sbc| has three CAN interfaces supporting CAN FD. They are supported by the
Linux standard CAN framework which builds upon then the Linux network layer.
Using this framework, the CAN interfaces behave like an ordinary Linux network
device, with some additional features special to CAN. More information can be
found in the Linux Kernel
documentation: https://www.kernel.org/doc/html/latest/networking/can.html

.. note::

   The switches S6, S7 and S8 are switching the 120 Ohm bus termination resistors.
   For proper functionality of the CAN FD interface, the bus needs to be
   terminated. If no external bus termination resistors are mounted, the
   switches S6 (for CAN FD1), S7 (for CAN FD2) and S8 (for CAN FD3) need to be
   set to ON.

.. include:: ../peripherals/canfd.rsti

Device Tree CAN configuration of |dt-carrierboard|.dts:
:linux-phytec-ti:`tree/v6.18.59-12.02.00.04-phy/arch/arm64/boot/dts/ti/k3-am62l3-phyflex-libra-rdk.dts#L443`

.. include:: /bsp/peripherals/video.rsti

.. include:: display.rsti

.. include:: /bsp/qt6.rsti

.. include:: /bsp/peripherals/display.rsti

Device tree description of LVDS-0 can be found here:
:linux-phytec-ti:`tree/v6.18.59-12.02.00.04-phy/arch/arm64/boot/dts/ti/k3-am62l3-phyflex-libra-lvds-ac209.dtso#L16`

.. include:: /bsp/am6x/peripherals/pm.rsti

.. include:: /bsp/peripherals/tm.rsti

.. include:: /bsp/peripherals/watchdog.rsti
