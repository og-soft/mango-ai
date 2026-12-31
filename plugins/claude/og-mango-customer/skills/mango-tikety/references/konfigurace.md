# Konfigurace procesů — co typ procesu dělá

Čti když: vysvětluješ nastavení typu procesu, nebo potřebuješ hodnotu z konfigurace pro
zápis a skill tiketů ti ji nedal.

Reference skillu `mango-tikety` (oddíl 6). Tady jsou jen čtecí nástroje (právo
`MAINTENANCE`, není-li u řádku jiné; přes `search_tools` / `execute_tools`). Je to
obecná vlastnost Mango; co hodnoty znamenají v konkrétní lokaci, potvrď s uživatelem.

| Co | Nástroj |
|---|---|
| typy procesu — se kterými smíš zakládat; s `all: true` všechny typy lokace (`CAN_CREATE`, povinnost zákazníka `MTT_USER_REQ`, výchozí SLA `MTT_SLA_ID`, druh typu — obecný, porucha, služby, výroba, vymáhání) | `list_process_types` |
| parametry typu — jména pro `params`, typ hodnoty, povolené hodnoty, skupina (`MPG_NAME`), kdy je operátor vidí, upravuje a musí vyplnit | `list_process_type_params(type_id)` |
| skupiny parametrů typu (rámečky formuláře, i prázdné) · volby polí formuláře (skryté, zamčené, předvyplněné) · body typu podle skupiny služeb | `list_process_type_param_groups(type_id)` · `list_process_type_options(type_id)` · `list_process_type_points(type_id)` |
| kroky typu (počáteční, koncové, krok, který chce úkol) | `list_process_type_substates(type_id)` |
| celý graf přechodů typu (bez ohledu na práva) | `list_process_type_transitions(type_id)` |
| hlavní stavy | `list_process_states` |
| úrovně SLA lokace · pravidla SLA typu (jak vzniká `ML_SLA_TIME`) | `list_process_slas` · `list_process_sla_rules(type_id)` |
| tlačítka na procesech | `list_process_buttons` |
| skupiny řešitelů se členy | `list_solver_groups` |
| typy a druhy úkolů | `list_process_job_types` · `list_process_job_kinds` |
| pravidla workflow (automatické akce) · jejich události, akce a parametry | `list_workflow_rules` · `list_workflow_events`, `list_workflow_action_definitions`, `list_workflow_param_definitions` |
| filtry příchozích e-mailů | `list_email_in_filters` |
| pracovní plán a plánovací kapacity | `list_process_working_plans` · `list_process_planning_capacities` |
| kategorie evidence času procesu (chce `process_id`) | `list_time_tracking_categories(process_id)` |
| položky číselníku platné v lokaci (chce `category`; právo `CODELIST`, ne `MAINTENANCE`) | `list_code_list_entries(category, valid_in_ct: true)` |

- **Výpisy ukazují dnešní nastavení.** Rozpracovaný proces jede podle nastavení platného při svém
  založení, i podle tehdejších pravidel workflow; skupiny řešitelů verze nemají.
- **Pravidlo SLA čti ze dvou polí:** co se hlídá (`MS_TYPE`: `REACHED_STATE` = do kdy má proces do
  sledovaného kroku `MS_MSS_ID` **dojít**, vstupem do něj je splněno; `IS_IN_STATE` = jak dlouho
  v něm smí **zůstat**) a odkdy čas běží (`MS_REF_TYPE`: `START` založení procesu, `ENTER` poslední
  vstup do kroku, `PARAM` datum v parametru). Minuty jsou pracovní — jen v okně `MS_WH_FROM`–`MS_WH_TO`
  a s `MS_WORKDAYS_ONLY` bez víkendů a svátků.
- **Co vidí zákazník v portálu,** čti u parametru ze tří polí: `MPD_VISIBLE_SC` (podmínka)
  a `MPD_VIEWABLE_SC`, `MPD_VIEWABLE_COLUMN_SC` (tabulka a sloupec seznamu).
- **Podmínka zobrazení přechodu** (`MSST_OC_VISIBLE`) řídí jen to, kdy Mango přechod operátorovi
  ukáže; při provedení ji Mango nekontroluje — kontroluje jen práva.
- **Pravidlo workflow** se spustí na události (`WOD_NAME.WED_NAME`, např.
  `maintenance_task.change_substate`), platí-li všechny jeho spouštěče (`TRIGGERS`: typ, krok,
  přechod, tlačítko, SLA, parametr), a provede akci (`WAD_NAME` s `ACTION_PARAMS`). **Časové
  spouštěče** jsou pravidla nad objektem `time_tick`. Adresy a klíče akcí webhooku a parametry
  pojmenované jako heslo, token či klíč server nevrací — jejich jména nese
  `ACTION_PARAMS_WITHHELD`; řekni nanejvýš, že existují.
- Výpis pravidel je objemný (desítky pravidel na typ): zuž ho `type_id`, `transition_id`,
  `action` nebo `object` a malým `per_page`. Chceš-li všechna pravidla, která se typu týkají, čti jednou
  `object: maintenance_task` — `type_id` vynechá ta bez vazby na typ. Úkoly a příchozí e-maily mají
  objekty `maintenance_jobs` a `incomming_mail`.
