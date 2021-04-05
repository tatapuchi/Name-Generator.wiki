Generator subclass for generating gamer tags.

## Process
This class has a list of premade gamertags.

It will take a gamertag from this list at random, and perform operations on it where it will replace a character in the string with another character.

These operations have a 50% chance of taking place and do stuff like replacing `"a"` with `"@"`.

In theory, you could end up with a gamertag that is completely unchanged, if none of the operations take place.