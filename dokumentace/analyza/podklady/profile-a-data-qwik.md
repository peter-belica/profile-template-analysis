# Jak číst kód a exporty systému Profile

Tato příručka shrnuje veřejné podklady výrobce pro práci bez připojení k internetu. Pomůže určit, kde hledat definici pole, kde pravidlo jeho výpočtu a kde způsob jeho zobrazení. Pro slovníkové heslo nebo zjištění o konkrétní instalaci připoj důkaz z místní verze projektu. Odkazy u jednotlivých oddílů uvádějí původ obecných informací.

## Co může být v bankovním jádru nastavitelné

FIS (Fidelity National Information Services) popisuje Profile jako bankovní systém pro vklady a úvěry, který pracuje v reálném čase, podporuje více měn a umožňuje nastavit vlastnosti produktů. Při analýze částky proto ověř, ke kterému produktu, měně a okamžiku se vztahuje. Pokud procedura přebírá pravidlo z parametru, sleduj také místo, kde se parametr vybírá pro daný produkt. [FIS, přehled systému Profile](https://www.fisglobal.com/products/profile) · [FIS, brožura k bankovnímu jádru Profile, s. 2](https://www.fisglobal.com/-/media/fisglobal/files/pdf/brochure/brochure_profile-core-banking.pdf#page=2)

## Proč hledat definici a použití na různých místech

Data-Qwik je vývojové prostředí, v němž Profile definuje svůj logický datový model nad uloženými daty. Model popisuje tabulky, pole a jejich vazby. Data-Qwik nad nimi pracuje i s aplikačními pravidly. Při prvním naplnění [českého slovníku](../prvni-naplneni-slovniku.md) proto postupuj od definice pole k příkladům jeho použití. Definice říká, jaký údaj pole představuje. Sestava ukazuje, co se zobrazí, a procedura může doložit, jak hodnota vzniká nebo kdy se mění. [Sanchez, výroční zpráva za rok 2001, část Application Product Overview](https://www.sec.gov/Archives/edgar/data/1022926/000091205702012156/a2074134z10-k.htm)

Původní výrobce Sanchez popsal Data-Qwik jako nástroje pro správu datového slovníku i definic obrazovek, sestav, procedur a databázových spouštěčů. Jde o metadata, tedy údaje popisující strukturu a chování aplikace. V další výroční zprávě výrobce zmiňuje také generování sestav a kontrolu přípustných hodnot a vazeb mezi záznamy. Už samotné rozdělení těchto definic vysvětluje, proč popisek vytištěný v sestavě může být méně přesný než definice pole. Jde o historické popisy produktu z let 2000 a 2001. [Sanchez, výroční zpráva za rok 2000, část Technical Benefits](https://www.sec.gov/Archives/edgar/data/1022926/000091205701506276/a2043608z10-k.txt) · [Sanchez, výroční zpráva za rok 2001, popis aplikační vrstvy](https://www.sec.gov/Archives/edgar/data/1022926/000091205702012156/a2074134z10-k.htm)

| Otázka při čtení exportu | Kde začít v místním projektu, je-li složka dostupná | Jaký důkaz hledat |
|---|---|---|
| Co pole znamená? | `dataqwik/table/`, místní nápověda a dokumentace | Přesná dvojice tabulka a pole, popis, typ, případně měna nebo jednotka |
| Co uživatel uvidí? | `dataqwik/report/` nebo `dataqwik/screen/` | Vazba záhlaví či prvku na konkrétní pole nebo výraz |
| Je hodnota uložená, nebo vypočtená? | Definice pole, výraz v sestavě, `dataqwik/procedure/`, případně `routine/` | Přiřazení hodnoty, výpočet a vstupní pole |
| Kdy a proč se hodnota změní? | `dataqwik/trigger/`, volající procedura, místo výběru parametrů | Událost, podmínka a příslušný zápis |

## Jak sledovat přístup k datům v kódu

PSL znamená *Profile Scripting Language*. Sanchez popisuje tento jazyk jako prostředí, ve kterém aplikace přistupuje k databázi prostřednictvím tříd. Při čtení výrazu pracujícího se záznamem nejprve najdi typ proměnné a okamžik, kdy se záznam načítá. Sleduj název tabulky, výběrové klíče a následné použití vlastnosti. Tím můžeš přiřadit výraz na obrazovce ke konkrétnímu poli i v případě, že ve výrazu název tabulky chybí. [Sanchez, popis jazyka PSL v části Technical Benefits](https://www.sec.gov/Archives/edgar/data/1022926/000091205701506276/a2043608z10-k.txt)

Pokud rutina obsahuje jazyk M, při čtení pomohou tyto zápisy z příručky databázového a běhového prostředí GT.M. Ukázkové názvy v tabulce slouží pouze k vysvětlení syntaxe.

| Zápis v jazyce M | Jak jej číst při analýze |
|---|---|
| `^UKAZKA(klic)` | Odkaz na uzel globální proměnné. Výraz v závorce určuje klíč. Obchodní význam klíče hledej v definici nebo v kódu, který jej sestavuje. |
| `DO vypocet^Ukazka` | Volání návěští `vypocet` v rutině `Ukazka`. V cílovém zdroji vyhledej návěští s přesnou velikostí písmen. |
| `DO @cil` | Cíl volání se určuje při běhu. Dohledáním přiřazení k `cil` můžeš doložit možné cíle i podmínky, které mezi nimi vybírají. |
| `$PIECE(radek,"~",3)` | Přečte třetí část textu rozděleného znakem `~`. K pojmenování této části potřebuješ znát formát záznamu. |
| `$ORDER(^UKAZKA(klic))` | Při výchozím směru vrací následující klíč na stejné úrovni. Hodnotu uloženou pod tímto klíčem čte až další odkaz na uzel. |

Znak `^` tedy čti v kontextu celého výrazu. Také rozliš vykonávaný příkaz a text uložený uvnitř definice sestavy. K závěru o provedení potřebuješ dohledat, kdy se tato část sestavy zpracuje. [FIS, GT.M – proměnné](https://fis-gtm.sourceforge.io/manuals/pg/ch05s03.html) · [FIS, GT.M – názvy a velikost písmen](https://fis-gtm.sourceforge.io/manuals/pg/ch05s02.html) · [FIS, GT.M Programmer’s Guide, oddíly o nepřímých odkazech, příkazu DO a funkcích](https://fis-gtm.sourceforge.io/manuals/pg/pg_screen.pdf)

## Příklad práce s obchodním pojmem

Pokud sestava označuje hodnotu jako „zůstatek“, nejprve dohledáš výraz v příslušném sloupci. Přímý odkaz na pole vede k definici v datovém slovníku. U vypočtené hodnoty sleduješ také operaci a všechna vstupní pole. Teprve podle místních dokladů můžeš rozhodnout, zda částka zahrnuje například úroky. Pokud máš pouze záhlaví a vazbu na pole, zapiš přesně tento rozsah zjištění a zbývající význam označ ve [slovníku](../slovnik-data-qwik.md) k ověření.
