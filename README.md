# Příručka, jak přežít v Labyrintu

## 1. Začátek tvého života v Labyrintu.
Život v Labyrintu začíná tím, že tě ze země vyveze, velká železná klec a tvá první myšlenka je *kde to jsem?*.
Na nic si nepamatujete, proč tam jste, jak jste se tam vzal, ani jak se jmenujete. Nevíte **nic**.
Když se klec otevře, někdo tě vytáhne, představí se ti a uklidní tě.

## 2. Tvá role v Labyrintu
V Labyrintu jste jen kluci, každý musí něco dělat, na příživníky není čas. Máš na výběr, ošetřovatel, zahradník, stavitel a různé další, ale pak tu je běžec.
Role běžce je ta nejnebezpečnější.

### 3. Co musíš vědět hned od začátku
 * Nikdy nechoď do labyrintu bez povolení
 * Sleduj zvuky sirény, která značí uzavírání zdí
 * Dávej si pozor na bodnutí Rmuty
 * [Jak funguje Labyrint a jak z něj uniknout (Fan Wiki)](https://mazerunner.fandom.com/wiki/The_Maze)

### Kontrolní seznam před výpravou do Labrintu
- [x] Zkontrolovat zásobu vody, mapovací pomůcky a zbraně
- [ ] Zapamatovat si změny sekcí oproti včerejšku
- [ ] Vrátit se zpět do placu před uzavřením labyrintu


* [Rmutové – hlavní nebezpečí v Labyrintu (Fan Wiki)](https://mazerunner.fandom.com/wiki/Griever)
* def zkontroluj_cas_pred_setmenim(hodiny):
if hodiny >= 18:
        return "POZOR: Zdi Labyrintu se zavírají, vrať se na Plac!"
    return "Bezpečno: Můžeš prozkoumávat chodby."

print(zkontroluj_cas_pred_setmenim(19))
| Prvek / Zóna | Hlavní výhoda | Hlavní riziko |
| :--- | :--- | :--- |
| **Plac (The Glade)** | Relativní bezpečí, zásoby a přístřeší | Uzavřený prostor uprostřed Labyrintu |
| **Chodby Labyrintu** | Možnost najít cestu ven a mapovat | Pohyblivé zdi, pasti a Rmutové |
| **Běžci (Runners)** | Rychlost, orientace a znalost tras | Vysoké fyzické vyčerpání a střet v noci |

* ```python
def zkontroluj_cas_pred_setmenim(hodiny):
    if hodiny >= 18:
        return "POZOR: Zdi Labyrintu se zavírají, vrať se na Plac!"
    return "Bezpečno: Můžeš prozkoumávat chodby."
  print(zkontroluj_cas_pred_setmenim(19))
```
