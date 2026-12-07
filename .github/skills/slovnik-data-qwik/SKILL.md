---
name: slovnik-data-qwik
description: Průběžně doplňuje český slovník pojmů Data-Qwik při analýze tabulek, polí, sestav, obrazovek a procedur systému Profile. Použij při dohledávání významu pole, ověřování obchodního pojmu nebo doplnění nového důkazu k existujícímu heslu.
---

# Slovník pojmů Data-Qwik

Pokud uživatel požádá o první naplnění slovníku nebo pokračování v přerušeném prvním průchodu, použij [postup prvního naplnění](../../../dokumentace/analyza/prvni-naplneni-slovniku.md). U běžné analýzy doplň jen hesla související s aktuální úlohou.

Udržuj jeden [český slovník](../../../dokumentace/analyza/slovnik-data-qwik.md). Pracuj s objekty ze zadání a s podklady, které právě analyzuješ. Při samostatném spuštění bez zadání začni vybraným objektem v editoru nebo rozpracovaným tématem chatu. Chybí-li obojí, vyžádej si název pole nebo cestu k souboru. Pro orientaci v technologii máš [místní příručku k Profile](../../../dokumentace/analyza/podklady/profile-a-data-qwik.md).

## Jak zjistit význam

1. Najdi ve zdroji přesný zápis tabulky a pole. Začni definicí v `dataqwik/table/`, pokud je v projektu dostupná. Když začínáš sestavou či obrazovkou, sleduj přiřazení zobrazené položky až k poli. Popisek, pořadí sloupců a podobnost zkratek jsou vodítka pro hledání.
2. Otevři definici nebo další místní doklad, který spojuje pole s obchodním významem. Může to být nápověda, výpočet v proceduře nebo dokumentace stejné verze. Zaznamenej původní označení, přelož jej podle kontextu a vysvětli, co hodnota představuje. Jednotku, měnu, okamžik platnosti či způsob výpočtu přidej, pokud je doklad skutečně uvádí.
3. Rozliš důkaz o použití pole od důkazu o jeho významu. Jako **Doloženo** označ význam přímo doložený místním zdrojem. U stavu **Odvozeno** popiš krátce úsudek. U stavu **K ověření** napiš, co přesně chybí nebo které podklady si odporují. Pokud chybí i samotná vazba na konkrétní tabulku a pole, popiš otevřenou otázku v odpovědi a se zápisem hesla vyčkej.

## Jak aktualizovat slovník

1. Načti stávající řádky. Vyhledej kombinaci přesné tabulky a pole, zohledni knihovnu či verzi, pokud rozlišuje význam. Česká synonyma stejného významu doplň ke stávajícímu heslu. U stejné zkratky ve více tabulkách posuzuj každý význam samostatně.
2. Pro každý nový nebo změněný význam vyplň **český pojem, tabulku, pole, význam, stav a zdroj**. Do zdroje zapiš cestu od kořene projektu a řádek, sekci nebo stabilní klíč. Pokud je to možné, připoj relativní odkaz ze stránky slovníku. Když jedna cesta dokládá definici a druhá použití, označ u odkazů jejich úlohu. Každá doložená vazba na odlišné pole dostane vlastní řádek.
3. Zanes jen nové informace. Při opakovaném průchodu stejnými zdroji ponech stejný výsledek. Pokud novější důkaz mění závěr, zachovej relevantní starší zdroj a vysvětli důvod změny nebo rozdíl verzí. Nové řádky vlož podle českého názvu a zachovej ručně doplněné poznámky.
4. Před ukončením otevři uváděná místa a ověř, že odpovídají tvrzení. V odpovědi rozliš přidaná či zpřesněná hesla a zbylé otázky. Při požadavku pouze na čtení předlož navržené řádky v chatu.
