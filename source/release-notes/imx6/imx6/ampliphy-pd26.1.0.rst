=================================
BSP-Yocto-Ampliphy-i.MX6-PD26.1.0
=================================

Release Notes
=============

- Linux Kernel v6.18.58 (LTS kernel), updated from v6.6.137 (Tag: v6.18.58-phy1)
- barebox v2026.08.0, updated from v2024.03.0 (Tag: v2026.08.0-phy2)
- Yocto 6.0.5 (wrynose)
- Qt 6.11.3 from meta-qt6
- RAUC 1.15.2 from meta-rauc

Supported Machines
-------------------

-  phytec-headless-image on:

   - phyboard-mira-imx6-3
   - phyboard-mira-imx6-5
   - phyboard-mira-imx6-14

-  phytec-qt6demo-image on:

   - phyboard-mira-imx6-3
   - phyboard-mira-imx6-5
   - phyboard-mira-imx6-14

-  phytec-securiphy-image on:

   - phyboard-mira-imx6-3
   - phyboard-mira-imx6-5

-  phytec-provisioning-image on:

   - phyboard-mira-imx6-5

For decoding machine names into hardware ordering, use the machine decoder in
our `download area <https://www.phytec.de/bsp-download/?bsp=BSP-Yocto-Ampliphy-i.MX6-PD26.1.0>`_.

Build Environment
------------------

- Ubuntu 26.04 64-bit

New Features
-------------

- Update to Yocto 6.0 (wrynose). The poky repository has been replaced by
  the separate bitbake, openembedded-core and meta-yocto repositories.
- Update Linux kernel from v6.6.137 to v6.18.58 and barebox from v2024.03.0
  to v2026.08.0.
- Update Qt from 6.10.3 to 6.11.3.
- Devicetree overlays have been renamed to the upstream naming scheme, e.g.
  imx6-phy-ksz9131.dtbo -> imx6-phytec-phycore-phy-ksz9131.dtbo and
  imx6-vm010-bw-0.dtbo -> imx6-phytec-mira-vm010-bw.dtbo.
- The phyBOARD-Mira RGB status LED is no longer enabled by default. Select
  imx6-phytec-mira-leds-pca9533.dtbo (boards with PCA9533 LED dimmer) or
  imx6-phytec-mira-leds-gpio.dtbo (boards with GPIO-driven LEDs) to enable it.
- The devicetree of phyboard-mira-imx6-3 has been renamed from
  imx6q-phytec-mira-ff-rdk-nand.dtb to imx6q-phytec-mira-rdk-nand.dtb.
- Ethernet interfaces now use predictable network interface names, e.g.
  end0 instead of eth0.
- Update firmware-imx from 5.4 to 8.32.
- The barebox-hosttools-native recipe has been renamed to barebox-hosttools.

Issues fixed
-------------

- Fixed RAUC support. The kernel features required by RAUC are now enabled,
  so installing a RAUC bundle no longer fails with "Failed mounting bundle:
  Failed to open /dev/mapper/control: No such file or directory".
- Fixed an issue in barebox where the "dhcp" or "ifup" command had to be
  repeated for the IP address to be assigned.

Defeatured
-----------

- Removed all phyFLEX-i.MX6 and phyCARD-i.MX6 machines, the
  phyBOARD-Nunki-i.MX6 machine and all phyBOARD-Mira-i.MX6 machines except
  phyboard-mira-imx6-3, phyboard-mira-imx6-5 and phyboard-mira-imx6-14. These
  machines have not been supported since PD25.1.0 and can no longer be built.
- Devicetree overlays for phyCAM VM-012 and VM-050 have been removed.

Known Issues/Limitations
-------------------------

- Playing H264 encoded videos with VPU decoding support via Qt has limited
  framerate for higher resolutions.
- In the PD25.1.0 release, the default 720p VP9 encoded video from qtphy
  (Qt6 demo) has been replaced by the 480p VP8 encoded video from phyRDKDemo
  (Qt5 demo) due to low performance (VPU does not support VP9 encoded videos).
- The internal watchdog of the i.MX 6 cannot be used. We recommend using the
  PMIC watchdog as preconfigured.
- Building of RAUC casync bundles is disabled due to
  `rauc issue #679 <https://github.com/rauc/rauc/issues/679>`_.
- In rare cases (< 0.1%) during kernel boot the NAND flash fails to be
  detected with the error ``gpmi_reset_block(f0a2a000): module reset
  timeout``.
- 1.2 GHz i.MX 6: Controlling ARM and SOC voltages for DVFS with the PMIC is
  not supported, since the 1.2 GHz operating point is not allowed to be
  operated with the internal i.MX 6 LDOs in bypass mode. This machine
  therefore always operates with internal LDOs enabled, which results in
  higher heat generation on the SoC.
- The LDB_DI0_SEL and LDB_DI1_SEL mux can only be set in the devicetree and
  cannot be changed at runtime.
- The maximum pixel clock frequency for LVDS is 72 MHz.
- The reboot command can rarely cause kernel warnings when a task gets
  migrated to a CPU that is already offline. A workaround is to disable the
  non-booting CPUs before rebooting (BSPYOCTOIMX6-1580).
- In rare cases, the GPU does not start properly and user space applications
  that use graphics fall back to software rendering (``etnaviv-gpu
  130000.gpu: GPU is not idle`` / ``GPU failed to reset`` / ``GPU reset
  failed``).

Notes
-----

- Only phyCAMs VM-010 and VM-016 have been tested. Other phyCAM cameras are
  still supported but not tested with the BSP.

phyCORE-i.MX6 / phyBOARD-Mira
=============================

Supported Hardware Overview
----------------------------

+-----------------------+--------------------------+------------------------------------------------------------+-------------+
| Machine               | Article Number           | Hardware Description                                       | Test Status |
+=======================+==========================+============================================================+=============+
| phyboard-mira-imx6-3  | PB-01501-002.A3          | Full-featured Kit                                          | tested      |
+-----------------------+--------------------------+------------------------------------------------------------+-------------+
|                       | PCM-058-33230C0I.A3 - A4 | phyCORE-i.MX 6Quad 1.0 GHz, 1 GB RAM, 1 GB NAND, I-Temp    | tested      |
+-----------------------+--------------------------+------------------------------------------------------------+-------------+
|                       | PCM-058-33230C0X.A3 - A4 | phyCORE-i.MX 6Quad 1.0 GHz, 1 GB RAM, 1 GB NAND, X-Temp    | not tested  |
+-----------------------+--------------------------+------------------------------------------------------------+-------------+
|                       | PBA-C-06-002.A3          | phyBOARD-Mira full-featured base board                     | tested      |
+-----------------------+--------------------------+------------------------------------------------------------+-------------+
| phyboard-mira-imx6-5  | PCM-058-40233C0I.A0 - A1 | phyCORE-i.MX 6Quad 1.0 GHz, 2 GB RAM, 8 GB eMMC, I-Temp    | tested      |
+-----------------------+--------------------------+------------------------------------------------------------+-------------+
|                       | PCM-058-40233C0X.A0      | phyCORE-i.MX 6Quad 1.0 GHz, 2 GB RAM, 8 GB eMMC, X-Temp    | not tested  |
+-----------------------+--------------------------+------------------------------------------------------------+-------------+
|                       | PCM-058-40213C0X.A0      | phyCORE-i.MX 6Dual 1.0 GHz, 2 GB RAM, 8 GB eMMC, X-Temp    | not tested  |
+-----------------------+--------------------------+------------------------------------------------------------+-------------+
|                       | PBA-C-06-002.A3          | phyBOARD-Mira full-featured base board                     | tested      |
+-----------------------+--------------------------+------------------------------------------------------------+-------------+
| phyboard-mira-imx6-14 | PCM-058-30242C0X.A0 - A1 | phyCORE-i.MX 6DualLite 1.0 GHz, 1 GB RAM, 4 GB eMMC,       | tested      |
|                       |                          | X-Temp                                                     |             |
+-----------------------+--------------------------+------------------------------------------------------------+-------------+
|                       | PBA-C-06-002.A3          | phyBOARD-Mira full-featured base board                     | tested      |
+-----------------------+--------------------------+------------------------------------------------------------+-------------+

Supported Hardware Details
----------------------------

The following keywords are used in the status columns below:

- default: populated/enabled by default.
- optional: supported as an optional expansion, but not enabled by default
  (enable the expansion in the bootloader environment).
- not supported: this hardware variant is not supported on this platform.

+----------------------------------+------------------------------------------+----------------------+----------------------+-----------------------+
| Part Number                      | Description                              | phyboard-mira-imx6-3 | phyboard-mira-imx6-5 | phyboard-mira-imx6-14 |
+==================================+==========================================+======================+======================+=======================+
| **Parallel Displays**            |                                          |                      |                      |                       |
+----------------------------------+------------------------------------------+----------------------+----------------------+-----------------------+
| AC158                            | 7" capacitive G-ETM0700G0EDH6            | optional             | optional             | optional              |
+----------------------------------+------------------------------------------+----------------------+----------------------+-----------------------+
| AC138                            | 7" resistive G-ETM0700G0EDH6             | optional             | optional             | optional              |
+----------------------------------+------------------------------------------+----------------------+----------------------+-----------------------+
| AC220                            | 7" capacitive Powertip                   | optional             | optional             | optional              |
|                                  | PH800480T032-ZHC19                       |                      |                      |                       |
+----------------------------------+------------------------------------------+----------------------+----------------------+-----------------------+
| **LVDS Displays**                |                                          |                      |                      |                       |
+----------------------------------+------------------------------------------+----------------------+----------------------+-----------------------+
| AC116                            | 10.4" G104SN02-V2 + resistive touch      | optional             | optional             | optional              |
+----------------------------------+------------------------------------------+----------------------+----------------------+-----------------------+
| AC139                            | 10.4" G104STN01.0 + resistive touch      | optional             | optional             | optional              |
+----------------------------------+------------------------------------------+----------------------+----------------------+-----------------------+
| **Cameras**                      |                                          |                      |                      |                       |
+----------------------------------+------------------------------------------+----------------------+----------------------+-----------------------+
| VM-009 [#discontinued]_          | phyCAM-P M12-Mount MT9M131 col 1.3MP     | not supported        | not supported        | not supported         |
+----------------------------------+------------------------------------------+----------------------+----------------------+-----------------------+
| VM-009-LVDS [#discontinued]_     | phyCAM-S+ M12-Mount MT9M131 col 1.3MP    | optional             | optional             | optional              |
+----------------------------------+------------------------------------------+----------------------+----------------------+-----------------------+
| VM-010-BW                        | phyCAM-P M12-Mount MT9V024 bw WVGA       | not supported        | not supported        | not supported         |
+----------------------------------+------------------------------------------+----------------------+----------------------+-----------------------+
| VM-010-BW-LVDS                   | phyCAM-S+ M12-Mount MT9V024 bw WVGA      | optional             | optional             | optional              |
+----------------------------------+------------------------------------------+----------------------+----------------------+-----------------------+
| VM-010-COL                       | phyCAM-P M12-Mount MT9V024 col WVGA      | not supported        | not supported        | not supported         |
+----------------------------------+------------------------------------------+----------------------+----------------------+-----------------------+
| VM-010-COL-LVDS                  | phyCAM-S+ M12-Mount MT9V024 col WVGA     | optional             | optional             | optional              |
+----------------------------------+------------------------------------------+----------------------+----------------------+-----------------------+
| VM-011-BW [#discontinued]_       | phyCAM-P M12-Mount MT9P006 bw 5MP        | not supported        | not supported        | not supported         |
+----------------------------------+------------------------------------------+----------------------+----------------------+-----------------------+
| VM-011-BW-LVDS [#discontinued]_  | phyCAM-S+ M12-Mount MT9P006 bw 5MP       | optional             | optional             | optional              |
+----------------------------------+------------------------------------------+----------------------+----------------------+-----------------------+
| VM-011-COL [#discontinued]_      | phyCAM-P M12-Mount MT9P006 col 5MP       | not supported        | not supported        | not supported         |
+----------------------------------+------------------------------------------+----------------------+----------------------+-----------------------+
| VM-011-COL-LVDS [#discontinued]_ | phyCAM-S+ M12-Mount MT9P006 col 5MP      | optional             | optional             | optional              |
+----------------------------------+------------------------------------------+----------------------+----------------------+-----------------------+
| VM-012-BW [#discontinued]_       |                                          | not supported        | not supported        | not supported         |
+----------------------------------+------------------------------------------+----------------------+----------------------+-----------------------+
| VM-012-BW-LVDS [#discontinued]_  |                                          | optional             | optional             | optional              |
+----------------------------------+------------------------------------------+----------------------+----------------------+-----------------------+
| VM-012-COL [#discontinued]_      |                                          | not supported        | not supported        | not supported         |
+----------------------------------+------------------------------------------+----------------------+----------------------+-----------------------+
| VM-012-COL-LVDS [#discontinued]_ |                                          | optional             | optional             | optional              |
+----------------------------------+------------------------------------------+----------------------+----------------------+-----------------------+
| VM-050 [#discontinued]_          |                                          | not supported        | not supported        | not supported         |
+----------------------------------+------------------------------------------+----------------------+----------------------+-----------------------+
| VM-016-BW                        | phyCAM-P M12-Mount AR0144 bw 1.0 Mp      | not supported        | not supported        | not supported         |
+----------------------------------+------------------------------------------+----------------------+----------------------+-----------------------+
| VM-016-BW-LVDS                   | phyCAM-S+ M12-Mount AR0144 bw 1.0 Mp     | optional             | optional             | optional              |
+----------------------------------+------------------------------------------+----------------------+----------------------+-----------------------+
| VM-016-COL                       | phyCAM-P M12-Mount AR0144 col 1.0 Mp     | not supported        | not supported        | not supported         |
+----------------------------------+------------------------------------------+----------------------+----------------------+-----------------------+
| VM-016-COL-LVDS                  | phyCAM-S+ M12-Mount AR0144 col 1.0 Mp    | optional             | optional             | optional              |
+----------------------------------+------------------------------------------+----------------------+----------------------+-----------------------+
| VM-016-BW-MIPI                   | phyCAM-M M12-Mount AR0144 bw 1.0 Mp      | not supported        | not supported        | not supported         |
+----------------------------------+------------------------------------------+----------------------+----------------------+-----------------------+
| VM-016-COL-MIPI                  | phyCAM-M M12-Mount AR0144 col 1.0 Mp     | not supported        | not supported        | not supported         |
+----------------------------------+------------------------------------------+----------------------+----------------------+-----------------------+
| **Expansion Boards**             |                                          |                      |                      |                       |
+----------------------------------+------------------------------------------+----------------------+----------------------+-----------------------+
| PEB-EVAL-01.A1                   | Evaluation Board (Debug UART)            | default              | default              | default               |
+----------------------------------+------------------------------------------+----------------------+----------------------+-----------------------+
| PEB-AV-02-070W.A0                | AV-ADAPTER incl. 7" EDT                  | optional             | optional             | optional              |
+----------------------------------+------------------------------------------+----------------------+----------------------+-----------------------+
| PEB-AV-18                        | AV-ADAPTER incl. 7" Powertip             | optional             | optional             | optional              |
+----------------------------------+------------------------------------------+----------------------+----------------------+-----------------------+
| PEB-WLBT-05                      | WiFi-module @ 802.11 b/g/n, Bluetooth    | optional             | optional             | optional              |
+----------------------------------+------------------------------------------+----------------------+----------------------+-----------------------+

.. [#discontinued] This phyCAM variant has been discontinued and is no
   longer orderable; kept here for historical reference only.

Supported Features
--------------------

The following keywords might be used in the Status column:

- Supported: is supported in this BSP and validation has been completed.
- Untested: has been validated and seems to work, but is not fully tested.
- Unsupported: not supported in this release.
- Unknown: support status has not been determined.

+-------------------------------------+-------------+--------------------+----------------------------------------------------+
| Feature                             | Status      | PTF Test available | Comments                                           |
+=====================================+=============+====================+====================================================+
| DDR3 RAM                            | Supported   | yes                |                                                    |
+-------------------------------------+-------------+--------------------+----------------------------------------------------+
| NAND                                | Supported   | yes                |                                                    |
+-------------------------------------+-------------+--------------------+----------------------------------------------------+
| SPI NOR                             | Supported   | yes                |                                                    |
+-------------------------------------+-------------+--------------------+----------------------------------------------------+
| EMMC                                | Supported   | yes                |                                                    |
+-------------------------------------+-------------+--------------------+----------------------------------------------------+
| GPU support                         | Supported   | no                 |                                                    |
+-------------------------------------+-------------+--------------------+----------------------------------------------------+
| VPU support                         | Supported   | no                 |                                                    |
+-------------------------------------+-------------+--------------------+----------------------------------------------------+
| OpenCL                              | Unknown     | no                 |                                                    |
+-------------------------------------+-------------+--------------------+----------------------------------------------------+
| Powermanagement (Suspend, Sleep...) | Supported   | yes                |                                                    |
+-------------------------------------+-------------+--------------------+----------------------------------------------------+
| Frequency Scaling                   | Supported   | yes                |                                                    |
+-------------------------------------+-------------+--------------------+----------------------------------------------------+
| USB 2.0 Host                        | Supported   | yes                |                                                    |
+-------------------------------------+-------------+--------------------+----------------------------------------------------+
| USB 2.0 OTG                         | Supported   | no                 |                                                    |
+-------------------------------------+-------------+--------------------+----------------------------------------------------+
| I2C                                 | Supported   | yes                |                                                    |
+-------------------------------------+-------------+--------------------+----------------------------------------------------+
| SDIO / SD                           | Supported   | yes                |                                                    |
+-------------------------------------+-------------+--------------------+----------------------------------------------------+
| SPI                                 | Supported   | no                 |                                                    |
+-------------------------------------+-------------+--------------------+----------------------------------------------------+
| GPIO                                | Supported   | yes                |                                                    |
+-------------------------------------+-------------+--------------------+----------------------------------------------------+
| WiFi                                | Supported   | no                 | Via PEB-WLBT-05                                    |
+-------------------------------------+-------------+--------------------+----------------------------------------------------+
| Bluetooth                           | Supported   | no                 | Via PEB-WLBT-05                                    |
+-------------------------------------+-------------+--------------------+----------------------------------------------------+
| MIPI-CSI                            | Untested    | no                 | phyBOARD-Nunki is not supported any more           |
+-------------------------------------+-------------+--------------------+----------------------------------------------------+
| MIPI-DSI                            | Unsupported | no                 |                                                    |
+-------------------------------------+-------------+--------------------+----------------------------------------------------+
| Parallel Display                    | Supported   | no                 |                                                    |
+-------------------------------------+-------------+--------------------+----------------------------------------------------+
| LVDS                                | Supported   | no                 |                                                    |
+-------------------------------------+-------------+--------------------+----------------------------------------------------+
| HDMI                                | Supported   | no                 |                                                    |
+-------------------------------------+-------------+--------------------+----------------------------------------------------+
| SATA                                | Untested    | no                 | phyFLEX / phyBOARD-Nunki is not supported any more |
+-------------------------------------+-------------+--------------------+----------------------------------------------------+
| CAN                                 | Supported   | yes                |                                                    |
+-------------------------------------+-------------+--------------------+----------------------------------------------------+
| Audio                               | Untested    | no                 | phyFLEX is not supported any more                  |
+-------------------------------------+-------------+--------------------+----------------------------------------------------+
| RS485                               | Untested    | no                 |                                                    |
+-------------------------------------+-------------+--------------------+----------------------------------------------------+
| JTAG                                | Untested    | no                 |                                                    |
+-------------------------------------+-------------+--------------------+----------------------------------------------------+
| PCI Express                         | Supported   | yes                |                                                    |
+-------------------------------------+-------------+--------------------+----------------------------------------------------+
| Watchdog                            | Supported   | yes                |                                                    |
+-------------------------------------+-------------+--------------------+----------------------------------------------------+
| RTC                                 | Supported   | yes                |                                                    |
+-------------------------------------+-------------+--------------------+----------------------------------------------------+
| UART                                | Supported   | yes                |                                                    |
+-------------------------------------+-------------+--------------------+----------------------------------------------------+
| PWM                                 | Supported   | no                 | Tested implicitly via LCD backlight                |
+-------------------------------------+-------------+--------------------+----------------------------------------------------+
| Ethernet                            | Supported   | yes                |                                                    |
+-------------------------------------+-------------+--------------------+----------------------------------------------------+
| SPDIF                               | Unsupported | no                 |                                                    |
+-------------------------------------+-------------+--------------------+----------------------------------------------------+
| File Encryption                     | Supported   | yes                |                                                    |
+-------------------------------------+-------------+--------------------+----------------------------------------------------+
| Secure Boot                         | Supported   | yes                |                                                    |
+-------------------------------------+-------------+--------------------+----------------------------------------------------+
| CAAM Unit Support                   | Supported   | yes                |                                                    |
+-------------------------------------+-------------+--------------------+----------------------------------------------------+
| Keystorage                          | Unknown     | no                 |                                                    |
+-------------------------------------+-------------+--------------------+----------------------------------------------------+
| RAUC Update Support                 | Supported   | yes                |                                                    |
+-------------------------------------+-------------+--------------------+----------------------------------------------------+

