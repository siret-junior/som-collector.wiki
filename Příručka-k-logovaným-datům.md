# Vytvoření CSV souboru pro daného uživatele
Pro spojení logů daného uživatele do jednoho CSV souboru lze použít předpřipravený skript. Jde použít například takto:
```bash
> cd SOMCollector/feedback_log
> gen_results.sh <UZIVATELSKE_JMENO> 
```
Tím se vygeneruje soubor `result_<UZIVATELSKE_JMENO>.csv` s veškerými logy od daného uživatele.

## Legenda
Popis jednotlivých sloupců:
* type - typ uzivatelske akce
* display_type - typ displeje ze ktereho byla vykonana uzivatelska akce
* user - jmeno prihlaseneho uzivatele
* current_search_iteration - displej od posledniho zadani textoveho dotazu
* target_overall_iteration - displej od zacatku hledani daneho obrazku
* timestamp - cas dane akce [ms]
* time_spent - rozdil mezi posledni a aktualni akci [s]
* target_id - id hledaneho obrazku
* target_shot - id sceny s hledanym obrazkem
* target_video - id videa s hledanym obrazkem
* target_score - score hledaneho obrazku po aplikaci taxtoveho dotazu/feedbacku
* target_rank - rank hledaneho obrazku po aplikaci taxtoveho dotazu/feedbacku
* text_query - textovy dotaz, kterym bylo zahajeno hledani

Pote nasleduje informace o jednotlivych obrazcich z displeje, kde X predstavuje X-ty obrazek od leveho horniho rohu cislovane po radcich.
* DX_id - id obrazku
* DX_shot -  id sceny s danym obrazkem
* DX_video -  id videa s danym obrazkem
* DX_is_selected - zda dany obrazek byl vybran uzivatelem
* DX_distance_to_target - kosinova vzdalenost k hledanemu obrazku
* DX_score - score obrazku po aplikaci taxtoveho dotazu/feedbacku

