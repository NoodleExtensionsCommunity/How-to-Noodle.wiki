So, you want to learn more about how to use the script to help you with also setting up the environment.

I will be very brief on this part as I am not the most comfortable with it and it's well explained on the original wiki, the only thing I will add is how to incorporate it with the script.

# How to
If you have my script you can just write the following
```js
_environment.push()
```
And we can start working now.

This will act the same as editing JSON so there shouldn't be any problems understanding it, let's look at an example:
```js
_environment.push(
    {
        "_id" : "DragonsEnvironment.[0]Environment.[15]BigSmokePS",
        "_lookupMethod" : "Exact",
        "_active" : false
    }
)
```
To quickly explain this, basically what we are doing here is writing environment data into the difficulty file. This will look for that exact id, more can be found [here](https://github.com/StormPacer/How-to-Noodle/tree/main/Chroma%20Logs).

There are three lookup methods: [Exact](https://github.com/stormpacer/how-to-noodle/blob/main/how-tos/exact/README.md), [Contains](https://github.com/stormpacer/how-to-noodle/blob/main/how-tos/contains/README.md) and [Regex](https://github.com/stormpacer/how-to-noodle/blob/main/how-tos/regex/README.md/). I recommend you check each one out and find the one that is right for you.

Be sure to check out everything you [can use](https://github.com/Aeroluna/Heck/wiki/Environment) with the environment too!

# End
You can go over to the [ending page](https://github.com/StormPacer/How-to-Noodle/wiki/End) to check out all of the scripts for my noodle maps.