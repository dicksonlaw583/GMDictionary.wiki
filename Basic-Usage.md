# Basic Usage

## Checking Single Words

Use `CheckWordDictionary` when you have a list of valid words and want to check incoming strings against it.

To begin, create the dictionary and load into it:
```
global.dictionary = new CheckWordDictionary(working_directory + "dictionaries/full/full.txt");
```

Then use the `check` method to see if an incoming word is in it:
```
var word = get_string("Enter a word:", "");
if (global.dictionary.check(word)) {
    show_message("\"" + word + "\" is a valid English word.");
} else {
    show_message("\"" + word + "\" is not a valid English word.");
}
```

## Picking Random Words

Use `PickWordDictionary` when you have a list of valid words and want to randomly choose words from it.

To begin, create the dictionary and load into it:
```
global.dictionary = new CheckWordDictionary(working_directory + "dictionaries/simple/full.txt");
```

Then use `pick` to choose a random word from it:
```
var randomWord = global.dictionary.pick();
```

### Picking Multiple Unique Random Words

To pick multiple unique random words, use `pickN`.
```
var randomWords = global.dictionary.pickN(10);
```

`pickN` supports 2 different strategies for picking unique random words. The default method is optimized for when the number to pick is small relative to the size of the dictionary. If that is not the case, you should enable the "big mode" method by putting in `true` as the second parameter.
```
var hugeListOfWords = global.dictionary.pickN(2000, true);
```

## Manually loading additional files or words

Both `CheckWordDictionary` and `PickWordDictionary` support adding words to it later.

Use `load` to load more words from a file:
```
global.dictionary.load(working_dictionary + "custom_words.txt");
```

Or `add` to load individual words:
```
global.dictionary.add("jabberwocky");
```