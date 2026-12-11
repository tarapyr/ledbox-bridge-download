# LEDBOX Bridge

**LEDBOX Bridge** je aplikace pro Windows, která propojuje zapisovatelský **eZápis ČVF** se sportovním displejem **TECH4SPORT LEDbox**.

Přenos probíhá automaticky: při utkání se na LED panelu zobrazují body, vyhrané sety, podávající družstvo, barvy družstev, oddechové časy, střídání a související události. Doplněk zajišťuje také návaznost na přestávky mezi sety a synchronizaci stran družstev.

Řešení tvoří **dvě samostatně aktualizované součásti**:

| Součást | Aktuální ověřená verze | Oficiální instalace |
| --- | --- | --- |
| Aplikace LEDBOX Bridge pro Windows | **4.7.9 r2** | [Microsoft Store](https://apps.microsoft.com/detail/9MZ34PSJL3WM) |
| Doplněk LEDBOX Bridge pro eZápis (Chrome / Edge) | **1.1.5** | [Chrome Web Store](https://chromewebstore.google.com/detail/mbjfajddbcemmlkdfeehfolabmahlalm) |

## Instalace

1. Nainstalujte **LEDBOX Bridge** z [Microsoft Store](https://apps.microsoft.com/detail/9MZ34PSJL3WM) a spusťte jej.
2. Nainstalujte rozšíření **LEDBOX Bridge pro eZápis** z [Chrome Web Store](https://chromewebstore.google.com/detail/mbjfajddbcemmlkdfeehfolabmahlalm) do prohlížeče **Google Chrome** nebo **Microsoft Edge**. V Edge může být nutné povolit rozšíření z jiných obchodů.
3. V aplikaci LEDBOX Bridge nastavte IP adresu LEDboxu, ověřte spojení a inicializujte displej. Podle potřeby nastavte názvy a barvy družstev.
4. Otevřete zapisovatelský eZápis a pracujte s ním obvyklým způsobem.

**Doplněk se spouští automaticky.** Jakmile je dostupná aplikace LEDBOX Bridge, připraví se na přenos a vyčká na zahájení utkání. Není nutné otevírat panel rozšíření ani přenos ručně zapínat. Při správné funkci se na stránce eZápisu nezobrazuje trvalé upozornění; při potížích je k dispozici nenápadné hlášení a rozšířená diagnostika.

## Automatický přenos

LEDBOX Bridge při běžném utkání přebírá:

- aktuální skóre a počet vyhraných setů;
- označení družstva na podání;
- timeouty a střídání;
- barvy družstev, pokud je v aplikaci zapnuta volba **Barva z eZápisu**;
- zahájení a ukončení setů a návaznost na přestávky;
- změnu stran družstev podle eZápisu, včetně rozhodujícího setu.

Při zahájení nového utkání se počítadla předchozího zápasu automaticky vynulují. Ruční ovládání v aplikaci zůstává k dispozici pro servisní zásahy nebo záložní provoz. V 5. setu doporučujeme zkontrolovat správné umístění družstev na LED panelu.

## Systémové požadavky

- Windows 10 nebo Windows 11;
- Google Chrome nebo Microsoft Edge s nainstalovaným doplňkem;
- zařízení TECH4SPORT LEDbox;
- síťové spojení počítače a LEDboxu podle uživatelského manuálu.

Pro běžný provoz musí být aplikace LEDBOX Bridge spuštěná. Samotné zavření její ovládací karty v prohlížeči nemusí ukončit lokální službu.

## Aktualizace

Aplikaci **LEDBOX Bridge** aktualizuje **Microsoft Store**, doplněk **Chrome Web Store** prostřednictvím prohlížeče. Obě součásti mají nezávislé číslování verzí.

Pro běžnou instalaci nepoužívejte starší samostatné instalační soubory EXE ani ručně načítané testovací ZIPy doplňku.

[Archiv starších vydání na GitHubu](https://github.com/tarapyr/ledbox-bridge-download/releases) je zachován pro historické účely; pro aktuální instalaci používejte odkazy na oficiální obchody uvedené výše.

## Dokumentace

- [Aktuální uživatelský manuál – LEDBOX Bridge 4.7.9 r2 / doplněk 1.1.5 (PDF)](LEDBOX_Bridge_uzivatelsky_manual_4_7_9_r2_eZapis_1_1_5.pdf)
- [Přehled změn doplňku 1.1.5](ZMENY_DOPLNEK_1_1_5.md)
- [Zásady ochrany osobních údajů](https://tarapyr.github.io/ledbox-bridge-privacy/)

Manuál popisuje připojení a inicializaci LEDboxu, konfiguraci sítě a Wi-Fi, nastavení barev a obrázků, automatický přenos, záložní ruční ovládání i řešení problémů.

## Hlášení problémů

Pokud přenos nefunguje, zkontrolujte nejprve, že je spuštěn LEDBOX Bridge, rozšíření je povolené a LED panel je dostupný v síti. Pro podrobnější diagnostiku lze otevřít rozšířenou část panelu doplňku a uložit diagnostický záznam.

Při hlášení problému pomůže uvést verzi Windows aplikace i doplňku, použitý prohlížeč, způsob připojení LEDboxu, popis potíží a případně snímek chybového hlášení nebo diagnostický JSON.

Pro hlášení problémů je možné použít [Issues](https://github.com/tarapyr/ledbox-bridge-download/issues).

---

Tento veřejný repozitář slouží k poskytování dokumentace, informací o vydáních a odkazů na oficiální instalace. Zdrojové kódy Windows aplikace ani prohlížečového doplňku zde nejsou zveřejněny.
