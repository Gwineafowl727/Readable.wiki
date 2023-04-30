_Note: these numbers are not final and will certainly face balance patches in the future._

# Readability Rating (RR)

RR is derived through a weighting system (much like osu!’s total PP system) incorporating the results of individually evaluating the density $d_k$ of each hit object (excluding spinners) with $k-1$ being the index of the array of densities sorted from highest to lowest and $n$ being the size of the array (and number of hit objects).
```math
RR = \sum_{k=1}^n  d_k(0.95) ^{k-1} = d_1(1) + d_2(0.95) + d_3(0.9025)\dots
```

_To clarify,_ $d_1$ _is the highest density value, and_ $d_2$ _is the 2nd highest density value. They are not the values of the 1st and 2nd hit objects._

# Density

```math
d_k = (distance factor)(change of distance factor)(angle factor)(slider length factor)(stack factor)
```

euclidean distance 
```math
D_n = \sqrt{(x_{k_n} - x_{k_{n-1}})^2 + (y_{k_n} - y_{k_{n-1}})^2}
```

change of distance
```math
\frac {dD}{dn}(n) = {D_{n-1} - D_n}
```
