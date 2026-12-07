# Korálová laguna: analýza žánru a architektura aplikace

Autor: Petr Fait · Datum poslední změny: 2026-12-07 · Verze dokumentu: 1.0.0

> **Závěr:** Fishdom stojí na čtyřech pilířích: match-3 úrovně, dvě měny (mince a diamanty), životy a akvárium, které hráče motivuje se vracet. Korálovou lagunu stavíme jako **samostatnou hru stejného žánru na šířku** s vlastním světem, vlastními prvky a férovější ekonomikou. Technicky doporučuji **TypeScript + Phaser 3 + Capacitor**: herní jádro je čistá, deterministická a testovatelná logika, vykreslování je oddělená vrstva a úrovně jsou data (JSON), ne kód. MVP má 60 úrovní, 1 akvárium, životy, mince a 1 minihru.

**Obsah:** [1. Analýza Fishdomu](#1-analýza-fishdomu) · [2. Co převzít a co jinak](#2-co-převzít-a-co-udělat-jinak) · [3. Herní design](#3-herní-design-korálové-laguny) · [4. Výpočty a vzorce](#4-výpočty-a-vzorce) · [5. Grafika a UX na šířku](#5-grafika-a-ux-na-šířku) · [6. Technická architektura](#6-technická-architektura) · [7. Datové modely](#7-datové-modely) · [8. Testování a vyvažování](#8-testování-a-vyvažování) · [9. Plán vývoje](#9-plán-vývoje) · [10. Pokyny pro vývoj](#10-pokyny-pro-vývoj-pravidla-architektury) · [Zdroje](#zdroje)

---

## 1. Analýza Fishdomu

Fishdom (Playrix) je mobilní match-3 hra s metahrou zařizování akvárií. Údaje níže pocházejí z oficiálního centra nápovědy Playrix a z průvodců třetích stran. Hra se průběžně mění, takže čísla od třetích stran berte jako orientační. Neověřené údaje jsou označené.

### 1.1 Herní smyčka

```
 ┌─────────────┐  výhra: mince,   ┌──────────────┐  krása akvária   ┌─────────────────┐
 │ match-3     │ ───────────────► │ akvárium     │ ───────────────► │ 3 hvězdy krásy  │
 │ úroveň      │  hvězdy, šance   │ ryby, dekor  │                  │ → další akvárium│
 └─────▲───────┘  na diamanty     └──────┬───────┘                  └─────────────────┘
       │ prohra = −1 život               │ krmení / čištění = mince, občas diamant
       │                                 ▼
 ┌─────┴───────┐   diamanty: boostery, tahy navíc, doplnění životů
 │ životy (5)  │ ◄──────────────────────────────────────────────── obchod / eventy
 └─────────────┘
```

### 1.2 Měny

| Měna | K čemu slouží | Jak ji hráč získá |
|---|---|---|
| **Mince** | nákup ryb a dekorací do akvária | výhra v úrovni, minihry, krmení ryb (i u přátel), čištění akvária |
| **Diamanty** (prémiová) | boostery, tahy navíc v úrovni, doplnění životů | sbírání hvězd, jednorázové bonusy (propojení účtu, newsletter), krmení a čištění (občas), eventy, nákup |

- Mince a diamanty **nejde navzájem směnit**. To je klíčové designové rozhodnutí: metahra (akvárium) a obtížnost (diamanty) mají oddělené ekonomiky.
- Prodej předmětu z akvária vrátí jen **50 % ceny** a sníží krásu akvária.

### 1.3 Životy

- Maximum je **5 životů**. Prohraná úroveň stojí 1 život.
- Životy se obnovují časem, posílají si je členové týmu a dají se doplnit za diamanty. Za poslání života zpět hráč dostane mince (třetí strana).
- Existují časově omezené odměny **„neomezené životy“** (např. 30 min až několik hodin).
- **Gold Pass** (placená sezónní propustka) zvyšuje maximum na **8 životů**.

### 1.4 Úrovně

- **Typy cílů:** sesbírat X kusů daného předmětu (hvězdice, mušle, perly…), dosáhnout skóre, odstranit překážky. U překážek je cílem nejčastěji vyzvednout zlaté nugety.
- **Omezení:** pevný počet tahů. Po vyčerpání tahů nabídne hra tahy navíc za diamanty, což je hlavní místo monetizace.
- **Obtížnost:** běžné, **Hard** a **Super Hard** úrovně. Těžké úrovně dávají za výhru na první pokus diamanty (třetí strana).
- **Překážky:** např. žula, kterou podle průvodců rozbijí jen boostery, bahno/písek, bedny, zlaté nugety k vyzvednutí.
- **Rozsah:** podle průvodce z roku 2026 přes **19 500 úrovní** a zhruba **50 nových každý týden** (neověřeno oficiálně).

### 1.5 Speciální prvky a boostery

Přesná pravidla se mezi verzemi a zdroji liší. Shoda panuje v principu, ne v číslech.

| Prvek | Jak vzniká (dle průvodců) | Účinek (orientačně) |
|---|---|---|
| Blesk / raketa | 4 v řadě | vyčistí řádek nebo sloupec |
| Bomba | 5 kamenů do L nebo T | výbuch v okolí (poloměr ~2) |
| Dynamit | 6 kamenů | větší výbuch (poloměr ~3) |
| Hlavice (warhead) | 7 kamenů | velký výbuch nebo kříž přes několik řádků a sloupců |
| Duhová mušle | 5 v řadě | smaže všechny kameny jedné barvy |

- **Kombinace** dvou speciálních prvků prohozením spolu dají silnější efekt, např. bomba + blesk nebo dva blesky, a výbuchy spouštějí řetězové reakce.
- **Boostery před úrovní:** úroveň začíná s bombou nebo dynamitem na desce.
- **Boostery v úrovni:** např. kladivo, které rozbije jeden kámen. Použití nestojí tah.

### 1.6 Akvárium (metahra)

- Za mince hráč kupuje **ryby a dekorace**. Každý předmět přidá body **krásy**.
- Za dosažené prahy krásy získá **hvězdy krásy**. Po **3 hvězdách** se odemkne **další akvárium**.
- **Hlad:** nově koupené ryby mají hlad hned, pak zhruba **jednou za 12 hodin**, a to jen v posledních 3 odemčených akváriích, dokud nejsou dokončená. Nakrmení ryby se odvděčí mincemi, občas diamantem.
- **Čištění:** akvárium se postupně špiní. Hráč ho vyčistí houbou tažením a dostane mince nebo diamant.

### 1.7 Minihry

- Občas **nahradí běžnou úroveň**: krátká logická záchrana rybky. Hráč vytahuje kolíky, otáčí lopatky nebo přesouvá trubky, aby rybku nesnědl žralok, krabi nebo medúza.
- Při neúspěchu jde minihru zkusit znovu. Odměnou jsou mince a diamanty.

### 1.8 Eventy a monetizace

- **Sezónní výzvy** se zdarma a placenou větví (Gold Pass): poukázky, neomezené boostery, sezónní dekorace a mazlíčci, **diamantový sejf** (body → klíče → diamanty, jen s Gold Passem).
- **Eventy** jako Diamond Rush nebo hledání pokladu, týmy, posílání životů.
- Recenze hráčů kritizují stále agresivnější monetizaci a zdražování propustky. Je to anekdotické, ale jako varování užitečné.

### 1.9 Proč to funguje (psychologie smyčky)

1. **Krátká relace** (1–3 min na úroveň) a jasný cíl.
2. **Viditelný pokrok** mimo úrovně: akvárium roste i ve dnech, kdy se nedaří.
3. **Životy dávkují hraní.** Hráč se vrací za 30–60 minut.
4. **Těsné prohry** (chybí 1–2 kusy) nabízejí tahy navíc ve chvíli, kdy je ochota platit nejvyšší.
5. **Péče o ryby** (hlad a čistota) vytváří důvod se vrátit, i když hráč zrovna nechce hrát úrovně.

---

## 2. Co převzít a co udělat jinak

**Převzít (žánrové principy, ne obsah):** dvě oddělené měny, životy s časovou obnovou, akvárium s krásou a hvězdami, cíle úrovní, speciální prvky z větších shod, minihry jako přestávka, sezónní eventy.

**Neprovádět:** jméno, postavy, konkrétní grafiku, ikonografii, texty, úrovně ani názvy prvků Fishdomu. Všechny prvky mají vlastní tvar, jméno i pravidla (viz kap. 3).

**Udělat lépe:**

| Problém v žánru | Naše řešení |
|---|---|
| tvrdé paywally (úrovně ladění na 20–35 pokusů) | cíl pro těžké úrovně je 4–8 pokusů a ochrana proti frustraci (kap. 4.6) |
| tahy navíc jen za prémiovou měnu | po prohře 1× denně tahy zdarma za odměněnou reklamu nebo za mince |
| diamanty skryté za propustkou | sejf naplnitelný i bez placení, jen pomaleji |
| náhoda na začátku úrovně | generátor zaručí, že první deska má aspoň 3 platné tahy a žádnou hotovou shodu |
| hlad trestá absenci | ryby nikdy neumřou. Hlad jen sníží bonus z akvária, žádná ztráta. |

---

## 3. Herní design Korálové laguny

### 3.1 Herní smyčka

```
ÚROVEŇ ──výhra──► mince + hvězdy ──► AKVÁRIUM (krása ★★★) ──► nové akvárium + nová sada prvků
   ▲  └─prohra──► −1 život                    │
   │                                          ├─ krmení / čištění → mince, perly
   └──── perly: boostery, tahy navíc ◄────────┘
           (každá 10. úroveň = minihra)
```

### 3.2 Měny

| Měna | Role | Zdroj | Utrácí se za |
|---|---|---|---|
| **Mince** | měkká měna, metahra | úrovně, minihry, péče o akvárium | ryby, dekorace, tahy navíc (dražší varianta) |
| **Perly** | tvrdá měna | hvězdy (každé 3), těžké úrovně na 1. pokus, denní úkoly, eventy, nákup | boostery, tahy navíc, životy |
| **Životy** | dávkování | obnova 1 / 30 min, max 5 | pokus o úroveň |

Měny se nesměňují. Všechny ceny a odměny leží v konfiguraci `economy.json`, ne v kódu.

### 3.3 Herní deska

- Mřížka až **9 × 9**, maska tvaru (díry, nepravidelné tvary), 5–6 barev kamenů podle obtížnosti.
- Kameny (vlastní sada): mušle, hvězdice, perla, mořské sklo, ježovka, lístek chaluhy.
- **Gravitace** shora dolů, na pokročilých úrovních i portály a skluzy.
- Prohození je platné, jen když vznikne shoda, nebo když se prohazují dva speciální prvky.

### 3.4 Speciální prvky (vlastní)

| Prvek | Vzniká z | Účinek |
|---|---|---|
| **Proud** (vodorovný/svislý) | 4 v řadě | vyčistí celý řádek / sloupec |
| **Vír** | L nebo T (5 kamenů) | výbuch 5 × 5 (poloměr 2) |
| **Gejzír** | 6 kamenů v jedné skupině | výbuch poloměru 3 + rozhodí 3 proudy |
| **Perleťová lastura** | 5 v řadě | smaže všechny kameny barvy, se kterou byla prohozena |

**Matice kombinací** (prohození dvou speciálních):

| | Proud | Vír | Gejzír | Lastura |
|---|---|---|---|---|
| **Proud** | kříž (řádek + sloupec) | kříž široký 3 | 3 řádky + 3 sloupce | všechny kameny barvy se mění na proudy a spustí se |
| **Vír** | | výbuch poloměru 4 | výbuch poloměru 5 | barva se mění na víry |
| **Gejzír** | | | celá deska kromě nezničitelných | barva se mění na gejzíry |
| **Lastura** | | | | vyčistí celou desku |

### 3.5 Překážky (vlastní)

| Překážka | Vrstvy | Odstraní se |
|---|---|---|
| **Písek** (pod kamenem) | 1–2 | shodou na políčku |
| **Ledová krusta** (na kameni) | 1–3 | shodou nebo výbuchem; kámen se nehne |
| **Síť** (zamčený kámen) | 1 | shodou s ním, pak se uvolní |
| **Bedna** | 1–3 | shodou vedle ní nebo výbuchem |
| **Korálová skála** | ∞ | jen speciálním prvkem nebo boosterem |
| **Bahno** (šíří se) | 1 | shodou vedle; když se v tahu žádné nezničí, rozšíří se o 1 políčko |
| **Kotva** (předmět k vyzvednutí) | – | musí propadnout na spodní okraj |

Nová překážka se vždy představí **samostatnou výukovou úrovní** a dalšími 2–3 lehkými úrovněmi.

### 3.6 Cíle úrovní

`collect` (sesbírej kameny) · `clear` (odstraň písek, led, bedny) · `drop` (vyzvedni kotvy) · `score` (jen jako doplněk) · kombinace 1–3 cílů.

### 3.7 Boostery

- **Před úrovní** (perly): Vír na startu, Proud na startu, +3 tahy.
- **V úrovni** (nestojí tah): Kladívko (1 políčko), Harpuna (řádek), Vlna (zamíchá desku).
- Prvních 5 kusů každého boosteru dostane hráč zdarma při jeho představení.

### 3.8 Akvária (metahra)

- Každé akvárium má téma (útes, vrak, ledová laguna, sopečný průduch…), 12–20 předmětů a 3 prahy krásy.
- **Krása** = součet krásy předmětů. Hvězdy jsou na 33 %, 66 % a 100 % maxima.
- **Péče:** hlad každých 8 h (jen poslední 2 akvária), špína po 24 h. Odměna za péči je malá, aby nenahradila hraní úrovní.
- **Prodej** vrací 50 %, ale nesníží hvězdu, která už byla získaná (férovější).

### 3.9 Minihry (vlastní)

Každá 10. úroveň a jako denní bonus. Hráč má 3 pokusy, nestojí životy.

1. **Stavidla:** posouvání přepážek tak, aby voda doputovala k vyschlé rybce a láva ne.
2. **Potrubí:** otáčení dílků potrubí, které spojí zdroj vody s akváriem.
3. **Proud:** nastavení směru proudu šipkami, aby rybka proplula mezi medúzami.

Minihry sdílejí jádro „mřížka + fyzika částic vody“. Každá další minihra je pak hlavně nová data.

### 3.10 Eventy a retence

- **Denní úkoly** (3 denně) a **série výher** (3 výhry v řadě dají Vír na startu).
- **Sezóna** (4 týdny): body za výhry, odměny ve dvou větvích. Placená větev jen zrychluje a zkrášluje, neodemyká obsah.
- **Týmy a dárky životů:** až ve fázi 4, vyžadují backend.

---

## 4. Výpočty a vzorce

Všechny konstanty jsou v `config/*.json`. Vzorce níže jsou výchozí hodnoty pro ladění.

### 4.1 Skóre

```
body_za_kámen = 20
body_speciál  = { proud: 120, vír: 200, gejzír: 300, lastura: 500 }
násobič_kaskády k = 1, 2, 3 … (k-tá vlna v jednom tahu)
skóre_tahu = Σ_k ( k × (počet_kamenů_k × 20 + Σ body_speciálů_k) )
bonus_konec = zbylé_tahy × (vytvoř náhodný Proud a odpal) — „finále“ po výhře
```

### 4.2 Hvězdy

```
★   = splněné cíle
★★  = skóre ≥ prah2 (z dat úrovně; výchozí = 1,4 × median_skóre_bota)
★★★ = skóre ≥ prah3 (výchozí = 1,9 × median_skóre_bota)
```

Prahy počítá **simulační bot** (kap. 8), designér je nezadává ručně.

### 4.3 Odměny

```
mince = 30 + 10 × hvězdy + 6 × zbylé_tahy        (běžná úroveň)
      × 1,5 (hard) × 2 (super hard)
perly = 1 za každé 3 nové hvězdy; +3 za hard / +5 za super hard na první pokus
```

### 4.4 Životy

```
max_životy = 5
obnova     = 1 život / 30 min
aktuální = min(max, uložené + floor((teď − čas_uložení) / 30 min))
```

- Počítá se z času, nikde neběží časovač. Funguje to i offline a po restartu.
- Ochrana proti posunu hodin: čas uložení se porovná s monotónním časem relace a s časem serveru (když je dostupný). Když hodiny skočí dozadu, obnova se zastaví, ale ne obrátí.
- Ztráta života se zapíše **při startu úrovně**, ne při prohře (jinak by šel život zachránit zabitím aplikace). Výhra ho vrátí.

### 4.5 Křivka obtížnosti (pila)

```
cílová_obtížnost(n) = základ(n) + vlna(n)
základ(n) = 0,15 + 0,55 × (1 − e^(−n/400))         // pomalý růst k 0,7
vlna(n)   = { +0,25 pro n mod 10 = 9  (hard)
             { +0,35 pro n mod 30 = 29 (super hard)
             { −0,10 pro n mod 10 = 0  (oddychová / minihra)
obtížnost ≈ 1 − šance_bota_na_výhru (bez boosterů)
```

Doporučené cíle podle průměrného počtu pokusů: běžná 1–2, hard 3–5, super hard 5–8.

### 4.6 Ochrana proti frustraci (dynamická obtížnost, transparentní)

- Po **3 prohrách v řadě** na stejné úrovni dostane hráč nabídku „Vír na startu zdarma“.
- Po **5 prohrách** generátor zvýší šanci na kaskády: doplňované kameny se vybírají s mírnou preferencí barev, které vytvoří shodu. Prahy hvězd zůstanou stejné.
- Nikdy se **nemění cíle ani počet tahů** dané úrovně. Úroveň je pro všechny stejná, jen nová deska je vlídnější.

### 4.7 Náhoda a determinismus

- Generátor **xorshift128+ se semínkem** `seed = hash(levelId, pokus, userSalt)`.
- Stejné semínko a stejné tahy dají vždy stejný výsledek. To umožní přehrávání záznamu, testy, kontrolu podvodů a simulace.

---

## 5. Grafika a UX na šířku

### 5.1 Plátno a škálování

- **Referenční rozlišení 1920 × 1080 (16 : 9)**, pevně na šířku (`orientation: landscape` v manifestu i v Capacitoru).
- Škálování podle kratší strany (`FIT`) a bezpečné zóny `env(safe-area-inset-*)` kvůli výřezům telefonů. Při 4:3 (tablety) i 20:9 (dlouhé telefony) se rozšíří jen pozadí, ovládání zůstane v bezpečné zóně.
- Assety ve dvou hustotách (@1x pro 1080p, @2x pro 1440p+ a tablety), načítané podle `devicePixelRatio`.

### 5.2 Rozvržení herní obrazovky

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ [≡]  Úroveň 42        ❤ 5   🪙 1 240   ⚪ 35                         [⏸]      │  horní lišta 72 px
├────────────────┬───────────────────────────────────────┬─────────────────────┤
│  CÍLE          │                                       │  BOOSTERY           │
│  ◉ 12 mušlí    │            HRACÍ DESKA                │  [kladívko ×2]      │
│  ▦ 18 písku    │            9 × 9, ~860 px             │  [harpuna ×1]       │
│                │         (střed, plná výška)           │  [vlna ×0  +]       │
│  TAHY  17      │                                       │                     │
│  ★ ★ ☆ skóre   │                                       │  maskot / postavička│
│  ▓▓▓▓░░        │                                       │  reaguje na kombo   │
└────────────────┴───────────────────────────────────────┴─────────────────────┘
   levý panel ~420 px          deska ~1000 px                pravý panel ~420 px
```

- Deska je **vždy čtvercová a uprostřed**, panely se zúží až na 280 px. Pod 1280 px šířky (malé telefony) se boostery přesunou pod cíle vlevo.
- Palec: interaktivní prvky v dosahu palců jsou u levého a pravého okraje, deska uprostřed se ovládá tažením.
- **Mapa úrovní na šířku:** cesta po mořském dně běží vodorovně a posouvá se doleva a doprava. Akvária jsou „stanice“ na cestě.
- **Akvárium na šířku:** celá obrazovka, nahoře lišta, dole vysouvací obchod (karusel s předměty).

### 5.3 Výtvarný směr

- **Styl:** ilustrovaná 2D grafika s měkkým stínováním (vektorová předloha → export do atlasu PNG/WebP), ne 3D. Každý objekt má jedno světlo shora, vlastní stín, světlou hranu a 3–4 tóny.
- **Paleta:** hluboké moře `#052a44`, tyrkys `#2fd3e0`, korálová `#ff6b5a`, písek `#f3d39a`, zlatá `#ffc93c`. Každé akvárium má vlastní akcent (vrak: rez, ledová laguna: azur, sopka: oranžová).
- **Kameny:** liší se tvarem i barvou (přístupnost pro barvoslepé) a mají přepínač „symboly na kamenech“.
- **Animace:** skeletální (Spine nebo DragonBones) pro ryby a maskota. Tweeny pro kameny: prohození 120 ms, pád s odrazem 180–260 ms, zmizení 160 ms s částicemi.
- **Efekty:** částice (bubliny, jiskry, pěna), shader vlny pro proudy, kamera se lehce otřese při gejzíru. Vše má volbu „méně pohybu“.
- **Zvuk:** 3 hudební smyčky (mapa, úroveň, akvárium), vrstvené zvukové efekty, stupnice tónů pro kaskády (každá vlna o tón výš).
- **Typografie:** Baloo 2 (nadpisy, čísla), Nunito (text). Plná podpora češtiny.

### 5.4 Přístupnost a pohodlí

Velikost dotykových ploch alespoň 44 dp, kontrast textu 4,5 : 1, režim pro barvoslepé, ztlumení blikání, hra bez zvuku plně srozumitelná, pauza kdykoli, nápověda tahu po 5 s nečinnosti (vypínatelná).

---

## 6. Technická architektura

### 6.1 Volba technologie

| Varianta | Výhody | Nevýhody | Verdikt |
|---|---|---|---|
| **TypeScript + Phaser 3 + Capacitor** | scény, vstup, tweeny, zvuk a načítání v jednom; běží v prohlížeči i jako Android/iOS aplikace; JS ekosystém | výkon WebView na slabých telefonech; nativní funkce přes pluginy | **doporučeno** |
| TypeScript + PixiJS + vlastní framework | maximální kontrola, nejlehčí vykreslování | scény, UI, zvuk a vstup se musí postavit ručně | až když Phaser nebude stačit |
| Godot 4 (GDScript/C#) | nativní výkon, editor scén, export na mobily | nový jazyk a nástroje; webový export je těžší | alternativa pro čistě nativní aplikaci |
| Unity | průmyslový standard žánru | těžké, licence, C#, velké buildy | pro jednoho vývojáře zbytečně těžké |

**Backend** (od fáze 3):

| Varianta | Kdy |
|---|---|
| **Firebase** (anonymní přihlášení + Firestore + Remote Config + Cloud Functions + Analytics) | doporučeno: synchronizace postupu, konfigurace na dálku, ověřování nákupů |
| Google Apps Script + Sheets | jen pro **nástroje**: editor úrovní a vyvažování v Sheets s exportem do JSON a reporty. Jako herní backend ne: kvóty a latence. |
| vlastní server (Node + PostgreSQL) | až při velké škále a týmech/žebříčcích |

### 6.2 Vrstvy

```
┌───────────────────────────────────────────────────────────────────────┐
│  PREZENTACE (Phaser)  scény · vykreslení desky · UI · animace · zvuk  │
│        ▲ poslouchá události                      │ posílá příkazy     │
├────────┼─────────────────────────────────────────▼────────────────────┤
│  APLIKACE   GameFlow (stavový automat) · Router obrazovek · EventBus  │
│             Služby: Lives, Economy, Inventory, Progress, Aquarium,    │
│                     Events, Ads, IAP, Analytics, Audio, Settings      │
├───────────────────────────────────────────────────────────────────────┤
│  JÁDRO (čistý TypeScript, žádné Phaser/DOM/čas/Math.random)           │
│    Board · MatchFinder · SpecialFactory · Resolver · Gravity · Refill │
│    Obstacles · Goals · Scoring · MoveValidator · Hint · Shuffle · RNG │
├───────────────────────────────────────────────────────────────────────┤
│  DATA  levels/*.json · config/*.json · lokalizace · atlasy · zvuky    │
│  PERZISTENCE  SaveStore (IndexedDB/Preferences) ⇄ CloudSync (Firebase)│
└───────────────────────────────────────────────────────────────────────┘
```

**Zlaté pravidlo:** jádro neví nic o vykreslování. Pro každý tah vrátí **seznam kroků** (`SwapStep`, `MatchStep`, `SpawnSpecialStep`, `DamageObstacleStep`, `FallStep`, `RefillStep`, `ComboStep`, …) a prezentace je jen přehraje jako animace. Díky tomu jde jádro testovat v Node bez grafiky a simulační bot může odehrát statisíce her.

### 6.3 Průběh tahu v jádru

```
input(swap a,b)
  → MoveValidator: sousedé? oba hratelné? vznikne shoda nebo jde o 2 speciály?
       ne → [InvalidSwapStep]  (prezentace prohodí a vrátí)
  → loop (vlna k = 1..):
       MatchFinder   → skupiny (řady, L/T, 6+)
       SpecialFactory→ kde a jaký speciál vznikne (preferuj políčko tahu)
       Resolver      → fronta zásahů: shody + aktivované speciály (řetězí se)
       Obstacles     → poškození vrstev, sousední zásahy (bedny, bahno)
       Goals         → odečti cíle, kotvy na dně
       Scoring       → body × k
       Gravity       → pády (i diagonální skluzy, portály)
       Refill        → nové kameny z RNG (± ochrana proti frustraci)
       když žádná shoda → konec smyčky
  → EndOfMove: bahno se šíří, tahy −1, kontrola výhry/prohry
  → když žádný platný tah → Shuffle (zachová speciály a překážky)
```

### 6.4 Stavový automat aplikace

```
Boot → Preload → (první spuštění? Tutorial) → Map
Map → LevelIntro(boostery) → Playing ⇄ Paused
Playing → Won → Finale(bonus za tahy) → Rewards → Map | Aquarium
Playing → OutOfMoves → Offer(tahy navíc) → Playing | Lost → Map
Map ⇄ Aquarium ⇄ Shop ;  Map → MiniGame → Rewards → Map
```

### 6.5 Struktura repozitáře

```
korálová-laguna/
├─ apps/
│  └─ game/                    # Phaser + Vite aplikace
│     ├─ src/
│     │  ├─ core/              # čisté jádro (bez závislostí)
│     │  │  ├─ board/          # Board, Cell, Tile, mask
│     │  │  ├─ rules/          # MatchFinder, SpecialFactory, Resolver, Gravity, Refill
│     │  │  ├─ obstacles/      # každá překážka = 1 soubor implementující rozhraní
│     │  │  ├─ goals/          # Collect, Clear, Drop, Score
│     │  │  ├─ rng.ts          # xorshift128+, seed
│     │  │  └─ steps.ts        # typy kroků pro prezentaci
│     │  ├─ app/               # GameFlow, EventBus, služby (Lives, Economy…)
│     │  ├─ scenes/            # Boot, Preload, Map, Level, Aquarium, Shop, MiniGame
│     │  ├─ view/              # BoardView, TileView, efekty, UI komponenty
│     │  ├─ minigames/         # sdílené jádro mřížky s vodou + jednotlivé hry
│     │  ├─ platform/          # Capacitor: haptika, IAP, reklamy, notifikace
│     │  └─ i18n/              # cs.json, en.json
│     ├─ public/assets/        # atlasy, zvuky, fonty
│     └─ capacitor.config.ts
├─ data/
│  ├─ levels/0001.json …       # úrovně (generované z editoru)
│  └─ config/economy.json, lives.json, specials.json, aquariums.json
├─ tools/
│  ├─ level-editor/            # webový editor úrovní
│  ├─ sim/                     # simulační bot (Node), výpočet obtížnosti a prahů hvězd
│  └─ sheets-sync/             # Apps Script: Sheets ⇄ JSON (vyvažování ekonomiky)
├─ tests/                      # Vitest: jádro, ekonomika, životy, ukládání
└─ docs/                       # tento dokument, ADR (záznamy rozhodnutí)
```

### 6.6 Výkonnostní rozpočet

| Metrika | Cíl |
|---|---|
| snímková frekvence | 60 fps (minimum 50 na 3 roky starém Androidu se střední výbavou) |
| start do mapy | < 3 s, první instalace < 6 s |
| velikost instalace | < 120 MB (úrovně a akvária dalších kapitol stahovat průběžně) |
| draw calls na desce | < 40 (1 atlas pro kameny a překážky) |
| paměť | < 350 MB |
| výpočet tahu v jádru | < 2 ms |

Techniky: textové atlasy, pooling objektů (žádné vytváření a mazání spritů během kaskády), částice v jednom emitoru, vypnuté vykreslování neviditelných scén, komprese WebP.

### 6.7 Ukládání a synchronizace

- **Lokálně:** `SaveStore` přes Capacitor Preferences / IndexedDB. Ukládá se po každé změně stavu s debounce 500 ms a vždy při `pause`/`visibilitychange`.
- **Verze uložení** `schemaVersion` + migrace `migrate_v1_to_v2()…`. Starší uložení se nikdy nezahodí.
- **Cloud (fáze 3):** Firestore dokument `users/{uid}/save`. Konflikty se řeší po polích: postup = max, měny = podle posledního serverem potvrzeného zápisu + deník transakcí.
- **Integrita:** měny se mění jen přes `Economy.apply(transakce)` s deníkem (`id`, `typ`, `částka`, `důvod`, `čas`). Nákupy ověřuje Cloud Function u Google Play / App Store.

### 6.8 Analytika (minimální sada událostí)

`level_start`, `level_win`, `level_lose` (zbylé cíle, použité boostery, pokus č.), `offer_shown` / `offer_accepted`, `currency_earn` / `currency_spend` (zdroj, cíl), `aquarium_purchase`, `minigame_result`, `session_start` / `session_end`. Z nich se počítá skutečná obtížnost úrovní (pokusy na výhru) a zpětně ladí data úrovní.

### 6.9 Bezpečnost a soukromí

Žádné osobní údaje bez souhlasu (GDPR, dětští hráči → režim bez cílené reklamy). Klíče API nikdy v klientovi, ceny a odměny se ověřují na serveru. Ochrana proti posunu času u životů (kap. 4.4).

---

## 7. Datové modely

### 7.1 Úroveň (`data/levels/0042.json`)

```json
{
  "id": 42,
  "schemaVersion": 1,
  "difficulty": "hard",
  "moves": 22,
  "colors": 5,
  "size": [9, 9],
  "mask": ["111111111", "111111111", "110111011", "111111111", "111111111", "111111111", "111111111", "111111111", "111111111"],
  "layers": {
    "sand":  { "cells": [[6,2,2],[6,3,2],[7,2,1]] },
    "crate": { "cells": [[2,4,3]] },
    "ice":   { "cells": [[4,4,1]] }
  },
  "preset": [[0,0,"shell"],[0,1,"shell"]],
  "spawn": { "weights": { "shell": 1, "star": 1, "pearl": 1, "glass": 1, "urchin": 1 }, "anchors": 3 },
  "goals": [ { "type": "clear", "target": "sand", "count": 9 }, { "type": "drop", "target": "anchor", "count": 3 } ],
  "stars": [null, 9800, 14200],
  "tutorial": null,
  "meta": { "botWinRate": 0.31, "botMedianScore": 7400, "version": "1.2.0" }
}
```

### 7.2 Uložení hráče

```json
{
  "schemaVersion": 1,
  "level": 43,
  "stars": { "1": 3, "2": 2 },
  "currencies": { "coins": 1240, "pearls": 35 },
  "lives": { "count": 4, "savedAt": 1796676392000, "unlimitedUntil": 0 },
  "boosters": { "hammer": 2, "harpoon": 1, "wave": 0, "vortexStart": 1 },
  "aquariums": { "reef": { "owned": ["f1","d1"], "fedAt": 1796600000000, "cleanAt": 1796500000000 } },
  "streak": { "wins": 2 },
  "fails": { "42": 3 },
  "settings": { "music": 0.7, "sfx": 1, "reducedMotion": false, "colorblind": false, "lang": "cs" },
  "ledger": [ { "id": "t_918", "type": "earn", "cur": "coins", "amt": 64, "why": "level_win:42", "at": 1796676392000 } ]
}
```

### 7.3 Ekonomika (`data/config/economy.json`)

```json
{
  "lives": { "max": 5, "regenMinutes": 30, "refillPearls": 12 },
  "rewards": { "coinsBase": 30, "coinsPerStar": 10, "coinsPerMoveLeft": 6, "hardMultiplier": 1.5, "superHardMultiplier": 2 },
  "extraMoves": [ { "moves": 5, "pearls": 9 }, { "moves": 5, "pearls": 15 }, { "moves": 5, "pearls": 24 } ],
  "extraMovesCoinsOncePerDay": { "moves": 3, "coins": 400 },
  "boosters": { "hammer": 6, "harpoon": 9, "wave": 4, "vortexStart": 8, "streamStart": 6, "plus3": 10 }
}
```

---

## 8. Testování a vyvažování

1. **Unit testy jádra** (Vitest): každá pravidlová funkce na pevných deskách, včetně matice kombinací speciálů a každé překážky. Cíl pokrytí jádra je 90 % a víc.
2. **Snapshot testy kroků:** pro semínko a sekvenci tahů se porovná seznam `Step[]` s uloženým očekáváním.
3. **Simulační bot** (`tools/sim`): heuristika „vyber tah s nejvyšším očekávaným přínosem k cílům“ plus náhodný hráč. Na každou úroveň 2 000 her → `botWinRate`, rozdělení zbylých tahů, medián skóre → prahy hvězd a štítek obtížnosti. Spouští se v CI při každé změně úrovně a do PR píše tabulku.
4. **Vyvažování ekonomiky v Google Sheets:** tabulka simuluje 30 dní hráče (mince za den vs. ceny akvárií). Apps Script exportuje `economy.json` a verze jde do repozitáře přes PR.
5. **Testy na zařízeních:** 1 slabý a 1 střední Android, 1 iPhone, 1 tablet. Měří se fps, start a paměť.
6. **Kontrola vizuální regrese:** Playwright screenshoty klíčových obrazovek v 16:9, 20:9 a 4:3.

---

## 9. Plán vývoje

| Fáze | Obsah | Hotovo když |
|---|---|---|
| **0. Základ** (1–2 týdny) | repozitář, Vite + Phaser + TS, Capacitor na šířku, jádro desky s testy, RNG | deska 9×9 jde hrát v prohlížeči i na Androidu |
| **1. MVP** (4–6 týdnů) | speciály + kombinace, 4 překážky, 3 typy cílů, 60 úrovní, mapa, životy, mince, 1 akvárium (15 předmětů), 1 minihra, zvuk, ukládání | 10 testerů dohraje 30 úrovní bez pádu a vrací se |
| **2. Obsah** (6 týdnů) | editor úrovní, simulační bot v CI, 200 úrovní, 3 akvária, péče o ryby, boostery, perly | obtížnost úrovní odpovídá cílům z kap. 4.5 ± 15 % |
| **3. Online** (4 týdny) | Firebase: cloud save, Remote Config, analytika, ověřování nákupů, denní úkoly | postup se přenese mezi zařízeními |
| **4. Živý provoz** | sezóny, eventy, týmy a dárky životů, nové kapitoly každé 2 týdny | stabilní D1/D7 retence a obsahový plán na 3 měsíce |

---

## 10. Pokyny pro vývoj (pravidla architektury)

1. **Jádro je čisté.** `src/core` neimportuje Phaser, DOM, `Date.now()` ani `Math.random()`. Čas a RNG se předávají zvenku.
2. **Úroveň je data.** Nová mechanika = nová překážka nebo cíl implementující rozhraní + JSON. Žádné `if (levelId === 42)`.
3. **Prezentace jen přehrává kroky.** Animace nikdy nemění stav hry, jen zobrazují `Step[]`.
4. **Měny jen přes `Economy.apply()`** s deníkem transakcí. Žádné přímé `coins += x`.
5. **Konfigurace mimo kód.** Ceny, odměny, časy a obtížnost jsou v `config/*.json` a později v Remote Config.
6. **Každé uložení má verzi a migraci.** Uložení hráče se nesmí ztratit.
7. **Každá úroveň projde botem** před sloučením do hlavní větve.
8. **Na šířku bez výjimky:** layout se testuje v 16:9, 20:9 a 4:3 a bezpečné zóny jsou povinné.
9. **Přístupnost je součást hotové práce:** tvar + barva, méně pohybu, titulky efektů.
10. **Žádný obsah převzatý z jiných her:** názvy, grafika, zvuky i úrovně jsou vlastní.

**Doporučení pro subagenty v repozitáři hry** (místo současných `gas-*`, které jsou pro Apps Script):
`core-rules-reviewer` (jádro a determinismus), `level-balancer` (spouští bota, navrhuje tahy a prahy), `ui-landscape-reviewer` (layout 16:9/20:9/4:3, safe area, přístupnost), `economy-auditor` (zdroje a výdaje měn proti `economy.json`).

---

## Zdroje

- Playrix: [Coins and Diamonds — Fishdom Help Center](https://playrix.helpshift.com/hc/en/4-fishdom/faq/15954-coins-and-diamonds/)
- Playrix: [Interacting with fish and aquariums — Fishdom Help Center](https://playrix.helpshift.com/hc/en/4-fishdom/faq/16252-interacting-with-fish-and-aquariums/?l=en)
- Playrix: [Season Challenges — Fishdom Help Center](https://playrix.helpshift.com/hc/en/4-fishdom/faq/4134-season-challenges-1757580206/)
- Playrix: [How do I get more diamonds? — Fishdom Solitaire Help Center](https://playrix.helpshift.com/hc/en/26-fishdom-solitaire/faq/11220-how-do-i-get-more-diamonds/?s=lives)
- Playrix: [Gameplay Guide — Fishdom Help Center](https://playrix.helpshift.com/hc/en/4-fishdom/section/40-gameplay-guide/)
- [Fishdom Guide (2021 Update) — Level Winner](https://www.levelwinner.com/fishdom-guide-2021-update-tips-tricks-strategies/)
- [Fishdom Minigame solutions — Pocket Gamer](https://www.pocketgamer.com/fishdom/minigames-solutions/)
- [Fishdom Tips & Tricks Guide — Tipsandtricksfor.com](https://tipsandtricksfor.com/fishdom-tips-and-tricks-guide/)
- [Fishdom — Ultimate Game Guide — Talk Android](https://www.talkandroid.com/22012-fishdom-ultimate-game-guide-updated-for-2023/)
- [Mastering Fishdom — Tap Guides](https://tap-guides.com/2025/10/20/fishdom-tips-tricks-beat-levels/)
- [All the power-ups in Fishdom — Google Play](https://play.google.com/store/apps/editorial?id=mc_games_editorialevergreen_postinstall_fishdom_powerups_now_fcp)
- [Tips for decorating your aquarium in Fishdom — Google Play](https://play.google.com/store/apps/editorial?id=mc_games_editorial_evergreen_postinstall_decorating_your_aquarium_fishdom_now_fcp&hl=en_US)
- [Fishdom Reviews — Trustpilot](https://www.trustpilot.com/review/www.fishdom.com?page=3)
- [Playrix: Creating levels and elements for match-3 games — Game World Observer](https://gameworldobserver.com/2019/09/27/playrix-levels-elements-match-3)
- [Smart Casual: the state of tile puzzle games level design — Game Developer](https://gamedeveloper.com/design/smart-casual-the-state-of-tile-puzzle-games-level-design-part-1)
- [Difficulty curves — Abratabia](https://www.abratabia.com/game-design/difficulty-curves.php)
- [RoyalCrush (CoG 2024) — Uni Würzburg](https://downloads.hci.informatik.uni-wuerzburg.de/2024-CoG-RoyalCrush.pdf)
