# Periaate

`Print()` on `Python` toiminto, joka tulostaa sulkeisiin () syötetyn merkkijonon (`String`) tai muuttujan (`Variable`) suoritusohjelman konsoliin.

### Print funktion pää käyttökohteita on MM:

- Tekstipohjaisten ohjelmien luominen; (Tekstipohjainen laskuri JNE)
- Tiedon sisäinen kirjoitus ohjelmassa / De-bugaus (muuttujan arvon muuttumisen tarkistus)

# Implemaatio

### Merkkijonon (`String`) tulostus:

tulostaaksesi merkkijonon, sinun täytyy:

1. Lisätä sulkeiden sisälle lainausmerkit. - `"` - Tämä mahdollistaa normaalin tekstin tulostuksen merkkijonona.
2. Kirjoita tulostettava tieto lainausmerkkien sisälle. Esimerkiksi: `Print("Hello world!")`

``` Python
Print("Hello world!") # < < < Tulostaa lauseen "Hello world!" konsoliin.
```
3. Suorita ohjelma ja tarkista toimiiko koodi. Jos konsoliin ei tule kirjoitettua tietoa tarkista seuraavat asiat:
- Huomioi isot alkukirjaimet: **print** ja **Print** tarkoittavat eri asiaa pythonissa.
- Tarkista lainausmerkit: - `"` - Niiden kuuluu olla sulkeiden sisällä: Oikein - `Print("Malli")` Väärin `Print"(Malli)"`

### Muuttujan (`Variable`) tulostus:

Muuttujan tulostus toimii samalla periaatteella mutta eri säännöillä. Tulostaaksesi Muuttujan:

1. Kirjoita muuttujan nimi / tunniste sulkeiden sisälle.

> [!Note]
> Jos kirjoitat tunnisteen lainausmerkkien sisälle siitä tulee merkkijono!

**Ilman lainausmerkkejä:**
``` Python
Pituus = 125

Print(Pituus) # < < < Tulostaa muuttujan Pituus arvon: 125.
```
**Lainausmerkeillä:**
``` Python
Pituus = 125

Print("Pituus") # < < < Tulostaa "Pituus" konsoliin.
```

2. Suorita ohjelma ja tarkista toimiiko koodi. Jos konsoliin ei tule kirjoitettua tietoa tarkista seuraavat asiat:
- Muuttuja tulostetaan ilman lainausmerkkejä sulkeiden sisällä.
- Tarkista onko muuttuja jonka haluat tulostaa käyttökelpoinen: (Onko sille annettu arvo JNE:)
