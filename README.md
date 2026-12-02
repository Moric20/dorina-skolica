# Dorina školica

Jednostavna tražilica hrvatskih riječi. Služi za pronalaženje riječi prema:

- **duljini** (neobavezno: točno slovo na određenom mjestu, npr. treće slovo je "a"),
- **početnom slovu**,
- **slovima koja riječ mora sadržavati** (npr. mora imati "r").

Svi filteri su neobavezni i mogu se kombinirati. Kvačica omogućuje da se lj, nj i dž broje kao jedno slovo. Logopedsko pomagalo za pronalazak riječi za korištenje u terapirapijama s dijecom.

## Baza riječi

`words.csv` sadrži oko 292 000 oblika riječi (osnovni oblici, padeži, glagolski oblici), bez vlastitih imena. Nastala je tako da je popis učestalih riječi iz hrvatskih titlova (OpenSubtitles, hermitdave/FrequencyWords) provjeren hrvatskim Hunspell pravopisnim rječnikom (hr-hunspell, licence GPL 2.0 / LGPL 2.1 / MPL 1.1) i dopunjen njegovim osnovnim riječima.

## Pokretanje

Otvori `index.html` preko web poslužitelja (npr. GitHub Pages). Stranica učitava `words.csv` iz iste mape.
