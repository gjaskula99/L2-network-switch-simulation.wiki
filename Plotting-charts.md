Simulator supports chart generation based on simulation results. All data is being stored in following vectors:
* CAM TTL - value of Switch.MACTable.DefaultVailidity which represents time for which entry in CAM table is considered valid before being removed.
* Broadcast % - percentage of broadcast traffic excluding MAC table learning. Displayed in range 0-100 e.g. value 0.05 is showed as 5.
* Received frames - total number of frames received on all active interfaces. Does not include lost frames.
* Transmitted frames - total number of frames transmitted from all active interfaces.
* Lost % - ammount of trafic lost due to no memory in ingress buffers. Displayed in range 0-100 e.g. value 0.05 is showed as 5.
* Transmitted broadcast - total number broadcast frames transmitted from all active interfaces.
* Traffic intensity - RNG parameter used traffic generation. Please not only first value is being used.
* Data in (Mb) - ammount of data in megabytes generated on all active interfaces. This includes both received and lost frames and may be inconsistent with number of received frames.
* Data out (Mb) - ammount of data in megabytes transmitted from all active interfaces. Corresponds with transmitted frames.

User has ability to choose data for X and Y axis by using ComboBoxes next to *Generate chart*. Chart will be displayed in new window after hitting *Create chart*. *Clear charts data* will erase all data from above vectors. Please note that simulation statistics are not being cleared automatically after starting new simulation. If current results are not cleared (with *Clear stats*, *Flush memory*, *Clear all buffers*) simulator will append new results to the exisiting ones.

![obraz](https://github.com/gjaskula99/L2-network-switch-simulation/assets/81091594/f3fba83e-a548-464d-a0a4-ddec6a466bf6)

Plotting is supported by external library. By default Windows binaries are provided in /lib folder. For more details please refer to [JFreeChart library documentation.](https://www.jfree.org/jfreechart/)