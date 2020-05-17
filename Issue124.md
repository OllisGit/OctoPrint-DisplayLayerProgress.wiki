# Page is related to [Issue 124](https://github.com/OllisGit/OctoPrint-DisplayLayerProgress/issues/124)

Because the issue appears in different 3D Printer + OctoPrint-Setups the following table should summaries all mentioned result from the ticket.

## Additional infos
If you print from SD-Card the plugin is not involved, because the GCode is not passed thru OctoPrint and can't analysed by plugins.

## DLP Version - Overview
- 1.17.0 - 1.18.1  GCode is processed in sync way (sending-hook)
- 1.19.0 - 1.20.0  GCode is processed in async way (sending-hook)
- 1.20.1dev GCode listening is now done in queuing-hook

_Last Update: 02.05.2020, 21:11 [comment](https://github.com/OllisGit/OctoPrint-DisplayLayerProgress/issues/124#issuecomment-622991653)_
***
| User             | Date  | 3D Printer                                              | OP + HW + Python-Version                         | DLP-Version | Testresult                                 |
| ---------------- | ----- | ------------------------------------------------------- | ------------------------------------------------ | ----------- | ------------------------------------------ |
| @mdaneman        | 05.03 | Prusa MK3S                                              | 1.3.12 Pi3B 2.7                                  | 1.18.1      | nok                                        |
| @mdaneman        | 16.04 | Prusa MK3S                                              |                                                  | 1.19.1      | okay                                       |
| @SigmaRelief     | 21.03 | Prusa                                                   | 1.3.12                                           | 1.17.0      | nok                                        |
| @Eizock          | 13.04 | ???                                                     | ???                                              | 1.19.0      | okay                                       |
| @DrShats         | 13.04 |                                                         | 1.4.0 Pi 3b+ with OctoPi and RAMPS+Mega2560      | 1.19.1      | stutters                                   |
| @DrShats         | 23.04 |                                                         | 1.4.0 Pi 3b+ with OctoPi and RAMPS+Mega2560      | 1.20.1dev   | stutters (buffer increased, less stutters) |
| @Syl20-94        | 13.04 | prusa mk3S                                              | octoprint 0.17                                   | ?           | ?                                          |
| @blacksurgeon    | 14.04 | Prusa MK3S 3.8.1-2869                                   | 1.4.0 PI 4 OctoPi 0.17.0                         | 1.19.1      | okay                                       |
| @blacksurgeon    | 21.04 | Prusa MK3S 3.8.1-2869                                   | 1.4.0 PI 4 OctoPi 0.17.0                         | 1.20.1-dev  | okay                                       |
| @Eddyg87         | 15.04 | Prusa MK3S                                              | ?                                                | 1.19.1      | okay - with reduced speed                  |
| @FixxCZ          | 17.04 | Prusa i3 MK3S                                           | 1.4.0 PI 3b+ OctoPi 0.17.0                       | 1.19.1      | nok - also with disabled DLP               |
| @Musaihelan      | 20.04 | MINI prusa                                              | ?                                                | ?           | nok                                        |
| @Minglarn        | 20.04 |                                                         | RPI3+                                            | ?           | stutters                                   |
| @corporategoth   | 21.04 | Prusa MK3S 3.8.1-2869                                   | Pi Zero                                          | 1.19??      | sometimes                                  |
| @pablopeu        | 21.04 | Anycubic Kossel Delta Plus                              | Raspi 3b+                                        |             | okay                                       |
| @szafran81       | 21.04 | Prusa MK3S MMU2S MK3S: 3.8.1MMU2: 1.0.6                 | Dell 3020m mini PC with 4c/4t i5-4590T CPU       | 1.19.1      | okay                                       |
| @MihleTX         | 21.04 | Prusa MK3S 3.8.1-2869                                   | 1.4.0 PI 4 OctoPi 0.17.0                         | 1.20.1dev   | okay - two big prints                      |
| @MihleTX         | 21.04 | Prusa MK3S 3.8.1-2869                                   | 1.4.0 PI3B+ OctoPi 0.17.0                        | 1.20.1dev   | okay - two big prints                      |
| @MihleTX         | 21.04 | Creality printer CR-10                                  | 1.4.0 PI 4 OctoPi 0.17.0                         | 1.20.1dev   | okay - one big print                       |
| @spiff72         | 21.04 | Prusa MK3S MMU2S                                        | 1.4.0 Pi3B+ Octopi 0.16.0                        | 1.19.1      | nok - stuttering slow                      |
| @thegarbz        | 21.04 | Prusa i3 MK3S                                           | OP 1.4.0, Pi 3b+, Py 2.7.16                      | 1.20.0      | nok                                        |
| @thegarbz        | 21.04 | Prusa i3 MK3S                                           | OP 1.4.0, Pi 3b+, Py 2.7.16                      | 1.20.1dev   | okay                                       |
| @jimmykl         | 21.04 | Prusa i3 MK3S 3.8.1                                     | OP 1.4.0                                         | 1.20.0      | nok                                        |
| @mitchcecg       | 21.04 | cr-10, ender 3 pro.                                     | pi 3b and a 3b+                                  |             | nok                                        |
| @sirl19          | 21.04 | Creality Ender 3 Pro                                    |                                                  | 1.20.0      | okay                                       |
| @sirl19          | 21.04 | Prusa-like Athorbot A01                                 |                                                  | 1.20.0      | nok                                        |
| @schorsch3000    | 21.04 | anet board running marlin 1                             | Octoprint 1.4.0 on Raspberry Pi 3B               | 1.19.0      | okay                                       |
| @schorsch3000    | 21.04 | anet board running marlin 1                             | Octoprint 1.4.0 on Raspberry Pi 3B               | 1.20.0      | okay                                       |
| @enlight3d       | 21.04 | delta printer (FLSUN QQ-S), Klipper                     | Octoprint 1.4.0 on a Raspberry Pi 3B             | 1.19.1      | nok                                        |
| @enlight3d       | 21.04 | Anet A8                                                 | Octoprint with Docker Synology NAS (DS218+)      | 1.19.1      | okay                                       |
| @Duke194         | 22.04 | Prusa MK3S FW V 3.8.1.                                  | OP 1.3.12 Raspberry PI 3b+                       | 1.20.0      | okay                                       |
| @jerryfudd       | 22.04 | Creality Ender 3 Pro                                    | 1.4.0 OctoPi 0.17.0                              | 1.20.0      | nok                                        |
| @TobbeJ          | 22.04 | mk3s with mmu2s                                         | pi zero with  ftdi usb to serial board connected |             | okay                                       |
| @floridaservices | 22.04 | Prusa MK25S firmware 1.9.0RC                            | 1.4.0 OctoPi 0.17.0                              | 1.19.0      | Random layer shifts                        |
| @Tor-Adi         | 22.04 | Ender 3 Pro                                             | 1.4.0 OctoPi 0.17.0                              | 1.20.0      | no layershift, extruder stepper noise      |
| @cad435          | 22.04 | Custom MendelFrame Machine Marlin Fimware 1.9.x-bugfix  | Octoprint 1.4.0 @ OrangePiZeroW Py2.7.16         | 1.19.1      | okay                                       |
| @cad435          | 22.04 | Custom MendelFrame Machine Marlin Fimware 2.0.x-bugfix  | Octoprint 1.4.0 @ OrangePiZeroW Py2.7.16         | 1.19.1      | nok                                        |
| @radimsejk       | 23.04 | Prusa MK3S 3.8.1                                        | 1.4.0 OctoPi 0.17.0                              | 1.20.0      | nok - with disabled DLP                    |
| @frd2002         | 23.04 | Prusa i3mk3S                                            | Pi4/4GB OP 1.4.0                                 | 1.20.0      | okay                                       |
| @xeddog          | 25.04 | Ender 5 Plus running Marlin 2.0.5.3                     | OP 1.4.0  Pi3B+                                  | 1.20.0      | nok                                        |
| @daavery         | 26.04 | bear/prusa mk3 3.9.0rc                                  | 1.4.0 pi3 0.17.0                                 | 1.20.0      | nok w/DLP, OK w/DLP disabled               |
| @evannadeau      | 29.04 | mk3s mmu2s Latest FW                                    | OP 1.4.0 RaspPI 4B 2GB                           | 1.20.0      | nok                                        |
| @Foxies-CSTL     | 29.04 | AM8 Bear Ramps1.4/Marlin 2.0.5                          | 1.4.0 OctoPi 0.17.0                              | 1.19.0      | nok                                        |
| @MikeG-100       | 02.05 | Prusa Mk3S                                              | 1.4.0 OctoPi 0.17.0 RPi 4 (4GB)                  | 1.20.0      | nok                                        |
| @trogeat         | 02.05 | Ender 3 Pro / BIGTREETECH-SKR-mini-E3 / Marlin 2-bugfix | 1.4.0 pi3B+                                      | 1.20.0      | okay                                       |
| @ruralaccentt    | 02.05 | Prusa MK3S latest FW                                    |                                                  |             | nok w/DLP, okay w/DLP disabled             |
