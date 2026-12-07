# Mapování datového modelu Profile

Zmapuj datový model v otevřeném zákaznickém projektu. Výsledkem má být česká dokumentace, ze které analytik pozná, co představuje jeden záznam každé tabulky, jak spolu tabulky obchodně souvisejí a kde lze vztah ověřit. Vytvoř dva výstupy:

- `dokumentace/analyza/datovy-model/model.md` — katalog tabulek, popis vztahů, odkazy na slovník a zdroje.
- `dokumentace/analyza/datovy-model/konceptualni-model.svg` — samostatný zvětšitelný obrázek tabulek a jejich vztahů bez atributů.

## Projdi definice

1. Rekurzivně projdi `dataqwik/table/`, `dataqwik/foreign_key/` a `dataqwik/index/`. Na několika skutečných souborech z každé dostupné složky ověř způsob zápisu. Vytvoř soupis tabulek z jejich definic. Identitu urči podle přesného názvu a podle knihovny či verze tam, kde rozlišují různé objekty.
2. Ke každé tabulce napiš krátký český název a obchodní popis. Odpověz na otázku „Co představuje jeden řádek a k čemu jej aplikace používá?“ U spojovací tabulky popiš, které objekty přiřazuje. U číselníku uveď, které hodnoty rozlišuje. Začni popisem v definici a [slovníkem pojmů](slovnik-data-qwik.md). Podle potřeby ověř význam v místní nápovědě, sestavě nebo proceduře. Pokud účel zůstane nejasný, ponech tabulku v katalogu i na obrázku s popisem „Účel k ověření“ a v katalogu uveď, co chybí.
3. U každého cizího klíče dohledávej odkazující a odkazovanou tabulku, odpovídající pole a zdroj. U složeného klíče zachovej celé přiřazení polí jako jeden vztah. Rozliš různé role mezi stejnými tabulkami, odkazy do téže tabulky a vazby přes spojovací tabulky.
4. U indexu ověř tabulku, pořadí polí a případnou jedinečnost a podmínku indexu. Index sám dokládá způsob přístupu k datům. Pro spojení dvou tabulek vyžaduj definici vztahu nebo konkrétní použití v kódu. Počet přípustných záznamů na každé straně (kardinalitu) uveď jen tehdy, když jej podklady umožňují určit. Například jedinečnost celé kombinace polí ještě nedokládá jedinečnost každého jejího pole.

## Popiš model a propoj ho se slovníkem

- **Katalog tabulek.** Zahrň i tabulky bez známých vazeb. U každé uveď identifikátor, český název, obchodní popis, stav ověření a odkaz na místní definici nebo jiný důkaz. Pokud jedinečný index pomohl určit vztah či omezit počet odpovídajících záznamů, odkaž přímo na jeho definici a vysvětli závěr. Ve zdroji uveď cestu od kořene projektu a řádek, sekci nebo stabilní klíč.
- **Vztahy.** Každý vztah vyjádři českou větou se slovesem a se směrem čtení. V textu připoj technické přiřazení polí, zdroj, doloženou kardinalitu a případnou volitelnost. Rozliš deklarovaný cizí klíč od vazby doložené jen použitím v kódu. Nejednoznačné shody názvů a odkazy, jejichž cílová tabulka v exportu chybí, uveď mezi otevřenými otázkami.
- **Slovník.** Propoj tabulky a vazby s konkrétními hesly pro příslušnou dvojici tabulka a pole. Pro odkaz na heslo použij existující kotvu, případně přidej do jeho řádku jednoznačnou kotvu. Nově doložená hesla přidej [podle pravidel slovníku](../../.github/skills/slovnik-data-qwik/SKILL.md#jak-aktualizovat-slovník). Do slovníku přidej zpětný odkaz na příslušnou tabulku v katalogu. Záznamy opakovaně použij a ponech ručně doplněné poznámky.

## Vytvoř obrázek bez atributů

Vygeneruj skutečný soubor SVG (škálovatelná vektorová grafika), který lze otevřít místně bez síťových služeb. Každé tabulce z katalogu přiřaď jeden uzel v hlavním obrázku. **Do uzlu vlož český název, přesný identifikátor tabulky a jednu krátkou českou větu vystihující její obchodní účel.** Pokud český název chybí, použij identifikátor a dostupný popis. **V celém obrázku vynech atributy, názvy polí, datové typy, výčty klíčů a názvy indexů**, včetně popisků hran.

Hranu popiš krátkým českým slovesem nebo slovním spojením tak, aby šla přečíst jako věta od jedné tabulky ke druhé. Deklarované vztahy zobraz plnou čarou. Pokud zobrazíš i vazby doložené použitím v kódu, odliš je přerušovanou čarou a přidej českou legendu. Kardinalitu vyznač pouze na straně, pro kterou je doložená. Dohady ponech v textu.

U rozsáhlého modelu seskup uzly do věcných oblastí, zalamuj popisy a podle potřeby nabídni i menší obrázky oblastí ke čtení. V hlavním SVG zachovej všechny zmapované tabulky. Použij místní vykreslení, případně zapiš samostatné SVG přímo. Do `model.md` jej vlož relativním odkazem `![Konceptuální model Profile](konceptualni-model.svg)`.

## Zkontroluj výsledek

Porovnej identifikátory v soupisu, katalogu a hlavním obrázku. Ověř oba konce každé vykreslené hrany proti textu a zdroji. Otevři obrázek, zkontroluj čitelnost vět a spojnic a prověř odkazy mezi modelem a slovníkem. Do [rozcestníku](rozcestnik-wiki.md) přidej odkaz na hotový model.

Při opakovaném spuštění aktualizuj existující soubory. Při výpadku podkladů nebo přerušení zapiš do modelu prověřené a zbývající části. V závěru uveď počty zmapovaných tabulek, prověřených definic cizích klíčů a indexů, doložených vztahů a tabulek s nejasným účelem. Připoj odkazy na skutečně vytvořené výstupy.
