# Readability Rating (RR)

RR is derived through a weighting system (much like osu!’s total PP system) incorporating the results of individually evaluating the density $d_f$ of each frame density (excluding spinners) with $f-1$ being the index of the array of frame densities sorted from highest to lowest and $n$ being the size of the array (and number of hit objects).

```math
RR = \sum_{f=1}^n  d_f(0.95) ^{f-1} = d_1(1) + d_2(0.95) + d_3(0.9025)\dots
```

# Frame Density

