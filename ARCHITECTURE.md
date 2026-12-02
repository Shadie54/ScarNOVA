# SCAR NOVA — ARCHITECTURE

Aktuálny stav projektu. Toto NIE JE história zmien — je to popis toho,
ako veci fungujú TERAZ.

---

## Tok programu

```
ScarNova.scar (begin...end.):
  UserConfig                    → nastaví Config.Keys, Config.Timing, atď.
  LoadBitmaps                   → naplní TargetBitmaps[] (MUSÍ byť pred formulárom)
  LoadQuickbeltItems             → naplní QuickbeltItems[] (master zoznam pre Quickbelt záložku)
  ConfigureMobileTargets        → registruje mobilné varianty (Crystal_Vuur a pod.)
  ConfigureAmmoVariants         → registruje ammo-key mapovanie (KANDIDÁT NA NÁHRADU - pozri "Otvorené smery")
  ShowConfigForm                → zobrazí formulár, číta z TargetBitmaps, ukladá do Config
  ProcessConfig                 → validácia + zhrnutie
  Wait(StartWait)
  DetectAllPositions            → jednorazová detekcia GUI súradníc
  RunMainLoop                   → repeat MainTick until HasTimeLimitExpired
```

**Kľúčový princíp:** `LoadBitmaps` MUSÍ byť pred `ShowConfigForm` — formulár
čerpá master list variantov (NPC/Monsters/Loot droplisty) priamo z
`TargetBitmaps[]`, nie zo samostatného zoznamu. Rovnako `LoadQuickbeltItems`
musí byť pred `ShowConfigForm` — Quickbelt záložka čerpá master list
položiek z `QuickbeltItems[]`.

---

## Kľúčové typy (00_types.scar)

```pascal
THuntCategory = (hcNPC, hcMonsters, hcLoot);
// hcNPC → ttNPC (delá, aktívne lovené cez minimapu)
// hcMonsters → ttShipwreck (harpúny, stretávané pri cestovaní)
// hcLoot → ttChest + ttGlitzy (zber, žiadna zbraň)

TPrimaryNavMode = (pnNPCHunt, pnChestHunt, pnTravel);
// pnNPCHunt  → minimapa mmNpc, MinimapDotMove k NPC bodkám
// pnChestHunt → minimapa mmChest, MinimapDotMove k truhličkovým bodkám
// pnTravel   → žiadne dot-sledovanie, len LongRangeTravel keď loď stojí

TTargetType = (ttShipwreck, ttNPC, ttChest, ttPlayer, ttGlitzy);
// vnútorná klasifikácia bitmáp - určuje spracovací mechanizmus a zbraň

TTargetBitmap = record
  TargetType: TTargetType;
  VariantName: string;
  EventName: string;          // '' = základná bitmapa, inak napr. 'Civil_War'
  MapTheme: integer;
  Bitmap: TSCARBitmap;
  Tolerance: integer;
  OffsetX, OffsetY: integer;
  Enabled: boolean;
  Priority: integer;          // vyššie = skôr hľadané, nastavuje SetTargetPriority
end;

TKeyBindings = record
  Fire: integer;
  Drive: integer;              // V
  Repair: integer;
  ToShip: integer;              // medzerník - centrovanie kamery
  AbortAttack: integer;
  MoveUp: integer;              // W
  Boarding: integer;
  MoveDown: integer;            // S
  MoveLeft: integer;            // A
  MoveRight: integer;           // D
  ToggleOpponent: integer;      // N - next target (používa BM modul)
end;

TBMEntry = record                       // jedna bonusová mapa v Quickbelt zozname (BM záložka)
  Name: string;                          // 'Virgo', 'Capricornus', ...
  SlotKey: integer;                      // VK kód klávesy 0-9 (VK_KEY_0 + index)
  Enabled: boolean;
end;

TQuickbeltConfig = record                // Config.BM (BM záložka - starší, samostatný systém)
  Entries: array[1..10] of TBMEntry;     // pozor: "10" natvrdo, nie MAX_QUICKBELT_ENTRIES
                                          // (00_types.scar je v {$I} PRED 01_constants.scar)
  EntryCount: integer;
  MinDistPixels: integer;                // BM boj - min. odstup od NPC na minimape (px)
  MaxDistPixels: integer;                // BM boj - max. dostrel na minimape (px)
end;

// ==========================================================================
// QUICKBELT SLOTY (0-9) - všeobecný systém: munícia, harpúny, itemy, BM
// ==========================================================================
TQuickbeltCategory = (qcAmmo, qcHarpoon, qcUseOnOthers,
                      qcUseOnSelf, qcMisc, qcBonusMap);

// Jeden slot Quickbeltu - kategória + identifikátor vybranej položky.
// ItemIdentifier = '' znamená "nevyužitý slot".
TQuickbeltSlot = record
  Category: TQuickbeltCategory;
  ItemIdentifier: string;
end;

TQuickbeltSetup = record
  // Slots[1..9] = klávesy 1-9, Slots[10] = klávesa 0 (ako v hre)
  Slots: array[1..10] of TQuickbeltSlot;
end;

// ==========================================================================
// TARGET LOADOUT — per-NPC/Monster/Loot nastavenia (Fáza A aj B: IMPLEMENTOVANÉ)
// ==========================================================================

TTargetLoadout = record
  VariantName: string;       // väzba na TTargetBitmap.VariantName (nie FK, len string match)
  AllowSteal: boolean;       // placeholder, zatiaľ bez logiky v combat
  AllowBoard: boolean;       // zatiaľ globálne, toto by urobilo per-NPC
  AllowFollow: boolean;      // UI vrstva nad SetMobileVariantEnabled (Fáza B: zapojené)
  AllowBastion: boolean;     // UI vrstva nad SetBastionVariantEnabled (Fáza B: zapojené)
  AmmoIdentifier: string;    // '' = žiadna, inak stabilný Identifier konkrétnej munície
                              // (QuickbeltItems[].Identifier) - hľadá sa v CELOM Quickbelte
                              // podľa identity, NIE podľa slotu/pozície (zmena 29.8.2026,
                              // nahradzuje pôvodné AmmoSlotIndex: integer) - pozri poznámku nižšie
  ItemSlots: array[1..10] of boolean;  // ktoré QB sloty (1-10, priamy index) sú
                                         // aktívne pre toto NPC
end;

// =============================================================================
// KONFIGURÁCIA (sub-recordy pre TBotConfig)
// =============================================================================

// Klávesové skratky hry
TKeyBindings = record
  Fire: integer;
  Drive: integer;
  Repair: integer;
  ToShip: integer;
  AbortAttack: integer; 
  ToggleOpponent: integer;
  Boarding: integer;
  MoveUp: integer;   
  MoveDown: integer;    // NOVÉ - potrebné pre BM distančné riadenie
  MoveLeft: integer;    // NOVÉ
  MoveRight: integer;   // NOVÉ
end;

// Časovanie - waity a delaye v milisekundách
TTimingSettings = record
  StartWait: integer;
  CheckMoveWait: integer;
  RandomWait: integer;
end;

// Manuálne súradnice GUI - fallback ak auto-detekcia zlyhá
TManualCoords = record
  SeaMap: TSBRect;
  MiniMap: TSBRect;
  RepButton: TSBRect;
  AttackButton: TSBRect;
end;

// Nastavenia opravy lode - nahradza povodny RepairThreshold/SunkRepairChoice
TRepairSettings = record
  WhileWorking: boolean;
  TryBelowPercent: integer;
  ForceAtPercent: integer;
  FullBeforeAttack: boolean;
  UseEmergencyRevive: boolean;
  AutoReviveDelaySec: integer;
end;         
  
// Hlavná konfigurácia bota - to, čo užívateľ nastavuje
TBotConfig = record
  // Základné
  HoursToRun: integer;
  MapTheme: integer;
  AvoidIslands: boolean;
  SunkRepairChoice: integer;

  // Stratégia
  NavMode: TPrimaryNavMode;
  HuntPriority: array[1..3] of THuntCategory;

  // Bonusové mapy
  BM: TQuickbeltConfig;
  // Quickbelt (munícia, harpúny, itemy, BM - sloty 0-9)
  QB: TQuickbeltSetup;

  // Per-NPC/Monster/Loot loadouty (Fáza A) - spoločný zoznam pre všetky
  // tri kategórie (NPC, potom Monsters, potom Loot), MAX_DYN_ITEMS natvrdo
  // ako 60 (konštanta z 01_constants.scar nie je dostupná v 00_types.scar).
  TargetLoadouts: array[1..60] of TTargetLoadout;
  TargetLoadoutCount: integer;

  // Sub-nastavenia
  Keys: TKeyBindings;
  Timing: TTimingSettings;
  Manual: TManualCoords;
  Repair: TRepairSettings;
end;

  
// =============================================================================
// RUNTIME POZÍCIE (výsledok auto-detekcie/manuálu pri štarte)
// =============================================================================

TBotPosition = record
  SeaMap: TSBRect;
  MiniMap: TSBRect;
  RepButton: TSBRect;
  AttackButton: TSBRect; 
  BoardingButton: TSBRect;

  HpBar: TSBStatusBar;
  VoodooBar: TSBStatusBar;

  MapTheme: integer;
  MMShipColor: integer;

  ZoomBaseX: integer;
  ZoomBottomY: integer;      // 0%
  ZoomTopY: integer;         // 100%
  ZoomPxPerPercent: extended;
  ZoomCalibrated: boolean;
end;    
```

---

## Formulár (06_configform.scar)

6 záložiek: **Hlavne, Quickbelt, NPC, Monsters, Loot, BM**.

`ClientWidth` formulára je **780px** (rozšírené z pôvodných 420px kvôli
TTargetLoadout riadkom — pozri sekciu nižšie).

- **Hlavne**: hodiny behu, mapová téma, vyhýbanie ostrovom, oprava
  (skupina `gbRepair` s trackbarmi), stratégia (`gbStrategy`: NavMode
  radio buttony + `gbCatPriority` ListBox s Hore/Dole tlačidlami pre
  `Config.HuntPriority[1..3]`).
- **Quickbelt**: 10 pevných riadkov (slot 1-9, potom 0). Každý riadok:
  farebný `TPanel` (podľa vybranej kategórie) → `CmbCategory` (6
  kategórií + `'-- Nevyuzite --'`) → `CmbItem` (filtrovaný podľa
  zvolenej kategórie) → `BtnMore` (placeholder `[...]`, zatiaľ
  neaktívny). `BtnReset` vynuluje všetky sloty na `'-- Nevyuzite --'`.
  **Zmena kategórie ANI položky na tomto tabe teraz spúšťa live-refresh
  vo všetkých troch NPC/Monsters/Loot záložkách** — pozri sekciu
  "TTargetLoadout" nižšie.
- **NPC/Monsters/Loot**: `TDynList` — horný panel (vyhľadávanie + event
  filter + master droplist + munícia + item-checklist) + stránkovaný
  zoznam pridaných riadkov s plným TTargetLoadout UI (Steal/Board/
  Follow/Bastion, munícia, itemy). **IMPLEMENTOVANÉ** — pozri sekciu
  "TTargetLoadout" nižšie pre detailný popis.
- **BM**: `TBonusMapListUI` — master list je PEVNÝ zoznam 15 názvov
  (Virgo, Capricornus, Sagittarius, Cancer, Taurus, Aquarius, Libra, Leo,
  Aries, Gemini, Pisces, Scorpio, Pumpkin, Snowflake, Winter Map).
  Každý pridaný riadok má navyše slot-dropdown (0-9). Na vrchu záložky
  sú dve polia `edtMinDist`/`edtMaxDist` (Config.BM.MinDistPixels/MaxDistPixels,
  globálne pre všetky BM, nie per-riadok). Max 10 položiek naraz
  (`MAX_QUICKBELT_ENTRIES`), preto **bez stránkovania** — všetky sa
  vždy zmestia do jedného fixného panela. Používa rovnaký pool/data
  pattern ako `TDynList` (pozri nižšie).

**KRITICKÉ — ThreadSafeCall a TComboBox:** `TComboBox.Create` MUSÍ byť
volaný cez `ThreadSafeCall`, inak nastáva deadlock (overené testom).
`ConfigForm_Init` (celý formulár) beží cez `ConfigForm_SafeInit`
(`ThreadSafeCall`). Ale `ApplySettingsToForm` (čítanie INI pri otvorení)
NEBEŽÍ cez ThreadSafeCall priamo — jednotlivé časti, ktoré menia
`TComboBox` (nie len `TCheckBox`/`TLabel`/`TButton`), musia byť
obalené vlastným `_Wrapper`/`_SafeCall` volaním:

```pascal
procedure LoadBMList_Wrapper;
begin
  LoadBMList(ConfigForm.BMList, 'BonusMapsList', SettingsFilePath, @BMListItemRemoveClick);
end;
procedure LoadBMList_SafeCall;
var v: TVariantArray;
begin
  SetLength(v, 0);
  ThreadSafeCall('LoadBMList_Wrapper', v);
end;
```
Rovnaký vzor: `LoadQBConfig_Wrapper`→`LoadQBConfig_SafeCall`.

**POZOR — táto poznámka bola tu už dávnejšie zapísaná ako plán/predpoklad
("`LoadDynList` treba obaliť rovnako"), ale reálne to nikdy nebolo
implementované** — presne toto bola príčina zamrznutia SCAR Divi objavená
a opravená 29.8.2026 (podrobný rozbor pozri v sekcii "ThreadSafeCall a
živé UI kontrolky pred zobrazením formulára"). Skutočný stav (teraz
implementovaný v `07_settings.scar`):

- `LoadDynList` (×3, pre NPC/Monsters/Loot) beží cez wrapper
  `LoadAllDynLists_Wrapper`→`LoadAllDynLists_SafeCall` a volá sa **PRED**
  `LoadQBConfig_SafeCall` — v tomto bode Quickbelt ešte nie je načítaný,
  takže munícia/itemy v riadkoch ostanú dočasne prázdne/neaktuálne. To je
  v poriadku, lebo:
- `RefreshAllDynListsFromQB` (existujúca funkcia, pôvodne volaná len z
  `QBCategoryChange`/`QBItemChange`) beží cez nový
  `RefreshAllDynListsFromQB_SafeCall` a volá sa **PO**
  `LoadQBConfig_SafeCall` — tá už so správne načítaným Quickbeltom
  prekreslí muníciu/itemy vo všetkých troch zoznamoch nanovo.

Skutočné poradie v `ApplySettingsToForm` teda je: `LoadAllDynLists_SafeCall`
→ (BM) → `LoadQBConfig_SafeCall` → `RefreshAllDynListsFromQB_SafeCall`.

**Ešte jeden dôsledok:** priame programové priradenie `TComboBox.ItemIndex`
(ako to robí `LoadQBConfig`) **NEVYVOLÁVA `OnChange`** (na rozdiel od
klikania myšou). Preto `LoadQBConfig_Wrapper` musí po `LoadQBConfig`
explicitne zavolať `RefreshAllDynListsFromQB` — inak by sa live-refresh
mechanizmus vôbec nespustil po načítaní z INI.

Podobne, `Config.BM` a `Config.QB` sa musia čítať do INI (`SaveBMConfig`,
`SaveQBConfig`) z **dátového Config**, NIE z UI kontroliek — pretože v
čase `SaveSettingsFromConfig` (volané PO `FreeForm(ConfigForm.Form1)` vo
`ShowConfigForm`) už UI kontrolky neexistujú a čítanie napr.
`TComboBox.ItemIndex` z mŕtveho objektu tiež spôsobuje deadlock. Rovnaký
princíp platí od zavedenia TTargetLoadout aj pre `SaveDynList` — číta
z `list.RowEnabled[]`/`list.Loadouts[]` (dáta), nie z `list.ChkItems[i].Checked`
(UI).

**Poradie v `ShowConfigForm`:** načítaj/validuj UI → naplň `Config.*`
(vrátane `Config.BM`, `Config.QB` a `Config.TargetLoadouts[]`) →
`BuildTargetSearchOrder` → `FreeForm` → `SaveSettingsFromConfig`.

---

## Scroll problém a jeho riešenie — DÔLEŽITÉ POUČENIE (aplikuje sa všade)

**Pôvodný dizajn používal `TScrollBox` pre dynamické zoznamy** (NPC/
Monsters/Loot, BM). Toto sa ukázalo ako **zásadne nespoľahlivé** a bolo
**úplne nahradené**. Zdokumentované tu, aby sa to neopakovalo pri
budúcich podobných UI prvkoch.

### Čo bolo zistené (overené rozsiahlym testovaním mimo projektu)

- Na Win32 `TScrollBox` pri **manuálnom** (myšou/ťahaním posuvníka)
  scrollovaní fyzicky posúva child kontrolky natívnym volaním
  (potvrdené v Lazarus mail archíve — `ScrollWindowEx`), **mimo
  evidencie LCL vrstvy**. `VertScrollBar.Position` sa po manuálnom
  scrolli **vôbec nezmení** (getter vracia starú hodnotu).
- Preto žiadny z pokusov o programový reset scrollu po zmazaní položky
  nefungoval spoľahlivo: `Position := 0`, `Position := Range; Position := 0`,
  dočasná zmena `Height`, `Visible` toggle, `Realign`, `Invalidate`/`Refresh`.
  Všetky fungovali **len v izolovanom teste bez predchádzajúceho
  mazania/repozicovania kontroliek** — v reálnom kontexte (mazanie +
  scroll) zlyhávali.
- Jediné spoľahlivé (ale kozmetiky rušivé — viditeľné prebliknutie)
  riešenie bolo **kompletné zrušenie a znovu-vytvorenie `TScrollBox`**
  inštancie (`Free` + `Create`), s dôsledným **najprv odpojiť potomkov
  cez `Parent := nil`, až potom `Free` rodiča** (opačné poradie
  spôsobuje Access Violation — LCL ničí handle potomkov spolu s
  parentom).
- Aj s funkčným scroll-resetom sa objavil **druhý, závažnejší bug**:
  ak `DynListRemoveAtIndex`-podobná procedúra **presúva referencie na
  objekty** (`list.ChkItems[i] := list.ChkItems[i+1]`), po opakovanom
  mazaní z rôznych pozícií vznikajú **"duchovia"** — dva pool sloty
  ukazujúce na tie isté fyzické kontrolky, čo spôsobuje prekrývanie/
  nesprávne skrývanie novo pridaných riadkov.

### Finálne riešenie (implementované, otestované, používané všade)

1. **`TScrollBox` úplne nahradený `TPanel` s fixnou výškou + stránkovaním**
   (`< Predch` / `Ďalšia >` tlačidlá + `Str. X/Y` label). Žiadny natívny
   scroll = žiadny z vyššie popísaných problémov. Výnimka: BM záložka
   (max 10 položiek) nepotrebuje ani stránkovanie — všetko sa vždy
   zmestí do jedného panela naraz.
2. **Prísne oddelenie POOLU (kontrolky) od DÁT (hodnoty):**
   - **Pool** (`ChkItems`, `LblItems`, `BtnRemove`, `ChkSteal`, atď.) sa
     vytvorí **RAZ** pri inicializácii (`DynListCreatePool`/
     `BMListCreatePool`), pre **všetky** `MAX_DYN_ITEMS`/
     `MAX_QUICKBELT_ENTRIES` sloty naraz. Kontrolky sa **nikdy**
     nevytvárajú ani nenič­ia za behu.
   - **Dáta** (`ItemNames`, `RowEnabled`, `Loadouts`, atď.) sú čisté
     hodnoty **bez referencií na objekty**. Mazanie posúva len dáta
     (`list.ItemNames[i] := list.ItemNames[i+1]` a pod.) — nikdy
     referencie na kontrolky.
   - Pool slot `i` je **vždy** viazaný na dátový index `i` (kým
     `i <= ItemCount`). Pri prekreslení (`DynListReposition`/
     `BMListReposition`) sa dáta "vlejú" do aktívnych pool slotov;
     nadbytočné sloty (`i > ItemCount`, alebo mimo aktuálnej stránky)
     sa vždy skryjú (`Visible := false`).
   - Toto **eliminuje** problém s "duchmi" — žiadne dve pool sloty nikdy
     neukazujú na rovnaký objekt.

Táto architektúra (pool/data separation + stránkovanie namiesto scrollu)
je teraz použitá v `TDynList` aj `TBonusMapListUI` a mala by byť
**vzorom pre akýkoľvek budúci podobný dynamický zoznam** v projekte.

---

## ThreadSafeCall a živé UI kontrolky PRED zobrazením formulára — DÔLEŽITÉ POUČENIE (aplikuje sa všade)

**Kontext:** pri redesigne munície (`AmmoSlotIndex` → `AmmoIdentifier`,
pozri "TTargetLoadout" nižšie) sa opakovane objavovalo **zamrznutie SCAR
Divi** pri načítaní existujúcich riadkov zo `settings.ini` — nezávisle od
toho, akú logiku výberu munície funkcia používala (skúšané aj s pôvodným
pozičným prístupom, aj s viacerými verziami identity-based prístupu).
Diagnostikované cez izolované testy (`TestSuite.scar`, postupne mimo
projektu aj priamo s produkčným kódom cez dočasný `test_broken_includes\`)
29.8.2026.

### Čo bolo zistené

- `DynListReposition` (volaná z `LoadDynList` aj `RefreshAllDynListsFromQB`)
  volá `DynListRefreshRowAmmoCombo`, ktorá robí
  `list.CmbAmmo[idx].Items.Assign(...)` a `list.CmbAmmo[idx].ItemIndex := ...`
  na **živom `TComboBox`**.
- Tieto volania nastávajú z `ApplySettingsToForm` — teda **PRED**
  `ConfigForm_SafeShowModal` (formulár ešte nebol nikdy zobrazený).
  `CmbAmmo[idx]` je navyše zanorený v `TTabSheet` (NPC/Monsters/Loot
  záložka), ktorá **nie je aktívna** — jej okno (handle) preto ešte
  neexistuje.
- `Items.Assign`/`ItemIndex :=` si v takom prípade vynúti vytvorenie okna
  "na počkanie" (kaskáda cez rodičov, ktorí tiež ešte nemajú handle). Ak sa
  to deje **mimo `ThreadSafeCall`** (teda priamo zo script-threadu, nie z
  GUI vlákna), SCAR Divi **zamrzne** — rovnaký mechanizmus, aký si už
  predtým vynútil `ThreadSafeCall` aj pri `LoadQBConfig`/`LoadBMList`
  (vytváranie kontroliek a `ItemIndex :=` na `TComboBox`).
- Potvrdené 3-fázovým izolovaným testom (`TestSuite.scar`, postupne
  prepisovaný): (1) čisto jazyková/dátová logika — string pole vnorené v
  recorde — nezamŕza; (2) syntetický formulár s plytkou hierarchiou a
  kontrolkou, ktorá dostala `Parent`/vlastnosti hneď pri vytvorení,
  nezamŕza ani mimo `ThreadSafeCall`; (3) presná kópia produkčného kódu
  (dočasne skopírovaná do `test_broken_includes\`) s minimálnymi
  fabrikovanými dátami **zamrzne presne na `Items.Assign`** bez
  `ThreadSafeCall`, a **prejde bez problémov** s ním.

### Finálne riešenie (implementované v `07_settings.scar`)

`ApplySettingsToForm` už nevolá `LoadDynList` (×3) ani
`RefreshAllDynListsFromQB` priamo — obe idú cez `ThreadSafeCall`:
`LoadAllDynLists_SafeCall` (wrapper okolo 3× `LoadDynList`) a
`RefreshAllDynListsFromQB_SafeCall`. Poradie volaní v rámci
`ApplySettingsToForm` zostáva nezmenené (dynamické zoznamy sa načítajú
PRED Quickbeltom, `RefreshAllDynListsFromQB` až PO ňom — pozri
"Perzistencia" pri `TTargetLoadout` nižšie).

**Všeobecné pravidlo pre budúcnosť:** akákoľvek funkcia, ktorá počas
načítania nastavení (`ApplySettingsToForm`, teda PRED zobrazením
formulára) mení vlastnosť živej VCL kontrolky, ktorá interne vyžaduje
existenciu okna (najmä `TComboBox.Items`/`ItemIndex`, potenciálne aj iné
kontrolky v ešte nezobrazenej záložke), **musí bežať cez `ThreadSafeCall`**
— nezáleží na tom, aká dátová/výberová logika sa okolo toho nachádza.
Jednoduché vlastnosti bez potreby handle (`TCheckBox.Checked`,
`Top`/`Left`/`Visible`) sú mimo `ThreadSafeCall` naďalej v poriadku
(overené existujúcim stabilným kódom `DynListReposition`).

---

## Event-based bitmapy (EventName filter)

`TTargetBitmap` má pole `EventName: string` (napr. `'Civil_War'`,
`'Jolly_Roger_Day'`). Základné bitmapy (UI, truhličky, glitzy, základné
vraky) majú `EventName := ''`.

**Signatúra `AddTargetBitmap`:**
```pascal
procedure AddTargetBitmap(targetType: TTargetType; variantName: string;
                          eventName: string; mapTheme: integer;
                          bitmapStr: string; tolerance, offsetX, offsetY: integer);
```

**Eventové bitmapy** sú fyzicky oddelené do `includes\bitmaps\*.scar`
(napr. `civil_war.scar`, `jolly_roger_day.scar`) — každý súbor obsahuje
len holé volania `AddTargetBitmap(...)` (Varianta A, žiadna vlastná
procedúra — `{$I}` je doslovné vloženie textu). Tieto súbory sú
includované cez `includes\bitmaps\_all.scar`, ktorý je zase includovaný
**vnútri** `LoadTargetBitmaps` (v `05_bitmaps.scar`), tesne pred jej
`end;` — nie vedľa nej v `ScarNova.scar` (holé príkazy mimo `begin...end`
by inak spôsobili chybu kompilácie "begin expected").

**Formulár (`06_configform.scar`)** — `TDynList` má navyše `CmbEvent`
(dropdown) a `MasterEvents[]` (paralelné pole k `MasterNames`/`MasterLabels`).
`DynListBuildEventCombo` naplní dropdown unikátnymi hodnotami `EventName`
(+ položka `'Vsetky'`). `DynListFilterCombo` filtruje master list podľa
zvoleného eventu AJ podľa textového vyhľadávania súčasne (obe podmienky
musia platiť). `CmbEvent.OnChange` je napojený na rovnaký handler ako
`EdtSearch.OnChange` (napr. `NPCSearchChange`) — netreba nové handlery.

---

## Quickbelt systém (munícia, harpúny, itemy, bonusové mapy)

**Účel:** všeobecný systém pre 10 slotov (klávesy 1-9, potom 0 — ako v
hre), kde si hráč priradí muníciu/harpúny/itemy/bonusové mapy. Nahrádza
predchádzajúci prístup "natvrdo v kóde" (`ConfigureAmmoVariants`).
`ConfigureMobileTargets`/`ConfigureAmmoVariants` (mobilné ciele, munícia
per-NPC) **zostávajú oddelene zatiaľ** — bitmapy sú bitmapy, mechanika je
mechanika, Quickbelt je len užívateľské priradenie slotov.

**Dôležité obmedzenie SCAR Divi (fundamentálne pre celý dizajn):** bot
nevie aktivovať item podľa identifikátora priamo (žiadny priamy request
na server). Jediné čo bot vie urobiť je **stlačiť klávesu 0-9**. Teda
Quickbelt dáta (`QuickbeltItems`, `Config.QB.Slots[]`) sú **metadata pre
bota** — hovoria "v slote 3 by mal byť Explosive", ale reálne to musí
mať hráč nastavené v hre samotnej. Bot nemôže vynútiť obsah slotu, len
dôverovať že tam je to, čo hráč deklaroval.

### Typy (00_types.scar)

Pozri sekciu "Kľúčové typy" vyššie — `TQuickbeltCategory`, `TQuickbeltSlot`,
`TQuickbeltSetup`.

`TQuickbeltCategory` je definovaný v `00_types.scar` (nie v
`quickbelt_items.scar`) — dôvod: `TBotConfig.QB: TQuickbeltSetup`
potrebuje `TQuickbeltCategory` skôr, než by bol dostupný, keby zostal
v neskoršom `{$I}` súbore. Typy (na rozdiel od procedúr) nefungujú s
forward deklaráciou — musia byť fyzicky definované skôr v poradí
includov (pozri sekciu "Forward deklarácie" v README).

### Master zoznam položiek (includes\quickbelt_items.scar)

```pascal
TQuickbeltItem = record
  Name: string;          // zobrazovaný názov, napr. 'Flare'
  Identifier: string;    // interný identifikátor, napr. 'Flare_ammunition'
  Category: TQuickbeltCategory;
  IconPath: string;      // zatiaľ vždy '' — ikonky nie sú implementované
end;
```

`LoadQuickbeltItems` naplní `QuickbeltItems[1..QuickbeltItemCount]`
(~100 položiek: Ammo, Harpoon, Use on Others, Use on Yourself, Misc,
Bonus Map). Volá sa v `ScarNova.scar` hneď za `LoadBitmaps`. Zoznam bol
zostavený a následne **opravený podľa reálnych in-game screenshotov**
(5 screenshotov: Use on Others, Use Items on Yourself, Use Misc Items,
Select harpoon type, Select ammo) — pôvodný zoznam pripravený cez ChatGPT
z all-purpose wiki zdrojov mal viacero nesprávne zaradených položiek
(napr. Blood Pact/Recklessness/Torpedo Dodge/Hailstorm mylne v "Use on
Others" namiesto "Use on Yourself"; Contact Mine/Homing Mine/Voodoo
Bomb/Mine mylne v "Use on Others" namiesto "Misc"). **Zoznam sa má
naďalej považovať za pracovnú databázu, nie garantovaný kompletný
dump** — Seafight môže pridávať/premenovávať položky, treba overovať
oproti aktuálnej hre pri presných interných ID. Bonus Map zoznam
vylučuje zámerne `Old_*` mapy.

### Formulár — záložka Quickbelt (06_configform.scar)

Poradie záložiek: `Hlavne | Quickbelt | NPC | Monsters | Loot | BM`.

10 pevných riadkov (nie dynamický zoznam ako `TDynList` — počet slotov
sa nemení). Každý riadok: `TPanel` (farebné pozadie podľa kategórie) →
`CmbCategory` (6 kategórií + `'-- Nevyuzite --'`) → `CmbItem` (filtrovaný
podľa zvolenej kategórie, `'-- Nevyuzite --'` ako prvá položka) →
`BtnMore` (placeholder, neaktívny). `BtnReset` nastaví všetky sloty na
`'-- Nevyuzite --'`.

**KRITICKÉ — `TPanel.Color` vyžaduje `ParentBackground := false`:**
Bez tohto nastavenia farba panelu vôbec nevidno (Windows visual styles
"presvitajú" cez tému). Musí byť nastavené pri `TPanel.Create`, spolu s
`BevelOuter := bvNone` pre čistý vzhľad bez 3D okraja.

Farby kategórií (`QBCategoryColor`, BGR hex formát):
```pascal
qcAmmo:        $004444FF;  // sýta červená
qcHarpoon:     $0000AAFF;  // sýta oranžovo-žltá
qcBonusMap:    $0044CC44;  // sýta zelená
qcUseOnOthers: $00CC44CC;  // sýta fialová
qcUseOnSelf:   $00FF8844;  // sýta modrá
qcMisc:        $00999999;  // stredná sivá
```

`QBRowRefresh(idx)` — pri zmene `CmbCategory` prefiltruje `CmbItem` podľa
zvolenej kategórie a nastaví farbu panelu. `QBGetSelectedIdentifier(idx)`
a `QBGetSelectedCategory(idx)` prevedú aktuálny výber UI naspäť na
`Identifier`/`Category` (dropdown zobrazuje `Name`, nie `Identifier` —
treba spätné vyhľadanie v `QuickbeltItems[]`).

**`CmbCategory[i].OnChange` (`QBCategoryChange`) aj `CmbItem[i].OnChange`
(`QBItemChange`) teraz volajú `RefreshAllDynListsFromQB`** — toto je
mechanizmus "B) Live refresh": akákoľvek zmena na Quickbelt tabe sa
okamžite premietne do hornej ponuky munície/itemov aj do všetkých už
pridaných riadkov vo všetkých troch (NPC/Monsters/Loot) záložkách.
Podrobnosti pozri sekciu "TTargetLoadout" nižšie.

Rovnako ako pri BM zozname, `ShowConfigForm` naplní `Config.QB` z UI
**pred** `FreeForm(ConfigForm.Form1)` — čítanie UI kontroliek po
`FreeForm` spôsobuje deadlock (pozri sekciu "Overené SCAR Divi API
rozdiely").

### Perzistencia (07_settings.scar)

Formát v INI (sekcia `[Quickbelt]`): `Cat1=0..5` (Ord hodnota
`TQuickbeltCategory`), `Item1=identifikator` (alebo prázdne pre
nevyužitý slot), pre `i := 1 to 10`.

`SaveQBConfig` číta z `Config.QB` (nie z UI — rovnaký dôvod ako
`SaveBMConfig`). `LoadQBConfig` mení `TComboBox.ItemIndex`, preto beží
cez `ThreadSafeCall` (`LoadQBConfig_Wrapper` → `LoadQBConfig_SafeCall`).
Po samotnom `LoadQBConfig` volaní `LoadQBConfig_Wrapper` **explicitne
zavolá `RefreshAllDynListsFromQB`** (pozri vyššie, dôvod: programová
zmena `.ItemIndex` nevyvoláva `OnChange`). Pri načítaní loguje `LogWarn`
a preskočí slot, ak uložený `Identifier` už neexistuje v aktuálnom
`QuickbeltItems[]` (zastaraný záznam po zmene zoznamu položiek).

---

## TTargetLoadout — rozšírenie NPC/Monsters/Loot (Fáza A aj B: IMPLEMENTOVANÉ)

**Kontext:** NPC/Monsters/Loot záložky (`TDynList`) pôvodne zobrazovali
len `checkbox + názov + X`. Fáza A rozšírila každý riadok o mechaniky
(Steal/Board/Follow/Bastion) a užívateľské priradenie munície/itemov
z Quickbeltu.

**Princíp "bitmapy sú bitmapy, mechanika je mechanika" zostáva** — tieto
dáta NEPATRIA do `TTargetBitmap`.

### Dátový model (implementovaný presne podľa návrhu)

Pozri `TTargetLoadout` v sekcii "Kľúčové typy" vyššie. Uložené v
`Config.TargetLoadouts[1..60]` + `Config.TargetLoadoutCount` — **jeden
spoločný zoznam pre všetky tri kategórie** (NPC riadky prvé, potom
Monsters, potom Loot; poradie vzniká pri zápise v `ShowConfigForm`).

**AmmoIdentifier — dôležitá poznámka o sémantike (zmenené 29.8.2026,
pôvodne `AmmoSlotIndex: integer`):** hodnota je **stabilný identifikátor**
konkrétnej munície (`QuickbeltItems[].Identifier`), NIE pozícia ani číslo
slotu. Hľadá sa v CELOM aktuálnom Quickbelte podľa identity pri každom
zobrazení/použití (`DynListRefreshRowAmmoCombo` v UI,
`ResolveAmmoIdentifierToVKKey` v behu) — presun tejto munície do iného
slotu teda priradenie NPC neodpojí. Ak sa munícia s daným identifikátorom
v Quickbelte nenájde vôbec (odobratá/premenovaná), zobrazenie/použitie sa
len dočasne vynechá — **uložená hodnota sa nikdy nezmení sama od seba**
("uložené dáta majú prioritu", explicitné rozhodnutie oproti pôvodnému
pozičnému `AmmoSlotIndex`, ktoré bolo krehké voči zmene poradia
Quickbeltu — pri presune munície do iného slotu si ukazovalo na iného,
neúmyselne priradeného, koho).

### UI implementácia (06_configform.scar)

**Rozmery formulára:** `ClientWidth = 780`, `PageControl1.Width = 760`.
`ListPanel` (nahradil `ScrollBox`) je **740px široký**.

**Layout riadku (`TDynList`, fixná výška `LOADOUT_ROW_HEIGHT = 78px`,
vždy počíta s worst-case 2 pod-riadkami itemov aj keď konkrétne NPC má
menej — kvôli jednoduchosti výpočtu pozície v poole):**
- Pod-riadok 1 (`Top+0`): `ChkRowEnabled` + `LblItems` (meno) + `ChkSteal`
  + `ChkBoard` + `ChkFollow` + `ChkBastion` + `CmbAmmo` (munícia,
  živá kópia `CmbAmmoTop.Items`) + `BtnRemove`.
- Pod-riadok 2 (`Top+26`): item-checkboxy 1-5 (max 5 na pod-riadok,
  135px šírka na item).
- Pod-riadok 3 (`Top+50`): item-checkboxy 6-10.

**Horný panel (nad zoznamom, "predvyplnenie pre nové NPC"):**
- Riadok 1: `EdtSearch` | `CmbVariants` (master droplist) | `CmbAmmoTop`
  (munícia) | `BtnAdd`.
- Riadok 2: `LblEvent`/`CmbEvent`.
- Riadok 3: `LblStatus` ("Položiek: N").
- Item-box (`ChkItemTop[1..10]`, pool indexovaný priamo QB slotom):
  živý zoznam zaškrtávacích políčok pre všetky aktuálne vyplnené
  QB item-sloty (qcUseOnSelf/qcUseOnOthers/qcMisc).
- Tenká deliaca čiara (`DividerLine`, `TPanel` výška 2px, `clGray`)
  oddeľuje hornú sekciu od `ListPanel` — čisto vizuálne.

**"Live refresh" (B, odsúhlasený dizajn) — implementovaný takto:**
Zmena kategórie/položky v ktoromkoľvek zo 10 Quickbelt slotov (
`QBCategoryChange`/`QBItemChange`) zavolá `RefreshAllDynListsFromQB`,
ktorá pre všetky tri (`NPCList`/`MonstersList`/`LootList`) zavolá:
1. `DynListRebuildAmmoTop` — prekreslí horný munícia dropdown.
2. `DynListRebuildItemTop` — prekreslí horný item-box.
3. `DynListRefreshAllRowsAmmoCombo` — pre KAŽDÝ existujúci riadok
   znovu naplní `CmbAmmo.Items` a výber nastaví podľa identity
   (`Loadouts[idx].AmmoIdentifier` vyhľadané v aktuálnom zozname
   `AmmoIdentifiers[]`), nie podľa predchádzajúceho textu v comboboxe.
4. `DynListReposition` — prekreslí celý zoznam (vrátane `ChkQBItem`
   itemov v riadkoch, ktorých `Checked` stav sa berie z perzistentného
   `Loadouts[idx].ItemSlots[slot]`, nie z aktuálneho UI stavu).

**Item-checklist v riadku JE ŽIVÝ** (nie jednorazový snapshot pri
pridaní, ako pôvodne navrhnuté) — zobrazuje **všetky** aktuálne
dostupné QB item-sloty, s možnosťou kedykoľvek zaškrtnúť/odškrtnúť
priamo v riadku (`DynListRowItemCheckClick`). Horný item-box slúži len
ako **predvyplnenie** pri pridaní nového riadku (`DynListAddItem`
skopíruje aktuálny stav `ChkItemTop[]` do `Loadouts[].ItemSlots[]`).
Toto je zámerný odklon od pôvodného návrhu "Snapshot pri pridaní" —
zjednotené so správaním munície, ktorá bola vždy živo editovateľná (
inkonzistencia zistená a opravená počas implementácie).

**Zarovnanie itemov v riadku:** pozícia (`Left`/`Top`) sa počíta podľa
**priebežného počtu reálne vyplnených QB item-slotov** (`matchCount`),
nie podľa absolútneho čísla QB slotu (`i`). Bez tejto opravy vznikali
medzery, ak boli medzi vyplnenými slotmi prázdne (napr. sloty 6,7,8
prázdne, item až v slote 9 — bez opravy by skočil na pozíciu vypočítanú
z "9" namiesto nadviazania hneď za posledný zobrazený item).

**Pool štruktúra `TDynList` (kompletná, po Fáze A):**
```pascal
TDynList = record
  Tab: TTabSheet;
  DividerLine: TPanel;
  ListPanel: TPanel;
  BtnPageUp, BtnPageDown: TButton;
  LblPageInfo: TLabel;
  PageIndex, PageSize: integer;

  CmbVariants, CmbEvent: TComboBox;
  LblEvent: TLabel;
  EdtSearch: TEdit;
  CmbAmmoTop: TComboBox;
  ChkItemTop: TLoadoutItemChecks;      // = array[1..10] of TCheckBox
  BtnAdd: TButton;
  LblStatus: TLabel;

  // POOL (vytvorený raz, MAX_DYN_ITEMS slotov)
  ChkRowEnabled: array[1..MAX_DYN_ITEMS] of TCheckBox;
  LblItems: array[1..MAX_DYN_ITEMS] of TLabel;
  BtnRemove: array[1..MAX_DYN_ITEMS] of TButton;
  ChkSteal, ChkBoard, ChkFollow, ChkBastion: array[1..MAX_DYN_ITEMS] of TCheckBox;
  CmbAmmo: array[1..MAX_DYN_ITEMS] of TComboBox;
  ChkQBItem: array[1..MAX_DYN_ITEMS] of TLoadoutItemChecks;

  // DATA (čisté hodnoty, žiadne referencie na objekty)
  ItemNames: array[1..MAX_DYN_ITEMS] of string;
  RowEnabled: array[1..MAX_DYN_ITEMS] of boolean;
  Loadouts: array[1..MAX_DYN_ITEMS] of TTargetLoadout;
  ItemCount: integer;

  Category: THuntCategory;
  MasterNames, MasterLabels, MasterEvents: array[1..MAX_TARGET_BITMAPS] of string;
  MasterCount: integer;
end;
```

### Perzistencia (07_settings.scar)

`SaveDynList`/`LoadDynList` rozšírené o loadout polia v **tej istej**
INI sekcii ako `NPCList`/`MonstersList`/`LootList` (žiadna nová sekcia).
Formát per riadok `i`: `Steal{i}`, `Board{i}`, `Follow{i}`, `Bastion{i}`
(0/1), `AmmoId{i}` (string, `QuickbeltItems[].Identifier` — pozri
poznámku o sémantike vyššie), `ItemSlots{i}` (10-znakový reťazec
`'0'`/`'1'`, kompaktnejšie než 10 samostatných kľúčov). Ak
`ItemSlots{i}` reťazec nemá dĺžku presne 10 (zastaraný/poškodený
záznam), fallback je všetko `false` + `LogWarn`.

`ApplySettingsToForm` volá `LoadDynList` (×3, cez wrapper
`LoadAllDynLists_SafeCall`) **PRED** `LoadQBConfig_SafeCall`, a následne
`RefreshAllDynListsFromQB` (cez `RefreshAllDynListsFromQB_SafeCall`) **PO**
ňom — obe cez `ThreadSafeCall`; dôvod pozri v sekcii "ThreadSafeCall a
živé UI kontrolky pred zobrazením formulára" vyššie.

### Rozdelenie na fázy

- **Fáza A (HOTOVÁ):** `TTargetLoadout` typ + plné UI rozšírenie
  (Steal/Board/Follow/Bastion checkboxy, živá munícia, živý item-
  checklist) + uloženie do `Config` + perzistencia do INI.
- **Fáza B (HOTOVÁ):** `ApplyTargetLoadoutsToRuntime`
  (`13_detection_targets.scar`, volaná zo `ShipwreckBot.scar` hlavného
  bloku hneď po `ProcessConfig`) prejde `Config.TargetLoadouts[]` a
  premietne:
  - `AllowFollow` → `RegisterMobileVariant`/`SetMobileVariantEnabled`
    (nahradzuje pôvodnú natvrdo napísanú `ConfigureMobileTargets`).
  - `AllowBastion` → `RegisterBastionVariant`/`SetBastionVariantEnabled`.
  - `ItemSlots[1..10]` → `RegisterItemSlotsVariant`/`SetItemSlotEnabled`
    (číta `TryUseCombatItems`, `30_combat.scar`).
  - `AmmoIdentifier` → `ResolveAmmoIdentifierToVKKey` (hľadá identifikátor
    v celom aktuálnom Quickbelte, nie podľa pozície/slotu) →
    `RegisterAmmoForVariant` (nahradzuje pôvodnú natvrdo napísanú
    `ConfigureAmmoVariants`).
  `AllowSteal`/`AllowBoard` **zostávajú len UI placeholder** — žiadna
  reálna logika v `30_combat.scar`/`40_state.scar` (Board je zatiaľ
  globálne, Steal by navyše potrebovalo kontrolu HP cieľa; budúca
  samostatná téma).

---

## Hlavná slučka (40_state.scar)

```pascal
procedure MainTick;
begin
  if HandleSunkRepair then Exit;
  CheckAndClosePopups;

  if TryEnterChestMap then begin RunChestMapLoop; ...; Exit; end;
  if TryEnterBonusMap(enteredBM) then begin RunBonusMapLoop(enteredBM); ...; Exit; end;

  IslandCheck;
  if HandleForceRepair then Exit;
  HandleRepair;
  NavigateByMode;
  if TryHuntAllCategories then Exit;

  if not IsShipMovingFast then LongRangeTravel;
end;
```

`TryEnterChestMap`/`TryEnterBonusMap` sa skúšajú v KAŽDOM tiku, bez
"gate" podmienky (BM slot sa jednoducho stlačí, ak tam nič nie je,
countdown sa nespustí a funkcia rýchlo pokračuje ďalej — toto je
akceptované správanie, nie bug).

`TryHuntAllCategories` iteruje `Config.HuntPriority[1..3]`, first-match
exit. `NavigateByMode` rieši len minimapové dot-sledovanie (pnNPCHunt/
pnChestHunt) — v `pnTravel` nerobí nič, navigácia sa deje výhradne cez
`LongRangeTravel` keď loď stojí.

**Corner-run bol úplne odstránený** (ComputeCornerWaypoints,
ShouldRunCornerRun, RunCornerRunCycle, CornerWaypointX/Y, CornerRunIndex,
LastCornerRunTime, CORNER_RUN_INTERVAL_MS/EDGE_MARGIN/ARRIVAL_TOLERANCE
— nič z toho v projekte už nie je). Keď loď stojí a niet cieľa, vždy len
`LongRangeTravel` (jednoduchý jednorazový skok: MMMove → Drive → Center).

---

## Bojová logika — klasické more (30_combat.scar)

`EngageTarget(targetType)`: `FindTarget` → ammo switch → klik →
`BreakCameraTracking` → `FindAttackPosition`/`FindWaterNear` →
`MoveToPoint` → čakaj na Attack tlačidlo → `Attack` →
`WaitForTargetDestroyed` → `Center`.

**Detekcia stavu boja cez Attack tlačidlo (3 vizuálne stavy):**
1. `Bmp_AttackButton_Visible` — "svieti". Pred prvým výstrelom = pripravený
   strieľať. Počas streľby, keď sa znova prebliká do tohto stavu = cieľ
   zničený (primárny signál konca boja).
2. `Bmp_AttackCooldown` — hodinový overlay (~400-485ms) po KAŽDEJ akcii
   (výstrel, stop, ammo zmena) — aj po vlastnej streľbe, aj keď cieľ
   vypadol z dosahu. Samo osebe nič neznamená.
3. `Bmp_AttackButton_Default` — neaktívny (žiadny cieľ).

`LastCombatActionTime` sa zaznamená pri každom `Attack`/`StopAttack`.
Cooldown mimo `OWN_ACTION_IGNORE_MS` (1000ms) od poslednej našej akcie =
hra sama prerušila streľbu → spustí sa `CheckAndContinueAttack` (E-check):
`StopAttack` → wait 800ms → ak tlačidlo svieti, cieľ žije, obnov streľbu;
ak nie, cieľ preč/mŕtvy. E-check sa spúšťa aj pri vypršaní
`SAFETY_CHECK_INTERVAL`, aj pri strate mobilného sledovania.

**Toto NEPLATÍ pre bonusové mapy** — tam sa Attack tlačidlo NEPREBLIKÁVA
pri smrti NPC (potvrdené testovaním). BM modul preto nepoužíva
`WaitForTargetDestroyed`/`CheckAndContinueAttack` — pozri sekciu nižšie.

Mobilné ciele (napr. Crystal_Vuur) sledované cez `FindTargetRingCenter`
(žltý prsteň) alebo `FindCrystalVuurByIcon`, nudge systém v pravidelných
intervaloch (`MOBILE_NUDGE_INTERVAL_MS`).

---

## El Dorado — truhličková mapa (33_el_dorado.scar)

`IsCountdownVisible` (Bmp_ChestMapCountdown) a `IsOnChestMap`
(Bmp_ChestMapLeaveButton) — **tieto dve bitmapy sú zdieľané so
zverokruhovými bonusovými mapami** (rovnaký "opustiť mapu" panel a
rovnaká countdown grafika naprieč všetkými typmi bonus/raid máp,
potvrdené testovaním).

`TryEnterChestMap`: klik na talent ikonku → čaká na reálny
`IsCountdownVisible` signál (nie pevný Wait) → počas countdownu priebežne
`SetZoomLevel(0)` → ak countdown skončí príliš rýchlo
(`< CHESTMAP_COUNTDOWN_MIN_MS`), považuje sa za prerušenie → inak
`Wait(CHESTMAP_TELEPORT_PAUSE_MS)` → `IsOnChestMap` potvrdí vstup →
natvrdo nastaví `Position.MapTheme := 1` (El Dorado má vždy modrú tému).

`RunChestMapLoop`: `SetZoomLevel(100)` na konci (natvrdo, žiadne
ukladanie/obnovenie predošlej hodnoty zoomu — El Dorado jednoducho vždy
ide 0→100).

---

## Zverokruhové bonusové mapy (34_bonus_maps.scar) — IN PROGRESS

**Stav: rozpracované, aktuálna implementácia NEFUNGUJE dobre v praxi.**
Pozri TODO.md pre presný popis problému a plán ďalšieho postupu. Táto
téma je momentálne ODLOŽENÁ v prospech Quickbelt/TTargetLoadout práce.

Čo funguje spoľahlivo:
- `IsOnBonusMap` (zdieľaná bitmapa s El Doradom)
- `TryEnterBonusMap` — skúša Quickbelt sloty z `Config.BM.Entries[]` v
  poradí, čaká na reálny countdown signál (`IsCountdownVisible`, zdieľaná
  s El Doradom), po úspešnom vstupe volá `ResolveMapTheme` (auto-detekcia
  farby mora — DÔLEŽITÉ: BM arény majú RÔZNE farby mora podľa mapy,
  nie je to fixné ako pri El Dorade)
- `GetShipQuarterOnMinimap` — port `getquarter`/`middlequarter` z
  referenčného nemeckého bota, minimapa je 90x90px (potvrdené, žiadny
  prepočet netreba)

Čo nefunguje/je otvorený problém:
- **Meranie vzdialenosti k NPC len na minimape je nespoľahlivé** keď
  je NPC obkľúčenie zo všetkých strán (bežný scenár vo vlnách) — loď sa
  zasekne, ústupuje opakovane bez efektu.
- **Detekcia smrti NPC nefunguje** — Attack tlačidlo sa NEPREBLIKÁVA pri
  zabití na BM (na rozdiel od klasického mora). Aktuálne riešenie
  (cyklicky N+F bez podmienky, ako referenčný bot) je provizórne.
- Používateľ sa rozhodol **navrhnúť úplne vlastnú novú logiku** namiesto
  ďalšieho portovania starých referenčných botov — pozri TODO.md.

**Používateľove pozorovanie zo screenshotov (referencia pre nový
algoritmus):** keď je loď obkľúčená NPC zo všetkých strán, správna
taktika je presunúť sa smerom s NAJMENŠOU hustotou NPC (do rohu/na jednu
stranu), aby sa všetky NPC "zoradili" na jednu stranu a dali sa
kontrolovane odstreľovať, namiesto chaotického ústupu na všetky strany.

**SCAR Divi API poznámky relevantné pre tento modul** (pozri sekciu
nižšie "Overené SCAR Divi API rozdiely") — `FindColorCircleTolerance`
NEEXISTUJE v 3.41, `FindColorSpiralTol` má odlišnú signatúru
`(const SX, SY: Integer; out X, Y: Integer; const Color, XS, YS, XE, YE, Tol: Integer)`
— teda ODDELENÝ štartovací bod (SX,SY) od výstupu (X,Y), nie zdieľaný
ako stará `FindColorSpiralTolerance`.

Reference materiál (mimo repozitára, poslal používateľ v chate): dva
staré Seafight BM boty (BonusMapBot v1.9.1 z 2016, a nemecký "New" bot)
— oba používali len minimapové meranie vzdialenosti (Manhattan či
euklidovská, rádovo 4-8px), žiadny z nich neriešil "obkľúčenie zo
všetkých strán" elegantne.

---

## Overené SCAR Divi API rozdiely (verzia 3.41, oproti starším manuálom)

Tieto boli zistené web-searchom a testovaním v tejto session — dôležité
pre budúce použitie farebných/bitmapových vyhľadávacích funkcií:

- `FindColorCircleTolerance` — **NEEXISTUJE v 3.41** (bola v manuáli
  označená "Deprecated Functions", platná len 3.00→3.34). Kompilátor
  hlási "unknown identifier".
- `FindColorSpiralTolerance` → premenovaná na `FindColorSpiralTol` V
  SCAR Divi 3.35+, ale **so ZMENENOU signatúrou**:
  ```pascal
  function FindColorSpiralTol(const SX, SY: Integer; out X, Y: Integer;
                              const Color, XS, YS, XE, YE, Tol: Integer): Boolean;
  ```
  SX,SY = štartovací bod hľadania (samostatné vstupné parametre), X,Y =
  výstup (nájdené súradnice). NIE JE to isté ako stará `var X, Y` kde by
  sa vstup/výstup zdieľal v tých istých premenných.
- `function FindBitmap(out X, Y: Integer; const Bmp: TSCARBitmap; const XS, YS, XE, YE: Integer): Boolean;`
  — `TSCARBitmap` sa používa PRIAMO ako parameter, žiadna konverzia na
  Integer handle netreba.
- Iné premenovania v 3.35+ (z changelogu, pre referenciu): `FindBitmapIn→
  FindBitmap`, `FindBitmapToleranceIn→FindBitmapTol`, `HoldMouse→
  MouseBtnDown`, `ReleaseMouse→MouseBtnUp`, `KeyDown→VKeyDown`, `KeyUp→
  VKeyUp`, `MoveMouse→SetMousePos`, `FindColorTolerance→FindColorTol`,
  `FindColorsTolerance→FindColorTolEx`, `BitmapFromString→
  BmpFromStrLegacy`.
- `TComboBox.Create` MIMO `ThreadSafeCall` kontextu spôsobuje deadlock
  (potvrdené izolovaným testom). `TCheckBox`/`TLabel`/`TButton.Create`
  mimo `ThreadSafeCall` FUNGUJE bez problému. Pri pridávaní UI kontroliek
  za behu (nie v pôvodnom `ConfigForm_Init`) treba zvážiť, či daný typ
  kontrolky vyžaduje `ThreadSafeCall` wrapper. **Rovnaké obmedzenie platí
  aj pre MODIFIKÁCIU existujúcich `TComboBox` (napr. `.Items`, `.ItemIndex`)
  z kontextu mimo `ThreadSafeCall` — vrátane comboboxu v ešte nezobrazenej
  (neaktívnej) záložke, kde ešte ani nemá vytvorené okno (handle)** —
  pozri `LoadAllDynLists_SafeCall`/`RefreshAllDynListsFromQB_SafeCall` a
  detailný rozbor v sekcii "ThreadSafeCall a živé UI kontrolky pred
  zobrazením formulára".
- Čítanie hodnôt z UI kontroliek (napr. `TComboBox.ItemIndex`) PO
  `FreeForm` na rodičovskom formulári tiež spôsobuje deadlock — treba
  si potrebné hodnoty vždy skopírovať do obyčajných premenných/Config
  PRED zavolaním `FreeForm`.
- `UInt64` typ **NEEXISTUJE** v SCAR Divi 3.41 ("unknown type") — použiť
  `Integer` s `GetTickCount` namiesto `GetTickCount64` (strop ~49 dní,
  akceptovateľné pre bežné behy bota).
- `TImage.Picture := TSCARBitmap` **nefunguje** (type mismatch) —
  `TImage.Picture` očakáva `TPicture`/`TBitmap`, nie `TSCARBitmap`.
  Kreslenie cez `TSCARBitmap.DrawTo(nejaký_TPanel, ...)` na Canvas
  komponentu tiež spôsobovalo chyby a bolo zamietnuté ako prístup.
  **Funkčné riešenie:** `LoadFromFile(ImgComponent, cesta_k_súboru)` —
  načíta `.bmp` súbor priamo do `TImage`. Ikonky sa teda musia
  distribuovať ako fyzické súbory (`includes\bitmaps\icons\*.bmp`),
  nie ako bitmapové stringy vo vnútri `.scar` kódu.
- `TImage.OnClick` funguje spoľahlivo (potvrdené testom).
- `TPanel.Color` funguje, ALE iba s `ParentBackground := false`
  nastaveným explicitne — inak zostáva vizuálne "priehľadný"/témovaný
  bez ohľadu na nastavenú farbu. Odporúča sa spolu s `BevelOuter := bvNone`.
- `TLabel.Font.Color` a `Font.Style := [fsBold]` fungujú vnútri
  `TPanel` bez problému (potvrdzuje a rozširuje už známy fakt, že
  `Font.Color` funguje na `TLabel`).
- Pri dynamickom prepočítavaní pozícií riadkov v zozname (napr. po
  zmazaní jedného riadku) treba iterovať presne po reálne vytvorený
  počet sub-prvkov na riadok (napr. počet vytvorených item-checkboxov),
  NIE po fixný strop poľa — prístup na nevytvorený/nil objekt (napr.
  `.Top` na nevytvorenom `TCheckBox`) spôsobí pád aplikácie **bez
  chybovej správy** (tichý crash). **DOPLNENÉ (Fáza A skúsenosti):**
  toto neplatí len pri iterácii cez sub-prvky, ale aj pri presúvaní
  referencií na kontrolky medzi poľami (`list.ChkItems[i] := list.ChkItems[i+1]`)
  — spôsobuje "duchov" (dva sloty ukazujúce na ten istý objekt). Riešenie:
  pool/data separation, pozri sekciu "Scroll problém" vyššie.
- **`TScrollBox` je na Win32 nespoľahlivý pri manuálnom scrollovaní**
  (pozri rozsiahlu sekciu "Scroll problém a jeho riešenie" vyššie) —
  nepoužívať pre nové dynamické zoznamy, použiť `TPanel` + stránkovanie.
- Priame programové priradenie `TComboBox.ItemIndex` **nevyvoláva
  `OnChange`** — ak treba reagovať na zmenu vyvolanú aj programovo (nie
  len klikaním myšou), treba po priradení `.ItemIndex` explicitne
  zavolať zodpovedajúcu refresh/handler logiku ručne.

---

## Detekcia mapovej témy (11_detection_map.scar)

`DetectMapTheme` vzorkuje 25 bodov (mriežka 5x5, rozstup 50px) okolo
stredu `Position.SeaMap`, porovnáva s `MapThemes[1..4].WaterColor`,
vracia tému s najvyšším skóre zhody (0 ak žiadna nezískala zásah).
`ResolveMapTheme` (boolean): ak `Config.MapTheme = MAP_THEME_AUTO (0)`,
zavolá `DetectMapTheme` a nastaví `Position.MapTheme`; inak použije
manuálne nastavenú hodnotu. Vracia `false` len ak auto-detekcia zlyhala
úplne (skóre 0 pre všetky témy) — **NEVRACIA priamo tému ako integer**,
mení `Position.MapTheme` ako vedľajší efekt.

`Position.SeaMap` je statická obrazovková súradnica (deteguje sa raz pri
štarte), takže zostáva platná aj po teleporte na inú mapu (BM aréna) —
`ResolveMapTheme` funguje správne aj tam bez potreby prehodnocovania
súradníc panelu.

---

## Zoom (14_zoom_control.scar)

`SetZoomLevel(percent: integer)` — jediná verejná funkcia, lazy
kalibruje pri prvom použití (`CalibrateZoomTrack`, meria skutočný
px/percent pomer cez overshoot drag). Žiadna "SetZoomBack" ani
save/restore mechanizmus — volajúci kód si musí sám pamätať/natvrdo
nastaviť želanú hodnotu (napr. El Dorado ide vždy 0→100, BM modul ide
`BONUSMAP_ZOOM_LEVEL`→100).

---

## Detekcia pohybu lode (21_ship_status.scar)

- `IsShipMoving` — pomalá, 2 vzorky oddelené `Config.Timing.CheckMoveWait`
- `IsShipMovingFast` — rýchla, vyžaduje 2 zhodné vzorky za sebou (350ms
  odstup), strop 1500ms; používaná v `MainTick`
- `WaitUntilShipStops(Quick)` — čaká na zastavenie s maxWaitMs stropom
- `IsShipStationaryQuick(var curX, curY: integer): boolean` — najrýchlejší
  test, 2 vzorky 200ms od seba, vracia aj aktuálnu pozíciu cez var
  parametre (POZOR: parametre sú výstupné súradnice lode, NIE nejaký
  iný vstup — časté miesto chyby pri volaní s nesprávnymi argumentmi)

---

## Zoznam bitmáp — kľúčové zdieľané

- `Bmp_ChestMapCountdown` — countdown UI, zdieľaná El Dorado + BM
- `Bmp_ChestMapLeaveButton` — "opustiť mapu" panel, zdieľaná El Dorado + BM
- `Bmp_AttackButton_Visible` / `_Default` / `Bmp_AttackCooldown` —
  klasický boj (30_combat.scar)
- Cieľové bitmapy (NPC/Shipwreck/Chest/Glitzy varianty) — `05_bitmaps.scar`,
  naplnené do `TargetBitmaps[]` cez `AddTargetBitmap`

---

## Konštanty vzťahujúce sa na BM (01_constants.scar)

```pascal
BONUSMAP_COUNTDOWN_DURATION_MS = 15000;    // potvrdené presne v hre
BONUSMAP_COUNTDOWN_MIN_MS = 13000;
BONUSMAP_TELEPORT_PAUSE_MS = 2000;
BONUSMAP_ZOOM_LEVEL = 100;
BONUSMAP_DISTANCE_CHECK_INTERVAL_MS = 1000;
BONUSMAP_DISTANCE_SAFETY_MARGIN_PX = 10;   // pravdepodobne nepoužívané po redesign na Min/MaxDist
BONUSMAP_MOVE_PIXEL_DISTANCE = 250;        // klikací posun pri ústupe, needs tuning
MAX_QUICKBELT_ENTRIES = 10;                // sloty 0-9, spoločné pre BM aj Quickbelt koncept
MAX_QB_ITEMS = 200;                        // strop master zoznamu Quickbelt itemov (quickbelt_items.scar)
VK_KEY_0 = 48;   // + VK_KEY_1..9 (49-57), súvislý rozsah
```

Poznámka: `BONUSMAP_MINIMAP_NPC_COLOR`/`BONUSMAP_MINIMAP_NPC_TOLERANCE`
boli navrhnuté ale ZAMIETNUTÉ — používa sa existujúca `MM_DOT_COLOR_NPC`
(39423) a `MM_DOT_TOLERANCE` (20), keďže NPC bodky na BM minimape majú
rovnakú farbu ako na klasickom mori.

Konštanty pre TTargetLoadout UI layout (06_configform.scar, nie
01_constants.scar — sú lokálne pre formulár):
```pascal
LOADOUT_ROW_HEIGHT = 78;
LOADOUT_SUBROW1_Y = 0;
LOADOUT_SUBROW2_Y = 26;
LOADOUT_SUBROW3_Y = 50;
LOADOUT_ITEM_WIDTH = 135;
TOP_ITEMBOX_TOP = 85;
TOP_ITEMBOX_HEIGHT = 50;
TOP_ITEM_WIDTH = 135;
LISTPANEL_TOP = 140;
```
