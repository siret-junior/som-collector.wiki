# Vytvoření CSV souboru pro daného uživatele
Pro spojení logů daného uživatele do jednoho CSV souboru lze použít předpřipravený skript. Jde použít například takto:
```bash
> cd SOMCollector/feedback_log
> gen_results.sh <UZIVATELSKE_JMENO> 
```
Tím se vygeneruje soubor `result_<UZIVATELSKE_JMENO>.csv` s veškerými logy od daného uživatele. 

Pokud chcete získat pohodlně logy od všech uživatelů, tak použijte tento skript:
```bash
> cd SOMCollector/feedback_log
> gen_all_results.sh
```

## Legenda
Popis jednotlivých sloupců:
* type - typ uživatelské interakce; typy: reset, text, feedback, quess, issue
* display_type - typ displeje, ze kterého byla vykonána uživatelská akce
* user - jméno uživatele
* current_search_iteration - displej od posledního zadání textového dotazu
* target_overall_iteration - displej od začátku hledání daného obrázku
* timestamp - čas dané akce [ms]
* time_spent - rozdíl mezi poslední a aktuální akcí [s]
* target_id - id hledaného obrázku
* target_shot - id scény s hledaným obrázkem
* target_video - id videa s hledaným obrázkem
* target_score - score hledaného obrázku po aplikaci textového dotazu/feedbacku
* target_rank - rank hledaného obrázku po aplikaci textového dotazu/feedbacku
* text_query - textový dotaz, kterým bylo zahájeno hledání

Poté následují informace o jednotlivých obrázcích z displeje, kde X představuje X-tý obrázek od levého horního rohu číslované po řádcích.
* DX_id - id obrázku
* DX_shot -  id scény s daným obrázkem
* DX_video -  id videa s daným obrázkem
* DX_is_selected - zda daný obrázek byl vybrán uživatelem
* DX_distance_to_target - kosinová vzdálenost k hledanému obrázku
* DX_score - score obrázku po aplikaci textového dotazu/feedbacku

Poté nasledují sloupce, kde je vypočítán histogram vzdáleností mezi obrázkama na displeji. Tento histogram je rozdělen na 100 "přihrádek".

Poslední sloupce guess_id, guess_shot, guess_video jsou pro akci GUESS, kdy uživatel klikne na tlačítko "Submit". V těchto sloupcích jsou informace o tipovaném obrázku, jeho id, shot do kterého patří a video do kterého patří.
