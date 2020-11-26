# Úvod
SOMCollector je pomocný software vyvíjený na MFF UK pod výzkumným týmem SIRET. Hlavním záměrem tohoto software je nasbírat data od reálných uživatelů, která pomohou k vytvoření modelu chování reálného uživatele pomocí nejnovějších trendů v oblasti strojového učení. **Veškerý sběr dat je anonymní.**

## Přihlášení
Pro přihlášení potřebujete unikátní **jméno, heslo a adresu SOMCollectoru**. Pokud Vám jméno a heslo dosud nebylo poskytnuto, pak nezoufejte a kontaktujte nás na emailové adrese XXX (TODO). Pokud jste šťastlivci, kteří už mají jméno i heslo, tak se stačí připojit a začít klikat!

## Jak to tam naklikat
Po přihlášení se vám zobrazí tato stránka:

TODO: pridat screenshot hlavni stranky

Stránka se skládá z **dotazovacího panelu** (vlevo) a **mřížky výsledků** (uprostřed & vpravo). Rádi bychom, abyste našli obrázek zobrazený v oknu **target image** v dolním rohu dotazovacího panelu. K tomu jsme připravili dva způsoby pro hledání:

1. **textový dotaz**
2. **zpětná vazba**

Osvědčenou strategií je začínat dotaz pomocí textového dotazu (TODO: přidat příklad keywordů z printscreenu) a následně pokračovat pomocí poskytování zpětné vazby. 


### Textový dotaz 
Pro zadávání textového dotazu jsme nachystali bílé políčko v levé části displeje označené **Text queries**. Při zadávání slov Vám začnou vyskakovat nápovědy, které náš systém zná. Zkuste vybírat taková slova, která jsou našemu systému známá, jinak nebudou při konstrukci dotazu brána v potaz. Po popsání obrázku klikněte na tlačítko **Next display**, čímž se přepočítá mřížka výsledků. Textový dotaz můžete kdykoli v průběhu hledání změnit. 

TODO: Pokud jste viděli na obrzáku XXX pak by mohl vypadat dotaz nějak takhle : OBRAZEK


### Zpětná vazba 
Zpětná vazba je poskytována následovně:
* nejprve si pozorně prohlédněte obrázky v mřížce
* pokud vám obrázek přijde podobný hledanému, označte jej levým kliknutím myši (po kliknutí se na obrázku ukáže zelený trojúhelník v levém horním rohu, viz obrázek níže),
* po výběru nejpodobnějších obrázků klikněte na tlačítko **Next display**, čímž se přepočítá mřížka výsledků.

![Pokud kliknete na obrázek levým tlačítkem myši, v levém horním rohu se zobrazí zelený trojúhelník](https://github.com/Anophel/SOMCollector/blob/testing/media/frame.jpg)

### Nalezení hledaného snímku
Pokud si myslíte, že jste nalezli hledaný obrázek nebo obrázek ze stejného videa/scény, pak klikněte **na tlačítko "S" (submit)**, které se vám zobrazí při najetí myši nad obrázek (tlačítko "S" je vidět například na obrázku výše). Poté se vám zobrazí informace, zda byl obrázek přesně ten hledaný, nebo je alespoň z hledané scény nebo videa.

TODO: Screenshot co se ukaze kdyz spravne submitnu

### Nový dotaz
Pokud jste našli hledaný obrázek nebo jste již frustrovaní z toho stávajícího, pak použijte tlačítko **New search** pro načtení dalšího hledaného obrázku.


### Issue
Pokud se Vám zobrazená mřížka výsledků nelíbí (výsledky nejsou relevantní), dejte nám vědět! I tento způsob feedbacku je pro nás důležitý, stačí kliknout na tlačítko **Issue** v levém dolním rohu.


### Cena útěchy
Pokud obrázek nemůžete najít, nepropadejte depresi a posuňte se na další hledaný obrázek! I nenalezení obrázku pro nás má nedocenitelnou hodnotu a pomůže nám v dalším vylepšování. Navíc nám můžete vynadat pomocí tlačítka **Issue**.

## Pro začátek raději jenom test
Jelikož chceme, abyste se cítili pevní v kramflecích, přichystali jsme pro Vás na začátku dvě testovací hledání, abyste si mohli nejprve vyzkoušet ovládání našeho nástroje. Začátek testovacího hledání je indikováno testovacím obrázkem:

TODO: screenshot target image testovacího kola


Poté kliknutím na **New search** začínají testovací kola. Po těchto testovacích kolech se znovu obrazí stejný obrázek jako na obrázku výše. Ten již znamená, že následující kolo bude naostro. Poté znovu kliknutím na **New search** začne první hledání, které se již bude počítat do sběru dat. Tak hodně štěstí a šťastnou ruku!

## Cíl hledání
Aby pro nás byla data od daného uživatele relevantní, je potřeba, aby jich nebylo příliš málo. Proto Vás chceme poprosit, zda byste vyplnili alespoň dvacet hledání. Ideálních by bylo padesát, ale chápeme, že máte i jiné povinnosti než náš sběr dat, takže se na Vás nebudeme zlobit, pokud to bude méně. Ale aspoň těch dvacet, to by bylo fajn. TODO : Dopsat vyplneni uvidi na pocitadle+ screenshot


## Všechno je to anonymní aka my to na Vás nebonznem
Data jsou stoprocentně anonymní a budou sloužit pouze k vědeckým účelům a nebudou poskytována žádné třetí straně. Výsledkem budou pouze anonymní grafy a tabulky, které se (doufejme) stanou pouze součástí věděckého článku. Tudíž se nemusíte bát, že pokud v našem nástroji zakliknete třikrát červenou židli a dvakrát černou skříň, že Vás bude Google nebo Facebook následující tři týdny otravovat s nábytkem!
TODO: TEST RUN!!