# Class model

Simulator consists of the following packages and classes:
* buffer
   * Buffer - base for Rx and Tx
   * RxBuffer
   * TxBuffer
* l2
   * Interface
   * MAC
   * MACTable - also referred to as CAM Table
   * Simulator - ACTUAL SIMULATOR
   * Switch
* RNG
   * Random - abstract base
   * Exponential
   * Normal
   * Uniform
* traffic
   * Frame
   * Generator - obsolete, will be removed