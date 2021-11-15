# `CheckWordDictionary`

A dictionary optimized for checking the existing of a word in a list.

## Constructors:

- `new CheckWordDictionary()`: Create a blank new dictionary.
- `new CheckWordDictionary(source)`: Create a new dictionary with the given source loaded into it.

## Methods

- `add(word)`: Add a string or an array of strings into the dictionary. Return the number of words added.
- `check(word)`: Return whether the given string is in the dictionary.
- `load(source)`: Load words into the dictionary from the given source. Return the number of words loaded.
    - If source is a string: Load from the given file.
    - If source is an array: Load from each file in the array.
    - If source is a struct: Load from each file in the struct's keys where the corresponding value is true.

## Fields

- `size`: Number of entries loaded into the dictionary.
