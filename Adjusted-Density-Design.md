### `get_adjusted_density(map, path_to_map, ms)`
Returns 2-dimensional array with the following details:
* timestamp for each hit object (excluding spinners), in milliseconds since the song's start
* total adjusted density on the screen at the timestamp of the present hit object, including the hit object's own density.
To assist `get_adjusted_hitobject`, it keeps track of the arrays, `timestamp_array`, `coordinate_array`, `angle_array`, and `density_per_hitobject`, all of which correspond to each hit object in order.

Since `line` is not an integer, the variable `d` is used to index from those arrays. `d` represents the present hit object, `d - 1` represents the previous, and so on.

### `get_adjusted_hitobject(line, coordinate_array, d)`
Returns the density value of a single hit object, which is the product of `distance_multiplier`, `angle_multiplier`, and `length_multiplier`. These values are returned from the next 3 functions on this page.

### `get_distance_multiplier`
Finds [Euclidean distance](https://en.wikipedia.org/wiki/Euclidean_distance) between the present and previous hitobjects, then enters it into [this formula](https://www.desmos.com/calculator/smxmzvasad).

### `get_angle_multiplier`
Finds the [angle between the two vectors](https://www.geeksforgeeks.org/how-to-find-the-angle-between-two-vectors/) formed by the present hit object and two previous hit objects in respective order, then enters it into [this formula](https://www.desmos.com/calculator/827fzoofho).

### `get_length_multiplier`
Takes the length from the hit object's `line` and enters it into [this formula](https://www.desmos.com/calculator/dl1o5rqfw8). This may be revised one day, but for now, length is insignificant and will always return a multiplier greater than 1.
