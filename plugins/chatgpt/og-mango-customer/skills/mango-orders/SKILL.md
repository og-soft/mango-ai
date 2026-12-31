---
name: mango-orders
description: "Sklad, expedice a objednávky zákazníka v Mango přes MCP server: zásoba zboží a zařízení na skladech, expedice a čísla balíků, co čeká na výrobu; založení objednávky zboží, služeb z katalogu, nebo obojího, vždy až po potvrzení člověka — ověřit sklad, ukázat objednávku celou, založit ji a přečíst zpátky. Aktivuj při „je skladem“, „kde je zařízení podle sériového čísla“, „odešla objednávka“, „číslo balíku“, „co čeká na výrobu“, „založ objednávku“, „objednej zákazníkovi zboží / router / službu“, „objednej službu i se závislými službami“. Napřed načti klienta og-mango-customer:mango-klient; objednávky zákazníka jen přečíst vede og-mango-customer:mango-zakaznik."
---

# Mango — objednávka zboží a služeb

Založení **objednávky zákazníka** v Mango. **Objednávka vznikne jen po potvrzení člověka** —
Mango ji hned zařadí do zpracování a může o ní poslat zprávu. **Napřed načti
`og-mango-customer:mango-klient`**: whoami, lokace (`ct`)
a otázka potvrzení (oddíl 8) platí odtud. Jen přečíst objednávky zákazníka vede
`og-mango-customer:mango-zakaznik`.

**Právo:** modul `ORDERS` (výpis zboží, objednávek i založení); založení chce navíc právo Mango
`ORDERS.ORDERS_LIST.ACTION.INSERT`. Položka služby chce i modul `SERVICES` (katalog služeb
`list_service_definitions`) a právo `USER_DETAIL.USER_SERVICES.ACTION.ACTIVATE`; vlastní cena
položky zboží `ORDER.PRICE.EDIT`, vlastní cena služby `USER_ACTIVATE_SERVICE_CHANGE_PRICE`. Bez `ORDERS` účet nástroje objednávek
nevidí, bez `SERVICES` službu v katalogu nenajde — řekni to, nezkoušej. Chybějící podrobné
právo ohlásí server v `error_name`. Sklad čte modul `WAREHOUSE_LIST` a které sklady účet vidí, řídí volba Mango
`WAREHOUSE.SHOW`; expedici čte `TRANSPORT`, výrobu `ERP` se záložkou `ERP_ERP` (oddíl 6) — bez
nich díl vynech a řekni, které právo chybí (klient, oddíl 5).

## Pojmy

Podle popisu nástrojů:

- **Objednávka** (`O_ID`; zákazník zná její číslo objednávky) nese název, položky a stav:
  přijatá (`ACCEPT`), příprava, čeká na platbu, realizace, expedice, hotová, stornovaná.
  **Otevřená objednávka** je objednávka ve stavu přijatá.
- **Zboží** je produkt z katalogu Mango, který nabízí formulář objednávky (`list_products`).
  Položka zboží nese produkt a množství.
- **Služba** je definice služby z katalogu Mango (`list_service_definitions`). Položku služby
  Mango zkontroluje jako formulář aktivace služby a připraví ji k aktivaci; **aktivuje ji až
  realizace objednávky** a začátek služby nastaví na den realizace. **Závislé služby** jsou
  služby, které pravidla závislostí služby chtějí vybrat k ní; vynucené závislé služby přidá
  Mango samo.
- **Příjemce** (jméno, telefon, adresa doručení) bere Mango ze zákazníka; přes MCP ho
  nezadáváš; nese-li ho přečtená objednávka v lokaci s chráněnými údaji jako `●●●●●●●●●●●●`,
  je skrytý, ne prázdný (klient, oddíl 7).

## 1. Než cokoli založíš

1. Ověř schéma: `search_tools` s dotazem `create_order` vrátí jeho vstupy. **Nenajde-li ho**,
   chybí účtu právo, nebo běží server bez něj — řekni to a objednávku doporuč v Mango (klient,
   oddíl 5).
2. Zákazníka měj podle ID (`og-mango-customer:mango-zakaznik`); jméno ani kontakty k objednávce
   nepotřebuješ.
3. **Otevřená objednávka:** `list_orders(customer=<zákazník>, state="ACCEPT")`.
   Zákazník smí mít jen jednu otevřenou objednávku, ledaže má parametr
   `ORDERS_ACCEPT_MULTIPLE` = 1 — druhou server odmítne. **Parametry zákazníka kvůli tomu
   nečti** (nesou přístupové údaje, klient oddíl 7); neví-li uživatel, jak to má zákazník
   nastavené, počítej s tím, že server druhou objednávku odmítne. Má-li zákazník otevřenou
   objednávku, zeptej se dřív, než sestavíš novou:

<!-- text-pro-cloveka -->
> Zákazník <ID> už má v Mango otevřenou objednávku <číslo> (<název>) a Mango obvykle druhou
> nepřijme, dokud je tahle otevřená. Jak dál?
>
> 1. **Otevřenou objednávku doplníš v Mango** (doporučeno — novou server nejspíš odmítne)
>    — tady nic nezakládám; upravit objednávku tudy nejde.
> 2. **Přesto zkusím založit novou** — projde, jen má-li zákazník povolené víc otevřených
>    objednávek; jinak ji server odmítne a nic nevznikne.
> 3. **Nic nezakládám** — nic se nezmění.
<!-- /text-pro-cloveka -->

## 2. Sestavení objednávky

Objednávka smí nést zboží, služby, nebo obojí — **zboží i služba jdou do jedné objednávky**,
o rozdělení se uživatele neptej.

- **Zboží:** `list_products(search=<název>)`, malé `per_page`. `ID` je `product_id` položky.
  `QUANTITY_PARAM` říká, jestli zboží bere množství: prázdné = jen jeden kus. `PRICE` je
  orientační katalogová cena s DPH — konečnou cenu spočítá Mango při založení. Najde-li výpis
  víc kandidátů, nech vybrat uživatele. **Než zboží dáš do objednávky, ověř zásobu**
  `list_stock_items(kind="products", product=<product_id>)` (oddíl 6) a řekni volné kusy po
  skladech; není-li skladem, nebo zásobu ověřit nejde (chybí právo), řekni to v otázce potvrzení
a rozhodnutí nech na uživateli.
- **Název objednávky** (`title`) je povinný — navrhni ho z obsahu (např. „Wi-Fi router AX“)
  a ukaž ho v otázce potvrzení.
- **Jen na pokyn uživatele:** vlastní cena položky zboží (`price`, celková s DPH, chce
  `ORDER.PRICE.EDIT`), požadované datum dodání (`delivery_date`), referenční číslo
  (`reference_number`), poznámka (`note`) a další parametry produktu (`params`). Množství a cenu
  nikdy neposílej v `params`.
- **Provozovna** (`premise_id`) je povinná jen tam, kde to lokace nastavuje. Odmítne-li server
  objednávku kvůli ní, řekni chybu doslova a zastav se (oddíl 5); chce-li uživatel pokračovat,
  zeptej se ho, kterou provozovnu, a polož novou otázku potvrzení s ní. Provozovny nabídne
  `list_premises(purchase="1", search=<název>)` s malým `per_page` — výpis nese i skupiny
  provozoven a bez zúžení je velký.

## 3. Položka služby

- **Služba:** `list_service_definitions(search=<název>)` s malým `per_page` — výpis nese
  u každé definice i její parametry a bez zúžení je velký. `ID` je `service_id` položky,
  `PRICE` orientační katalogová cena s DPH; vypnutou definici (`SN_DISABLED` = 1) nenabízej.
  Najde-li výpis víc kandidátů, nech vybrat uživatele.
- **Co doplní Mango:** billing plán, periodu, katalogovou cenu a předvyplněné parametry vezme
  z formuláře aktivace a obchodníkem bude volající účet. Billing plán (`billing_plan_id`),
  periodu (`period`), délku závazku (`min_bond_months`) a parametry služby (`params`, jen ty,
  které formulář aktivace chce) posílej jen na pokyn uživatele; nenabízenou hodnotu server
  odmítne. Službu, kterou formulář aktivace zákazníkovi nenabízí, server odmítne celou
  — příčinou bývá nastavení služby v Mango (cena pro oblast
  zákazníka, skupiny přístupu, vypnutá služba); řekni to a doporuč ověřit nastavení služby
  v Mango, jinou službu bez pokynu uživatele nezkoušej. Vlastní cenu služby (`price`) jen na
  pokyn uživatele; u služby, která vlastní cenu nedovoluje, ji server odmítne.
- **Přístupové údaje** (heslo, PIN, přihlašovací jméno ke službě) jako parametr služby
  neposílej, nežádej je ani je neopisuj do otázky potvrzení — nech je na předvyplnění formuláře
  a doplnit je doporuč v Mango (klient, oddíl 7).
- **Závislé služby** (`dependents`, `[{service_id, dependency_id?, params?}]`) posílej jen ty,
  které uživatel jmenuje; `dependency_id` a parametry závislé služby jen s hodnotou od
  uživatele, jinak je vynech. Vynucené závislé služby přidá Mango samo. Pravidla závislostí
  služby katalog přes MCP nevypíše — chce-li služba výběr závislých služeb a uživatel žádné
  nejmenoval, server objednávku odmítne a v chybě vyjmenuje závislost a služby, ze kterých
  vybrat („Pick at least 1 services of dependency …: …“).
  Řekni chybu doslova, nabídni uživateli služby z ní a zeptej se, které přidat; s nimi polož
  novou otázku potvrzení (oddíl 4). **Nezná-li uživatel závislé služby předem** (typicky po
  odmítnuté aktivaci, `og-mango-customer:mango-sluzby`), smíš je zjistit objednávkou bez nich — jen po
  otázce potvrzení, která to řekne pravdivě: server ji nejspíš odmítne a vyjmenuje služby
  k výběru a nic nevznikne; nevynucuje-li ale pravidlo výběr, objednávka vznikne bez závislých
  služeb.
- **Pole, která chtějí nastavení lokace** — zařízení (`node_id`, jen se správou jednotek),
  datum smlouvy (`agreement_date`, povinné tam, kde lokace vede obchodníky) — doplň, až když
  je server chybou vyžádá a uživatel hodnotu dá; nevymýšlej je. S doplněnou hodnotou polož
  novou otázku potvrzení (oddíl 4).

## 4. Otázka potvrzení

Než zavoláš `create_order`, polož otázku potvrzení (klient, oddíl 8) v tomhle tvaru:

<!-- text-pro-cloveka -->
> V Mango (lokace <název>) založím objednávku pro zákazníka <ID>:
> „<název objednávky>“ — <každá položka: zboží (ID), množství, cena — orientační ceníková, nebo vlastní, jakou pošlu, sklad — volné kusy, není skladem, nebo neověřeno (proč); služba (ID), cena — orientační ceníková, nebo vlastní, jakou pošlu; hodnoty, které pošlu (plán, perioda, závazek, parametry, datum smlouvy), závislé služby, které přidám, a co nechám na formuláři Mango>.
> Proč: <důvod z rozhovoru>.
> Ceníkovou cenu spočítá Mango při založení — může se od orientační lišit; vlastní cenu pošlu,
> jak stojí. Službu Mango aktivuje až při realizaci objednávky. Doručení a kontakt vezme Mango
> ze zákazníka. Založení může podle nastavení Mango poslat zprávu (třeba zákazníkovi nebo
> skladu). Každé další odeslání by založilo další objednávku — zkouška nanečisto neexistuje.
> Můžu ji založit?
>
> 1. **Ano, založ** — objednávka vznikne v Mango.
> 2. **Ne, nic nezakládej** — nic se nezmění.
<!-- /text-pro-cloveka -->

Bez výslovného „ano“ nic nezakládej.

## 5. Po založení

- **Přečti objednávku zpátky:** vrátí-li `create_order` ID objednávky, čti `get_order` podle
  něj; jinak vezmi nejnovější objednávku zákazníka (`list_orders(customer=<zákazník>,
  order="O_ID:desc", per_page=1)`), přečti ji `get_order` a ověř, že název a počet položek
  sedí s odeslanou objednávkou — služba i se závislými službami je v objednávce jedna položka
  (připravená služba, `OI_SP_ID`); nesedí-li, řekni to. Uživateli ohlas číslo objednávky, stav,
  počet položek a cenu, jak jsou v Mango. Cenu nese objednávka (`O_PRICE_O` s DPH,
  `O_PRICE_WO_VAT_O` bez DPH); položka zboží v `get_order` nenese ID zboží ani svou cenu, jen
  odkaz na zboží v objednávce, položka služby nenese ID definice
  služby ani cenu a cena objednávky zahrnuje jen zboží — objednávka jen se službou ji měla
  prázdnou, smíšená jen cenu zboží. Shodu zboží a služby podle
  ID tak ověřit nejde a cenu služby z objednávky nezjistíš: ohlas cenu objednávky, jak je,
  řekni, že cenu služby nenese, a nedopočítávej ji.
- **Odmítne-li server objednávku** (`error_name`), řekni chybu doslova a zastav se — nevznikne
  nic, ani část položek. Znovu ji pošli jen na nový pokyn uživatele, se změnami, o které
  požádal, a po nové otázce potvrzení.
- **Je-li výsledek nejasný** (vypršel čas, výpadek spojení), napřed přečti `list_orders`
  zákazníka, jestli objednávka přesto nevznikla. Vznikla-li, ohlas ji jako po založení.
  Nevznikla-li, řekni to; nový pokus udělej jen na nový pokyn uživatele, po nové otázce
  potvrzení — druhé volání by jinak mohlo založit druhou objednávku.
- Upravit ani stornovat objednávku server nenabízí —
  řekni, že to jde v Mango.

**Osobní údaje:** k objednávce stačí ID zákazníka, zboží a služeb; jméno, kontakty a adresu
nečti (klient, oddíl 7).

## 6. Sklad, expedice a výroba — čtení

- **Sklad** `list_stock_items` (`WAREHOUSE_LIST`; sklady lokace a jejího CIBS partnera, které
  účet smí vidět). `kind="products"` (zboží) chce `product` nebo `warehouse` a vrací po
  skladech naskladněno, blokováno pro objednávky a volné kusy; `kind="devices"` (zařízení na
  skladě zařízení) chce `device`, `warehouse`, `serial` nebo `mac` — sériové číslo hledá
  v identifikačním parametru zařízení, vlastní sloupec sériového čísla jen se skladem;
  `kind="warehouses"` vypíše viditelné sklady (ID skladu pro ostatní dva druhy). Historii pohybů
  server nemá. Prázdný výsledek může znamenat i sklad mimo volbu `WAREHOUSE.SHOW` účtu.
- **Expedice** `list_shipments(order_ids= / customer= / package_number=)` (`TRANSPORT`; aspoň
  jedno z nich — podle období zúžit nejde; stránka nejvýš 50 — posílej `per_page` nejvýš 50): stav expedice celé objednávky (odesláno, částečně,
  připraveno k odeslání, v realizaci), dopravce, termín předání dopravci a čísla balíků, jak je
  zapsal operátor. Živé sledování zásilky u dopravce Mango nemá a jméno, adresu ani telefon
  příjemce server nevrací. Účet externího expedienta vidí jen expedice, kde je expedientem on —
  prázdný výsledek mu nic nedokazuje.
- **Výroba** `list_production_items(order_ids= / product= / process= /
  delivery_from= + delivery_to=)`, zúžit jde i číslem objednávky (`ERP` se záložkou `ERP_ERP`;
  okno dodání nejvýš 31 dní):
  produkty objednávek, které ještě nejsou vyrobené, s termínem předání dopravci, příznakem
  zpoždění a výrobními procesy (`og-mango-customer:mango-tikety`).
