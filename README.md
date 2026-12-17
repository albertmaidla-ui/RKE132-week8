# RKE132 – 8. nädal: Superkangelaste lahing

Tekstipõhine mäng, kus juhuslik superkangelane ja juhuslik kurikael astuvad
omavahel lahingusse. Mõlemale valitakse juhuslik relv. Löögijõud on tegelase
nime pikkus pluss juhuslik arv nullist relva nime pikkuseni. Suurema löögijõuga
tegelane võidab, võrdse korral on viik.

## Mida harjutatakse

- oma funktsioonid `def`, argumendid, `return` ja docstringid
- koodi jagamine mitmesse faili (`from utils import clean_my_list`)
- tekstifaili lugemine `open()` abil (režiim `"r"`, `encoding="utf-8"`)
- suhteline failitee (`data\heroes.txt`)
- tühikute ja reavahetuste eemaldamine `.strip()` abil
- juhusliku elemendi valimine `random.choice()` ja juhusliku arvu `random.randint()` abil

## Failid

```text
main.py            mäng: valib tegelased ja relvad, võrdleb lööke, kuvab võitja
read_from_file.py  read_data(): loeb faili ja tagastab ühe juhusliku rea
utils.py           clean_my_list(): eemaldab tühikud ja reavahetused
fight.py           calculate_hit(): arvutab löögijõu nime ja relva pikkuse järgi
data/heroes.txt    üks kangelane real
data/villains.txt  üks kurikael real
data/weapons.txt   üks relv real
```

## Käivitamine

Käivita selles kaustas, et suhteline tee `data\...` töötaks:

```text
python main.py
```
