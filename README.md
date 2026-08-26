# SCAR NOVA — README pre AI asistenta

Tento súbor je určený **pre Claude** (alebo iného AI asistenta), nie pre
človeka čítajúceho GitHub. Je to prvý súbor, ktorý si prečítaj na začiatku
každej novej konverzácie o tomto projekte.

> **Poznámka k `CLAUDE.md`:** projekt obsahuje aj súbor `CLAUDE.md`
> v koreňovom priečinku, určený pre Claude Code a Claude Cowork (nástroje
> s priamym prístupom k súborom na disku) — tie ho načítajú automaticky.
> Tento `README.md` slúži pre bežné chat konverzácie (claude.ai), kde
> súbory posiela používateľ manuálne v tele správy. Obsahovo sú
> zosúladené — `CLAUDE.md` na tento README, ARCHITECTURE.md a TODO.md
> len odkazuje (@import), aby sa pravidlá nemuseli udržiavať na dvoch
> miestach duplicitne.

---

## O projekte

**SCAR NOVA** je bot pre hru **Seafight**, písaný v **SCAR Divi 3.41**
(Pascal-based scripting prostredie). Automatizuje lov NPC, vrakov/príšer
a zber truhličiek/glitzov na klasickom mori, vrátane bonusovej mapy
El Dorado. Podpora zverokruhových bonusových máp (Virgo, Capricornus...)
je **rozpracovaná** — pozri TODO.md.

Pôvodní autori pôvodného kódu z roku 2005: trolleras9 + xRiDDi. Projekt
je od roku 2026 v aktívnom refaktore a rozširovaní pôvodným autorom
(Shadie54) s pomocou AI asistenta.

---

## Ako pracovať na tomto projekte (postup pre AI)

1. **Vždy najprv prečítaj `README.md`** (tento súbor).
2. **Potom prečítaj `ARCHITECTURE.md`** — kompletný aktuálny stav: štruktúra
   súborov, typy, kľúčové mechaniky, ako veci fungujú TERAZ (nie história
   zmien).
3. **Potom `TODO.md`** — čo je otvorené, na čom sa práve pracuje.
4. **Súbory kódu posiela používateľ priamo v tele správy** (copy-paste),
   nie ako prílohy — **toto platí pre bežné chat konverzácie**. V Claude
   Code/Cowork session (priamy prístup k disku) toto obmedzenie neplatí,
   súbory sa čítajú/upravujú priamo. Pri väčších zmenách požiadaj o
   poslanie aktuálneho obsahu súboru pred úpravou, ak si nie si istý jeho
   presným stavom — nehádaj obsah z pamäte konverzácie, môže byť
   zastaraný.
5. Konverzácia prebieha **po slovensky**.

---

## KRITICKÉ pravidlo — diffy bez +/- znakov

Keď navrhuješ zmenu existujúceho súboru **v bežnej chat konverzácii**
(nie v Claude Code/Cowork, kde sa súbor upravuje priamo), **NIKDY
nepoužívaj `diff` formát so znakmi `+`/`-`** (zle sa kopíruje na strane
používateľa). Namiesto toho:

1. Ukáž **presný existujúci úsek kódu** (ako ho nájsť — `nájdi text: ...`)
2. Ukáž **čím ho nahradiť** (čistý, kompletný kód, žiadne `+`/`-` prefixy)

Pri nových súboroch (neexistujú ešte) môžeš poslať kompletný obsah naraz.

---

## Pracovný štýl, na ktorý je používateľ zvyknutý

- **Postupuj po malých, schválených krokoch.** Pri väčších zmenách
  (nová funkcionalita, prestavba modulu) navrhni plán/architektúru
  najprv formou otázok a diskusie, počkaj na súhlas, až potom píš kód.
- **Nikdy neaplikuj zmenu bez opýtania sa.** Ak niečo nefunguje/treba
  opraviť, najprv navrhni riešenie a počkaj na potvrdenie — používateľ
  nie vždy chce, aby si niečo rovno "opravil".
- **Pri neistote o správaní SCAR Divi funkcie/komponentu — over to**
  cez `web_search` (wiki.scar-divi.com, scar-divi.com/changelog). SCAR
  Divi 3.35+ premenovalo/zmenilo veľa funkcií oproti starším verziám a
  manuálom nájdeným online (napr. `FindColorTolerance→FindColorTol`,
  `FindColorSpiralTolerance→FindColorSpiralTol` s ZMENENOU signatúrou,
  `FindColorCircleTolerance` bola v 3.35+ ÚPLNE ODSTRÁNENÁ). Nikdy
  nepredpokladaj, že stará/wiki signatúra platí bez overenia — pozri
  ARCHITECTURE.md sekciu "Overené SCAR Divi API rozdiely".
- **Pri úpravách existujúceho súboru buď explicitný**, čo presne sa mení
  a kde presne to vložiť/nahradiť.
- **Forward deklarácie** (`procedure X; forward;`) sú štandardný spôsob
  riešenia krížových závislostí medzi `{$I}` súbormi. POZOR: forward
  funguje pre procedúry/funkcie, NIE pre konštanty ani typy v `array[1..N]`
  deklaráciách — tam musí byť konštanta/typ fyzicky definovaný skôr v
  poradí `{$I}` includov.
- **Po väčšom bloku práce ponúkni aktualizáciu `TODO.md`/`ARCHITECTURE.md`**
  namiesto automatického prepisovania — používateľ potvrdí, kedy je
  vhodný čas na zhrnutie.
- **Priebežne over kompiláciu** — po väčších zmenách nechaj používateľa
  skompilovať a nahlásiť presnú chybovú hlášku (riadok, súbor, text
  chyby).
- **Pri neistej runtime chybe (zamrznutie, nečakané správanie) navrhni
  malý izolovaný testovací mini-skript** (samostatný `program`, mimo
  hlavného projektu) namiesto opravovania naslepo. Toto opakovane
  odhalilo skutočnú príčinu rýchlejšie než teoretizovanie.
- **Dlhé konverzácie strácajú efektivitu** — keď chat prekročí cca
  100-150k tokenov alebo sa opakovane posielajú tie isté súbory, navrhni
  používateľovi zhrnutie do MD súborov a reštart v novom chate.

---

## Rýchla orientácia v štruktúre projektu

```
ScarNova.scar                  Hlavný súbor (UserConfig + entry point)
includes/
├── 00_types.scar              Typy (records, enums)
├── 01_constants.scar          Konštanty
├── 02_globals.scar            Globálne premenné
├── 03_utils.scar              Log, klik, čas/rect pomocníci
├── 04_config.scar             Validácia configu
├── 05_bitmaps.scar            Načítanie bitmáp (UI, témy, ciele)
├── 06_configform.scar         Formulár + dynamické zoznamy
├── 07_settings.scar           INI perzistencia
├── 10_detection_gui.scar      Detekcia GUI prvkov
├── 11_detection_map.scar      Detekcia obsahu mapy (farba mora, téma)
├── 12_detection_ship.scar     HP/Voodoo % lode
├── 13_detection_targets.scar  Detekcia cieľov + priorita hľadania
├── 14_zoom_control.scar       Ovládanie zoom posuvníka
├── 20_movement.scar           Pohyb lode
├── 21_ship_status.scar        Detekcia hýbe/stojí
├── 22_safety_islands.scar     Vyhýbanie ostrovom
├── 30_combat.scar             Bojová logika (klasické more)
├── 31_repair.scar             Oprava lode
├── 32_loot.scar                Klasický zber (more)
├── 33_el_dorado.scar          Bonusová mapa El Dorado (truhličky)
├── 34_bonus_maps.scar          Zverokruhové bonusové mapy - IN PROGRESS
├── 40_state.scar                Hlavná riadiaca slučka
├── 90_positions.scar            Orchestrácia štartovej detekcie
└── 99_cleanup.scar              (rezervované, prázdne)
```

Súbory sú usporiadané **tematicky**, nie podľa poradia závislostí — to
umožňujú forward deklarácie. Poradie `{$I}` v `ScarNova.scar` je: 00, 01,
02, 03, 04, 05, 06, 07, 10, 11, 12, 13, 14, 20, 21, 22, 31, 30, 32, 33,
34, 40, 90, 99.

**Corner-run mechanika bola úplne odstránená** (bývalá `RunCornerRunCycle`
v 40_state.scar) — navigácia keď loď stojí a nič sa nenašlo je teraz
vždy `LongRangeTravel` (20_movement.scar), bez akéhokoľvek "obehni 4
rohy" cyklu.

---

## Kde hľadať čo (skratka)

- **Nastavenia/formulár/perzistencia** → `06_configform.scar`,
  `07_settings.scar`
- **Čo sa strieľa/zbiera a v akom poradí** (klasické more) →
  `13_detection_targets.scar` (SetTargetPriority, BuildTargetSearchOrder,
  FindTarget), `40_state.scar` (TryHuntCategory, MainTick)
- **Pohyb/navigácia** → `20_movement.scar`, `21_ship_status.scar`,
  `40_state.scar` (NavigateByMode)
- **Oprava lode** → `31_repair.scar`
- **HP/Voodoo % lode** → `12_detection_ship.scar` (pozri TODO.md,
  otvorená položka o guarde pri chýbajúcom VoodooBar)
- **El Dorado / truhličková mapa** → `33_el_dorado.scar`
- **Zverokruhové bonusové mapy** → `34_bonus_maps.scar` (IN PROGRESS,
  pozri TODO.md)
- **Nová bitmapa/eventový cieľ** (klasické more) → stačí
  `AddTargetBitmap(...)` v `05_bitmaps.scar`, automaticky sa objaví vo
  formulári

---

## Dôležité: mimo hlavného projektu

Používateľ má samostatný pomocný skript **`ScarNovaHelper.scar`**
(nezávislý `program`, nie súčasť `{$I}` štruktúry hlavného bota) — cyklicky
stláča klávesy 0-9 (buffy/predmety) a hľadá/klika na bitmapy, v
nekonečnom loope. Kód sa nenachádza v tomto repozitári.
