# Debugging 
Pro debugování logů jsme připravili speciální modalová okna.

## Odkrytí tlačítka pro otevření modalového okna
Tlačítko je obyčejným smrtelníkům skryto, aby neodvádělo pozornost od sběru dat. Pro odkrytí tlačítek otevřete prohlížečovou konzoli (např. stisknutím tlačítka F12) a vepište `toggleDebug()`. Tím se vám zobrazí tlačítko **Zobrazit předchozí displej** a **Zobrazit předchozí histogram**.

## Předchozí Displej
Po kliknutí na tlačítko **Zobrazit předchozí displej** se zobrazí předchozí zalogovaný displej - v horní části zalogovaný hledaný obrázek, ve zbytku okna zalogovaná mřížka displejů. U každého obrázku v mřížce je zároveň také číslo, které odpovídá _cosine similarity_ mezi daným obrázkem a hledaným obrázkem.

## Předchozí histogram
Po kliknutí na tlačítko **Zobrazit předchozí histogram** se zobrazí předchozí zalogovaný histogram. Popis histogramu viz [Příručka k logovaným datům](https://github.com/Anophel/SOMCollector/wiki/P%C5%99%C3%ADru%C4%8Dka-k-logovan%C3%BDm-dat%C5%AFm).

## Účel okna
Okna slouží pouze k ověření, zda se data logují korektně. Veškeré info v modalovým oknech je totiž načítáno čistě z logového souboru a nijak se nekouká do vnitřího stavu _SOMCollectoru_.