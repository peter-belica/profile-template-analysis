# Jednotná úprava exportů

Podkladem exportu je dohledatelná stránka wiki. Před vytvořením souboru převezmi její téma, rozsah, hlavní závěr a datum, ke kterému závěr platí. Pokud datum platnosti není doloženo, uveď tuto skutečnost. Datum exportu můžeš použít v názvu souboru.

| Výstup | Výchozí předloha | Obsah |
|---|---|---|
| Zpráva pro čtení ve Wordu | [Analytická zpráva](analyticka-zprava.docx) | Závěr, jeho zdůvodnění, doklady a otevřené otázky |
| Sešit pro třídění v Excelu | [Přehled zjištění](prehled-zjisteni.xlsx) | Jeden řádek pro každé zjištění, stav ověření, dopad a zdroj |

## Jak vytvořit export

1. Vytvoř adresář `dokumentace/analyza/exporty/`, pokud chybí. Do něj ulož kopii předlohy pod názvem `rrrr-mm-dd-cesky-nazev-tematu.docx` nebo `.xlsx`. Při kolizi odliš novou verzi příponou `-v2`, `-v3` a podobně, případně na výslovné přání aktualizuj stávající export.
2. Otevři kopii v nástroji, který umí upravit daný formát. Vyplň pole v hranatých závorkách a nahraď ukázkový řádek skutečnými údaji. Ve Wordu používej styly předlohy a pro další doklady přidej řádky do tabulky. V Excelu přidávej zjištění přímo do tabulky na listu **Přehled**. Při programovém zápisu rozšiř rozsah tabulky i filtru na poslední řádek.
3. Zachovej písmo Arial, tmavomodré záhlaví tabulek, světlé oddělení řádků a stejné významy stavů **Doloženo**, **Odvozeno**, **K ověření**. Stav vyjádři vždy i textem. Ve Wordu uváděj datum česky. V Excelu ulož známé datum jako datum a čísla jako čísla, aby je šlo řadit a filtrovat.
4. Zkontroluj české popisky a odkazy na zdroje. Uveď cestu vztaženou ke kořeni projektu a řádek, sekci nebo identifikátor. Dbej na shodu závěru ve wiki, dokumentu a sešitu.
5. Znovu otevři uložený soubor. Ve Wordu zkontroluj zalomení, čitelnost tabulek a odstranění výplňových pokynů. V Excelu ověř filtr, počet datových řádků, šířky sloupců a čitelnost dlouhých údajů. Chybí-li potřebná předloha nebo nástroj, sděl česky, co brání dokončení exportu.
