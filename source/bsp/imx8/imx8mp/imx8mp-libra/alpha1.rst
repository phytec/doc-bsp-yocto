.. Download links
.. |dlpage-bsp| replace:: our BSP
.. _dlpage-bsp: https://www.phytec.de/bsp-download/?bsp=BSP-Yocto-NXP-i.MX8MP-FPSC-ALPHA1
.. |dlpage-bsp-link| replace:: |dlpage-bsp|_
.. |dlpage-product| replace:: https://www.phytec.de/produkte/system-on-modules/phycore-imx-8m-plus-fpsc/#downloads
.. |dl-server| replace:: BSP downloads
.. _dl-server: https://download.phytec.de/Software/Linux/BSP-Yocto-i.MX8MP/
.. |dl-server-link| replace:: |dl-server|_
.. |dl-sdk| replace:: SDK downloads
.. _dl-sdk: https://download.phytec.de/Software/Linux/BSP-Yocto-i.MX8MP/BSP-Yocto-NXP-i.MX8MP-FPSC-ALPHA1/sdk/ampliphy-vendor/
.. |dl-sdk-link| replace:: |dl-sdk|_
.. |link-image| replace:: https://download.phytec.de/Software/Linux/BSP-Yocto-i.MX8MP/BSP-Yocto-NXP-i.MX8MP-FPSC-ALPHA1/images/ampliphy-vendor/imx8mp-libra-fpsc-1/phytec-qt6demo-image-imx8mp-libra-fpsc-1.rootfs.wic.xz
.. |link-partup-package| replace:: https://download.phytec.de/Software/Linux/BSP-Yocto-i.MX8MP/BSP-Yocto-NXP-i.MX8MP-FPSC-ALPHA1/images/ampliphy-vendor/imx8mp-libra-fpsc-1/phytec-qt6demo-image-imx8mp-libra-fpsc-1.rootfs.partup
.. |link-boot-tools| replace:: https://download.phytec.de/Software/Linux/BSP-Yocto-i.MX8MP/BSP-Yocto-NXP-i.MX8MP-FPSC-ALPHA1/images/ampliphy-vendor/imx8mp-libra-fpsc-1/imx-boot-tools/
.. |link-bsp-images| replace:: https://download.phytec.de/Software/Linux/BSP-Yocto-i.MX8MP/BSP-Yocto-NXP-i.MX8MP-FPSC-ALPHA1/images/ampliphy-vendor/imx8mp-libra-fpsc-1/
.. _releasenotes: https://git.phytec.de/phy2octo/tree/releasenotes?h=imx8mp
.. _`static-pdf-dl`: ../../../../_static/imx8mp-libra-alpha1.pdf

.. IMX8(MP) specific

.. General Substitutions
.. |kit| replace:: **phyCORE-i.MX 8M Plus FPSC Alpha1 Kit**
.. |kit-ram-size| replace:: 2GiB
.. |sbc| replace:: Libra FPSC
.. |soc| replace:: i.MX 8M Plus
.. |socfamily| replace:: i.MX 8
.. |som| replace:: phyCORE-|soc| FPSC
.. |debug-uart| replace:: ttymxc3
.. |serial-uart| replace:: ttymxc2
.. |bluetooth-uart| replace:: UART3
.. |expansion-connector| replace:: X6
.. |netboot-script| replace:: boot.scr.uimg
.. |can0-interface| replace:: can0
.. |can-network-file| replace:: can0.network

.. Linux Kernel
.. |kernel-defconfig| replace:: imx8_phytec_defconfig
.. |kernel-primary-ethernet| replace:: eth0
.. |kernel-recipe-path| replace:: meta-phytec/recipes-kernel/linux/linux-phytec-imx_*.bb
.. |kernel-repo-name| replace:: linux-phytec-imx
.. |kernel-repo-url| replace:: https://github.com/phytec/linux-phytec-imx
.. |kernel-socname| replace:: imx8mp
.. |kernel-tag| replace:: v6.6.52-2.2.0-phy20
.. |emmcdev| replace:: mmcblk2
.. |led-names| replace:: red:user1, green:user2 and blue:user3
.. |led-example| replace:: red\\:user1

.. Bootloader
.. |u-boot-defconfig| replace:: imx8mp-libra_defconfig
.. |bootloader-offset| replace:: 32
.. |bootloader-offset-boot-part| replace:: 0
.. |u-boot-mmc-flash-offset| replace:: 0x40
.. |u-boot-emmc-devno| replace:: 2
.. |u-boot-recipe-path| replace:: meta-phytec/recipes-bsp/u-boot/u-boot-phytec-imx_*.bb
.. |u-boot-repo-name| replace:: u-boot-phytec-imx
.. |u-boot-repo-url| replace:: https://github.com/phytec/u-boot-phytec-imx
.. |emmcdev-uboot| replace:: mmc 2
.. |sdcarddev-uboot| replace:: mmc 1

.. IMX8(MP) specific
.. |u-boot-socname-config| replace:: IMX8MP_LIBRA
.. |u-boot-tag| replace:: v2024.04_2.0.0-phy21

.. RAUC
.. |rauc-manual| replace:: L-1006e.A6 RAUC Update & Device Management Manual
.. _rauc-manual: https://www.phytec.de/cdocuments/?doc=F4DiM

.. Devicetree
.. |dt-carrierboard| replace:: imx8mp-libra-rdk-fpsc
.. |dt-som| replace:: imx8mp-phycore-fpsc

.. IMX8(MP) specific
.. |dt-somnetwork| replace:: :linux-phytec-imx:`tree/v6.6.52-2.2.0-phy20/arch/arm64/boot/dts/freescale/imx8mp-phycore-fpsc.dtsi#L82`
.. |dt-gpio-expander| replace:: :linux-phytec-imx:`tree/v6.6.52-2.2.0-phy20/arch/arm64/boot/dts/freescale/imx8mp-libra-rdk-fpsc.dts#L192`

.. Yocto
.. |yocto-bootenv-link| replace:: :yocto-bootenv:`scarthgap`
.. |yocto-bsp-name| replace:: BSP-Yocto-IMX8MP-FPSC
.. _yocto-bsp-name: `dl-server`_
.. |yocto-codename| replace:: Scarthgap
.. |yocto-distro| replace:: ampliphy-vendor-xwayland
.. |yocto-imagename| replace:: phytec-qt6demo-image
.. |yocto-imageext| replace:: rootfs.wic.xz
.. |yocto-machinename| replace:: imx8mp-libra-fpsc-1
.. |yocto-manifestname| replace:: BSP-Yocto-NXP-i.MX8MP-FPSC-ALPHA1
.. |yocto-manifestname-master| replace:: BSP-Yocto-Ampliphy-i.MX8MP-master
.. |yocto-manifestname-y| replace:: BSP-Yocto-NXP-i.MX8MP-FPSC-PD25.1.y
.. |yocto-ref-manual| replace:: :ref:`Yocto Reference Manual (scarthgap) <yocto-man-scarthgap>`
.. |yocto-ref-manual-kernel-and-bootloader-conf| replace:: :ref:`Yocto Reference Manual <yocto-man-scarthgap-kernel-and-bootloader-conf>`
.. |yocto-sdk-rev| replace::  5.0.x
.. |yocto-sdk-a-core| replace:: cortexa53-crypto

.. Ref Substitutions
.. |ref-bootswitch| replace:: :ref:`bootmode switch (S1) <imx8mp-libra-alpha1-bootswitch>`
.. |ref-bsp-images| replace:: :ref:`BSP Images <imx8mp-libra-alpha1-images>`
.. |ref-debugusbconnector| replace:: :ref:`(X14) <imx8mp-libra-alpha1-components>`
.. |ref-dt| replace:: :ref:`device tree <imx8mp-libra-alpha1-device-tree>`
.. |ref-getting-started| replace:: :ref:`Getting Started <imx8mp-libra-alpha1-getting-started>`
.. |ref-network| replace:: :ref:`Network Environment Customization <imx8mp-libra-alpha1-network>`
.. |ref-setup-network-host| replace:: :ref:`Setup Network Host <imx8mp-libra-alpha1-development>`
.. |ref-usb-otg| replace:: :ref:`X18 <imx8mp-libra-alpha1-components>`
.. |ref-build-uboot| replace:: :ref:`Build U-Boot <imx8mp-libra-alpha1-development-build-uboot>`
.. |ref-format-sd| replace:: :ref:`Resizing ext4 Root Filesystem  <imx8mp-libra-alpha1-format-sd>`

.. IMX8(MP) specific
.. |gpu-model| replace:: Vivante GC7000UL
.. |sbc-network| replace::
   The device tree set up for EQOS Ethernet IP core where the PHY is populated
   on the |sbc| can be found here:
   :linux-phytec-imx:`tree/v6.6.52-2.2.0-phy20/arch/arm64/boot/dts/freescale/imx8mp-libra-rdk-fpsc.dts#97`.

.. |ref-serial| replace:: :ref:`X27 <imx8mp-libra-alpha1-components>`
.. |ref-S5| replace:: :ref:`S5 <imx8mp-libra-alpha1-components>`
.. |ubootexternalenv| replace:: U-boot External Environment subsection of the
   :ref:`device tree overlay section <imx8mp-libra-alpha1-ubootexternalenv>`
.. |weston-hdmi-mode| replace:: preferred

.. M-Core specific
.. |mcore| replace:: M7 Core
.. |mcore-zephyr-docs| replace:: https://docs.zephyrproject.org/latest/boards/phytec/mimx8mp_phyboard_pollux/doc/index.html
.. |mcore-jtag-dev| replace:: MIMX8ML8_M7
.. |mcore-sdk-version| replace:: 2.13.0

.. Powerkey specific
.. |powerkey-driver| replace:: snvs_pwrkey
.. |systemd-logind-conf-path-powerkey| replace:: ``/etc/systemd/logind.conf``
.. |powerkey-input-dev| replace:: 30370000.snvs\:snvs-powerkey
.. |powerkey-keycode-property| replace:: linux,keycode

.. _imx8mp-libra-alpha1-bsp-manual:

====================
|yocto-manifestname|
====================

.. sectnum::

.. only:: html

   Documentation in pdf format: `Download <static-pdf-dl_>`_

The table below shows the Compatible BSPs for this manual:

==================== ================ ================ ================= ==========
Compatible BSPs      BSP Release Type Yocto Version    BSP Release Date  BSP Status

==================== ================ ================ ================= ==========
|yocto-manifestname| Alpha            |yocto-codename| 2025/08/11        Released
==================== ================ ================ ================= ==========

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

.. _imx8mp-libra-alpha1-components:
.. include:: components.rsti

.. +---------------------------------------------------------------------------+
.. Getting Started
.. +---------------------------------------------------------------------------+

.. _imx8mp-libra-alpha1-getting-started:
.. include:: /bsp/getting-started.rsti

First Start-up
--------------

*  To boot from an SD card, the |ref-bootswitch| needs to be set to the following
   position:

   .. image:: /bsp/images/dipswitch-4-1000.svg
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

.. _imx8mp-libra-alpha1-images:

*  **u-boot.bin**: Binary compiled U-boot bootloader (U-Boot). Not the final
   Bootloader image!
*  **oftree**: Default kernel device tree
*  **u-boot-spl.bin**: Secondary program loader (SPL)
*  **bl31-imx8mp.bin**: ARM Trusted Firmware binary
*  **lpddr4_pmu_train_2d_dmem_202006.bin,
   lpddr4_pmu_train_2d_imem_202006.bin**: DDR PHY firmware images
*  **imx-boot**: Bootloader build by imx-mkimage which includes SPL, U-Boot, ARM
   Trusted Firmware and DDR firmware. This is the final bootloader image which is
   bootable.
*  **fitImage**: Linux kernel FIT image
*  **fitImage-its\*.its**
*  **Image**: Linux kernel image
*  **Image.config**: Kernel configuration
*  **imx8mp-libra-rdk-fpsc*.dtb**: Kernel device tree file
*  **imx8mp-libra*.dtbo**: Kernel device tree overlay files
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

   Hardware revision baseboard: 1618.1

The |sbc| features a boot switch with four individually switchable ports to
select the |som| default bootsource.

.. _imx8mp-libra-alpha1-bootswitch:
.. list-table::

   *  -  .. figure:: /bsp/images/dipswitch-4-0000.svg
            :scale: 400%

            eMMC

      -  .. figure:: /bsp/images/dipswitch-4-0100.svg
            :scale: 400%

            Internal Fuses

      -  .. figure:: /bsp/images/dipswitch-4-0010.svg
            :scale: 400%

            SPI NOR

   *  -  .. figure:: /bsp/images/dipswitch-4-1100.svg
            :scale: 400%

            USB Serial Download

      -  .. figure:: /bsp/images/dipswitch-4-1000.svg
            :scale: 400%

            SD Card

      -  .. figure:: /bsp/images/dipswitch-4-1011.svg
            :scale: 400%

            JTAG Mode

.. include:: /bsp/imx-common/installing-os.rsti
   :end-before: .. flash-spi-nor-flash-marker

.. +---------------------------------------------------------------------------+
.. DEVELOPMENT
.. +---------------------------------------------------------------------------+

.. _imx8mp-libra-alpha1-development:

Development
===========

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

.. _imx8mp-libra-alpha1-development-build-uboot:
.. include:: /bsp//imx-common/development/standalone_build_u-boot_binman.rsti
   :end-before: .. build-uboot-fixed-ram-size-marker
.. include:: /bsp/imx-common/development/standalone_build_kernel_fit.rsti
.. include:: /bsp/imx-common/development/uuu.rsti
   :end-before: .. uuu-flash-spinor-marker

.. include:: /bsp/development/host_network_setup.rsti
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

.. include:: /bsp/imx-common/development/master_manifest.rsti

.. _imx8mp-libra-alpha1-format-sd:

.. include:: /bsp/imx-common/development/format_sd-card.rsti

.. +---------------------------------------------------------------------------+
.. DEVICE TREE
.. +---------------------------------------------------------------------------+

.. _imx8mp-libra-alpha1-device-tree:
.. include:: /bsp/device-tree.rsti

.. code-block::
   :substitutions:

   imx8mp-libra-rdk-fpsc-lvds-etml1010g3dra.dtbo
   imx8mp-libra-rdk-fpsc-lvds-ph128800t006-zhc01.dtbo
   imx8mp-libra-rdk-fpsc-vm016-csi1.dtbo
   imx8mp-libra-rdk-fpsc-vm016-csi1-fpdlink-port0.dtbo
   imx8mp-libra-rdk-fpsc-vm016-csi1-fpdlink-port1.dtbo
   imx8mp-libra-rdk-fpsc-vm016-csi2.dtbo
   imx8mp-libra-rdk-fpsc-vm016-csi2-fpdlink-port0.dtbo
   imx8mp-libra-rdk-fpsc-vm016-csi2-fpdlink-port1.dtbo
   imx8mp-libra-rdk-fpsc-vm017-csi1.dtbo
   imx8mp-libra-rdk-fpsc-vm017-csi1-fpdlink-port0.dtbo
   imx8mp-libra-rdk-fpsc-vm017-csi1-fpdlink-port1.dtbo
   imx8mp-libra-rdk-fpsc-vm017-csi2.dtbo
   imx8mp-libra-rdk-fpsc-vm017-csi2-fpdlink-port0.dtbo
   imx8mp-libra-rdk-fpsc-vm017-csi2-fpdlink-port1.dtbo
   imx8mp-libra-rdk-fpsc-vm020-csi1.dtbo
   imx8mp-libra-rdk-fpsc-vm020-csi1-fpdlink-port0.dtbo
   imx8mp-libra-rdk-fpsc-vm020-csi1-fpdlink-port1.dtbo
   imx8mp-libra-rdk-fpsc-vm020-csi2.dtbo
   imx8mp-libra-rdk-fpsc-vm020-csi2-fpdlink-port0.dtbo
   imx8mp-libra-rdk-fpsc-vm020-csi2-fpdlink-port1.dtbo

.. _imx8mp-libra-alpha1-ubootexternalenv:
.. include:: /bsp/dt-overlays.rsti

.. include:: /bsp/fpsc-device-tree.rsti

.. +---------------------------------------------------------------------------+
.. ACCESSING PERIPHERALS
.. +---------------------------------------------------------------------------+

.. include:: /bsp/peripherals/introduction.rsti

.. include:: /bsp/imx-common/peripherals/pin-muxing.rsti

The following is an example of the pin muxing of the UART3 device in
|dt-som|.dtsi:

.. code-block::

   pinctrl_uart4: uart4grp {
           fsl,pins = <
                   MX8MP_IOMUXC_UART4_RXD__UART4_DCE_RX	0x140	/* UART3_RXD */
                   MX8MP_IOMUXC_UART4_TXD__UART4_DCE_TX	0x140	/* UART3_TXD */
           >;
   };

The first part of the string MX8MP_IOMUXC_UART4_RXD__UART4_DCE_RX names the pad
(in this example UART4_RX). The second part of the string (UART3_DCE_RX) is the
desired muxing option for this pad. The pad setting value (hex value on the
right) defines different modes of the pad, for example, if internal pull
resistors are activated or not. In this case, the internal resistors are
disabled.

The device tree representation for UART3 pinmuxing:
:linux-phytec-imx:`tree/v6.6.52-2.2.0-phy20/arch/arm64/boot/dts/freescale/imx8mp-phycore-fpsc.dtsi#L714`

RS232
-----

The FPSC Standard supports 3 UART units. On the |sbc|, TTL level signals
of UART3 (the standard console) and UART2 are routed to a FT4232H UART
to USB converter expansion. This USB is brought out at USB-C connector X14.
UART1 is connected to a multi-protocol transceiver for RS-232 and RS-485,
available at pin header connector |ref-serial| at the RS-232 level,
or at the RS-485 level. The muxing of the used transceivers is done by switch
|ref-S5| on the baseboard. Presently, RS485 is not working and will be fixed
in 1618.4 SoM revision.
For more information about the correct setup please refer to the |som|/|sbc|
Hardware Manual section UARTs. The switch |ref-S5| need to be set correctly.

*  Display the current settings of a terminal in a human-readable format:

   .. code-block:: console

      target:~$ stty -a

*  By default crtscts is enabled, as hardware flow control is not
   functioning, need to configure UART interface with stty. This will be
   fixed in 1618.4 SoM revision. For example:

   .. code-block:: console
      :substitutions:

      target:~$ stty -F /dev/|serial-uart| 115200 -crtscts raw -echo

*  With a simple echo and cat, basic communication can be tested. Example:

   .. code-block:: console
      :substitutions:

      target:~$ echo 123 > /dev/|serial-uart|

   .. code-block:: console

      host:~$ cat /dev/ttyUSB2

The device tree representation for RS232:
:linux-phytec-imx:`tree/v6.6.52-2.2.0-phy20/arch/arm64/boot/dts/freescale/imx8mp-libra-rdk-fpsc.dts#L271`

.. _imx8mp-libra-alpha1-network:

Ethernet
--------

|sbc|-|soc| provides two ethernet interfaces. A gigabit Ethernet is provided by our
module and board.

.. warning::

   The naming convention of the Ethernet interfaces in the hardware (ETH0
   and ETH1) do not align with the network interfaces (eth0 and eth1) in
   Linux. So, be aware of these differences:

   | ETH1 = eth0
   | ETH0 = eth1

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
   :end-before: .. kernel-network-environment-marker

.. warning::

   The ``ethrotate`` variable is broken for this release. U-Boot will not cycle
   through the ethernet interfaces if the first one does not work. The ethernet
   interface to be used needs to be set with ethact or ethprime.

.. include:: /bsp/peripherals/network.rsti
   :start-after: .. kernel-network-environment-marker

.. include:: /bsp/imx-common/peripherals/sd-card.rsti

DT configuration for the MMC (SD card slot) interface can be found here:
:linux-phytec-imx:`tree/v6.6.52-2.2.0-phy20/arch/arm64/boot/dts/freescale/imx8mp-phycore-fpsc.dtsi#L401`
and
:linux-phytec-imx:`tree/v6.6.52-2.2.0-phy20/arch/arm64/boot/dts/freescale/imx8mp-libra-rdk-fpsc.dts#L318`

DT configuration for the e.MMC interface can be found here:
:linux-phytec-imx:`tree/v6.6.52-2.2.0-phy20/arch/arm64/boot/dts/freescale/imx8mp-phycore-fpsc.dtsi#L412`

.. include:: ../imx8mp-pollux/peripherals/emmc.rsti

.. include:: /bsp/imx8/peripherals/spi-master.rsti
  :end-before: .. peripherals-spi-nor-flash-marker

.. include:: /bsp/imx8/peripherals/spi-nor-flash-no-boot.rsti

The definition of the SPI master node in the device tree can be found here:

:linux-phytec-imx:`tree/v6.6.52-2.2.0-phy20/arch/arm64/boot/dts/freescale/imx8mp-libra-rdk-fpsc.dts#L128`

.. include:: /bsp/imx-common/peripherals/gpios.rsti
   :end-before: .. gpio-gpiochip-table

*  GPIO expander

   Beside the GPIOs of the |soc| SoC, the |sbc| has a GPIO expander, which adds
   more GPIOs to the system.

   .. code-block:: console

      gpiochip5 [4-0020] (16 lines)

   DT configuration for the GPIO expander can be found here:

   |dt-gpio-expander|

.. include:: /bsp/imx-common/peripherals/gpios.rsti
   :start-after: .. gpio-gpiochip-table

.. include:: /bsp/peripherals/leds.rsti

Device tree configuration for the User I/O configuration can be found here:
:linux-phytec-imx:`tree/v6.6.52-2.2.0-phy20/arch/arm64/boot/dts/freescale/imx8mp-libra-rdk-fpsc.dts#L165`

.. include:: /bsp/imx-common/peripherals/i2c-bus.rsti

General I²C bus configuration from SoM (e.g. |dt-som|.dtsi):
:linux-phytec-imx:`tree/v6.6.52-2.2.0-phy20/arch/arm64/boot/dts/freescale/imx8mp-phycore-fpsc.dtsi#L188`

General I²C bus configuration from carrierboard (e.g. |dt-carrierboard|.dts)
:linux-phytec-imx:`tree/v6.6.52-2.2.0-phy20/arch/arm64/boot/dts/freescale/imx8mp-libra-rdk-fpsc.dts#L149`

EEPROM
------

The system features three I2C EEPROM devices distributed across the SoM and
carrier board:

On the |som| SoM:

*  SoM Detection EEPROM (write-protected)

   *  Bus: I2C-1
   *  Address: 0x51
   *  Purpose: Factory configuration for SoM identification

*  User EEPROM

   *  Bus: I2C-1
   *  Address: 0x50
   *  Purpose: Available for user applications

Device Tree Reference for SoM EEPROMs:
:linux-phytec-imx:`tree/v6.6.52-2.2.0-phy20/arch/arm64/boot/dts/freescale/imx8mp-phycore-fpsc.dtsi#L276`

And on the |sbc| carrier board:

*  Board Detection EEPROM

   *  Bus: I2C-2
   *  Address: 0x51
   *  Purpose: Reserved for carrier board identification

Device Tree Reference for Carrier Board:
:linux-phytec-imx:`tree/v6.6.52-2.2.0-phy20/arch/arm64/boot/dts/freescale/imx8mp-libra-rdk-fpsc.dts#L153`

.. include:: /bsp/imx-common/peripherals/eeprom.rsti

.. include:: /bsp/peripherals/rtc.rsti

DT representation for I²C RTCs:
:linux-phytec-imx:`tree/v6.6.52-2.2.0-phy20/arch/arm64/boot/dts/freescale/imx8mp-phycore-fpsc.dtsi#L293`

And the addions on the carrierboard:
:linux-phytec-imx:`tree/v6.6.52-2.2.0-phy20/arch/arm64/boot/dts/freescale/imx8mp-libra-rdk-fpsc.dts#L252`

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
:linux-phytec-imx:`tree/v6.6.52-2.2.0-phy20/arch/arm64/boot/dts/freescale/imx8mp-libra-rdk-fpsc.dts#L295`

.. include:: /bsp/peripherals/usb-device.rsti

CAN FD
------

The |sbc| has two flexCAN interfaces supporting CAN FD. They are supported by the
Linux standard CAN framework which builds upon then the Linux network layer.
Using this framework, the CAN interfaces behave like an ordinary Linux network
device, with some additional features special to CAN. More information can be
found in the Linux Kernel
documentation: https://www.kernel.org/doc/html/latest/networking/can.html

.. note::

   The switches S6 and S7 are switching the 120 Ohm bus termination resistors.
   For proper functionality of the CAN FD interface, the bus needs to be
   terminated. If no external bus termination resistors are mounted, the
   switches S6 (for CAN FD1) and S7 (for CAN FD2) need to be set to ON.

.. include:: /bsp/peripherals/canfd.rsti

Device Tree CAN configuration of |dt-som|.dtsi:
:linux-phytec-imx:`tree/v6.6.52-2.2.0-phy20/arch/arm64/boot/dts/freescale/imx8mp-phycore-fpsc.dtsi#L109`

and of |dt-carrierboard|.dts:
:linux-phytec-imx:`tree/v6.6.52-2.2.0-phy20/arch/arm64/boot/dts/freescale/imx8mp-libra-rdk-fpsc.dts#L117`

.. include:: /bsp/peripherals/pcie.rsti

Device Tree PCIe configuration of |dt-som|.dtsi:
:linux-phytec-imx:`tree/v6.6.52-2.2.0-phy20/arch/arm64/boot/dts/freescale/imx8mp-phycore-fpsc.dtsi#L339`

and of |dt-carrierboard|.dts:
:linux-phytec-imx:`tree/v6.6.52-2.2.0-phy20/arch/arm64/boot/dts/freescale/imx8mp-libra-rdk-fpsc.dts#L245`

.. include:: /bsp/peripherals/video.rsti

.. include:: peripherals/display.rsti

.. include:: /bsp/peripherals/qt6.rsti

.. include:: /bsp/imx-common/peripherals/display.rsti

Device tree description of LVDS-0 can be found here:
:linux-phytec-imx:`tree/v6.6.52-2.2.0-phy20/arch/arm64/boot/dts/freescale/imx8mp-libra-rdk-fpsc.dts#L223`

.. include:: /bsp/peripherals/gpu.rsti

.. include:: /bsp/imx8/peripherals/pm.rsti

.. include:: /bsp/peripherals/watchdog.rsti

.. include:: /bsp/imx-common/peripherals/power-key.rsti

.. include:: /bsp/imx8/peripherals/isp.rsti

.. include:: /bsp/imx8/peripherals/ocotp-ctrl.rsti

.. +---------------------------------------------------------------------------+
.. i.MX 8M Plus M7 Core
.. +---------------------------------------------------------------------------+
