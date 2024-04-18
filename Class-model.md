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
* plot - provied support for chart generation
   * XYLineChart - plotting two vectors in 2D
* RNG - random number generators
   * Random - abstract base
   * Constant - not RNG at all
   * Exponential
   * Normal - also known as Gauss
   * Uniform
* traffic
   * Frame - datagram
   * Generator - obsolete, will be removed

# Objects and methods description

Please note: **only public elements are being described.**

## class Buffer

Class implements a basic functionality for Rx and Tx buffers.

Elements:
* Frame buffer[] - an array of elements in buffer.

### Buffer(int size)
Constructor.
Arguments:
* size - size of buffer

Returned value: none

### void clear()

Removes all elements from the buffer and sets currentSize to 0.

Returned value - none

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

Class implementing random numbers generator returning exact same value each time it is called. This class is not RNG at all and inherits from class Random to make further usage more convenient.

### Constant(double mean)

Constructor.

Arguments:
* Mean - expected value to be returned

Returned value - none

### double getNext()

Get new value from RNG.

Returned value - desired double.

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

Elements:
* State state - obsolete

State is enum {BLANK, INIT, RECEIVING, RECEIVED, SWITCINHG, SWITCHED, TRANSMITING, DONE, LOST}.

### Frame()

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

### Frame(String mac)

Creates new broadcast frame based on given MAC address which will be set as source. Frame length will be set to 64. Used in MAC flooding.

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

### MAC getDestination()

Returns MAC address of destination interface.

Returned value - MAC object referring to destination interface

### int getLength()

Returns length of the frame.

Returned value - integer representing frame's length. Between 64 and 1536

### MAC getSource()

Returns MAC address of source interface.

Returned value - MAC object referring to source interface.

### String getString()
Returns a formatted string which presents frame's data.

Returned value - string containing frame's addresses and length

### void setBroadcast()
Sets frame isBroadcast flag to true making it a broadcast frame.

Returned value - none

## class Generator

Obsolete and will be removed.


## class Interface

Class representing an ethernet interface of the switch.

Elements:
* RxBuffer Rx;
* TxBuffer Tx;

There is an enum class _State_ declared inside which represents the state of the interface. It has 3 possible values:
* INIT - interface is created
* UP - interface is receiving and transmitting frames
* DOWN - interface is not used

### Interface(int ID, int bufferSize)

Constructor. Calls buffers constructors and sets itself in INIT state.

Arguments:
* ID - number of interface in switch
* bufferSize - size of buffers of interface

Returned value - none

### Interface(int ID, int bufferSize, int hosts)

Constructor. Calls buffers constructors and sets itself in INIT state. Currently unused.

Arguments:
* ID - number of interface in switch
* bufferSize - size of buffers of interface
* hosts - number of hosts connected to this interface

Returned value - none

### int getHosts()
Returns number of hosts. Currently unused.

Returned value - integer containing number of connected hosts

### int getID()

Returns interface's ID.

Returned value - integer representing ID.

### State getState()

Returns state of the interface.

Returned value - enum State which represents interface state.

### Boolean isDown()

Checks if interface is down.

Returned value - true if interface state is State.DOWN

### Boolean isUp()

Checks if interface is up.

Returned value - true if interface state is State.UP

### void setState(State s)

Changes state of the interface.

Arguments:
* s - new state for the interface

Returned value - none

## class MAC

Class representing Medium Access Control (MAC) address. Address itself is held as char array with size of 12. Note that dashes are not present in array.

### MAC()

Constructor. Sets address to FF-FF-FF-FF-FF-FF.

Returned value - none

### MAC(int interfaceID, int hostID)

Constructor. Creates following address: 17-28-18-00-0InterfaceID-0HostID.

Arguments:
* interfaceID - ID of corresponding interface
* hostID - unused

Returned value - none

### MAC(String address)

Constructor. Creates address from string given as an argument and converts it to char array. String must have length of 12.

Returned value - none

### char getInterface()

Gets a character which represents address' interface.

Returned value - character which hold interface ID

### char getHost()

Gets a character which represents address' host. Unused.

Returned value - character which hold host ID

### char[] getMAC()

Gets an array containing MAC address.

Returned value - char array containing elements of address. Length is always 12.

### String getString()

Returns string containing address in readable format (with dashes).

Returned value - string with formatted MAC address

## class MACTable

MAC Table (also referred to as CAM Table) holds MAC addresses used during frames switching process.

### MACTable(int valid, int size)

Constructor.

Arguments:
* valid - default validity for new entries. It will be decremented each iteration. Address will be removed if this value reaches 0.
* size - maximum number of MAC addresses held in table at one time.

Returned value - none

### void decrement()

Decrements validFor value for each entry.

Returned value - none

### boolean exists(MAC addr)

Checks if given address is present in the table.

Arguments:
* addr - MAC address to be checked

Returned value - true if addr is present in the table

### void flush()

Erases all content of table.

Returned value - none

### int getInterfaceByMAC(MAC addr)

Finds a source interface number corresponding with given MAC address.

Arguments:
* addr - MAC address to be checked

Returned value - number of interface which corresponds with given address

### int getSize()

Gets the size parameter from MAC table which holds information about current number of entries in that table.

Returned value - integer representing number of entries

### void isAlive(l2.MAC Mac)

Restores default value of validFor if given address is present in the table. Does nothing if address does not exist.

Arguments:
* Mac - address to be checked and refreshed

Returned value - none

### String listTable()

Returns a string presenting content of table.

Returned value - formatted string with address, their interfaces and validFor time

### void pop()

See: void validate()

### boolean push(MAC addr, int inter)

Adds new entry to the table.

Arguments:
* addr - MAC address to be inserted
* inter - source interface ID to be linked with this MAC address

Returned value - true if successfully added, false if table is full

### void setDefaultValidity(Integer newVal)
Change default validity for entries. This will apply only for new entries and refreshed ones.

Arguments:
* newVal - new defaultValidity

Returned value - none

### void validate()

Removes entries which validFor value is equal or smaller than 0.

Returned value - none

## class Normal extends Random

Random numbers generators with normal (Gauss) distribution.

### Normal()

Constructor. Uses 0.0 for both mean and deviation.

Returned value - none

### Normal(double m, double d)

Constructor. m reflects the mean value, d reflects standard deviation.

Returned value - none

### double getNext()

Gets a random number.

Returned value - a double with Gauss distribution.

### double getNext(Integer n)

Gets a random number.

Arguments:
* n - indicates how many values are being used to compute returned value. The more the higher the accuracy.

Returned value - a double with Gauss distribution.

## abstract class Random

An abstract class used as base for other random numbers generators.

### abstract double getNext();

Gets new random value from certain RNG.

Returned value - a random double number

## class RxBuffer extends Buffer

Implements input (ingress) buffer of each interface. This class is also responsible for the traffic generation. There is an additional array representing number of bytes received for the each frame but it is not in use.

Elements:
* int Idle - represents a time after which next frame can be received (generated)

### RxBuffer(int size)

Constructor.

Arguments:
* size - maximum number of elements to be held in the buffer

Returned value - none

### int getStatus(int index)

Gets a state of frame in certain place in the buffer. Unused.

Arguments:
* index - index of element in the buffer

Returned value - int representing how much bytes has been received

### Frame pop()

Removes frame from index 0.

Returned value - frame that has been removed

### boolean push(Frame f)

Adds new frame to the buffer.

Arguments:
* f - frame to be added

Returned value - true if successfully added frame to the buffer

### void setStatus(int index, int newStatus)

Seta state of frame in certain place in the buffer to the state given as argument. Unused.

Arguments:
* index - index of element in the buffer
* newStatus - int representing new frame status

Returned value - none

### boolean updateStatus(int index)

Decrements a state of frame in certain place in the buffer. Unused.

Arguments:
* index - index of element in the buffer

Returned value - true if state is 0 which means that frame has been fully received

## class Simulator extends JFrame implements ActionListener

Prime class which represents entire simulator and basically makes this thing work.

Elements:
* Global variables
   * serialVersionUID
   * static Simulator main - used for thread
   * Integer time - time for which simulator will be running
   * Thread thread - simulation thread
   * Boolean isRunning - check for simulation running
   * Exponential handlingRng - RNG used for handling time if exponential is used
   * Uniform lengthRng - RNG used for frame length if varied size is used
   * enum RNGTYPE {UNIFORM, EXP, NORMAL} - variable declaration representing rng type used for traffic generation
   * RNGTYPE rngSelected - RNG type chosen for traffic generation
   * Boolean frameFixedSize - flag informing if frames are supposed to have same lengths. Default is true.
   * Integer INTERFACESPEED - how much data to handle in each stage
   * Integer broadcastTreshold - percent of broadcast frames generated
   * Integer MACTimeToLive - Time To Live value for CAM table entries
   * Boolean MACFlooding - enable MAC attack mode
   * Boolean CutThrough - switching mode
   * Boolean forceBroadcastPush = push broadcast if not all engress buffers has memory left
* Constants
   * static final Integer BUFFERSIZE - maximum size of buffer. Default is 10.
   * static final Integer PORTNUMBER - number of ethernet ports. Defualt is 8.
* Statistics
   * double TotalLost - percentage of lost traffic
   * double DataInVal - ammount of data generated in Mb
   * double DataOutVal - ammount of data transmitted in Mb
   * Integer handlingMode = value representing mode for handling time computing. 0 for instant, 1 for 10% etc.

* Logic
   * Switch mySwitch - switch used for simulation
   * Random[] interfaceRNG - array of RNGs used by interfaces to generate traffic
   * Uniform targetPortRNG - uniform RNG used for choosing destination interface
   * Uniform broadcastRNG - uniform RNG used to compute number of broadcast frames
* Multiple GUI elements that are not listed here
* Vectors containing data for charts plotting

### Simulator()

Constructor.

Returned value - none

### void main(String[] args)

Calls Simulator constructor.

Returned value - none

### class Task extends Thread

Inner class used for multithreading.

#### Task()

Constructor.

Returned value - none

#### void run()

Method where entire simulation takes place. Called after thread creation in action listener and interupted at the end.

Returned value - none

### void actionPerformed(ActionEvent e)

Action listener.

Arguments:
* e - object representing event that called the listener

Returned value - none

### void disableGUI()

Disables user interface and controls before starting simulation.

Returned value - none

### void enableGUI()

Enables user interface and controls after stopping simulation.

Returned value - none

### void setStatus(String msg, Boolean isError)

Changes status label on the top of the window and prints the same string to the CLI.

Arguments:
* msg - string to be printed
* isError - if set to true JLabel color will be changed to red, otherwise is black

Returned value - none

## class Switch

Class representing physical L2 network unmanaged switch.

Elements:
* Interface[] ethernet - an array of interfaces. Default size is 8.
* MACTable CAM - used to hold MAC addresses.

### Switch(int buffer)

Constructor. CAM size will be set to 32.

Arguments:
* buffer - defines sizes of Rx and Tx buffer of swtich's interfaces

Returned value - none

### Switch(int buffer, int hosts, int CAMsize)

Constructor.

Arguments:
* buffer - defines sizes of Rx and Tx buffer of swtich's interfaces
* hosts - unused
* CAMsize - maximum number of elements in CAM Table.

Returned value - none

### Integer getNumberOfActiveInterfaces()

Checks how many interfaces are in State.UP.

Returned value - integer representing number of active interfaces. By default it's between 0 and 7.

### void initializeRemainingInterfaces()

Loops through all interfaces. If interface is in State.INIT it is changed to State.DOWN.

Returned value - none

### String listInterfaces()

Gather information about all interfaces.

Returned value - formatted string containing IDs and states

### void receive()

Currently implemented in class Simulator. Unused.

Returned value - none

### void transmit()

Currently implemented in class Simulator. Unused.

Returned value - none

## class TxBuffer extends Buffer


Implements output (egress) buffer of each interface. There is an additional array representing number of bytes transmitted for the each frame but it is not in use.

Elements:
* int Idle - represents a time after which next frame can be transmitted
* intIdleSwitch - represents a time after which next frame can be moved from any Rx buffer to this buffer

### TxBuffer(int size)

Constructor.

Arguments:
* size - maximum number of elements to be held in the buffer

Returned value - none

### int getStatus(int index)

Gets a state of frame in certain place in the buffer. Unused.

Arguments:
* index - index of element in the buffer

Returned value - int representing how much bytes has been transmitted

### Frame pop()

Removes frame from index 0.

Returned value - frame that has been removed

### boolean push(Frame f)

Adds new frame to the buffer.

Arguments:
* f - frame to be added

Returned value - true if successfully added frame to the buffer

### void setStatus(int index, int newStatus)

Seta state of frame in certain place in the buffer to the state given as argument. Unused.

Arguments:
* index - index of element in the buffer
* newStatus - int representing new frame status

Returned value - none

### boolean updateStatus(int index)

Decrements a state of frame in certain place in the buffer. Unused.

Arguments:
* index - index of element in the buffer

Returned value - true if state is 0 which means that frame has been fully received

## class Uniform extends Random

Class implementing random numbers generator with uniform distribution. Inherits from class Random.

### Uniform()

Constructor.

Returned value - none

### double getNext()

Get new value from RNG.

Returned value - random double with uniform distribution.

### int getNextInt(int min, int max)

Get new integer value from RNG

Returned value - random integer with uniform distribution from specified range.

## class XYLineChart

This class provied support for generating a 2D chart from two vectors.

### XYLineChart(Vector<Double> xData, Vector<Double> yData, String chartTitle, String xTitle, String yTitle)

Creates a new 2D plot in separate window from doubles in vectors given as arguments. Labels are set to match next arguments.

Arguments:
* xData - data to be displayed on X axis
* yData - data to be displayed on Y axis
* chartTitle - string to be used as window's title and displayed above the chart
* xTitle - displayed X axis label
* yTitle - displayed Y axis label

Returned value - none.