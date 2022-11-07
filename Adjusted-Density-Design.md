### `get_adjusted_density(map, path_to_map, ms)`
The universal function of adjusted density. Returns a 2-dimensional array with the following details for each row:
* timestamp for each hit object (excluding spinners), in milliseconds since the song's start
* total adjusted density on the screen at the timestamp of the present hit object, including the hit object's own density.

Defined variables and arrays:
`timestamp_array`: timestamps for each hit object.
`coordinate_array`: 2-sized arrays containing the x and y osu!pixel coordinates for each hit object. If the hit object is a slider, the coordinate represents the end point.
`angle_array`: `angle` for each hit object.
* Since `line` is not an integer, the variable `p` is utilized to index from those arrays. `p` represents the present hit object, `p - 1` represents the previous, and so on. `p` equals zero on the first loop, then adds up by 1 each time.

### `get_adjusted_hitobject(line, coordinate_array, p)`
Returns the density value of a single hit object, which is the product of `distance_multiplier`, `angle_multiplier`, and `length_multiplier`. These values are returned from the next 3 functions on this page.

# Multiplier functions
### `get_distance_multiplier`
Finds [Euclidean distance](https://en.wikipedia.org/wiki/Euclidean_distance) between the present and previous hit objects, then enters it into [this formula](https://www.desmos.com/calculator/smxmzvasad).

### `get_angle_multiplier`
Defines `angle` as the [angle between the two vectors](https://www.geeksforgeeks.org/how-to-find-the-angle-between-two-vectors/) formed by the present hit object and two previous hit objects in respective order. Then checks for and produces `resulting` on the following conditions:
1. If `angle` is the opposite sign of `angle_array[p - 1]`, add the absolute values of both to produce `resulting`.
2. If `angle` is the same sign of `angle_array[p - 1]`, `resulting` equals `angle`.

Then enter `resulting` into [this formula](https://www.desmos.com/calculator/ug1xywioa3) and return both that and `angle`.

This is to ensure that a janky or zig-zaggy pattern is worth more density than a rounded or circular one. You know the zig-zag bursts on Rubik's Cube top diff? Imagine if those were a circular pattern; they would definitely be more readable.

### `get_length_multiplier`
If the present hit object is a slider, takes the length from the hit object's `line` and enters it into [this formula](https://www.desmos.com/calculator/dl1o5rqfw8). This may be revised one day, but for now, length is insignificant and will always return a multiplier greater than 1.

If the present hit object is a circle, return 1.
