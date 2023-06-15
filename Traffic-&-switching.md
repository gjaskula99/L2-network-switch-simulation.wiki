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

Switch is working in asynchronous mode - frame can be received and transmitted at any time. There is no direct corellation between time of receive and transmission. The basic time unit distinguished by the simulator is 1B (one byte), which is its primary level of operation.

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
- RNG() is value returned by chosen random number generator. If exponential lambda = 0.001 is being used
- Constant is *minimal delay between frames* value provided by the user

Interface will be idle for the time $t$. Frame is being put in Rx buffer of the interface and remains there unless switched.

If varied frame length is chosen it will be computed as follows:
$$length = 64 * (int) (RNG() * 24 + 1)$$
where:
- (int) is casting floating point variable to integer
- RNG() is is value returned by chosen random number generator

All frames lengths are multiplies of 64 and will be between 64 to 1536. They are later treated as bytes.

Target interface is described by the following formula: <u>PENDING CHANGE - see [#2](https://github.com/gjaskula99/L2-network-switch-simulation/issues/2)</u>
$$target = (int) (RNG() * 8.1)$$

where:
- (int) is casting floating point variable to integer
- RNG() is is value returned by chosen random number generator

If target value is pointing on DOWN interface it is computed again. If target value is greater than 7 broadcast frame is being generated. About 10% of generated frames will be broadcast for 8.1.

Also, in this stage CAM table is being updated. CAM is checked for presence of source MAC address. If present its *validFor* value will be updated to default. If not it will be added to the table.

# Handling in store and forward mode
In this stage simulator is moving frames between Rx buffer of source interface to the Tx buffer of destination interface. Fram can be switched only when:
- Both source and destination interfaces are UP
- Rx buffer is not empty
- Tx buffer is not full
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
$$t = length + RNG()$$

where:
- length is length of handled frame
- RNG() is random number generator with exponential distrubition and lambda 0.001

# Handling in cut through mode
Not yet implemented.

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