---
name: mango-sluzby
description: "Změny služeb zákazníka v Mango přes MCP server, vždy až po potvrzení člověka: zablokovat a odblokovat službu, potvrdit zapojení, nastavit parametr služby, změnit cenu a periodu, ukončit službu, aktivovat novou službu, přiřadit službu zařízení a odebrat ji z něj, změnit tarif, dát slevu na službu a založit slevovou kampaň. Aktivuj při „zablokuj službu“, „odblokuj službu“, „potvrď zapojení“, „změň parametr / cenu služby“, „ukonči / zruš službu“, „aktivuj službu“, „přiřaď službu k zařízení“, „změň tarif“, „převeď na jiný tarif“, „dej slevu“, „založ slevovou kampaň“. Napřed načti klienta og-mango-customer:mango-klient; přehled služeb zákazníka bez změny vede og-mango-customer:mango-zakaznik."
---

# Mango — změny služeb zákazníka

Zápis do **aktivních služeb** zákazníka. **Každá změna jen po potvrzení člověka** — změna služby
se zákazníka přímo dotkne (internet, televize, telefon, fakturace). **Napřed načti
`og-mango-customer:mango-klient`**: whoami, lokace (`ct`)
a otázka potvrzení (oddíl 8) platí odtud.

**Právo:** `SERVICES` (změny služeb, tarif, slevy), čtení služeb a historie `USERS`, přiřazení
služby zařízení `NETWORK`. Bez `SERVICES` účet zápisové nástroje služeb nevidí — řekni to,
nezkoušej; přiřadit a odebrat službu zařízení jde i bez něj (stačí `NETWORK`). Slevy chtějí navíc
práva Mango, která jmenuje popis nástroje (`SERVICES_DISCOUNTS_SD_LIST.INSERT` u definice slevy,
`USER_SAD_LIST.INSERT` u slevy na službě) — chybějící ohlásí server v `error_name`.

## Pojmy

Podle UI a kódu Mango:

- **Aktivní služba** (`customer_service_id`) je služba zákazníka; **definice služby** je
  položka katalogu. Stav aktivní služby: aktivní, zablokovaná, zrušená, nezapojená; přerušená
  služba je zablokovaná s příznakem přerušení.
- **Závislá služba** je navázaná na kmenovou službu zákazníka (přebírá od ní billing plán
  a periodu); blokace a odblokování kmenové služby zasáhnou i ji.
- **Zablokování služby** (od data) a **Obnovení služby po zablokování** (odblokování).
  **Přerušení** je jiná akce (`interrupt=1`, jiné právo). „Pozastavení“ se v Mango říká jen
  účtování.
- **Billing plán** určuje DUZP, splatnost, SIPO, inkaso a předplatné; **perioda** účtování
  (ID z `list_service_periods`, např. `month`, `cquarter`).
- **Datum aktivace**, **Platit od**, **Datum ukončení** (poslední den, kdy služba funguje)
  a **Platit do** (poslední zpoplatněný den).
- **Přechod služby** je v Mango změna tarifu (přechod na jinou definici služby, oddíl 5).
- **Definice slevy** (slevová kampaň v katalogu lokace) a **sleva na službě** (definice použitá
  na službu zákazníka, oddíl 6).

## 1. Než cokoli změníš

1. Najdi službu: `list_customer_services(user=<zákazník>)` (`og-mango-customer:mango-zakaznik`, oddíl 4).
   Nenajde-li `search_tools` výpis služeb (starší server), najdi službu a její stav v historii
   služeb (`list_customer_service_history`, filtr zákazníka nebo služby) — tuhle náhradu postup
   jmenuje, takže ji klient (oddíl 5) nezakazuje; krok 2 pak čte historii téže služby.
2. Přečti čerstvý stav služby (`list_customer_services(ids=<služba>)`, bez parametrů) —
   souběžně zapisují jiní. Závislé služby kmenové služby dá `base_service=<služba>`.
3. **Ověř schéma nástroje, který voláš:** `search_tools` vrací jeho vstupy. U ukončení,
   aktivace, blokace a odblokování navíc ověř schéma `delete_customer_service` (přiřazení
   a odebrání služby zařízení tuhle kontrolu nepotřebuje). Nese-li
   `delete_customer_service` pole `account_to`, běží server, pro který tenhle skill platí.
   Nenese-li ho, je server ve starší verzi:
   **ukončení ani aktivaci služby přes MCP nevedeš** a doporučíš je v Mango; u blokace
   a odblokování řekneš, že závislé služby se tam nezablokují ani neodblokují.
4. U blokace a odblokování zjisti důvod a stav vymáhání (`og-mango-customer:mango-billing`). Službu
   zablokovanou ve vymáhání odblokovat jde — v otázce potvrzení řekni, že odblokování může
   naúčtovat poplatek a vymáhání tím nekončí (dluh se řeší ve vymáhání).
5. Polož otázku potvrzení (klient, oddíl 8): lokace, služba (ID a název), co se
   změní a od kdy, a **automatické akce**, které změna může spustit: zprávu zákazníkovi, zásah
   v síti, přegenerování předpisů a opravné daňové doklady, **poplatek za odblokování** (ruční
   odblokování služby zablokované ve vymáhání), **smluvní pokutu** (blokace, ukončení), webhooky
   a workflow.

## 2. Úkony

| Úkon | Nástroj a parametry | Poznámka |
|---|---|---|
| zablokovat od data | `block_customer_service(id, date)` | **zablokuje i závislé služby** (jako formulář Mango) — řekni to v otázce potvrzení. `blocked_billing`: `0` = pozastavit účtování (cena 0; co s už vyfakturovaným obdobím, řídí `credit_create` — odstavec pod tabulkou), `1` = dál účtovat, nevyplněno = výchozí nastavení třídy služby — **zeptej se, které chce**; `interrupt=1` = přerušení místo zablokování. Blokace přes MCP je vždy ruční; pole `blocked_auto` neposílej (volání s ním server odmítne) |
| odblokovat (Obnovení služby po zablokování) | `unblock_customer_service(id)` | **odblokuje i závislé služby** — řekni to. `blocked_billing` pošli stejné, jaké použila blokace — nevíš-li ho (blokaci dělal někdo jiný), zeptej se uživatele, nehádej; `sn_id_list` = definice jednorázových služeb (např. poplatek za odblokování), které Mango při obnovení aktivuje — není to seznam služeb k odblokování. **Službu zablokovanou kvůli nepotvrzené smlouvě neodblokuješ** (`Services.Block.BlockedAutoError`; Mango ji odblokuje samo po potvrzení smlouvy) |
| potvrdit zapojení (Potvrzení zapojení) | `connect_customer_service` | služba ve stavu nezapojená; volitelně i do budoucna |
| nastavit parametr služby (rychlost, nastavení platformy) | `set_customer_service_param` | s platností od data |
| ukončit parametr služby | `delete_customer_service_param` | volitelně k datu |
| změnit cenu, billing plán, periodu | `update_customer_service(id, date, …)` | **`date` je povinné**; pošli jen to, co se mění: `price`, `bp_id` (z `list_billing_plans`), `period` (z `list_service_periods`). Změnu ceny může definice služby zakázat; změna v uzavřeném období platí až od dalšího, změna billing plánu v průběhu periody od další periody; závislá služba přebírá billing plán a periodu od kmenové. `note` je text události, kterou změna vytvoří — beze změny se neuloží nikam |
| ukončit službu | `delete_customer_service(id, date_end, account_to, cancel_reason, …)` | oddíl 3 |
| aktivovat novou službu | `create_customer_service(user_id, service_id, date_start, date_from, period, …)` | oddíl 4 |
| přiřadit službu zařízení · odebrat ji | `attach_customer_service_device(device_id, customer_service_id)` · `detach_customer_service_device(…)` | právo `NETWORK`; zařízení najdi skillem `og-mango-customer:mango-sit` (koncové zařízení přes službu, ne přes zákazníka). Přiřazení už přiřazené služby nic nezmění |
| změnit tarif (přechod služby) | `set_customer_service_tariff(id, service_definition, date, price, …)` | oddíl 5 |
| dát slevu na službu · založit definici slevy | `create_customer_service_discount(customer_service, discount_definition, type, value, …)` · `create_discount_definition(name, type, value, …)` | oddíl 6 |

Schéma vstupů vrátí `search_tools`; neznáš-li hodnotu (datum, ID definice), zeptej se. Chování
nástrojů v tabulce a v oddílech 3 a 4 (závislé služby, `blocked_billing` u odblokování,
odblokování po potvrzení smlouvy, délka poznámky, opakované přiřazení) říkají popisy nástrojů.

**`credit_create` u blokace** říká, co se stane s obdobím, které
je už vyfakturované, když blokace pozastaví účtování. Neposlaný parametr bere server jako `0`
— i v lokaci, kde Mango v UI opravný doklad vytváří samo. Výchozí hodnotu nehádej:
- **Účtuje-li se dál** (`blocked_billing=1`), nemá vliv — neposílej ho.
- **Nevyplněné `blocked_billing`** (výchozí nastavení třídy služby, které přes MCP nepřečteš)
  → postupuj jako u pozastaveného účtování níž; účtuje-li třída dál, `credit_create` nemá vliv.
- **Pozastavuje-li se účtování**, zjisti, zda je období od data blokace dál vyfakturované:
  předpis služby s vyplněným `ITD_VAR_SYMBOL` (`og-mango-customer:mango-billing`; i čtvrtletní a delší
  předplatné); nemá-li účet právo `TAX_DOCUMENTS`, zeptej se uživatele.
  - **Nevyfakturované** → neposílej. Výjimkou je období v uzávěrce předpisů služby, kterou
    přes MCP nepřečteš: tam by `1` vytvořil opravný daňový doklad i bez faktury — pošli ho,
    jen chce-li to uživatel.
  - **Vyfakturované a datum blokace v minulosti, nebo na období už opravný daňový doklad
    existuje** → pošli `1`: faktura zůstane a na blokovanou část vznikne opravný daňový doklad.
    S `0` by server blokaci odmítl (důvod `InvoiceError`, resp. `CreditNoteError` v textu chyby).
  - **Vyfakturované a datum dnes nebo v budoucnu** → v otázce potvrzení se zeptej, které chce:
    `1` = faktura zůstane, vznikne opravný daňový doklad; `0` = faktura se stornuje a vystaví
    znovu (server to odmítne, nemá-li účet právo přegenerovat faktury při blokaci, nebo jde-li
    o e-fakturovaný doklad).
- Pozastavení účtování s datem v období, které má lokace už daňově uzavřené (jiná věc než
  uzávěrka předpisů služby), server odmítne vždy (důvod `ClosureError`) — řekni to,
  `credit_create` na tom nic nezmění.
- **Odblokování** parametr `create_credit` nemá — server použije volbu z blokace.

**Chyby blokace a odblokování** přicházejí v obalu: `Services.Block.ServiceNoBlocked` (blokace
selhala u této služby), `Services.Block.ServiceDepNoBlocked` (u závislé služby),
`Services.UnBlock.ServiceNoUnBlocked`, resp. `Services.UnBlock.ServiceDepNoUnBlocked`
u odblokování. **Původní důvod** (`InvoiceError`, `CreditNoteError`, `ClosureError` a další)
**nese text chyby** — vyčti ho odtud, řekni ho uživateli doslova a u závislé služby řekni, které
se týká. Neopakuj volání jinými parametry bez souhlasu.

**Co čekat:**
- Blokace a odblokování vrátí jen větu o výsledku — co se stalo, ukáže historie služby (události
  blokace a odblokování).
- `list_service_definitions` nese u každé definice desítky parametrů (kolem 6 kB na řádek) —
  `per_page` 1–3 a filtr `search`.
- Datum platnosti parametru služby vrací server v UTC (`…T23:00:00Z` = půlnoc našeho času).

## 3. Ukončení služby

Ukončit jde jen **periodicky účtovanou službu** (jednorázovou server odmítne). Napřed ověř schéma
(oddíl 1, krok 3).

- **Datum ukončení (`date_end`) a „Platit do“ (`account_to`) nehádej — zeptej se.** Obvykle se
  rovnají; jiné „Platit do“ znamená, že zákazník platí kratší, nebo delší dobu, než služba běží.
- **Důvod ukončení (`cancel_reason`)** je klíč z číselníku `CANCEL_SRV_REASON` lokace. Nabídku
  důvodů dá `list_code_list_entries(category="CANCEL_SRV_REASON")` (právo `CODELIST`) — nabídni
  jen řádky své lokace a globální (výpis vrací i řádky jiných lokací účtu) a zeptej se
  uživatele, který platí. Má-li číselník aktivní položku, je důvod povinný. Bez práva
  `CODELIST` se zeptej na důvod uživatele (zná ho z Mango). Vrátí-li potvrzené ukončení chybu
  validace se seznamem povolených klíčů, ukaž je a postupuj jako po jiném odmítnutí (oddíl 7).
- **Co se zaúčtuje — rozhodne uživatel v otázce potvrzení, ty hodnoty nehádej:**
  - **smluvní pokuta** (`contract_penalty`, částka) — ukončení v době závazku ji může vyžadovat;
    bez služby pokuty nastavené v Mango ji server odmítne (`Services.Cancel.PenaltyServiceMissing`);
  - **opravný daňový doklad** (`create_credit_note=1`) za období vyfakturované po „Platit do“
    místo přegenerování faktur;
  - **vyrovnání zpětného ukončení** (`credit_create=1`) — jen když je „Platit do“ v minulosti;
    zeptej se, chce-li ho.
- `note` se uloží k události ukončení.
- **Odmítnutí** (minimální doba závazku, uzavřené období, omezení dat služby, neznámý důvod)
  přichází souhrnně jako `Services.Cancel.GenericError` — řekni chybu doslova a zeptej se, co
  změnit; data sám neposouvej.

Po ukončení přečti historii služby: událost ukončení a „Platit do“. Ukončená služba zůstává
v evidenci jako zrušená — přes MCP ji nesmažeš.

## 4. Aktivace nové služby

`create_customer_service(user_id, service_id, date_start, date_from, period, …)` — jen na
serveru, který prošel kontrolou schématu (oddíl 1, krok 3):
- **`period` je povinné** i u jednorázové služby (ID z `list_service_periods`); `date_start` je
  datum aktivace, `date_from` „Platit od“ — na obojí se zeptej.
- Definici služby (`service_id`) a její cenu najdi `list_service_definitions` (filtr `search`,
  malé `per_page`) a `get_service_definition`; cenu zákazníka (`price`) posílej jen na pokyn —
  jinak platí cena z katalogu.
- **Billing plán (`bp_id`)** posílej jen na pokyn uživatele; bez něj platí výchozí plán
  formuláře aktivace. Plán, který by formulář nenabídl (pevný plán služby, nebo plán povolený
  zákazníkovi pro partnera, lokaci a třídu služby), server odmítne. Nenabízí-li formulář
  zákazníkovi žádný plán (typicky nový zákazník bez výchozího billing plánu), server aktivaci
  odmítne i bez `bp_id` — řekni to a doporuč nastavit plán v Mango.
- **Služba, u které pravidla závislostí chtějí, aby operátor vybral závislé služby, se tudy
  aktivovat nedá** — server ji odmítne a odkáže na objednávku. Závislé služby, které Mango
  přidává samo, přidá i tady. Zeptej se:

<!-- text-pro-cloveka -->
> Službu <název> Mango takhle neaktivuje, protože k ní chce vybrat závislé služby. Jde ale
> objednat i s nimi. Jak dál?
>
> 1. **Založím objednávku služby se závislými službami, které vybereš** (doporučeno — jediná
>    cesta přes MCP) — objednávku ti před založením ukážu celou a založím ji až po tvém „ano“;
>    služba začne až dnem realizace objednávky, požadované datum aktivace ani „Platit od“
>    objednávka nepřevezme, a upravit ani stornovat ji přes MCP pak nejde.
> 2. **Nic nezakládám** — aktivaci dokončíš v Mango.
<!-- /text-pro-cloveka -->

  Zvolí-li uživatel objednávku, veď ji podle `og-mango-customer:mango-orders`.
- Po aktivaci přečti historii zákazníka: událost aktivace a ID nové aktivní služby.

**Tahle verze pluginu nevede:** přesun služby na jiné zařízení s možností vrácení a hromadné
změny. Řekni to.

## 5. Změna tarifu (přechod služby)

`set_customer_service_tariff(id, service_definition, date, price, …)` přesune službu na jinou
definici. **Mango službu neupraví: založí novou službu s novou definicí a původní ukončí den
před `date`**; zařízení, čítače, platby a závislé služby na novou přecházejí, ne nutně hned
(poslední odrážka oddílu). Odpověď nese novou
službu — **dál pracuj s jejím ID**. Nová služba vznikne **aktivní, i když byla původní
zablokovaná**. Původní dostane konec (`DATE_END`, „Platit do“
`ACCOUNT_TO`) den před `date`, ale její stav (`STATE`) se hned nezmění. Ukončení a nová aktivace přechod
nenahradí (nepřevedou závazek ani závislé služby). Volání není idempotentní — druhé by převedlo
už novou službu: po chybě nebo nejasném výsledku napřed přečti služby zákazníka, naslepo ho
neopakuj.

- **Zeptej se na:** cílovou definici (`list_service_definitions` s `search` a malým `per_page`;
  obvykle téže třídy služby), první den na novém tarifu (`date`) a **cenu (`price` — povinná,
  nepřebírá se)**: katalogovou ukáže `get_service_definition`, jinou pošli jen na pokyn.
- **Billing plán a periodu** (`billing_plan`, `period`) bez pokynu neposílej — převezmou se
  z původní služby. Nemá-li původní služba billing plán, Mango změnu odmítne
  (`Services.Transfer.ServiceCreationError`) — plán pak vybere uživatel.
- **Nižší cena:** vede-li lokace číselník důvodů snížení, chce Mango `lower_reason` (nabídka
  z `list_code_list_entries(category="LOWER_SRV_REASON")`, právo `CODELIST`); bez něj vrátí jen
  obecné `Services.Transfer.GenericError`. Je-li nová cena nižší, zeptej se na důvod předem.
- Některé lokace chtějí obchodníka (`salesman`), datum smlouvy (`agreement_date`) nebo obchodní
  kanál (`crm_channel`) — odmítne-li server změnu kvůli nim, zeptej se; hodnoty nedomýšlej.
- **Otázka potvrzení** (klient, oddíl 8) řekne: službu a nový tarif s cenou, první den na něm,
  že **vznikne nová služba s novým ID a původní skončí dnem před ním**, u zablokované služby že
  nová bude aktivní (blokaci pak nastav znovu, je-li třeba — oddíl 2), že zařízení na novou
  službu nemusí přejít hned, že se mohou přegenerovat faktury, a smluvní pokutu
  (`contract_penalty`) a opravný daňový doklad (`create_credit_note`) jen tehdy, pošleš-li je.
  Jestli služba běží v době závazku, výpis služeb spolehlivě neřekne — zeptej se uživatele, a je-li
  v závazku, zeptej se i na pokutu a opravný doklad. Minimální dobu závazku kontroluje Mango.
- Po změně přečti služby zákazníka: novou službu (ID, definice, stav) a u původní konec
  (`DATE_END`, `ACCOUNT_TO`) — její `STATE` zůstane do data změny původní, přechod se pozná
  podle konce; až služba skončí a výpis bez `state` ji vynechá, pošli `state` včetně `02`, nebo
  čti původní podle ID (`ids=`). Zařízení nové služby přečti `list_devices(service_ids=<nová,
  původní>)`: hned po zápisu se nová služba může navázat jen na část zařízení a ostatní zůstanou
  u původní — řekni to jako stav po zápisu, ne jako chybu.

## 6. Slevy

Platné slevy služby čte `list_customer_service_discounts(customer_service=)`, definice slev
`list_discount_definitions`. Smazat definici ani slevu na službě server neumí.

- **Sleva na službě:** `create_customer_service_discount(customer_service, discount_definition,
  type, value, start?, stop?)`. Definici vyber s uživatelem; `type` a `value` musí sedět na
  definici (jiný typ smí jen `definite` a `points`). **Typ „info“ (informativní) na službu dát
  nejde — nenabízej ho.** Bez `start` platí sleva od data, od kterého se služba účtuje, bez
  `stop` podle délky definice. Mango kontroluje třídu služby, data proti fakturaci a duplicity.
- **Otázka potvrzení** řekne, na kterou službu, o kolik, od kdy do kdy sleva platí, a že **zápis
  může přegenerovat faktury služby** (sleva do už vyfakturovaného období).
- **Novou definici slevy** (`create_discount_definition(name, type, value, …)`) zakládej jen na
  výslovný pokyn — je to katalog lokace, ne věc jednoho zákazníka; sama žádnou cenu nemění.
  **Omez ji na třídy (`service_classes`) nebo definice služeb (`service_definitions`)**, jinak ji
  žádná služba nevezme; ostatní volby (podmínka, délka, platnost, skupina) jen na pokyn. Otázka
  potvrzení řekne název, typ a hodnotu, na co je omezená a do kdy ji jde použít.
- Po zápisu přečti slevy zpět a řekni, co v Mango je.

## 7. Po změně

Přečti historii služby znovu (u vazby na zařízení historii zařízení a služeb,
`list_device_service_history(customer_service=)`) a řekni, jaká událost vznikla. Odmítne-li
server změnu (`error_name`), řekni chybu doslova a zastav se. Znovu ji pošli jen se změněnými
hodnotami, na které se uživatel ptal, a po nové otázce potvrzení nad nimi — naslepo ani jinými
parametry bez souhlasu ji neopakuj (týká se i odmítnutí v oddílech 2 a 3).

**Osobní údaje:** pro změnu služby stačí ID zákazníka a služby; jména a kontakty k ní nečti
(klient, oddíl 7).
