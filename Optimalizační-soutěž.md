### Vlastní interpret
Pro snazší vyhodnocování náročnosti vygenerovaného kódu `IFJcode17` jsme naimplementovali odlehčenou variantu interpretu jazyka `IFJcode17`. Po spuštění programu v tomto interpretu jsme tedy schopni ohodnotit konkrétní náročnost dle [cen použitých instrukcí a operandů](https://wis.fit.vutbr.cz/FIT/st/cwk.php?title=IFJ:2017_ic17int&csid=640473&id=12153). Ve chvíli, úspěšně proběhnout všechny tři části testu (kompilátor+interpret+kontrola), je zkompilovaný kód podstoupen vlastnímu interpretu, který spočítá celkovou cenu provádění, tedy např.: 
```
003_statements:
	01 (input statement): ✓✓✓ 44 (40+4)
```
Interpretace tedy stála 40 za instrukce a 4 za operandy, 44 celkem.

Tato výsledná hodnota je poté pod konkrétním loginem týmu odeslána na server [https://ifj.josefkolar.cz/](https://ifj.josefkolar.cz/), kde budou s postupem času vidět podrobné statistiky.

![screenshot](https://ctrlv.cz/shots/2017/10/18/ZiyH.png)