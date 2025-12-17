# Roots of Irrational Powers

A project to recreate the iconic spiral from Alfred Hitchcock's *Vertigo* (1958), starting from an exploration of irrational rotations on the complex plane.

## The Vertigo Spiral

| Original | Recreation v1 | Recreation v2 |
|:--------:|:-------------:|:-------------:|
| ![Original](vertigo_purple_spiral.png) | ![v1](vertigo_recreation.png) | ![v2](vertigo_recreation_v2.png) |

The classic Vertigo spiral uses a rotating, decaying ellipse to create its hypnotic effect. The recreation uses parametric equations that combine exponential decay with rotation:

```python
x1 = cos(i/10) * exp(-i/decay)
y1 = 1.8 * sin(i/10) * exp(-i/decay)  # stretched vertically
vx = cos(i/d)*x1 - sin(i/d)*y1        # rotation transform
vy = sin(i/d)*x1 + cos(i/d)*y1
```

The v2 version layers multiple spirals with varying opacity to better capture the depth of the original.

## The Beginning: Irrational Rotations

![Irrational Rotation Spiral](vertigo.png)

This project started with exploring what happens when you plot complex numbers on the unit circle using irrational angular increments:

```
z = cos(2*pi*i/e) + i*sin(2*pi*i/e)
```

where `e` is Euler's number (~2.71828). Because `e` is irrational, the angle `2*pi/e` is an irrational fraction of a full rotation. The points never perfectly align or repeat, creating distinctive spiral interference patterns.

This is related to the concept of **irrational rotation** in dynamical systems and the **equidistribution theorem**, which states that the sequence of points will be uniformly distributed around the circle in the limit.

## Requirements

- Python 3
- NumPy
- Matplotlib

## Usage

Run the Jupyter notebook `vertigo_spiral.ipynb` to generate the visualizations.
