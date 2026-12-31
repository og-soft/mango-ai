---
name: mango-klient
description: "Obecný klient MCP serveru Mango (mcp/mango) pro zákazníky Mango — poskytovatele s vlastní lokací: připojení vlastním účtem v Mango v Claude i v ChatGPT, ověření účtu nástrojem whoami (práva modulů, povolené lokace), volba lokace argumentem ct u každého volání, hledání a spouštění nástrojů mimo základní nabídku (search_tools, execute_tools), katalog nástrojů podle domén, pasti serveru, pravidla pro osobní a přístupové údaje zákazníků a zápis jen po potvrzení člověka. Recepty: procesy za období, čerpání času na procesu, zápis záznamu práce do time trackingu, projekty zákazníka. Aktivuj při „Mango“, „MCP Mango“, „Mango MCP“, „připoj se k Mangu“, „co vidím v Mangu“, „najdi zákazníka v Mangu“, „Mango customer“ a vždy jako první krok postupů og-mango-customer. Nespouštěj pro kód Mango."
---

# Mango přes MCP — obecný klient

Mango (CRM, ERP a billing OG Soft, hlavně pro poskytovatele internetu) zpřístupňuje svá data
agentům jedním MCP serverem `mcp/mango`. Tenhle skill platí pro **každou** práci s ním — postupy
og-mango-customer (tikety, karta zákazníka, služby, billing, síť) na něm stojí a každý ho načítá
jako první krok. Pravidla tady mají přednost před tím, co by se dalo vyčíst z nástrojů.

## 1. Kde jsi: konektor a prostředí

Pracuješ se serverem `https://api.mango.cloud/mcp/mango` pod účtem uživatele v Mango. V Claude
ho připojuje tenhle plugin, v ChatGPT ho přidává správce pracovního prostoru (postup drží
`references/pripojeni.md`). Data jsou ostrá — zápis zasáhne skutečné zákazníky.

**Plugin je pro zákazníky Mango** — poskytovatele s vlastní lokací. Zaměstnanec OG Soft ho
k práci s daty zákazníků nepoužívá; pro něj platí interní pravidla, která tu nejsou.

## 2. Najdi nástroje

Hledej je **podle jména nástroje** (`whoami`, `search_tools`), ne podle předpony — předpona se
liší podle cesty připojení (v Claude Code např. `mcp__claude_ai_<jméno konektoru>__whoami`
u konektoru z claude.ai,
`mcp__mango__whoami` u vlastního připojení `claude mcp add`). V prostředí s odloženými
nástroji je najdi přes ToolSearch (dotaz `whoami mango`). Jsou-li připojená víc prostředí,
zeptej se, ve kterém pracovat, a nepřepínej mezi nimi potichu.

**Nástroje Mango nejsou?** Postup připojení drží `references/pripojeni.md` — přečti ho a řekni
uživateli, co má udělat. Data nedomýšlej.

## 3. Napřed whoami

Před první prací zavolej `whoami`. Vrací přihlášený login, **práva modulů**
(`MODULE_RIGHTS`), **povolené lokace** (`ALLOWED_CTS`: ID a název) a výchozí lokaci
(`CT`, `CT_NAME`; prázdná, když ji přihlášení nenese). Verzi serveru nevrací. Pole
`INTERNAL_LOGIN` říká jen, že login nepatří žádnému CIBS partnerovi; o právech nic neříká —
co účet smí, určují `MODULE_RIGHTS`.

**Řiď se právy, ne seznamem nástrojů.** Nástroj, na jehož právo účet nemá, server nevypíše,
nenajde ani nespustí. Právo `*` (super admin) znamená všechna práva modulů. Co účet uvidí a co mu chybí, řekni uživateli **předem** — „tohle s tvým
účtem nejde, chybí právo X“, ne pokus naslepo:

| Oblast | Právo modulu |
|---|---|
| zákazníci, kontakty, skupiny, smlouvy, služby zákazníka, jejich historie a slevy | `USERS` |
| změny služeb zákazníka, katalog služeb, definice slev, billing plány, účetní skupiny | `SERVICES` |
| zprávy a dokumenty odeslané zákazníkovi, fronta zpráv k odeslání | `CIBS_DOCUMENTS` |
| objednávky zákazníka a katalog zboží | `ORDERS` |
| číselníky (stavy a periody služeb, kategorie) | `CODELIST` |
| faktury · platby a platební účty · interní daňové doklady · SIPO · upomínky a vymáhání | `INVOICES` · `PAYMENTS` · `TAX_DOCUMENTS` · `SIPO` · `REMINDERS` |
| uzávěrky · nastavení vymáhání · kredit zákazníka (uniCredit) | `ACCOUNTANCY` · `DEBITS` · `UNICREDIT` |
| síť, zařízení, zákaznické jednotky, akce na zařízení | `NETWORK` |
| výpadky z dispečerské tabule · odezva v monitoringu · alerty a síťové události · IP rozsahy · relace RADIUS hotspotu | `DISPATCH_TABLE` · `MONITORING` · `NETEVENTS` · `IP_ADDRESS_MANAGEMENT` · `NODES_LIST` + záložka |
| provoz, čerpání a hovory zákazníka · hovory zákaznické linky · souhlasy a chráněné údaje | `USER_DETAIL` · `GSM_OVERVIEW` · `VOICE_OVERVIEW` (+ záložky) · `CC_MANAGEMENT` + záložka · `PROTECTED_DATA` |
| sklad · expedice · výroba | `WAREHOUSE_LIST` (+ volba `WAREHOUSE.SHOW`) · `TRANSPORT` · `ERP` + záložka |
| procesy (tikety) a úkoly u nich · kapacity řešitelů · time tracking · připomínky k zákazníkovi | `MAINTENANCE` · `MAINTENANCE_JOBS` · `TIMETRACKING` · `TASK_REMINDERS` |
| zápis konfigurace procesů · pravidla workflow | `MAINTENANCE_SETTING` · `MAINTENANCE_SETTING` + `WORKFLOW` |
| operátoři, role, práva · log přihlášení · úlohy na pozadí · webhooky · šablony · provozovny | `ADMINS` · `OPERATOR_STATISTICS` · `PROCESS_PROGRESS` · `WEBHOOKS` · `TEMPLATES` · `PREMISES` |

`TEMPLATES` je hodnota práva, kterou server v textech uvádí u textových šablon (v kódu serveru se
právo jmenuje `TEXT_TEMPLATES`).

Úplný seznam nástrojů s právem, druhem a nabídkou drží `references/katalog.md` — čti ho, když
hledáš nástroj mimo doménu svého postupu.

## 4. Lokace: `ct` u každého volání

**Lokace (CT)** — v Mango „obchodní lokace“ — je část dat Mango s vlastními zákazníky, sítí
a doklady (OG Soft, lokace poskytovatelů); patří pod **CIBS partnera** (právní subjekt).
MCP server jí v textech říká *installation*. Jeden účet může pracovat ve víc lokacích.
**Lokaci volí každé volání argumentem `ct`** (ID z `ALLOWED_CTS`); vazba přihlášení je jen
výchozí hodnota.

- Účet s jedinou lokací nebo s výchozí: `ct` smíš vynechat.
- Účet s víc lokacemi bez výchozí: **zeptej se, ve které lokaci pracovat** — volání bez
  `ct` nic neprovede a vrátí seznam lokací (useknutý na 30, celý dá `list_locations`; platí
  i pro time tracking). Nehádej.
- Dotaz přes víc lokací rozlož na víc volání a u výsledku vždy řekni, ze které lokace je.
  Několik nástrojů vrací i data mimo lokaci volání (partnera, celého systému, napříč lokacemi
  účtu) — vyjmenovává je `references/katalog.md`, oddíl Tvar volání nástrojů;
  u nich řekni, odkud data skutečně jsou.
- `whoami` a `list_locations` argument `ct` odmítnou (jakoukoli hodnotu).
- Parametr `cts` (výběr víc lokací) umějí jen výpisy přes všechny lokace: číselníky,
  webhooky a jejich historie, typy smluv, tarify, skupiny provozoven a jejich parametry,
  `list_locations`. Jinde `cts` celé volání odmítne. Pozor: `cts` vyřadí i záznamy platné
  globálně nebo pro CIBS partnera (číselníky, webhooky).

## 5. Základní nabídka a vyhledání

- **Základní nabídka** (`tools/list`): `whoami` a výpisy zákazníků, faktur, plateb, zařízení
  a procesů a stažení přílohy procesu (`get_process_attachment`) — podle práv účtu. Volají se
  přímo; `search_tools` je nevrací (katalog je vede s nabídkou `jádro`).
- **Ostatní nástroje** najde `search_tools` a spustí `execute_tools` (nejvýš 10 volání v jedné
  dávce). Nástroje základní nabídky přes `execute_tools` nejdou a naopak. `search_tools` vrací
  i úplné schéma vstupů — povinná pole a jména parametrů ber odtud, ne z paměti.
- **Nenajde-li `search_tools` nástroj, který postup jmenuje, ani dotazem na jeho přesné jméno**
  (a nejde o nástroj základní nabídky — ten hledej v seznamu nástrojů), rozliš příčinu podle
  `whoami`: **chybí-li účtu právo**, které postup (nebo
  `references/katalog.md`) u nástroje uvádí, **řekni které** („s tvým účtem to nejde, chybí
  právo X — přidělí ho správce Mango“); **má-li ho**, server ten nástroj nenabízí (starší verze
  serveru, nástroj tam ještě není) — řekni to tak. Obojí jinak než holé „nejde to“; úkon doporuč
  v Mango a náhradu jiným nástrojem nevymýšlej. Část nástrojů chce vedle práva modulu i právo
  záložky obrazovky (katalog, sloupec právo, třeba `NODES_LIST` + HOTSPOT u relací RADIUS) —
  chybí-li takový nástroj při právu modulu, řekni, že může chybět právo záložky. Totéž platí
  o volbě Mango, kterou katalog u práva uvádí (sklady `WAREHOUSE.SHOW`). Je-li u práva poznámka,
  že ho popis nástroje nejmenuje (připomínka k zákazníkovi), řekni, že účtu může chybět právo,
  nebo server nástroj nenabízí — a mezi tím nerozhoduj.
- **`search_tools` výsledky řadí, nefiltruje:** vrátí vždy nejvýš `limit` (do 50) nejlépe
  odpovídajících nástrojů, bez stránkování. Prázdný dotaz prochází katalog v jeho pořadí.
  **Celý katalog účtu** (třeba na otázku „co vidím v Mangu“) proto slož ze dvou i víc dotazů —
  prázdný dotaz s `limit` 50 a dotazy na domény, které v něm chybějí — a nástroje sjednoť podle
  jména; připočti základní nabídku. Odpovědi jsou velké (desítky kB) — vypiš z nich jen jména
  podle domén.
- **Dávka víc než zhruba čtyř výpisů** v `execute_tools` skončí vypršením času celé dávky —
  posílej výpisy po menších dávkách.
- **Obal `execute_tools`:** `{"ok": …, "results": [{"name", "content": [{"type": "text", "text":
  "<JSON jako řetězec>"}], "isError"}]}` — data každého volání jsou JSON zabalený do řetězce,
  parsuj ho podruhé.
- **Chyba jednoho volání dá `ok:false` za celou dávku.** Podle popisu serveru se běh na první
  chybě zastaví; výsledky volání před ní v odpovědi bývají. Posuzuj každé volání zvlášť a po
  chybě pošli znovu jen ta, která neproběhla — dávku jako celek neopakuj naslepo.

## 6. Odpovědi, chyby a pasti

- Výpis vrací `{data, meta}`; `per_page` je výchozí 15, nejvýš 100. **Bez `per_page=100`
  a kontroly `meta.total` dostaneš tiše useknutý seznam** — při `total` nad 100 stránkuj.
- **Jen počet:** stránka za koncem výpisu (`per_page=1`, `page` vysoko nad počtem, např. 100000)
  vrátí prázdná data a správné `meta.total` — počet zjistíš bez osobních údajů a bez obřích
  záznamů.
- **Chyba přichází jako výsledek s `isError` a jménem chyby (`error_name`), ne jako HTTP chyba.**
  Řekni ji doslova a nezkoušej totéž znovu. Chybějící právo i chybějící záznam vypadají stejně
  („nenalezeno“) — server záměrně nerozlišuje „neexistuje“ a „nesmíš vidět“.
- **Neznámý argument (i filtr) server odmítne** a nic neprovede; chyba vyjmenuje přijímané
  argumenty a u překlepu nabídne podobné jméno („did you mean …“). Čtení zopakuj s nabídnutým jménem, jen když mu
  schéma nástroje dává týž význam, jaký jsi chtěl; jinak, a u zápisu vždy (oddíl 8), řekni
  chybu uživateli. Jiné jméno nehádej.
- **Výpisy nesou řádky všech operátorů**, ne jen tvoje. Vlastní řádky poznáš podle operátora
  rovného ID z `whoami`; cizí řádky nečti jako vlastní práci ani omezení.
- **Výpisy nad velkými tabulkami chtějí zužující filtr** a bez něj server volání odmítne chybou,
  která povolené filtry vyjmenuje, dřív než cokoli spustí: faktury, interní daňové doklady,
  historie služeb zákazníka, historie vazeb zařízení a služeb, upomínky, dávky upomínek, položky
  SIPO, vymáhání a log i fronta zpráv zákazníkovi — které filtry zužují, říká popis nástroje (u základní nabídky jeho schéma
  v seznamu nástrojů, u ostatních `search_tools`). **Platby chtějí
  zákazníka (`customer`), platební účet (`account`) nebo variabilní symbol (`var_symbol`);
  samotné období nestačí** a slouží jen jako doplňkový filtr. Filtr, který popis označí „not
  a narrowing filter on its own“, sám nestačí.
- **I s filtrem umějí velké výpisy vypršet** (platby a úkoly procesů u větších stránek) —
  zuž období a začni malou stránkou. Procesy velké lokace vyprší i s obdobím, pokud výpis
  zahrne dokončené — tam pomůže jen `in_progress=true` (recepty §1, „Velká lokace“).
- **Objemné části jsou na vyžádání:** zařízení se vrací bez parametrů, dokud nepošleš
  `with_params: true`, služby zákazníka ve výpisu bez parametrů (`with_params`; detail
  `get_customer_service` je nese vždy) a operátoři a role bez práv, dokud nepošleš
  `with_rights: true`. Volbu
  pošli, jen když parametry nebo práva opravdu potřebuješ, a nad jedním záznamem — jeden záznam
  zařízení s parametry umí mít přes 2 MB a parametry nesou přístupové údaje (oddíl 7), role
  s právy stovky kB. **Procesy jsou opačně:** vracejí
  parametry a přílohy, dokud nepošleš `brief: true` — u přehledů mnoha procesů ho pošli (popis
  procesu zůstane) a `per_page` drž malé.
  **Nenese-li schéma `list_devices` volbu `with_params`, běží starší server, který parametry
  vrací vždy** — zařízení pak čti po jednom (`per_page=1`).
- **Řadit jde jen tam, kde popis nástroje parametr `order` nese** (faktury, platby, historie
  služeb zákazníka a další, které ho jmenují; tvar `"ID:desc"` dá nejnovější první, u objednávek
  `"O_ID:desc"`, u logu odeslaných zpráv `"CD_ID:desc"`); jiný výpis
  `order` odmítne chybou. U upomínek `order` neřadí, ale filtruje pořadí upomínky
  (`og-mango-customer:mango-billing`). Bez řazení jde každý výpis v pevném pořadí — „poslední“ ber přes
  `order`, nebo přes filtr data.
- **Data se mění pod rukama** — jiní uživatelé zapisují a mažou souběžně. Před úvahou o stavu,
  a hlavně před zápisem, přečti záznam znovu.
- ID se získá výpisem s filtrem, `get_*` pak čte jeden záznam podle ID.
- Časy v odpovědích bývají místní, ale některé nástroje vracejí UTC (`…Z`) — přepočti, než
  datum uživateli řekneš.
- Zápis, který server přijme, ještě nemusí uložit všechno, co jsi poslal (třeba
  poznámka služby) — **po zápisu záznam přečti zpět** a řekni, co v Mango skutečně je.

## 7. Osobní a přístupové údaje

Osobní údaje koncových zákazníků zůstávají v Mango; výstupy mimo rozhovor je nenesou.
Správcem osobních údajů svých zákazníků je tvoje firma (poskytovatel); agent je jen nepřenáší
tam, kam nepatří.
Platí:

- **Výchozí odpověď stojí jen na identifikátorech a neosobních atributech** — ID, stavy, typy,
  data, částky bez vazby na osobu. Osobní údaje, které nástroj vrátí sám (jméno, e-mail,
  telefon, adresa, IP adresa zařízení, text tiketu se jménem), v odpovědi **nereprodukuj**.
- **Osobní údaje čti a ukaž jen na výslovný pokyn uživatele** a jen v session — kde jde
  odpovědět bez nich, vol nástroj tak, aby je nevracel (filtr, jen počet).
- **Do výstupů mimo session** (Google Docs, komentáře, issues, Chat, mail, soubory) jdou osobní
  údaje **jen anonymizované, nebo vůbec** — i na pokyn.
- **Přístupové údaje a tajemství nevypisuj nikdy**, ani na pokyn, a nepiš je do souborů ani
  poznámek: hesla, PIN, kódy pro změnu hesla, přihlašovací údaje k zařízením, Wi-Fi a službám,
  konfiguraci zařízení, sdílené klíče, komunity SNMP, tokeny a adresy i podpisové klíče webhooků.
  - **Rozhoduje význam, ne seznam.** Naznačuje-li jméno pole nebo parametru přístup (heslo, `PASS`,
    `PASSWORD`, `PIN`, `SECRET`, `KEY`, `TOKEN`, `LOGIN`, `COMMUNITY`), prozradí-li to sama
    hodnota, nebo si nejsi jistý, ber ho jako přístupový údaj — i parametr, který si lokace
    založila sama. Login do Mango (uživatele, operátora, zákazníka, kontaktní osoby) jím
    není, platí pro něj pravidla osobních údajů.
  - Z takového pole převezmi nanejvýš to, že existuje, a řekni uživateli, že výpis nese přístupové
    údaje. Hodnotu má jen Mango, uživatel si ji tam otevře sám.
  - **Část přístupových údajů server skrývá, část ne.** Skrytý parametr přijde bez hodnoty a nese
    `VALUE_WITHHELD: true` — řekni, že je nastavený a server ho skrývá, ne že chybí. Volnou
    poznámku zákazníka server nevrací vůbec; o jejím obsahu ani o tom, zda je
    vyplněná, nic netvrď.
  - **Skrytou hodnotu nedopočítávej ani nehledej jinou cestou.**
  - **Co server neskryje, máš v kontextu, jakmile si o to řekneš.** Parametry zařízení
    (`with_params: true`) si proto vyžádej, jen když otázka bez nich odpovědět nejde, a po jednom
    zařízení (`per_page=1`); zákazníky čti s filtrem a jen ty, které otázka potřebuje.
- **Chráněné osobní údaje přijdou zamaskované, chybí-li účtu právo.** V lokaci, která má
  kategorie chráněných údajů, chrání Mango jméno, adresu, rodné číslo, datum narození,
  telefony, e-maily a bankovní spojení zákazníka, kontaktní osobu, příjemce objednávky,
  poznámku k platbě a jméno zákazníka na dokladech, platbách a upomínkách. Účet bez práva
  `PROTECTED_DATA.ACCESS` ke kategorii (v detailu `get_*` a v odpovědi zápisu `R`, ve výpisu
  `list_*` `RM`) dostane místo textu `●●●●●●●●●●●●` a místo čísla či data `null`; v názvu práce
  evidence času je zamaskovaná jen chráněná část (`●●●●●●●●`) a rozhodují kategorie lokace
  volání. Lokace bez kategorií nechrání nic. Rodné číslo, datum narození, IBAN a číslo účtu
  a celou ulici MCP nevydává vůbec (odrážka níž) — chybějí vždy, ne kvůli masce. Volný text (poznámky, historie, zprávy procesů) chráněný není —
  pravidla osobních údajů výš platí pro něj dál. Platí:
  - **Maska znamená skryto, ne prázdné.** U `●` řekni, že údaj server tvému účtu skrývá,
    protože chybí právo ke kategorii chráněných údajů — nikdy, že ho zákazník nemá. `null`
    skryté od nevyplněného neodliší a které pole lokace chrání, zpravidla nevíš (kategorie
    čte jen účet s právem `PROTECTED_DATA`); u `null` v poli z výčtu výš proto řekni, že údaj
    může být skrytý.
  - **Chráněné jméno nejde hledat:** `search` u `list_customers` chráněná jména vynechá, takže
    prázdný výsledek neznamená, že zákazník neexistuje — hledej podle ID, variabilního symbolu
    nebo zařízení (`og-mango-customer:mango-zakaznik`, oddíl 1). Filtr `phone` skončí bez práva chybou
    (server ji vede jako 403), ne prázdným výsledkem — výjimka z oddílu 6, kde se chybějící
    právo od chybějícího záznamu neodliší; chybu řekni uživateli doslova.
  - **Šablona textu** (`resolve_text_template`) chráněné jméno nevyplní a vrátí ho v seznamu
    nevyplněných s důvodem; řekni, které proměnné zůstaly prázdné a proč.
  - **Masku nikdy nezapisuj zpět** — do zápisu posílej jen pole, která měníš, nikdy hodnotu
    opsanou z výpisu s maskou (server zápis s maskou odmítne); telefon, který účet nesmí číst,
    hodnotou `null` nemaž (server to odmítne).
- **Interní poznámka zákazníka (`INTERNAL_NOTE`) a poznámka k faktuře (`U_INV_NOTE`) nesou
  osobní údaje** (např. e-mail) — platí pro ně pravidla osobních údajů výš.
- **Výstup zákazníků nese osobní údaje i bez kontaktů:** celé jméno, obec, PSČ, části adresy
  (`ADR2`, `ADR3`), IČO a DIČ — u fyzické osoby může DIČ nést rodné číslo. Kontaktní osoby vydává jen se jménem, loginem, pozicí a rolí (bez e-mailu a telefonu); procesy (popis `ML_DESC` vždy, i s kontakty), zařízení (název
  a `N_CACHE_NAME` se jménem zákazníka, `PUBLIC_IP`), doklady a upomínky vydává celé a **historie služeb**
  nese v textu události (`NOTE_TITLE`, `NOTE_BODY`) u změny údajů zákazníka rodné číslo, datum narození
  a adresu, u jiných událostí MAC adresu a telefon.
- **Osobní údaje nesou i data provozu:** čísla volajícího
  a volaného (čerpání GSM `list_usage_records`, hovory VoIP `list_call_records`, hovory
  zákaznické linky `list_calls`, `list_missed_calls`), IP a MAC adresy (relace RADIUS
  `list_radius_sessions`, provoz podle IP `list_customer_traffic`), souhlasy zákazníka se
  zpracováním údajů (`list_customer_consents`, `list_protected_data_categories` s `customer`),
  obsah příloh procesu (`get_process_attachment`) a jméno či DIČ zákazníka v chybě e-faktury.
  Platí pro ně pravidla výš: výchozí odpověď počty, součty a časy, čísla a adresy jen na
  výslovný pokyn. **Obsah síťových událostí zařízení** (`list_device_events`, syslog a trapy)
  může nést přístupové údaje — neopisuj ho. E-maily zaměstnanců v nastavení vymáhání
  (`get_debt_recovery_settings`) a údaje operátorů v logu přihlášení neopisuj do výstupů mimo
  session.
- **Server část polí zákazníka vynechává** — rodné číslo, IBAN a bankovní účet, datum narození
  a celou ulici podle svého popisu do odpovědí nástrojů zákazníků nepouští. Je to pojistka serveru,
  ne náhrada pravidel tohoto oddílu.

## 8. Zápis jen po potvrzení člověka

Číst smíš volně v rozsahu oddílu 7. **Před každým zápisovým nástrojem** (`create_*`, `update_*`,
`delete_*`, `set_*`, `block_*`, `unblock_*`, `connect_*`, `attach_*`, `detach_*`, `move_*`,
`activate_*`, `copy_*`, `send_*`, `press_*`) se zastav, záznam si přečti znovu a polož otázku:

<!-- text-pro-cloveka -->
> V Mango (lokace <název>) změním: <co a u kterého záznamu, s ID>.
> Proč: <důvod z rozhovoru>. Může to spustit automatické akce Mango: <jaké, např. SMS zákazníkovi při blokaci služby; nevím-li, napiš „nevím, které“>.
> Zkouška nanečisto neexistuje — změna platí hned. Můžu ji provést?
>
> 1. **Ano, proveď** — změna se zapíše do Mango.
> 2. **Ne, nic neměň** — záznam zůstane, jak je.
<!-- /text-pro-cloveka -->

Bez výslovného „ano“ nic nezapisuj. **Patří-li k jednomu úkonu víc zápisů, stačí jedna otázka, která
je vypíše všechny** (co a u kterého záznamu); „ano“ kryje jen vypsané zápisy — zápis navíc, jiná
hodnota nebo chyba uprostřed řady chce nové. Po zápisu záznam přečti zpět a řekni, co v Mango je. Vrátí-li
zápis `error_name`, řekni ho doslova, zastav se a neopakuj ho. Zvláštní opatrnost u mazání
a blokací.

## 9. Postupy a recepty

Postupy pluginu (každý načítá tenhle skill jako první krok):

- `og-mango-customer:mango-tikety` — tikety a procesy, historie, e-maily, chat a přílohy tiketu, fronta, SLA, přehled za období, čtení konfigurace typu procesu (kroky, přechody, automatické akce), volná kapacita řešitelů; zápis tiketů a úkolů včetně zahájení, předání, přechodu a dokončení tiketu, přílohy, zpráva do chatu a e-mail z tiketu se schváleným zněním, připomínka operátorovi;
- `og-mango-customer:mango-zakaznik` — karta zákazníka se službami a objednávkami, provoz, čerpání
  a hovory zákazníka, hovory zákaznické linky, souhlasy a retence (jen čtení);
- `og-mango-customer:mango-orders` — sklad, expedice a výroba; založení objednávky zboží a služeb,
  i se závislými službami (zápis);
- `og-mango-customer:mango-sluzby` — změny služeb zákazníka včetně ukončení, aktivace, změny tarifu,
  slev a přiřazení služby zařízení (zápis);
- `og-mango-customer:mango-billing` — diagnostika předpisů, faktur, uzávěrek, dluhu, vymáhání a plateb,
  kontrola storna, importy výpisů, kredit a limit proměnné ceny, e-faktury, odeslané a čekající
  zprávy zákazníkovi; přiřazení a odebrání zákazníka u platby a úprava platebního účtu (zápis);
- `og-mango-customer:mango-sit` — síť a zařízení, známé výpadky, monitoring, alerty a události
  zařízení, IP rozsahy; přepojení a odpojení zařízení (zápis).

Recepty pro práci napříč postupy drží `references/recepty.md` — čti ho, když potřebuješ
procesy za období, čerpání času na procesu, zápis odpracovaného času do time trackingu, nebo
projekty zákazníka.

Čeho server nemá nástroj (živé relace RADIUS a DHCP, nahrávky hovorů, zápis výpadku na
dispečerskou tabuli, zápis nastavení systému), řekni uživateli rovnou — nic za to nevymýšlej. Některé zápisy server má, ale tahle verze
pluginu je nevede — zápisy zákazníků (založení, úprava,
mazání), jejich kontaktních osob a parametrů, zápisy zařízení a jejich parametrů, číselníků,
webhooků a provozoven; doporuč je udělat v Mango, i když nástroj v katalogu najdeš. **Zápisy
operátorů, jejich úrovně, práv a rolí vede jen skill správy přístupů** — nemá-li ho tvůj plugin,
nevedeš je ani podle katalogu; doporuč je v Mango. **Totéž platí o zápisu konfigurace procesů**
(typy, kroky, přechody, parametry, tlačítka, SLA, skupiny řešitelů, pravidla workflow): vede ho jen
skill konfigurace procesů, bez něj ho doporuč v Mango (Nastavení procesů).
