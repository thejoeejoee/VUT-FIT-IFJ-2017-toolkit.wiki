## Instalace
Spouštěč je schopen provozu ve **Windows** či **Linux kompatibilním** systému, požadována je **64-bit architektura** (interpret `ic17int` není zadávajícími dodáván pod jinou architekturou). Jediná závislost je interpret jazyka **`Python` ve verzi `3.5.2` nebo vyšší**.

Spouštěč lze nainstalovat pomocí nástroje `pip` (ve verzi pro Python 3) - **doporučená varianta**:
```
$ pip install IFJcode17-toolkit
```
popřípadě
```
$ pip3 install IFJcode17-toolkit
```

Lze také instalovat manuálně:
```
$ git clone https://github.com/thejoeejoee/VUT-FIT-IFJ-2017-toolkit.git ifjcode17-toolkit
$ cd ifjcode17-toolkit
$ python3 setup.py install
```
### Aktualizace
Aktualizovat balíček na nejnovější verzi s opravenými chybami a novými testy je možno také pomocí nástroje pip:
```
$ pip install --upgrade IFJcode17-toolkit
```

## Automatické testy
Veškeré informace ke spouštění automatických testů jsou popsány na stránce [Automatické testy](https://github.com/thejoeejoee/VUT-FIT-IFJ-2017-tests/wiki/Automatick%C3%A9-testy).

[![screenshot](https://ctrlv.cz/shots/2017/10/15/A6RL.png)](https://ctrlv.cz/shots/2017/10/15/A6RL.png)

### Definice testů
Vše k definici testů a možných očekávaných stavů lze nalézt na stránce [Definice testů](https://github.com/thejoeejoee/VUT-FIT-IFJ-2017-tests/wiki/Definice-test%C5%AF).

### Optimalizační soutěž
Automatické testy zvládnou po úspěšném otestování funkce i vygenerovaný kód provést a jeho cenu poté zaevidovat do [optimalizační soutěže](https://ifj.josefkolar.cz/). Vše o počítání ceny naleznete na stránce o [Optimalizační soutěži](https://github.com/thejoeejoee/VUT-FIT-IFJ-2017-tests/wiki/Optimaliza%C4%8Dn%C3%AD-sout%C4%9B%C5%BE).

## IDE pro jazyk IFJ2017
Veškeré ovládací prvky jsou popsány na stránce [IDE](https://github.com/thejoeejoee/VUT-FIT-IFJ-2017-toolkit/wiki/IDE). Otevřít soubory lze pouze s kódováním UTF-8, jiné kódovací sady vedou k ukončení IDE.
[![screenshot](https://ctrlv.cz/shots/2017/11/12/c1q5.png)](https://ctrlv.cz/shots/2017/11/12/c1q5.png)

## Syntax highlight pro Sublime text 2/3
Vše ke zvýrazňování syntaxe v editoru Sublime Text 2/3, včetně automatické instalace, naleznete v repozitáři [https://github.com/SonyPony/IFJCode2017-syntax-highlight](https://github.com/SonyPony/IFJCode2017-syntax-highlight).

![Example in Monokai](https://ctrlv.cz/shots/2017/10/05/3BW5.png)