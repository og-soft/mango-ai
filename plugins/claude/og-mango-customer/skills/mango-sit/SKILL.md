---
name: mango-sit
description: "Síť a zařízení v Mango přes MCP server: proč zákazník nemá internet (známý výpadek, odezva v monitoringu, alerty a události, cesta k nadřazeným zařízením), dopad výpadku na zákazníky a služby, zařízení podle třídy, IP rozsahy; po potvrzení člověka přepojení zařízení pod jiný uzel nebo port a odpojení od nadřazeného. Aktivuj při „zákazník nemá internet“, „výpadek uzlu / zařízení“, „je to známý výpadek“, „odpovídá zařízení“, „alerty“, „co visí pod uzlem“, „volné IP adresy“, „přepoj zařízení“, „odpoj zařízení“. Napřed načti klienta og-mango-customer:mango-klient. Živé relace RADIUS a DHCP server nezpřístupňuje — ty ověří uživatel v Mango."
---

# Mango — síť a zařízení

Síť poskytovatele, jak ji eviduje Mango (moduly Síť, Infrastruktura, koncová zařízení) —
čtení; **zapisuje jen přepojení a odpojení zařízení, vždy po potvrzení člověka** (oddíl 4).
**Napřed načti `og-mango-customer:mango-klient`** (whoami, lokace, osobní údaje).
**Práva:** `NETWORK` (zařízení, jejich historie se službami, jednotky zákazníků, akce na
zařízení), `DISPATCH_TABLE` (výpadky a poruchy z dispečerské tabule), `MONITORING` (odezva
zařízení), `NETEVENTS` (alerty a síťové události), `IP_ADDRESS_MANAGEMENT` (IP rozsahy),
`NODES_LIST` se záložkou HOTSPOT (relace RADIUS hotspotu).

**Co server ze stavu sítě čte a co ne**. Vedle evidence zařízení čte známé
výpadky a poruchy, odezvu zařízení v monitoringu, aktivní alerty a surové události zařízení
(trapy SNMP, syslog), akce, které Mango na zařízení naplánoval nebo provedl, IP rozsahy
a historické záznamy RADIUS hotspotu. **Živé relace RADIUS, přihlášení do sítě a DHCP server
nemá** — Mango je vede na svých síťových serverech mimo MCP server; ty ověří uživatel v Mango,
a řekni to. Poruchy evidované
jako procesy čti skillem `og-mango-customer:mango-tikety`. Chybí-li nástroj
v nabídce, rozliš příčinu podle klienta (oddíl 5): chybí-li účtu právo z výčtu výš, řekni které.

## Pojmy

- **Zařízení** — vše v evidenci sítě (Mango neříká „uzel“): nadřazené zařízení, podřízená
  zařízení. Každé zařízení má jedno nadřazené, evidence je strom.
- **Třída zařízení** — pole `N_TYPE` (např. `MIKROTIK`, `LINUX`, `NIC`); **typ zařízení** je
  model (`N_DEVICE_TYPE`, např. konkrétní router).
- **Role zařízení** — zákaznické (koncová zařízení zákazníka) nebo infrastruktura; přístupový
  bod je příznak AP u role, ne třída.
- **Koncové zařízení zákazníka** — zákazník typicky přebírá službu na zařízení třídy `NIC` pod
  svým CPE (zařízení u zákazníka).
- **Lokace** (`ct`, klient oddíl 4); zařízení se filtrují podle lokace (níž).
- **Stav zařízení** v modulu Síť znamená vazbu na služby (volné, přiřazené, bez služeb, se
  službami), ne provozní stav.

## ⚠ Velké záznamy a viditelnost

- **Zařízení se vrací bez parametrů**; `with_params: true` je přibalí — pak má jeden záznam
  infrastrukturního zařízení i přes 2 MB (desítky parametrů), modem zákazníka kolem 10 kB.
  Parametry si vyžádej jen u zařízení, u kterého je opravdu potřebuješ, po jednom. **`list_devices`
  s malým `per_page` a filtrem**; procházení stromu deleguj na subagenta, ať se odpovědi nevrší
  v hlavním kontextu. Výpis zařízení bez filtru končí vypršením času.
- **Viditelnost podle lokace:** zákaznická zařízení podle lokace zařízení, infrastruktura podle
  lokace v parametrech; infrastrukturu bez lokace vidí jen interní login. Zařízení jiné lokace
  se nevrátí (`get_device` dá „nenalezeno“). Konec cesty bez nadřazeného proto může znamenat
  „mimo viditelnost“, ne vrchol sítě, a přístupový bod obsluhuje i víc lokací.

## 1. Proč zákazník nemá internet

Stav sítě čti sám a do Mango posílej uživatele jen pro to, kam server nedosáhne (živá relace
RADIUS, přihlášení do sítě, DHCP).

1. Koncové zařízení zákazníka: `list_devices(service_ids="<ID aktivní služby zákazníka>")`,
   případně historie vazeb služba–zařízení (`list_device_service_history(customer=)`).
   `list_devices(user_id=<zákazník>)` jen u běžného zákazníka — na účtu samotného poskytovatele
   visí stovky zařízení včetně infrastruktury.
2. **Známý výpadek:** `list_outages(device=<koncové zařízení>, in_effect=true)` — výpadky
   a poruchy z dispečerské tabule, které zákazníka právě zasahují (`DISPATCH_TABLE`). Záznamy
   patří CIBS partnerovi, ne lokaci, a kryjí adresu (město, ulice, adresní bod, skupina adres),
   nebo celého partnera. Platný výpadek řekni hned, s očekávaným koncem (`DT_DATE_STOP`).
3. **Odezva v monitoringu:** `get_device_monitoring_status(device_id=<zařízení>)`
   (`MONITORING`) — `response_state` 0 odpovídá, 1 neodpovídá, 2 zařízení se nesleduje;
   `last_response` a zmeškané vzorky; ztlumené alerty (`alerting_muted`, i pro podřízená
   zařízení). Data jdou do Mango se zpožděním pár minut. Neodpovídá-li koncové zařízení, ověř
   tak i nadřazená zařízení po cestě (krok 5) — první odpovídající nahoře ukáže, kde se cesta
   láme. Pole `last_response` záznamu zařízení (`get_device`) Mango neudržuje, nečti ho.
   Chybí-li účtu `MONITORING`, nebo se zařízení nesleduje (2), řekni to a pokračuj krokem 4.
4. **Alerty a akce u koncového zařízení vždy, události jen u neodpovídajícího:** aktivní alerty
   `list_monitoring_alerts(device=<zařízení>)` (`NETEVENTS`; bez `state` jen CRITICAL
   a WARNING) a akce, které Mango na zařízení naplánoval (odeslání konfigurace, aktualizace
   RADIUS a omezení rychlosti, reset), `list_device_actions(device=)` (`NETWORK`): `state`
   waiting, running, failed ukáže neodeslanou nebo neúspěšnou konfiguraci; parametry akce server
   nevrací. Obojí čti dřív než parametry zařízení (krok 6). U zařízení, které neodpovídá, navíc
   surové události (trapy SNMP, syslog) `list_device_events(device=, from=)` za nejvýš 7 dní —
   obsah zprávy pošle zařízení samo a **může nést přístupové údaje**; převezmi z něj jen čas,
   druh a rozpoznanou událost, obsah neopisuj (oddíl 5).
5. Cesta nahoru: nadřazené zařízení vrátí `list_devices(child_id=<zařízení>, per_page=1)` —
   na parametrech nezávisí (pole `PARENT_NODE` záznamu ho nese také, bez `with_params` to ale
   ověřené není); opakuj až k nejvyššímu viditelnému infrastrukturnímu zařízení. Hlídej si
   navštívená zařízení (smyčka v evidenci nesmí zacyklit průchod) a strop hloubky.
6. Na cestě čti třídu a typ zařízení, roli a zda je zařízení zapojené pod nadřazené
   (`connection` prázdné = nezapojené). Čekající konfiguraci (`UPDATE_FLAG`,
   `NS_NEEDS_UPDATE`) a parametr **Stav služby** (`SERVICE_STATE`) — bez hodnoty 1 zařízení
   nedostane konfiguraci DHCP a RADIUS (kód Mango) — nese jen záznam s `with_params: true`:
   čti je u koncového zařízení zákazníka, jen když kroky 2–4 příčinu nevysvětlily, a u
   nadřazeného zařízení jen po jednom, když koncové nic nevysvětlí. Stav služby zákazníka (blokace kvůli dluhu!)
   ověř v historii služeb (`og-mango-customer:mango-zakaznik`, oddíl 4).
7. Řekni, co se zjistilo (známý výpadek, zařízení neodpovídá a odkud nahoru zase odpovídá,
   aktivní alert, neúspěšná akce, blokovaná služba, zařízení nezapojené pod nadřazené, Stav
   služby jiný než 1, neodeslaná konfigurace) a co odtud ověřit nejde (živá relace RADIUS,
   přihlášení do sítě, DHCP) — jen to pošli ověřit do Mango.

**Relace RADIUS hotspotu** `list_radius_sessions(service= nebo device=, from=)` (`NODES_LIST`
se záložkou HOTSPOT, okno nejvýš 7 dní) vrací jen historické záznamy hotspotu z databáze
Mango, ne živé relace — na otázku „je zákazník teď přihlášený“ neodpoví. IP a MAC adresy
v nich jsou osobní údaje (oddíl 5).

## 2. Dopad výpadku zařízení

Podřízená zařízení: `list_devices(parent_id=<zařízení>)` (jen o úroveň níž; počet z
`meta.total`; výpadek jednoho portu zúží `parent_interface_id=<ID rozhraní nadřazeného
zařízení>` — jen s ID, které zná uživatel z Mango, nehádej ho), rekurzivně (navštívená zařízení, strop) až ke koncovým zařízením; zákazníky dej
až u nich — `list_customers(device=<koncové zařízení>)`, nebo navázané služby z `get_device`.
**`list_customers(device=<zařízení>)` podstrom nedá:** vrací jen zákazníky navázané přímo na to
zařízení (u infrastrukturního typicky samotného poskytovatele).
Pod jedním zařízením bývají tisíce koncových zařízení — počet napřed z `meta.total` (stránka za
koncem, klient oddíl 6), a dopad počítej v každé lokaci z `whoami` zvlášť.

Podstrom jedním voláním server nemá. **V Mango ho dá filtr BranchID** (moduly Infrastruktura,
přehled zařízení, koncová zařízení) — u velkého zařízení ho doporuč uživateli místo stovek
volání; jinak řekni odhad počtu volání dopředu. Výsledek: počet zařízení, zákazníků a služeb,
lokace.

Je-li výpadek už zapsaný na dispečerské tabuli, řekne to `list_outages(device=<zařízení>,
in_effect=true)`, nebo výpis aktuálních výpadků `list_outages(in_effect=true)`; navázaný
hromadný proces nese pole `DT_ML_ID` (`og-mango-customer:mango-tikety`). Zda zařízení odpovídá a zda
má ztlumené alerty i pro podřízená zařízení, řekne `get_device_monitoring_status` (oddíl 1).
Nový výpadek na tabuli server nezapíše — zapíše ho operátor v Mango.

## 3. Zařízení podle třídy a IP rozsahy

`list_devices(kind=<třída zařízení>)` (pole `N_TYPE`, např. `MIKROTIK`, `NIC`). Přístupový bod
(AP) není třída, ale role — filtrem `kind` ho nenajdeš. Číselník parametrů zařízení
`list_device_param_definitions`.

**IP rozsahy** `list_ip_ranges` (`IP_ADDRESS_MANAGEMENT`, jen IPv4): podsítě a rozsahy lokace
se stromem rozsahů (`parent`), typem, využitím (`IS_UTILIZATION` — jak ho Mango naposled
spočítal, může být zastaralé) a stavem alertu; filtr `device` dá rozsahy definované na
zařízení. S `range` (jedno `IS_ID`) spočítá obsazené a volné adresy a vypíše volné (nejvýš
`free_limit`, výchozí 100, nejvýš 256) — obsazené adresy ani zákazníky za nimi nevrací.

## 4. Přepojení a odpojení zařízení

Oba úkony jdou **po otázce potvrzení** (klient, oddíl 8) a zasahují zákazníky pod zařízením —
v otázce řekni, kolik jich pod ním je (jména a adresy ne). U koncového nebo malého zařízení je
spočítej postupem oddílu 2; u velkého podstromu uveď jen počet přímo podřízených zařízení
(`meta.total`), řekni, že celkový počet zákazníků odtud nezjistíš a dá ho filtr BranchID
v Mango, a nezjištěný počet v otázce označ jako neznámý. Zařízení čti bez parametrů.

- **Přepojit pod jiné nadřazené zařízení nebo na jiný port** —
  `update_device_connection(id, parent_node, parent_interface, interface?)`. Port nového
  nadřazeného zařízení je ID jeho rozhraní (`interfaces` v `get_device` nadřazeného zařízení) —
  nehádej ho, nabídni ho z odpovědi nebo se zeptej. Zařízení už musí být zapojené pod nějaké
  nadřazené; nezapojené přes MCP zapojit nejde (jen při založení, které tahle verze nevede).
  Mango kontroluje povolené dvojice typů zařízení a rozhraní a limity portů — odmítnutí
  (`Network.Connection.Reconnect.Restricted`) řekni doslova a nabídni
  jiný port nebo nadřazené zařízení. Totéž nadřazené zařízení a port nic nezmění. **Otázka
  potvrzení řekne, že přepojení může zařízení přeřadit čítač** (pole `N_COUNTER_ID` — záznam,
  ke kterému Mango zařízení počítá; co v lokaci počítá, ví uživatel v Mango) a ten přes MCP zpět
  nevrátíš. Před zápisem si ho poznamenej.
- **Odpojit od nadřazeného zařízení** — `delete_device_connection(id)`: zařízení v evidenci
  zůstane, jen bez vazby nahoru. **Předem ověř**, že na zařízení není navázaná služba
  (navázané služby z `get_device` bez parametrů, nebo `list_customer_services(device=<zařízení>)`)
  a že pod ním nevisí jiné zařízení
  (`list_devices(parent_id=<zařízení>, per_page=1)`, počet z `meta.total`) — jinak server odpojení
  odmítne (u podřízených zařízení `Network.ConnectionCanDisconnect.IsParent`); řekni to dřív, než se zeptáš. **Odpojené zařízení už přes MCP znovu zapojit nejde** —
  řekni to v otázce potvrzení; zpátky ho zapojí jen operátor v Mango.
- Po zápisu přečti zařízení zpět bez `with_params`: nadřazené dá
  `list_devices(child_id=<zařízení>, per_page=1)`, port a vazbu nahoru `get_device` (u přepojení na jiný port téhož
  nadřazeného zařízení jen ona změnu ukáže) — a řekni, co v evidenci je, i jestli se změnil
  čítač (`N_COUNTER_ID` proti hodnotě před zápisem). Živý stav sítě (jestli zařízení
  opravdu běží) odtud neověříš — řekni to.

## 5. Osobní a přístupové údaje

Zařízení nesou adresu, polohu a IP adresu zákazníka — i v názvu zařízení, v `N_CACHE_NAME` (jméno
zákazníka) a v parametru `PUBLIC_IP`. **Výchozí výstup: ID, třída, role, vazby
na nadřazená zařízení a služby, počty** — adresy, GPS a IP jen na výslovný pokyn v session (klient, oddíl 7); do Docu nebo zprávy jen anonymizovaně.
Totéž platí pro IP adresu a MAC adresu klienta v relacích RADIUS a pro poznámky operátorů na
dispečerské tabuli (`DT_NOTE`, `DT_DEFECT`). **Obsah síťových událostí** (`list_device_events`,
syslog a trapy) poslalo zařízení samo a může nést přístupové údaje — z události převezmi čas,
druh a rozpoznanou událost, obsah neopisuj.

**Parametry zařízení (`params`) nesou přístupové údaje** — konfiguraci zařízení, přihlašovací
jména, hesla, klíče a komunity SNMP, i v parametrech, které si lokace založila sama. Část z nich
server skrývá (parametr zůstane s `VALUE_WITHHELD: true` — je nastavený, ne prázdný; hodnotu
nedohledávej jinudy), část ne (klient, oddíl 7).
Parametry proto čti, jen když otázka bez nich odpovědět
nejde, po jednom zařízení (`per_page=1`) a jen tak daleko, jak otázka potřebuje; koncové zařízení zákazníka hledej
přes jeho službu (`service_ids`), ne přes zákazníka, kvůli rozsahu výpisu. Dostane-li se
přístupový údaj do kontextu, nikam ho neopisuj a řekni uživateli, že výpis nesl přístupové údaje. **Z `params` převezmi jen jmenované neutrální parametry**
(`SERVICE_STATE`, `UPDATE_FLAG`, `NS_NEEDS_UPDATE` a podobné), nikdy celý výpis; přístupové
údaje nevypisuj nikdy, ani na pokyn, a nikam je neopisuj (klient, oddíl 7).

Přiřazení služby zařízení a její odebrání vede po potvrzení `og-mango-customer:mango-sluzby`. Zakládání,
úpravu a mazání zařízení a jeho parametrů server má, tahle verze pluginu je nevede.
