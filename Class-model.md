Simulator consists of the following packages and classes:
* buffer - classes used to store traffic
   * Buffer - base for Rx and Tx
   * RxBuffer - ingress traffic
   * TxBuffer - egress traffic
* l2 - classes referring to networking and handling traffic
   * Interface - switch ethernet port
   * MAC - layer 2 physical address
   * MACTable - also referred to as CAM Table
   * Simulator - ACTUAL SIMULATOR
   * Switch - l2 network device
* RNG - random number generators
   * Random - abstract base
   * Exponential
   * Normal - also known as Gauss
   * Uniform
* traffic
   * Frame - datagram
   * Generator - obsolete, will be removed

# Objects and methods description

Coming soon. **Only public elements are being described.**

## class Buffer

Class implements a basic functionality for Rx and Tx buffers.

Elements:
* Frame buffer[] - an array of elements in buffer.

### Buffer(int size)
Constructor.
Arguments:
* size - size of buffer

Returned value: none

### boolean isEmpty()
Checks if buffer is empty.

Returned value: true if buffer is empty, false if it's not

### boolean isFull()
Checks if buffer is full.

Returned value: true if buffer is full, false if it's not

### int getCurrentSize()

Gets current size of buffer - number of elements in it.

Returned value - number of elements in buffer. Returns 0 if empty.

### int getSize()

Returns maximum size of buffer.

Returned value: maximal size of buffer which was given in the constructor

### String getString()
Returns information about elements in buffer.

Returned value - formatted string with elements of buffer

### Frame pop()

Removes frame from the buffer. Frame from position 0 is always being removed.

Returned value: frame that has been removed from buffer

### boolean push(Frame f)

Adds new frame in the buffer.

Arguments:
* f - frame to be added

Returned value: true if frame was successfully added

## class Exponential extends Random

Class implementing random numbers generator with exponential distribution. Inherits from class Random.

### Exponential(double Lambda)

Constructor.

Arguments:
* Lambda - parameter used to scale the distribution

Returned value - none

### double getNext()

Get new value from RNG.

Returned value - random double with exponential distribution.

## class Frame

Class representing a frame - layer 2 data unit.

### public Frame()

Constructor. Set length to 0 and creates new MAC addresses filled with Fs.

Returned value - none

### Frame(int initLength, int sourceInterface, int destInterface, int sourceHost, int destHost)

Constructor. Generates a unicast frame.

Arguments:
* initLength - length of the frame. Between 64 and 1536. If beyond range a margin value will be set.
* sourceInterface - number of interface where frame was generated
* destInterface - number of target interface
* sourceHost - UNUSED
* destHost - UNUSED

Returned value - none

### Frame(int initLength, int sourceInterface, int sourceHost)
Constructor. Generates a broadcast frame.

Arguments:
* initLength - length of the frame. Between 64 and 1536. If beyond range a margin value will be set.
* sourceInterface - number of interface where frame was generated
* sourceHost - UNUSED

Returned value - none

### Boolean getBroadcast()
Checks if frame is a broadcast or unicast frame.

Returned value - returns true if frame is broadcast, false if it is unicast

### l2.MAC getDestination()

Returns MAC address of destination interface.

Returned value - MAC object referring to destination interface.

### int getLength()

Returns length of the frame.

Returned value - integer representing frame's length. Between 64 and 1536.

### l2.MAC getSource()

Returns MAC address of source interface.

Returned value - MAC object referring to source interface.

### String getString()
Returns a formatted string which presents frame's data.

Returned value - string containing frame's addresses and length

### void setBroadcast()
Sets frame isBroadcast flag to true making it a broadcast frame.

Returned value - none

