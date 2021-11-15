# Dictionary Files

## Included Files

GMDictionary comes with 2 sets of English language dictionary files. You may import them in advance while setting up the library, depending on your needs.

- `full`: Unfiltered set of English words from [`dwyl/english-words`](https://github.com/dwyl/english-words/):
  - `dictionaries/full/full.txt`: The complete list of words.
  - `dictionaries/full_by_length/*.txt`: The list of words of a specific length.
  - `dictionaries/full_by_letter/*.txt`: The list of words starting with a specific letter.
- `simple`: Filtered set of English words of lengths 3-12 from the legacy game [*Scramble SG* by Gunther Serrano](http://web.archive.org/web/20060829012348if_/http://www.gamemaker.nl/games_edit.html), plus 108 two-letter English words.
  - `dictionaries/simple/full.txt`: The complete list of words.
  - `dictionaries/simple_by_length/*.txt`: The list of words of a specific length.
  - `dictionaries/simple_by_letter/*.txt`: The list of words starting with a specific letter.

## Creating Your Own

You can set up your own dictionary file by creating a text file with one word per line. Example:
```
brillig
jabberwocky
slithy
tove
toves
wabe
wabes
```

Put this file in Included Files, and load them at runtime:
```
global.dictionary = new PickWordDictionary(working_directory + "jabberwocky.txt");
```