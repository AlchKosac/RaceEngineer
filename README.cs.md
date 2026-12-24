<p align="center">
  <img src="assets/banner-readme-1200x300-cs.png" alt="RaceEngineer" width="900">
</p>

[English](README.md) · **Čeština**

**RaceEngineer** je desktopová aplikace (Windows, macOS a Linux / Steam Deck), která zaznamenává telemetrii ze závodních her a ukáže vám, kde ztrácíte čas a co s tím.

<p align="center"><img src="assets/screenshots/corner-animation.webp" alt="Zatáčka přehraná ve 3D: vaše auto proti referenčnímu, s radou" width="800"></p>

## Co umí

- **Zatáčka po zatáčce** – vyberte zatáčku a uvidíte, jak jste ji projeli proti rychlejšímu kolu: kde brzdit, kolik rychlosti udržet, kdy zpátky na plyn a kolik času která chyba stojí. Průjezd si můžete přehrát ve 3D s oběma auty.
- **3D mapy tratí** – povrch, obrubníky, převýšení, krajina podle země, v noci osvětlení, vaše stopa a optimální stopa
- **Analýza kol** – grafy kanálů, porovnání více kol, sektory, nastavení vozu, pneumatiky
- **Průběh závodu** – pozice všech aut kolo po kole se zastávkami v boxech, penalizacemi, kolizemi a safety carem
- **Živý přehled** – karty jezdců, pořadí v závodě s rozestupy a pneumatikami, mapa trati s vlajkami, upozornění na havárie a incidenty
- **Plánovač závodní strategie** – okno pro zastávku, safety car, penalizace
- **Karty závodníků** – statistiky a osobní rekordy pro každého, kdo u vás jezdí
- rozhraní v angličtině (výchozí) a češtině; aplikace se sama aktualizuje z tady vydaných verzí

Všechno se ukládá u vás v počítači do databáze SQLite.

## Podporované hry

| Hra | Zdroj dat |
|---|---|
| **F1 25** (2026 Season Pack) | UDP telemetrie |
| **Forza Horizon 6** | Data Out (Xbox nebo PC); mapa světa a okruhy poznané podle startovní čáry |
| **Forza Horizon 5** | Data Out (Xbox nebo PC); mapa světa a okruhy poznané podle startovní čáry |
| **Assetto Corsa EVO** | sdílená paměť (Windows, hra na stejném PC) |
| **RaceRoom Racing Experience** | sdílená paměť (Windows, hra na stejném PC) |

## Snímky

Snímky jsou v angličtině, celé rozhraní je i česky.

**Analýza kola** – porovnání dvou kol a slovní rozbor, kde se ztratil čas.

<p align="center"><img src="assets/screenshots/analysis-lap.png" alt="Analýza kola s 3D mapou, grafy a rozborem" width="100%"></p>

**3D mapy tratí** – Abú Zabí ve dne a Las Vegas v noci.

<p align="center"><img src="assets/screenshots/map-3d-day.jpg" alt="3D mapa Abú Zabí" width="49%"> <img src="assets/screenshots/map-3d-night.jpg" alt="3D mapa Las Vegas v noci" width="49%"></p>

**Průběh závodu** – každá změna pozice, zastávka v boxech, kolize i safety car.

<p align="center"><img src="assets/screenshots/analysis-race.png" alt="Graf průběhu závodu s událostmi" width="100%"></p>

**Živý přehled** – každý modul se dá přesunout tažením za záhlaví.

<p align="center"><img src="assets/screenshots/live-driver.png" alt="Karta jezdce" width="46%"> <img src="assets/screenshots/live-map.png" alt="Živá mapa trati" width="52%"></p>
<p align="center"><img src="assets/screenshots/live-race-order.png" alt="Pořadí v závodě" width="49%"> <img src="assets/screenshots/live-yellow-flag.png" alt="Pořadí se žlutou vlajkou" width="49%"></p>

## Stažení

Balíčky jsou na stránce [Releases](../../releases): `RaceEngineer-win-x64.zip` (Windows), `RaceEngineer-linux-x64.zip` (Linux / Steam Deck) a `RaceEngineer-osx-arm64.zip` / `RaceEngineer-osx-x64.zip` (macOS, viz níže). Na Windows a Linuxu rozbalte **celou složku** a spusťte `RaceEngineer`. Ke každému balíčku je soubor `.sha256` pro ověření. Zdrojový kód není veřejný.

### macOS

Instalovat jde dvěma způsoby, vyberte si. Aplikace není podepsaná vývojářským certifikátem Applu.

**A. Terminál (jeden příkaz, bez varování).** Otevřete Terminál, vložte a potvrďte Enterem. Stáhne verzi pro váš Mac, ověří ji a nainstaluje do Aplikací:

```bash
curl -fsSL https://github.com/AlchKosac/RaceEngineer/releases/latest/download/install-macos.sh | bash
```

**B. Bez Terminálu.**

1. Stáhněte `RaceEngineer-osx-arm64.zip` (Apple Silicon) nebo `RaceEngineer-osx-x64.zip` (Intel) a rozbalte.
2. Přetáhněte `RaceEngineer.app` do **Aplikací** a otevřete. macOS to odmítne: klikněte na **Hotovo**, ne na Přesunout do koše.
3. Otevřete **Nastavení systému → Soukromí a zabezpečení**, sjeďte úplně dolů (část **Zabezpečení**), klikněte na **Přesto otevřít** a potvrďte heslem nebo Touch ID.

U obou způsobů klikněte na **Povolit** u dotazu na příchozí síťová připojení (hra posílá telemetrii po síti). Od verze 0.11.2 se aplikace na macOS aktualizuje sama (*Nápověda → Zkontrolovat aktualizace*), pokud běží ze složky Aplikace; starší verze je potřeba nainstalovat znovu stejným postupem.

## Nastavení hry (F1 25)

F1 25: ve hře Nastavení → Telemetrie → UDP telemetrie zapnout, IP `127.0.0.1`, port `20777`, formát UDP `2026`, 20 Hz. Běží-li hra na jiném zařízení, zadejte síťovou adresu počítače s RaceEngineerem.

## Jazyk a aktualizace

V *Soubor → Nastavení* vyberete angličtinu nebo češtinu (projeví se po restartu) a zapnete či vypnete automatickou kontrolu nových verzí. *Nápověda → Zkontrolovat aktualizace* zkontroluje ručně.

## Zdroje dat

Údaje a obrázky okruhů pocházejí z Wikipedie a Wikimedia Commons (CC BY-SA a další); autoři a licence jsou v souboru `Assets/CREDITS.md` v balíčku. F1 a F1 25 jsou ochranné známky svých vlastníků; projekt není s nimi nijak spojen.
