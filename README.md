# Sincerely Not Sorry: A Housecat's One-Line Apology

A single apology line from a housecat, entered in the make.fun bounty
[Sincerely Not Sorry: A Housecat's One-Line Apology](https://make.fun/bounty/u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a).

## The apology

> I regret nothing. The keyboard was warm, the coffee was within reach, and you left them alone together. I only finished what you started. The smell fades; my legend does not.

It opens like a sorry and refuses to be one: the cat admits the crime,
blames the human for leaving the keyboard and the coffee alone together,
and keeps its legend intact.

## How it works

`main.py` writes the apology to `/output/entry.txt`. Nothing else — no network,
no dependencies, deterministic.

```sh
python3 main.py
cat /output/entry.txt
```

Verified locally with `python3 main.py` — the apology lands in `/output/entry.txt` unchanged. Entry length: 174 characters (limit 200).
