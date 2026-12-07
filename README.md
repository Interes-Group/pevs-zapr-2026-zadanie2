# PEVŠ ZAPR 2026 – Semestrálny projekt 2

# 🛰️ ČIERNA SKRINKA – Vyšetrovanie misie Vega-7

![C17](https://img.shields.io/badge/language-C17-blue)
![Termín odovzdania](https://img.shields.io/badge/termin-31.12.2026-red)

*English version of the assignment: [README-EN.md](README-EN.md)*

## Príbeh

Pamätáte si riadiace stredisko z prvého projektu? Váš simulátor pomohol naplánovať zásoby pre loď **Vega-7** a misia
odštartovala. Niekoľko týždňov všetko vyzeralo dobre, potom však loď prestala odpovedať.

Záchranná výprava našla **čiernu skrinku** lode. Je to palubný zapisovač, ktorý na konci každého dňa uložil počet členov
posádky, zostávajúce zásoby jedla a kyslíka, teplotu v kabíne a hlásenú udalosť. Časť záznamu sa pri havárii poškodila.

Riadiace stredisko vás menuje do **vyšetrovacej komisie**. Vašou úlohou je napísať program, ktorý záznam načíta,
skontroluje jeho integritu, porovná ho s modelom spotreby z prvého projektu a odhalí, kde sa stalo niečo, čo sa stať
nemalo. Čísla nikdy neklamú. Ak loď spotrebovala viac, než mala, niekde je príčina.

K zadaniu sú priložené tri záznamy z čiernej skrinky:

| Súbor                   | Popis                                                                                          |
|-------------------------|------------------------------------------------------------------------------------------------|
| `data/vega7_training.csv` | Krátky cvičný záznam z testovacieho letu. Všetko je v poriadku a hodí sa na prvé pokusy.       |
| `data/vega7_leak.csv`   | Záznam z misie, ktorá sa skončila predčasne. Čo sa stalo s kyslíkom?                           |
| `data/vega7_mystery.csv` | Dlhý a čiastočne poškodený záznam ostrej misie. Skrýva záhadu, ktorú má odhaliť váš program.   |

## Cieľ zadania

Cieľom zadania je implementovať konzolovú aplikáciu (CLI – command line interface) v jazyku C, ktorá:

- načíta záznam čiernej skrinky zo **súboru CSV**, ktorého počet riadkov vopred nepoznáte,
- uloží platné záznamy do **dynamicky alokovaných polí**, ktoré počas načítania rastú,
- rozpozná a nahlási **poškodené riadky**,
- vyhľadá **anomálie** v spotrebe zásob a v teplote,
- umožní vyšetrovateľovi skúmať záznam **interaktívnymi príkazmi** počas behu programu,
- pri ukončení vždy uloží **záverečnú správu** do **súboru**.

Zadanie precvičuje najmä látku cvičení 1 až 7: riadenie toku, cykly, funkcie, pointre a polia, prácu so súbormi a
dynamickú alokáciu pamäte.

Príklad spustenia:

```bash
./bin/blackbox --help
```

## Formát záznamu čiernej skrinky

Záznam je textový súbor CSV. Hodnoty v riadku sú oddelené čiarkou. Prvý riadok je vždy hlavička:

```text
day,crew,food,oxygen,temperature,event
```

Každý ďalší riadok popisuje stav lode **na konci jedného dňa**:

| Stĺpec        | Význam                                       | Platná hodnota                                  |
|---------------|----------------------------------------------|-------------------------------------------------|
| `day`         | Číslo dňa misie.                             | Celé číslo od `0` po `1000000`, väčšie ako v predošlom platnom zázname. |
| `crew`        | Počet členov posádky evidovaných v ten deň.  | Celé číslo od `1` po `100`.                     |
| `food`        | Zostávajúca zásoba jedla.                    | Celé číslo od `0` po `1000000`.                 |
| `oxygen`      | Zostávajúca zásoba kyslíka.                  | Celé číslo od `0` po `1000000`.                 |
| `temperature` | Teplota v kabíne v °C.                       | Desatinné číslo od `-100` po `100`, napr. `21.5`. |
| `event`       | Udalosť hlásená palubným systémom.           | Jedna z hodnôt `START`, `OK`, `STORM`, `RESUPPLY`. |

Význam udalostí:

- `START` – počiatočný stav misie (zvyčajne deň `0`),
- `OK` – bežný deň,
- `STORM` – v daný deň nastala slnečná búrka,
- `RESUPPLY` – v daný deň pristála zásobovacia loď, ktorá doplnila zásoby a mohla zmeniť počet členov posádky.

Ukážka začiatku súboru:

```text
day,crew,food,oxygen,temperature,event
0,3,45,90,21.0,START
1,3,42,84,21.2,OK
2,3,39,78,21.5,OK
3,3,36,72,21.3,OK
4,3,33,60,22.4,STORM
```

### Poškodené riadky

Riadok je **poškodený**, ak platí aspoň jedno z nasledujúcich:

- nemá presne 6 hodnôt (to platí aj pre prázdny riadok uprostred súboru),
- niektorá číselná hodnota nie je zapísaná v povolenom tvare (pozri nižšie), napr. `1x7` alebo prázdna hodnota,
- niektorá hodnota je mimo platného rozsahu z tabuľky vyššie,
- udalosť nie je jedna zo štyroch povolených hodnôt,
- číslo dňa nie je väčšie ako číslo dňa v predošlom **platnom** zázname (napr. duplicitný deň).

Poškodený riadok sa do analýzy nezahrnie. Program si zapamätá jeho **číslo riadku v súbore** (hlavička je riadok 1) a
uvedie ho v správe o integrite. Poškodený riadok nie je chybou programu, je to bežná súčasť vyšetrovania.

Povolený tvar čísel v zázname:

- **Celé čísla** (`day`, `crew`, `food`, `oxygen`) sa skladajú **iba z číslic** `0`–`9`. Nesmú obsahovať medzery,
  znamienko (`+`, `-`) ani iné znaky.
- **Teplota** má tvar: voliteľné znamienko `-`, aspoň jedna číslica a voliteľne bodka, za ktorou nasleduje **práve
  jedna** číslica. Platné sú napr. `21`, `21.5`, `-3.5`. Neplatné sú napr. ` 21.5` (medzera), `+21.5`, `21.`, `.5`,
  `21.55`, `2.15e1`, `nan` alebo `inf`.

Program musí správne spracovať súbory s koncami riadkov `\n` (Linux, macOS) aj `\r\n` (Windows). Môžete predpokladať,
že žiadny riadok nemá viac ako 255 znakov. Prázdne riadky na konci súboru ignorujte; nepočítajú sa ani medzi
riadky so záznamami. Prázdny riadok, za ktorým v súbore ešte nasleduje neprázdny riadok, je poškodený riadok.

## Model spotreby a pravidlá analýzy

Program porovnáva záznam s modelom spotreby z prvého projektu:

- Každý člen posádky spotrebuje **1 jednotku jedla za deň**.
- Každý člen posádky spotrebuje **2 jednotky kyslíka za bežný deň** a **4 jednotky kyslíka v deň slnečnej búrky**
  (`STORM`).

Analýza prechádza platné záznamy v poradí, v akom sú v súbore. Pre každý záznam vykoná kontroly v tomto poradí:

1. **Kontrola teploty** – ak je teplota nižšia ako dolná hranica alebo vyššia ako horná hranica (predvolene `18.0` až
   `26.0` °C), vznikne anomália `TEMPERATURE`. Táto kontrola sa robí pre každý platný záznam vrátane prvého.
2. **Kontrola nadväznosti** – prvý platný záznam sa s ničím neporovnáva a ďalšie kontroly sa preň nerobia. Ak deň
   záznamu nenasleduje hneď po dni predošlého platného záznamu, vznikne anomália `GAP` (chýbajúce dni) a **kontrola
   spotreby sa pre tento záznam nevykoná**.
3. **Kontrola spotreby** – nevykonáva sa pre deň s udalosťou `RESUPPLY`, pretože vtedy sa zásoby dopĺňajú. Pre ostatné
   dni program vypočíta:

```text
skutočná spotreba     = zásoba v predošlom zázname − zásoba v aktuálnom zázname
očakávaná spotreba    = podľa modelu, pre počet posádky a udalosť AKTUÁLNEHO záznamu
odchýlka              = skutočná spotreba − očakávaná spotreba
```

Odchýlka sa počíta zvlášť pre jedlo a zvlášť pre kyslík. Ak je absolútna hodnota **aspoň jednej** z odchýlok väčšia
ako tolerancia (predvolene `0`), vznikne jedna anomália spotreby. Jej typ určí program podľa odchýlok jedla `dF` a
kyslíka `dO`:

| Typ           | Podmienka                                                                                   | Význam                                   |
|---------------|---------------------------------------------------------------------------------------------|------------------------------------------|
| `STOWAWAY`    | `dF > 0` a `dO == dF × 2` (v deň `STORM`: `dO == dF × 4`)                                   | Na palube je `dF` neevidovaných osôb.    |
| `OXYGEN_LEAK` | `dO > 0` a `dF == 0`                                                                        | Kyslík uniká.                            |
| `FOOD_LOSS`   | `dF > 0` a `dO == 0`                                                                        | Jedlo mizne.                             |
| `MISMATCH`    | žiadna z predošlých podmienok                                                               | Iná nezrovnalosť (napr. záporná odchýlka). |

Podmienky sa vyhodnocujú zhora nadol a platí prvá, ktorá je splnená.

> Príklad: posádka 4, bežný deň, jedlo kleslo zo 104 na 100 a kyslík zo 180 na 171. Očakávaná spotreba je 4 jedla
> a 8 kyslíka, skutočná 4 a 9. Odchýlky sú `dF = 0`, `dO = +1`, takže ide o anomáliu `OXYGEN_LEAK`.

Názvy typov anomálií (`TEMPERATURE`, `GAP`, `STOWAWAY`, `OXYGEN_LEAK`, `FOOD_LOSS`, `MISMATCH`) sa vo výstupe
vypisujú presne takto. Presný tvar všetkých povinných riadkov výstupu popisuje časť [Formát výstupu](#formát-výstupu).

## Funkcionalita

Program musí:

1. Spracovať pomenované argumenty programu.
2. Overiť, či sú zadané všetky povinné argumenty a či majú platné hodnoty.
3. Načítať súbor so záznamom do dynamicky alokovaných polí bez obmedzenia počtu riadkov.
4. Rozpoznať poškodené riadky a zapamätať si ich čísla.
5. Vyhľadať anomálie podľa pravidiel uvedených vyššie.
6. Spracúvať príkazy vyšetrovateľa až do príkazu `quit` alebo konca vstupu.
7. Pri ukončení vždy zapísať záverečnú správu do textového súboru.
8. Pred ukončením uvoľniť všetku alokovanú pamäť a zatvoriť všetky otvorené súbory.
9. Zrozumiteľne informovať používateľa o nesprávnych argumentoch, chybách súborov a neplatných príkazoch.

## Vstupy a argumenty

Argumenty možno uviesť v ľubovoľnom poradí. Za každým argumentom musí nasledovať jeho hodnota.

### Povinné argumenty

| Argument          | Popis                                     | Platné hodnoty            |
|-------------------|-------------------------------------------|---------------------------|
| `--input SUBOR`   | Cesta k súboru so záznamom čiernej skrinky. | Cesta k existujúcemu súboru. |

### Voliteľné argumenty

| Argument             | Popis                                                                                                     | Platné hodnoty a predvolená hodnota                    |
|----------------------|-----------------------------------------------------------------------------------------------------------|--------------------------------------------------------|
| `--report SUBOR`     | Súbor, do ktorého program pri ukončení zapíše záverečnú správu. Existujúci súbor sa prepíše.              | Cesta k súboru. Predvolene `report.txt`.               |
| `--tolerance N`      | Najväčšia odchýlka spotreby, ktorá sa ešte nepovažuje za anomáliu.                                        | Celé číslo od `0` po `1000`. Predvolene `0`.           |
| `--temp-min X`       | Dolná hranica povolenej teploty v °C.                                                                     | Desatinné číslo od `-100` po `100`. Predvolene `18.0`. |
| `--temp-max X`       | Horná hranica povolenej teploty v °C.                                                                     | Desatinné číslo od `-100` po `100`. Predvolene `26.0`. |

Hodnota `--temp-min` musí byť menšia ako hodnota `--temp-max`, inak ide o chybu argumentov.

### Pomocný argument

| Argument | Popis                                                                                                            |
|----------|------------------------------------------------------------------------------------------------------------------|
| `--help` | Vypíše nápovedu s popisom programu, argumentov, interaktívnych príkazov a ich použitia. Nápoveda musí obsahovať slovo `Help`. |

### Príklady spustenia

Zobrazenie nápovedy:

```bash
./bin/blackbox --help
```

Vyšetrovanie záznamu (správa sa pri ukončení zapíše do `report.txt`):

```bash
./bin/blackbox --input data/vega7_leak.csv
```

Vlastný súbor pre správu, tolerancia a teplotný rozsah:

```bash
./bin/blackbox --input data/vega7_mystery.csv --report mystery_report.txt --tolerance 1 --temp-min 17.5 --temp-max 27
```

## Formát výstupu

Výstup programu kontrolujú automatizované testy, ktoré spúšťajú program v termináli a vyhľadávajú na obrazovke
konkrétne riadky. Preto pre výstup platia tieto pravidlá:

- Celý výstup programu (nápoveda, správy, upozornenia aj chyby) je **v angličtine** a obsahuje iba znaky ASCII.
- Riadky, ktoré zadanie uvádza ako **povinné**, musia mať **presne** uvedený tvar: rovnaké slová, veľké a malé
  písmená, dvojbodky a medzery (jedna medzera medzi slovami). Každý povinný riadok je samostatný riadok výstupu.
- Okrem povinných riadkov môže program vypisovať aj ďalší text, napríklad nadpisy alebo oddeľovače. Takýto text však
  nesmie byť na tom istom riadku ako povinný riadok.
- Žiadny riadok výstupu nesmie byť dlhší ako **80 znakov**.
- Chybové hlásenia začínajú slovom `Error:` a upozornenia v interaktívnom režime slovom `Warning:`. Za nimi nasleduje
  zrozumiteľný popis problému vlastnými slovami (v angličtine).

V šablónach nižšie sú hodnoty, ktoré dosadí program, zapísané veľkými písmenami v zátvorkách `<...>`. Desatinné čísla
sa vypisujú s bodkou, teplota na **jedno** desatinné miesto, priemery na **dve** desatinné miesta. Odchýlky sa
vypisujú vždy so znamienkom (`+0`, `+3`, `-2`).

## Interaktívny režim

Po spustení program načíta súbor a vypíše prvú časť záverečnej správy, teda hlavičku a
integritu záznamu (pozri nižšie). Potom opakovane vypisuje výzvu (prompt) presne v tvare `blackbox> ` (s medzerou na
konci, bez nového riadku) a načíta jeden príkaz zo štandardného vstupu.

| Príkaz                | Povinný výstup                                                                                                   |
|-----------------------|------------------------------------------------------------------------------------------------------------------|
| `help`                | Zoznam príkazov. Musí obsahovať slovo `Help`.                                                                    |
| `info`                | Časť správy *Hlavička a integrita záznamu*.                                                                      |
| `day <N>`             | Riadok záznamu dňa `N` (šablóna nižšie). Ak záznam neexistuje, upozornenie.                                      |
| `range <A> <B>`       | Riadky záznamov všetkých dní od `A` po `B` vrátane, vzostupne. Ak `A > B` alebo v rozsahu nie je žiadny záznam, upozornenie. |
| `stats <QUANTITY>`    | Riadok štatistiky (šablóna nižšie). Veličina je `food`, `oxygen` alebo `temperature`.                            |
| `anomalies`           | Časť správy *Anomálie*.                                                                                          |
| `verdict`             | Časť správy *Záver vyšetrovania*.                                                                                |
| `quit`                | Zapíše záverečnú správu do súboru, vypíše `Report saved: <FILE>` a `Investigation finished` a skončí s kódom `0`. |

Šablóna riadku záznamu (príkazy `day` a `range`):

```text
DAY <DAY> crew <CREW> food <FOOD> oxygen <OXYGEN> temperature <TEMPERATURE> <EVENT>
```

Šablóna riadku štatistiky (príkaz `stats`):

```text
<QUANTITY> min <MIN> day <MIN_DAY> max <MAX> day <MAX_DAY> average <AVERAGE>
```

Pravidlá:

- Štatistika sa počíta zo všetkých platných záznamov. Ak sa minimum alebo maximum vyskytuje vo viacerých dňoch,
  vypíše sa **prvý** taký deň. Pri teplote sa minimum a maximum vypisujú na jedno desatinné miesto, pri jedle a kyslíku
  ako celé čísla.
- Pri neznámom príkaze alebo chybnom parametri (napr. `day abc`, `stats pressure`, `range 5`) program vypíše
  upozornenie a pokračuje ďalšou výzvou. Prázdny riadok sa ignoruje.
- Ak program pri čakaní na príkaz dostane koniec vstupu (EOF, v termináli `Ctrl+D`), správa sa rovnako ako po
  príkaze `quit`.
- Ak sa záverečnú správu pri ukončení nepodarí zapísať (súbor nemožno otvoriť na zápis), program vypíše chybu a skončí
  s návratovým kódom `2`.

### Ukážka interaktívneho vyšetrovania

Pre príkaz `./bin/blackbox --input data/vega7_leak.csv` (po výpise integrity záznamu):

```text
blackbox> day 15
DAY 15 crew 4 food 100 oxygen 171 temperature 21.3 OK
blackbox> range 8 10
DAY 8 crew 4 food 128 oxygen 236 temperature 21.7 OK
DAY 9 crew 4 food 124 oxygen 220 temperature 21.6 STORM
DAY 10 crew 4 food 120 oxygen 212 temperature 21.4 OK
blackbox> stats temperature
temperature min 16.9 day 26 max 21.7 day 1 average 20.44
blackbox> stats oxygen
oxygen min 6 day 26 max 300 day 0 average 177.19
blackbox> stats pressure
Warning: unknown quantity "pressure", use food, oxygen or temperature
blackbox> day 99
Warning: no record for day 99
blackbox> quit
Report saved: report.txt
Investigation finished
```

## Záverečná správa

Záverečnú správu program pri ukončení (príkaz `quit` alebo koniec vstupu) vždy zapíše do súboru zadaného argumentom
`--report`, predvolene `report.txt`. Správa má tri časti, ktoré idú za sebou v tomto poradí. Každú časť vie program
vypísať aj na obrazovku príkazmi `info`, `anomalies` a `verdict`; povinné riadky na obrazovke a v súbore sú rovnaké. Povinné riadky v rámci časti idú tiež v uvedenom poradí.

### 1. Hlavička a integrita záznamu

```text
File: <PATH>
Tolerance: <TOLERANCE>
Temperature range: <TEMP_MIN> to <TEMP_MAX>
Record lines: <COUNT>
Valid records: <COUNT>
Corrupted lines: <COUNT>
Corrupted line: <LINE_NUMBER>
Day range: <FIRST_DAY>-<LAST_DAY>
```

- `<PATH>` je hodnota argumentu `--input` presne tak, ako bola zadaná.
- `Record lines` sú všetky riadky okrem hlavičky a prázdnych riadkov na konci súboru.
- Riadok `Corrupted line: ...` sa vypíše pre **každý** poškodený riadok zvlášť, vzostupne. Ak poškodené riadky nie
  sú, nevypíše sa ani raz.

### 2. Anomálie

Každá anomália je na samostatnom riadku, v poradí podľa analýzy:

```text
DAY <DAY> TEMPERATURE <TEMPERATURE>
DAY <DAY> GAP <FIRST_MISSING_DAY>-<LAST_MISSING_DAY>
DAY <DAY> <TYPE> food <FOOD_DEVIATION> oxygen <OXYGEN_DEVIATION>
```

kde `<TYPE>` je `STOWAWAY`, `OXYGEN_LEAK`, `FOOD_LOSS` alebo `MISMATCH`. Ak sa nenašla žiadna anomália, vypíše sa
jediný riadok `No anomalies`.

### 3. Záver vyšetrovania

```text
Count TEMPERATURE: <COUNT>
Count GAP: <COUNT>
Count STOWAWAY: <COUNT>
Count OXYGEN_LEAK: <COUNT>
Count FOOD_LOSS: <COUNT>
Count MISMATCH: <COUNT>
First supply anomaly: <DAY or NONE>
Main cause: <TYPE or NONE>
Unexplained food loss: <SUM>
Unexplained oxygen loss: <SUM>
Last record: day <DAY> crew <CREW> food <FOOD> oxygen <OXYGEN>
Endurance: <DAYS>
CRITICAL: the crew has no supplies for another day
```

- **First supply anomaly** je deň prvej anomálie typu `STOWAWAY`, `OXYGEN_LEAK`, `FOOD_LOSS` alebo `MISMATCH`.
  Ak žiadna nie je, vypíše sa `NONE`.
- **Main cause** (hlavná príčina) je typ anomálie spotreby s najvyšším počtom výskytov. Pri rovnosti rozhoduje poradie
  `STOWAWAY`, `OXYGEN_LEAK`, `FOOD_LOSS`, `MISMATCH`. Ak anomálie spotreby nie sú, vypíše sa `NONE`.
- **Unexplained loss** (nevysvetlená strata) je súčet **kladných** odchýlok zo všetkých anomálií spotreby, zvlášť pre
  jedlo a kyslík.
- **Last record** je posledný platný záznam v súbore.
- **Endurance** (odhad výdrže) je počet celých dní, na ktoré by zásoby z posledného záznamu vystačili pri bežnej
  spotrebe:

```text
endurance = min( food / crew , oxygen / (2 * crew) )      (integer division)
```

- Posledný riadok `CRITICAL: ...` sa vypíše **iba** vtedy, keď je odhad výdrže `0`.

### Ukážka výstupu

Po spustení

```bash
./bin/blackbox --input data/vega7_training.csv
```

a príkaze `quit` môže súbor `report.txt` vyzerať takto (nadpisy a oddeľovače sú voliteľné):

```text
============ BLACK BOX =============
File: data/vega7_training.csv
Tolerance: 0
Temperature range: 18.0 to 26.0
------------------------------------
RECORD INTEGRITY
Record lines: 11
Valid records: 11
Corrupted lines: 0
Day range: 0-10
------------------------------------
ANOMALIES
No anomalies
------------------------------------
INVESTIGATION VERDICT
Count TEMPERATURE: 0
Count GAP: 0
Count STOWAWAY: 0
Count OXYGEN_LEAK: 0
Count FOOD_LOSS: 0
Count MISMATCH: 0
First supply anomaly: NONE
Main cause: NONE
Unexplained food loss: 0
Unexplained oxygen loss: 0
Last record: day 10 crew 3 food 15 oxygen 24
Endurance: 4
====================================
```

Pre súbor `data/vega7_leak.csv` vyzerá správa takto:

```text
============ BLACK BOX =============
File: data/vega7_leak.csv
Tolerance: 0
Temperature range: 18.0 to 26.0
------------------------------------
RECORD INTEGRITY
Record lines: 27
Valid records: 27
Corrupted lines: 0
Day range: 0-26
------------------------------------
ANOMALIES
DAY 15 OXYGEN_LEAK food +0 oxygen +1
DAY 16 OXYGEN_LEAK food +0 oxygen +2
DAY 17 OXYGEN_LEAK food +0 oxygen +3
DAY 18 OXYGEN_LEAK food +0 oxygen +4
DAY 19 OXYGEN_LEAK food +0 oxygen +5
DAY 20 OXYGEN_LEAK food +0 oxygen +6
DAY 21 OXYGEN_LEAK food +0 oxygen +7
DAY 22 OXYGEN_LEAK food +0 oxygen +8
DAY 23 OXYGEN_LEAK food +0 oxygen +9
DAY 24 TEMPERATURE 17.7
DAY 24 OXYGEN_LEAK food +0 oxygen +10
DAY 25 TEMPERATURE 17.3
DAY 25 OXYGEN_LEAK food +0 oxygen +11
DAY 26 TEMPERATURE 16.9
DAY 26 OXYGEN_LEAK food +0 oxygen +12
------------------------------------
INVESTIGATION VERDICT
Count TEMPERATURE: 3
Count GAP: 0
Count STOWAWAY: 0
Count OXYGEN_LEAK: 12
Count FOOD_LOSS: 0
Count MISMATCH: 0
First supply anomaly: 15
Main cause: OXYGEN_LEAK
Unexplained food loss: 0
Unexplained oxygen loss: 78
Last record: day 26 crew 4 food 56 oxygen 6
Endurance: 0
CRITICAL: the crew has no supplies for another day
====================================
```

## Chybové stavy a validácia

Program musí vypísať chybové hlásenie začínajúce slovom `Error:` a skončiť s návratovým kódom **1**, ak:

- chýba povinný argument `--input` alebo niektorý argument nemá hodnotu,
- argument obsahuje hodnotu, ktorá nie je číslo požadovaného typu,
- číselná hodnota je mimo povoleného rozsahu,
- `--temp-min` nie je menšie ako `--temp-max`,
- používateľ zadal neznámy argument alebo rovnaký argument viackrát.

Program musí vypísať chybové hlásenie začínajúce slovom `Error:` a skončiť s návratovým kódom **2**, ak:

- vstupný súbor neexistuje alebo ho nemožno otvoriť,
- prvý riadok súboru nie je očakávaná hlavička,
- súbor neobsahuje ani jeden platný záznam,
- zlyhá alokácia pamäte,
- súbor pre záverečnú správu nemožno pri ukončení otvoriť na zápis.

Pri chybe argumentov sa súbor vôbec neotvára. Ak je zadaný argument `--help`, program vypíše iba nápovedu a skončí s
kódom **0**, aj keď sú zadané ďalšie argumenty. Pri úspešnom behu program vracia **0**. Poškodené riadky ani nájdené
anomálie nie sú chybou programu, sú to platné výsledky vyšetrovania.

## Implementácia

Program implementujte v jazyku **C 17**. Musí sa dať skompilovať štandardným kompilátorom **GCC** bez platformovo
špecifických rozšírení a bez varovaní pri prepínačoch `-Wall -Wextra`.

### Práca s pamäťou

- Platné záznamy ukladajte do **dynamicky alokovaných polí** (`malloc`, `realloc`). Počet riadkov v súbore vopred
  nepoznáte, preto polia musia počas načítania rásť, napríklad zdvojnásobením kapacity pri jej naplnení.
- Statické polia s pevným maximálnym počtom záznamov (napr. `int food[10000]`) **nie sú povolené**. Testy môžu použiť
  súbor so stovkami tisíc záznamov.
- Výsledok každej alokácie kontrolujte. Pri `realloc` nestraťte pôvodný pointer, ak alokácia zlyhá.
- Pred ukončením programu uvoľnite všetku alokovanú pamäť pomocou `free`, a to aj pri chybovom ukončení.

- Štruktúry (`struct`) sa preberajú až na 8. cvičení, preto zadanie ich použitie nevyžaduje. Záznamy uložte do
  **paralelných polí** (jedno pole pre každý stĺpec, rovnaký index znamená rovnaký záznam). Udalosť odporúčame uložiť
  ako celé číslo, napríklad `0 = START`, `1 = OK` a podobne.
- **Nepoužívajte globálne premenné.** Polia deklarujte ako lokálne premenné vo funkcii `main` a do ďalších funkcií ich
  posielajte ako parametre.
- **Nápoveda – zmena poľa vo funkcii.** Ak má funkcia pole zväčšiť pomocou `realloc`, nestačí jej poslať samotný
  pointer `int *`. Funkcia by zmenila iba svoju lokálnu kópiu pointera a `main` by o novej adrese nevedel. Funkcii
  preto pošlite **adresu pointera**, teda parameter typu `int **`:

```c
int grow_int_array(int **array, int new_capacity) {
    int *tmp = realloc(*array, new_capacity * sizeof(int));
    if (tmp == NULL) {
        return 0;          /* pôvodné pole v *array ostáva platné */
    }
    *array = tmp;          /* zmení pointer v main */
    return 1;
}

/* v main: */
int *food = NULL;
int capacity = 0;
if (!grow_int_array(&food, 8)) { /* chyba alokácie */ }
capacity = 8;
food[0] = 45;              /* pole sa používa ako zvyčajne */
```

Rovnako, ak funkcia mení počet načítaných záznamov alebo kapacitu, dostane ich adresu (`int *count`,
`int *capacity`). Pre pole teplôt si pripravte obdobnú funkciu pre `double **`.
- **Nápoveda – anomálie.** Anomálie nemusíte ukladať do ďalších polí. Stačí ich pri každom výpise (príkazy
  `anomalies`, `verdict` aj zápis správy) znova prepočítať prechodom cez záznamy.

### Práca so súbormi

- Súbor čítajte po riadkoch (napr. `fgets`) a riadok rozdeľte na hodnoty (napr. `strtok`, `sscanf` alebo vlastnou
  funkciou). Pozor: `strtok` preskakuje prázdne hodnoty medzi dvoma čiarkami.
- Na prevod textu na číslo s kontrolou chýb použite `strtol` a `strtod` s kontrolou ukazovateľa `endptr`.
- Každý otvorený súbor zatvorte pomocou `fclose`.
- Tip: ak funkcia na výpis správy dostane parameter typu `FILE *`, môžete ju zavolať raz so `stdout` a raz s otvoreným
  súborom. Výstup na obrazovku aj do súboru tak bude zaručene rovnaký.

### Štruktúra kódu

Program rozdeľte do vlastných funkcií. Zdrojový kód musí obsahovať aspoň **8 vlastných funkcií vrátane funkcie `main`**.
Aspoň jedna funkcia musí vracať viac výsledkov pomocou **parametrov typu pointer** (napr. minimum, maximum a deň
minima pri príkaze `stats`). Odporúčané úlohy pre samostatné funkcie:

- výpis nápovedy,
- spracovanie a validácia argumentov,
- prevod a validácia jedného čísla z textu,
- spracovanie jedného riadku CSV,
- načítanie celého súboru a zväčšovanie polí,
- výpočet očakávanej spotreby a určenie typu anomálie,
- výpočet štatistík (min, max, priemer),
- spracovanie jedného interaktívneho príkazu,
- výpis záverečnej správy do `FILE *`,
- uvoľnenie pamäte.

Všetok zdrojový kód programu musí byť v súbore `src/main.c`. Súbory šablóny projektu potrebné na kompiláciu a testovanie
nemeňte, pokiaľ zadanie alebo vyučujúci výslovne neurčí inak. Súbory v priečinku `data/` nemeňte, testy s nimi rátajú.

Pri spracovaní argumentov sa môžete inšpirovať
článkom [Práca s argumentami programu v jazyku C](https://zapr.interes.group/guides/program_arguments/) na stránke
predmetu alebo vlastným riešením prvého projektu. Môžete použiť štandardné funkcie knižnice jazyka C.

Pri implementácii si môžete pomáhať AI nástrojmi pri diskusii, hľadaní chýb a testovaní. **Je však zakázané nechať AI
priamo vygenerovať vypracovanie alebo kopírovať väčšie časti riešenia z AI či internetu.** Odovzdaný kód musí byť
výsledkom vašej vlastnej práce a vedomostí.

### Kompilácia

Z koreňového priečinka projektu skompilujte program príkazom:

```bash
gcc -std=c17 -o bin/blackbox -Wall -Wextra src/main.c
```

Spustiteľný program bude v `bin/blackbox`.

## Testovanie

Funkčnosť riešenia bude overená automatizovanými testami napísanými v knižnici [tui-grade](https://github.com/tuplle/tui-grade), ktorá interne používa
knižnicu [tui-test](https://github.com/microsoft/tui-test). Testy spúšťajú program v emulátore terminálu, zadávajú mu
príkazy z klávesnice vrátane `Ctrl+D`, vyhľadávajú na obrazovke povinné riadky výstupu a kontrolujú návratový kód
programu aj obsah súboru so záverečnou správou. Okrem priložených súborov testy použijú aj ďalšie, vopred nezverejnené
záznamy. Zdrojový kód navyše prečíta vyučujúci a ohodnotí rozdelenie do funkcií, čitateľnosť a prácu s pamäťou.

Testy budú kontrolovať najmä:

- zobrazenie nápovedy,
- chýbajúce, neplatné, duplicitné a neznáme argumenty,
- chyby vstupného súboru (neexistujúci súbor, zlá hlavička, žiadny platný záznam),
- rozpoznanie poškodených riadkov a ich čísel, súbory s koncami riadkov `\r\n`,
- načítanie veľkého súboru,
- správne typy, dni a odchýlky anomálií vrátane tolerancie a teplotného rozsahu,
- obsah záverečnej správy, hlavnú príčinu, nevysvetlenú stratu a odhad výdrže,
- interaktívne príkazy, neplatné príkazy a koniec vstupu,
- obsah súboru so záverečnou správou, aj pri vlastnom názve súboru,
- návratové kódy programu pri úspechu a pri chybách.

Výstup musí byť deterministický: pri rovnakých argumentoch, súbore a príkazoch musí program vypísať rovnaký výsledok.
Po chybe argumentov alebo chybe vstupného súboru program nesmie čakať na vstup.

> 🕵️ **Čo sa stalo na Vega-7?** Keď váš program správne analyzuje súbor `data/vega7_mystery.csv`, jeho záver
> vyšetrovania odhalí, čo sa na palube naozaj dialo. Ak výsledok nedáva zmysel, chyba je pravdepodobne vo vašom kóde,
> nie v čiernej skrinke.

## Hodnotenie

Zadanie je hodnotené **20 bodmi**. Nefunkčný alebo neskompilovateľný program nemôže získať body za funkcionalitu.

| Oblasť                                                                |   Body |
|-----------------------------------------------------------------------|-------:|
| Kompilácia, štruktúra projektu a spustiteľnosť                        |      2 |
| Spracovanie argumentov, `--help` a validácia                          |      3 |
| Načítanie CSV, poškodené riadky a dynamická alokácia polí             |      4 |
| Analýza anomálií a záver vyšetrovania                                 |      4 |
| Interaktívne príkazy                                                  |      3 |
| Zápis správy do súboru                                                |      1 |
| Rozdelenie do funkcií, čitateľnosť, správa pamäte a komunikácia chýb  |      3 |
| **Spolu**                                                             | **20** |

Pri hodnotení sa bude prihliadať aj na:

- správne použitie pointerov a dynamickej pamäte (žiadne úniky pamäte, žiadny prístup mimo poľa),
- prácu so súbormi vrátane ošetrenia chýb,
- prácu s premennými, cyklami a riadením toku programu,
- správne použitie vlastných funkcií a ich parametrov,
- ošetrenie hraničných prípadov a neplatného vstupu,
- dodržanie špecifikácie a formátu výstupu.

## Získanie šablóny projektu

Zadanie je dostupné ako **GitHub template repository**. Na začiatku si vytvorte vlastnú kópiu pomocou funkcie GitHub
**Use this template**, prípadne si projekt stiahnite ako ZIP. Šablóna obsahuje aj priečinok `data/` so záznamami
čiernej skrinky.

**Zdieľanie kódu vypracovania medzi spolužiakmi je prísne zakázané.** Ak si vytvoríte kópiu cez **Use this template**,
nastavte viditeľnosť repozitára na **Private**. Verejný repozitár s vypracovaním sa považuje za zdieľanie kódu.

**Odkaz na template
repository:** [https://github.com/Interes-Group/pevs-zapr-2026-zadanie2](https://github.com/Interes-Group/pevs-zapr-2026-zadanie2)

Git môžete pri vypracovaní používať na priebežné ukladanie zmien, ale odovzdáva sa ZIP archív projektu podľa
nasledujúcej časti.

## Odovzdanie

Odovzdáva sa **celý projekt ako ZIP archív**, nie samostatný súbor `main.c`. Odovzdanie prebieha cez zadanie
(*Assignment*) v Microsoft Teams.

1. Skontrolujte, že projekt obsahuje všetky potrebné súbory zo šablóny, najmä `src/main.c`, priečinok `data/` a súbory
   potrebné na kompiláciu.
2. Zabaľte celý priečinok projektu do ZIP archívu. Odporúčaný názov:

   ```text
   priezvisko_meno_login_zapr2.zip
   ```

3. Prihláste sa do Microsoft Teams **školským účtom** a otvorte zadanie v tíme predmetu.
4. V časti svojej práce vyberte **+ Add work** (Pridať prácu) a priložte ZIP archív.
5. Stlačte **Turn in** (Odovzdať) a skontrolujte, že sa stav zadania zmenil na odovzdané.

Odovzdanie je individuálne: každý študent priloží svoj vlastný ZIP cez svoje konto. Súbor neodovzdávajte do
spoločného kanála ani do záložky Súbory tímu. Odovzdanie samotného zdrojového súboru sa nepovažuje za splnenie zadania.

**Termín odovzdania:** `31.12.2026 23:59`

V prípade otázok alebo technických problémov kontaktujte vyučujúceho cez komunikačné kanály predmetu.