<p align="center">
  <img src="assets/banner-readme-1200x300-cs.png" alt="RaceEngineer" width="900">
</p>

[English](README.md) · **Čeština**

**RaceEngineer** je desktopová aplikace (Windows, macOS a Linux / Steam Deck) pro záznam a analýzu závodní telemetrie z více her.

- záznam telemetrie do SQLite
- úvodní stránka s okruhy ze hry: mapa, pojmenované zatáčky, rekord kola a vaše sessiony
- analýza kol: grafy kanálů, mapa trati, porovnání kol, sektory, pozice, nastavení vozu, pneumatiky
- plánovač závodní strategie (okno boxové zastávky, safety car, penalizace)
- živý přehled: karty jezdců, pořadí v závodě s rozestupy a pneumatikami, mapa trati se žlutými/červenými vlajkami a očíslovanými zatáčkami, upozornění na havárie a incidenty
- rozhraní v angličtině (výchozí) a češtině; aplikace se sama aktualizuje z tady vydaných verzí

## Podporované hry

| Hra | Zdroj dat |
|---|---|
| **F1 25** (2026 Season Pack) | UDP telemetrie |
| **Forza Horizon 6** | Data Out (Xbox nebo PC); mapa světa a okruhy poznané podle startovní čáry |
| **Forza Horizon 5** | Data Out (Xbox nebo PC); mapa světa a okruhy poznané podle startovní čáry |
| **Assetto Corsa EVO** | sdílená paměť (Windows, hra na stejném PC) |
| **RaceRoom Racing Experience** | sdílená paměť (Windows, hra na stejném PC) |

## Snímky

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
