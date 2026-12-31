---
name: mango-tikety
description: "Tikety a procesy v Mango přes MCP server: najít tiket, jeho stav, historii, e-maily, chat a přílohy, řešitele a úkoly, moje fronta, SLA, přehled procesů za období, konfigurace typu procesu, volná kapacita řešitelů; zápis jen po potvrzení člověka — založit, zahájit, předat, převést podle přechodů nebo dokončit tiket, úkoly u procesu, přílohy, zpráva do chatu, e-mail zákazníkovi se schváleným zněním, připomínka k zákazníkovi. Aktivuj při „tiket“, „ticket“, „proces v Mangu“, „stav reklamace“, „co mám dnes řešit“, „SLA“, „historie tiketu“, „přechod tiketu“, „konfigurace typu procesu“, „založ / dokonči / uzavři tiket“, „příloha tiketu“, „napiš do chatu tiketu“, „pošli zákazníkovi e-mail z tiketu“, „připomínka“, „volná kapacita technika“. Napřed načti klienta og-mango-customer:mango-klient. Nespouštěj pro tikety mimo Mango (GitLab issues, support schránka)."
---

# Mango — tikety a procesy

Tiket je v Mango **proces** (požadavek, porucha, reklamace, projekt); v zákaznickém portálu se
mu říká požadavek. Práce na něm se dělí do **úkolů** (UI „Pracovní úkoly“) se zdrojem — operátorem
nebo skupinou zdrojů, který úkol řeší — a termínem. **Napřed načti `og-mango-customer:mango-klient`** —
whoami, volba lokace (`ct`), osobní údaje a zápis po potvrzení platí odtud.

**Právo:** `MAINTENANCE` (procesy, úkoly i čtení konfigurace procesů), volná kapacita řešitelů
`MAINTENANCE_JOBS`, připomínky k zákazníkovi `TASK_REMINDERS`. Bez `MAINTENANCE` tikety nečteš —
řekni to uživateli. Server navíc skrývá jednotlivé procesy podle práv k jejich zobrazení, takže
„nenalezeno“ může znamenat i „nesmíš vidět“.

## 1. Stavy procesu — jak Mango proces vede

Proces má dvě vrstvy stavu:

- **Hlavní stav** (`STATE_ID`, jméno nese `STATE_NAME`), v pořadí, jak jde: `1` Nahlášeno,
  `4` Potvrzeno (přijatý nahlášený tiket), `2` Probíhá, `3` Vyřešeno (dokončený tiket; číselník
  `list_process_states`). Ve výpisu přichází jako řetězec s nulou
  (`"02"`), porovnávej číselně. Odložený (uspaný) proces má vyplněné `ML_WAKE_TIME`
  a hlavní stav si drží.
- **Krok procesu** (`ML_MSS_ID`, jméno nese `ML_MSS_NAME`; v UI „stav“) podle **typu procesu**:
  každý typ má jeden počáteční krok a jeden nebo víc koncových; mezi nimi vedou pojmenované
  **přechody**. Přechod do koncového kroku proces sám dokončí (hlavní stav 3). Kroky a přechody
  typu přečteš (oddíl 6).
- **Krok dostane proces až zahájením** — přidělením řešitele (`SERMAN_ID`). Do té doby je
  nahlášený (stav 1), `ML_MSS_ID` je prázdné, přechody ani dokončení na něm nejdou — to není
  vada. Zahájíš ho zápisem (oddíl 5).
- Uživateli říkej stav a krok **jménem** (`STATE_NAME`, `ML_MSS_NAME`), číslo jen vedle něj.

## 2. Najít tiket a jeho stav

- **Podle ID:** `get_process` (přes `execute_tools`) — tiket s parametry a přílohami; parametr nese
  popisek (`MPD_CAPTION`) a u výběru ze seznamu text zvolené hodnoty (`MP_VALUE_TEXT`; `null`, když
  ho server nedohledá — pak řekni kód).
- **Podle zákazníka, typu, kroku, řešitele nebo období:** `list_processes` (základní nabídka)
  s filtry `ids`, `customer_id`, `type` (typ procesu, ne produkt), `in_progress` (`"true"` jen
  probíhající; `"false"` všechno ostatní, i dokončené), `substate` (krok), `serman_id` (řešitel),
  `sg_id` (skupina řešitelů) a období založení `created_from` / `created_to` (holé datum
  v `created_to` bere celý den). Řazení `order` (`"CREATION_TIME:desc"`, `"ML_SLA_TIME:asc"`).
- **Přehled mnoha tiketů veď s `brief: true`** — vynechá parametry a přílohy, ne popis
  (`ML_DESC`, bývá dlouhý a nese osobní údaje). Detail jednoho tiketu pak `get_process`.
- **Stav** čti z řádku procesu: hlavní stav a krok (oddíl 1), priorita (`ML_PRIORITY`), SLA
  (`ML_SLA_ACT` — prázdný, `WARNING` a silnější — a čas `ML_SLA_TIME`), typ procesu
  (`ML_MTT_ID`), popis (`ML_DESC`), čas dokončení (`FINISH_TIME`); požadovaný termín a produkt,
  nese-li je typ procesu jako parametry (klient, recepty §1).
- **Kdo tiket řeší:** řádek procesu nese odpovědného řešitele (`SERMAN_ID`) a skupinu
  (`ML_SG_ID`); kdo na tiketu právě pracuje, říkají úkoly:
  `list_process_jobs(process_ids="<id>")` přes `execute_tools` (parametr je `process_ids` —
  `process_id` server odmítne). Zdroj úkolu nese `MJ_SERMAN_ID`, úkol skupiny má zdroj
  prázdný a vyplněnou skupinu; úkol nese i stopky (`stopwatch`: běží, pozastavené, zastavené
  a odpracované sekundy; `null`, když nikdy neběžely). Jméno řešitele dá `list_operators(ids=…)`
  (právo `ADMINS`; řádek nese vždy role a kontakty, kolem 10 kB na operátora — jen potřebná ID,
  kontakty do odpovědi nepřepisuj); účet vázaný na CIBS partnera nevidí interní řešitele provozovatele Mango,
  dokud nepošle `include_internal: "true"` (u `get_operator` `true`) — vrátí je jen s ID a jménem.
- **Historie tiketu** (kdo co kdy změnil, přechody, předání, poznámky, dokončené úkoly, stisk
  tlačítka, chyby automatických akcí): `list_process_history(process_id)` přes `execute_tools`,
  od nejnovějších; událost nese kód `MLN_EVENT`, české jméno `MLN_EVENT_NAME`, text `MLN_NOTE_TEXT`
  a autora. Zúžit jde `event` (např. `"STATE_CHANGE,NOTE"`) a obdobím. Poznámka k úkolu
  (`task_note`) je tu jako událost `NOTE` nebo uvnitř `JOB_DONE` / `JOB_CANCEL`.
- **E-maily a chat tiketu:** `list_process_messages(process_id)` — přijaté a odeslané e-maily
  a zprávy chatu (interní i se zákazníkem; zúžit `kind`, `internal`), text oříznutý na 10 000 znaků
  (`BODY_TRUNCATED`). SMS k procesu Mango neváže — tady nejsou, řekni to.
- **Přílohy tiketu:** jejich ID (`FA_ID`) nese `attachments` z `get_process`; celý soubor vrátí
  `get_process_attachment(process_id, attachment_id)` (základní nabídka; právo
  `MAINTENANCE_LIST.VIEW` k procesu): obrázek jako obrázek, textový soubor jako text, ostatní
  (PDF, Excel, Word) jako vložený soubor. Soubor nad strop serveru nebo s příliš velkou
  zakódovanou odpovědí server odmítne a strop i velikost řekne v chybě — soubor nikdy neořízne. Příloha nese osobní údaje
  zákazníka (oddíl 7) — obsah přílohy čti jen na výslovný pokyn uživatele.
- Navázané doklady, platby a vymáhání zákazníka → `og-mango-customer:mango-billing`; služby a karta
  zákazníka → `og-mango-customer:mango-zakaznik`.

## 3. Moje fronta a SLA

- **Moje fronta:** `list_processes(serman_id=<ID z whoami>, in_progress="true", order=…)` —
  probíhající tikety, jejichž řešitelem je přihlášený login; frontu skupiny dá `sg_id`. Na čem
  mám naplánovaný úkol i u cizího tiketu: `list_process_jobs(serman_id=<ID>, state="PLANNED")`
  (ověř podle `MJ_SERMAN_ID`, porovnávej jako čísla — v úkolu bývá doplněné nulami). **Filtr
  `l_id` u úkolů nepoužívej** — filtruje autora úkolu, ne řešitele.
- **Řazení podle SLA:** `order="ML_SLA_TIME:asc,ID:asc"` dá **tikety bez SLA první** (prázdný
  `ML_SLA_TIME`) — přeskoč je, nebo je uveď zvlášť. Pak priorita, pak
  blízkost termínu.
- **Tikety ohrožené SLA:** filtr stavu SLA server nemá — probíhající procesy (`in_progress`) zuž
  typem, zákazníkem, řešitelem nebo skupinou, čti s `brief: true` a SLA (`ML_SLA_ACT`,
  `ML_SLA_TIME`) vyhodnoť sám. Probíhajících bývají stovky: malé `per_page`, sběr deleguj na
  subagenta (klient, recepty §1, „Objem“). Jak SLA vzniká, říkají pravidla SLA typu (oddíl 6).

## 4. Statistika a přehled za období

Postup „procesy za období“ drží `og-mango-customer:mango-klient` → `references/recepty.md` §1 (hranice
dne, filtr produktu podle parametru typu procesu, objem). Agregace (podle typu, kroku, délky
řešení) skládáš sám ze stránkovaných výpisů s `brief: true`. **U velké lokace výpis s dokončenými
procesy vyprší i nad jediným dnem** — dělení období nepomůže; spočítej probíhající
(`in_progress="true"`) a řekni, že dokončené server nespočítá (recepty §1, „Velká lokace“).

## 5. Zápis — vždy po potvrzení (klient, oddíl 8)

**Než zápis navrhneš, přečti automatické akce, které by spustil** — pravidla workflow typu
(`list_workflow_rules(type_id=…)`; u přechodu `transition_id=…`; jen rozesílky `action="SEND_MAIL"`;
oddíl 6) — a v otázce potvrzení je jmenuj (rozeslání e-mailu, založení úkolu, nastavení
parametru, navazující proces). Výpis podle typu nezahrne pravidla bez vazby na typ (platí pro
všechny typy) — přidej výpis podle objektu (`object="maintenance_task"`, u úkolu
`"maintenance_jobs"`) a vezmi z něj pravidla bez spouštěče na typ. Spouštěče na parametry výpis
nevyhodnotí — vyhodnoť je sám, nebo akci uveď s výhradou „může“; v otázce řekni, že výčet je
podle pravidel workflow, ne zaručený. Adresy příjemců z pravidel (`ACTION_PARAMS`, `TO`) do odpovědi
nepřepisuj — řekni, komu jde zpráva rolí („řešiteli“, „zákazníkovi“, „na support“).
**Každé `create_process` a `update_process` rozešle notifikaci příjemcům, které nastavuje typ
procesu** (řešitel, skupina, případně zákazník), a každý `description` přidá poznámku do
historie a rozešle ji — řekni to v otázce potvrzení. Zápis není idempotentní: neopakuj ho naslepo.

| Úkon | Nástroj a parametry | Poznámka |
|---|---|---|
| založit tiket | `create_process(type_id, name, ml_desc, serman_id, …)` | typ ber z `list_process_types` (jen typy, se kterými účet smí zakládat; skrytý typ a typ vázaný na službu, technologii nebo zařízení server odmítne — nenabízej ho); parametry typu z `list_process_type_params` (`params` jako `[{name, value}]`); **popis patří do `ml_desc`** — `description` je poznámka do historie, která odejde notifikací, posílej ji jen vědomě; se `serman_id` vznikne tiket rovnou zahájený (stav 2 s počátečním krokem), bez něj nahlášený |
| — varování `JOB_REQUIRED` | `create_process_job(process_id, serman_id, planning_policy)` | počáteční krok chce naplánovaný úkol a proces žádný nemá — **navrhni založení úkolu hned** (vlastní potvrzení) |
| zahájit tiket (přidělit řešitele) | `update_process(id, serman_id)` (i se `sg_id`) | nahlášený tiket přejde do stavu 2 s počátečním krokem; `solving_time` se doplní |
| předat tiket jinému řešiteli nebo skupině | `update_process(id, serman_id / sg_id)`; s dokončením úkolu `update_process_job(…, state="DONE", action="transfer", l_id)` | `serman_id: null` (bez skupiny) vrátí tiket mezi nahlášené |
| změnit název, popis, prioritu, parametry | `update_process(id, name / ml_desc / priority / params)` | mění jen předaná pole; `ml_desc` přepíše celý popis — napřed přečti stávající (`get_process`) a pošli celý text; parametr jen ten, který typ měl při založení procesu |
| potvrdit (přijmout) nahlášený tiket | `update_process(id, state_change=2)`; `3` potvrdí i podřízené procesy | hlavní stav Potvrzeno |
| **dokončit (uzavřít) tiket** | `update_process(id, state_change=1)` (čas dokončení doplní server, jinak `finish_time`); nebo úkolem `update_process_job(…, state="DONE", action="done_finish")` | `state_change=1` chce uzavřené všechny úkoly (jinak `Maintenance.Edit.UnclosedJobs`) a nemění krok — hlavní stav Vyřešeno; dokončení úkolem `done_finish` posune i krok jako v UI („Provedeno s ukončením procesu“) |
| přejít do jiného kroku (přechod) | `list_process_transitions(process_id)` → `delete_process(id, transition_id)` | nic nemaže, provede přechod; nabídni jen přechody z výpisu (jména `MSST_NAME`, cíl `TO_MSS_NAME`; `TO_MSS_FINISH_POINT = 1` tiket dokončí); odpověď nese proces s novým krokem a hlavním stavem — řekni ho |
| založit úkol (i výjezd s časovým oknem) | `create_process_job(process_id, serman_id, planning_policy)` | `LONGTIME` chce `start_time` i `stop_time`; bloky dne a nastavenou kapacitu ukáže pracovní plán (oddíl 6), volnou a obsazenou kapacitu řešitele `get_resource_availability` (níž, Plánování úkolu) |
| dokončit, zrušit, předat, přeplánovat, přeřadit úkol | `update_process_job(process_id, job_id, state, action, …)` | níž |
| napsat do chatu tiketu | `create_process_chat_message(process_id, message, internal, human_approved)` | níž, Zprávy z tiketu; právo k úpravě procesu (`MAINTENANCE_LIST.EDIT` k typu a kroku) |
| poslat e-mail z tiketu (typicky zákazníkovi) | `send_process_email(process_id, to, cc?, subject, body, human_approved)` | níž, Zprávy z tiketu; **nevratné**; právo `MAINTENANCE_LIST.EDIT` k typu a kroku |
| přiložit soubor k tiketu | `create_process_attachment(process_id, file_name, content_text / content_base64, name?, desc?)` | právě jedno z `content_text` (text, který napíšeš — poznámka, CSV, JSON) a `content_base64`; obsah píšeš do volání sám, takže v praxi jen text a malé soubory (jednotky kB); soubor nad strop server odmítne a nic neuloží; právo k úpravě procesu (`MAINTENANCE_LIST.EDIT`) |
| zkopírovat přílohu do jiného tiketu | `copy_process_attachment(process_id, attachment_id, target_process_id, on_conflict?)` | kopíruje Mango sám, velikost nerozhoduje; práva `MAINTENANCE_LIST.VIEW` u zdroje, `MAINTENANCE_LIST.EDIT` u cíle a `FILE_ATTACHMENT.COPY`; stejné jméno v cíli: `rename` (výchozí, „jméno (1).ext“), nebo `error`; čeká nejvýš 30 s na plánovač úložiště — nestihne-li to, skončí chybou `FileAttachment.Move.GenericError` a nic se nezkopíruje (řekni to a nabídni zkusit znovu, nebo kopii v Mango) |
| připomínka operátorovi k zákazníkovi | `create_task_reminder(customer_id, note, activate_at?, target_login_id?, kind?, premise_id?, alerts?)` | připomínka z modulu Připomínky, ne upomínka z billingu; zákazník aktivní a z lokace volání; výchozí termín teď, adresát ty (jiný operátor chce právo `TASK_REMINDER.OTHER_ASSIGN`), druh `public`; k procesu se neváže a zákazníkovi nic nejde; zakládání chce podrobné právo `TASK_REMINDER.CREATE` — modulové právo popis nástroje nejmenuje, takže nenajdeš-li nástroj, řekni, že může chybět právo k připomínkám, nebo ho server nenabízí (klient, oddíl 5) |

**Zprávy z tiketu — znění napřed celé, odeslání až po potvrzení** (zápis tiketu i zprávy
nejsou idempotentní: každé volání přidá další zprávu):

- **Chat:** `internal: true` (výchozí) je interní chat operátorů — zákazník ho nevidí.
  `internal: false` je veřejný chat — **zákazník ho vidí** v portálu a aplikacích. Text zprávy
  ukaž uživateli celý a zeptej se (klient, oddíl 8); u veřejného chatu řekni, že ho uvidí
  zákazník. Zpráva v chatu nikomu nepošle e-mail ani nespustí notifikaci či pravidlo workflow.
- **E-mail z tiketu** jde do odchozí fronty Mango a mailer ho během minut odešle — **vzít zpět
  nejde**. Pokyn poslat e-mail je výslovným pokynem ukázat v session adresáty a znění; adresu,
  kterou uživatel nedal, čti z Mango jen v mezích klienta (oddíl 7). Před otázkou
  ukaž **celé znění**: adresáty (`to`, za každou adresu odejde zvláštní
  e-mail), kopie (`cc`), předmět, jak odejde — server před něj dá `#<ID procesu> ` (předmět
  nejvýš 180 znaků) —, odesílatele (určí ho typ procesu: pevná adresa, operátor, nebo parametr
  procesu, jinak adresa přihlášeného — konkrétní adresu řekni, jen víš-li ji z konfigurace typu
  procesu, oddíl 6; jinak řekni toto pravidlo a že adresu nevíš) a text (jen prostý text, bez příloh). Zeptej se, jestli
  odeslat.
- **Server sám vynucuje schválení člověkem:** `send_process_email` vždy a veřejný chat chtějí
  `human_approved: true` — bez něj volání odmítne a nic nezapíše. Pošli ho **jen se zněním, které
  uživatel v session viděl celé a schválil doslova**; jakákoli změna znění = nová otázka.
  Řekni to uživateli předem: dokud znění neschválí, nic neodejde. Odeslaný e-mail dohledáš
  v `list_process_messages` (druh `email_out`; `SENT` vyplněné = odešel, `SEND_ERROR` = selhal).
- **Jiné zápisy do tiketu** (poznámka přes `description`, změna stavu, úkol) můžou zákazníkovi
  poslat automatickou notifikaci podle typu procesu — u nich to říká začátek oddílu.

**Přechody:** `list_process_transitions` vrací jen přechody, které teď smíš použít — z aktuálního
kroku, s právem a se splněnou podmínkou zobrazení. **Prázdný výpis** u probíhajícího tiketu
znamená nejspíš, že účtu chybí právo ke změně kroku tohoto typu
(`MAINTENANCE_JOBS_CHANGE_SUBSTATE`, `MAINTENANCE_SUBSTATE`), nebo že přechod skrývá jeho
podmínka zobrazení, nebo že z kroku žádný přechod nevede: podívej se do grafu přechodů typu
(oddíl 6) a řekni, který přechod by existoval, jakou má podmínku zobrazení a že jde nejspíš
o právo — jistě to nevíš. Nahlášený tiket přechody nemá — napřed
zahájit. Dokončený tiket přechody nenabízí.

**Úkoly — `state` je cílový stav úkolu a akce se k němu páruje** (jinou kombinaci server
odmítne chybou, která povolené akce vyjmenuje):

| Cílový `state` | Povolené `action` | V UI Mango |
|---|---|---|
| `DONE` | `done`, `done_finish`, `reschedule`, `transfer` | Pouze provedeno · Provedeno s ukončením procesu · s doplánováním · s předáním procesu |
| `CANCELED` | `cancel`, `cancel_finish`, `reschedule` | Pouze zrušeno · Zrušeno s ukončením procesu · Zrušeno s přeplánováním |
| `PLANNED` | `edit` (výchozí) | Změna názvu, poznámka, přeřazení |

- `reschedule` uzavře úkol a naplánuje nový (nový řešitel `l_id`, jinak týž); jde jen u úkolu
  plánovaného `LONGTIME` nebo `TIMEBLOCK` — jinak server odmítne
  (`MaintenanceJobs.Reschedule.UnsupportedPlanningPolicy`) a úkol nechá; pak ho uzavři a založ
  nový. Nový úkol najdeš v `list_process_jobs`. Byl-li úkol na řešiteli tiketu a pošleš `l_id`,
  přejde na nového řešitele i celý tiket — řekni to v otázce potvrzení.
- `transfer` úkol dokončí a předá celý tiket řešiteli `l_id` (povinné).
- **Přeřadit naplánovaný úkol** jinému řešiteli nebo skupině jde jen s `planning_policy`
  (`l_id` / `sg_id` + `planning_policy`); bez něj se úkol nepřeplánuje.
- `done_finish` a akce s předáním či doplánováním jen u nedokončeného tiketu. Uzavřený úkol
  upravit nejde. Úkol nejde dokončit, dokud čekají úkoly, na kterých závisí, a běží-li u něj
  stopky (`stopwatch` `RUNNING`), smí se jen `edit`.
- **Chyby:** chybějící akční právo úkolu server hlásí textem „Required right not granted:
  <právo> (<typ>.<krok>)“ (např. `MAINTENANCE_JOBS_EDIT_DONE (184.379)`) — řekni právo, typ a krok jménem a že ho přidělí správce; nenese-li chyba právo,
  řekni „akční právo úkolu `MAINTENANCE_JOBS_EDIT_*`“ a nedomýšlej ho. Nepárovou kombinaci stavu
  a akce a jiná obchodní pravidla řekni doslova podle textu chyby (`error_name`, je-li).
- **Přechod a otevřené úkoly:** přechod přes MCP otevřené úkoly neblokuje, ani když jich je víc
  a vede do koncového kroku — tiket se pak rovnou dokončí. Úkol, jehož cílový krok je mezi kroky,
  do kterých se má dokončit, přechod sám uzavře — u úkolu z pravidla workflow je seznam
  v parametrech akce (`FINAL_STATES`) a úkol skončí jako proveden, u ručně založeného ho dává krok,
  ve kterém úkol vznikl (`MSS_FINAL_STATES`, „dokončit úkoly do“) a úkol skončí jako zrušen; jiné
  úkoly zůstanou otevřené. ViewX podle zkušenosti uživatelů přechod
  s víc otevřenými úkoly nepustí — hlídá ho nejspíš jeho rozhraní, ne server (neověřeno). Které
  úkoly přechod uzavře, jak skončí (hlavně které zruší) a které zůstanou, řekni proto v otázce
  potvrzení přechodu i s tím, že ve ViewX by uživatel napřed úkoly uzavřel; nabídni to jako
  bezpečnější cestu. Nepoznáš-li u úkolu, odkud vznikl a do kterých kroků se má dokončit, řekni,
  že některé úkoly můžou zůstat otevřené nebo se zrušit.
- **Krok, který vyžaduje úkol** (`MSS_JOB_REQUIRED = 1`, `list_process_type_substates`): poslední
  naplánovaný úkol v něm uzavřít nejde — `done`, `cancel` i `done_finish` server odmítne („…ačkoliv
  je v tomto nebo následujícím stavu alespoň jeden vyžadován“), a s ním i `state_change=1`
  (`UnclosedJobs`). Tiket pak dokonči **přechodem do koncového kroku** (`TO_MSS_FINISH_POINT = 1`;
  vede-li tam cesta přes další kroky, projdi je); úkoly, které ten krok mají mezi kroky
  k dokončení, přechod uzavře sám (odrážka výš) — které zůstanou
  otevřené, řekni v otázce potvrzení.
- **Plánování úkolu:** `TIMEBLOCK` chce den (`from_date`), blok pracovního plánu (`from_mtb_id`)
  a body (`points`); není-li v bloku volná kapacita, server založení odmítne („nedostatečná
  kapacita“) — nabídni jiný blok nebo den, nebo plánování na čas (`LONGTIME`). **Volnou
  kapacitu ověř předem:** `get_resource_availability(serman_ids, date_from, date_to?, area?,
  points?, duration_minutes?, only_free?)` (`MAINTENANCE_JOBS`) spočítá volnou a obsazenou
  kapacitu 1–10 řešitelů po dnech a blocích pracovního plánu pravidly kontroly kapacity Mango
  a s `points` (nebo `duration_minutes`) najde první volný blok (nebo souvislý úsek bloků).
  Okno nejvýš 28 dní a mřížka nejvýš 600 buněk (řešitelé × dny × bloky), jinak server dotaz
  odmítne; opakované úkoly a Google kalendář řešitele nezapočítá — planner Mango taky ne. Pošli
  `area` (oblast úkolu), jako to dělá obrazovka plánování; neznáš-li ji z úkolu ani od
  uživatele, zeptej se — bez ní může kapacita vyjít jinak než v Mango. Odpověď na `reschedule` nese uzavřený původní úkol; nový
  najdeš v `list_process_jobs(process_ids=…, state="PLANNED")`.
- `task_note` připojí poznámku k tiketu (v historii jako `NOTE` nebo v `JOB_DONE` / `JOB_CANCEL`).

**Hodnoty parametrů** (`params` u `create_process` / `update_process`): řetězec, nebo u
indexovaného parametru seznam řetězců; hodnotu s „||“ server nepřijme — neposílej ji; prázdná
hodnota parametr smaže.

Schéma vstupů (povinná pole, hodnoty) vrátí `search_tools`; nevíš-li hodnotu, zeptej se, nehádej.
Po zápisu tiket přečti zpět (hlavní stav, krok, `FINISH_TIME`, `ML_DESC`) a řekni, co v Mango je.

**Server nemá:** uspání do termínu, hromadné předání, e-mail s přílohou a SMS z tiketu. Řekni, co
chybí, a nabídni, co jde.

**Odpracovaný čas na tiketu** zapisuje recept time trackingu (`og-mango-customer:mango-klient` →
`references/recepty.md` §3).

## 6. Konfigurace procesů — co typ procesu dělá

Ptá-li se uživatel, jak je typ procesu nastavený (kroky, přechody, parametry, tlačítka, SLA,
automatické akce, skupiny řešitelů), přečti nastavení nástroji z reference níž a vysvětli ho lidsky,
kódy jen vedle názvů. **Změnu nastavení tahle verze pluginu nevede**, i když nástroje zápisu
v katalogu najdeš — doporuč ji v Mango (Nastavení procesů).

Chybí-li ti hodnota z konfigurace pro práci s tiketem (parametr, přechod, pravidlo, které by zápis
spustil), přečti `references/konfigurace.md` (vedle tohoto souboru) — nese tabulku čtecích nástrojů
konfigurace, právo k nim a výklad pravidel workflow.

## 7. Osobní údaje

Plný popis tiketu, zadavatel a kontakty nesou osobní údaje; název tiketu může nést jméno
zákazníka a **přílohy tiketu** osobní údaje koncových zákazníků — obsah přílohy neopisuj do
výstupů mimo session a soubor s přílohou, který Claude Code z odpovědi uloží na disk, nikam
nekopíruj ani nesdílej. **Historie a hlavně e-maily a chat tiketu nesou osobní údaje zákazníka** a server
u nich výběr polí zatím nemá. **Výchozí odpověď stav na ID, typu, kroku, prioritě, SLA
a termínech**; text tiketu, historie a zpráv převyprávěj věcně bez jmen a kontaktů. Plný text
a jména jen na výslovný pokyn uživatele a jen v session (klient, oddíl 7). Do issue, Docu nebo zprávy jde obsah tiketu jen anonymizovaný.
