# `PickWordDictionary`

A dictionary optimized for picking random words from a list.

## Constructors

- `new PickWordDictionary()`: Create a blank new dictionary.
- `new PickWordDictionary(source)`: Create a new dictionary with the given source loaded into it.

## Methods

- `add(word)`: Add a string or an array of strings into the dictionary. Return the number of words added.
- `load(source)`: Load words into the dictionary from the given source. Return the number of words loaded.
    - If source is a string: Load from the given file.
    - If source is an array: Load from each file in the array.
    - If source is a struct: Load from each file in the struct's keys where the corresponding value is true.
- `pick()`: Return a random word from the dictionary.
- `pickN(n, [largeMode])`: Return an array of `n` random unique words from the dictionary.
    - If largeMode is false **(default)**: Pick `n` times randomly from the dictionary and re-pick on duplication.
    - If largeMode is true: Shuffle a copy of the dictionary's inner data, and pick the first `n` words.

## Fields

- `size`: Number of entries loaded into the dictionary.
