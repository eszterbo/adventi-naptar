# Erdei matematikai adventi naptár

## Fájlok
- `index.html`: a naptár megjelenése és működése.
- `feladatok.json`: a 24 napi feladat. Jövőre ezt a fájlt kell lecserélni vagy szerkeszteni; az oldal kódjához nem kell nyúlni.

## Feltöltés GitHub Pages-re
Töltsd fel mindkét fájlt ugyanabba a mappába (a repository gyökerébe), és commitold őket. Fontos, hogy a `feladatok.json` pontosan ezen a néven, az `index.html` mellett legyen.

## Feladat szerkesztése
A `feladatok.json` egy 24 elemű lista. Az első elem december 1., a második december 2. és így tovább.

Feleletválasztós feladat mintája:
```json
{
  "title": "Példa",
  "type": "choice",
  "question": "Mennyi 2 + 2?",
  "options": {"A": "3", "B": "4", "C": "5", "D": "6", "E": "7"},
  "correct": "B",
  "explanation": "2 + 2 = 4.",
  "reward": "🦊"
}
```

Számválaszos feladat mintája:
```json
{
  "title": "Példa",
  "type": "number",
  "question": "Mennyi 6 · 7?",
  "correct": 42,
  "accepted": ["42"],
  "explanation": "6 · 7 = 42.",
  "reward": "🎁"
}
```

A `correct` mező feleletválasztós feladatnál az A–E betű egyike, számválasznál a helyes szám. Az `accepted` mező opcionális: ide további elfogadható beírásokat adhatsz meg. A `reward` mezőben egy emoji jelképezi a jutalomképet; az `explanation` a helyes válasz után jelenik meg.

## Előnézet
A tanári előnézetben minden ajtó kinyitható: `?preview=1`
