# Vyúčtování tlumočníka

Webová appka: vyplníš vyúčtování, vytiskneš ho a zkopíruješ hotový řádek do evidence v Excelu. Je to jeden soubor `index.html`, běží zdarma na GitHub Pages.

## Co patří kam

| Soubor | Kam |
|---|---|
| `index.html`, `README.md` | veřejný repozitář `vyuctovani` |
| `nastaveni-soukrome.json` | **nikam na GitHub**, nahraje se přímo v appce (je v něm účet a DIČ) |
| data appky | soukromý repozitář `vyuctovani-data`, ukládá se tam sama a zašifrovaně |

## Nastavení

1. Založ **veřejný** repozitář `vyuctovani` a nahraj do něj `index.html` a `README.md`.
2. **Settings → Pages** → Deploy from a branch → **main**, **/ (root)** → Save. Appka pak běží na `https://khiempham311.github.io/vyuctovani/`.
3. Založ **soukromý** repozitář `vyuctovani-data` (prázdný).
4. **Settings → Developer settings → Fine-grained tokens** → nový token pro repozitáře `vyuctovani` a `vyuctovani-data`, oprávnění **Contents: Read and write**.
5. Otevři appku, zadej svoje jméno a token a ulož si vygenerované heslo. Bez něj data nejde otevřít.
6. V appce **Nastavení → Nahrát zálohu** → vyber `nastaveni-soukrome.json`.

Na vyzkoušení stačí kroky 1, 2 a 6: při prvním spuštění dej **Zatím jen v tomto prohlížeči**.

## Sazby

Mění se v Nastavení. Náhrada za auto se bere podle data cesty, takže novou sazbu přidej jako další řádek, např. `1.1.2027; …; …`, a starou nech.
