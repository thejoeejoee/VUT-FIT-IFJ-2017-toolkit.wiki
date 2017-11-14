## Úvod
Toto integrované prostředí umožňuje krokování a spouštění kódu napsaném v jazyce `IFJcode17`. Slouží především pro usnadnění analýzy vygenerovaného kódu kompilátorem jazyka `IFJ17` do jazyka `IFJcode17`

## Spuštění IDE
IDE lze spustit následujícím způsobem:
```bash
$ python3 ifj2017/ide/main.py 
```
Následně se zobrazí okno IDE se zobrazenou nápovědou.

[![screenshot](https://ctrlv.cz/shots/2017/11/12/09NO.png)](https://ctrlv.cz/shots/2017/11/12/09NO.png)

## Spuštění programu
Jak již je zobrazeno v nápovědě, program lze spustit klávesou `F5` nebo kliknutím na první tlačítko v levé liště. Je-li v programu obsažena instrukce `READ`, tak program je pozastaven do té doby, než zadáte text do konzole, který je následně potvrzen klávesou `Enter`.

[![screenshot](https://ctrlv.cz/shots/2017/11/12/hSWe.png)](https://ctrlv.cz/shots/2017/11/12/hSWe.png)

## Debug
Program lze také krokovat. Kliknutím na číslo řádku v levé části textového editoru, přidáme/odstraníme breakpoint. Pro spuštění debugu musíme kliknout na druhé tlačítko v levé liště IDE. Poté se zobrazí přehled všech proměnných, rámců a datového zásobníku. Program následně můžeme krokovat tlačítky, které jsou umístěny v liště nad konzolí, či klávesovými zkratkami `F5`(skok na další breakpoint), `F6`(skok na další řádek).

[![screenshot](https://ctrlv.cz/shots/2017/11/12/RW5S.png)](https://ctrlv.cz/shots/2017/11/12/RW5S.png)

### Call stack
`Call stack` zobrazuje řádky, z kterých se volali zanořené funkce. Po kliknutí na daný řádek v okně `Call stack` se dočasně zvýrazní daný řádek.

[![screenshot](https://ctrlv.cz/shots/2017/11/12/r4wJ.png)](https://ctrlv.cz/shots/2017/11/12/r4wJ.png)

## Nástroje
Nejdůležitějšími nástroji IDE jsou automatické napovídání a vyhledávání v kódu.

### Automatické doplňování
Nápovědu zobrazíme klávesovou zkratkou `Ctrl + Space`. Nápověda obsahuje všechny instrukce, typy i všechny identifikátory doposud vytvořených proměnných.

[![screenshot](https://ctrlv.cz/shots/2017/11/12/y2sT.png)](https://ctrlv.cz/shots/2017/11/12/y2sT.png)

### Vyhledávání v kódu
Panel vyhledávání zobrazíme klávesovou zkratkou `Ctrl + F` a můžeme ho ukončit klávesou `Esc`.

[![screenshot](https://ctrlv.cz/shots/2017/11/12/DdHg.png)](https://ctrlv.cz/shots/2017/11/12/DdHg.png)