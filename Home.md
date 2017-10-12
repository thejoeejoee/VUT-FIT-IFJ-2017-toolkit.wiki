# Automatické testy kompilátoru jazyka IFJ2017
Repozitář pro sbírku programů v jazyce IFJ17 a jejich předpokládaných výstupů včetně automatického spouštěče a aktuální distribuce intepretu.

## Instalace
Spouštěč je schopen provozu na architektuře **Linux nebo Windows**, požadována je **64-bit architektura** (interpret není zadávajícími dodávána jiná architektura). Jediná závislost je interpret jazyka **`Python` ve verzi `3.4` nebo vyšší**.

Spouštěč lze nainstalovat pomocí standardního nástroje `git`
```bash
$ git clone https://github.com/thejoeejoee/VUT-FIT-IFJ-2017-tests.git
$ python3 --version
```

## Spuštění
Veškeré informace ke spouštění automatických testů jsou popsány na stránce [Automatické testy](https://github.com/thejoeejoee/VUT-FIT-IFJ-2017-tests/wiki/Automatick%C3%A9-testy).

## Spolupráce
Tímto chceme všechny uživatele tototo repozitáře poprosit o **spolupráci s definicí testů**. Myslíme si, že čím více testovacích jednotek vytvoříme, tím **více** budeme mít **pokrytých stavů kompilátoru** a tím méně nás překvapí hodnocení. 
**Všem zájemcům doporučujeme poslat pull request** ([Jak poslat Pull Request](https://blog.tomasfejfar.cz/jak-udelat-pullrequest/)), je pro nás nejsnažší na integraci do repozitáře, ale nebudeme se zlobit, když nám definice hodíte na Facebook, vytvoříte issue nebo pošlete e-mail. **Děkujeme!**

_Také oceníme, když nám nalezené chyby zareportujete do Github issues, kam nám jistě můžete zapsat i vylepšení, co vás napadla nebo by se vám hodila - určitě se nějak domluvíme._

![Pomožte!](https://ctrlv.cz/shots/2017/10/10/KP3O.png)

## Autoři
- Josef Kolář, xkolar71, @thejoeejoee - idea, spouštěč, dokumentace
- Son Hai Nguyen, xnguye16, @SonyPony - JSON definice, konzultace