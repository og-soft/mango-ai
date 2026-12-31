# Připojení k MCP serveru Mango

Reference skillu `mango-klient`. Čti ji, když v session chybějí nástroje Mango (`whoami`,
`search_tools`) — řekni pak uživateli, co má udělat; připojení dělá člověk, ne agent.

## Co potřebuješ

- **Účet uživatele v Mango s právem pro přístup agentů.** Podle verze Mango se jmenuje
  `MCP.ACCESS`, nebo `API.ACCESS`; které platí, řekne stránka souhlasu, když chybí. Přidělí ho
  správce Mango ve firmě uživatele. Co agent uvidí, určují práva modulů toho účtu (klient, oddíl 3).
- **Adresa serveru:** `https://api.mango.cloud/mcp/mango`. Lokaci určuje účet a argument
  `ct` u každého volání, ne adresa.

Zeptej se, ve kterém klientu uživatel pracuje, nevíš-li to, a pošli ho jen jednou cestou.

## Claude (web, desktop, Cowork)

Připojení nese plugin: v nastavení pluginu u konektoru `mango` **Connect** → přihlášení do Mango →
stránka souhlasu **Povolit**. V konverzaci konektor zapni (tlačítko **+** → Connectors).
V organizaci (Team, Enterprise) může konektory povolovat správce — nejde-li Connect, obrať se na něj.

## Claude Code

`/mcp` → konektor `mango` z tohoto pluginu → přihlášení v prohlížeči → **Povolit**. Nástroje uvidí
až nová session. Odpojení: `/mcp` → Clear authentication.

## ChatGPT (Business)

Dovednosti jsou v ChatGPT bez připojení. **Server Mango přidává správce pracovního prostoru:**
Plugins → přidat vlastní server MCP → adresa serveru výš, přihlášení OAuth (ostatní údaje si
ChatGPT načte sám). Uživatel se pak u serveru Mango připojí svým účtem v Mango a v konverzaci
vybere server i dovednosti.

## Ručně, bez konektoru z pluginu

Jen když připojení z pluginu nejde použít — jinak by byl server připojený dvakrát:

- **Claude:** Customize → Connectors → **+** → **Add custom connector** → jméno „Mango“ a adresa
  serveru výš → **Add** → **Connect**.
- **Claude Code:** `claude mcp add --scope user --transport http mango https://api.mango.cloud/mcp/mango`
  **bez hlavičky**, pak `/mcp` → `mango` → přihlášení v prohlížeči. Má-li připojení `mango`
  nastavenou hlavičku `Authorization`, přihlášení se nespustí — odeber ho
  (`claude mcp remove mango`) a přidej znovu.

## Token

Připojení tokenem v hlavičce je pro skripty a CI, ne pro práci v rozhovoru. **Token je
tajemství:** nikdy ho nechtěj do chatu, nevypisuj ho a nečti soubor, který ho nese. Pošle-li ho
uživatel do chatu přesto, nepoužij ho, řekni mu, že zůstal v záznamu konverzace, a doporuč
zneplatnit ho v portálu Mango („Moje tokeny“) a vytvořit nový.

## Když připojení nejde

- Souhlas hlásí chybějící `MCP.ACCESS` nebo `API.ACCESS` → právo přidělí správce Mango ve firmě
  uživatele.
- Přihlášení se nenabídne, skončí chybou, nebo se po čase odhlásí → zkus se připojit znovu.
- Nepomůže-li to, dotazy a hlášení chyb přijímá podpora Mango na `support@mango.cloud`. Do zprávy
  patří klient (Claude, ChatGPT), čas a znění chyby — nikdy heslo, token ani údaje zákazníků.
