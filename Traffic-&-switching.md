After starting simulator operates in following stages:
- Locks GUI and resets progress bar
- Creates thread for running the actual simulation
- Creates random number generators chosen for traffic sources
- Runs while loop for specified time
   - Receiving stage - simulator is creating frames and pushes them into Rx buffers
   - Switching stage - simulator is moving frames between Rx and Tx buffers
   - Transmitting stage - simulator is removing frames from Tx buffers
   - Update stage - each second user interface is being updated with simulation data
- Enables GUI
- Calculates final data and statistics
- Interrupts the thread

Switch is working in asynchronous mode - frame can be received and transmitted at any time. There is no direct corellation between time of receive and transmission. The basic time unit distinguished by the simulator is 1B (one byte), which is its primary level of operation. Each stage (excluding update) is being run for specified amount of times where 1 iteration is understood as processing 1 byte of data. Number of bytes per loop run is specified by _eth speed_ parameter.

# Traffic generation

Switch is operating with 8 ethernet interfaces which can be set to UP or DOWN state. If interface is in DOWN state it does not generate any traffic.

New frame can be created only if:
- Interface is UP
- Rx.idle is 0

If buffer is full frame will be immediately lost.

Interfaces that are UP will be generating frames in certain amount of time. It can be described as follows:
$$t = FrameLength + RNG() + Constant$$

where:
- FrameLength is length in bytes of corresponding frame
- RNG() is value returned by chosen random number generator. If exponential lambda = 0.1 0.001 or 0.001 is being used
- Constant is *minimal delay between frames* value provided by the user

Interface will be idle for the time $t$. Frame is being put in Rx buffer of the interface and remains there unless switched.

If varied frame length is chosen it will be computed as follows:
$$length = 64 * (int) (RNG() * 24 + 1)$$
where:
- (int) is casting floating point variable to integer
- RNG() is is value returned by chosen random number generator

All frames lengths are multiplies of 64 and will be between 64 to 1536. They are later treated as bytes.

Uniform integer is being computed in range (0, 99). If it is smaller than broadcastTreshold frame will be marked as broadcast. Otherwise target interface will be described by the following formula: 

$$target = RNG(min, max)$$

where:
- RNG() is the integer value returned by uniform random number generator
- min, max are range arguments of random value

If target value is pointing at DOWN interface it is computed again. Default RNG arguments are 0 and 7.

# Handling

The switching mechanism is based on the shared bus that can be used by each interface. Frequency of the bus is abstract - in the terms of simulation it is high enough to allow each interface to handle same amount of traffic. The amount depends on *eth speed* setting.

In this stage simulator is moving frames between Rx buffer of source interface to the Tx buffer of destination interface. Fram can be switched only when:
- Both source and destination interfaces are UP
- Rx buffer is not empty
- Tx.IdleSwitch is 0

If above conditions are met, frame will be moved from Rx buffer to destination interface's Tx buffer. Tx.IdleSwitch value will be set to:
- for instant handling mode
$$t = length$$
- for 10% of frame length
$$t = length + length / 10$$
- for 25% of frame length
$$t = length + length / 4$$
- for 50% of frame length
$$t = length + length / 2$$
- for 100% of frame length
$$t = length + length$$
- for exponential mode
$$t = length + Exp(\lambda)$$

where:
- length is length of handled frame
- RNG() is random number generator with exponential distribution and lambda: 0.001, 0.01 or 0.1

Also, in this stage CAM table is being updated. CAM is checked for presence of source MAC address. If present its *validFor* value will be updated to default. If not it will be added to the table. If target address is not present in CAM table frame will be set to broadcast and pushed to all other interfaces. If no memory is available new entry will not be added to the table.

Frame can be pushed to egress (Tx) buffer only if there is a free cell in buffer's array. If no space is left loop will terminate and simulator will proceed to transmitting phase immediately. This applies also to broadcast frames where all target buffers must have space available. Broadcast can be forced to be pushed even if not all egress buffers have space available by enabling _Force broadcast pushing_ setting.

## Switching modes
Switch can operate in two separate modes:
* Cut-through (CT) - in this mode frame is being pushed to ingress (Rx) buffer of source interface immediately after being created. Therefore it can be handled instantly even before being completely received. This is a simplification from real life where switch must wait for header with MAC address to be received before starting to handle the frame.
* Store&forward (SF) - in this mode frame is being pushed to the ingress (Rx) buffer after waiting given idle time. Eventually frame will be placed in a buffer when SF_Idle will be equal to 0, then proper Rx.Idle is being set to correspond with traffic intensity. Therefore frame will be handled after being fully received by switch. This mode is available only with fixed frame length as it needs to be computed beforehand.

Please note that both modes can give similar results with intensive traffic.

# Transmitting
Transmission can take place only if:
- Interface is up
- Tx buffer is not empty
- Tx.Idle is 0

The idle time is equal to:
$$t = length$$
where:
- length is length of transmitted frame

Eventually frame is being removed from the system. Frames will be transmitted whenever above conditions are met.