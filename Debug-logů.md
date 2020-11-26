# Debugging 
Pro debugování logů jsme připravili speciální modalové okno.

### Odkrytí tlačítka pro otevření modalového okna
Tlačítko je obyčejným smrtelníkům skryto, aby neodvádělo pozornost od sběru dat. Pro odkrytí tlačítka otevřete prohlížečovou konzoli (např. stisknutím tlačítka F12), vepište funkci `toggleDebug()`. Tím se vám zobrazí tlačítko **SHOW PREVIOUS DISPLAY**.

### Previous Display
Po kliknutí na tlačítko **SHOW PREVIOUS DISPLAY** se zobrazí přechozí zalogovaný displej - v horní části zalogovaný hledaný obrázek, ve zbytku okna zalogovaná mřížka displejů. U každého obrázků v mřížce je zároveň také číslo, které odpovídá _cosine similarity_ mezi daným obrázkem a hledaným obrázkem.

### Účel okna
Okno slouží pouze k ověření, zda se data logují korektně. Veškeré info v modalovém okně je totiž načítáno čistě z logového souboru a nijak se nekouká do vnitřího stavu SOMCollectoru.