# Object spawners
You probably want to make some epic wall maps or interesting note effects using this, so let's start.

First let's look at the structure of it:

```js
new Wall(4, 8, {
    _scale: [1.5, 50, 1.5],
    _color: [0.9, 0.1, 0.1, -69],
    _fake: true,
    _interactable: false,
    _animation: {
        _definitePosition: [[0, -10, 10, 0]],
        _dissolve: [
            [0, 0],
            [1, 0.125, "easeOutCubic"],
            [1, 0.875],
            [0, 1, "easeInCubic"]
        ]
    }
});
```

Let's explain the parts:

* `new Wall(4, 8, {` part makes the script create a new wall at beat 4 that exists for 8 beats.
* `_scale` sets the size of the wall itself `[x, y, z]`.
* `_color` sets the color of the wall `[r, g, b, a]`.
* `_fake` sets the wall to be fake so that it doesn't affect the score.
* `_interactable` when set to `false` makes the wall harmless and more optimized.
* `_animation` everything under this is the animation of the wall itself.
* `_definitePosition` sets the absolute position of the wall. Here it's set to 10 units in front of the player in the middle and moved 10 units down `[x, y, z, time]`.
* `_dissolve` sets the dissolving animation of the wall. Here we have it so that it dissolves in when it spawns and out right before despawning.

# More examples

## Menacing notes

```js
for (let i = 0; i < 500; i += 1) {
	let x = random(-20, 20);
	let y = random(0, 20);
    let col = HSVtoRGB(random(0, 360) / 360, 1, 1);
	new Note(i / 20, 0, 0, 0, 8, {
        _track: "spookyNotes",
		_color: [HSVtoRGB(random(0, 360) / 360, 1, 1), 1], 
		_noteJumpStartBeatOffset: 20,
        _fake: true,
        _interactable: false,
		_animation: {
            _dissolve: [0],
			_localRotation: [
                [random(0, 180), random(0, 180), random(0, 180), 0],
                [0, 0, 0, 1]
            ],
			_definitePosition: [
                [x, y, 60, 0],
                [x, y, -10, 1]
            ]
		}
    });
}
```

Explanation:

* `for` means that we're making a `for` loop, it essentially checks everything in the parenthesis and runs everything between the curly brackets if the statement is true.

> An explanation for a `for` loop is this:
> 
> * The first part `let i = 0;` sets the value of `i` to 0.
> * The second part `i < 500;` checks if `i`'s value is smaller than 500.
> * The third part `i += 1` adds 1 to the value of `i` every time the loop runs. (An alternative way to do this is `i++`, this only works when adding 1)
> * The curly brackets include the code block that will be looped.

* `let x = random(-20, 20);` sets the value of `x` to a random value between -20 and 20.

> An explanation for a `let` statement is this:
> 
> * The first part `let` declares a **new** variable, meaning that once a variable is declared, you can't redeclare it again inside of the same code block.
> * The second part `x` means that the variable declared will be called `x`.
> * The equals symbol is something that sets a value to something. In this case we are making the value of `x` the value mentioned after the `=`.
> * The `random(-20, 20)` is a randomizer function. It will pick a random number between given values, here we have between -20 and 20.

* `let y = random(0, 20);` sets the value of `y` to a random integer between 0 and 20.
* `let col = HSVtoRGB(random(0, 360) / 360, 1, 1);` is a bit more advanced, let's go through it part by part

> * `let col` declares a new variable called `col`.
> * `col = HSVtoRGB();` sets the value of `col` to three different numbers at once (red, green, blue). It picks this value from the three values given to it (hue, saturation, value).
> * `random(0, 360) / 360` picks a random number for the hue. First, it picks a number between 0 and 360, then it divides it by 360 to keep the value below the maximum allowed value (1).
> * `1, 1` just means that the saturation is set to max and value is also set to max.

* `new Note()` makes a new note with custom values
> The note values are the following in order
> * time
> * lineIndex (if decorative, set to 0)
> * lineLayer (if decorative, set to 0)
> * color of the note (0 = red, 1 = blue, 3 = bomb)
> * cutDirection (chart below)

* Everything after the `{` is the data of the note. This includes animations

![](https://github.com/StormPacer/How-to-Noodle/blob/main/Images/menacing%20notes.png)

#
Well have fun making some crazy art maps!