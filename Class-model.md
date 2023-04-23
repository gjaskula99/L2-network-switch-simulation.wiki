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

Coming soon