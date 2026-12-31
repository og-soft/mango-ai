# Katalog nástrojů MCP serveru Mango

Reference skillu `mango-klient`. Čti ji, když postup potřebuje nástroj mimo svou doménu,
nebo když zjišťuješ, které právo modulu nástroj zpřístupňuje.

Server se mění — **zdrojem pravdy je `search_tools` živého serveru**, ne tahle
tabulka. Co konkrétní účet uvidí, neříká katalog, ale `whoami` (práva modulů): nástroj,
na jehož právo účet nemá, server nevypíše, nenajde ani nespustí.

Sloupce: **druh** — čtení, nebo zápis (zápis vždy až po potvrzení člověka, `SKILL.md`
klienta, oddíl o zápisu); **právo** — modul, bez kterého nástroj není vidět; **nabídka** —
`jádro` = v základní nabídce (`tools/list`, volá se přímo), `vyhledání` = najde ho
`search_tools` a spustí `execute_tools`.

Výpisy s povinným zužujícím filtrem, řazení `order` a volby `with_rights` / `with_params` drží
`SKILL.md` klienta, oddíl o odpovědích a pastech; tvar volání ber u základní nabídky ze schématu
v seznamu nástrojů, u ostatních ze `search_tools`.

## Identita účtu (1)

| nástroj | druh | právo | nabídka | k čemu (titul serveru) |
|---|---|---|---|---|
| `whoami` | čtení | — (bez práva) | jádro | Who am I |

## Zákazníci, kontakty, skupiny, parametry (15)

| nástroj | druh | právo | nabídka | k čemu (titul serveru) |
|---|---|---|---|---|
| `list_customers` | čtení | USERS | jádro | List customers |
| `get_customer` | čtení | USERS | vyhledání | Get customer |
| `create_customer` | zápis | USERS | vyhledání | Create customer |
| `update_customer` | zápis | USERS | vyhledání | Update customer |
| `delete_customer` | zápis | USERS | vyhledání | Delete customer |
| `list_customer_contacts` | čtení | USERS | vyhledání | List customer contacts |
| `get_customer_contact` | čtení | USERS | vyhledání | Get customer contact |
| `create_customer_contact` | zápis | USERS | vyhledání | Create customer contact |
| `update_customer_contact` | zápis | USERS | vyhledání | Update customer contact |
| `delete_customer_contact` | zápis | USERS | vyhledání | Delete customer contact |
| `list_customer_groups` | čtení | USERS | vyhledání | List customer groups |
| `get_customer_group` | čtení | USERS | vyhledání | Get customer group |
| `list_customer_param_definitions` | čtení | USERS | vyhledání | List customer param definitions |
| `set_customer_param` | zápis | USERS | vyhledání | Set customer param |
| `delete_customer_param` | zápis | USERS | vyhledání | Delete customer param |

## Zprávy zákazníkovi, objednávky, sklad, expedice a výroba (9)

Zprávy vykládá `og-mango-customer:mango-billing` (oddíl „Zákazníkovi nepřišla faktura nebo upomínka“),
objednávky `og-mango-customer:mango-zakaznik`, založení objednávky zboží i služeb (`create_order`),
sklad, expedici a výrobu `og-mango-customer:mango-orders`.

| nástroj | druh | právo | nabídka | k čemu (titul serveru) |
|---|---|---|---|---|
| `list_message_log` | čtení | CIBS_DOCUMENTS | vyhledání | List message log |
| `list_message_queue` | čtení | CIBS_DOCUMENTS | vyhledání | List message queue |
| `list_orders` | čtení | ORDERS | vyhledání | List orders |
| `get_order` | čtení | ORDERS | vyhledání | Get order |
| `create_order` | zápis | ORDERS | vyhledání | Create order |
| `list_products` | čtení | ORDERS | vyhledání | List products |
| `list_stock_items` | čtení | WAREHOUSE_LIST (+ volba WAREHOUSE.SHOW) | vyhledání | List stock items |
| `list_shipments` | čtení | TRANSPORT | vyhledání | List shipments |
| `list_production_items` | čtení | ERP + záložka ERP | vyhledání | List production items |

## Provoz, čerpání a hovory zákazníka; chráněné údaje (8)

Vykládá `og-mango-customer:mango-zakaznik` (oddíly o provozu a o souhlasech).

| nástroj | druh | právo | nabídka | k čemu (titul serveru) |
|---|---|---|---|---|
| `list_customer_traffic` | čtení | USER_DETAIL + záložka DATA | vyhledání | List customer traffic |
| `list_usage_records` | čtení | GSM_OVERVIEW + záložka druhu | vyhledání | List usage records |
| `list_call_records` | čtení | VOICE_OVERVIEW + záložka CALLS | vyhledání | List call records |
| `list_calls` | čtení | CC_MANAGEMENT + záložka CALLS_STATISTICS | vyhledání | List calls |
| `list_missed_calls` | čtení | CC_MANAGEMENT + záložka CALLS_STATISTICS | vyhledání | List missed calls |
| `list_customer_consents` | čtení | PROTECTED_DATA + záložka PD_CONSENT | vyhledání | List customer consents |
| `list_protected_data_categories` | čtení | PROTECTED_DATA | vyhledání | List protected data categories |
| `get_retention_settings` | čtení | PROTECTED_DATA | vyhledání | Get retention settings |

## Služby zákazníků a jejich katalog (29)

Změnu tarifu a slevy vede `og-mango-customer:mango-sluzby`, výpis služeb `og-mango-customer:mango-zakaznik`.

| nástroj | druh | právo | nabídka | k čemu (titul serveru) |
|---|---|---|---|---|
| `list_customer_services` | čtení | USERS | vyhledání | List customer services |
| `get_customer_service` | čtení | USERS | vyhledání | Get customer service |
| `set_customer_service_tariff` | zápis | SERVICES | vyhledání | Set customer service tariff |
| `create_discount_definition` | zápis | SERVICES | vyhledání | Create discount definition |
| `create_customer_service_discount` | zápis | SERVICES | vyhledání | Create customer service discount |
| `create_customer_service` | zápis | SERVICES | vyhledání | Create customer service |
| `update_customer_service` | zápis | SERVICES | vyhledání | Update customer service |
| `delete_customer_service` | zápis | SERVICES | vyhledání | Delete customer service |
| `block_customer_service` | zápis | SERVICES | vyhledání | Block customer service |
| `unblock_customer_service` | zápis | SERVICES | vyhledání | Unblock customer service |
| `connect_customer_service` | zápis | SERVICES | vyhledání | Connect customer service |
| `set_customer_service_param` | zápis | SERVICES | vyhledání | Set customer service param |
| `delete_customer_service_param` | zápis | SERVICES | vyhledání | Delete customer service param |
| `list_service_definitions` | čtení | SERVICES | vyhledání | List service definitions |
| `get_service_definition` | čtení | SERVICES | vyhledání | Get service definition |
| `list_service_groups` | čtení | SERVICES | vyhledání | List service groups |
| `get_service_group` | čtení | SERVICES | vyhledání | Get service group |
| `list_discount_definitions` | čtení | SERVICES | vyhledání | List discount definitions |
| `get_discount_definition` | čtení | SERVICES | vyhledání | Get discount definition |
| `list_accounting_groups` | čtení | SERVICES | vyhledání | List accounting groups |
| `get_accounting_group` | čtení | SERVICES | vyhledání | Get accounting group |
| `list_customer_service_history` | čtení | USERS | vyhledání | List customer service history |
| `get_customer_service_history` | čtení | USERS | vyhledání | Get customer service history |
| `list_customer_service_discounts` | čtení | USERS | vyhledání | List customer service discounts |
| `get_customer_service_discount` | čtení | USERS | vyhledání | Get customer service discount |
| `list_service_states` | čtení | CODE_LIST (whoami: CODELIST) | vyhledání | List service states |
| `list_service_periods` | čtení | CODE_LIST (whoami: CODELIST) | vyhledání | List service periods |
| `list_billing_plans` | čtení | SERVICES | vyhledání | List billing plans |
| `list_customer_service_event_types` | čtení | CODE_LIST (whoami: CODELIST) | vyhledání | List customer service event types |

## Billing, platby, upomínky, smlouvy (33)

Zápisy plateb a platebního účtu vede `og-mango-customer:mango-billing`; vykládá i uzávěrky, kontrolu
storna, importy výpisů, kredit, limit proměnné ceny a e-faktury.

| nástroj | druh | právo | nabídka | k čemu (titul serveru) |
|---|---|---|---|---|
| `list_invoices` | čtení | INVOICES | jádro | List invoices |
| `get_invoice` | čtení | INVOICES | vyhledání | Get invoice |
| `list_payments` | čtení | PAYMENTS | jádro | List payments |
| `list_billing_closings` | čtení | ACCOUNTANCY | vyhledání | List billing closings |
| `validate_invoice_cancellation` | čtení | INVOICES | vyhledání | Validate invoice cancellation |
| `get_debt_recovery_settings` | čtení | DEBITS | vyhledání | Get debt recovery settings |
| `list_bank_statement_imports` | čtení | PAYMENTS | vyhledání | List bank statement imports |
| `get_customer_credit` | čtení | UNICREDIT | vyhledání | Get customer credit |
| `get_variable_price_limit` | čtení | USERS | vyhledání | Get variable price limit |
| `list_einvoice_queue` | čtení | CIBS_DOCUMENTS | vyhledání | List einvoice queue |
| `get_payment` | čtení | PAYMENTS | vyhledání | Get payment |
| `attach_payment_customer` | zápis | PAYMENTS | vyhledání | Attach payment customer |
| `detach_payment_customer` | zápis | PAYMENTS | vyhledání | Detach payment customer |
| `list_payment_accounts` | čtení | PAYMENTS | vyhledání | List payment accounts |
| `get_payment_account` | čtení | PAYMENTS | vyhledání | Get payment account |
| `update_payment_account` | zápis | PAYMENTS | vyhledání | Update payment account |
| `get_billing_plan` | čtení | SERVICES | vyhledání | Get billing plan |
| `list_internal_tax_documents` | čtení | TAX_DOCUMENTS | vyhledání | List internal tax documents |
| `get_internal_tax_document` | čtení | TAX_DOCUMENTS | vyhledání | Get internal tax document |
| `list_sipo_contracts` | čtení | SIPO | vyhledání | List SIPO contracts |
| `get_sipo_contract` | čtení | SIPO | vyhledání | Get SIPO contract |
| `list_sipo_lists` | čtení | SIPO | vyhledání | List SIPO lists |
| `get_sipo_list` | čtení | SIPO | vyhledání | Get SIPO list |
| `list_sipo_items` | čtení | SIPO | vyhledání | List SIPO items |
| `list_reminders` | čtení | REMINDERS | vyhledání | List reminders |
| `get_reminder` | čtení | REMINDERS | vyhledání | Get reminder |
| `list_reminder_batches` | čtení | REMINDERS | vyhledání | List reminder batches |
| `get_reminder_batch` | čtení | REMINDERS | vyhledání | Get reminder batch |
| `list_debt_recovery_processes` | čtení | REMINDERS | vyhledání | List debt recovery processes |
| `get_debt_recovery_process` | čtení | REMINDERS | vyhledání | Get debt recovery process |
| `list_agreements` | čtení | USERS | vyhledání | List agreements |
| `get_agreement` | čtení | USERS | vyhledání | Get agreement |
| `list_agreement_types` | čtení | USERS | vyhledání | List agreement types |

## Síť, zařízení, jednotky zákazníků, lokace, stav sítě (25)

Přepojení a odpojení zařízení, výpadky, monitoring, alerty, události, akce na zařízení, IP
rozsahy a relace RADIUS hotspotu vede `og-mango-customer:mango-sit`; založení, úpravu a mazání zařízení
plugin nevede.

| nástroj | druh | právo | nabídka | k čemu (titul serveru) |
|---|---|---|---|---|
| `list_devices` | čtení | NETWORK | jádro | List devices |
| `get_device` | čtení | NETWORK | vyhledání | Get device |
| `create_device` | zápis | NETWORK | vyhledání | Create device |
| `update_device` | zápis | NETWORK | vyhledání | Update device |
| `delete_device` | zápis | NETWORK | vyhledání | Delete device |
| `update_device_connection` | zápis | NETWORK | vyhledání | Update device connection |
| `delete_device_connection` | zápis | NETWORK | vyhledání | Delete device connection |
| `attach_customer_service_device` | zápis | NETWORK | vyhledání | Attach customer service device |
| `detach_customer_service_device` | zápis | NETWORK | vyhledání | Detach customer service device |
| `create_device_param` | zápis | NETWORK | vyhledání | Create device param |
| `update_device_param` | zápis | NETWORK | vyhledání | Update device param |
| `delete_device_param` | zápis | NETWORK | vyhledání | Delete device param |
| `list_device_service_history` | čtení | NETWORK | vyhledání | List device service history |
| `get_device_service_history` | čtení | NETWORK | vyhledání | Get device service history |
| `list_device_param_definitions` | čtení | NETWORK | vyhledání | List device param definitions |
| `list_customer_units` | čtení | NETWORK | vyhledání | List customer units |
| `get_customer_unit` | čtení | NETWORK | vyhledání | Get customer unit |
| `list_locations` | čtení | — (bez práva) | vyhledání | List locations |
| `list_outages` | čtení | DISPATCH_TABLE | vyhledání | List outages |
| `get_device_monitoring_status` | čtení | MONITORING | vyhledání | Get device monitoring status |
| `list_monitoring_alerts` | čtení | NETEVENTS | vyhledání | List monitoring alerts |
| `list_device_events` | čtení | NETEVENTS | vyhledání | List device events |
| `list_device_actions` | čtení | NETWORK | vyhledání | List device actions |
| `list_ip_ranges` | čtení | IP_ADDRESS_MANAGEMENT | vyhledání | List IP ranges |
| `list_radius_sessions` | čtení | NODES_LIST + záložka HOTSPOT | vyhledání | List RADIUS sessions |

## Procesy (tikety), úkoly u procesů, jejich konfigurace, time tracking (87)

Konfiguraci procesů (typy, kroky, přechody, SLA, pravidla workflow…) a co který nástroj vrací
vykládá `og-mango-customer:mango-tikety`, oddíl o konfiguraci procesů; `list_time_tracking_categories`
chce `process_id`, `list_code_list_entries` s `valid_in_ct` chce `category` (oddíl Správa). Podrobná práva jmenuje popis nástroje.

| nástroj | druh | právo | nabídka | k čemu (titul serveru) |
|---|---|---|---|---|
| `list_processes` | čtení | MAINTENANCE | jádro | List processes |
| `get_process` | čtení | MAINTENANCE | vyhledání | Get process |
| `get_process_attachment` | čtení | MAINTENANCE | jádro | Get process attachment |
| `create_process_attachment` | zápis | MAINTENANCE | vyhledání | Create process attachment |
| `copy_process_attachment` | zápis | MAINTENANCE | vyhledání | Copy process attachment |
| `create_process_chat_message` | zápis | MAINTENANCE | vyhledání | Create process chat message |
| `send_process_email` | zápis (nevratný) | MAINTENANCE | vyhledání | Send process email |
| `create_task_reminder` | zápis | TASK_REMINDERS (z instrukcí serveru; popis nástroje ho nejmenuje) | vyhledání | Create task reminder |
| `get_resource_availability` | čtení | MAINTENANCE_JOBS | vyhledání | Get resource availability |
| `create_process` | zápis | MAINTENANCE | vyhledání | Create process |
| `update_process` | zápis | MAINTENANCE | vyhledání | Update process |
| `delete_process` | zápis | MAINTENANCE | vyhledání | Delete process |
| `list_process_jobs` | čtení | MAINTENANCE | vyhledání | List process jobs |
| `get_process_job` | čtení | MAINTENANCE | vyhledání | Get process job |
| `create_process_job` | zápis | MAINTENANCE | vyhledání | Create process job |
| `update_process_job` | zápis | MAINTENANCE | vyhledání | Update process job |
| `list_process_history` | čtení | MAINTENANCE | vyhledání | List process history |
| `list_process_messages` | čtení | MAINTENANCE | vyhledání | List process messages |
| `list_process_transitions` | čtení | MAINTENANCE | vyhledání | List process transitions |
| `list_process_types` | čtení | MAINTENANCE | vyhledání | List process types |
| `list_process_type_params` | čtení | MAINTENANCE | vyhledání | List process type params |
| `list_process_type_substates` | čtení | MAINTENANCE | vyhledání | List process type substates |
| `list_process_type_transitions` | čtení | MAINTENANCE | vyhledání | List process type transitions |
| `list_process_states` | čtení | MAINTENANCE | vyhledání | List process states |
| `list_process_slas` | čtení | MAINTENANCE | vyhledání | List process SLAs |
| `list_process_sla_rules` | čtení | MAINTENANCE | vyhledání | List process SLA rules |
| `list_process_buttons` | čtení | MAINTENANCE | vyhledání | List process buttons |
| `list_solver_groups` | čtení | MAINTENANCE | vyhledání | List solver groups |
| `list_process_job_types` | čtení | MAINTENANCE | vyhledání | List process job types |
| `list_process_job_kinds` | čtení | MAINTENANCE | vyhledání | List process job kinds |
| `list_workflow_rules` | čtení | MAINTENANCE | vyhledání | List workflow rules |
| `list_workflow_events` | čtení | MAINTENANCE | vyhledání | List workflow events |
| `list_workflow_action_definitions` | čtení | MAINTENANCE | vyhledání | List workflow action definitions |
| `list_workflow_param_definitions` | čtení | MAINTENANCE | vyhledání | List workflow param definitions |
| `list_email_in_filters` | čtení | MAINTENANCE | vyhledání | List incoming e-mail filters |
| `list_process_working_plans` | čtení | MAINTENANCE | vyhledání | List process working plans |
| `list_process_planning_capacities` | čtení | MAINTENANCE | vyhledání | List process planning capacities |
| `list_time_tracking_categories` | čtení | MAINTENANCE | vyhledání | List time tracking categories |
| `list_time_tracking_works` | čtení | TIMETRACKING | vyhledání | List time tracking works |
| `get_time_tracking_work` | čtení | TIMETRACKING | vyhledání | Get time tracking work |
| `create_time_tracking_work` | zápis | TIMETRACKING | vyhledání | Create time tracking work |
| `update_time_tracking_work` | zápis | TIMETRACKING | vyhledání | Update time tracking work |
| `delete_time_tracking_work` | zápis | TIMETRACKING | vyhledání | Delete time tracking work |
| `list_time_tracking_activities` | čtení | TIMETRACKING | vyhledání | List time tracking activities |
| `get_time_tracking_activity` | čtení | TIMETRACKING | vyhledání | Get time tracking activity |
| `create_time_tracking_activity` | zápis | TIMETRACKING | vyhledání | Create time tracking activity |
| `update_time_tracking_activity` | zápis | TIMETRACKING | vyhledání | Update time tracking activity |
| `delete_time_tracking_activity` | zápis | TIMETRACKING | vyhledání | Delete time tracking activity |
| `attach_solver_group_location` | zápis | MAINTENANCE_SETTING | vyhledání | Add installation to solver group |
| `attach_solver_group_member` | zápis | MAINTENANCE_SETTING | vyhledání | Add solver to group |
| `create_process_button` | zápis | MAINTENANCE_SETTING | vyhledání | Create process button |
| `create_process_sla_rule` | zápis | MAINTENANCE_SETTING | vyhledání | Create process SLA rule |
| `create_process_type_option` | zápis | MAINTENANCE_SETTING | vyhledání | Create process type option |
| `create_process_type_param_group` | zápis | MAINTENANCE_SETTING | vyhledání | Create process type parameter group |
| `create_process_type_param` | zápis | MAINTENANCE_SETTING | vyhledání | Create process type parameter |
| `create_process_type_points` | zápis | MAINTENANCE_SETTING | vyhledání | Create process type points for a service group |
| `create_process_type_substate` | zápis | MAINTENANCE_SETTING | vyhledání | Create process type step |
| `create_process_type` | zápis | MAINTENANCE_SETTING | vyhledání | Create process type |
| `create_process_type_transition` | zápis | MAINTENANCE_SETTING | vyhledání | Create process type transition |
| `create_solver_group` | zápis | MAINTENANCE_SETTING | vyhledání | Create solver group |
| `create_workflow_rule` | zápis | MAINTENANCE_SETTING + WORKFLOW | vyhledání | Create workflow rule |
| `delete_process_button` | zápis (nevratný) | MAINTENANCE_SETTING | vyhledání | Delete process button |
| `delete_process_sla_rule` | zápis (nevratný) | MAINTENANCE_SETTING | vyhledání | Delete process SLA rule |
| `delete_process_type_option` | zápis (nevratný) | MAINTENANCE_SETTING | vyhledání | Delete process type option |
| `delete_process_type_param_group` | zápis (nevratný) | MAINTENANCE_SETTING | vyhledání | Delete process type parameter group |
| `delete_process_type_param` | zápis (nevratný) | MAINTENANCE_SETTING | vyhledání | Delete process type parameter |
| `delete_process_type_points` | zápis (nevratný) | MAINTENANCE_SETTING | vyhledání | Delete process type points for a service group |
| `delete_process_type_substate` | zápis (nevratný) | MAINTENANCE_SETTING | vyhledání | Delete process type step |
| `delete_process_type` | zápis (nevratný) | MAINTENANCE_SETTING | vyhledání | Delete process type |
| `delete_process_type_transition` | zápis (nevratný) | MAINTENANCE_SETTING | vyhledání | Delete process type transition |
| `delete_solver_group` | zápis (nevratný) | MAINTENANCE_SETTING | vyhledání | Delete solver group |
| `delete_workflow_rule` | zápis (nevratný) | MAINTENANCE_SETTING + WORKFLOW | vyhledání | Delete workflow rule |
| `detach_solver_group_location` | zápis | MAINTENANCE_SETTING | vyhledání | Remove installation from solver group |
| `detach_solver_group_member` | zápis | MAINTENANCE_SETTING | vyhledání | Remove solver from group |
| `list_process_type_options` | čtení | MAINTENANCE | vyhledání | List process type options |
| `list_process_type_param_groups` | čtení | MAINTENANCE | vyhledání | List process type parameter groups |
| `list_process_type_points` | čtení | MAINTENANCE | vyhledání | List process type points |
| `update_process_button` | zápis | MAINTENANCE_SETTING | vyhledání | Update process button |
| `update_process_sla_rule` | zápis | MAINTENANCE_SETTING | vyhledání | Update process SLA rule |
| `update_process_type_param_group` | zápis | MAINTENANCE_SETTING | vyhledání | Update process type parameter group |
| `update_process_type_param` | zápis | MAINTENANCE_SETTING | vyhledání | Update process type parameter |
| `update_process_type_substate` | zápis | MAINTENANCE_SETTING | vyhledání | Update process type step |
| `update_process_type` | zápis | MAINTENANCE_SETTING | vyhledání | Update process type |
| `update_process_type_transition` | zápis | MAINTENANCE_SETTING | vyhledání | Update process type transition |
| `update_solver_group` | zápis | MAINTENANCE_SETTING | vyhledání | Update solver group |
| `update_workflow_rule` | zápis | MAINTENANCE_SETTING + WORKFLOW | vyhledání | Update workflow rule |
| `press_process_button` | zápis (nevratný) | MAINTENANCE | vyhledání | Press process button |

## Správa: operátoři, role, práva, webhooky, šablony, číselníky, provozovny (48)


| nástroj | druh | právo | nabídka | k čemu (titul serveru) |
|---|---|---|---|---|
| `list_operators` | čtení | ADMINS | vyhledání | List operators |
| `get_operator` | čtení | ADMINS | vyhledání | Get operator |
| `update_operator` | zápis | ADMINS | vyhledání | Update operator |
| `list_operator_roles` | čtení | ADMINS | vyhledání | List operator roles |
| `get_operator_role` | čtení | ADMINS | vyhledání | Get operator role |
| `update_operator_role` | zápis | ADMINS | vyhledání | Update operator role |
| `attach_operator_right` | zápis | ADMINS | vyhledání | Attach operator right |
| `update_operator_right` | zápis | ADMINS | vyhledání | Update operator right |
| `detach_operator_right` | zápis | ADMINS | vyhledání | Detach operator right |
| `attach_operator_role` | zápis | ADMINS | vyhledání | Attach operator role |
| `detach_operator_role` | zápis | ADMINS | vyhledání | Detach operator role |
| `list_rights_definitions` | čtení | ADMINS | vyhledání | List rights definitions |
| `list_webhook_configs` | čtení | WEBHOOKS | vyhledání | List webhook configs |
| `get_webhook_config` | čtení | WEBHOOKS | vyhledání | Get webhook config |
| `create_webhook_config` | zápis | WEBHOOKS | vyhledání | Create webhook config |
| `update_webhook_config` | zápis | WEBHOOKS | vyhledání | Update webhook config |
| `delete_webhook_config` | zápis | WEBHOOKS | vyhledání | Delete webhook config |
| `list_webhook_call_history` | čtení | WEBHOOKS | vyhledání | List webhook call history |
| `get_webhook_call_history` | čtení | WEBHOOKS | vyhledání | Get webhook call history |
| `list_cibs_partners` | čtení | WEBHOOKS | vyhledání | List CIBS partners |
| `list_text_templates` | čtení | TEXT_TEMPLATES (whoami: TEMPLATES) | vyhledání | List text templates |
| `get_text_template` | čtení | TEXT_TEMPLATES (whoami: TEMPLATES) | vyhledání | Get text template |
| `resolve_text_template` | čtení | TEMPLATES + USERS | vyhledání | Resolve text template |
| `list_operator_login_log` | čtení | OPERATOR_STATISTICS + ADMINS | vyhledání | List operator login log |
| `list_background_jobs` | čtení | PROCESS_PROGRESS | vyhledání | List background jobs |
| `list_code_list_categories` | čtení | CODE_LIST (whoami: CODELIST) | vyhledání | List code list categories |
| `get_code_list_category` | čtení | CODE_LIST (whoami: CODELIST) | vyhledání | Get code list category |
| `create_code_list_category` | zápis | CODE_LIST (whoami: CODELIST) | vyhledání | Create code list category |
| `update_code_list_category` | zápis | CODE_LIST (whoami: CODELIST) | vyhledání | Update code list category |
| `delete_code_list_category` | zápis | CODE_LIST (whoami: CODELIST) | vyhledání | Delete code list category |
| `list_code_list_entries` | čtení | CODE_LIST (whoami: CODELIST) | vyhledání | List code list entries |
| `get_code_list_entry` | čtení | CODE_LIST (whoami: CODELIST) | vyhledání | Get code list entry |
| `create_code_list_entry` | zápis | CODE_LIST (whoami: CODELIST) | vyhledání | Create code list entry |
| `update_code_list_entry` | zápis | CODE_LIST (whoami: CODELIST) | vyhledání | Update code list entry |
| `delete_code_list_entry` | zápis | CODE_LIST (whoami: CODELIST) | vyhledání | Delete code list entry |
| `activate_code_list_entry` | zápis | CODE_LIST (whoami: CODELIST) | vyhledání | Activate code list entry |
| `move_code_list_entry` | zápis | CODE_LIST (whoami: CODELIST) | vyhledání | Move code list entry |
| `create_code_list_entry_param` | zápis | CODE_LIST (whoami: CODELIST) | vyhledání | Create code list entry param |
| `update_code_list_entry_param` | zápis | CODE_LIST (whoami: CODELIST) | vyhledání | Update code list entry param |
| `delete_code_list_entry_param` | zápis | CODE_LIST (whoami: CODELIST) | vyhledání | Delete code list entry param |
| `list_premises` | čtení | PREMISES | vyhledání | List premises |
| `get_premise` | čtení | PREMISES | vyhledání | Get premise |
| `create_premise` | zápis | PREMISES | vyhledání | Create premise |
| `update_premise` | zápis | PREMISES | vyhledání | Update premise |
| `create_premise_param` | zápis | PREMISES | vyhledání | Create premise param |
| `update_premise_param` | zápis | PREMISES | vyhledání | Update premise param |
| `list_premise_groups` | čtení | PREMISES | vyhledání | List premise groups |
| `list_premise_parameter_definitions` | čtení | PREMISES | vyhledání | List premise parameter definitions |

## Tvar volání nástrojů

Povinné argumenty (i ty, které schéma nevede jako povinné, ale popis je chce), podrobná práva
a meze podle popisů nástrojů a jejich schémat; úplné schéma dá vždy
`search_tools`. Výsledek některých nástrojů **není vázaný na lokaci volání** (`ct`) — u nich to
řekni, ne „z lokace X“: `list_outages` (záznamy partnera CIBS), `list_operator_login_log`
(operátoři napříč lokacemi volajícího), `list_background_jobs` (běhy lokace, partnera i celého
systému), `list_stock_items` (sklady lokace i partnera), `get_debt_recovery_settings` (oddíl
`general` s hodnotami partnera a globálními), `list_protected_data_categories`
a `get_retention_settings` (kategorie lokace, partnera i globální).

- **Síť:** `list_outages(device=, in_effect=true)` — stránka nejvýš 100;
  `get_device_monitoring_status(device_id=, minutes=)` — `minutes` výchozí 30, nejvýš 10080, data
  zpožděná o pár minut; `list_monitoring_alerts(device=, state=)` — bez `state` jen CRITICAL
  a WARNING; `list_device_events(device=, from=, to=)` — okno nejvýš 7 dní, obsah zkrácený na
  1000 znaků; `list_device_actions(device=)`; `list_ip_ranges(range=, free_limit=)` — jen IPv4,
  volné adresy výchozí 100, nejvýš 256; `list_radius_sessions(service= / device=, from=)` —
  nejvýš 7 dní, jen historické relace hotspotu (`NODES_LIST` + záložka `NODES_LIST_HOTSPOT`).
- **Billing:** `list_billing_closings(kind=, year=, confirmed=)`; `get_debt_recovery_settings()`;
  `validate_invoice_cancellation(id=)` — posouzení chce podrobné právo `INVOICE_LIST.STORNO`;
  `list_bank_statement_imports(payment_account= / import_id=)`; `list_einvoice_queue(invoice= /
  customer= / state=)`; `get_customer_credit(customer_id=)`;
  `get_variable_price_limit(customer_service_id=)`.
- **Procesy:** `get_process_attachment(process_id=, attachment_id=)` — **v základní nabídce,
  `search_tools` ho nenajde**; `create_process_attachment(process_id=, file_name=, content_text= /
  content_base64=)` — jméno souboru 255 znaků; `copy_process_attachment(process_id=,
  attachment_id=, target_process_id=, on_conflict=)` — nikdy nepřepíše, čeká nejvýš 30 s;
  `create_process_chat_message(process_id=, message=, internal=, human_approved=)`;
  `send_process_email(process_id=, to=, subject=, body=, cc=, human_approved=true)` — předmět
  nejvýš 180 znaků, prostý text, bez příloh; `create_task_reminder(customer_id=, note=,
  activate_at=, target_login_id=, alerts=)`; `get_resource_availability(serman_ids=,
  date_from=, date_to=, area=)` — 1 až 10 řešitelů, nejvýš 28 dní a 600 buněk.
  Podrobná práva: čtení přílohy `MAINTENANCE_LIST.VIEW`; přiložení, chat a e-mail
  `MAINTENANCE_LIST.EDIT` k typu a kroku procesu; kopie `MAINTENANCE_LIST.VIEW` u zdroje,
  `MAINTENANCE_LIST.EDIT` u cíle a `FILE_ATTACHMENT.COPY`; připomínka `TASK_REMINDER.CREATE`,
  cizímu operátorovi navíc `TASK_REMINDER.OTHER_ASSIGN`.
- **Zákazník:** `list_customer_traffic(customer= / service=, month="RRRR-MM", group=)` — jeden
  měsíc; `list_usage_records(kind=, customer= / service=, from=, to=)` a
  `list_call_records(customer= / service=, from=, to=)` — nejvýš 31 dní; `list_calls(from=, to=,
  customer= / operator=)` a `list_missed_calls(…)` (bez `resolution`) — se zákazníkem nebo
  operátorem nejvýš 7 dní, jinak 1 den; `list_customer_consents(customer=)`;
  `list_protected_data_categories(customer=)`; `get_retention_settings()`.
- **Objednávky a sklad:** `list_stock_items(kind="devices", serial= / mac= / device= /
  warehouse=)` a `(kind="products", product= / warehouse=)` — sklady jen podle volby Mango
  `WAREHOUSE.SHOW` účtu; `list_shipments(order_ids= / customer= / package_number=)` — stránka
  nejvýš 50, externí expedient vidí jen své; `list_production_items(order_ids= /
  product= / process= / delivery_from=–delivery_to=)` nebo číslem objednávky — okno dodání
  nejvýš 31 dní.
- **Správa:** `list_operator_login_log(date_from=, date_to=, operator_id=, with_modules=)` —
  nejvýš 31 dní; `list_background_jobs(state=, ids= / object_id= / from=–to=)` — hotové běhy chtějí
  zúžení, okno nejvýš 31 dní; `resolve_text_template(template_id=, customer_id=)`.

## Další filtry

- **Historie služeb** (`list_customer_service_history`): se `customer` je to historie z karty
  zákazníka; filtry `selfcare` (jen ze samoobsluhy), `debt_recovery` (jen z vymáhání)
  a `debt_recovery_id` (jedno vymáhání) — samy výpis nezúží. Účtu s `USER.FINDETAIL.HIDE`
  vrací cenu události prázdnou (`og-mango-customer:mango-zakaznik`, oddíl 4).

## Další pole a filtry

Podle `search_tools`; úplné schéma dá vždy `search_tools`.

- **Zákazník** (`create_customer`, `update_customer`): e-maily `emails` a telefony `phones` jako
  seznam — **úprava posílá vždy celý seznam** (nahradí ho a dnešní hodnoty přes MCP přečíst
  nejde), telefony server ukládá s předvolbou 420; bankovní účet (`account_pre_num`,
  `account_num`, `account_bank`, `account_specsym`) a `iban` — účet nebo IBAN jiného aktivního
  zákazníka server odmítne. Založení a úpravu zákazníka tahle verze pluginu nevede.
- **Zařízení** (`create_device`, `update_device`): adresa, poloha GPS a vazba na adresní registr;
  napojení na nadřazené zařízení (`parent_node`, `parent_interface`, vlastní `interface`) jen při
  založení — přepojení vede `update_device_connection`. Založení a úpravu zařízení plugin nevede.
- **Filtry výpisů:** `phone` u `list_customers` (shoda koncových číslic, aspoň 6; čísla nevrací —
  hledání podle telefonu je práce s osobním údajem, jen na výslovný pokyn uživatele; chrání-li
  lokace telefony a účet k nim nemá právo, vrátí chybu přístupu — klient, oddíl 7); `paired`
  a `unassigned` u `list_payments`; `area` (adresní oblast) u `list_internal_tax_documents`,
  `list_service_definitions` a `list_discount_definitions`; `parent_id` a `parent_interface_id`
  u `list_devices`.
- **Řazení:** `order` u `list_orders` (`"O_ID:desc"`) a `list_message_log` (`"CD_ID:desc"`).
