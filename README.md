# Mango od OG Soft pro Claude a ChatGPT

Balíček pro zákazníky systému **Mango** od OG Soft — poskytovatele internetu s vlastní lokací
v Mango. AI asistent s ním pracuje s vašimi daty v Mango pod vaším účtem: tikety, karta zákazníka,
služby, objednávky, billing a síť. Do Mango zapisuje jen po vašem potvrzení.

Bez účtu v Mango balíček nic nezpřístupní. Repozitář neobsahuje žádné přihlašovací údaje.

## Jak ho přidat

Potřebujete účet v Mango s právem pro přístup agentů (`API.ACCESS`, v novější verzi Mango
`MCP.ACCESS`). Přidělí ho správce Mango ve vaší firmě.

- **Claude (web a desktop):** přidejte katalog `og-soft/mango-ai`, z něj plugin
  „Mango od OG Soft“ a u konektoru `mango` se přihlaste účtem v Mango.
- **Claude Code:** `/plugin marketplace add og-soft/mango-ai`, pak
  `/plugin install og-mango-customer@mango-ai` a přihlášení přes `/mcp`.
- **ChatGPT Business:** správce pracovního prostoru naimportuje katalog `og-soft/mango-ai`
  a server `https://api.mango.cloud/mcp/mango` přidá zvlášť jako vlastní server MCP. Z katalogu tam
  přijdou jen dovednosti, ne připojení.

Verzi najdete v detailu pluginu. Obsah se do repozitáře nahrává automaticky s každou novou verzí.

## Kam se obrátit

Dotazy a hlášení chyb posílejte na **support@mango.cloud**. Issues ani úpravy v tomto repozitáři
nepřijímáme. Do zprávy nepište hesla, tokeny ani údaje svých zákazníků.

© OG Soft s.r.o. Všechna práva vyhrazena. Balíček je určený zákazníkům systému Mango.
