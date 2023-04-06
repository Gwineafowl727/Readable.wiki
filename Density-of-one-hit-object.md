### `get_adjusted_density(map, path_to_map, ms)`
The universal function of adjusted density. Returns a 2-dimensional array with the following details for each row:
* timestamp for each hit object (excluding spinners), in milliseconds since the song's start
* total adjusted density on the screen at the timestamp of the present hit object, including the hit object's own density.

Defined variables and arrays:

* `timestamps`: contains the `ts` for each hit object.

* `coordinates`: contains the `coord` for each hit object, represented by 2-sized arrays containing the x and y osu!pixel coordinates. If the hit object is a slider, the coordinate archived in here represents the end point.

* `angles`: contains the `angle` for each hit object.

* `densities`: contains the `density` for each hit object.

* `line`: the contents of the line being read during each loop.

* `p`: utilized to index from those arrays. `p` represents the previous hit object, `p - 1` represents the 2nd previous, and so on. `p` starts as -1 and increments up by 1 for each loop.

Function steps:
1. Scrolls down the `.osu` file, stopping once `line.startswith('[HitObjects]')` is true.
2. Starts loop that continues until every `line` has been read and dissected by `get_adjusted_hitobject`.
3. Appends data mined from each line to designated arrays for future use.
4. Return a row stack of `timestamps` and `densities`.

### `get_adjusted_hitobject(line, coordinates, p)`
Returns the following:

* `ts`, which is the timestamp of the present hit object.

* `coord`, which is the 2D array with the x and y coordinates of the present hit object. If the hit object is a slider, this function will return the end point, but for the multiplier functions, it will give the beginning point.

* `angle`, which is the second raw value returned from `get_angle_factor`.

* `density`, which is the product of `distance_factor`, `distance_diff_factor`, `angle_factor`, `length_factor`, and `stack_factor`. These values are returned from the next group of functions on this page.

# Factor functions
### `get_distance_factor`
 Returns the result of entering `distance` into [this formula](https://www.desmos.com/calculator/q53zdovpss).

### `get_distance_diff_factor`
If `distance_diff` is positive, returns the result of entering `distance_diff` into [this formula](https://www.desmos.com/calculator/zt0glrooej). Otherwise, return `1`.

### `get_angle_factor`
Checks for and produces `resulting` on the following conditions:
1. If `angle` is the opposite sign of `angle_array[p]`, add the absolute values of both to produce `resulting`.
2. If `angle` is the same sign of `angle_array[p]`, `resulting` equals the absolute value of `angle`.

_This is to ensure that a janky or zig-zaggy pattern is worth more density than a rounded or circular one. You know the zig-zag bursts on Rubik's Cube top diff? Imagine if those were a circular pattern; they would certainly be more readable._

Then returns the result of entering `resulting` into [this formula](https://www.desmos.com/calculator/ug1xywioa3).

### `get_length_factor`
If the present hit object is a slider, takes the length from the hit object's `line` and enters it into [this formula](https://www.desmos.com/calculator/dl1o5rqfw8). This may be revised one day, but for now, length is insignificant and will always return a multiplier greater than 1.

If the present hit object is a circle, return 1.

### `get_stack_factor`
Returns the result of entering `stack` into [this formula](https://www.desmos.com/calculator/uuugxgudsk).

# Helper functions

### `get_distance`
returns the [Euclidean distance](https://en.wikipedia.org/wiki/Euclidean_distance) between `coordinate_array[p]` and `coordinate_array[p - 1]`.

### `get_distance_diff`
Returns a fractional value of the present hit object's `distance` minus `get_distance(coordinates[p], coordinates[p - 1])`.

### `get_angle`
Returns the [angle between the two vectors](https://www.geeksforgeeks.org/how-to-find-the-angle-between-two-vectors/) formed by the present hit object and two previous hit objects in respective order and uses the [orientation](https://www.geeksforgeeks.org/orientation-3-ordered-points/) to determine if the cursor is turning at a positive or negative angle, or returns `0` under any of the following conditions:
* The two previous hit objects are not within the `ms` of the present hit object.
* The present hit object is underneath the previous in a stack.

### `get_orientation`
Returns the orientation of a triangle formed by the connection of the present and two previous hit objects in the order in which they were hit.

### `get_stack_obscurity`
Currently in development: Returns the fraction of `ms` (if any) in which the view of the present hit object has been obscured, or placed on the same coordinate, by any previous hit object within the `ms` time frame. If multiple previous hit objects obscure the view of the present one, only take the highest value.

_The need for this factor can best be illustrated by the map Bookmaker. Reading the alternating patterns is much more difficult due to the circles being directly behind other circles, since you are not seeing two distinct circle borders._