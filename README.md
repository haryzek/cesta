# Moje cesta

Webová psychoterapeutická aplikace. Uživatel si vybere jádrový pocit a dostane sadu terapeuticky přesných textů (přerámování, otázky, úkoly), které si může uložit do oblíbených. Vedle toho aplikace nabízí mikročlánky, cvičení, inspirace, podnětné otázky, psychosomatickou encyklopedii tělesných příznaků a první pomoc v psychické krizi.

Autor obsahu: Robert Řeřicha, psychoterapeut (psychodynamika, IFS, KBT), Praha.

---

## Architektura

Frontend: HTML + CSS + JavaScript + JSON. Verze na GitHub Pages nemá žádný backend; ostrá appka `app.stestinaproti.cz` má navíc malý server (Cloudflare) pro přihlášení, přístupy a předplatné. Veškerý obsah leží v JSON souborech. Uživatelská data (oblíbené, přečtené, profil pro doporučování) se ukládají do `localStorage` prohlížeče.

### Integrace do Mioweb

*Původní způsob nasazení; při spuštění ostré appky se vložení do Miowebu ruší.*

Aplikace běží uvnitř členské sekce webu postaveného na Mioweb (WordPress). Na členskou stránku se vloží HTML element, do kterého přijde kód aplikace. JavaScript v HTML elementu funguje bez omezení, pokud nezasahuje do funkcí Miowebu. Ověřeno v praxi na testovací stránce (duben 2026): JS, interakce, dynamické vykreslování, načítání externích JS knihoven z CDN, `localStorage` i načítání JSON z GitHub Pages fungují. Upload `.js`/`.json` přímo do Médií Miowebu je blokovaný serverem — proto hosting na GitHub Pages.

### Hosting dat

JSON soubory jsou hostované na GitHub Pages ve složce `data/`. Repozitář slouží zároveň jako záloha a jako prostředí pro práci na dálku; není to veřejně sdílený projekt.

- Repozitář: `https://github.com/haryzek/cesta`
- GitHub Pages URL: `https://haryzek.github.io/cesta/`
- Data: `https://haryzek.github.io/cesta/data/*.json`

Repozitář je veřejný (vyžaduje to Pages) — u prototypových dat je to přijatelné. Až půjde o ostrou verzi, řeší se to jinak.

### Offline režim — `sw.js` (16. 9. 2026)

Appka přidaná na plochu jede i bez signálu (hotel, letadlo, metro). Stará se o to service worker `sw.js` v kořeni:

- **Precache při instalaci:** obal (`./`, `index.html`, `cesta.html`, `manifest.json`, ikony) + všech 24 JSONů z `data/` (16 obsahových + generovaný `tag_groups.json` + `contacts.json` + pro V1 `course.json`, `paths.json`, `decks.json`, `deck_cards.json`, `releases.json` a `personal.json`; `VERSION` mc-v9). První návštěva online stáhne ~1,3 MB gzip, pak je všechno v cache. Jeden 404 instalaci neshodí (soubory se přidávají po jednom).
- **HTML a JSON: network-first se 4s timeoutem** (`NET_TIMEOUT`), při výpadku nebo timeoutu sáhne do cache. Online se appka chová jako dřív — push je po zavření a otevření hned vidět. Navigace bez cache spadne aspoň na `cesta.html`.
- **Fonty (Google Fonts) a obrázky: cache-first**, na pozadí se obnoví.
- **Verze:** konstanta `VERSION` (teď `mc-v9`) je v názvu cache, při aktivaci se smažou všechny `mc-*` cache jiné verze. **Když měníš `sw.js` nebo seznam precache, bumpni `VERSION`.** Nový JSON v `data/` = přidat do `DATA_FILES`, jinak offline chybí.
- **Registrace:** `initSW()` na konci `cesta.html`, jen přes https nebo localhost, `updateViaCache:"none"`. Uvnitř Miowebu registrace tiše selže (jiný origin) a appka jede jako dosud.

### Free a Premium

Obě verze jsou technicky tatáž aplikace. Rozdíl existuje jen v ostré appce s přihlášením (`app.stestinaproti.cz`, `window.MC_LOGIN`); GitHub Pages ukazují všechno všem.

- **Free** — každý pocit, strach i bolístka jde otevřít, omezený je počet karet uvnitř (a část cvičení, otázek a inspirací). První pomoc, Tělo, Články a Kontakty jsou celé zdarma.
- **Premium** — kompletní a průběžně rozšiřovaný obsah, předplatné 99 Kč/měsíc. Placený kurz je na předplatném nezávislý.

Co je zdarma, určuje od 18. 12. 2026 soukromý `local/data_wip/tiers.json` při buildu ostré appky (pravidla `local/poznamky/premium/tiery_rozhodnuti.md`). Pole `tier` v `data/` je starší prototypové rozdělení, build ho přepisuje.

---

## Datový model

Obsah je rozdělený do šestnácti JSON souborů (11. 9. 2026 přibyly `fears`, `situations`, `pains` — brány sekce Přerámování). **Struktura všech souborů je finální a doladěná.** Obsah zatím finální není — plní se postupně (viz Stav níže).

Napříč všemi soubory platí:

- **ID** je permanentní totožnost položky. Formát `prefix_NNNN` se čtyřmístným zero-paddingem (např. `ref_0001`). ID se nikdy nemění a nenese žádnou informaci o pořadí. V ostré verzi ho přiděluje admin při vytvoření položky.
- **`sort_order`** určuje pořadí. U tripletu přerámování je lokální v rámci clusteru (restartuje na 1, hustě 1..N bez děr). U plochých typů obsahu je globální v rámci souboru.
- **`tier`** je vždy `free` nebo `premium`.
- **Tagy** jsou vždy lowercase a berou se **výhradně** z `local/data_wip/tagy.json` (soukromá složka, mimo veřejné repo) — viz Tagy níže.
- **Tagy jsou v datech seřazené podle priority** (první = téma položky, 2.–3. nesou váhu, zbytek tie-break) a **appka to čte**: filtr (12. 9. 2026) skóruje položky vahou podle pozice zaškrtnutého tagu — viz Filtrování níže.
- **`schemas`** nese kódy Youngových schémat (viz EMS model níže), **seřazené podle priority**. U clusterů je jich pět, u obsahu nula až tři — a není to nedůslednost, ale rozdíl rolí:
  - **Cluster je zdroj profilu.** Kliknutí na pocit nasype váhu do všech pěti schémat (5,4,3,2,1), takže se čte i pátá pozice. Pět je tam potřeba.
  - **Obsah je cíl, který se skóruje.** Doporučovadlo čte jen pozice 1–2, třetí je zdokumentovaná rezerva pro případné rozšíření na 1–3. Pozice 4–5 by nečetlo nic — ani dnes, ani po plánovaném rozšíření.

  Nenafukuj počet u obsahu. Měření nad reálnými daty (14. 8. 2026) ukázalo, že pozice 4–5 nenesou informaci, ale výplň: u cvičení seděl na páté pozici 18× USHYPER, u clusterů 23× DEFSH — generátor plnil prázdný slot generickým kódem. Nutit model k pěti tvrzením tam, kde jsou obhajitelná dvě, navíc ředí kvalitu prvních dvou pozic. Cvičení a články se proto 14. 8. 2026 ořezaly z 5 na 3; pozice 1–2 se nezměnily ani u jedné položky, takže výstup doporučovadla je identický. **Od 25. 12. 2026 je u obsahu 0–3** (přeznačkováno znovu podle `local/data_wip/schemata_wip/pravidla.md`): co se dá obhájit, to se napíše, a když o schématu nic říct nejde, pole zůstane prázdné.

### Tagy — `local/data_wip/tagy.json`

Kanonický slovník tagů leží v **`local/data_wip/tagy.json` a je jediný zdroj pravdy** (do 19. 11. 2026 ležel v kořeni repa). Není to obsahový soubor, appka ho nenačítá a na Pages nejde — slouží autorské práci, promptům a lintům. Obsahuje plochý seznam platných tagů, jejich rozdělení do skupin (jen pro orientaci a barvy ve filtru, **nejsou to kategorie v JSONu**) a mapu `slouceno` se zaniklými názvy a jejich náhradami.

**Slovník je společný pro celou appku** — články, cvičení, inspirace i podnětné otázky sdílejí jednu sadu. Tag je pro uživatele téma, ne vlastnost obsahového typu; oddělené slovníky per typ vedly k tomu, že stejná věc měla různá jména (`expozice` u cvičení vs. `expozice strachu` u článků) a uživatel ji přes sekce nenašel.

Prázdné volby to nedělá, protože **filtr nabízí jen tagy, které jsou v dané sekci reálně použité** — staví se z dat (`allTags(dataKey)`), ne ze slovníku. Proto může slovník nést i tagy bez obsahu (od 11. 9. 2026 např. `sebepoškozování`) — stojí nic. Kdyby se lišta filtru v některé sekci stala nepřehlednou, řešením je zobrazovací vrstva nad slovníkem (omezená sada tagů k zobrazení), ne prořezávání slovníku.

Pravidla:

- Vždy lowercase.
- **Terapeutický směr do tagů nepatří** (KBT, IFS, focusing, behaviorální experiment, somatic experiencing). Tagujeme, k čemu obsah je a co se při něm dělá, ne jakou školou je inspirovaný. Až bude potřeba filtrovat podle směru, dostane vlastní pole.
- **Nový tag se nezavádí při psaní obsahu** — nejdřív se přidá do `tagy.json`, teprve pak se smí použít.
- Tag s jediným výskytem v datech je podezřelý — buď se sloučí, nebo se doplní obsah.
- **Nikde nezakládej druhou kopii seznamu.** Slovník existoval ve třech kopiích (`local/_tags/*.txt`, SPEC §12, natvrdo v lintu), kopie se rozešly a slovník se kvůli tomu dvakrát rozjel — u cvičení a pak u článků. Konsolidace 14. 8. 2026 srazila 93 rozjetých tagů na 56 a všechny kopie zrušila.

Trvání a náročnost **nejsou tagy** — filtr si je odvozuje z polí `duration` a `difficulty`.

### 1. Klastry — `clusters.json`

Seskupení významově blízkých pocitů, pro která platí stejná přerámování. Klastr je základní jednotka, na kterou se váže triplet obsahu (přerámování / otázky / úkoly) a mapování na schémata.

Každý klastr je namapovaný na pět Youngových schémat podle priority. První pozice má v doporučovacím algoritmu váhu 5, poslední váhu 1.

```json
{
  "id": "cl_0001",
  "name": "neviditelný",
  "schemas": ["EMODEP", "ABINST", "DEFSH", "ISOLAL", "UNFAIR"],
  "sort_order": 1
}
```

Klastry nemají `tier` — o dostupnosti rozhoduje `tier` jednotlivých pocitů a obsahu.

### 2. Pocity — `feelings.json`

Volbou pocitu uživatel říká, co prožívá, když mu není dobře. Každý pocit patří do jednoho klastru.

- **`main`** — když je hodnota `"0"`, pocit není názvem klastru (jde o sekundární pocit). Když se hodnota shoduje s `cluster_id`, jde o hlavní pocit, který je zároveň názvem klastru. Ve výchozím zobrazení se ukazují hlavní pocity; tlačítko „Další" dozobrazí sekundární. Obě skupiny se řadí samostatně podle `sort_order`.
- Sekundární pocity mají v `data/` `"tier": "premium"` (prototypové rozdělení), ale **zamčené nejsou** — ostrá appka je má všechny zdarma.

```json
{
  "id": "feel_0053",
  "name": "neviditelný",
  "cluster_id": "cl_0001",
  "main": "cl_0001",
  "tier": "free",
  "sort_order": 1
}
```

### 3. První pomoc v krizi — `crisis.json`

Návody první pomoci v konkrétních situacích (První psychická pomoc, Panická ataka, Hyperventilace, Silná úzkost, Zahlcení myšlenkami, Neobvyklé tělesné příznaky, Depresivní propad, Přetížení a vyčerpání, Odpojení od reality, Silný stud a sebekritika, Sebevražedné myšlenky, Zmatek a chaos). Bez `schemas`, bez data přidání — jde o malou, stabilní sadu, která se nebude výrazně rozšiřovat.

```json
{
  "id": "crisis_0001",
  "name": "První psychická pomoc",
  "body": "## Markdown: popis stavu, kontrola bezpečí, postup",
  "tier": "free",
  "sort_order": 1
}
```

### 4. Tělesné příznaky — `body.json`

Psychosomatická encyklopedie. Uživatel klikne na příznak a dostane vysvětlení. Bez `schemas`, bez data přidání — také spíš stabilní sada.

Tělo markdownu má **pevný skelet 7 bloků** (`##`): Jak se projevuje / Psychické příčiny / Přirozené fyziologické příčiny / Kdy a při čem se zhoršuje / Co přináší úlevu / S čím se to často plete / Kdy konzultovat lékaře. Výkladové bloky jsou souvislý text, výčtové bloky mají úvodní větu s dvojtečkou + odrážky + `*kurzíva dovětek*`. Formátovací pravidla drží prompt `local/_prompty/telesne-priznaky.md`.

```json
{
  "id": "body_0001",
  "name": "Bolest hlavy",
  "body": "## Markdown: projevy, psychické příčiny, fyziologické příčiny, kdy k lékaři",
  "tier": "free",
  "sort_order": 1
}
```

### 5. Články — `articles.json`

Zkrácené verze blogových článků ze stestinaproti.cz, 1–5 minut čtení. Tělo v markdownu, souvislý text **bez `##` nadpisů** — čte se jako jedna plynulá úvaha, ne jako segmentovaný dokument.

Krácení řídí prompt `local/_prompty/clanky_kraceni_prompt.md`: originál do 600 slov se nekrátí vůbec, delší se krátí na 600 slov (u výčtových článků nad 1800 slov na 750). Dřívější označení „mikročlánky" už neodpovídá — reálná sada má 112 článků o průměrné délce ~3 400 znaků.

- **`schemas`** — nula až tři schémata podle priority, slouží doporučování.
- **`reading_time`** — v ostré verzi ho počítá admin z délky textu.
- **`quality`** — kvalita/užitečnost na škále 1–5 (pětky se u Článků zobrazují v pilulce „Výběr redakce“; u Cvičení mají pětku všechna).
- **`slug`** — v ostré verzi ho admin generuje z titulku.

**Tagování (přetagováno 11. 9. 2026):** logika se oproti otázkám a inspiracím **otáčí** — uživatel v Článcích hledá stav jménem („mám úzkost / paniku / OCD, co si o tom přečíst"), takže **„Stavy a potíže" jsou primární**. Pořadí podle priority: 1. stav/potíž (nebo emoce, když je článek o ní), 2.–3. co článek učí (`přerámování myšlenek`, `expozice`, `tělo`…) nebo cíl z „Chci pracovat na", zbytek tie-break. 3–6 tagů, průměr 4,75. Tag jen když je článek **o tom**, ne když se toho dotýká; tagováno z těla, ne z titulku. Přidané tagy: `psychoterapie` a `léky` (klastr „jít si pro pomoc" — 10 resp. 5 článků, dřív bez klikacího cíle), `perfekcionismus` (8), `psychické obrany` (pětidílný seriál), `tlak na výkon`, `prokrastinace`, `kontrola`, `sebelítost` (rezervy pro budoucí obsah, dnes 1–4 výskyty), `sebepoškozování` (zatím bez obsahu, vědomě).
- **`published_at`** vs **`added_at`** — datum původního vydání článku vs. datum přidání do aplikace (dvě různá data).
- **`source_url`** — adresa původního článku na blogu. Vyplňuje se **vždy**, nezávisle na `show_link`.
- **`show_link`** — jestli se pod článkem nabídne odkaz na plné znění. **Neznamená „máme URL"** (tu má každý článek), ale **„tenhle text je podstatně osekaný"**. Pravidlo pochází z krátícího promptu (`local/_prompty/clanky_kraceni_prompt.md`): originál do 600 slov se nekrátí vůbec → `false`; delší se krátí na 600 slov (u výčtových článků nad 1800 slov na 750) a pokud se odřízlo víc než 20 % původního textu → `true`. Aktuálně 71 článků ze 112 má `true`.

  Renderer vykreslí pod tělem tichý řádek **„Celý článek na blogu"** s odkazem, otevře se v novém panelu. Odkaz staví renderer jako UI prvek, **ne markdown** — parser odkazy neumí a do těl se zásadně nepíšou. Podmínka na `https://` v `source_url` je pojistka proti čemukoli, co není webová adresa. Platí i v Oblíbených, protože detail sází stejná funkce.

```json
{
  "id": "art_0001",
  "title": "Proč se bojíme blízkosti",
  "slug": "proc-se-bojime-blizkosti",
  "perex": "Krátký úvodní text pro seznam...",
  "body": "Markdown tělo článku...",
  "source_url": "https://stestinaproti.cz/proc-se-bojime-blizkosti/",
  "show_link": true,
  "tags": ["úzkost", "vztahy"],
  "schemas": ["EMODEP", "ABINST", "DEFSH"],
  "tier": "free",
  "quality": 5,
  "reading_time": 3,
  "sort_order": 1,
  "published_at": "2026-04-02",
  "added_at": "2026-04-02"
}
```

### 6. Cvičení — `exercises.json`

Hyperstručná cvičení napříč terapeutickými směry. Ve výchozím zobrazení je vidět postup (`body`); po klepnutí na info ikonu se rozbalí rozšířený kontext (`info` — k čemu to je, mindset, na co si dát pozor). Oba jsou markdown.

- **`duration`** — délka v minutách.
- **`schemas`** — nula až tři schémata podle priority.
- **`quality`** — 1–5.
- Tagy se berou z `tagy.json` (viz Tagy níže), skupiny pro barevné odlišení ve filtru jsou tam taky.

```json
{
  "id": "ex_0001",
  "section_id": "sec_0004",
  "chain_id": null,
  "chain_order": null,
  "name": "Jednoduché řízené dýchání",
  "perex": "Krátký popis cvičení.",
  "body": "## Markdown: Než začneme, Postup, Co mít na paměti",
  "info": "## Markdown: k čemu, mindset, bariéry",
  "info_extra": null,
  "theory": null,
  "theory_extra": null,
  "practice": null,
  "diary_exercise": "* Otázky do deníku…",
  "attachments": [],
  "duration": 5,
  "frequency": "podle potřeby",
  "training_period": null,
  "difficulty": "nízká",
  "warning": null,
  "tags": ["dýchání", "zklidnění"],
  "schemas": ["VULILL", "NEGPES", "EMOINH"],
  "tier": "free",
  "quality": 3,
  "sort_order": 1,
  "added_at": "2026-08-13"
}
```

#### Řazení cvičení

`sort_order` udává pořadí cvičení **v rámci jeho oddílu**, počítáno od 1. Není unikátní napříč souborem — v každém oddílu začíná znovu jedničkou.

Seznam cvičení uvnitř jednoho oddílu se proto řadí podle `sort_order`. Seznamy, které míchají cvičení z různých oddílů (filtr podle tagů, výsledky hledání, oblíbené), se podle `sort_order` řadit nedají — dostaly by se vedle sebe samé jedničky. Tam se řadí podle `id`, které odpovídá pořadí cvičení v cvičebnici a je unikátní.

Z toho plyne pravidlo pro nový obsah: **`id` nese globální pořadí, `sort_order` pořadí v oddílu.** Cvičení přidané mimo cvičebnici dostane nejbližší volné `id` (`ex_0072` a dál) a `sort_order` podle toho, kam v oddílu patří — ostatní cvičení v tom oddílu se přečíslují, cvičení v ostatních oddílech se nedotknou.

Globální `sort_order` byl zvážen a **zamítnut**: byl by duplicitou k `id` a rozbil by se na prvním novém cvičení vloženém doprostřed oddílu.

### 7. Oddíly — `sections.json`

Jedenáct oddílů, do kterých jsou cvičení rozdělená. Nesou sekci **„Moje cesta"** (nasazena 12. 9. 2026): uživatel vidí seznam oddílů a po rozkliknutí stránku se submenu **Cvičení / Info / Teorie / Praxe** (výchozí **Cvičení** — kdo otevře oddíl, chce cvičit, teorii si klikne; SPEC měl Teorii, změněno 12. 9. 2026). Tab se kreslí jen tehdy, když má obsah; když zbyde jediný, nekreslí se vůbec. Detail cvičení dědí `info`/`theory`/`practice` z oddílu — viz Cvičení níže.

- **`perex`** — jedna věta, co oddíl nabízí. Zobrazí se v seznamu oddílů.
- **`info`**, **`theory`**, **`practice`** — markdown pro jednotlivé taby submenu.
- **`diary_exercise`** — otázky do deníku společné **všem cvičením oddílu**. V rendereru se slepí s `exercise.diary_exercise` do jednoho bloku na konci cvičení, nejdřív oddílové, pak cvičební. Proto se do jednotlivých cvičení **nekopírují** — cvičení má `null`, když mu stačí oddílové.
- **`diary_practice`** — otázky do deníku pro tab Praxe. S ničím se neslepuje.

**Oddíly `sec_0001`–`sec_0003`** (Před cestou, Odborná pomoc, Životní styl) nemají žádná cvičení — jen souvislý text v `theory`, ostatní pole `null`. Zobrazují se jako samostatná textová stránka.

```json
{
  "id": "sec_0004",
  "title": "Relaxace a pocit bezpečí",
  "perex": "Jedna věta, co oddíl nabízí.",
  "info": "## Markdown pro tab Info",
  "theory": "## Markdown pro tab Teorie",
  "practice": "## Markdown pro tab Praxe",
  "diary_exercise": "* Otázky společné všem cvičením oddílu",
  "diary_practice": "* Otázky do deníku v tabu Praxe",
  "sort_order": 4
}
```

### 8. Řetězy — `chains.json`

Řetěz je sada cvičení s logickou návazností, kterou je doporučeno absolvovat popořadě. **V budoucnu z řetězů budou cesty ke zvládnutí.** Do řetězu patří jen část cvičení oddílu; každé má pevné místo dané polem `chain_order` na cvičení.

V appce nese řetěz jen box na stránce cvičení (nasazen 12. 9. 2026): pořadí („2/6 · Cvičení je součástí řetězu") s chevronem; po rozkliknutí název řetězu, doporučení začít od prvního a seznam všech jeho cvičení s proklikem, aktuální zvýrazněné. Box je **jediný nosič návaznosti** — žádné odkazy na první článek řetězu v textu, žádné pole `basics_ref` (zvažováno a zamítnuto). Řetězové cvičení smí v „Než začneme" jednou větou říct, na čem staví, ale bez prokliku.

| ID | title | section_id | cvičení |
|---|---|---|---|
| chain_0001 | Nácvik aplikované relaxace | sec_0004 | ex_0013–ex_0018 |
| chain_0002 | Přerámování myšlenek | sec_0006 | ex_0030–ex_0033 |
| chain_0003 | Expoziční terapie | sec_0008 | ex_0051–ex_0056 |
| chain_0004 | Spojení s tělem a vnitřními částmi | sec_0009 | ex_0059–ex_0063 |

`chain_0004` pokrývá celý oddíl 09 a jmenuje se stejně jako on. Je to v pořádku, jen se nesmí zaměnit oddíl a řetěz.

```json
{
  "id": "chain_0001",
  "section_id": "sec_0004",
  "title": "Nácvik aplikované relaxace",
  "sort_order": 1
}
```

### 9. Triplet přerámování — `reframings.json`, `reframing_questions.json`, `reframing_actions.json`

Tři seznamy navázané vždy na jeden konkrétní klastr (ne na jednotlivý pocit). Nejsou sdílené napříč klastry — každý klastr má svůj vlastní triplet. V aplikaci mezi nimi uživatel přepíná horizontálním submenu.

`sort_order` je lokální v rámci clusteru (restart na 1, hustě 1..N). ID je globálně unikátní per typ a pořadí nenese.

**7a. Přerámování** (`reframings.json`) — terapeuticky přesné texty nabízející jiný pohled na jádrový pocit.

```json
{
  "id": "ref_0001",
  "cluster_id": "cl_0001",
  "text": "To, že se cítíš zbytečný, neznamená, že jsi zbytečný...",
  "tier": "free",
  "sort_order": 1,
  "added_at": "2026-04-02"
}
```

**7b. Otázky** (`reframing_questions.json`) — podnětné otázky k danému jádrovému pocitu. Prefix ID `refq_`.

**7c. Úkoly** (`reframing_actions.json`) — doporučené akce, výzvy a behaviorální experimenty. Prefix ID `refa_`.

7b i 7c mají stejnou strukturu jako 7a (`id`, `cluster_id`, `text`, `tier`, `sort_order`, `added_at`).

**Stav 22. 10. 2026 — kompletní pro všech 116 klastrů:** 5399 přerámování, 3914 otázek, 3747 úkolů. **Zdroj pravdy je `local/data_wip/reframings_triplet_wip/klastry/cl_NNNN.json`** (jeden soubor na klastr, pole `R`/`Q`/`A`, položka `id`, `text`, `added_at`, volitelně `status`), `data/` je výsledek `build_triplet.py`. Pořadí ve zdroji = pořadí v appce (`sort_order` dopočítá build). **Od 26. 12. 2026 má každá karta tripletu, hláška a věta pod strachem ve zdroji `status`** (`sklad` / `zasoba` / `app` / `rejected`) a volitelně `free: true`; do `data/` jde jen `app` (s polem `state:"app"`), takže `data/` obsahuje jen to, co appka ukazuje. ID jsou permanentní a build je už nepočítá z pořadí; nová položka bez `id` dostane max+1. `status: "rejected"` = smazané, zůstávají na konci klastru, do `data/` nejdou. Zdroj vznikl 22. 10. 2026 převodem z Bobova Excelu (`reframings.xlsx`, sloupce C/D — od té doby jen orientace, build ho nečte) a admin exportu: editace propsané, smazané → `rejected`, hvězdičky zpod řezu přeřazené hned za top 15 R / 8 Q / 7 A. Týž den byl top 15/8/7 ve všech klastrech pročištěný od významových duplikátů (horší věta z dvojice o 20 pozic níž, na konec topu náhrada zpod řezu). **Behaviorální experimenty (začínají „Experiment …“) jdou do úkolů** — rozhodnuto 11. 9. 2026, žádný čtvrtý soubor. Škrtání obsahu proběhne přímo v appce v režimu provizorního adminu.

### 10. Citáty (do 21. 12. 2026 „Inspirace“, soubor a klíče zůstaly) — `inspirations.json`

Citáty, rady, moudra. `author` smí být `null` (lidová moudra, přísloví, vlastní výroky bez atribuce), `year` smí být `null`. **`schemas`** 0–3 podle priority u všech od 25. 12. 2026 (36 prázdných = univerzálky); předtím od 11. 9. pole nemělo nic.

Nasazeno 11. 9. 2026: **202 citátů** = 21 původních (přetagovaných) + 181 ze sklizně (`local/data_wip/inspirations_wip/old/sklizen.json`, prompt `local/_prompty/citaty.md`; pole `pole`/`zdroj`/`poznamka` ze sklizně se do dat nepřenáší). ID `inspir_0022`… navazují na původní.

**Tagování:** stejná pravidla jako u otázek — seřazeno podle priority, první tag = téma citátu. Citáty jsou krátké, typicky **2–3 tagy** (průměr 2,8), strop 6. Pouštějí se „Chci pracovat na" + „Vztahy", z „Emoce" jen když je emoce jádrem (strach, smutek, stud…), z „Co se při tom dělá" jen `přítomnost` / `mindfulness` / `tělo`. „Stavy a potíže" nikdy. Kvůli ~12 citátům čistě o kamarádech byl 11. 9. 2026 rozsloučen tag `přátelství` (dřív mapovaný na `vztahy`).

```json
{
  "id": "inspir_0001",
  "text": "Kdo má proč žít, snese téměř jakékoli jak.",
  "author": "Friedrich Nietzsche",
  "year": "1889",
  "tags": ["smysl života", "utrpení", "odolnost"],
  "tier": "free",
  "sort_order": 1,
  "added_at": "2026-04-02"
}
```

### 11. Podnětné otázky — `questions.json`

Univerzální seberozvojové otázky v samomluvě / ich-formě („Kdy se cítím nejvíc sám / sama sebou?"). **`schemas`** 0–3 podle priority od 25. 12. 2026 (31 prázdných = univerzálky; od 11. 9. do té doby otázky pole neměly). Nasazeno 11. 9. 2026: **251 otázek** = 193 ze sklizně (`local/data_wip/questions_wip/old/sklizen.json`, prompt `local/_prompty/otazky.md`) + 58 přepsaných z původní schema-sady (zkráceno, ich-forma, 5 dubletů sklizně vyhozeno). ID přečíslována od `quest_0001`.

**Tagování (rozhodnuto 11. 9. 2026):** 3–6 tagů, typicky 4, **seřazených podle priority** — první tag je téma, ve kterém otázka leží, další dva nesou váhu, zbytek je tie-break. Pouštějí se skupiny „Chci pracovat na" a „Vztahy", z „Emoce" jen když je emoce jádrem otázky (strach, vina, stud…), z „Co se při tom dělá" jen `tělo` / `přítomnost` / `mindfulness` / `dýchání`. „Stavy a potíže" se u otázek nepoužívají vůbec — člověk, který klikne „panická ataka", je v akutním módu a seberozvojovka mu nepomůže. Důvod stropu: u OR filtru dělá přesnost málo tagů na položce, ne hodně; a tag na pozici 7+ nemá v žádném skórování váhu, která by ho odlišila od nuly (stejná logika jako `VAHY_POZIC` u doporučování). Appka zatím pořadí nečte (filtr je čistě OR), řazení výsledků podle váhy shodných tagů je budoucí krok.

```json
{
  "id": "quest_0001",
  "text": "Kdy se cítím nejvíc sám / sama sebou?",
  "tags": ["identita", "autenticita", "sebepoznání"],
  "need": "identita",
  "tier": "free",
  "sort_order": 1,
  "added_at": "2026-09-11"
}
```

**`need`** (od 24. 12. 2026) = kód jedné ze 17 lidských potřeb (`local/data_wip/potreby.json`, 5 skupin). Skládá balíčky otázek v Balíčkách karet; štítky jsou na něm nezávislé. Nová otázka = doplnit `need` a pustit `build_decks.py`.

### 12. Strachy — `fears.json` + `situations.json`

Druhá brána sekce Přerámování (viz „Sekce aplikace“). Dvě vrstvy: uživatel vidí jen situace (konkrétní strachy), kanon je pod nimi skrytá mapa na jádrové pocity.

**12a. Kanonové strachy** (`fears.json`, 235, prefix `fear_`) — schematické strachy („Zrada“, „Samota“, „Chyby“, „Být za sobce“) ve **35 skupinách**. Každý strach má **5 jádrových pocitů** (`cluster_ids`, seřazené od nejtypičtějšího). **Od 21. 10. 2026 se v appce nezobrazují** — byla to druhá záložka „Jádrové strachy“ a vedla rovnou do mixu tří pocitů, který u hrozeb nesedl (Fyzické napadení → *bezmocný* s texty o zoufalství; Znásilnění → traumatický klastr *znásilněný*, texty pro oběť). Zhruba polovina kanonu je navíc jen přejmenovaný pocit (Kritika → kritizovaný) = duplicita brány Jádrové pocity. Kanon teď slouží jen jako mapa situace → pocity; 27 strachů, které jsou konkrétní událostí, se přesunulo mezi situace (12b). **Klastr *znásilněný* v kanonu není** — traumatický klastr patří jen do brány Jádrové pocity, kde si ho člověk vybere vědomě. Bez aliasů.

```json
{
  "id": "fear_0001",
  "name": "Zneužití",
  "group": "Zneužije mě, využije mě, podvede mě",
  "cluster_ids": ["cl_0017", "cl_0013", "cl_0015", "cl_0012", "cl_0042"],
  "tier": "free",
  "sort_order": 1,
  "added_at": "2026-09-11"
}
```

**12b. Situace** (`situations.json`, 164, prefix `sit_`) — konkrétní strachy: běžné situace, fobie, místa (zkouška, pohovor, žraloci, pohřeb) a od 21. 10. 2026 i **27 strachů z kanonu, které jsou konkrétní událostí** (kritika, odmítnutí, ztrapnit se, zrada, manipulace, být na obtíž, že někomu ublížím, budoucnost… — `sit_0138`–`sit_0164`, na konci zdroje, ať se stávající ID nehnou). V **10 skupinách** (Výkon a hodnocení, Sociální situace, Fobie, Zdraví a psychika…). `aliases` jsou pro vyhledávání (zkouška → test, státnice, maturita), nezobrazují se. `mark` řídí, co se ukáže před otázkou „Co je pod tím?“:

- **`P`** (148) — `reframings` 3–5 vět: fakta, logika, selský rozum, praktický postup. Bez bagatelizace.
- **`E`** (14) — `reframings` 1–2 věty empatické normalizace, žádná fakta (pohřeb, šikana, obtěžování). Strach je oprávněný.
- **`K`** (2) — `reframings` prázdné, appka vede na Krizovku (poruchy příjmu potravy, sebedestruktivní myšlenky).

`fear_ids` = 3–6 kanonových strachů, od nejtypičtějšího. Pocity se u situací nikdy nepřiřazují ručně — odvozují se přes kanon (součet vah, viz „Brána Strachy“). Build drží `added_at` z nasazených dat podle jména; dnešek dostanou jen nové položky.

```json
{
  "id": "sit_0001",
  "name": "zkouška",
  "group": "Výkon a hodnocení",
  "aliases": ["test", "zkouškové", "státnice", "maturita"],
  "mark": "P",
  "reframings": [{ "id": "sitr_0001", "text": "Zkouška měří, co umíš v jednu konkrétní hodinu jednoho dne — …" }, { "id": "sitr_0002", "text": "…" }],
  "fear_ids": ["fear_0060", "fear_0033", "fear_0049", "fear_0063", "fear_0100", "fear_0038"],
  "tier": "free",
  "sort_order": 1,
  "added_at": "2026-09-11"
}
```

Zdroje: `local/data_wip/strachy_wip/kanon_strachu_pocity.json` (kanon, zdroj pravdy pro skupiny) + `brany_reframings.md` (situace, JSON objekty; zadání v `zadani_brany.md`), build `build_fears.py`. Věty označené `[ověřit]` jsou vyčištěné na nulu (revize 12. 11. 2026).

### 13. Bolístky — `pains.json`

Třetí brána sekce Přerámování. **Věta, kterou si člověk říká** („Nestíhám, nemám na nic čas!“, „Manžel(ka) mě štve čím dál víc.“, „Dnešní mládež za nic nestojí.“) → **hlášky** — krátká přerámování ušitá na tu jednu větu. **Bez napojení na triplet** (vědomě, MVP). Prefix `pain_`.

**175 bolístek, 4199 hlášek** (11. 9. 2026). `smer` = na sebe (103) / na blízké (43) / na svět (29) — **appka ho nezobrazuje** (rozhodnuto 12. 9. 2026: je to autorská kategorie z výroby, ne otázka, kterou si člověk klade; seznam vět je jedno zrcadlo se searchem). `oblast` je stopa z tvorby (89 hodnot, mix úrovní, 23 bolístek ji nemá) — v datech zůstává, appka ji nezobrazuje; sjednocení až po škrtání. Hlášky nemají vlastní ID — v oblíbených a paměti viděného se adresují klíčem `pain_id:index` (např. `pain_0001:3`), který appka staví při načtení. `src_id` = původní WIP ID (p_/h_/k_ = přestřelka / harvest / klastry) pro dohledání.

Hlášky mají `source`: **`k`** = Karolínka (3480, 20 na bolístku, základ — čeština čistší, tón konzistentní, laskavě ironický „z knihovny do normálu“) a **`n`** = náš pool (719, typicky 4 na bolístku, vybrané z 2625 jako doplněk portfolia — krátká rána, humor, provokace, tělo, obrat perspektivy; rodiny opakovaček max jedna na bolístku, kovboj nikdy). `k_222` („Celý můj kalendář jsou povinnosti pro ostatní“) je navíc proti schválenému seznamu, má jen 15 našich. **Cíl je top 15 na bolístku** — škrtá Bob v appce (režim provizorního adminu), `source` je tam proto, aby bylo vidět, který hlas přežil.

```json
{
  "id": "pain_0001",
  "src_id": "p_001",
  "text": "Nestíhám, nemám na nic čas!",
  "smer": "na sebe",
  "oblast": "mít čas",
  "tier": "free",
  "sort_order": 1,
  "added_at": "2026-09-11",
  "hlasky": [
    { "id": "hl_0001", "text": "Možná opravdu nestíháš. Ale než z toho uděláš rozsudek …", "source": "k" },
    { "id": "hl_0024", "text": "Nestíhat všechno není selhání, to je fyzika: …", "source": "n" }
  ]
}
```

Zdroj pravdy od 6. 11. 2026: `local/data_wip/bolistky_wip/pains_src.json`, build `build_pains.py`. Každá hláška má trvalé ID `hl_NNNN`, věta pod konkrétním strachem `sitr_NNNN`; ID nenesou pořadí a build je nečísluje. Dřívější skládání z `brana4_bolistky.json`, `hlasky_karolinka.md`, `hlasky_davka01–18*.json` a `vyber_nase.json` je historie (dnes vše v `bolistky_wip/old/`, `old/build_pains_do_2026-11-06.py`). **Řez hlášek:** výběr 6. 11. 2026 (Claude, `bolistky_wip/old/vyber5/vyber.txt` + `aplikuj_vyber.py`): pod každou bolístkou je **pořadí = top 5, pak 5 náhradníků, pak zbytek**. Appka ukazuje jen prvních 5 živých (`PAIN_CUT` v `cesta.html`, stejný přepínač v adminu jako řez tripletu), smazaná věta se doplní zespodu. Bob ještě čte a čistí. Staré adresy `pain_id:index` a `sit_id:index` převádí `local/data_wip/legacy_keys.json`, appka je ve své paměti a při importu starého exportu přepíše sama.

### Shrnutí polí

| Soubor | `schemas` | datum | vazba na cluster |
|--------|-----------|-------|------------------|
| clusters | 5 | — | — |
| feelings | — | — | `cluster_id` |
| crisis | — | — | — |
| body | — | — | — |
| articles | 0–3 | `published_at` + `added_at` | — |
| exercises | 0–3 | `added_at` | — |
| reframings / _questions / _actions | — | `added_at` | `cluster_id` |
| fears | — | `added_at` | `cluster_ids` (5) |
| situations | — | `added_at` | přes `fear_ids` |
| pains | — | `added_at` | `cluster_ids` 1–2, volitelně (od 18. 11. 2026, jen jasné vazby) |
| inspirations | 0–3 | `added_at` | — |
| questions | 0–3 | `added_at` | — |

---

## EMS model (Youngova schémata)

Rozšířený model: 18 standardních Youngových schémat + 3 vlastní. Kódy nesené v poli `schemas` slouží k doporučování obsahu (viz níže) a k budoucímu propojování sekcí.

České názvy schémat a jejich potřeby a strachy drží mapa `local/data_wip/schemata_wip/mapa.json` (čtivě `mapa.md`).

Tři vlastní schémata (české názvy v mapě: Křivda a nespravedlnost, Svět bez smyslu, Rozpadlé, nesouvislé já):

- **UNFAIR** — Unfairness / Křivda: pocit nespravedlnosti a křivdy.
- **LACKMEAN** — Lack of Meaningful World: pocit, že svět postrádá smysl.
- **LACKCOH** — Lack of Self-Coherence: pocit vnitřní nesouvislosti, rozpadání identity.

Reálně používané kódy v datech (21): `ABINST`, `APPREC`, `DEFSH`, `DEPINC`, `EMODEP`, `EMOINH`, `ENMUND`, `ENTGRAND`, `FAIL`, `INDISC`, `ISOLAL`, `LACKCOH`, `LACKMEAN`, `MISAB`, `NEGPES`, `PUNIT`, `SELFSAC`, `SUBJUG`, `UNFAIR`, `USHYPER`, `VULILL`.

---

## Design a chování UI

Vizuální hodnoty (barvy, fonty) žijí v `<style>` bloku `cesta.html`; tady je struktura, chování a design systém.

### Design systém

Nasazený 17. 7. 2026. **Zdroj pravdy je `<style>` blok v `cesta.html`** — nic jiného. Původní handoff a mockup jsou překonané: handoff leží jako historie v `local/archiv/design/old/`, screeny a mockup už neexistují a nejsou potřeba. **Není finální** — barvy čeká „overhaul do veselejší atmosféry", karty Přerámování doladění.

**Dvě témata (light + dark).** Přepínač dole v hamburger menu, volba v `localStorage` (`mc_theme`); dokud si uživatel nevybere, jede se podle systému (`prefers-color-scheme`). `data-theme` se píše na `#mc-root`, ne na `<html>` — uvnitř Miowebu nad ním nemáme kontrolu.

**Tón sekce (přerozděleno 12. 9. 2026).** Běžné používání — Moje cesta, Cvičení, Přerámování, Otázky k zamyšlení, Citáty, Články, Tělesné příznaky (od 21. 12. 2026), O appce — jede **teal** (Bob mu říká „modrá"); **červená (accent)** zůstala jen pro zásah, když je zle: První pomoc a Důležité kontakty. Telefonní čísla v textu jsou červená všude. Registr sekcí má pole `tone`, render píše `data-tone` na `#mc-root`. Řídí barvu nadpisů (včetně nadpisů uvnitř markdownu), odrážek, ikonek dlaždic a výběru — tón platí pro celou sekci včetně vnitřku, ne jen pro dlaždici.

**Typografie.** Fraunces (nadpisy, titulky karet, citáty) + Public Sans (UI a běžný text) + mono (metadata, čísla). Fraunces je variabilní font s osou `opsz` — nastavuje se explicitně podle velikosti (72 pro H1, 36 pro H2, 24 pro titulky), bez toho vypadá placatě. Váha nadpisů 600.

**Osa `--gutter: 20px`** — veškeré boční odsazení jede přes ni, aby vše sedělo na jednu linku.

**Barvy** (z handoffu; ověřené kontrasty: text 13,6:1+, tag pilulky 4,45:1, text na accentu 4,69:1):

| | light | dark |
|---|---|---|
| pozadí / karta | `#F6F1E7` / `#FFFFFF` | `#1C1914` / `#262119` |
| text / tlumený | `#2B241C` / `#6B6053` | `#F2EBDC` / `#B5AA96` |
| accent (červená) | `#B8562E` | `#E08252` |
| teal (zelená) | `#3E7266` | `#6FBBA6` |

Vlastní proměnné nad rámec handoffu: `--tone`/`--tone-soft` (barva sekce), `--on-accent` (text na accent ploše — v light světlý, v dark tmavý), `--heart` (srdíčko, v light světlejší než accent), `--muted`. `--empty`/`--done`/`--missed` jsou zbytky bez použití.

### Obal aplikace

- **Hlavička** je vždy nahoře: vlevo hamburger (otevře menu se seznamem sekcí), uprostřed název „Moje cesta", vpravo srdíčko (vstup do Oblíbených) — **obrysové, plné jen když jsem v Oblíbených** (dřív se plnilo, když bylo cokoli uloženo; ten signál nikomu nic neříkal). U hamburgeru se při novém obsahu zobrazí badge s počtem novinek; v menu je počet novinek i na řádku dotčené sekce. Klik na název i na název v menu vede na úvod.
- **Úvodní stránka** — štítek „Dnešní citát" + náhodný citát s autorem. Na ostré `app.` od 21. 12. 2026 (`HOME_TILES`, `homeTiles()`): přes celou šířku Balíčky karet (hlavní tahák, první), Nové a doporučené (od 25. 12. 2026), Kurz, Program; pod nimi 8 dlaždic Moje cesta / Moje oblíbené, Cvičení / Přerámování myšlenek, Články / Tělesné příznaky, První pomoc / Důležité kontakty. Otázky k zamyšlení a Citáty jsou uvnitř balíčků a v menu. Bez přihlášení (GitHub Pages) **8 dlaždic** po párech v pořadí registru: Moje cesta / Cvičení, Přerámování / Otázky k zamyšlení, Citáty / Články, Tělesné příznaky / První pomoc. **První pomoc je dole u palce** (pořadí 12. 9. 2026 — lidé appku nepoužívají primárně pro krizi, ale když ji potřebují, má být na dosah). **O appce dlaždici nemá** (`tile:false`), jen řádek v menu — devátá dlaždice by trčela sama. Dlaždice vyplní zbytek výšky okna; pod 700px se samy zúží, aby se vešly bez scrollování.
- **Menu** (z hamburgeru) — sekce v pořadí registru s oddělovacími linkami (`sep` na položce): Moje cesta, Cvičení | Přerámování, Otázky, Citáty, Články | Tělesné příznaky, První pomoc, Důležité kontakty | Moje oblíbené (s počtem), Tmavý/Světlý režim, O appce.

### Dnešní citát

Na úvodce je jeden náhodný citát ze sekce Citáty, **jeden na den** — opakované otevření appky ho nemění. Pod textem autor · rok stejným stylem jako na kartě Citátů (`.mc-card-author`; bez autora řádek chybí) — od 12. 11. 2026, dřív záměrně jen text. „Dnešní citát" je malý štítek (`.mc-eyebrow` v tónu), ne H1, aby nevypadal jako název appky. Blok je odsazený zleva i zprava na linku textů v dlaždicích: `calc(var(--gutter) + 1px + var(--tile-pad))`, `--tile-pad` = vnitřní padding dlaždice (15px, pod 700px výšky 13px).

Losuje se z těch, které uživatel ještě neviděl; po vyčerpání všech se kolo restartuje. Stav drží `USER.daily = { date, id, seen[] }` v `localStorage`. Datum je lokální, ne UTC — jinak by se citát měnil ve dvě ráno. Když položka zmizí z dat, přelosuje se.

### Vzory obrazovek

Napříč sekcemi se opakují tři tvary:

1. **Seznam** — nadpis sekce + položky pod sebou (buttony nebo boxy). Do oblíbených se jde jen srdíčkem v hlavičce (pilulka „♡ N“ u H1 zrušená 24. 11. 2026).
2. **Detail** — nadpis a na stejném řádku vpravo u okraje ikony: šipka „Zpět" a (kde dává smysl) srdíčko. Pod tím obsah (markdown nebo boxy). Srdíčko má dva stavy (uloženo / neuloženo).
3. **Filtrovaný seznam** (obsahové sekce s tagy) — viz níže.
4. **Proud karet** (věty: triplet, hlášky, Citáty, Otázky) — swipe místo seznamu, viz „Proud karet a paměť viděného".

### Filtrování obsahových sekcí (Cvičení, Otázky, Citáty, Články)

- **Obsah první, filtr druhý.** Po vstupu je rovnou vidět seznam; u Cvičení je výchozí „Oddíly“ (pořadí cvičebnice), u Článků od 9. 12. 2026 „Nejnovější“ (všechny), u vět „Nejnovější“. Žádná tagová brána, žádné tlačítko „Zobrazit".
- **Submenu:** (Oddíly — jen Cvičení, první a výchozí) / Nejnovější / (Výběr redakce — jen Články, za Nejnovějšími; přejmenováno z „Redakce“ 9. 12. 2026, Bob: slovo pro uživatele nesrozumitelné) / Pro vás (jen když existuje profil) / tlačítko Filtr hned vedle; **u vět (Citáty, Otázky) vpravo u okraje přepínač karty / seznam** — viz „Proud karet".
- **Filtr** je jedno tlačítko → rozbalí panel: nahoře keyword pole, pod ním pilulky — nejdřív `duration` (jen Cvičení), pak tagy. Bez nadpisů „Štítky"/„Délka", délku odliší accentový tón a mono písmo. **Od 24. 11. 2026 na dva kroky:** panel přes celou obrazovku (`viewFilterPanel`, `.mc-fsheet`: nahoře Filtr a křížek, rolovací tělo, dole přilepená lišta **Zrušit filtry** + **Zobrazit (N)** s živým počtem výsledků, při nule „Nic neodpovídá“ a vypnuté). Výběr se propisuje hned, panel jen zakrývá; Zobrazit (i křížek a klávesa s lupou v klíčovém slově) panel zavře a ukáže výsledky od začátku. Scroll panelu přežije klik na pilulku. Všechna hledací pole mají `enterkeyhint="search"` (lupa na klávesnici = zavřít klávesnici) a viewport `interactive-widget=resizes-content` — lišta Zobrazit zůstane nad klávesnicí (v Miowebu meta neplatí). **Štítky po skupinách** (od 25. 11. 2026): nahoře „Kolik mám času“ (délka cvičení), pod tím skupiny slovníku s nadpisem a vlastní jemnou barvou pilulek (vybraná sytá): S čím zápasím · Co prožívám · Čím si pomůžu · Já a druzí · Na čem chci pracovat (vždy poslední). Mapu tag → skupina generuje `local/data_wip/build_tag_groups.py` do `data/tag_groups.json` (17. soubor v `data/`, v `sw.js` precache, `VERSION` mc-v4); názvy a barvy jsou v `cesta.html` (`TAG_GROUPS_UI`, `--g-*`). Tag mimo skupiny by spadl do „Další“. **Stejný vzor u výběru jádrových pocitů** (od 25. 11. 2026, `fabPair`): dole vlevo „Zrušit výběr“ (s Vrátit v toastu), vpravo pod pravým palcem „Přerámovat (N)“ — v bráně Jádrové pocity, pod strachem i pod bolístkou; točící šipka a počítadlo v hledání pocitů zmizely. „Zrušit filtry / výběr“ (`.mc-clear`): v klidu obrys jako pilulky, aktivní bílé pozadí.
- **Klíčové slovo hledá v obsahu:** název / titulek, text věty, perex, autor citátu a štítky (autor a štítky od 25. 11. 2026); plný text článků a postupů vědomě ne (běžná slova by vrátila skoro všechno). Toleruje skloňování (kmen = slovo bez 2 posledních písmen, kratší bez 1: „motivace“ najde i „motivací“), víc slov musí sedět všechna. **Psaní nepřekresluje pole:** ve filtru se jen za živa přepíše Zobrazit (N) (`MC.kwInput`), ostatní hledání (pocity, strachy, bolístky, tělo) překreslí seznam až po 250 ms pauze (`MC.typed`) — dřív výměna pole pod rukou rozbíjela klávesnici na Androidu (zadrhávání při mazání). Testy volají handlery napřímo (`MC.rfSearch`, `MC.secKw`). **Tagy i délky se sčítají (OR), keyword se s nimi násobí (AND).** Víc zaškrtnutých tagů = širší výběr, ne užší; položka projde, když sedí na kterýkoli z nich. Původně byly tagy AND, ale u pár tagů na položku to vracelo skoro vždycky prázdno. Keyword zůstává AND — ten zužuje záměrně. Délka je multiple-choice stejně jako tagy.
- **OR říká, co projde; priorita tagů v datech říká pořadí (12. 9. 2026).** Každý zaškrtnutý tag přičte položce váhu podle své pozice v jejím `tags`: `TAG_VAHY = [6, 5, 4, 3, 2, 1]` (první tag 6, šestý a další 1). Řadí se skóre ↓ → počet shod ↓ → `added_at` ↓ → `id`. Zaškrtnu `strach` + `tělo` → nahoře cvičení, kde jsou to témata, dole ta, co se strachu dotýkají na tie-breaku. Bez zaškrtnutého tagu se nic nemění (Nejnovější je Nejnovější); v Redakci s tagem přebije skóre náhodné pořadí. `TAG_VAHY` je jediná laditelná konstanta filtru — lineární je bezpečný start, strmější (`[8,5,3,2,1,1]`) by nechal dominovat první tag.
- Panel drží stav; zavření panelu filtr nemaže. Ikona filtru ukazuje počet aktivních filtrů (keyword se počítá jako jeden).
- **`quality` není ve filtru** — „ukaž mi to nejlepší" pokrývá u Článků submenu Výběr redakce. Quality je kurátorský nástroj, ne uživatelský ovladač.
- Naznačený řádek doporučených tagů (viz sekce níže) je **budoucí rozšíření**, ne MVP — vyžaduje kurátorskou údržbu, kterou zatím nemáme.
- `duration` (cvičení) a `reading_time` (články) zůstávají v datech pod svými jmény; v UI se zobrazují jednotně jako čas (ikonka hodin + „X min").

### Proud karet a paměť viděného (12. 9. 2026)

Pro **věty** — triplet přerámování, hlášky bolístek, Citáty, Podnětné otázky — má appka vedle seznamu **proud karet**: swipe doprava, jedna věta = jedna karta přes obrazovku, velkým Fraunces vycentrovaná (velikost písma podle délky věty), počítadlo „3 / 48" mono vlevo dole a srdíčko vpravo dole (u palce). Ideální použití: tramvajová zastávka — pár vět, srdíčko, pryč, zítra zas. Články, cvičení, krizovka a tělo proud nemají — tam se čte struktura, ne věta.

- **Mechanika:** CSS `scroll-snap` horizontálně, bez knihovny. Výška karty se váže na okno (`100vh − 230px`, 400–720 px) — **uvnitř Miowebu je to výška elementu, ne okna; ověřit v embedu.**
- **Měkký odchod:** každých `SWIPE_BREAK = 10` karet vložený předěl „Stačí pro dnes?" (*Zavřít / Ještě pár*), na konci „To je všechno nové. Zítra zas." + *Zobrazit i viděné*. Appka sama nabízí odchod — jinak lidé swipují do konce s pocitem nedokoukaného seriálu.
- **Přepínač seznam / karty** = ikonka vpravo v řádku submenu; volba je **globální** v `localStorage` (`mc_view`) — je to vkus, ne kontext. Seznam je default.
- **Paměť „viděl jsem"** (`USER.seen[store] = [id…]`) **se plní jen v proudu karet** (karta na obrazovce = přečtená) a srdíčkem. **Seznam ji nikdy nepíše** — proscrollovat 50 karet není vidět je; IntersectionObserver v seznamu byl zvážen a zamítnut (odhad, ne důkaz). Nové položky v datech jsou automaticky neviděné, žádná migrace.
- **Stránka s proudem karet** (`data-page="fill"`, od 24. 11. 2026): blok s kartami (`.mc-folder`, u Otázek a Citátů i s nadpisem) má výšku okna bez horní lišty (69 px), karta vyplní zbytek, řádek nad kartou i lišta pod kartou mají nad sebou a pod sebou stejných 16 px (vycentrované ve volném prostoru). Root tu nemá spodních 60 px, stránka se neroluje (jen u bolístky pod kartami „Co může být pod tím?“).
- **Přepínač karty / seznam** (od 24. 11. 2026) = jedno tlačítko `viewToggle()` (bílý čtvereček s ikonou, stejný styl jako Nejnovější / Filtr, třída `.mc-vt`), pořád stejné a **pořád nahoře vpravo** (v zápisníku za Úkoly, v Otázkách / Citátech za Filtrem, v Moje oblíbené v horní liště i u H1 seznamu). Ikona ukazuje, kam se přepne. Tři čárky pod kartami jsou pryč, na jejich místě vpravo dole bublinka zpětné vazby k větě na obrazovce (mail, `MC.fbCurrent`), ve všech proudech včetně Otázek, Inspirace a Oblíbených.
- **„Jen nové“ jen v kartách** (od 24. 11. 2026): switch „Jen nové (N)“ ve spodní liště pod kartami (`swipeFoot`, i u Otázek a Citátů). **Nastaví se sám při každém vstupu do proudu** (`streamOnlyNew`): zapnuto, když je tu něco neviděného, jinak vypnuto — žádná slepá ulička. Ruční přepnutí platí do odchodu z proudu (`state.onDecided`). Číslo v závorce (neviděné) je vidět vždycky. Konec proudu při zapnutém: „Viděli jste všechno.“ + **Projít znovu** (`MC.swipeAgain` — vypne switch a proud zamíchá). Třetí návodná karta (`tutorCard3`) ukazuje šipkou doleva dolů na switch, který při ní pulzuje. Upozornění na nový obsah v sekci (jiný počet: nově přidané podle `added_at`, ne neviděné) zatím není. **Seznam je vždycky kompletní** (`unseenOnly` mimo karty nefiltruje) — rychle se jím scrolluje a slouží jako přehled všeho. Globální (`USER.onlyNew`). Když jsou nové vyčerpané: „Všechno z tohohle už jste viděli · Zobrazit i viděné". Proud si při „jen nové" **snímkuje** seznam při vstupu (`state.swipe`), jinak by karty mizely pod rukama, jak se označují za viděné.

### Navigace a stav

- **Šipka „Zpět" vede tam, odkud jsem přišel**, ne na fixní seznam. Do téhož detailu se dá dojít ze seznamu, z Oblíbených i z „Pro vás"; detail si pamatuje návratový bod. V Přerámování vede Zpět z tripletu na pocity / skupinu strachů / situaci podle toho, odkud se přišlo (`rf.origin`).
- **Gesto zpět (Android, šipka prohlížeče) = nejbližší „Zpět“ v appce** (od 25. 11. 2026, `backTarget()` + `syncBack()`): nejdřív zavře vrstvu (menu, filtr, okno se zálohou, úprava v adminu), pak vede po stejných cílech jako tlačítka ← Zpět (detail → seznam, triplet → pocity / strach, situace → skupina → strachy → brány, bolístka → bolístky, oddíl → oddíly, dlaždice Oblíbených → Moje oblíbené, sekce → domů). Jen z domovské obrazovky odchází z appky. Mechanika: dokud je kam se vracet, drží appka v historii prohlížeče zásobu strážných kroků (`{mcGuard:1..10}`, stejná URL) přidanou při ťuknutí, gesto vždycky jeden ubere (`popstate`) a appka udělá `backTarget()` (krok přidaný až po gestu by Chrome přeskočil a druhé gesto za sebou by appku zavřelo); doma se zbytek uklidí, ať gesto odchází napoprvé. Testy `local/tests/test_back.js` a `chrome_back.mjs` (skutečné Chromium).
- **Výběr pocitů v Přerámování se drží v rámci relace** — přežije přepnutí sekce, ale neukládá se (refresh = čistý stůl). Že něco visí vybráno, je vidět na spodním tlačítku „Zobrazit přerámování (N)".
- **Tělesné příznaky** se řadí abecedně (ne podle `sort_order`).

### Odchylky u Přerámování

Přerámování se od ostatních sekcí liší: keyword hledá v **pocitech / strachách / větách** (vstup do výběru), ne ve výsledném obsahu — proto je search samostatně nahoře, ne v filtračním panelu. Sloučení keyword+tagy se Přerámování netýká. Popisek clusteru pod boxy se zobrazuje jen v merged režimu (víc pocitů, nebo triplet ze strachu); u jednoho pocitu je zbytečný (všechny boxy jsou z jednoho clusteru).

### Budoucí rozšíření (mimo MVP)

- **Připínání „rychlé pomoci"** zamítnuto: srdíčko už plní účel „mít po ruce", druhý mechanismus by jen dělil totéž. Oblíbené zůstávají jediná sbírka (globálně po typech, per sekce přepínačem u H1).
- Naznačený řádek doporučených tagů nad seznamem.
- Strop diverzity a další ladění doporučování (viz Doporučování obsahu).

---

## Sekce aplikace a jejich chování

### Přerámování — tři brány (rozhodnuto 11. 9. 2026, nasazeno 12. 9. 2026)

Sekce má po vstupu **tři karty** (rozcestník) — tři způsoby, jak člověk pojmenuje svůj stav. Každá nese jednu větu „kdy sem“, protože názvy samy o sobě uživatel v akutním módu nerozliší:

| brána | jazyk uživatele | data | kam vede |
|---|---|---|---|
| **Jádrové pocity** | *„Vím, jak se občas cítím“* | `feelings` → `clusters` | triplet (single / merged mód, viz níže) |
| **Strachy** | *„Bojím se něčeho konkrétního“* | `situations` → (`fears`) → `clusters` | přerámování strachu → volba pocitů → triplet |
| **Bolístky** | *„Něco mě štve nebo trápí“* | `pains` | hlášky — vlastní přerámování; u 111 bolístek pod nimi „Co může být pod tím?“ → jádrové pocity → triplet |

**Brána Strachy** (přestavěno 21. 10. 2026) — search nahoře (názvy i `aliases`; „maturita“ najde zkoušku), pod ním **seznam 10 kategorií s počtem** (`group`) → klik → konkrétní strachy skupiny. Kanon se nikde nezobrazuje.

- **Konkrétní strach** (klik na „zkouška“) → podle `mark`: `P` přerámování jako karty, `E` věty empatie kurzívou, `K` box + „Otevřít První pomoc“ a **nic dalšího**. Přerámování strachů **nemají srdíčka** (šlo by klíčem `sit_id:index` jako u hlášek, zatím ne).
- Pod nimi **„Co je pod tím?“** → **jádrové pocity** ve stejné komponentě jako brána Jádrové pocity (fajfka = výběr, jméno = rovnou ten jeden pocit). Pocity se sečtou přes `fear_ids`: pocit dostane body podle pozice v `cluster_ids` každého strachu (`FEAR_POS_WEIGHTS = [5,4,3,2,1]`), řadí se skóre ↓ → `sort_order` klastru. **Ukazují se všechny** (typicky 12–20), ne top N — uživatel vybírá, pořadí jen napovídá (zkouška: *nedostatečný, pod tlakem, úzkostný…*; pavouci: *úzkostný, strachuplný, ohrožený…*). Proč: dřív se tu nabízely další (kanonové) strachy a pak mix tří pocitů, který uživatel nevybral a který u hrozeb nesedl. Volba pocitu staví most k bráně Jádrové pocity — stejná slova, stejné přerámování.
- Výběr víc pocitů → merged interleaving; **remízu rozhoduje pořadí pocitů pod strachem** (`rank` v `detailClusters`), ne `sort_order` klastru. Titulek tripletu = název strachu, pod ním vybrané pocity. Zpět z tripletu vede na strach (výběr zůstane), z něj na skupinu.

**Brána Bolístky** — **od 25. 11. 2026 po kategoriích jako Strachy** (dřív 12. 9.–25. 11. bez kategorií, jedno zrcadlo 175 vět po 30): nadpis „Co mě štve?“, hledání napříč všemi, pod ním 8 kategorií s počty (`PAIN_CATS`: Láska a vztahy · Rodina a děti · Lidé kolem mě · Práce a peníze · Tělo a zdraví · Vztah k sobě · Smysl a čas · Dnešní svět) → bolístky kategorie → hlášky jako karty se srdíčky (ID `hl_NNNN`). Kategorie je pole `kategorie` ve zdroji `pains_src.json` (build ji hlídá); přiřazení ke kontrole `local/kontrola/bolistky_kategorie_2026-11-25.md`. Zpět z bolístky vede do její kategorie (`rfPainBack`). Hlášky umí proud karet i „jen nové“. Na road trip (září 2026) se appka tweakne na **provizorní admin** — Bob v ní škrtá hlášky z ~24 na 15 a maže evidentní chyby v tripletu; výsledek se pak propíše zpět do zdrojů.

**Oblíbené v sekci** (pilulka u H1 rozcestníku): uložená přerámování jsou napříč klastry, proto se ukazují jako jeden seznam po typech (přerámování / otázky / úkoly / bolístky), ne po pocitech.

Otevřené, vědomě odložené: bolístky nemají most k tripletu (kanon má „Nebýt potřebný“, bolístky „Nikdo mě nepotřebuje“ — jednou si o něj řeknou). Klastr *bezmocný* má texty o zoufalství, u hrozeb (napadení, agrese) sedí jen napůl — obsahová otázka na později.

#### Jádrové pocity (původní vstup)

Po vstupu je vidět seznam hlavních pocitů (názvy klastrů) ve dvou sloupcích; tlačítko „Další" dozobrazí sekundární pocity. Submenu (Přerámování / Otázky / Úkoly / Zpět) se objeví až po volbě pocitu.

Tři způsoby volby a tři režimy:

1. **Single mód** — uživatel klikne přímo na jeden pocit → identifikace klastru → přímé zobrazení jeho tripletu. Žádné vážení, žádný interleaving.
2. **Merged mód** — uživatel zaškrtne dva a více pocitů a odešle → identifikace klastrů → sloučené seznamy vzniklé váženým kolovým interleavingem (viz algoritmus níže).
3. **Test** — *budoucnost, není v MVP.* Volbou pocitů uživatel dostane odhad aktivních maladaptivních schémat.

Tentýž interleaving běží identicky pro všechny tři typy tripletu nad stejnou množinou klastrů. Uživatel volí pocity jednou a mezi typy jen přepíná submenu.

Dlouhé merged seznamy se stránkují po 50 („Dalších 50"). Prioritizace se reálně projeví jen na prvních 1–2 stránkách.

### Merged interleaving — algoritmus

Cíl: poskládat seznamy trefených klastrů do jednoho merged seznamu tak, aby klastry, ze kterých uživatel vybral víc pocitů, byly nahoře hustěji zastoupené. Nepracuje se schématy — jde o přímou vazbu pocit → klastr → jeho seznam.

Klíčová rozhodnutí (vědomá, neměnit bez důvodu):

- **Kola, ne rozprostření.** V jednom kole vydá klastr tolik položek, kolik z něj bylo vybráno pocitů (výběr 3:2:1 → blok 3, pak 2, pak 1, a opakuj). Alternativa „largest remainder / Bresenham" byla zvážená a zamítnutá — silný klastr má přijít v dávce, ne rozetřený.
- **Pořadí klastrů:** primárně sestupně podle počtu z nich vybraných pocitů, při remíze vzestupně podle `sort_order` klastru.
- **Počet položek na klastr v kole** = počet z něj vybraných pocitů.
- **Vyčerpaný seznam** vypadne ze hry, ostatní pokračují beze změny pravidel.
- **Strop síly klastru:** klastr s jediným pocitem nelze zesílit nad rámec té jedničky. Akceptované omezení.
- **Dedup** je jen pojistka (seznamy jsou unikátní): položka se shodným ID se zobrazí jen při prvním výskytu, přeskočení duplicity nečerpá kvótu.

```
── PŘÍPRAVA ──
počty = {}
pro každý vybraný pocit:
    počty[klastr_pocitu] += 1

klastry = klíče(počty) seřazené podle:
    1. počty[cl]        sestupně
    2. cl.sort_order    vzestupně

seznam[cl] = obsah_klastru(cl, typ)   // unikátní seznam daného typu
pozice[cl] = 0
viděná_ID  = {}
merged     = []

── HLAVNÍ SMYČKA (kola) ──
dokud existuje klastr s nevyčerpaným seznamem:
    pro každý klastr cl (v seřazeném pořadí):
        kvóta  = počty[cl]
        vydáno = 0
        dokud vydáno < kvóta A seznam[cl] není vyčerpaný:
            položka = seznam[cl][pozice[cl]]; pozice[cl] += 1
            pokud položka.id v viděná_ID: pokračuj   // dedup, nečerpá kvótu
            viděná_ID.přidej(položka.id)
            merged.přidej(položka); vydáno += 1

── VÝSTUP ──  merged  (stránkovat po 50)
```

### Články

Submenu: Nejnovější / Výběr redakce / Filtr (Pro vás až s profilem; řádek doporučených tagů je budoucnost).

- **Výběr redakce** (do 9. 12. 2026 „Redakce“ a výchozí; dnes výchozí Nejnovější): perexy článků s `quality` = 5, náhodné pořadí zamíchané jednou za návštěvu (srdíčko ho nepřemíchá). V „jen oblíbené“ se nefiltruje.
- **Nejnovější:** perexy od nejnovějších.
- **Pro vás:** jen pokud existuje profil uživatele; doporučené články podle priority (viz doporučování).

Radiobutton „Nepřečtené" filtruje jen nepřečtené články. Přečtené se drží v `localStorage`.

### Cvičení

Submenu: Oddíly (výchozí, pořadí cvičebnice po oddílech s řádkem skoků) / Nejnovější / Filtr. Ve výchozím zobrazení seznam tagů rozdělený do kategorií (viz výše).

**Detail cvičení** (dotažen k SPEC 12. 9. 2026, společný pro sekci Cvičení i Moje cesta): tag pilulky nad názvem → název → řádek **„Oddíl 04 · Relaxace a pocit bezpečí ›“** (most do Moje cesta) → tabbar **Postup / Info / Teorie / Praxe** (čtyři tlačítka: vybrané tmavé, nevybrané bílé s rámečkem a tečkou; Postup výchozí; tab jen když má obsah; nad Info / Teorie / Praxe se název oddílu neopakuje, od 24. 11. 2026) → pod Postupem **box náročnosti** (Trvání `duration` · Praxe `frequency / training_period` · Náročnost jako barevná pilulka nízká/střední/vysoká, oddělená svislou linkou přes celou výšku boxu; návrh `local/_design/box_náročnosti.jpg`) → **box řetězu** (když `chain_id`) → **box upozornění** (když `warning`) → kroky (body vždy začíná `## Než začneme`) → **přílohy** (`attachments`, 16 cvičení — karta s titulkem a markdown tělem) → journal-card.

Info / Teorie / Praxe se u cvičení **dědí z oddílu** (`exercise.info` atd. jsou v datech vždy `null`), nad textem stojí název oddílu. `info_extra` / `theory_extra` jsou od 18. 11. 2026 vždy `null` (doplňky přesunuté do `body`). Praxe vkládá `section.diary_practice` jako journal-card pozičně za druhý blok. **Journal-card v Postupu se kreslí z polí** `section.diary_exercise` + `exercise.diary_exercise` (slepené, nejdřív oddílové) — v `body` cvičení žádný deník není, `splitJournal` se u cvičení nevolá.

**Kroky** se skládají z číslovaného seznamu v markdownu — CSS countery nad `<ol>` dělají kolečko s číslem, vertikální linku a titulek kroku (tučný text na začátku položky). Datový model se nesahá, ale **vzor v datech je závazný**:

```
1. **Zaujmeme stabilní postoj.**
   * uvolníme ramena
   * vnímáme chodidla
```

Když se vzor poruší, kroky se rozpadnou na obyčejný seznam.

**Box náročnosti** nahradil duration strip a je jen u cvičení (články nesou čas pilulkou, jinak by ho měly dvakrát). Trvání bere přímo pole `duration` = jedna performance cvičení.

**Praxe (oddílová)** — `## Úvodní motivace` → `## Uvedení do praxe` → *(sem renderer vloží `section.diary_practice`)* → volitelné bloky → závěrečný blok s živým nadpisem („Jak začlenit relaxaci do každodenního života“; SPEC §5 měl jednotné „Začlenění do každodenního života“, 11. 9. 2026 rozhodnuto nechat živé nadpisy a vkládat deník pozičně za druhý blok). Oddílové `theory`/`practice` vykají, Postup je „my“ — záměr, ne chyba.

**Journal-card** — tealová karta s ikonou deníku, oddělená od postupu. Otázky v ich-formě. U cvičení se staví z polí (viz výše); `splitJournal` (oddělení bloku `## Zápis do deníku` z těla) zůstává jen pro ostatní typy, kde dnes žádný deník není — kandidát na Viktora.

CTA „Dokončit cvičení" z mockupu **není implementované** — appka nemá koncept dokončení cvičení, byla by to nová funkce i s daty.

### Moje cesta (nasazeno 12. 9. 2026)

Cvičebnice po oddílech — první dlaždice appky. Seznam 11 oddílů jako karty (číslo mono, název, perex, počet cvičení; oddíly 01–03 „text“). Klik → oddíl:

- **01–03** (bez cvičení): jen `theory` jako text.
- **04–11**: submenu **Cvičení / Info / Teorie / Praxe**, výchozí Cvičení. Seznam cvičení podle `sort_order` s řádkem metadat (čas · náročnost · řetěz „⛓ 2/6“ · ⚠ když má warning), klik → detail cvičení (stejný jako v sekci Cvičení). Praxe s `diary_practice` jako journal-card za druhým blokem.
- Zpět z detailu cvičení vede zpět do oddílu; pilulka ♡ u H1 ukáže uložená cvičení s oddílem jako meta.

### Citáty a Podnětné otázky

Od 24. 11. 2026 **Filtr a přepínač karty / seznam v řádku s nadpisem**, přicvaknuté vpravo (`viewQuotes`; „Nejnovější“ zmizelo, byl to jediný režim). Karty jako zápisník přerámování — bez scrollu stránky, srdíčko pod textem, autor citátu vpravo dole (jako pocit u přerámování); „Jen nové“ pod kartami (výchozí karty od 19. 11. 2026, dřív seznam). „Nejnovější" řadí od nejnovějších; s tagy ve filtru řadí priorita tagů. Umí proud karet a paměť viděného. („Pro vás" a řádek doporučených tagů jsou budoucnost — obě sady jsou bez `schemas`, doporučování se jich netýká.)

### První pomoc v krizi, Tělesné příznaky

Prostý seznam → klik → strukturovaný text → možnost uložit do oblíbených, tlačítko Zpět. První pomoc se řadí podle `sort_order`, tělesné příznaky abecedně. Tělesné příznaky mají navíc keyword search.

### Oblíbené

Napříč sekcemi: klepnutí na srdíčko u položky ji uloží (a označí za viděnou). Dvě cesty k uloženému (12. 9. 2026):

- **Moje oblíbené** (srdíčko v hlavičce, od 24. 11. 2026) — dlaždice jako na homepage, s počty (velké číslo vpravo nahoře, prázdná dlaždice zašedlá s 0 a nejde otevřít). Nahoře **pakl čtyř dlaždic s větami** na podbarvení `--pack` (o kus tmavší než pozadí, přesahuje dlaždice): **Všechny karty** (proud napříč triplet / hlášky / věty pod strachy / Otázky / Citáty, zamíchaný při každém vstupu, popisek vpravo dole říká odkud) · **Přerámování** (záložky Přerámování / Otázky / Úkoly; v Přerámování i hlášky a věty pod strachy) · **Otázky** · **Citáty**. Vstup rovnou do karet (podle `mc_view`), tři čárky → seznam po skupinách, ikona karet u H1 zpátky. **„Jen nové“ tu není** (uložené už člověk viděl), odebrané srdíčko nechá kartu v proudu do dalšího vstupu. Pod nadpisem třířádkový úvod (vracet se denně, v tramvaji, ve frontě; co potkáváte často, usadí se v hlavě i v těle). Stránka je rozložená na výšku displeje s jednou mezerou 18 px všude (nadpis → text → podbarvení paklu → materiály → spodek obrazovky; root má `box-sizing:border-box`, jinak by spodní mezera ležela pod okrajem); pakl a materiály si dělí zbytek výšky 5 : 4 (min. 84 / 76 px na řadu, na nízkém displeji menší ikony), pod paklem nižší dlaždice ve stejném designu **Cvičení · Články · Tělesné příznaky · První pomoc** (menší ikona a číslo) → stejné karty / řádky jako v sekci, jen uložené. Kód: `viewFavorites`, `favCards`, `favMaterial`, `FAV_PACK` / `FAV_MAT`; smíšený proud nese úložiště u každé karty (`_st`, `data-store`).
- **Věty pod konkrétním strachem** jdou uložit od 24. 11. 2026 (store `situations`, ID `sitr_NNNN`).
- **Per sekce** — pilulka „♡ N“ u H1 v každé sekci (12. 9. 2026) je **od 24. 11. 2026 zrušená**: po Moje oblíbené byla jen druhými dveřmi k témuž.

Položky, které mají vlastní detail (První pomoc, Tělesné příznaky, Články, Cvičení), jsou odsud **prokliknutelné** — `FAV_VIEW` má u nich `detail:true`. Přerámování, hlášky, Citáty a Podnětné otázky detail nemají ani ve svých sekcích, takže odkaz nemají ani tady.

Karta v oblíbených vypadá stejně jako ve své sekci (`kind` v `FAV_VIEW` musí odpovídat rendereru sekce — Podnětné otázky jsou `quote`, ne `text`). Skupiny kreslí jedna funkce `favGroups(stores)` pro seznamy v Moje oblíbené i sekční přepínač (u jediné skupiny bez nadpisu).

---

### Nové a doporučené (jen ostrá appka, od 25. 12. 2026)

Dva bloky: **Nové** (co přibylo ve vydání, `data/releases.json`) a **Mohlo by vás zajímat** (osobní výběr 10 karet, článku a cvičení, počítaný jen v telefonu). Výběr se mění s novým vydáním, s prvním signálem a tlačítkem „Vybrat další“. Čísla novinek na dlaždicích a v menu zhasíná návštěva sekce. Úplná pravidla: `local/poznamky/premium/pravidla_novinky.md`.

### Balíčky karet (jen ostrá appka, od 21. 12. 2026)

První široká dlaždice na úvodní stránce. Rozcestník má od 24. 12. 2026 sekce s nadpisy **Čtení** (Citlivosti, Citáty), **Otázky** (Základ, Vztahy, Já, Živost, Přesah, Všechny otázky, 36 otázek pro dva) a **Hry** (Imaginace, Emoce, Potřeby, Strachy, Schopnosti, Části); pilulky nahoře ukážou jen jednu sekci. Citáty a Všechny otázky vedou do svých sekcí. **Balíček otázek** je okno do `questions.json` podle pole `need`: srdíčka a viděné jsou společné se sekcí Otázky k zamyšlení, otázky jsou proložené podle potřeb (`spreadBy`), první karta je návod. **Citlivosti** = 18 maladaptivních schémat, jedna karta na schéma, pevné pořadí podle tištěných karet, před nimi úvodní karta. Proud se chová jako ostatní (srdíčko, „Jen nové“, seznam). Tlačítko **Do hloubky** otevře vrstvu přes celou obrazovku (`viewDeep`): o čem to je, jádrové pocity, původ a nenaplněné potřeby, potřeby a strachy, přesvědčení, strategie přežití, kudy dál a „Co s tím?“ (pět jádrových pocitů z `cluster_ids`, vedou do Přerámování).

- `decks.json`: `id` (`deck_NNNN`), `name`, `perex`, `sort_order`, `added_at`, `tone`, `section` (`cteni` / `otazky` / `hry`), `intro` {`title`, `text[]`}, `n` (počet karet celkem). Balíček otázek navíc `source: "questions"`, `group`, `needs[]`, `icon`. Hra ze slovních karet má `kind: "words"`, `levels[3]` (počty karet Základ / Víc / Všechno); `closed: true` = ucelený balíček bez „Jen nové“ a bez pauz. Slovní karta v `deck_cards.json` nese `name`, `stars`, `above[]`, `below[]` (slova nad a pod hlavním shora dolů) a dopočítaný `text`, nemá `depth` ani `cluster_ids`. Balíček `kind: "pair"` (36 otázek) má u karet `set` (I–III) a u první karty další sady `part` {`title`, `text`}; `who` je značka na dlaždici. Balíček `kind: "imag"` (Imaginace) má u karet `mins`, `card` (krátká verze), volitelně `warn` a `full` {`mins`, `level`, `not`, `tips`, `script`, `questions`, `what`, `good`, `when`, `src`}.
- `deck_cards.json`: `id` (`dc_NNNN`), `deck_id`, `sort_order`, `name`, `schemas`, `cluster_ids` (5), `text`, `quotes[2]`, `tier`, `added_at`, `depth` {…}. **Ve veřejném repu jsou jen karty zdarma**, zbytek jde do prémiového balíku.
- Rod v textech: `ý(á)`, `(a)` a nepravidelné tvary `{sám|sama}`; rozepisuje `deckText`.

### Kurz, Program, Předplatné, přihlášení (jen ostrá appka, od 12/2026)

Tyhle sekce existují jen tam, kde build vloží `window.MC_LOGIN` (`app.stestinaproti.cz`); na GitHub Pages se nenačítají ani jejich data (`course.json`, `paths.json`). **Kurz** = knihovna balíků → kapitoly → videa, nahrávky a PDF, přístup podle koupených balíků. **Program Zklidnění úzkosti** = 13 týdnů, stránka týdne s nahrávkou a tabulkou zápisů relaxace, týden posouvá uživatel. **Předplatné** odemyká plný obsah, bez něj běží verze zdarma s omezeným počtem karet. Chování, názvy funkcí a pasti popisuje CLAUDE.md („Jediná verze appky“); tenhle dokument je do detailu nerozepisuje.

---

## Novinky 24.–25. 11. 2026 (souhrn, podrobně v CLAUDE.md)

- **Úvodní obrazovka v2** (`CONSENT_VER=2`): zhuštěný text na jednu obrazovku (`consentHtml`, plné znění `disclaimerHtml` v O appce) a povinná volba oslovení **Muž / Žena** (`USER.profile.gender`; změna v Nastavení → Oslovení).
- **Oslovení v obsahu** (`applyGender`): žena → triplet, věty pod strachy, hlášky a názvy bolístek z `text_f` (kompletní od 27. 11. 2026, `text_f` jen kde se liší; ruční edit v adminu má přednost); Otázky a deník se rozepisují samy („věřil(a)“, „sám / sama“). Citáty vědomě beze změny.
- **Brána před hlubokými cvičeními** (`DEEP_EX` = ex_0064, ex_0065): místo obsahu karta přes celou stránku — sami jen 3–5 z 10, co sami ne, checkbox, nebo „Raději něco lehčího ›“. Při každém otevření.
- **Návrat po skoku do jiné sekce** (`MC.cross`, zásobník `RET`): návod z Cvičení / Moje cesty / O appce, „Otevřít První pomoc“, „Oddíl ›“ z cvičení, lehčí cvičení — Zpět (gesto i tlačítko „← Zpět“) vede tam, odkud člověk přišel, i se scrollem.
- **Návodné karty** jednou za sekci: Otázky („Otázky k zamyšlení“), Citáty („Jak číst“), nad Cvičeními „Jak cvičit“ (`TUTOR_SEC`); statická šedá ruka se šipkou doleva místo animovaného palce. Kvrdlání první karty při každém vstupu.
- **Cvičení v Oddílech** (dřív „Redakce“) po oddílech s nadpisy a řádkem skoků; **Moje cesta**: velká zelená čísla oddílů, počet cvičení červeně, v seznamu cvičení „náročnost“ + čas, řetěz jen v detailu.
- **Placka vlna 2**: Rodičovská linka 606 021 021 u bolístek o dětech.
- **Sekce „Přerámování myšlenek“** (název sekce; uvnitř krátké „Přerámování“).
- **Důležité kontakty** (26. 11. 2026): `data/contacts.json` (`group` top / center / chat, zdroj `local/kontakty/kontakty.md`, build `build_contacts.py`), v menu pod První pomocí a zeleným boxem nahoře v První pomoci. Roleta se seznamem krajů, kraj = samostatná stránka se Zpět (naposledy otevřený je tučně), nejdůležitější čísla, roleta chatů; čísla `tel:`, adresy do mapy.
- **Klikací čísla** (26. 11. 2026): každé `**číslo**` v markdownu je odkaz `tel:` (krizovka, tělo), stejně čísla v souhlasu a O appce.

## Provizorní admin (12. 9. 2026)

**Od 26. 12. 2026** je to druhá půlka lokálního adminu: čte balíčky karet ze Skladu a všechny změny posílá jedním souborem do počítače, kde se zapíšou do zdrojů (CLAUDE.md → Admin). Hvězdičky skončily, úprava karty má zvlášť mužský a ženský text, stránka se jmenuje Čtení a export. Starší popis níž platí, kde tomu neodporuje.

Režim škrtání pro Boba na road trip — tři akce nad koncovým obsahem, nic víc. Zapíná se úplně dole v hamburgeru („Admin vypnutý/zapnutý“, drží se v `localStorage`). Vypnutý = appka jako pro uživatele.

- **Co jde označit:** každá koncová položka se `store` + `id` — triplet, hlášky (`hl_NNNN`), přerámování situací (`sitr_NNNN`, pseudo-store `situations`), citáty, otázky, články, cvičení, krizovka, tělo. **Editovat jde všechno** (19. 10. 2026): věty inline na kartě (u citátu i autor), dlouhý obsah po polích v detailu.
- **Ovládání:** na kartě (i ve swipe kartě) a v detailu tenká lišta **✎ upravit · ★ Top! · ✕ smazat**. U hlášek badge `k`/`n` (který hlas přežívá), u upravených „upraveno“. ✕ → položka zmizí, 3 s toast „Smazáno · Vrátit“. ✎ u vět → inline textarea, Zrušit / Původní / Uložit. ✎ u článků/cvičení/krizovky/těla (z karty otevře detail) → **panel polí** (`admPanel`): pilulky polí podle toho, co je na obrazovce, velká textarea se surovým markdownem, Zavřít / Původní / Uložit (panel zůstane otevřený, upravené pole má tečku). Cvičení po tabech (`ADM_EX_TABS`): Postup = název, perex, postup, varování, deník cvičení + deník oddílu; Info/Teorie = `*_extra` + oddílový text; Praxe = oddílová praxe a deník praxe. **Oddílová pole** (store `sections`) mají varování „Společné pro celý oddíl (N cvičení)“. Na stránce oddílu v Moje cestě je ✎ samostatně, pole podle tabu. Tlačítko **kopírovat** (`admCopyText`, 16. 9. 2026) hodí do schránky větu, u článků/cvičení/krizovky/těla název — ať se dá rychle vložit do chatu; bez Clipboard API spadne do `window.prompt`.
- **Účinek:** smazané se nezobrazují a edity se aplikují **i mimo admin mód** (Bob vidí appku, jak ji uvidí uživatel po propsání). Edit = `{ pole: hodnota }`, úprava jen textu věty zůstává string (zpětná kompatibilita exportů). Propisují se do objektů v paměti při načtení (`applyEdits`, původní hodnoty polí v `_o`), smazané filtruje `alive(store, items)` na každém výpisu. **Data v `data/` se nesahají.**
- **Uložení:** vlastní klíč `mc_admin_v1` (`deleted`, `edits`, `top`, `lastExport`, `dirty`) — oddělený od uživatelských dat. **Denní snapshot** `mc_admin_bak_<datum>` při prvním zápisu v den, drží se posledních 7 — proti vlastnímu překlepu.
- **Záloha a koš** (řádek v menu, když je admin zapnutý): nahoře **datum dat** (16. 10. 2026) — nejnovější `Last-Modified` ze 17 JSONů (= čas posledního deploye na Pages, ne poslední změny dat) a zdroj „ze sítě“ / „z offline cache“ (service worker vrátil záložní kopii, poznává se podle hlavičky `X-MC-Source: cache`); pak počty, dny od exportu + nezálohované změny (zčervená po 3 dnech), **Export** (stáhne `cesta_admin_<datum>.json`), **Zkopírovat** (schránka), **Import** (vložit JSON, sloučí se). Koš = smazané po typech s „Obnovit“. **Reset** (15. 10. 2026, testovací fáze — po přečíslování ID): **Vymazat oblíbené a viděné** (`userReset`, vynuluje `mc_kompletni_v1`, admin nesahá) a **Vynulovat admin** (`admReset`, zahodí smazané/edity/Top a vrátí texty z `_o`, admin zůstane zapnutý, snapshoty zůstanou). **Začít jako nový uživatel** (`firstRun`, 26. 11. 2026): smaže všechny uživatelské klíče `mc_*` (souhlas a oslovení, oblíbené, viděné, `rfSel`, `since`, návody, režim, téma, kraj kontaktů …) a appku znovu načte — naskočí úvodní obrazovka jako při prvním spuštění; admin (`mc_admin_v1`, `mc_admin_bak_*`) a pojistky `mc_pred_id_*` zůstávají. Vše s potvrzením, maže jen klíče appky — ostatní projekty na `haryzek.github.io` nechá být.
- **Řez přerámování** (22. 10. 2026; **od 26. 12. 2026 platí jen pro data bez stavů karet**, např. starší data uložená v telefonu, jinak rozhoduje `state` a smazaná karta se nedoplňuje): appka z každého klastru ukazuje jen **top 15 R / 8 Q / 7 A** živých položek (`RF_CUT`, `rfList`). Řeže se po `alive()`, takže smazaná položka v topu uvolní místo další zespodu. Platí pro jeden pocit, mix pocitů i brány Strachy. Uživatel ho má vždycky; v adminu je na stránce Záloha a koš přepínač „Řez přerámování“ (pole `cut` v `mc_admin_v1`, default zapnuto, `admReset` ho vrátí na zapnuto). Data v `data/` jsou dál celá, řez je jen pohled.
- **★ = schváleno Bobem** (rozhodnuto 22. 10. 2026): hvězdička se neřadí, je to jen značka. Bob ohvězdičkuje všechno, co osobně přečetl a přijal (místo mazání spíš přepíše), export pak nese příznak „viděno a schváleno“ do zdroje. **Od 12. 11. 2026** je schválení v datech jako pole `approved` (datum) u tripletu, hlášek a vět pod strachy; ★ se kreslí z `ADMIN.top` **nebo** z `approved`, to druhé jen při zapnutém adminu (`isApproved`), a klik na ★ u schválené položky nic nezmění (toast). Seznam bolístek už nemá frontu (`PAIN_LIST_CUT` zrušen 12. 11. 2026), ukazuje všech 175.
- **Propsání do zdrojů** (triplet `klastry/` — párování podle ID / `vyber_nase.json` / `brany_reframings.md`) udělá skript `apply_admin.py` z exportu — po road tripu, zatím nenapsaný.

## Doporučování obsahu

> **V appce je od 25. 12. 2026 jiný, novější systém** (jen ostrá appka, nasazený 26. 12. 2026): signály `USER.sig` → skóre 21 schémat `persScore()` → blok „Mohlo by vás zajímat“ na stránce Nové a doporučené. Platí pravidla `local/poznamky/premium/pravidla_novinky.md`, váhy `local/data_wip/schemata_wip/mapa.json`. Text níž je původní návrh (nenapsaný), nech ho jako zdůvodnění.

Odpovídá na otázku „který obsah nabídnout na základě toho, co uživatel dlouhodobě prožívá". Platí pro typy s polem `schemas`: články, cvičení, otázky, citáty a Imaginace (poslední tři od 25. 12. 2026). Každý typ se skóruje zvlášť, obsah se mezi typy nemíchá. Položka s prázdným polem se nedoporučuje, jen se normálně zobrazuje.

### Profil

Vážená mapa schémat uživatele, budovaná průběžně napříč celou historií klikání na pocity (ne jen v aktuální relaci). Každé kliknutí přidá váhy pěti schématům jeho klastru.

```
profil = {}
pro každý klik na jádrový pocit:
    cluster = cluster_pocitu
    pro každé z 5 schémat clusteru (pozice 1..5):
        profil[schéma] += (6 − pozice)
```

Profil se drží hotový v `localStorage` a aktualizuje inkrementálně při každém kliknutí.

### Skórování a řazení

```
VAHY_POZIC = [5, 4]          // jen pozice 1 a 2; zbytek se ignoruje

pro každého kandidáta daného typu:
    skóre = 0; šířka = 0
    pro pozice p v {1, 2}:
        u = profil[kandidát.schémata[p]] nebo 0
        skóre += u × VAHY_POZIC[p−1]
        pokud u > 0: šířka += 1

── PRÁH ──  zahoď kandidáty se skóre == 0
── ŘAZENÍ ──  sestupně: 1. skóre  2. šířka  3. added_at  4. id
vrať top-N
```

Klíčová rozhodnutí (vědomá, neměnit bez důvodu):

- **Skóruje se jen přes pozice 1–2 kandidáta.** Pozice 3–5 jsou nespolehlivý signál; kandidát s profilovým schématem až na páté pozici by se tvářil relevantně, přestože o uživateli skoro nic neříká. Při příliš úzkém výběru je první krok rozšíření na pozice 1–3, ne dál.
- **Práh je na nule.** Lepší nezobrazit nic než zobrazit nerelevantní — nerelevantní doporučení poškozuje důvěru víc než prázdné místo.
- **Šířka je jen tie-break, není součástí skóre.** Hloubka jednoho tématu je důležitější než šířka vlažných shod. Pokud by se šířka měla odměňovat výrazněji, je to jediné konkrétní místo ke změně.
- **`VAHY_POZIC = [5, 4]`** je výchozí, jediný laditelný prvek. V budoucnu lze změnit (např. `[8, 5]`).
- **Strop diverzity** (max 2–3 kandidáti se stejným schématem na pozici 1) je volitelný, až bude obsahu dost.

Historická poznámka: dřív existovala „kotva" a „žebřík tie-breaků" pro hledání jednoho vítězného klastru — pozůstatek doby, kdy se mylně předpokládalo, že přerámování stojí na schématech. Nestojí, stojí na klastrech. Pro řazený seznam doporučení je kotva zbytečná a neobnovuje se.

---

## Uživatelská data (`localStorage`)

Oblíbené a přečtené:

```json
{
  "favorites": {
    "crisis": ["crisis_0001"],
    "body": ["body_0001"],
    "articles": ["art_0003"],
    "exercises": ["ex_0007"],
    "reframings": ["ref_0042"],
    "reframing_questions": ["refq_0042"],
    "reframing_actions": ["refa_0042"],
    "pains": ["hl_0004"],
    "inspirations": ["inspir_0012"],
    "questions": ["quest_0005"]
  },
  "read": ["art_0003", "art_0005"],
  "seen": { "reframings": ["ref_0001", "ref_0002"], "pains": ["hl_0001"] },
  "onlyNew": false,
  "rfSel": ["feel_0001", "feel_0042"],
  "since": "2026-11-26",
  "sig": [["2026-12-25", "rf", "cl_0001", 2], ["2026-12-25", "fav", "quest_0001", 1]]
}
```

`sig` = signály pro osobní výběr (den, druh `fav` / `rf` / `open` / `tag`, ID nebo štítek, počet; od 25. 12. 2026, zatím se jen zapisují). `seen` = paměť viděného per store (plní jen proud karet a srdíčko), `onlyNew` = přepínač „jen nové“. `rfSel` = uložený výběr v bráně Jádrové pocity (od 26. 11. 2026; po návratu do appky je zaškrtnutý, Zrušit ho maže; výběr pod strachem a bolístkou se neukládá). `since` = den, kdy uživatel začal (u stávajících den nasazení 26. 11. 2026): přerámování s `added_at > since`, viditelné po řezu a neviděné = pilulka „N nové“ v tlačítku Přerámovat. Vedle toho v `localStorage` samostatně `mc_theme` (světlý/tmavý) a `mc_view` (seznam/karty). Paměť je per doména — Pages a Mioweb si ji nesdílí, stejně jako oblíbené.

Notifikace nového obsahu — počet položek, kde `added_at > last_seen[kategorie]`, je číslo na badge; klik na kategorii aktualizuje timestamp:

```json
{
  "last_seen": {
    "articles": "2026-04-12T08:00:00",
    "exercises": "2026-04-10T14:00:00",
    "reframings": "2026-04-15T10:30:00",
    "reframing_questions": "2026-04-15T10:30:00",
    "reframing_actions": "2026-04-15T10:30:00",
    "inspirations": "2026-04-10T14:00:00",
    "questions": "2026-04-10T14:00:00"
  }
}
```

Profil (vážená schémata) se drží tamtéž. Celkově jde o pár kB, strop kapacity nehrozí.

---

## Výpočetní náročnost

Veškeré výpočty (interleaving, skórování, agregace profilu) jsou nad daty tohoto rozsahu (116 klastrů, 399 pocitů, řádově tisíce položek) výkonnostně zanedbatelné — běží ve zlomku milisekundy i na mobilu. Jediné reálné místo k pozdější optimalizaci je velikost staženého JSON obsahu z GitHub Pages; až obsahu výrazně přibude, zvážit rozsekání na menší soubory s lazy-loadingem nebo cachování. Není to problém MVP.

---

## Stav projektu

**Struktura dat je finální. Obsah se plní postupně — nic není obsahově hotové, ale strukturálně to sedí.**

| Oblast | Stav |
|--------|------|
| Datový model všech 16 obsahových souborů (+ generovaný `tag_groups.json`) | ✅ finální struktura |
| Klastry (116) + pocity (399) | ✅ kompletní mapa s ID a schématy |
| Technické ověření v Miowebu | ✅ hotovo (duben 2026) |
| Frontend — obal + registr sekcí | ✅ funkční, 8 dlaždic + menu z jednoho registru |
| Frontend — všechny sekce | ✅ živé v `cesta.html` nad všemi 18 JSONy (12. 9. 2026, doplňováno do 25. 11. 2026): Moje cesta, Cvičení s detailem k SPEC, Přerámování se třemi branami, oblíbené per sekce, proud karet s pamětí viděného |
| Spuštění na mobilu | ✅ PWA přes GitHub Pages (červenec 2026) |
| Design systém (light/dark, Fraunces, tóny sekcí) | ✅ nasazený 17. 7. 2026, základ odladěný; tóny přerozdělené 12. 9. 2026 |
| Vizuál — barvy | 🔄 z handoffu, čeká „overhaul do veselejší atmosféry" |
| Vizuál — karty proudu | 🔄 funkční, čekají na design pass (písmo, plocha, tón) |
| Triplet přerámování | ✅ kompletní 116/116 klastrů (5239 R / 3911 Q / 3740 A), appka ukazuje top 15 / 8 / 7 |
| Strachy, situace, bolístky | ✅ nasazené v datech i appce, zrevidované Bobem 12. 11. 2026 |
| Ostatní obsah (články 112, cvičení 71, oddíly 11, inspirace 202, otázky 196, krizovka 12, tělo 31) | ✅ nasazený; cvičení, oddíly, otázky a inspirace zrevidované Bobem 11/2026, články = kopie z blogu |
| Ostrá appka V1 na `app.stestinaproti.cz` (přihlášení e-mailem a kódem, Kurz, Program Zklidnění úzkosti, Balíčky karet, předplatné, verze zdarma) | ✅ nasazená 12/2026 z téhož `cesta.html`, vše za `window.MC_LOGIN`; GitHub Pages beze změny. Popis v CLAUDE.md („Jediná verze appky“) |
| Embed kompletní verze do Miowebu | ❌ při spuštění se ruší, nahrazuje ho `app.stestinaproti.cz` |
| Provizorní admin (škrtání v appce) | ✅ nasazený 12. 9. 2026 |
| Admin nástroj | ✅ běží lokálně (`local/admin/`, soukromé), 26. 12. 2026 |

---

## Poznámky k obsahu

Nevyřízené úkoly, nápady a otevřená rozhodnutí **nejsou tady — jsou v `local/TODO-napadnik.md`** (soukromé, mimo veřejné repo).
Tenhle dokument popisuje, jak věci jsou; `local/TODO-napadnik.md`, co se má stát.

### Stav pročištění obsahu (18. 7. 2026)

crisis, body (původních 5), exercises i articles jsou **pročištěné a naformátované** — slouží jako etalon pro prompty v `local/_prompty/`. Duplicitní názvy pryč, cvičení má bloky `##`, tělo pevný skelet 7 bloků, telefonní čísla v krizovce v `**bold**` (renderer je obarví tónem). Formátovací pravidla jednotlivých sekcí drží ty prompty, ne tento dokument.

### Odrážkové pravidlo (Bobovo, odvozené z krizovky)

Popis a vysvětlení = souvislý text. Akce, výčty a příznaky = odrážky. Úvodní věta bloku = bez odrážky (končí dvojtečkou, ať za ní fragmenty gramaticky sednou). Dovětek na konci = bez odrážky, kurzívou. Kontakty = bez odrážek, číslo na samostatném řádku. Odrážky jednoúrovňové, marker `*`, bez koncových teček.

### Hlas obsahu

Appka uživateli **vyká** (UI, perexy, placeholdery). Obsah cvičení a těla je v **„my"** — společná cesta, nepřikazujeme. Deník je v **ich-formě** („Jak jsem se cítil/a?"). Články stojí mimo: autorská řeč, kombinace vykání a „my" je tam **záměrná**.

---

## Soubory

```
cesta/
├── index.html               rozcestník na GitHub Pages
├── cesta.html     ★ aplikace — jediný živý HTML soubor
├── manifest.json            PWA (spuštění z plochy mobilu)
├── sw.js                    service worker — offline režim (precache obalu i dat)
├── data/                    24 JSONů (16 obsahových + tag_groups, contacts, course, paths, decks, deck_cards, releases, personal)
├── assets/                  ikony
├── README.md                tento dokument — jak věci JSOU
├── CLAUDE.md                pracovní brífink pro Claude Code
└── local/                   osobní podklady a rozpracovaná data (mimo hlavní repo; vlastní
                             git → soukromé haryzek/cesta-local, od 22. 10. 2026)
    ├── TODO-napadnik.md     úkoly, nápady, strategie (mapa složky: local/README.md)
    ├── data_wip/            zdrojáky obsahu před nasazením do data/ (+ tagy.json)
    ├── app/                 ostrá appka V1 (build, vrátný, nástroje)
    ├── kurz/, program/      zdroje katalogu kurzu a programu + buildy do data/
    ├── _prompty/            prompty pro generování obsahu
    ├── kontrola/            odborné kontroly a přehledy
    ├── tests/               headless testy appky
    ├── poznamky/            poznámky, konkurence, podklady
    ├── archiv/              všechno překonané (prototypy vč. cesta_admin.html, design, …)
    └── .backups/            ruční snapshoty
```

Dělení jde podle toho, kdo soubor mění: do `data/` se sahá při plnění obsahu, do `assets/` skoro nikdy. `manifest.json` je konfigurace aplikace, ne obsah — proto zůstává v kořeni, kde ho čekají prohlížeče. `tagy.json` je autorský nástroj, ne obsah — proto od 19. 11. 2026 leží v `local/data_wip/`.

**`cesta_admin.html` je v `local/archiv/prototypy/`**, ne v kořeni. Je zastaralý a rozešel se s datovým modelem, takže by vedle živých souborů jen mátl; k přestavbě od nuly (viz `local/TODO-napadnik.md`).

### Jediný HTML soubor aplikace

Veškerá práce jde do **`cesta.html`** — je to jediná živá verze.

Dřív existoval ještě `cesta_prototyp.html`, samostatně vzniklý starší obal pro Mioweb (živé jen Přerámování + Oblíbené, `MC_BASE` na absolutní Pages URL). Byl to fakticky mrtvá větev, design ani obsah se do něj nepromítaly. **Smazán 14. 8. 2026** — zůstává v historii gitu, kdyby bylo potřeba se k němu vrátit.

Aplikace stojí na **registru sekcí** — jeden `SECTIONS = [...]` řídí úvodní dlaždice, hamburger menu i router. Nová sekce znamená doplnit renderer, obalem se nehýbe.

### Spuštění

**Lokálně:** `python -m http.server 8777` v kořeni → `http://localhost:8777/cesta.html`. Otevření souboru z disku nefunguje (fetch potřebuje HTTP).

**Headless testy:** `local/tests/` (soukromé repo, do 19. 11. 2026 `_scratch/tests/`) — jsdom načte `cesta.html`, `fetch` čte z `data/`, testy klikají přes `window.MC.*` a kontrolují DOM. `node test.js` atd., viz README tam. Nemá layout — swipe a výšky ověří jen mobil.

**Na mobilu:** `https://haryzek.github.io/cesta/` → „Moje cesta" → v Chrome „Přidat na plochu". HTML i JSONy jedou přes service worker network-first, takže po pushi stačí appku zavřít a znovu otevřít; bez signálu jede z cache (viz „Offline režim“).

Aplikace je **HTML fragment** (bez `<html>`/`<head>`) kvůli vkládání do Miowebu. Meta tagy pro mobil jsou nahoře v souboru — WordPress je ignoruje. Barva pozadí visí na `#mc-root`; při samostatném běhu se `body` obarvuje přes `body:has(> #mc-root)`, což se uvnitř Miowebu (kde je `#mc-root` zanořený ve WP divech) nechytí a pozadí stránky zůstane WordPressu.


## Poznámky frontend

### Řazení cvičení

`sort_order` udává pořadí cvičení **v rámci jeho oddílu**, počítáno od 1.
Není unikátní napříč souborem — v každém oddílu začíná znovu jedničkou.

Seznam cvičení uvnitř jednoho oddílu se proto řadí podle `sort_order`.

Seznamy, které míchají cvičení z různých oddílů (filtr podle tagů, výsledky
hledání, oblíbené), se podle `sort_order` řadit nedají — dostaly by se vedle
sebe samé jedničky. Tam se řadí podle `id`, které odpovídá pořadí cvičení
v cvičebnici a je unikátní.

Z toho plyne pravidlo pro nový obsah: **`id` nese globální pořadí, `sort_order`
pořadí v oddílu.** Cvičení přidané mimo cvičebnici dostane nejbližší volné `id`
(ex_0072 a dál) a `sort_order` podle toho, kam v oddílu patří — ostatní cvičení
v tom oddílu se přečíslují, cvičení v ostatních oddílech se nedotknou.