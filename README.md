# Dvouvodičový vánoční LED řetěz v Home Assistantu (ESP32‑C3 + L298N + ESPHome)

Návod, jak z běžného dvouvodičového LED řetězu s vestavěným ovladačem efektů udělat světlo v Home Assistantu: zapnutí a vypnutí, plynulé stmívání, 8 programů a nastavitelná rychlost efektů. Původní ovladač, který si po výpadku proudu nepamatuje režim, se nahradí deskou ESP32‑C3 a H‑můstkem L298N.

> **English summary:** Replace the built‑in 8‑function controller of a two‑wire, anti‑parallel LED Christmas string with an ESP32‑C3, an L298N H‑bridge and ESPHome. You get a dimmable light, 8 effects and an effect‑speed slider in Home Assistant. Tested on one setup only: EMOS D4CW03 icicles (600 LEDs) on a 30 V DC EMOS supply. It should work with any two‑wire string whose LEDs are wired in two anti‑parallel halves and which runs on DC up to 35 V and under 2 A. See [Compatibility](#kompatibilita) for how to check your string. The guide itself is in Czech; the [ESPHome config](rampouchy.yaml) and the [wiring diagram](docs/schema.svg) are usable as they are.

![Schéma zapojení](docs/schema.svg)

## Obsah

- [Co to umí](#co-to-umí)
- [Jak to funguje](#jak-to-funguje)
- [Kompatibilita](#kompatibilita)
- [Co budeš potřebovat](#co-budeš-potřebovat)
- [Zapojení](#zapojení)
- [Postup krok za krokem](#postup-krok-za-krokem)
- [ESPHome](#esphome)
- [Home Assistant](#home-assistant)
- [Když něco nefunguje](#když-něco-nefunguje)
- [Více řetězů](#více-řetězů)
- [Soubory v repozitáři](#soubory-v-repozitáři)

## Co to umí

- **Světlo v Home Assistantu** se stmíváním a plynulým přechodem.
- **8 programů:** Svítí, Vlny, Pomalé střídání, Blikání, Dýchání, Třpyt, Rychlé střídání, Záblesky.
- **Rychlost efektů** posuvníkem od 0,2× do 3×.
- **Pamatuje si stav.** Po výpadku proudu se vrátí k poslednímu programu a rychlosti a světlo obnoví do posledního stavu.
- **Bez cloudu.** ESPHome komunikuje s Home Assistantem přímo v místní síti.

## Jak to funguje

Řetěz má dva vodiče a LED jsou v něm zapojené antiparalelně, ve dvou polovinách. Při jedné polaritě svítí polovina A, při opačné polovina B. Původní ovladač polaritu rychle střídá a tím vytváří efekty.

H‑můstek L298N umí polaritu přepínat stejně. ESP32 mu posílá dva PWM signály o frekvenci 1000 Hz, posunuté o půl periody. V první půlce periody může svítit jen polovina A, ve druhé jen polovina B. Poměrem obou pulzů se řídí jas každé poloviny zvlášť, a z toho vznikají efekty. Střída je omezená na 48 %, takže se pulzy nikdy nepřekryjí.

Původní adaptér s ovladačem se nepoužívá. Nedává stálé stejnosměrné napětí a po každém výpadku proudu naběhne do výchozího efektu. Celou sestavu napájí samostatný zdroj se stejnosměrným výstupem.

## Kompatibilita

### Vyzkoušeno

Návod je ověřený na jediné sestavě:

| Díl | Typ |
|---|---|
| Řetěz | EMOS D4CW03, rampouchy, 600 LED, teplá bílá, 2 vodiče, příkon 11 W podle štítku |
| Zdroj | EMOS napájecí zdroj pro spojovací řetězy Standard/Profi, 30 V DC, 12 W, IP44 |
| Řízení | ESP32‑C3‑DevKitM‑1, modul L298N, ESPHome s frameworkem esp‑idf |

### Mělo by fungovat

Zapojení nezávisí na značce. Fungovat by měl každý řetěz, který splní všechny tyto podmínky. Kromě sestavy výše to ale není ověřené.

| Podmínka | Proč |
|---|---|
| K řetězu vedou **2 vodiče** | Tři a více vodičů znamenají jiný způsob řízení. |
| LED jsou zapojené **antiparalelně ve dvou polovinách** | Při jedné polaritě svítí zhruba polovina LED, při opačné druhá polovina. |
| Napájení je **stejnosměrné, nejvýš 35 V** | Limit modulu L298N a měniče pro ESP. Nejméně asi 9 V kvůli měniči. |
| Odběr je **pod 2 A** | Limit jednoho kanálu L298N. |

Typicky jde o řetězy, závěsy, sítě a rampouchy s adaptérem do zásuvky, na kterém je tlačítko pro přepínání 8 funkcí, a s výstupem kolem 24–31 V. Stejným způsobem pracuje řada řetězů i jiných značek než EMOS.

**Jak si řetěz ověřit:** odpoj ho od ovladače a připoj přímo na stejnosměrný zdroj se správným napětím. Musí se rozsvítit přibližně polovina LED. Po prohození vodičů se musí rozsvítit druhá polovina. Podrobně v [kroku 4](#4-ověř-antiparalelní-zapojení-řetězu).

**Zdroj:** potřebuješ zdroj, který dává čisté stejnosměrné napětí shodné s napětím původního adaptéru a má dostatečný výkon. Původní adaptér s vestavěným ovladačem použít nejde. Na 24 V zdroji se řetěz určený pro 30 V nerozsvítí.

### Nefunguje

| Typ | Důvod |
|---|---|
| Řetězy se 3 a více vodiči | Mají samostatně vyvedené okruhy nebo datový vodič. |
| Adresovatelné LED (WS2811, WS2812 a podobné) | Řídí se datovým signálem, v ESPHome na to jsou jiné komponenty. |
| RGB a vícebarevné řetězy s vlastním řadičem | Jiné zapojení. |
| Řetězy, které svítí celé při jedné polaritě | Nejsou antiparalelní. Stačí na ně jeden MOSFET, H‑můstek je zbytečný. Patří sem i spojovací řetězy EMOS Standard a Profi bez ovladače. |
| EMOS Premium | Podle údajů prodejce pracuje s 80 V DC, což je nad limitem L298N i měniče. |
| Řetězy přímo na 230 V bez adaptéru | Nebezpečné napětí, tento návod pro ně neplatí. |
| Řetězy na baterie nebo USB (3–5 V) | L298N ztrácí asi 2 V a měnič potřebuje aspoň 9 V. Chtělo by to jiný můstek (například DRV8833) a jiné napájení ESP. Nevyzkoušeno. |

## Co budeš potřebovat

### Díly

| Díl | Poznámka |
|---|---|
| Zdroj se stejnosměrným výstupem | Stejné napětí jako původní adaptér, výkon s rezervou nad příkonem řetězu. V ověřené sestavě EMOS 30 V DC, 12 W. |
| ESP32‑C3‑DevKitM‑1 | Jiná deska ESP32 poslouží také, jen uprav `board` a čísla pinů. |
| Modul L298N | Používá se jen kanál A. |
| Step‑down měnič 9–40 V → USB 5 V | S pevným výstupem, nic se na něm nenastavuje. |
| Elektrolytický kondenzátor 100–220 µF, nejméně 50 V | Do napájecích svorek L298N. |
| Krabička IP65 | V ověřené sestavě 120 × 120 × 60 mm, je v ní dost místa. |
| 2× kabelová vývodka PG7 | |
| Dupont kabely F‑F | |
| Krátký micro‑USB kabel | Z měniče do ESP. |

### Nářadí

Multimetr, odizolovací kleště a štípačky, malý plochý šroubovák, vrtačka s vrtákem 12,5 mm (ideálně stupňovitým), smršťovací bužírky nebo izolepa, oboustranná pěnová páska nebo distanční sloupky.

## Zapojení

Schéma je nahoře, tady je totéž po jednotlivých spojích. Rozmístění dílů v krabičce ukazuje [interaktivní 3D model](docs/index.html) (soubor stáhni a otevři v prohlížeči).

| Odkud | Kam | Vodič |
|---|---|---|
| Zdroj **+** | L298N svorka `+12V` | kabel ze zdroje, vodič označený jako plus |
| Zdroj **−** | L298N svorka `GND` | kabel ze zdroje |
| L298N `+12V` | Step‑down `IN+` | krátký vodič, ve svorce společně se zdrojem |
| L298N `GND` | Step‑down `IN−` | krátký vodič, ve stejné svorce |
| Kondenzátor **+** (delší nožička) | L298N `+12V` | nožička přímo do svorky |
| Kondenzátor **−** (strana s pruhem) | L298N `GND` | nožička přímo do svorky |
| Step‑down USB | ESP32‑C3 micro‑USB | USB kabel |
| ESP32‑C3 `GND` | L298N `GND` | dupont, jeden konec ustřižený a odizolovaný |
| ESP32‑C3 `5V` | L298N `+5V` | dupont, jeden konec ustřižený a odizolovaný |
| ESP32‑C3 `GPIO4` | L298N `IN1` | dupont F‑F |
| ESP32‑C3 `GPIO5` | L298N `IN2` | dupont F‑F |
| L298N `OUT1` | Řetěz drát 1 | kabel řetězu |
| L298N `OUT2` | Řetěz drát 2 | kabel řetězu |

Na modulu L298N je potřeba **sundat jumper „5V‑EN“** a **nechat jumper ENA**.

## Postup krok za krokem

> [!WARNING]
> Všechno zapojuj a přepojuj jen se zdrojem vytaženým ze zásuvky. Zdroj ani původní adaptér nikdy neotvírej, uvnitř je 230 V. Pracuješ jen s nízkým stejnosměrným napětím na výstupu zdroje. Přestřižením kabelu přijdeš o záruku na řetěz. Všechno děláš na vlastní odpovědnost.

### 1. Vyzkoušej sadu s původním adaptérem

Než cokoli odstřihneš, nech řetěz aspoň pár hodin, ideálně den, svítit tak, jak přišel. Pokud je kus vadný, reklamuješ ho ještě se zárukou.

Původní adaptér s ovladačem se dál nepoužívá. Schovej ho jako zálohu.

### 2. Ověř nový zdroj

Zatím nic nestříhej, měří se přímo v konektoru na konci kabelu zdroje.

- Na štítku zdroje najdi řádek OUTPUT. Má tam být stejné napětí jako na původním adaptéru (u ověřené sestavy 30 nebo 31 V) a značka stejnosměrného proudu (⎓). Pokud je tam něco jiného, nepokračuj.
- Multimetr: černý hrot do COM, červený do zdířky pro napětí, volič na **V⎓, rozsah 200**.
- Zapoj zdroj do zásuvky a hroty přilož na oba kontakty konektoru. Hroty se nesmí dotknout navzájem.
- Zapiš si hodnotu. Naprázdno bývá o něco vyšší než na štítku. **Do 35 V je to v pořádku.** Pokud je víc, nepokračuj.
- Vytáhni zdroj, počkej 10 sekund a zapoj ho znovu. Napětí musí naběhnout samo, bez mačkání tlačítka. Pokud má zdroj časovač, nech ho vypnutý, jinak by po několika hodinách vypnul i ESP.

### 3. Přestřihni kabely a označ plus

- Zdroj vytáhni ze zásuvky.
- **Kabel řetězu** přestřihni mezi konektorem k adaptéru a první LED. Na straně řetězu nech aspoň 20 cm. Půlku s konektorem nech u původního adaptéru.
- **Kabel zdroje** přestřihni asi 10 cm před konektorem.
- Konce od zdroje i od řetězu odizoluj asi 7 mm a zkruť lanka.
- Roztáhni vodiče zdroje od sebe, zapoj zdroj a změř napětí znovu (V⎓, rozsah 200). Pokud multimetr ukazuje **kladné** číslo, je vodič pod červeným hrotem **plus**. Při čísle s minusem je plus pod černým hrotem. Plus si označ uzlíkem nebo kouskem pásky.
- Zdroj zase vytáhni ze zásuvky.

### 4. Ověř antiparalelní zapojení řetězu

- Přidrž (nezakrucuj natrvalo) **plus zdroje na drát 1** a **minus na drát 2** a zapoj zdroj. Měla by se rozsvítit **přibližně polovina** LED.
- Zdroj vytáhni, prohoď polaritu a zapoj znovu. Měla by se rozsvítit **druhá polovina**.

> [!IMPORTANT]
> Pokud se rozsvítí všechno při jedné polaritě a při druhé nic, nejde o antiparalelní zapojení a tento návod pro tvůj řetěz neplatí. Takový řetěz se řídí jedním MOSFETem.

### 5. Připrav modul L298N

- **Sundej jumper „5V‑EN“** (u třípólové svorkovnice, často označený „5V_EN“, vedle stabilizátoru 78M05). Bez něj se vnitřní stabilizátor nepřipojí k napájecímu napětí a svorka `+5V` slouží jako vstup.
- **Jumper ENA nech nasazený**, kanál A tím zůstane trvale povolený.
- Podívej se na velký kondenzátor na modulu. Pokud je na něm „25V“ a tvůj zdroj má víc, musíš ho vypájet. „35V“ pro 30 V zdroj projde, „50V“ a víc je ideální.

### 6. Nahraj do ESP32‑C3 ESPHome

Firmware nahraješ přes USB z počítače ještě před zapojením. Deska se v tu chvíli napájí jen z USB. Postup je v kapitole [ESPHome](#esphome).

### 7. Zapoj napájecí část (zatím bez ESP)

- Vodič zdroje označený **plus** do svorky L298N `+12V`, druhý vodič do svorky `GND`. Prohození by zničilo L298N i kondenzátor, polaritu si proto předem ověř podle kroku 3.
- Do stejných svorek přidej krátké vodiče k měniči (`+12V` → `IN+`, `GND` → `IN−`). Konce dvou vodičů pro jednu svorku spolu nejdřív zkruť.
- Kondenzátor dej nožičkami do stejných svorek: **delší nožička (+) do `+12V`**, **strana s pruhem (−) do `GND`**. Opačně zapojený elektrolyt se nafoukne nebo praskne.
- Zapoj zdroj do zásuvky a multimetrem (V⎓, rozsah 20) změř výstup měniče. Má být **5,0 až 5,3 V**. Nejsnáz se měří na ESP mezi piny `5V` a `GND` po připojení USB kabelu. Pokud má měnič displej, může ukazovat vstupní napětí, nespoléhej na něj. Pak zdroj zase vytáhni.

### 8. Zapoj ESP32‑C3 a výstupy

- `GPIO4` → `IN1` a `GPIO5` → `IN2`, oboje dupont F‑F.
- `GND` na ESP → svorka `GND` na L298N a `5V` na ESP → svorka `+5V` na L298N. U obou dupontů ustřihni jeden konec a odizoluj ho do svorky.
- `OUT1` → drát 1 a `OUT2` → drát 2 řetězu. Na pořadí nezáleží.
- USB kabel z měniče do ESP.
- Všechno ještě jednou zkontroluj podle [tabulky spojů](#zapojení).

### 9. První test

- Zapoj zdroj. ESP se během několika sekund připojí k Wi‑Fi a v Home Assistantu bude zařízení online.
- Vyber program **Svítí** a zapni světlo. Musí svítit **obě poloviny**.
- Projdi ostatní programy a vyzkoušej posuvník jasu a rychlosti.
- Nech řetěz svítit 15–20 minut na plný jas a sáhni na chladič L298N. Má být nanejvýš teplý. Zkontroluj i teplotu zdroje.
- Vytáhni zdroj ze zásuvky a zase ho zapoj. Sestava má sama naběhnout a připojit se.

### 10. Zabuduj do krabičky

- Do **spodní** stěny krabičky vyvrtej dva otvory 12,5 mm a zašroubuj vývodky PG7. Kabely vedené zespodu nepouštějí vodu dovnitř.
- Kabel od zdroje veď jednou vývodkou a kabel k řetězu druhou. Vývodky dotáhni tak, aby kabelem nešlo pohnout.
- Desky přilep oboustrannou pěnovou páskou nebo přišroubuj na distanční sloupky. **Nesmí se dotýkat**, spodky desek mají vývody.
- L298N dej na sloupky a jejich paty přilep ke dnu, do dna nevrtej. ESP polož vývody nahoru, dupont dutinky pak nasadíš shora.
- Anténu ESP (konec desky s klikatým spojem) otoč ke stěně, ne ke kovu nebo k chladiči L298N.
- Krabičku dej pod stříšku a kabely k ní veď **odkapovou smyčkou** (kabel nejdřív klesne pod krabičku a pak stoupá do vývodky). Zdroj s krytím IP44 chraň před přímým deštěm.

## ESPHome

Konfigurace je v souboru [`rampouchy.yaml`](rampouchy.yaml).

1. V Home Assistantu otevři **ESPHome Device Builder** → **New device** → název `rampouchy` → typ **ESP32‑C3**.
2. Průvodce vygeneruje YAML s klíči `api: encryption: key` a `ota: password`. Oba si zkopíruj do `secrets.yaml` v ESPHome Builderu pod jmény `api_key` a `ota_password`. Vzor je v [`secrets.yaml.example`](secrets.yaml.example).
3. Celý vygenerovaný YAML nahraď obsahem souboru `rampouchy.yaml`.
4. Klikni na **Install → Plug into this computer** a desku připoj micro‑USB kabelem k počítači. Funguje to v Chrome nebo Edge a jen přes HTTPS. Jinak zvol **Manual download** a soubor nahraj přes [web.esphome.io](https://web.esphome.io).
5. Po nahrání se v Home Assistantu objeví nové zařízení. Přidej ho.

Co lze v konfiguraci upravit:

| Nastavení | Kde | Poznámka |
|---|---|---|
| Piny | `output:` → `pin` | Výchozí GPIO4 a GPIO5. |
| Frekvence PWM | `frequency` u obou výstupů | Pokud LED na kameře telefonu blikají, zkus `2000Hz`. |
| Nejvyšší výkon | `max_power` u obou výstupů | Nejvýš 0,48, aby se pulzy nepřekryly. Nižší hodnota sníží jas i zahřívání. |
| Framework | `esp32:` → `framework` | Musí být `esp-idf`, s Arduinem `phase_angle` nefunguje. |

V Home Assistantu vzniknou tři entity: světlo `light.rampouchy`, výběr `select.rampouchy_program` a číslo `number.rampouchy_rychlost`. Skutečné názvy si ověř v nastavení zařízení.

## Home Assistant

Příklad automatizace je v souboru [`home-assistant/automations.yaml`](home-assistant/automations.yaml): čtvrt hodiny před západem slunce zapne řetěz s programem Vlny na 80 % a ve 23:00 ho plynule zhasne.

## Když něco nefunguje

| Příznak | Pravděpodobná příčina | Co udělat |
|---|---|---|
| Nesvítí nic, ESP je online | L298N nemá napájenou logiku | Zkontroluj vodič ESP `5V` → L298N `+5V` a nasazený jumper ENA. |
| Svítí jen jedna polovina | Chybí jeden signál | Zkontroluj `GPIO5` → `IN2` (nebo `GPIO4` → `IN1`) a v logu ESPHome hledej chybu u `ledc`. |
| Svítí, ale v programech nic nebliká | Program je „Svítí“, nebo je rychlost na minimu | Přepni program a posuň rychlost na 1. |
| Kompilace hlásí chybu u `phase_angle` | Framework Arduino | V `esp32:` musí být `framework: type: esp-idf`. |
| ESP se restartuje | Slabé napájení nebo vadný USB kabel | Vyměň USB kabel a změř, jestli měnič dává 5 V. |
| Na kameře telefonu LED blikají nebo mají pruhy | Nízká frekvence PWM | U obou výstupů nastav `frequency: 2000Hz`. |
| Světla po několika hodinách zhasnou a ESP je nedostupné | Na zdroji je zapnutý časovač | Vypni časovač na zdroji. Zapínání a vypínání má řídit Home Assistant. |
| Řetěz se na novém zdroji vůbec nerozsvítí | Zdroj má nižší napětí než původní adaptér | LED jsou v sérii a potřebují plné napětí. Použij zdroj se stejným napětím. |
| O něco tmavší než s původním adaptérem | L298N ztratí asi 2 V | To je normální. Menší ztrátu má například modul DRV8871. |
| L298N je horký | Zkrat nebo velký proud | Hned odpoj a zkontroluj, jestli se nedotýkají vodiče OUT1 a OUT2. |
| Zdroj je horký nebo vypíná | Zdroj je přetížený | Porovnej výkon zdroje s příkonem řetězu. Sniž `max_power`, nebo použij silnější zdroj. |

## Více řetězů

Tato část není vyzkoušená, jde o návrh.

- **Druhý řetěz stejného typu na volný kanál L298N.** Výstupy `OUT3` a `OUT4`, vstupy `IN3` a `IN4` na další dva piny ESP, jumper ENB nasazený. V YAML přibude druhá dvojice výstupů `ledc` a druhé světlo. Oba kanály sdílí jeden napájecí vstup, takže zdroj musí utáhnout součet příkonů obou řetězů.
- **Druhý řetěz s vlastním zdrojem.** Potřebuje druhý modul L298N. Stejné ESP, další dva piny. Mínusy obou zdrojů se spojí, plusy nikdy.
- **Řetězy se nepočítají podle počtu LED, ale podle wattů.** Zdroj 12 W s řetězem 11 W už další řetěz neutáhne.

## Soubory v repozitáři

| Soubor | Obsah |
|---|---|
| [`rampouchy.yaml`](rampouchy.yaml) | Konfigurace ESPHome. |
| [`secrets.yaml.example`](secrets.yaml.example) | Vzor pro `secrets.yaml`. |
| [`home-assistant/automations.yaml`](home-assistant/automations.yaml) | Příklad automatizace. |
| [`docs/schema.svg`](docs/schema.svg) | Schéma zapojení. |
| [`docs/index.html`](docs/index.html) | Návod jako samostatná stránka s interaktivním 3D modelem sestavy a odškrtáváním kroků. Knihovnu Three.js načítá z CDN. |

## Licence

[MIT](LICENSE). Návod používáš na vlastní odpovědnost.
