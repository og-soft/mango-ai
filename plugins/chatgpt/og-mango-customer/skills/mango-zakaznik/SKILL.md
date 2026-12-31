---
name: mango-zakaznik
description: "Karta zákazníka v Mango přes MCP server, jen čtení: zákazník, kontakty, skupiny, smlouvy, služby a historie z karty, slevy, objednávky, doklady a platby, zařízení a jednotky, datový provoz, čerpání a hovory, hovory na zákaznické lince, souhlasy a chráněné údaje — v rozsahu práv účtu a bez osobních údajů, pokud o ně uživatel výslovně nepožádá. Aktivuj při „karta zákazníka“, „customer card“, „smlouvy / faktury / platby / služby / objednávky / zařízení zákazníka“, „kdo je zákazník“, „kolik provolal“, „kolik dat stáhl“, „volal zákazník na linku“, „souhlasy zákazníka“. Napřed načti klienta og-mango-customer:mango-klient. Změny služeb vede og-mango-customer:mango-sluzby, založení objednávky og-mango-customer:mango-orders, rozbor dluhu og-mango-customer:mango-billing."
---

# Mango — karta zákazníka

Rychlý přehled o zákazníkovi pro support a provoz ISP — **jen čtení**. **Napřed načti
`og-mango-customer:mango-klient`**: whoami (co účet uvidí), volba lokace (`ct`) a osobní údaje platí
odtud. Každý díl karty potřebuje jiné právo; díl, na který účet právo nemá, vynech a řekni proč.

## 1. Najít zákazníka

`list_customers` (základní nabídka): `search`, ID (`ids`), stav (`active`), skupiny
(`groups_any`, `groups_all`), navázané zařízení (`device`). Pak `get_customer` podle ID
(`USER_ID`).

- **`search` hledá jen ve jménu, příjmení a názvu firmy** — ne v IČO, loginu, čísle smlouvy ani
  variabilním symbolu; podle adresy server nehledá. V lokaci s chráněnými údaji vynechá
  jména, která účet nesmí číst — prázdný výsledek pak neznamená, že zákazník neexistuje;
  hledej podle ID, variabilního symbolu nebo zařízení (klient, oddíl 7).
- **Podle telefonu hledá `list_customers(phone=)`** — shoda koncových číslic, aspoň 6; čísla
  samotná výsledek nevrací. Telefon je osobní údaj: hledej podle něj jen na výslovný pokyn
  uživatele a číslo nikam neopisuj (klient, oddíl 7). Chrání-li lokace telefony a účet k nim
  nemá právo, skončí filtr chybou přístupu — řekni to, ne že zákazník nebyl nalezen.
- **Číslo smlouvy (`AGR_NAME`) a variabilní symbol (`VAR_SYMBOL`) nese záznam zákazníka.**
  Zákazníka podle variabilního symbolu najdeš přes `list_payments(var_symbol=, date_from=,
  date_to=)`; podle čísla smlouvy ho dohledat nejde.
- Víc shod: vypiš ID s neosobními atributy a nech uživatele vybrat.

## 2. Stav, typ a údaje zákazníka

Názvy podle UI a kódu Mango:

- **Stav zákazníka** (`U_ACTIVE`): Aktivní (1), Neaktivní dočasně (0), Neaktivní trvale (-1 —
  nevratné, záznam už nejde měnit). **Filtr `active=false` vrátí jen dočasně neaktivní**, trvale
  neaktivní tiše vynechá. Počet trvale neaktivních = celek minus obě skupiny.
- **Typ zákazníka:** `S` Soukromá osoba, `F` Fyzická osoba (podnikatel s IČO), `P` Právnická
  osoba.
- **Účet poskytovatele** (`U_PROVIDER_TYPE`): `NONE` je zákazník; `DEFAULT_PROVIDER` je účet
  vlastníka lokace a `PROVIDER` další provozovatel v lokaci, pod kterým se vedou jeho zákazníci. **Účet poskytovatele není zákazník:**
  kartu nadepiš „účet poskytovatele“ (vlastník lokace, nebo další provozovatel), dluh za něj
  neskládej a jeho služby nevykládej jako služby zákazníka (ani k ukončení). Nese-li předpisy nebo
  historii služeb, řekni jejich počet (`meta.total`) — nic neschovávej, ať to nevypadá, že tam
  nic není.
- **Parametry zákazníka** (`params`) jsou časově rozlišené a výpis nese i neplatné záznamy:
  aktuální hodnota je ta s `UP_VALID_FROM` ≤ dnes a `UP_VALID_TO` prázdným nebo ≥ dnes. Lidský
  název parametru dá `list_customer_param_definitions` (`UP_NAME` je identifikátor).
- **Poznámky:** Poznámka k zobrazení (`USER_NOTE`), Interní poznámka (`INTERNAL_NOTE`),
  Poznámka k faktuře (`U_INV_NOTE`) — pravidla v oddílu 6.
- **Saldo** (celkový dluh / dluh po splatnosti z karty zákazníka) vrátí `get_customer(id,
  with_saldo: true)`: `debt_total`, `debt_overdue` a nespárované platby `payments_unallocated`.
  Z čeho se skládá a co s ním, vede `og-mango-customer:mango-billing`. U účtu poskytovatele saldo
  nečti a neuváděj.

## 3. Díly karty

| Díl | Nástroje | Právo |
|---|---|---|
| zákazník (typ, stav, parametry, číslo smlouvy, VS, saldo) | `get_customer` (`with_saldo: true` přidá saldo) | `USERS` |
| kontaktní osoby | `list_customer_contacts(customer=)`, `get_customer_contact` — server vrací jen jméno, login, pozici a role kontaktu (finance, technik…), e-mail a telefon ne | `USERS` |
| skupiny zákazníků | `list_customer_groups` (filtr zákazníka nemá; neaktivní skupiny skrývá), `get_customer_group` (vrací členy) — členství ověř `list_customers(ids=<zákazník>, groups_any=<skupina>)`; najde i virtuální skupiny | `USERS` |
| smluvní dokumenty | `list_agreements(customer=)`, `get_agreement`; typy a zda vyžadují potvrzení `list_agreement_types` | `USERS` |
| služby | `list_customer_services(user=)`, `get_customer_service`; události `list_customer_service_history(customer=)` nebo `(customer_service=)`; katalog `get_service_definition` | `USERS`, katalog `SERVICES` |
| slevové kampaně na službách | `list_customer_service_discounts(customer=)` | `USERS` |
| objednávky (zboží a služby) | `list_orders(customer=)`, `get_order` (položky) — bez příjemce, adres a poznámek; založení objednávky vede `og-mango-customer:mango-orders` | `ORDERS` |
| faktury · interní daňové doklady (předpisy) | `list_invoices(customer=, year= / date_from=)` · `list_internal_tax_documents(customer=, date_from=, date_to=)` | `INVOICES` · `TAX_DOCUMENTS` |
| platby | `list_payments(customer=, date_from=, date_to=)` | `PAYMENTS` |
| zařízení a jednotky (přípojná místa) | `list_devices(user_id=)`, `list_customer_units(customer=)` | `NETWORK` |
| datový provoz · čerpání GSM · hovory VoIP (oddíl 4a) | `list_customer_traffic(customer=, month=)` · `list_usage_records(kind=, customer=, from=)` · `list_call_records(customer=, from=)` | `USER_DETAIL` + `USER_DETAIL_DATA` · `GSM_OVERVIEW` + `GSM_OVERVIEW_<druh>` · `VOICE_OVERVIEW` + `VOICE_OVERVIEW_CALLS` |
| hovory a zmeškané hovory zákaznické linky (oddíl 4a) | `list_calls(customer=, from=)` · `list_missed_calls(customer=, from=)` | `CC_MANAGEMENT` + `CC_MANAGEMENT_CALLS_STATISTICS` |
| souhlasy, chráněné údaje, výmaz (oddíl 4b) | `list_customer_consents(customer=)` · `list_protected_data_categories` · `get_retention_settings` | `PROTECTED_DATA` (u souhlasů navíc `PROTECTED_DATA_PD_CONSENT`) |

Mimo `list_customers`, `list_invoices`, `list_payments` a `list_devices` jdou nástroje přes
`search_tools` a `execute_tools` (nejvýš zhruba čtyři výpisy v jedné dávce — klient, oddíl 5).
Schéma s ostatními filtry vrátí `search_tools`.

**Smluvní dokumenty:** smlouva je v Mango smluvní dokument, Platný, nebo Neplatný (zneplatněný,
důvod v `A_INVALID_NOTE`). **Nepotvrzený je jen dokument typu, který potvrzení vyžaduje**
(`AT_CONFIRM` u typu z `list_agreement_types`); prázdné potvrzení u jiného typu znamená
„nevyžaduje potvrzení“. Výpověď, ukončení ani výpovědní dobu Mango u smlouvy nevede; doba
určitá (závazek) patří ke službě.

**Slevové kampaně:** stav `SAD_STATUS` — `ACTIVE`, `WAITING`, `FINISHED`. Sleva s budoucím
`SAD_START` může nést `ACTIVE` už od založení, takže jestli
platí, nebo teprve začne, řekni podle `SAD_START` a `SAD_STOP`, ne podle stavu.

## 4. Služby: výpis a detail

**Aktuální služby zákazníka čte `list_customer_services(user=<zákazník>)` — vždy se zužujícím
filtrem** (zákazník `user`, služby `ids`, kmenová služba `base_service`, zařízení `device`;
lokace mívá tisíce služeb). Bez `state` výpis vynechá zrušené služby; vidět je dá
`state` (kódy `00` zablokovaná, `01` aktivní, `02` zrušená, `03` nezapojená, víc čárkou, např.
`"01,03"`). Slevy služeb výpis nese vždy, parametry služeb jen s `with_params: true`. Detail jedné
služby `get_customer_service(id)` vrací parametry, slevy a závislé služby vždy; závislé služby
kmenové služby dá i `list_customer_services(base_service=<služba>)`. Nenajde-li `search_tools`
výpis služeb (starší server), skládej aktuální služby z historie služeb (níž) a řekni, že jde
o odvozený stav.

Služba ve výpisu nese ID, definici (`SERVICE_ID`), cenu (`PRICE`), stav (`STATE`), začátek
a konec (`DATE_START`, `DATE_END`), období účtování („Platit od/do“ `ACCOUNT_FROM`,
`ACCOUNT_TO`), periodu (`SA_PERIOD`) a slevy (`discounts`); **billing plán služba nenese** — plán zákazníka čte `mango-billing`. Služba s vyplněným
`DATE_END` končí, i když `STATE` je ještě aktivní nebo zablokovaná (např. po změně tarifu) —
hlas ji jako končící k tomu dni.

- **Parametry služby čti, jen když je otázka potřebuje** — výpis bez `with_params` stačí na
  název, stav a cenu. Nevíš-li, co parametry nesou, podívej se napřed na jejich názvy v definici
  služby (`get_service_definition`); přihlašovací údaje služby nikam neopisuj (klient, oddíl 7).
- **Název a základní cenu z katalogu** dá `get_service_definition`; cena zákazníka je ve
  službě.

**Historie služeb** (události) zůstává pro otázku „kdy a co se stalo“: aktivace, změny ceny,
blokace, ukončení. `list_customer_service_history` chce **filtr zákazníka nebo služby** (bez něj
ho server odmítne). Historie míchá události zákazníka (`USER_SERVICE_ID` 0 — založení, výchozí
billing plán) s událostmi služeb; význam typu události (`EVENT_TYPE`) dá
`list_customer_service_event_types`. Den platnosti události je `CHANGE_TIME` (`TIME` je okamžik
zápisu); **událost s budoucím dnem platnosti je naplánovaná** (typicky ukončení) — hlas ji tak.
Historie jde od nejstarších; nejnovější zápisy první dá `order: "ID:desc"`, omezit ji jde typem
události `event_type`; naplánované ukončení zapsané před měsíci hledej filtrem služby, ne na
krátké stránce nejnovějších zápisů.
**Text události (`NOTE_TITLE` i `NOTE_BODY`) nese osobní údaje:** u změny údajů zákazníka
rodné číslo, datum narození a adresu, jinde MAC adresu a telefon. Do karty z něj nic nepřebírej;
z historie ber jen typ události, data a ID služby.
**Historie z karty zákazníka:** se `customer` vrací historie táž jako karta zákazníka v Mango
(„Historie zákazníka, produktů a služeb“) a jde zúžit jako tam — `selfcare=true` jen zápisy ze
samoobsluhy, `debt_recovery=true` jen zápisy z vymáhání, `debt_recovery_id=<vymáhání>` zápisy
jednoho vymáhání (samy výpis nezúží — vždy se zákazníkem nebo službou). Účet s podrobným
právem Mango `USER.FINDETAIL.HIDE` dostane cenu události (`PRICE`) prázdnou, jako na kartě (kromě typu události 51).

## 4a. Provoz, čerpání a hovory zákazníka

Každý výpis je za omezené okno
— **delší období rozděl na víc volání po oknech a sečti; mez řekni uživateli** („server dává
čerpání nejvýš za 31 dní, ptám se dvakrát“). **„Kolik provolal“** čti podle služeb zákazníka
(oddíl 4): GSM z čerpání (`kind=calls`), VoIP z vyúčtovaných hovorů; má-li obojí, nebo to nevíš,
zeptej se obou a řekni, ze kterého je který součet:

| Co | Nástroj | Okno a povinné | Právo |
|---|---|---|---|
| datový provoz služeb za měsíc (bajty z a do internetu; po službách, po službě a IP, po dnech `group=day`) | `list_customer_traffic(customer= / service=, month="RRRR-MM", group=)` | jeden kalendářní měsíc | `USER_DETAIL` + `USER_DETAIL_DATA` |
| čerpání GSM — hovory, SMS, data, ostatní poplatky a události operátora | `list_usage_records(kind=calls / sms / data / other, customer= / service=, from=, to=)` | nejvýš 31 dní, jeden `kind` na volání | `GSM_OVERVIEW` + `GSM_OVERVIEW_CALLS` / `_SMS` / `_DATA` / `_OTHER` |
| vyúčtované hovory VoIP | `list_call_records(customer= / service=, from=, to=)` | nejvýš 31 dní; probíhající hovory ne | `VOICE_OVERVIEW` + `VOICE_OVERVIEW_CALLS` |
| hovory zákaznické linky (call centrum) · zmeškané | `list_calls(customer= / operator=, from=, to=, resolution=)` · `list_missed_calls(customer= / operator=, from=, to=)` — `resolution` nebere | se zákazníkem nebo operátorem nejvýš 7 dní, přes celou lokaci 1 den; nahrávka nikdy | `CC_MANAGEMENT` + `CC_MANAGEMENT_CALLS_STATISTICS` |

- Ceny u čerpání a hovorů VoIP server vrací, jak je ukazuje obrazovka Mango — i účtu, kterému
  karta zákazníka ceny skrývá.
- Výpis zmeškaných hovorů nese jen nevyřízené zmeškané; zmeškaný hovor, který operátor označil
  za vyřízený, dá `list_calls(resolution="ABANDONED_CLEARED")`.
- **Čísla volajícího a volaného, číslo zákazníka na lince, poznámka operátora k hovoru a IP
  adresy jsou osobní údaje** — výchozí odpověď nese počty, délky, objemy a součty cen, ne čísla;
  čísla jen na výslovný pokyn v session (klient, oddíl 7).

## 4b. Souhlasy, chráněné údaje a výmaz

- **Souhlasy zákazníka** se zpracováním chráněných údajů `list_customer_consents(customer=)`
  (`PROTECTED_DATA` + `PROTECTED_DATA_PD_CONSENT`): souhlas za kategorii, udělený nebo odvolaný,
  kdy, jakým kanálem a kdo ho zapsal. Stav souhlasu je osobní údaj zákazníka (klient, oddíl 7).
- **Kategorie chráněných údajů** lokace `list_protected_data_categories` (`PROTECTED_DATA`):
  název, právní důvod, chráněné položky (jméno, adresa, e-maily, telefony, bankovní spojení);
  s `customer` navíc u každé kategorie, zda má zákazník platný souhlas. Vysvětlí, proč účet
  vidí místo údaje masku (klient, oddíl 7).
- **Nastavení výmazu** `get_retention_settings` (`PROTECTED_DATA`): po kolika dnech od které
  události se údaje kategorie mažou, automaticky nebo ručně, a zda se přístup k nim loguje.
  Automatický výmaz vynechá právnické osoby a zákazníky, které deaktivovat nejde (dluh,
  otevřené procesy).

## 5. Doklady a platby

Faktury, interní daňové doklady a platby **chtějí zužující filtr** (klient, oddíl 6) — u karty
zákazník (`customer`); u plateb samotné období nestačí. Výpisy jdou od
nejstarších; poslední faktury a platby dá `order: "ID:desc"`, interní daňové doklady řadit
nejdou — „poslední“ ber filtrem data. **Předpisy existují i do budoucna** — `date_from` bez
`date_to` vrátí i předpisy příštích měsíců; pro dosavadní stav dej `date_to` dnešek. Zůstatek
`amount_saldo` nesou předpisy a upomínky, faktury ne; dluh rozebírá `og-mango-customer:mango-billing`.
Platby i se zákazníkem umějí vypršet: zuž období.

## 6. Výstup: karta

Výchozí karta (bez osobních údajů):

- **zákazník:** ID, typ (česky), stav zákazníka (tři hodnoty), saldo (dluh celkem a po
  splatnosti, nespárované platby; u účtu poskytovatele ne), skupiny, počet kontaktních osob
  (bez jmen — počet ber z `meta.total` výpisu se stránkou za koncem, klient oddíl 6, ať se
  kontakty nenačtou); u účtu poskytovatele nadpis „účet poskytovatele“ a místo dílů o službách
  a dokladech jen počet předpisů a událostí historie služeb (oddíl 2);
- **smluvní dokumenty:** počet, platné / neplatné, nepotvrzené (jen u typu s potvrzením);
- **služby:** název služby, stav, od kdy, naplánovaná změna (z historie); slevové kampaně
  aktuální / nezačaté / ukončené;
- **objednávky:** počet, poslední s datem a stavem (`state`: přijatá, příprava, čeká na platbu,
  realizace, expedice, hotová, stornovaná) — nejnovější první dá `order: "O_ID:desc"`;
- **doklady a platby:** posledních N dokladů a plateb s částkou, datem, stavem a variabilním
  symbolem; u faktury Aktivní / Stornovaná, u předpisu splatnost a zůstatek, u platby druh;
- **zařízení a jednotky:** ID, třída, role — bez IP, adresy a konfigurace;
- **provoz, čerpání a hovory** jen na dotaz (oddíl 4a): součty a počty za řečené okno;
- na konci: **co chybí** (díl bez práva, data, která server nemá, údaje skryté maskou —
  `●`, u čísla a data `null` — nebo značkou `VALUE_WITHHELD`; uveď je jako skryté, ne
  prázdné; `USER_NOTE` server nevrací vůbec, klient, oddíl 7).

**Osobní údaje** — jména zákazníka a kontaktních osob, adresy, IP adresy zařízení, jména na
dokladech, Interní poznámka (`INTERNAL_NOTE`) a Poznámka k faktuře (`U_INV_NOTE`) — čti a ukaž
jen na výslovný pokyn uživatele a jen v session (klient, oddíl 7).
**Přístupové údaje zákazníka nevypisuj nikdy**, ani na pokyn (klient, oddíl 7).
Do Docu, issue nebo zprávy jde
karta jen anonymizovaná.
