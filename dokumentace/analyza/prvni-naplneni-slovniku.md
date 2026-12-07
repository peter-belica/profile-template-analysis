# První naplnění českého slovníku Data-Qwik

V otevřeném zákaznickém projektu naplň soubor `dokumentace/analyza/slovnik-data-qwik.md` podle [pravidel pro zápis hesel](../../.github/skills/slovnik-data-qwik/SKILL.md#jak-aktualizovat-slovník). Projdi všechna dostupná pole v `dataqwik/table/` a dohledej jejich použití v `dataqwik/report/` a `dataqwik/procedure/`. Zjištění zapisuj česky přímo do wiki. Zdrojové exporty používej ke čtení.

## 1. Sestav seznam polí

Přečti stávající slovník a případnou část **Stav prvního naplnění** na jeho konci. Pokud už průchod skončil a uživatel nežádá nové úplné zpracování, vrať uložený souhrn. U rozpracovaného průchodu pokračuj první dosud nedokončenou tabulkou nebo zdrojem, který nově přibyl mezi dříve chybějícími podklady.

Projdi adresář `dataqwik/table/` včetně podsložek. Na skutečných souborech zjisti formát definic. Pro každou jednoznačnou dvojici tabulky a pole si poznamenej přesné identifikátory a místo definice. Pokud knihovna nebo verze rozlišuje význam, zachovej tento kontext. Převezmi popis, typ, jednotku nebo vztah k jinému poli, pokud je definice uvádí. Chybí-li definice nebo ji nelze přečíst, poznamenej konkrétní mezeru v pokrytí.

## 2. Dohledej použití v obou druzích zdrojů

Prohledej obě složky včetně podsložek. Při větším objemu vyhledávej odkazy pro více polí najednou a otevři nalezená místa v kontextu.

- **Sestavy.** Sleduj vazbu výstupní položky na pole nebo výraz. Ověř, zda se hodnota zobrazuje přímo, vstupuje do výpočtu nebo filtruje řádky. Samotný popisek sloupce či shoda názvu pole mezi tabulkami mohou ukázat, kde hledat dál.
- **Procedury.** Urči, ke které tabulce patří čtený nebo měněný záznam. U proměnné či aliasu dohledej jeho typ nebo místo načtení. Rozliš čtení, zápis, podmínku a výpočet. U dynamicky určeného pole zaznamenej nejistotu, pokud cíl nelze doložit.

Pro každý druh použití vyber průkazné místo. Pokud pro pole najdeš sestavu i proceduru, uveď doklad z obou. Pokud po prohledání některé složky vazbu nedoložíš, zapiš „v dostupných sestavách nenalezeno“ nebo „v dostupných procedurách nenalezeno“. Chybějící či nepřečtenou část označ jako „neprověřeno“ a uveď důvod. Výsledek hledání popisuje jen dostupné exporty.

## 3. Zapiš hesla a zkontroluj pokrytí

Zachovej šest sloupců slovníku. Do sloupce **Zdroj** dej zvlášť **Definici**, **Sestavu** a **Proceduru**. U nalezených dokladů uveď relativní cestu a řádek, sekci nebo stabilní klíč. U ostatních použij výsledek hledání z předchozího kroku. Stav **Doloženo**, **Odvozeno** nebo **K ověření** se vztahuje k obchodnímu významu pole. Přímo doložená definice může mít stav **Doloženo**, i když použití v sestavě chybí.

Zařaď i pole, pro která se použití nepodařilo najít. Pokud znáš jen technický identifikátor, jako dočasný název použij „Pole `<identifikátor>`“, popiš chybějící definici významu a nastav **K ověření**. Před vložením porovnej tabulku, pole a případnou variantu se stávajícími hesly. Zachovej ruční poznámky a připoj nové zdroje k odpovídajícímu řádku.

Zpracovávej celé tabulky po dávkách. Po každé dávce ulož hesla a na konci slovníku aktualizuj jedinou část **Stav prvního naplnění** s dokončeným rozsahem, zbývajícími tabulkami a nečitelnými či chybějícími zdroji. Pokračuj, dokud jsou dostupné další podklady. Před uzavřením porovnej seznam identifikovaných polí se slovníkem a oprav opomenuté vazby.

V závěru uveď počty prověřených tabulek, identifikovaných polí, polí s dokladem v sestavě a polí s dokladem v proceduře. Pojmenuj mezery. Po pokrytí všech tří dostupných složek označ průchod jako dokončený. Při nedostupných podkladech označ výsledek jako částečný a uveď, kde se má příště pokračovat.

## Další analýzy

Při běžné práci používej `/slovnik-data-qwik`. Doplňuj jen nová či změněná pole, jejich nově doložená použití a zpřesněné významy související s aktuální úlohou. Úplný průchod opakuj jen na výslovnou žádost.
