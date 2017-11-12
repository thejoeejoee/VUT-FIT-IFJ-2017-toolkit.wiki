## Úvod
Toto integrované prostředí umožňuje krokování a spouštění kódu napsaném v jazyce `IFJ2017`. Slouží především pro usnadnění analýzy vygenerovaného kódu kompilátorem jazyka `FreeBasicu` do jazyka `IFJ2017`.

## Spuštění IDE
IDE lze spustit následujícím způsobem:
```bash
$ python3 ifj2017/ide/main.py 
```
Následně se zobrazí okno IDE se zobrazenou nápovědou.
[![screenshot](https://ctrlv.cz/shots/2017/11/12/hSWe.png)](https://ctrlv.cz/shots/2017/11/12/hSWe.png)

## Spuštění programu
Jak již je zobrazeno v nápovědě, program lze spustit klávesou `F5` nebo kliknutím na první tlačítko v levé liště. Je-li v programu obsažena instrukce `READ`, tak program je pozastaven do té doby, než zadáte text do konzole, který je následně potvrzen klávesou `Enter`. Viz. obrázek níže
![](https://ctrlv.cz/shots/2017/11/12/JNEW.png)

## Debug
Program lze také krokovat. Kliknutím na číslo řádku v levé části textového editoru, přidáme/odstraníme breakpoint. Pro spuštění debugu musíme kliknout na druhé tlačítko v levé liště IDE. Poté se zobrazí přehled všech proměnných, rámců a datového zásobníku. Program následně můžeme krokovat tlačítky, které jsou umístěny v liště nad konzolí, či klávesovými zkratkami `F5`(skok na další breakpoint), `F6`(skok na další řádek).
![](https://ctrlv.cz/shots/2017/11/12/Qreg.png)

### Call stack
`Call stack` zobrazuje řádky, z kterých se volali zanořené funkce. Po kliknutí na daný řádek v okně `Call stack` se dočasně zvýrazní daný řádek.
![](https://ctrlv.cz/shots/2017/11/12/XzBt.png)

## Nástroje
Nejdůležitějšími nástroji IDE jsou intellisense a vyhledávání v kódu.

### Intellisense
Nápovědu zobrazíme klávesovou zkratkou `Ctrl + Space`. Nápověda obsahuje všechny instrukce, typy i všechny identifikátory doposud vytvořených proměnných.
![](https://ctrlv.cz/shots/2017/11/12/Zd6T.png)

### Vyhledávání v kódu
Panel vyhledávání zobrazíme klávesovou zkratkou `Ctrl + F` a můžeme ho ukončit klávesou `Esc`.
![](https://ctrlv.cz/shots/2017/11/12/bEcI.png)