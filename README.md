# RKE132 – week 8: Superkangelaste lahing

A text game where a random superhero and a random villain fight.
Each gets a random weapon; the hit power is the name length plus a random
number from 0 to the weapon name length. The bigger hit wins.

## What it practises

- own functions with `def`, arguments, `return` and docstrings
- splitting code into modules (`from utils import clean_my_list`)
- reading a text file with `open()` (mode `"r"`, `encoding="utf-8"`)
- a relative file path (`data\heroes.txt`)
- cleaning lines with `.strip()`
- picking a random item with `random.choice()` and a number with `random.randint()`

## Files

```text
main.py            the game: picks fighters, compares hits, prints the winner
read_from_file.py  read_data(): reads a file and returns one random line
utils.py           clean_my_list(): strips spaces and line breaks
fight.py           calculate_hit(): hit power from name and weapon length
data/heroes.txt    one hero per line
data/villains.txt  one villain per line
data/weapons.txt   one weapon per line
```

## How to run

Run it from this folder, so the relative path `data/...` works:

```text
python main.py
```
