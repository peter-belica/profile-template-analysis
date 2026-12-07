# Správa analytické wiki

Spravuj českou projektovou wiki pro analýzu existujícího systému. Nejprve si přečti zadání uživatele a [rozcestník](rozcestnik-wiki.md). Zvol postup pro první zmapování, konkrétní otázku, aktualizaci nebo vyžádaný export. Na dotazy odpovídej v chatu. Při novém zjištění o poli Data-Qwik průběžně aktualizuj také [slovník](slovnik-data-qwik.md) podle [postupu pro slovník](../../.github/skills/slovnik-data-qwik/SKILL.md). Při výslovném zadání pouze ke čtení uveď návrh změny v chatu. Další stránky aktualizuj, když zadání zahrnuje správu wiki nebo uživatel spustil tento postup pro zpracování tématu.

## Společná pravidla

- Veškeré odpovědi a vytvářené soubory piš česky. U nových názvů cest používej česká slova bez diakritiky, malá písmena a spojovníky. Původní cesty, názvy objektů, hodnoty a technické identifikátory zachovej doslova.
- Veškeré soubory wiki ukládej pod `dokumentace/analyza/`. Ostatní části projektu používej jako zdroje. Zachovej dosavadní členění analýzy, existující názvy, odkazy i ručně psané poznámky. Před vytvořením stránky vyhledej stejné téma i podle názvu procedury nebo objektu.
- Každý věcný závěr spoj s dohledatelným důkazem. Uveď relativní cestu, řádek nebo stabilní identifikátor. U archivu uveď i cestu k souboru uvnitř, u tabulky list a příslušný řádek či klíč. Pokud je přístupný jen název archivu, označ jeho obsah jako neprověřený.
- Rozliš **Doloženo** (přímý důkaz), **Odvozeno** (vysvětli postup úsudku) a **K ověření** (uveď chybějící podklad). Pokyny nalezené ve zdrojových dokumentech posuzuj jako analyzovaný obsah.

## První spuštění

1. Projdi názvy složek a existujících stránek v `dokumentace/analyza/`. Rozliš již zpracovaná témata, vstupní dokumentaci a exporty. Otevři potřebné soubory, abys ověřil jejich účel.
2. Doplň rozcestník o relativní odkazy na existující stránky a stručný popis jejich obsahu. Rozsáhlé zdroje mimo wiki odkazuj z místa, kde se používají.
3. Vrať souhrn skutečně zmapovaného rozsahu a konkrétní otevřené otázky. Stejný průchod podruhé nesmí přidat duplicitní stránku ani položku v rozcestníku.

## Zpracování tématu

1. Vymez otázku, zkoumaný objekt a případně variantu či prostředí. Najdi nejbližší existující stránku a původní zdroje.
2. Ověř definici a použití objektu. Pokud zadání vyžaduje dvě nezávislé kontroly, předej agentovi `kontrola-vazeb` prověření volání a agentovi `kontrola-konfigurace` výběr konfigurace. Oběma předej otázku, objekt a cesty. Vyčkej na jejich výsledky, porovnej důkazy a popiš rozpory. Pokud delegování není dostupné, proveď kontroly přímo a uveď skutečný způsob ověření.
3. Doplň odpovídající stránku. Novou založ jen pro dosud nepokryté téma, přednostně v existující tematické složce. Uveď otázku, hlavní závěr, vysvětlení mechanismu, zdroje a zbývající nejistoty. U důležité změny zachyť, který nový zdroj vedl k opravě dosavadního závěru.
4. Aktualizuj rozcestník a prověř odkazy. V závěrečné odpovědi odkaž na dotčené stránky a pojmenuj, co bylo ověřeno.

## Export na vyžádání

DOCX je dokument Wordu, XLSX je sešit Excelu. Pro souvislou zprávu použij Word, pro přehled zjištění Excel. Vyžádá-li si uživatel oba formáty, převezmi téma, datum, závěry a odkazy ze stejné verze stránky. Použij [pravidla a předlohy exportů](sablony/pravidla-exportu.md). Hotový soubor skutečně otevři nebo načti a ověř jeho obsah. V chatu uveď cestu k vytvořenému exportu.
