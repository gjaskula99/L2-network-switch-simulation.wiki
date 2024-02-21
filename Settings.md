Simulator can be adjusted with various options to get different results. All below settings can be set from config file, which [example is provided with the repository](https://github.com/gjaskula99/L2-network-switch-simulation/blob/main/Switch.config). Please note if any error will occur simulator will proceed with default values. __Some settings are initialized after launch and can be altered only via config file.__ Config file must be present in the same folder as .jar and titled _Switch.config_.

__If simulator will stuck or fail it can be abandon at any time by pressing HALT button. This button is for emergency purposes as it kills the simulation thread and may result with further errors.__

## Interface status
Can be changed by checkboxes under the switch. If checked interface is UP and will receive and transmit data.

## Run for seconds
This field determines how much real time (seconds) simulator will be running for. __This applies to REAL COMPUTING TIME, not the switch running time in terms of interface speed.__ Therefore amount of traffic may differ on different hardware.

## eth speed
Determines the number of bytes to be processed in each [iteration](https://github.com/gjaskula99/L2-network-switch-simulation/wiki/Traffic-&-switching). Switch will receive n bytes, then switch n bytes and eventually transmit n bytes on each interface. If lower value being set, the switch will head to next stage quicker, which may prove useful in some cases. If set to 1, switch will move to next stage after processing each byte. If no traffic is processed in certain iteration, it will still count as a byte.

## Traffic generator type
Changes the [RNG](https://github.com/gjaskula99/L2-network-switch-simulation/wiki/Random-number-generators) used to compute time after which new frame will be generated. Each active interface uses __its own RNG__. RNG parameters can be adjusted with two fields labeled _RNG parameters_.

## Buffer size
Determines the number of frames that can be stored in each ingress and egress buffer regardless of the frame's size. Can be altered only via config.

## Switching mode
Chooses between two different [switching modes](https://github.com/gjaskula99/L2-network-switch-simulation/wiki/Traffic-&-switching#switching-modes).

## Percent of broadcast traffic
This field determines how many frames will be generated as broadcast frames and therefore being pushed to all active interfaces. __Please note that this setting does not apply to CAM table building and CAM table overflow__ - such frames will still be marked as broadcast.

## Force broadcast pushing
This settings alters the behaviour of switching mechanism as it normally requires all target interfaces to have free space to be able to switch broadcast frame. If enabled it allows switch to handle broadcast even if not all interfaces have space in egress (Tx) buffers. This will improve the switching performance but results in some broadcast frames being lost.

__IMPORTANT__

In some cases where incoming traffic is too intensive switch may stuck on switching broadcast traffic between interfaces. This will lead to a deadlock with all interfaces waiting for free memory in buffers and eventually with simulation failing. Enable this setting to prevent such case from occurring.

## Frame length
Allows to choose between fixed or varied frame [length](https://github.com/gjaskula99/L2-network-switch-simulation/wiki/Traffic-&-switching#traffic-generation).

## Frame handle time
Determines how much time is needed to [handle](https://github.com/gjaskula99/L2-network-switch-simulation/wiki/Traffic-&-switching#handling) (switch) the frame. Minimal handling time (instant) is equal to frame's length.

## Minimal delay between frames
This setting allows the addition of extra time before new frame will be generated. It is added to value computed by RNG.

## MAC flooding
If enabled it will modify the behaviour of eth0, which will be set to UP if disabled beforehand. At the beginning of each simulator's iteration:
* A random number of frames with non-existing MAC addresses will be created and pushed to eth0 ingress (Rx) buffer
* Number of frames is computed by uniform RNG in range from 0 to BUFFERSIZE
* Frames will have fake source MAC addresses starting with 21-37-69-12-34-RAND
* Destination MAC will be always set to broadcast
* Up to 100 fake addresses can be generated with uniform distribution
* If no space is left in buffer no more frames will be generated

This setting allows to investigate device behaviour during the MAC flooding attack. As the number of fake frames is random they may fully occupy the CAM table, on the other hand it may happen that no entry will be fake one. It is recommended to adjust CAM TTL and re-run the simulator if so.

Please note that fake frames will occupy eth0 ingress which may result in additional losts on that interface due to running out of memory.

## CAM table entry TTL
This setting determines how much time MAC address will be treated as valid and kept in CAM table. If it reaches zero, entry is removed. All values are decremented in the end of each simulator's iteration.

## CAM table size
This setting changes the number of entries (MACs) that can be present in the CAM table at one time. If there is no room in CAM table new address can not be added. Can be altered only via config.

## Charts
See: [Plotting charts](https://github.com/gjaskula99/L2-network-switch-simulation/wiki/Plotting-charts)