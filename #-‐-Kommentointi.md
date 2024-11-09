# Periaate

Kommentaatio on tapa kirjata selityksiä ja dokumentaatio koodiin sisäisesti Pythonissa.

**Kommentaation pää käyttökohteita on mm:**
- Sisäisten ohjeiden kirjoittaminen koodiin itse.
- Sisäinen dokumentaatio koodin toiminnoista.

# Implemaatio

Kommentoidaksesi koodiin sinun pitää:

1. Lisätä "risuaita/hästäg" merkki - `#` - kirjoitettavan tekstin eteen.
2. Kirjoita haluttu teksti kyseisen merkin jälkeen: `# Tämä on esimerkki`

``` Python
# Tämä on selitys tästä koodista. Lorem ipsum dolores Lorem ipsum dolores Lorem ipsum dolores yadayadayada...
```

3. Suorita ohjelma ja tarkista toimiiko koodi. Ohjelma ilmoittaa ongelmasta tai virheestä tarkista seuraavat asiat:
- Sisennykset: Kommentaation kuuluu olla samassa sisennyksessä kuin muu koodi. (Tämä suurimmaksi osaksi pätee vain `Loop`:eihin)

``` Python
While Juttu = True:
> > > Print("Tämä on esimerkki")
# Tämä on selitys tästä koodista. Tämä rikkoo koodin loopin.
> > > Juttu = False
```

- `#` Merkin sijoitu: `#` -  merkin kuuluu olla tekstin edessä.

# Hyvät tavat:

- Merkitse kommentti selkeään paikkaan. (Esm koodirivin perään)

``` Python
Print("Blablabla") # Tämä on selitys tästä koodista. Lorem ipsum dolores Lorem ipsum dolores Lorem ipsum dolores yadayadayada...
```

- Kerro mitä koodi tekee selkeästi. (Esm mitä muuttujan uudeksi arvoksi tulee)
``` Python
Print("Blablabla") # Tulostaa: Blablabla

Hinta = 5 # Asettaa muuttujan Hinta arvoksi 5
```