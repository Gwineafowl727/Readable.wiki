# Readability Rating (RR)

RR is derived through a weighting system (much like osu!’s total PP system) incorporating the results of individually evaluating the density $d_f$ of each frame density (excluding spinners) with $f-1$ being the index of the array of frame densities sorted from highest to lowest and $n$ being the size of the array (and number of hit objects).

```math
RR = \sum_{f=1}^n  d_f(0.95) ^{f-1} = d_1(1) + d_2(0.95) + d_3(0.9025)\dots
```

# Frame Density

Each hit object will be assigned a frame density. Because each raw density will only be determined by the presence of a hit object's two predecessors, frame density exists to account for all of the hit objects on the screen. Frame density will be composed by a weighting system that favors raw densities of hit object that are closer in time to the current hit object.
```
Example:

AR: equivalent to 500 ms
Circle 1: at 950 ms with raw density D1
Circle 2: at 1001 ms with raw density D2
Circle 3: at 1400 ms with raw density D3
Circle 4: at 1500 ms with raw density D4

Circle 1's frame density:

Df = D1^(sqrt(500/500))
= D1
Circle 2's frame density:

Df = D1^(sqrt((500-(1001-950)/500)) + D2
≈ D1^0.9476 + D2

Circle 3's frame density:

Df = D1^(sqrt((500-(1400-950)/500)) + D2^(sqrt((500-(1400-1001)/500)) + D3
≈ D1^0.3162 + D2^0.4494 + D3

Circle 4's frame density:
Df = D2^(sqrt((500-(1500-1001)/500)) + D3^(sqrt((500-(1500-1400)/500)) + D4
≈ D2^0.0447 + D3^0.8944 + D4
```

# Raw Density

Each hit object will be assigned a raw density, the foundation of what builds up frame density. It will be given by multiplying the factors that follow on this page together.

### `distanceFactor`

First take the Euclidean distance between the current hit object and the previous hit object (or end, if the previous hit object is a slider), then enter the result into this [equation](https://www.desmos.com/calculator/q53zdovpss).

```
EXAMPLE

Circle 1: x=100, y=200
Circle 2: x=400, y=600

EuD = sqrt((400 - 100)^2 + (600 - 200)^2) = 500

distanceFactor = (log(EuD/10) / 3) + 0.595
= (log(500/10) / 3) + 0.595
≈ 1.1613
```
### `deltaDistanceFactor`



### `angleFactor`

### `stackFactor`

### `sliderFactor`

