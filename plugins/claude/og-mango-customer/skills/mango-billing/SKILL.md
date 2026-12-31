---
name: mango-billing
description: "Billing a platby v Mango přes MCP server: proč vznikl předpis v této výši nebo nevznikla faktura (i uzávěrky), zda jde fakturu stornovat, saldo a dluh, vymáhání a upomínky, nespárované platby a importy výpisů, kredit a limit volání, zda faktura nebo upomínka odešla; po potvrzení člověka přiřazení platby zákazníkovi a úprava platebního účtu. Aktivuj při „proč má zákazník tenhle předpis“, „dluh zákazníka“, „vymáhání“, „upomínka“, „nespárovaná platba“, „import výpisu“, „proč nevznikla faktura“, „uzávěrka“, „jde stornovat fakturu“, „kredit“, „zákazník nemůže volat“, „e-faktura“, „zákazníkovi nepřišla faktura / upomínka“, „přiřaď platbu zákazníkovi“, „uprav platební účet“. Napřed načti klienta og-mango-customer:mango-klient. Nespouštěj pro výklad pojmů billingu z dokumentace Mango."
---

# Mango — billing a platby

Odpověď na „proč“ u peněz zákazníka a zpráv, které mu Mango posílá — čtení; **zapisuje jen
přiřazení a odebrání zákazníka u platby a úpravu platebního účtu, vždy po potvrzení člověka**
(oddíl 5).
Předpisy, faktury, upomínky ani vymáhání tahle verze pluginu nemění. **Napřed
načti `og-mango-customer:mango-klient`** (whoami, lokace, osobní údaje). Co pojem billingu znamená
(DUZP, předpis, billing plán), vysvětlí dokumentace Mango; tady se čtou data konkrétního zákazníka.

**Práva:** faktury `INVOICES`, platby a platební účty `PAYMENTS`, interní daňové doklady
`TAX_DOCUMENTS`, upomínky a vymáhání `REMINDERS`, SIPO `SIPO`, služby a jejich historie `USERS`,
billing plány a katalog služeb `SERVICES`, odeslané a čekající zprávy zákazníkovi a fronta
e-faktur `CIBS_DOCUMENTS`, uzávěrky `ACCOUNTANCY`, nastavení automatiky vymáhání `DEBITS`,
předplacený kredit `UNICREDIT`, běhy generování faktur `PROCESS_PROGRESS`. Chybějící právo = díl rozboru, který neuděláš — řekni ho
(klient, oddíl 5).

## Jak Mango peníze vede

Názvy a hodnoty podle UI a kódu Mango:

- **Interní daňový doklad (předpis)** je pohledávka — modul „Interní daňové doklady“, typy
  Služba (předpis služby), Opravný daňový doklad, Ruční, Záloha, Nedohledaná platba. **Platby se
  párují na předpisy**, ne na faktury. Předpis nese zůstatek `amount_saldo` (cena minus spárovaná
  platba; záporný = opravný doklad nebo přeplatek) a ve `ITD_VAR_SYMBOL` variabilní symbol
  faktury, do které byl vyfakturován (prázdný = dosud nevyfakturovaný). Pod jedním ID předpisu
  visí i jeho zálohy a opravné doklady (`ITD_ADVANCE_ID` > 0; `get_internal_tax_document` bere
  `advance_id`).
- **Faktura** je doklad vygenerovaný nad předpisy (jedna faktura pokryje víc předpisů); zůstatek
  nenese. Stav `status`: `A` aktivní, `S` stornovaná, `all` obojí; bez `status` jen aktivní.
- **Platba** má **druh** (`join_type`): `U` Mango (páruje se), `N` nedohledaná, `O` ostatní
  (do zpracování v Mango nepatří, nepáruje se), `S` SIPO, `C` zúčtované karetní transakce.
  **Spárovaná částka** je `PL_CACHE_ATTACHED`; **nespárovaná částka** = částka minus spárovaná
  (počítá se u druhu U a N). **Nepřiřazená platba** = platba bez zákazníka.
- **Saldo** na kartě zákazníka = celkový dluh / dluh po splatnosti, počítané z předpisů s DUZP do
  dneška. Vrátí ho `get_customer(id, with_saldo: true)` (oddíl 3).

**Pravidla výpisů:** faktury a interní daňové doklady chtějí zužující filtr (zákazník, rok,
datum, typ), platby zákazníka (`customer`), platební účet (`account`) nebo variabilní symbol
(`var_symbol`) — samotné období server odmítne (klient, oddíl 6). I tak umějí platby vypršet —
zuž období. Výpisy jdou od nejstarších; poslední faktury a platby dá `order: "ID:desc"`,
předpisy řadit nejdou. `date_from`/`date_to` filtrují u předpisů **DUZP**, u faktur datum
vystavení. Předpisy existují i do budoucna — období vymez oběma mezemi. Předpisy dál filtrují
`unpaid=true` (jen s kladným zůstatkem — záporný vynechá),
`overdue=true` (neuhrazené po splatnosti; záloha bez splatnosti do něj nepadne), `maturity_from`
a `maturity_to` (splatnost) a `min_saldo`; samy výpis nezúží — pošli je se zákazníkem nebo
obdobím. Platby filtrují `unassigned=true` (jen bez zákazníka — ten pošli s platebním účtem nebo
variabilním symbolem), `paired` (`false` = jen s částkou dosud nespárovanou s doklady, `true` = jen plně spárované;
sám výpis nezúží) a
`join_type` (druh platby); postup drží oddíl 5. Typ předpisu filtruje `type`: `SERVICE` Služba, `CREDIT_NOTE`
Opravný daňový doklad, `MANUAL` Ruční, `ADVANCE` Záloha, `NON_ATTACH` Nedohledaná platba; víc
hodnot čárkou vrátí jejich součet. **U výpisu s `type`
zkontroluj typ vrácených záznamů:** záznam jiného typu, nebo 0 záznamů tam, kde nějaké čekáš,
znamená, že filtr neplatí — ptej se po jednom typu.

## 1. Proč předpis v této výši

1. Předpisy: `list_internal_tax_documents(customer=, date_from=, date_to=)` →
   `get_internal_tax_document` (s `advance_id` u záloh a opravných dokladů).
2. Služba za předpisem: historie služeb (`list_customer_service_history(customer=)`)
   — aktivace, změny ceny, blokace v období; `get_service_definition` (cena, perioda).
3. Slevy: `list_customer_service_discounts`; billing plán `get_billing_plan(id)` (vrátí
   i vypnutý plán), přehled plánů `list_billing_plans`. **ID plánu služba ve výpisu nenese**: výchozí plán zákazníka nese jeho záznam (`get_customer`),
   plán konkrétní služby ověříš filtrem `list_customer_services(user=, ids=<služba>,
   billing_plan=<ID>)` — vrátí-li službu, je na tom plánu. ID plánu nehádej.
4. Řekni, co výši vysvětluje, a co ověřit nejde (historii přegenerování předpisu server nemá).

## 2. Proč faktura nevznikla

Předpisy období: s prázdným `ITD_VAR_SYMBOL` dosud nebyly vyfakturované. Faktury zákazníka
v období (`list_invoices`), stav služby z historie (blokovaná, nezapojená, ukončená). Ověř, zda
billing plán zákazníka generování faktur vůbec povoluje (`get_billing_plan`, ID podle oddílu 1,
krok 3). **Ověř uzávěrky:** `list_billing_closings(kind="charges", year=)` (`ACCOUNTANCY`)
— měsíční uzávěrka předpisů, `CONFIRMED` 0 nepotvrzená, `first_open_date` první den mimo
uzavřené období. Doklad s datem před `first_open_date` už Mango neopraví ani nestornuje.
Mango vygeneruje uzávěrku měsíce, jen je-li předchozí měsíc potvrzený a pro třídy služeb, které
nastavení lokace `VAR_PRICE_CLOSURE_CONTROL` jmenuje, existuje uzávěrka variabilních cen téhož
měsíce (`kind="variable_prices"`); odmítne ji i při nespárovaných platbách. Které třídy to jsou,
server nevydá — chybí-li uzávěrka variabilních cen, řekni, že může být podmínkou podle
nastavení lokace, a ověření doporuč v Mango. Chybějící nebo
nepotvrzená uzávěrka tak ukáže zaseknutý měsíční cyklus. Rozpis uzávěrky po zákaznících server
nevydá. Běhy generování faktur ukáže `list_background_jobs` (`PROCESS_PROGRESS`; hotové běhy
s oknem `from`–`to` nejvýš 31 dní) se stavem a kódem výsledku (záporný = chyba Mango) — zprávu
výsledku ani vstupy běhu nevrací, takže řekneš, zda generování proběhlo a jak skončilo, ne vždy
proč.

## 2a. Jde fakturu stornovat?

`validate_invoice_cancellation(id=<faktura>)` (`INVOICES`) spustí tutéž kontrolu jako dialog
storna v Mango a **nic nestornuje**: už stornovaná, e-faktura právě odesílaná nebo přijatá,
uzavřené období (oddíl 2), použitá zálohová faktura, vyfakturovaný poplatek za zaslání,
vystavený dobropis. `can_cancel` true / false s důvodem (`error_name`, `message`). Mango hlásí
jen **první** důvod — po jeho odstranění může přijít další; a odpověď platí pro okamžik dotazu
(samo storno kontroluje znovu). `assessable: false` znamená, že účtu chybí podrobné právo
Mango `INVOICE_LIST.STORNO` a nic se neověřilo — řekni to. Storno samo tahle verze pluginu
nevede; provede ho uživatel v Mango.

## 3. Saldo a dluh

**Napřed ověř, že jde o zákazníka:** `get_customer` (právo `USERS`) a pole `U_PROVIDER_TYPE` —
`DEFAULT_PROVIDER` nebo `PROVIDER` je účet poskytovatele, ne zákazník (`og-mango-customer:mango-zakaznik`,
oddíl 2). Dluh za něj nesestavuj, řekni to, a nese-li účet předpisy, uveď jen jejich počet
(`meta.total`). Chybí-li pole nebo právo `USERS`, dluh slož a řekni, že typ účtu ověřený není.

**Saldo vrátí server:** `get_customer(id, with_saldo: true)` — `debt_total` (dluh celkem),
`debt_overdue` (dluh po splatnosti) a `payments_unallocated` (platby zákazníka, které ještě nejsou
spárované s předpisy). Je to totéž
číslo jako Saldo na kartě zákazníka v Mango a uživateli ho řekni jako saldo k dnešku. Server ho
skládá ze zůstatků všech předpisů kromě záloh s DUZP do dneška, i ze záporných (přeplatek
předpis sníží); zálohy v něm nejsou.

**Z čeho se skládá** — na dotaz, nebo když saldo vysvětluješ (vymáhání, upomínka, saldo jiné,
než uživatel čeká) — rozlož ho z předpisů níž. **Nevrátí-li `get_customer` pole salda** (starší server, chybějící právo), slož dluh z týchž
předpisů sám a výsledek označ jako odhad (poslední odstavec oddílu).

**Rozklad z předpisů — jen z ohraničeného období:** neuhrazené předpisy typu Služba, Opravný
daňový doklad a Ruční s DUZP za posledních 24 měsíců do dneška —
`list_internal_tax_documents(customer=, type=SERVICE,CREDIT_NOTE,MANUAL, date_from=<dnes před 24
měsíci>, date_to=<dnes>, unpaid=true, per_page=100)`, stránkuj do `meta.total` — a sečti
`amount_saldo`. Jiné období jen na pokyn uživatele; řekni, které platí. Rozdíl proti saldu
serveru řekni a ukaž, co ho vysvětluje: neuhrazené předpisy starší než okno, předpisy se
záporným zůstatkem — i starší než okno (`list_internal_tax_documents(customer=,
type=SERVICE,CREDIT_NOTE,MANUAL, date_to=<dnes>, min_saldo=-100000)`, záporné `amount_saldo`) —
a nedohledané platby (odrážka „Historické“; zda je server do salda počítá, ověřené není — řekni
to). Zálohy v saldu serveru nejsou. Nesedí-li součet ani pak, řekni, že rozdíl vysvětlený není.

- **Dluh po splatnosti** vyber z téhož výpisu (`ITD_MATURITY` před dneškem). Samostatné
  `overdue=true` okno ani typ nenese — volej ho jen se stejnými `type`, `date_from` a `date_to`,
  jinak vyjde dluh po splatnosti vyšší než celkový.
- **Historické, neskládané do dluhu** — vykaž zvlášť počtem a součtem: zálohy a nedohledané
  platby s nenulovým zůstatkem (`list_internal_tax_documents(customer=, type=ADVANCE,NON_ATTACH)`,
  bez data a bez `unpaid` — zůstatek nedohledané platby může být záporný; do odhadu z předpisů
  je nepočítáš a zda je počítá saldo serveru, ověřené není) a neuhrazené předpisy starší než okno (`list_internal_tax_documents(customer=,
  type=SERVICE,CREDIT_NOTE,MANUAL, date_to=<den před oknem>, unpaid=true)`). Nad 300 záznamů
  jen počet z `meta.total` a řekni, že součet nesestavuješ.
- **Faktury nepřičítej** — pokrývají tytéž předpisy a dluh by se započítal dvakrát.
- **Dluh je hrubý:** přeplatky a opravné doklady se záporným zůstatkem `unpaid=true` nevrátí
  a od dluhu je neodečítej. Vypiš je vždy — předpisy okna bez `unpaid`, záporné `amount_saldo` —
  a uveď je vedle dluhu zvlášť.

Dluh složený z předpisů (bez salda ze serveru) označ jako **odhad z předpisů Mango k datu**, ne
saldo ze serveru ani z karty zákazníka, a řekni okno i to, co do dluhu nepadlo.

## 4. Vymáhání, upomínky, blokace kvůli dluhu

- Vymáhání: `list_debt_recovery_processes(customer=, state=)` → `get_debt_recovery_process`
  (nic navíc proti výpisu). Stavy `state`: `REMINDER_GEN` / `REMINDER_EXP` / `REMINDER_ACK` =
  generována / expedována / potvrzena N. upomínka (N je `DR_ORDER`), `IN_PROGRESS` probíhají
  procesy, `BLOCKED` služby zablokovány, `CANCELED` **služby ukončeny** (ne zrušené vymáhání),
  `EXTERNAL` externí vymáhání, `SUSPENDED` vymáhání přerušeno. **Probíhající vymáhání má prázdné
  `DR_END`** — ukončené si drží poslední stav, takže `state=BLOCKED` vrátí i dávno skončená.
  Avízo (odklad) poznáš z `DR_SUSPENDED_TO` ≥ dnes, ne ze stavu. Neznámá hodnota `state` vrátí
  0 záznamů, ne chybu.
- Upomínky: `list_reminders(customer=)` (nebo `debt_recovery=` pro upomínky jednoho vymáhání)
  → `get_reminder`; položky upomínky jsou předpisy (`RB_ITD_ID`), výpis je nese i s aktuálním
  `amount_saldo` (`RB_PAID` je stav v den vystavení). Do každé další upomínky vstupují všechny
  neuhrazené pohledávky po splatnosti. Dávky upomínek `list_reminder_batches(date_from=)`.
  **Parametr `order` neřadí, ale filtruje pořadí upomínky** — `order=1` jsou první upomínky;
  řadit upomínky nejde.
- **Nastavení automatiky vymáhání** lokace `get_debt_recovery_settings` (`DEBITS`): kdy a komu
  se upomínky generují (dny v měsíci, minimální dluh a dny po splatnosti, způsob doručení
  n-té upomínky), kdy se služby blokují, odblokují a ukončují (stav vymáhání, který krok
  spustí), vynechané skupiny zákazníků. Na otázku „proč zákazník nedostal upomínku / proč mu
  nezablokovali službu“ porovnej nastavení s jeho dluhem a stavem vymáhání. Skupiny automatiky
  nesou jen vlastní hodnoty lokace a automatika Mango globální hodnoty ignoruje, takže skupina
  nenastavená v lokaci neběží; oddíl `general` čte hodnoty i s náhradou z partnera a globálními.
  Klíče `EMAILS` nesou e-mailové adresy zaměstnanců — vypiš je jen na výslovný pokyn v session,
  do výstupů mimo session nikdy (klient, oddíl 7).
- Blokace kvůli dluhu: historie služeb (blokace a její datum) proti vymáhání a upomínkám —
  historie služeb zákazníka s filtrem `debt_recovery=true` (jen záznamy z vymáhání) nebo
  `debt_recovery_id=<vymáhání>` (`list_customer_service_history(customer=, …)`,
  `og-mango-customer:mango-zakaznik`, oddíl 4). Podle
  dokumentace Mango se blokace z vymáhání po úhradě ruší sama a blokaci kvůli předplatnému nebo
  nepotvrzené smlouvě ve formuláři ručně zrušit nejde. Přes MCP server odmítne jen odblokování
  služby blokované kvůli nepotvrzené smlouvě; blokaci kvůli předplatnému neodliší — je-li to její
  důvod, řekni v otázce potvrzení, že ji formulář Mango ručně rušit nedovoluje. Ruční odblokování
  (zápis) vede `og-mango-customer:mango-sluzby` po potvrzení.

## 5. Nespárovaná a nepřiřazená platba

`list_payments` vždy se zákazníkem (`customer=`), platebním účtem (`account=`) nebo variabilním
symbolem (`var_symbol=`) — samotné období server odmítne — a s obdobím (`date_from=, date_to=`),
ať výpis nevyprší; podle potřeby `join_type=` (druh platby) → `get_payment`. **Platby bez
zákazníka** (`unassigned=true`) hledej nad platebním účtem (`list_payment_accounts`, pak
`account=`) nebo podle variabilního symbolu — zákazníkem je nenajdeš. Nespárovaná je platba
druhu U nebo N s nenulovou nespárovanou částkou (částka minus `PL_CACHE_ATTACHED`); kandidáty
zákazníka dá `paired=false` — z výsledku ponech druh U a N, druh O do párování nepatří. Porovnej
ji s neuhrazenými předpisy zákazníka. Strategii párování server
nevidí — řekni, co z dat plyne (jiný variabilní symbol, platba bez zákazníka, druh O mimo
párování).

**Importy bankovních výpisů** `list_bank_statement_imports(payment_account=<účet>)` nebo
`(import_id=)` (`PAYMENTS`): soubory výpisů nahrané do jednoho účtu, od nejnovějšího, se stavem
(waiting, running, done, failed), výsledkem (`result_message`: kladné číslo = importované
platby, záporné = důvod, třeba výpis už importovaný nebo nenavazující na poslední) a počty
duplicit a chyb. S `import_id` navíc kolik plateb toho souboru je přiřazených zákazníkovi a kolik
ne — platby samy dá `list_payments`. Platba, která v Mango chybí, se tak dohledá k výpisu,
který neprošel. Log automatického stahování z banky v databázi Mango není — ten server nevypíše.

**Zápisy u plateb — každý po otázce potvrzení** (klient, oddíl 8); právo Mango
`PAYMENT_ATTACH_USER`, u účtu `PAY_ACCOUNT.EDIT` (chybějící ohlásí server v `error_name`):

- **Přiřadit platbu zákazníkovi** — `attach_payment_customer(id, user_id)`: jen platbě bez
  zákazníka a jen aktivnímu zákazníkovi téže lokace; spárovat ji s konkrétními předpisy nechá
  na Mango. Server odmítne platbu už přiřazenou, ve špatném stavu, nebo z účtu poskytovatele,
  který k zákazníkovi nepatří. Otázka řekne platbu (ID, částka, datum, variabilní symbol)
  a zákazníka (ID) a že Mango platbu pak může spárovat s předpisy, ne nutně hned — **spárování může uhradit předpisy, a tím zrušit
  blokaci služeb z vymáhání nebo změnit stav vymáhání**: napřed ověř vymáhání zákazníka
  (oddíl 4) a v otázce to řekni. Nespárovaná platba po přiřazení (`PL_CACHE_ATTACHED` prázdné
  nebo 0) chybou není — řekni, že spárování zatím neproběhlo. `insert_fee` (poplatek za hotovostní
  platbu) jen na pokyn.
- **Odebrat zákazníka od platby** — `detach_payment_customer(id)`: platba se vrátí mezi
  nepřiřazené. Platbu, která je už spárovaná s doklady, server odmítne — řekni to předem, vidíš-li
  spárovanou částku (`PL_CACHE_ATTACHED` > 0).
- **Zablokovanou platbu** (příznak `PL_FLAG` = `B`) server nepřiřadí ani neodebere
  (`Payment.AttachUser.PaymentBlocked`, `Payment.DeattachUser.PaymentBlocked`) — vidíš-li příznak, řekni to předem a zápis nenabízej; blokaci platby ruší
  uživatel v Mango.
- **Upravit platební účet** (bankovní účet nebo pokladnu) — `update_payment_account(id, …)`:
  mění jen poslaná pole, nastavení EET nemění. Změna čísla účtu, formátu importu nebo
  automatického potvrzování platí pro import a párování plateb **všech zákazníků účtu** — řekni
  to v otázce; posílej jen pole, o kterých uživatel rozhodl.
- Po zápisu přečti platbu nebo účet zpět (`get_payment`, `get_payment_account`) a řekni, co
  v Mango je.
- **Bankovní údaje plátce, IBAN a jméno zákazníka z odpovědi neopisuj** — platbu popiš ID,
  částkou, datem a stavem. Platební účet je účet poskytovatele, ne údaj zákazníka: u jeho úpravy
  otázka řekne původní i novou hodnotu pole, které se mění (i číslo účtu nebo IBAN). Jméno
  zákazníka jen na výslovný pokyn v session (oddíl 7), do výstupů mimo session nikdy.

## 5a. Předplacený kredit a limit proměnné ceny

- **Kredit zákazníka** (uniCredit) `get_customer_credit(customer_id=)` (`UNICREDIT`; obchodník
  vidí jen své zákazníky): zůstatek, dostupná částka po rezervacích, rezervace pro konkrétní
  služby, stav (active, blocked, inactive), variabilní symbol pro dobití, poslední dobití
  a čerpání. Z kreditu se platí předplacené služby (billing plán PREPAID) a při vyčerpání může
  služba skončit zablokovaná. Historii kreditu a dárkové poukazy server nevrací.
- **Limit proměnné ceny služby** (typicky volání VoIP) `get_variable_price_limit(
  customer_service_id=)` (`USERS`): limit a odkud je (parametr služby, nebo definice), útrata od
  posledního vynulování (každý billingový měsíc), částka rezervovaná pro probíhající hovory,
  zbytek a `exhausted`. Vyčerpaný limit **službu neblokuje** — Mango jen odmítne další hovor
  VoIP (`enforcement: voip_call_refused`); stav „blokováno limitem“ Mango nevede. Na „zákazník
  nemůže volat“ proto ověř limit dřív, než budeš hledat blokaci.

## 6. Zákazníkovi nepřišla faktura nebo upomínka

Co Mango zákazníkovi poslalo a co ještě čeká, čtou dva výpisy (právo `CIBS_DOCUMENTS`); oba
chtějí zužující filtr zákazníka (`customer`), zdrojového dokladu (`document` s `doc_type`), nebo
`ids`:

1. **Odešla?** `list_message_log(customer=, document=)` — e-maily, SMS, tištěné dopisy a předání
   do externích systémů, se stavem doručení (`delivered_at`, `delivery_error`) a u e-mailu
   s předmětem; nejnovější první dá `order: "CD_ID:desc"`. Je-li tam, řekni kdy a jakým kanálem
   odešla a jestli se doručila, nebo s jakou chybou.
2. **Čeká?** Není-li v logu, `list_message_queue(customer=, document=)` — fronta zpráv čekajících
   na odeslání, od nejstarší: zpráva, která uvízla, je nahoře (porovnej `EQ_CREATED` s teď);
   `EQ_CONFIRMED` false znamená, že se dávka teprve vkládá a ještě se neposílá.
3. **Selhala?** `list_message_queue(status="failed", customer=)` — zprávy, jejichž odeslání
   selhalo, od nejnovější, s časem pokusu (`EQ_DONE`); důvod selhání Mango neukládá. Tady filtr
   dokladu nezužuje — použij zákazníka, nebo `ids`. Odmítne-li server filtr zákazníka (databáze
   lokace nemá index fronty podle zákazníka), řekni to.
4. Není-li zpráva nikde, Mango ji pro zákazníka nevytvořilo — prověř, zda faktura vznikla
   (oddíl 2) a jestli zákazník posílání dokladů e-mailem vůbec má (karta zákazníka v Mango).

Adresu příjemce, tělo zprávy ani jméno přiloženého souboru server nevrací — kam zpráva šla,
odtud nezjistíš; řekni to.

**Slovenské e-faktury** (Peppol) `list_einvoice_queue` (`CIBS_DOCUMENTS`): fronta odchozích
e-faktur, bez `state` jen pracovní fronta (čekající a ty, které chtějí pozornost), s `invoice`
nebo `ids` všechny stavy — stav, důvod, další pokus, počet pokusů a chyba poskytovatele
e-fakturace. Jen ve slovenských lokacích; jinde server odpoví `einvoicing: false` s vysvětlením
— česká fronta ani ISDOC tu není. Chybová zpráva (`EIO_ERROR_MSG`) může citovat jméno nebo DIČ
zákazníka (oddíl 7).

## 7. Osobní údaje

Doklady a upomínky nesou jméno a adresu zákazníka. **Výchozí výstup: ID dokladů, data, částky,
stavy, variabilní symboly.** Jména a adresy jen na výslovný pokyn v session (klient, oddíl 7); do Docu nebo zprávy jen anonymizovaně. Totéž platí pro chybovou
zprávu e-faktury (může citovat jméno nebo DIČ zákazníka). V lokaci s chráněnými
údaji může jméno zákazníka na dokladu, platbě či upomínce a poznámka k platbě přijít zamaskované
(`●●●●●●●●●●●●`) — je skryté, ne prázdné, a do zápisu (úprava platebního účtu) ho neopisuj
(klient, oddíl 7).
