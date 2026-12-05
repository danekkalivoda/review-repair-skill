---
name: review-repair
description: Nezávislé review hotových Git změn v čerstvém kontextu a následné opravy potvrzených chyb přes subagenty. Hlavní agent jen řídí a ověřuje. Použij na /review-repair, "review and repair", "zrevíduj a oprav", nebo když má dokončenou práci zkontrolovat více nezávislých kontrolorů a chyby rovnou opravit. Ne pro audit celé aplikace.
argument-hint: "[scope] [reviewers=mix|N] [fix=ask|yes|no] [rounds=N]"
---

# Review & Repair

Cíl: najít a opravit potvrzené chyby ve vybraných změnách a doložit výsledek.
Hlavní agent je **orchestrátor**: čte kód, posuzuje nálezy, zadává práci a kontroluje
skutečné diffy. Projektové soubory nemění, Git index ani historii nemění. Do scratchpadu
smí ukládat snapshoty a poznámky. Kontroly (testy, typecheck, lint) smí spouštět sám.

Spuštěním skillu uživatel review už nařídil. **Review spusť hned, bez potvrzování.**
Jediná otázka padne až po review: jestli opravovat (viz krok 4).

## 1. Připrav podklad

Parametry vezmi ze zprávy nebo z argumentů skillu (volný text i `parametr=hodnota`),
zbytek doplň:

| Parametr | Výchozí | Význam |
| --- | --- | --- |
| `scope` | `uncommitted` | `uncommitted`, `unstaged`, `staged`, commity, range `A..B`, `since <ref>`, časový výběr |
| `reviewers` | `mix` | Výchozí mix (viz krok 2) nebo vlastní počet `N` nezávislých kontrolorů |
| `reviewer_model` | nejsilnější | Viz níže; uživatel může jmenovat jiný |
| `fix` | `ask` | `ask` = po review se zeptej; `yes` = oprav bez ptaní; `no` = jen report |
| `rounds` | `3` | Nejvýš tolik vln oprav, každá končí kontrolou |

**Nejsilnější model** nikdy nepiš natvrdo. Přečti ho z tabulky Jeva, ať se s ní posouvá:

```bash
python3 -c "import json,os;t=json.load(open(os.path.expanduser('~/.agents/skills/jev/models.json')))['tiers'];c=max(t,key=lambda x:x['tier'])['claude'];print(' '.join([c['model']]+c.get('fallback',[])))"
```

Vypíše modely od nejsilnějšího (např. `fable opus`). První předávej jako `model` v Agent
tool. Když spuštění selže, protože model v tomto předplatném není, použij další v pořadí
a drž se ho do konce běhu. Když soubor chybí, použij `opus`. Použitý model uveď v závěru.

Read-only příprava:
- Načti instrukce repozitáře (`CLAUDE.md`, `AGENTS.md` a soubory, na které odkazují).
- Zjisti kořen repa, větev, HEAD, stav indexu a worktree.
- Urči přesný scope podle [Git scope](references/git-scope.md).
- Prázdný scope: oznam to jednou větou a skonči.
- Konflikty, rozbitá historie nebo nejasný ref: zeptej se, jinak nepokračuj.

Pak vypiš jeden krátký řádek, co běží (repo, větev, scope, počet souborů, kontroloři, model)
a rovnou pokračuj. Nejde o otázku.

## 2. Zafixuj podklad a spusť review

Ulož do scratchpadu **baseline**: HEAD, výstup `git status --porcelain=v2 -z`, diff scope
a otisk (`git hash-object`) každého souboru ve scope. Podle baseline později oddělíš
původní práci od oprav a poznáš cizí souběžné změny (**drift**). Všichni kontroloři čtou
stejný stav. Zpráva postavená na jiném stavu se neslučuje; dotčené review zopakuj.

Pokud existuje `~/.config/review-repair/local.md`, přečti ho a přidej kontrolory a pravidla,
která definuje; jinak použij výchozí mix: nejsilnější Claude `rr-reviewer` kontrolory,
vestavěný `/code-review` a `conformance-review` (pokud je nainstalovaný). Pro externí
read-only kontrolory použij šablonu [references/review-spec.md](references/review-spec.md).

Spusť všechny kontrolory **paralelně a navzájem slepě** (nevidí závěry ostatních).
Pro Claude subagenty použij `subagent_type: "rr-reviewer"` (nemá nástroje pro zápis),
`model` = `reviewer_model`. Když typ `rr-reviewer` není k dispozici, použij
`general-purpose` a na začátek zadání dej celý text z [agents/rr-reviewer.md](agents/rr-reviewer.md)
bez hlavičky. Pokud některý kontrolor z `local.md` není dostupný, nahraď ho `rr-reviewer`
subagentem a uveď to v závěrečné zprávě. Každý čte celý scope a relevantní okolní
kód; u více `rr-reviewer` kontrolorů rozděl důrazy:

1. Funkční správnost, stavové přechody, hraniční případy.
2. Kontrakty, integrace, oprávnění, konzistence dat.
3. Regrese, soulad se zadáním a konvencemi repa, mezery v testech.

Při jiném počtu důrazy sluč nebo rozděl.

Zadání kontrolora obsahuje: cestu k repu a jeho instrukce, baseline (HEAD, přesné příkazy
pro diff), scope a výjimky, co měla práce udělat (zadání uživatele, známá rozhodnutí z této
konverzace), jeho důraz, a tento kontrakt výstupu:

> Vrať jen konkrétní chyby způsobené vybranými změnami. U každé uveď závažnost P0–P3,
> soubor:řádek, spouštěcí scénář, dopad, důkaz z kódu a minimální návrh opravy.
> Neověřené hypotézy a blokované kontroly dej zvlášť. Uveď, co jsi přečetl a jaké kontroly
> jsi skutečně spustil. Stylistické preference, staré vady mimo změny a schválené chování
> nehlas. Když nic nenajdeš, napiš výslovně "žádné nálezy" a co jsi prošel.

Prázdná, useknutá nebo nesrozumitelná odpověď **není čisté review**. Kontrolora pusť znovu
se stejným nastavením, nebo v závěru přiznej neúplné pokrytí.

## 3. Ověř nálezy

- Sluč duplicity podle příčiny. Dej nálezům stabilní ID (`R1`, `R2`, ... pro chyby; nálezy
  z `conformance-review` zařaď do vlastní skupiny **Standardy a zadání** (`standards` / `spec`)
  s ID `C1`, `C2`, ... a ověř je stejným postupem).
- Každý nález ověř sám čtením kódu a souvisejících kontraktů. Shoda kontrolorů není důkaz.
- Stav: `confirmed`, `refuted`, `unclear`, `needs-decision`.
- Závažný `unclear` (P0/P1) nech cíleně prověřit čerstvým `rr-reviewer` s reviewer_model.
- `needs-decision` = chybí produktové rozhodnutí. To patří uživateli.
- `refuted` nálezy jdou na **seznam zamítnutých**. Každý další kontrolor ho dostane
  a tyto věci znovu neotvírá.

## 4. Ukaž výsledek review a zeptej se na opravy

Ukaž uživateli tabulku nálezů (chyby + odděleně **Standardy a zadání**): ID, závažnost/osa,
soubor:řádek, jedna věta o chybě, stav.

- Žádný `confirmed`: skonči závěrečnou zprávou (krok 7).
- `fix=no`: skonči závěrečnou zprávou.
- `fix=yes`: oprav všechny `confirmed` bez ptaní.
- `fix=ask`: jedna otázka přes AskUserQuestion. Okno s otázkou zakryje text nad ní,
  proto nálezy dej **přímo do otázky**: do `preview` u první možnosti vlož celou tabulku
  (ID, závažnost, soubor:řádek, jedna věta) a v textu otázky je vyjmenuj krátce.
  Možnosti: opravit všechny potvrzené (doporučeno), jen P0–P1, nic neopravovat. `needs-decision` nálezy dej do stejné otázky
  jako samostatné body jen tehdy, když bez rozhodnutí nejde opravit nic dalšího;
  jinak je jen vypiš.

## 5. Deleguj minimální opravy

- Rozděl vybrané nálezy do balíčků. Každý balíček **výhradně vlastní** své soubory.
  Paralelně běží jen balíčky bez společných souborů, ostatní postupně.
- Všechny balíčky jedné vlny pošli najednou přes Jev (`~/.agents/skills/jev/route.py`,
  postup podle skillu `jev`) a spusť opraváře s modelem, který vrátí.
  Brief pro Jev: cíl, soubory, hotovo když. Bez slov o obtížnosti.
- Opravář dostane: ID nálezů s ověřeným scénářem, baseline, povolené soubory,
  akceptační kritéria, relevantní existující kontroly a pravidla repa pro subagenty.
- Pravidla pro opraváře:
  - Před zápisem ověř, že nález i podklad stále platí.
  - Jen minimální oprava. Žádné vedlejší refaktory, žádné nové závislosti.
  - Zachovej původní práci uživatele a cizí změny v souborech.
  - Potřebuješ další soubor? Ohlas to a čekej. Orchestrátor smí přidat nutný test
    nebo místo volání; širší rozšíření schvaluje uživatel.
  - Test přidej jen pro změněné chování bez dostatečného pokrytí.
  - Nestaguj, necommituj, nestashuj, neresetuj, nepushuj. Opravy zůstávají v worktree,
    i když se reviewovaly staged změny nebo commity.
  - Další agenty nespouštěj.
  - Vrať: opravená ID, změněné soubory, spuštěné příkazy a jejich výsledky, zbylé nejistoty.

## 6. Zkontroluj opravy

Po každé vlně:
1. Sám přečti skutečný přírůstek diffu proti baseline. Souhrn opraváře nestačí.
2. Ověř: nálezy splněné, původní práce a index beze změny, balíčky si neškodí, žádný drift
   (otisky souborů mimo opravy sedí s baseline; při cizí změně zastav dotčený balíček
   a vyřeš to bez přepsání cizí práce).
3. Spusť nejlevnější relevantní kontroly (cílené testy, typecheck dotčeného balíčku).
4. Jeden čerstvý `rr-reviewer` s reviewer_model ověří všechny opravy a jejich interakce.
   Dostane baseline, stav po opravách, potvrzené nálezy, kritéria a seznam zamítnutých.
   Soudí podle kódu a výsledků kontrol, ne podle sebehodnocení opravářů.
5. Chybná oprava nebo nevyřešený nález jde zpět **stejnému opraváři** přes SendMessage
   s konkrétním důkazem. To je nová vlna.

Vlna = opravy + kontrola. Každá úprava po kontrole zahajuje další vlnu a ruší dřívější
"čisto". Po `rounds` vlnách skonči se seznamem nevyřešeného; další kola schvaluje uživatel.
Stejný blokátor dvakrát bez nové informace: zastav ten balíček.

## 7. Závěrečná zpráva

Hotovo je, když všichni kontroloři pokryli scope, všechny vybrané potvrzené chyby jsou
opravené a přijaté finálním kontrolorem, relevantní kontroly prošly a nesouvisející práce
zůstala netknutá. Limit kol nikdy nevydávej za hotovo.

Zpráva uvede:
- scope, skutečně použité modely, počty agentů a případný fallback,
- opravené nálezy, neopravené (a proč), zamítnuté (odděleně chyby a `conformance-review`),
- spuštěné kontroly a jejich výsledky, co ověřit nešlo,
- u staged scope: index dál obsahuje původní stav, opravy je třeba nastagovat.

Rozliš chybu nenalezenou, opravenou a neověřenou. Netvrď, že funguje celá aplikace.
