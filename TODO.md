# TODO / Otvorené veci

## ✅ Funguje spoľahlivo (netreba sa vracať, iba ak used nahlási bug)

- Klasické more: lov NPC/Monsters, zber Loot, podľa `Config.HuntPriority`
- Formulár (6 záložiek: Hlavne, Quickbelt, NPC, Monsters, Loot, BM),
  perzistencia do `settings.ini`
- El Dorado (truhličková mapa)
- Oprava lode (priebežná aj núdzová)
- Detekcia mapovej témy, zoom ovládanie
- Vstup na zverokruhovú bonusovú mapu (`TryEnterBonusMap`) — countdown
  detekcia, MapTheme rozpoznanie po teleporte
- Event-based bitmapy (EventName filter) — dropdown "Event" na
  záložkách NPC/Monsters/Loot, bitmapy fyzicky rozdelené do
  `includes\bitmaps\*.scar` (Civil_War, Jolly_Roger_Day zatiaľ)
- Quickbelt systém (záložka Quickbelt) — 10 slotov (1-9, 0), kategórie
  Ammo/Harpoon/Use on Others/Use on Yourself/Misc/Bonus Map, ~100
  položiek v master zozname (opravené podľa in-game screenshotov),
  perzistencia do settings.ini, farebné rozlíšenie kategórií, reset
  tlačidlo
- **TTargetLoadout (Fáza A) — HOTOVÉ.** NPC/Monsters/Loot riadky
  rozšírené o Steal/Board/Follow/Bastion checkboxy, živú muníciu a
  živý item-checklist z Quickbeltu, s obojsmerným live-refreshom
  (zmena na Quickbelt tabe sa okamžite premietne do všetkých troch
  záložiek a naopak). Perzistencia do settings.ini. Podrobný popis
  implementácie v ARCHITECTURE.md, sekcia "TTargetLoadout". Steal/
  Board/Bastion sú zatiaľ len UI bez reálnej logiky (Fáza B).
- **`TDynList` (NPC/Monsters/Loot) aj `TBonusMapListUI` (BM) — nový
  pool/data pattern namiesto `TScrollBox`.** `TScrollBox` sa ukázal
  ako nespoľahlivý pri manuálnom scrollovaní (podrobne v
  ARCHITECTURE.md, sekcia "Scroll problém a jeho riešenie") — nahradené
  fixným `TPanel` + stránkovaním (NPC/Monsters/Loot) alebo jedným
  fixným panelom bez stránkovania (BM, max 10 položiek). Toto je teraz
  vzorový prístup pre akýkoľvek budúci podobný dynamický zoznam.

---

## 🟡 ODLOŽENÉ — Bonusové mapy (34_bonus_maps.scar), boj po vstupe

**Kontext:** Vstup na BM arénu funguje. Problém je **boj/pohyb PO
vstupe** (`RunBonusMapLoop` a súvisiace funkcie). Táto téma bola
odložená v prospech Quickbelt/TTargetLoadout práce — teraz keď je
Fáza A hotová, toto je najbližší veľký kandidát na pokračovanie.

**Čo bolo vyskúšané a zamietnuté / nefunguje dobre:**
- Port logiky z dvoch starých referenčných Seafight botov (BonusMapBot
  v1.9.1, nemecký "New" bot) — oba merali vzdialenosť k NPC len na
  minimape (Manhattan/euklidovská, rádovo 4-8px), ústup podľa kvadrantu
  polohy lode. Toto je naportované (`GetShipQuarterOnMinimap`,
  `IsNPCTooCloseOnMinimap`, `BMRetreatByQuarter`), ale v praxi:
  - Keď NPC obkľúčia loď zo všetkých strán (bežné vo vlnách), bot
    ústupuje opakovane bez efektu — vidno v logu desiatky opakovaní
    "NPC príliš blízko, ústup - kvadrant X" bez pokroku.
  - Detekcia "loď stojí" (`IsShipStationaryQuick`) niekedy vráti
    kvadrant 0 (loď sa na minimape nenašla) opakovane.
- Detekcia smrti NPC cez Attack tlačidlo NEFUNGUJE na BM (nepreblikáva
  sa, na rozdiel od klasického mora) — aktuálne obídené jednoduchým
  cyklickým N+F bez podmienky (kopíruje vzor starých botov), ale toto
  je len provizórne, nie skutočné riešenie.

**Používateľove pozorovanie zo screenshotov (referencia pre nový
algoritmus):** keď je loď obkľúčená NPC zo všetkých strán, správna
taktika je presunúť sa smerom s NAJMENŠOU hustotou NPC (do rohu/na jednu
stranu), aby sa všetky NPC "zoradili" na jednu stranu a dali sa
kontrolovane odstreľovať, namiesto chaotického ústupu na všetky strany.

**Rozhodnutie:** Používateľ chce **navrhnúť úplne vlastnú novú logiku**
namiesto ďalšieho portovania starých botov. Detaily algoritmu ešte
nie sú navrhnuté.

**Smery na zváženie pri novom návrhu** (nie rozhodnuté, len námety
z diskusie):
- Detekcia VŠETKÝCH NPC bodiek na minimape naraz (nie len najbližšej)
  — momentálne `FindBMNpcOnMinimap`/`FindColorSpiralTol` nájde len jednu.
- Vyhodnotenie "hustoty" NPC v smeroch/kvadrantoch okolo lode, pohyb do
  najvoľnejšieho smeru.
- Alternatívny spôsob detekcie smrti NPC/konca vlny (možno cez zmiznutie
  bodky z minimapy namiesto Attack tlačidla?).
- Zváženie, či `MinDistPixels`/`MaxDistPixels` (aktuálne v `Config.BM`,
  nastaviteľné vo formulári na BM záložke) sú vôbec správna reprezentácia
  problému, alebo treba iný prístup k meraniu/kalibrácii dostrelu.

**Dôležité UI/dátové polia už pripravené a funkčné** (netreba znova
budovať, len prípadne prispôsobiť novej logike):
- `Config.BM.MinDistPixels` / `Config.BM.MaxDistPixels` — formulár BM
  záložka, perzistované v INI.
- `Config.BM.Entries[]` (TBMEntry: Name, SlotKey, Enabled) — Quickbelt
  zoznam s pevným master listom 15 BM názvov, per-riadok slot 0-9.

---

## 🟡 OTVORENÉ — Voodoo bar guard (12_detection_ship.scar)

**Kontext:** Pri behu nastalo `Runtime Error - invalid floating point
operation` na riadku `Round(((lastFillX - bar.x1) / (bar.x2 - bar.x1)) * 100)`
v `12_detection_ship.scar`. Log pred pádom ukázal:
```
[WARN] VoodooBar not found! (Nekritické - voodoo je voliteľná funkcia.)
```
V tejto konkrétnej session sa ukázalo, že príčinou bolo **posunuté okno
Seafight po detekcii** (užívateľská chyba, nie bug v kóde) — po oprave
okna bežalo všetko normálne.

**Reálny problém napriek tomu ostáva:** Ak sa `VoodooBar` skutočne
nenájde (napr. iné rozlíšenie, zmenené UI hry), `Position.VoodooBar`
zostane na defaultných `x1=x2=0` súradniciach. Log to označuje ako
"nekritické", ale volajúci kód (pravdepodobne v `30_combat.scar`, pri
priebežnej kontrole HP/Voodoo % počas boja) **nemá guard** proti tomuto
stavu — zavolá percentuálny výpočet aj na neplatnom bare, čo spôsobí
delenie nulou a pád celého bota.

**Čo treba spraviť (NEDOKONČENÉ — diskusia bola prerušená v predošlej
session, odbočili sme k téme Claude Code/Cowork setup):**
1. Pridať `Detected: boolean` pole na `TSBStatusBar` (00_types.scar),
   nastavované pri detekcii HP/Voodoo baru v `10_detection_gui.scar`
   (`true` pri úspešnej detekcii, `false` ak sa nenašiel — teraz sa
   zrejme len loguje WARN bez zápisu žiadneho flagu).
2. V `12_detection_ship.scar`, funkcia s výpočtom percenta (pravdepodobne
   `GetStatusBarPercent` alebo podobne pomenovaná) — pridať guard na
   začiatku: ak `not bar.Detected`, vrátiť bezpečnú defaultnú hodnotu
   (napr. -1 alebo 100, podľa toho čo volajúci kód očakáva) namiesto
   pokusu o výpočet.
3. Skontrolovať všetky volania Voodoo % v `30_combat.scar` (a inde) —
   uistiť sa, že korektne spracujú tento defaultný/error stav bez
   crashu, keďže Voodoo je podľa dokumentácie "voliteľná funkcia".

**Na dokončenie treba od používateľa:** obsah `12_detection_ship.scar`
(funkcia s delením nulou) a miesto/miesta v `30_combat.scar` (alebo inde),
odkiaľ sa Voodoo % volá počas boja.

---

## 🔴 NEXT UP — TTargetLoadout Fáza B: napojenie do reálneho behu

**Kontext:** Fáza A (UI + dáta) je hotová a otestovaná — pozri vyššie
a ARCHITECTURE.md. Fáza B napája tieto dáta do skutočného správania
bota. Zatiaľ NEZAČATÁ, nie je navrhnutý detailný plán.

**Čo treba spraviť:**
- `AllowFollow` → nahradiť `ConfigureMobileTargets`/manuálne
  `RegisterMobileVariant` volania aktivovaním `SetMobileVariantEnabled(
  variantName, true/false)` z `Config.TargetLoadouts[]` pri štarte bota.
- `AmmoSlotIndex` → nahradiť `ConfigureAmmoVariants` (per-NPC munícia)
  — pri zapájaní treba vyriešiť konverziu z pozičného indexu (pozri
  ARCHITECTURE.md poznámku o sémantike `AmmoSlotIndex`) na skutočný
  klávesový slot v momente behu.
- `ItemSlots` → zatiaľ nemá jasný cieľ použitia v behu (aké presne
  itemy sa majú aktivovať a kedy) — treba najprv navrhnúť mechaniku.
- `AllowSteal`/`AllowBoard`/`AllowBastion` → zostávajú placeholder, kým
  sa nenavrhne ich reálna logika (Steal potrebuje kontrolu HP cieľa,
  ktorú zatiaľ bot nemá).

---

## 📋 Otvorené smery (menšie, nižšia priorita ako vyššie)

- **Steal/Board/Follow/Bastion checkboxy nemajú zmysel pre všetky
  kategórie.** Loot (truhličky/glitzy) sú len collectibles — žiadna z
  týchto štyroch mechaník tam nedáva zmysel (možno okrem itemov).
  Monsters (vraky/harpúny) — jediný zmysluplný je Steal, zvyšné tri
  pravdepodobne nie. **Rozhodnuté zatiaľ nechať tak** (rovnaké UI vo
  všetkých troch záložkách) — kým sa nedokončí zvyšok práce; neskôr
  zvážiť kategória-špecifické skrytie/zobrazenie checkboxov v
  `DynListReposition` (napr. cez `list.Category` podmienku).
- **`[...]` placeholder button v Quickbelt riadkoch** — momentálne
  neaktívny (žiadny `OnClick`). V pláne: otvorí okno s ikonkami
  položiek, klik nastaví položku vizuálne namiesto cez dropdown.
  Vyžaduje najprv fyzické `.bmp` ikonky v `includes\bitmaps\icons\`
  (potvrdené že `TImage` + `LoadFromFile` funguje, `TSCARBitmap`
  string do `TImage.Picture` NEfunguje — pozri ARCHITECTURE.md).
- **BM záložka → prepojiť s Quickbelt systémom.** Rozhodnuté (nie len
  navrhnuté) presunúť pevný 15-položkový zoznam BM máp v
  `BMListBuildMaster` na dynamický zdroj z `QuickbeltItems` kde
  `Category = qcBonusMap`. Zatiaľ neimplementované — BM záložka
  a Quickbelt záložka bežia paralelne, nezávisle od seba.
- **Ikonky pre NPC/eventy** (pôvodná požiadavka z diskusie o
  EventName) — zatiaľ nerealizované, nižšia priorita.
- **Ammo zoznam — levely opravy.** Screenshot potvrdil len
  `Repair ammunition Lvl 1`; ak existujú vyššie levely (Lvl 2, 3...),
  treba ich dohľadať a doplniť do `quickbelt_items.scar`.
- **`Range` (Keep distance to target)** — funkcia z Ryuk bota, zámerne
  preskočená pri návrhu TTargetLoadout, môže sa doplniť neskôr ako
  ďalšie pole.

## Poznámka k zdroju dát pre quickbelt_items.scar

Pôvodný zoznam (pripravený cez ChatGPT z all-purpose wiki zdrojov) mal
viacero nesprávne zaradených položiek medzi kategóriami. Opravené podľa
reálnych in-game screenshotov (5 screenshotov: Use on Others, Use
Items on Yourself, Use Misc Items, Select harpoon type, Select ammo).
**Zoznam sa má naďalej považovať za pracovnú databázu, nie garantovaný
kompletný dump** — Seafight môže pridávať/premenovávať položky,
treba overovať oproti aktuálnej hre pri presných interných ID.

## 📝 Údržba / drobnosti na sledovanie (nízka priorita)

- `Config.SunkRepairChoice` — stále neoverený kandidát na mŕtvy kód
- `CheckAndClosePopups` (03_utils.scar) — stále nezúžený región
  hľadania, nepokrýva všetky typy popup okien
- `IsTalentReady`/`IsCountdownVisible`/`IsOnChestMap` (33_el_dorado.scar)
  — stále kandidáti na zúženie regiónu hľadania
- GitHub repo má čistú históriu od reštartu (jeden commit "SCAR NOVA 1.0")

## 🔧 Overené SCAR Divi mechaniky (referencia, nehľadať znova)

Pozri ARCHITECTURE.md, sekcia "Overené SCAR Divi API rozdiely" — obsahuje
zoznam premenovaných/odstránených funkcií v 3.35+/3.41, ThreadSafeCall
pravidlá pre TComboBox, TImage/TPanel poznatky, a pravidlo o crashi pri
iterácii cez nevytvorené UI prvky.

**Pozri aj sekciu "Scroll problém a jeho riešenie"** — `TScrollBox` je
na Win32 nespoľahlivý pri manuálnom scrollovaní, nahradené `TPanel` +
stránkovaním všade v projekte. Dôležitý vzor pre akékoľvek budúce
dynamické zoznamy: pool/data separation (kontrolky sa nikdy nevytvárajú/
nenič­ia za behu, len sa dáta "vlejú" do fixného poolu pri prekreslení).

Ďalšie mechaniky overené v predošlých sessions (mimo BM kontextu):
- **`var` parameter na record funguje** spoľahlivo (testované).
- **`TListBox`, `TScrollBox`, `TRadioButton`** podporované, `TScrollBox`
  funguje aj vnútri `TTabSheet` (ALE pozri vyššie — nespoľahlivý pri
  manuálnom scrollovaní pre dynamické zoznamy, kde sa položky mažú).
- **Dynamické vytváranie kontroliek za behu** funguje (mazanie cez
  `Visible:=false`, nie `Destroy`, + prepočet Y-pozícií) — TOTO PLATÍ
  pre jednoduché statické prípady; pre zoznamy s mazaním/pridávaním
  je teraz preferovaný pool/data pattern (pozri vyššie), nie
  opakované Create/Free.
- **`Font.Color`** funguje na `TLabel`/`TEdit`, NEFUNGUJE na
  `TCheckBox`/`TButton`/`TGroupBox`/`TTabSheet` (natívne OS komponenty).
- **`LoadFromFile`** je globálna funkcia (`LoadFromFile(objekt, cesta)`),
  nie metóda. `TForm.Icon.LoadFromFile` nefunguje vôbec.
- **Poradie vytvorenia určuje z-order** kontroliek.
- **`ReadINI` nemá default parameter** — treba `FileExists` guard +
  `StrToIntDef` s vlastným defaultom.
- **`UInt64` neexistuje** — použiť `Integer` + `GetTickCount`.
- **Priame programové priradenie `TComboBox.ItemIndex` nevyvoláva
  `OnChange`** — ak treba reagovať aj na programové zmeny (nielen
  klikanie myšou), treba po priradení `.ItemIndex` zavolať príslušnú
  refresh logiku ručne (príklad: `LoadQBConfig_Wrapper` volá
  `RefreshAllDynListsFromQB` explicitne po `LoadQBConfig`).
