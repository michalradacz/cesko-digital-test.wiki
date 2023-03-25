Issues se překládají jako problémy, ale časem se z nich staly spíš úkoly na steroidech. Každý nástroj GIT má nějaký mechanismus issues a ty jsou si dost podobné jen s drobnými funkčními výjímkami.

## Co a jak k issues

- V každém repository (pokud to není v konfiguraci vypnuté) jsou [Issues](https://github.com/michalradacz/cesko-digital-test/issues/). To jsou íúkoly a problémy a zadání práce.
- Každý Issue může mít několik podrobností:
    - Název a číslo, třeba #2a tím číslem je vždy identifikován, na rozumných GIT nástrojích se na něj lze kdekoliv odkazovat prostým napsáním <code>#2</code> a nebo pokud tohle nefunguje, tak <code>repo/issues/2</code>.
    - Popis respektive velký prostor pro text či média či kód jakéhokoliv druhu, všechny nástroje podporují MarkDown a některé i OrgMode či RST, může tam být i odkaz a spousta dalších věcí (viz dále)
    - Přiřazení (Assigned to), může být přiřazen jednomu či více uživatelům repository a ten je pak vidí v [My assigned issues](https://github.com/issues/assigned), i když uzavřít je může defacto kdokoliv s právy příspěvku do repository.
    - Issue může být v rámci milníku, repository má [Přehled milníků](https://github.com/michalradacz/cesko-digital-test/milestones) které se dá rychle vyvolat URL <code>repo/milestones</code> a je to taková kategorizace úkolů podle projektu, nebo třeba podle release, apod.
    - Issue může být svázaný s konkrétním pull-requestem
    - Issue má vlastní vlákno komentářů
    - Issue má jeden či více tagů (Labels), tagy můžete použít libovolně, nejen na třídění dle typu úkolu. Narozdíl od jediného milníku může být více tagů. Repository má [přehled tagů](https://github.com/michalradacz/cesko-digital-test/labels) přístupný přes <code>repo/labels</code> - pozor neplést si s <code>repo/tags</code> což jsou tagy k releases.
- Issue je buď otevřený (Open), nebo uzavřený (Close), kdy uzavřené se počítají jako vyřešené či splněné, zkrátka neaktivní. Uzavřít jej může kdokoliv s oprávněním, ve vyšších verzích GitLabu lze nastavit specifické oprávnění pro tuhle funkci, GitHub bohužel tohle nemá.
- Issue se může skládat z dalších Issues a tedy je úkol vázán na podúkoly, jako v [tomto úkolu](https://github.com/michalradacz/cesko-digital-test/issues/2) kdy dokonce nástroj sleduje splnění podúkolů a jejich průběh, to je užitečné.
- Opravdu dobrý GIT pomáhá s tvorbou Issues a s úpravou jejich obsahu různým kontextovým našeptáváním.

👉 Co si ukážeme

1. Jak se vytváří issue, jak je to s milníky a jak issue vypadá
2. Jak se v rámci issue dělají podúkoly a k čemu je to dobré
3. Co vše vám nástroj umí našeptávat v MarkDown editoru issue