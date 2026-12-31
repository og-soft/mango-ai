# Recepty pro práci s Mango

Reference skillu `mango-klient`. Čti ji, když potřebuješ procesy za období, čerpání času na
procesu, zápis odpracovaného času do time trackingu, nebo projekty zákazníka. Všechna pravidla `SKILL.md` klienta
platí dál — whoami napřed, `ct`, osobní údaje (oddíl 7), zápis jen po potvrzení (oddíl 8).

## 1. Procesy za období

Právo `MAINTENANCE`. Procesy jsou tikety, požadavky i projekty — Mango je nerozlišuje
nástrojem, ale typem a parametry.

1. `list_processes(created_from="<D1>", created_to="<D2>", brief=true, per_page=…, ct=…)`.
   - **Hranice dne:** holé datum v `created_to` bere celý ten den; s časem
     (`"<D2> 12:00:00"`) končí okno v tu chvíli. Výsledek ořízni podle `CREATION_TIME`, jde-li ti
     o přesnou hranici; duplicity proti dřívějšímu čtení odfiltruj podle ID procesu.
   - **`brief=true`** vynechá parametry a přílohy (popis procesu zůstane) — přehled za období
     se tak vejde do odpovědi; filtruješ-li produkt nebo oblast podle parametru (bod 2), čti
     parametry jen u procesů, které potřebuješ, přes `get_process`, nebo výpis bez `brief`
     po malých stránkách.
   - Napřed přečti `meta.total` (velikost okna) dotazem jen na počet (klient, oddíl 6), teprve
     pak stránkuj.
   - **Velká lokace: napřed spočítej probíhající (`in_progress=true`), celkový počet zkus jednou;
     vyprší-li, nezkoušej ho znovu.** Výpis, který zahrne
     dokončené procesy (bez filtru hlavního stavu, nebo `in_progress=false`), u velké lokace
     vyprší i nad jediným dnem; probíhající procesy odpoví hned i s obdobím. Menší okna proto nezkoušej dokola.
     Uživateli dej počet a přehled probíhajících procesů za období a řekni, že dokončené server
     u téhle lokace nespočítá — úplný přehled za období udělá v Mango (přehled procesů
     s filtrem data založení).
2. **Produkt nebo oblast filtruj na své straně** — serverový filtr podle produktu není;
   `type` je typ procesu (šablona), ne produkt. Produkt nebo oblast — a stejně tak požadovaný
   termín — nese, má-li je typ procesu, některý jeho parametr (v poli `params` položka
   s `MP_NAME`, popiskem `MPD_CAPTION` a u výběru ze seznamu textem hodnoty `MP_VALUE_TEXT`).
   Které parametry typ má a z jakého číselníku berou hodnoty, určuje konfigurace typu procesu
   v lokaci: vypíše ji `list_process_type_params(type_id)` (`og-mango-customer:mango-tikety`, oddíl 6).
   Jméno parametru a kód hodnoty si potvrď u uživatele — ne z paměti ani z jiné lokace.
   Parametr, který typ nemá, ani neplatný nebo zástupný kód jako filtr nepoužij — vrátí nulu,
   která vypadá jako prázdné období.
3. Úkoly u procesů: `list_process_jobs(process_ids="<id1>,<id2>")` přes `execute_tools`.
   Parametr se jmenuje **`process_ids`** (`process_id` server odmítne). Filtr data u úkolů nespoléhej (datum úkolu bývá prázdné).

**Objem:** jeden proces má s parametry a plným popisem kolem 9 000 znaků, s `brief=true` řádově
2 000 a víc podle délky popisu; týden jedné lokace snadno
přeroste, co kontext unese. Odpověď nečti celou do hlavního kontextu — sběr deleguj na
subagenta (vrátí výtah: ID, název, hlavní stav a krok jménem — `STATE_NAME`, `ML_MSS_NAME` —, datumy, odpovědný zdroj, parametry, podle kterých
filtruješ, a termín) nebo zpracuj uložený
soubor skriptem — soubor s odpovědí ulož jen do dočasného adresáře session (scratchpad), nikdy
do repa ani do výstupu, a po práci ho smaž (nese osobní údaje). Parametry nezahazuj celé: nesou
filtr produktu nebo oblasti a termín, má-li je typ procesu (bod 2). Pozici textu v `ML_CACHE_FULLNAME` neparsuj — v čase se mění.

**Plné texty procesů nesou osobní údaje** (jména, kontakty zadavatelů) — výtah stav na ID,
stavech, datech a typech (klient, oddíl 7).

## 2. Čerpání času na procesu

Práva `TIMETRACKING` (modul Evidence a plánování práce, v API time tracking) a `MAINTENANCE`
(proces). Plán a skutečnost:

1. **Plán** — práce procesu: `list_time_tracking_works(process_id=<id>, per_page=100)`
   → `TTW_NAME` (název práce) a **původní plán `TTW_MINUTES_PLANNED_ORIGIN`** (v minutách).
   Aktuální plán `TTW_MINUTES_PLANNED` jako plán neber: u dokončené práce ho Mango srovná
   s vykázaným časem — záměr Mango, ne vada —, takže srovnání plánu se skutečností by vyšlo vždy 100 %. Liší-li se
   u rozpracované práce aktuální od původního, řekni to jako přeplánování. **Objem práce**
   `TTW_REAL_MINUTES_PLANNED` je celkový odhad práce (odpracováno + „Zbývá k dokončení“, jak je
   člověk v Mango zadal): uveď ho vedle plánu jako objem — je-li odpracovaný čas větší, uveď
   jako objem odpracovaný čas (tak ho Mango ukazuje jako „Reálný objem“) — a s ním „Zbývá
   k dokončení“ jako odhad = max(0, `TTW_REAL_MINUTES_PLANNED` − vykázaný čas z bodu 2), od
   pole, ne od reálného objemu. Číslo v Mango se může lišit: Mango vykázaný čas zaokrouhluje podle
   pravidla práce a u práce bez víceprací ho zastropuje aktuálním plánem — pracovalo-li se nad
   plán, i o hodiny; řekni to. U dokončené práce Mango objem přepíše na odpracovaný čas;
   zbývající práci u ní neuváděj (ukazuje-li ji Mango kladnou, je to rozdíl odpracovaného
   a vykázaného času, ne nedodělaná práce). Nevyplněný objem řekni a nedopočítávej. Že filtr procesu
   výsledek opravdu zúžil, ověř podle `meta.total` (bez filtru jsou to práce všech procesů
   a zákazníků). **Filtr `process_id` najde jen práce navázané přímo na proces** — práce navázané na
   úkol procesu mezi nimi nejsou (kód serveru); řekni, že plán i skutečnost můžou být neúplné.
2. **Skutečnost** — aktivity jedné práce: `list_time_tracking_activities(work_id=<TTW_ID>,
   per_page=100)` → součet `TTA_TIME_TOTAL_MINS` („Odpracováno“); jedno volání na práci.
   Fakturuje se **účtovaný čas** (`TTA_TIME_ACCOUNTED_MINS`, zaokrouhlený podle pravidla práce)
   — řekni, které z čísel uvádíš. **Prázdný účtovaný čas Mango
   nahrazuje odpracovaným:** vykázaný čas aktivity, ze kterého počítá zbývající práci i vícepráce,
   je účtovaný, a není-li vyplněný, odpracovaný. Prázdný účtovaný čas proto řekni jako nevyplněný
   s tím, že Mango počítá s odpracovaným, a nic nedopočítávej.
3. **Vždy `per_page=100` a kontrola `meta.total`** proti počtu řádků; jinak spočítáš useknutý
   součet, který vypadá správně.
4. **Nepotvrzené aktivity** (`TTA_APPROVED = 0`; v Mango „Potvrzení aktivit“) do součtu patří,
   ale řekni je zvlášť — číslo se ještě může změnit.
5. **Práce bez aktivit je legitimní stav** (položka se nedělala) — napiš „—“ a jednou větou proč.
6. Čísla platí k datu čtení: aktivity přibývají i později.

**Obal `execute_tools`:** aktivity a works nejsou v základní nabídce, takže přijdou v dávkovém
obalu `execute_tools`, ne jako holé `{data, meta}`: `results[].content[0].text` je JSON zabalený
do řetězce — rozbal ho podruhé. Při chybě jednoho volání má celá
dávka `ok:false`; volání po chybě znovu pošli zvlášť (klient, oddíl 5).

**Rozpad po lidech** (`TTA_L_ID`) do výstupu nepatří, nechce-li ho výslovně ten, kdo za hodnocení
odpovídá; hodnocení lidí není cílem čerpání.

## 3. Zápis odpracovaného času (Evidence a plánování práce)

Právo `TIMETRACKING`. Mango je fakturační systém — zápis je úkon s dopadem, ne kosmetika.
**Každý zápis až po potvrzení člověka** (klient, oddíl 8), nad souhrnem toho, co se zapíše;
v otázce řekni i to, že založení aktivity spustí webhook aktivity a na navázaném procesu může
spustit automatické akce podle pravidel workflow jeho typu — přečti je (`og-mango-customer:mango-tikety`,
oddíly 5 a 6) a jmenuj; nenajdeš-li je, řekni to. Zápis za jiného uživatele chce právo
`TIMETRACKING.EDIT_OTHERS_ACTIVITIES` — nedělej ho bez výslovného pokynu.

**Objekty.** Práce (`TTW`) je pojmenovaná položka, na kterou se čas vykazuje (seskupuje je
kategorie práce); aktivita (`TTA`) je jeden zapsaný úsek: datum, od–do, popis, zdroj (uživatel).
Práce nejsou osobní výkaz — na jednu práci zapisuje víc lidí a jsou viditelné v rámci CIBS
partnera (právní subjekt, pod který patří lokace), ne jedné lokace (názvy piš věcně). U víc
lokací bez výchozí chce i time tracking `ct`.

**Najdi práci, nezakládej naslepo:**
- Práce procesu: `list_time_tracking_works(process_id=<id>)`; u nalezené práce **ověř, že nese
  ten proces** — název práce bývá obecný („Implementace“) a stejně pojmenovaná práce může patřit
  jinému procesu. Hledání `search` prohledává jen název práce.
- Zákaznická práce se vede na zákazníka (`customer_id`) — vezmi tu aktivní.
- Stav práce (`state`): `ACTIVE` aktivní, `CLOSED` ukončená (čeká na potvrzení zbylých
  aktivit), `FINISHED` dokončená. **Zapisuj jen do `ACTIVE`** — server stav nekontroluje
  a zápis přijme i do uzavřené. Filtr stavu rozlišuje velikost písmen; malými písmeny vrátí
  prázdný seznam bez chyby. `TTW_FINISH` je plánovaný termín dokončení, ne konec platnosti.
- **Na práci procesu zakládej jen tam, kde ji uživateli nabídne GUI Mango** — API zápis přijme
  i jinde; řiď se GUI. GUI ji nabídne, má-li uživatel na procesu naplánovaný úkol (`PLANNED`)
  přidělený jemu (`MJ_SERMAN_ID` = login z `whoami`) nebo skupině zdrojů, ve které je, a ten úkol
  nemá vlastní navázanou práci; práci navázanou na cizí úkol nenabízí. Úkoly zjistíš
  `list_process_jobs(process_ids=<proces>)` (ID porovnávej jako čísla — v úkolu bývají doplněné
  nulami). Bez takového úkolu na té práci existující aktivity jen uprav, nezakládej, nerozděluj
  ani nemaž.
- Chybí-li práce úplně, `create_time_tracking_work` ji založí — je to zápis viditelný celé firmě,
  navrhni ho a nech potvrdit.

**Zapiš aktivitu:** `create_time_tracking_activity(ttw_id, date, time_from, time_to, description)`.
- Operátora (`l_id`) vynech — doplní se přihlášený.
- **Časy vždy ve dvojici od–do** (`"HH:MM:SS"`). Aktivita jen s celkovým časem se v GUI zobrazí
  jako „od 0:00“ bez konce a lidé ji čtou jako vadná data; celkový čas použij, jen když uživatel
  výslovně chce objem bez okna, a řekni mu, jak se zobrazí.
- Popis nejvýš 255 znaků (u některých prací povinný).
- Časy jednoho dne se nesmějí překrývat (pro jednoho uživatele); zapisuj chronologicky.
- Budoucí datum server odmítne.
- **Parametr potvrzení (`approved`) nikdy nenastavuj** — potvrzení aktivit je úkon člověka
  a uzamkne uživateli všechny dny do posledního potvrzeného včetně: novou aktivitu s datem do
  toho dne server odmítne.
- **Potvrzenou aktivitu nikdy neupravuj ani nemaž** — API to dovolí (i změnu `approved`),
  rozhraní Mango ne.

**Úprava:** `update_time_tracking_activity` je částečná. **Čas měň vždy oběma poli najednou** —
pošleš-li jen jedno, druhé se vynuluje a záznam je rozbitý natrvalo (náprava jen smazáním
a novým založením). Při přeskládání víc záznamů posouvej napřed ten, jehož cílové okno je volné.

**Po zápisu ověř — povinně:** `list_time_tracking_activities(date_from, date_to, worker_id=<ID
z whoami>)` — součty minut po pracích sedí s tím, co uživatel potvrdil, a žádný záznam nemá
`TTA_APPROVED = 1`. Výpis bez `worker_id` vrací řádky všech operátorů. Mazání
(`delete_time_tracking_activity`, pak `delete_time_tracking_work`) je bez stopy — a totéž může
udělat jiný uživatel s tvými koncepty; před navazujícím zápisem čti znovu.

## 4. Projekty zákazníka

Práva `MAINTENANCE` (procesy) a `USERS` (zákazník). Projekt v Mango není vlastní záznam ani
nutně vlastní typ procesu: bývá to proces, jehož druh nese parametr typu procesu (parametr
druhu s hodnotou „projekt“ vedle jiných druhů). **Který parametr a která hodnota projekt
značí, určuje konfigurace typu procesu v lokaci** — zjisti ji (`list_process_type_params(type_id)`,
`og-mango-customer:mango-tikety`, oddíl 6) a potvrď u uživatele. Nehádej z paměti ani z jiné lokace.

1. `whoami` (klient, oddíl 3) — práva a lokace.
2. Zákazníka najdi podle jména, které zadá uživatel: `list_customers(search="<jméno>")` → ID
   zákazníka. Víc shod nech vybrat uživatele; hromadné výpisy zákazníků nedělej.
3. Otevřené procesy zákazníka: `list_processes(customer_id=<ID>, in_progress="true")` — otevřený
   = probíhající (hlavní stav 2). Napřed přečti `meta.total` dotazem jen na počet (klient,
   oddíl 6), pak stránkuj po 10 procesech (parametry potřebuješ, takže `brief` nepomůže; i tak
   má stránka 75–105 kB a občas přeroste limit odpovědi) a kontroluj
   počet řádků proti `meta.total`. Nahlášené a potvrzené
   procesy (stav 1 a 4) tenhle filtr nevrátí; chce-li je uživatel taky, zkus jednou výpis bez
   filtru `in_progress` a vyřešené (stav 3) vyřaď sám — vyprší-li (velká lokace, §1), neopakuj
   ho a řekni, že nahlášené a potvrzené procesy server nevydal.
4. **Druh procesu server nefiltruje** — ponech na své straně řádky, jejichž `params` nese
   parametr druhu s hodnotou projektu (`MP_NAME` a `MP_VALUE` podle konfigurace výš), a spočítej je.
5. **Posouzení projektu** stav na polích procesu — název (`NAME`), priorita (`ML_PRIORITY`),
   založení (`CREATION_TIME`), SLA (`ML_SLA_TIME`), popis (`ML_DESC`: rozsah, odhad, rezerva) —
   a na parametrech, které typ procesu k posouzení nese (číslo zakázky, požadovaný termín,
   produkt).
   `get_process` jen tam, kde souhrn nestačí.

**Past velkého výstupu:** každý řádek výpisu nese plný popis a všechny parametry, takže i malá
stránka bývá velká a víc procesů snadno přeroste limit odpovědi — výsledek nástroje se pak uloží
do souboru. Soubor nečti do kontextu: v Claude Code ho zpracuj skriptem uloženým do souboru
(`.py`), ne `python3 -c` s apostrofy v řetězcích (rozbije shell a chyba vypadá jako chyba
shellu, ne Pythonu), nebo sběr deleguj na subagenta (§1, „Objem“); bez spouštění kódu čti po
malých stránkách a z každé si drž jen výtah (ID, název, stav, filtrovaný parametr). Soubor
s odpovědí patří jen do dočasného adresáře session a po práci ho smaž.

**Osobní údaje:** recept čte názvy a popisy procesů — bez nich posouzení nejde. Výstup zůstává
v session; mimo ni jen anonymizovaný (klient, oddíl 7).
