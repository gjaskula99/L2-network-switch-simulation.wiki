Simulator is equipped with numerous RNGs that can be chosen by user to perform different operations.
Currently below RNGs are provided:
- Uniform
- Exponential
- Normal (Gauss)

Each generator inherits from abstract class _random_.

## Usage
Each generator is called by method getNext() which returns a random double. All RNGs are based on Java-provided class Math.random and will be refered to as RANDOM - should be between 0 and 1 unless generator's parameters are changed.

## Uniform
$$r = RANDOM(MIN, MAX)$$

## Exponential
$$r = -\lambda^{(-1)} * ln(RANDOM);$$
where $\lambda$ is a scaling parameter. By default 1 is being used.

## Normal
$$( \frac{\sum_{i=0}^{n} RANDOM}{n} - 0,5) * 10 * deviation + mean$$
where n is number of elements. By default 6 is being used. This is an empirical approximation. If not specified mean will be set to 0 and deviation to 1.

## Constant
$$r = mean$$
where mean is desired value. This RNG will always return the same value and is used to generate frames in constant times.