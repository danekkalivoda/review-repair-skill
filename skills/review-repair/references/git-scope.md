# Přesný Git scope

Čti při přípravě a zafixování rozsahu. Okolní kód je kontext, ne rozšíření toho, co se smí
opravovat. Příkazy níže jsou read-only. Cesty předávej za `--`; při programovém zpracování
používej NUL oddělovače (`-z`).

## Uncommitted (výchozí)

- Vše, co ještě není v commitu: staged, unstaged i nové neignorované soubory.
- Základ je HEAD, cíl je worktree: `git diff HEAD --no-ext-diff --no-textconv --`.
- Nové soubory: `git ls-files --others --exclude-standard -z` a jejich obsah.
- Repo bez HEAD: základ je prázdný strom.

## Unstaged

- Základ je index, cíl je worktree: `git diff --no-ext-diff --no-textconv --`.
- Nové soubory se nepočítají, pokud je uživatel výslovně nezmíní.
- Staged změny ve stejných souborech jsou základ, ne předmět review.

## Staged

- Základ je HEAD, cíl je index: `git diff --cached --no-ext-diff --no-textconv --`.
- Kontrolovanou verzi čti přes `git show :cesta`, okolní soubory také z indexu.
  Pozdější unstaged změny nevydávej za staged obsah.
- Test nad worktree nedokazuje správnost indexu, pokud se liší. Pro izolované ověření
  nech subagenta vytvořit snapshot indexu mimo repo (`git checkout-index --prefix=<dir>/ -a`).
  Nepřepínej větev, nestashuj.
- Opravy jdou do worktree. Oprava přítomná jen v unstaged části znamená "staged nález
  opraven ve worktree", ne "index opraven". Řekni, že je třeba ji nastagovat.

## Commity, range a časové výběry

- Symbolické reference převeď na plná SHA. `A..B`: `A` vyloučeno, `B` zahrnuto.
  `since <ref>`: `git diff <ref>...HEAD` (proti merge-base) a commity `git log <ref>..HEAD`.
- Časový výběr: commity dosažitelné z HEAD, bez filtru autora, bez `--all`, podle
  committer time v časovém pásmu uživatele. "Dnes a včera" = od včerejší půlnoci včetně
  do zítřejší půlnoci bez ní. Načti `git log HEAD --format='%H%x09%ct%x09%cI%x09%s'`
  a filtruj epochy; na `--since` nespoléhej. V úvodním řádku ukaž hranice a seznam commitů.
- Nesouvislý výběr nenahrazuj diffem `nejstarší^..HEAD` (přibral by cizí commity).
  Kontroluj patche vybraných SHA proti rodičům a jejich dopad v HEAD.
- Merge commit: ukaž rodiče a použij první rodič jako bázi; tiše ho nevynechávej.
  Root commit: prázdný strom.
- Nález, který už v HEAD neexistuje, označ jako vyřešený bez opravy.
- Aktuální staged/unstaged změny nejsou součást review commitů, ale chraň je při opravách.
  Opravy zůstávají unstaged, historie se nepřepisuje.

## Drift

Před review zaznamenej HEAD, index, scope a otisky všech souborů použitých jako důkaz.
Při změně zprávy z různých verzí neslučuj; dotčené review zopakuj nad novým stavem.
Shoda seznamu cest není shoda obsahu. Submoduly: změna gitlinku neopravňuje k zásahům
do vnořeného repa.
