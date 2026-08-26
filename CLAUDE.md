# SCAR NOVA — projektová pamäť pre Claude Code

Toto je Seafight bot písaný v SCAR Divi 3.41 (Pascal-based skriptovanie).
Nasleduje presne rovnaký pracovný postup, aký doteraz platil v manuálnych
chat konverzáciách (claude.ai) — teraz sa už nemusí opakovať na začiatku
každej session, lebo tento súbor sa načíta automaticky.

## Povinné čítanie pri štarte

@README.md
@ARCHITECTURE.md
@TODO.md

Vždy dodržuj postup z README.md v tomto poradí: README → ARCHITECTURE →
TODO. ARCHITECTURE.md popisuje AKTUÁLNY stav (nie históriu zmien) —
dôveruj mu viac než vlastným predpokladom z tréningových dát o SCAR Divi.

## Kritické pravidlá (nikdy neporušiť)

- **Nikdy neaplikuj zmenu bez opýtania sa a bez súhlasu**, pokiaľ
  používateľ výslovne nepovie inak. Pri väčších zmenách (nová
  funkcionalita, prestavba modulu) najprv navrhni plán/architektúru
  formou otázok a diskusie, počkaj na súhlas, až potom uprav súbory.
- **Postupuj po malých, schválených krokoch** — nie veľké súhrnné zmeny
  naraz, ak si nie si istý, že používateľ chce presne toto.
- **Pri neistote o správaní SCAR Divi funkcie/komponentu — over to cez
  web search** (wiki.scar-divi.com, scar-divi.com/changelog). SCAR Divi
  3.35+ premenovalo/zmenilo veľa funkcií oproti starším manuálom nájdeným
  online. Nikdy nepredpokladaj, že stará/wiki signatúra platí bez
  overenia — pozri ARCHITECTURE.md sekciu "Overené SCAR Divi API
  rozdiely".
- **Pri neistej runtime chybe (zamrznutie, nečakané správanie,
  crash) navrhni malý izolovaný testovací mini-skript** (samostatný
  `program`, mimo hlavného projektu) namiesto opravovania naslepo.
  Toto opakovane odhalilo skutočnú príčinu rýchlejšie než teoretizovanie
  — pozri ARCHITECTURE.md sekciu "Scroll problém a jeho riešenie" ako
  príklad, koľko slepých pokusov predchádzalo finálnemu riešeniu.
- **Forward deklarácie** (`procedure X; forward;`) fungujú pre
  procedúry/funkcie, NIE pre konštanty ani typy v `array[1..N]`
  deklaráciách — tam musí byť konštanta/typ fyzicky definovaný skôr
  v poradí `{$I}` includov.
- **Po väčšom bloku práce ponúkni aktualizáciu TODO.md/ARCHITECTURE.md**
  namiesto automatického prepisovania — používateľ potvrdí, kedy je
  vhodný čas na zhrnutie.
- **Priebežne over kompiláciu** — po väčších zmenách nechaj používateľa
  skompilovať v SCAR Divi (Claude Code nemá priamy prístup ku
  kompilátoru) a nahlásiť presnú chybovú hlášku (riadok, súbor, text
  chyby).

## Overené poučenia — nehľadať znova

- `TScrollBox` je na Win32 nespoľahlivý pri manuálnom scrollovaní.
  Nový dynamický zoznam → použiť `TPanel` + stránkovanie, NIE
  `TScrollBox`. Pozri ARCHITECTURE.md, sekcia "Scroll problém a jeho
  riešenie".
- Dynamické zoznamy s mazaním/pridávaním → **pool/data separation**
  pattern (kontrolky vytvorené raz, dáta bez referencií na objekty,
  žiadne presúvanie referencií medzi slotmi). Toto je teraz vzor pre
  celý projekt.
- `TComboBox.Create` aj modifikácia existujúceho `TComboBox`
  (`.Items`, `.ItemIndex`) mimo `ThreadSafeCall` = deadlock riziko.
  `TCheckBox`/`TLabel`/`TButton` sú v poriadku aj mimo `ThreadSafeCall`.
- Priame programové priradenie `.ItemIndex` **nevyvoláva `OnChange`** —
  ak treba reagovať aj na programovú zmenu, zavolaj refresh logiku
  ručne.
- Ďalšie SCAR Divi špecifiká (premenované funkcie v 3.35+, UInt64
  neexistuje, TImage/TPanel poznatky) — pozri ARCHITECTURE.md, sekcia
  "Overené SCAR Divi API rozdiely".

## Konverzácia

Komunikuj po slovensky (rovnako ako doterajšie chat konverzácie).

## Mimo repozitára

`ScarNovaHelper.scar` (samostatný pomocný skript, cyklické buffy/itemy)
existuje, ale NIE JE súčasťou tohto repozitára ani `{$I}` štruktúry.
