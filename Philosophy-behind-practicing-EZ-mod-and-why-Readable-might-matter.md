Star rating is a simple metric for a map’s difficulty, but it only tells one half of the story. Oftentimes you have to think twice before judging a map by star rating. Tech maps, for example, have wild patterns that are much more difficult to read than regular jumps, even if the player has the mechanical skill to aim and tap those tech patterns. Other maps might be old or old-style, with AR lower than what we're used to. FDFD's AR used to be considered hard because it was too high. Now it is hard because the AR is too low.

Meanwhile, take a player that can comfortably play 4* maps. Slap DT mod on and they won’t be able to keep up. Despite having the capacity to process the number of objects on the screen, which indeed remains the exact same before and after DT, that player lacks the speed and aim (and perhaps the reaction time, too.) This is what star rating tends to measure well: how hard is it to aim and tap these patterns?

What isn’t accounted for by any metric is how hard it is to read these patterns. A phrase that has been tossed around regarding this is object "density"—the more circles on the screen, the harder it is to process them into digestible patterns.

[Side-by-side comparison: NM on left, EZ on right](https://user-images.githubusercontent.com/98660733/200202454-81e65ede-03d6-4f6c-978f-c0922be24803.mp4)

As we can see, EZ mod exaggerates object density to a whole new level. The circles got bigger, and due to less mechanical skill being required, the star rating has fallen. But for the average individual, the map is harder. How can this be?

![image](https://user-images.githubusercontent.com/98660733/235330083-d445e7df-25da-4add-aaea-029ffda692e8.png)

Let’s think for a second about how the average player develops, using me as an example. I started from the very bottom: 2* maps. I first had to get used to reading circles and clicking to the beat, not too early and not too fast. I was improving on all fronts of the game: reading, aim, endurance, you name it. With so many modern maps being AR 9 or above, what is there to do besides push towards a better reaction time so that I can process those patterns quickly, not to mention play higher and higher star ratings?

Eventually I had gotten fast enough at aiming and tapping to have been able to pass my first AR 10.3 map, and down the HDDT rabbit hole I went. At the time of writing, many of my highest pp plays are with HDDT. By putting these mods on 4* maps, I was essentially playing with quite low object densities at higher star ratings. That’s ok—I have the speed and the aim. But when I regress to some 6* 1-2 farm map, I can barely read the jumps. I have the physical capacity to hit these, but I can’t read these patterns.

“Aiming is 99% reading, and 1% actual ability to aim.” What is reading, then? In my view, it is the ability to handle object density by processing circles into digestible patterns and communicating to the hands when and where to aim and click. Meanwhile, mechanical skill is the ability to do the timed aiming and clicking part, which the game quantifies as star rating for us. Understanding that these are two separate metrics of difficulty leads to the problem which I decided to take a shot at solving: quantifying the difficulty of reading.

## How Readable can help with practicing EZ

This software is very barebones right now because I am new to coding. In fact, I would be very surprised if the current version could actually be used efficiently by someone to improve. The idea is that a player could improve their reading by being able to track the readability rating of maps, letting them work their way up incrementally. Sure, you could just go into your jump map collection, sort by difficulty, and toggle on EZ, but as we know, this isn't a 100% accurate rating of how hard the map will be to read. You'd also be playing maps that aren't as challenging mechanically, and it may be fun to challenge yourself with a variety of star ratings and map types (jump, alt, stream, etc) at your level of reading. 

Possible future plans for Readable include:
* A more accurate algorithm for calculating readability rating
* A feature to sort _every single map_ into in-game collections by readability rating
* A feature to detect maps you're looking at in song select instead of needing to select the file
* A prettier GUI 