# Random number generators

Simulator is equipped with numerous RNGs that can be chosen by user to perform different operations.
Currently below RNGs are provided:
- Uniform
- Exponential
- Normal (Gauss)

Each generator inherits from abstract class _random_.

## Usage
Each generator is called by method getNext() which returns a random double. All RNGs are based on Java-provided class Math.random and will be refer to as RANDOM. All results should be between 0 and 1 unless generator's parameters are changed.

## Uniform
$$r = RANDOM$$

## Exponential
$$r = -lambda^(-1) * ln(RANDOM);$$
where _lambda_ is a scaling parameter. By default 1 is being used.

## Normal
$$\frac{\sum_{i=0}^n RANDOM}{n}$$
where n is number of elements. By default 6 is being used.