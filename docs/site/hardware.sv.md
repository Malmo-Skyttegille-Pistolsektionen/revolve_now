# Hårdvara och inkoppling

!!! warning "Kretskorten är fortfarande under utveckling"

    Innan du beställer egna kort, [kontakta oss](https://github.com/Malmo-Skyttegille-Pistolsektionen/revolve_now/issues), så att du inte
    beställer något som ännu inte fungerar till 100 %.

Så här måste en tavelanläggning vara beskaffad, elektriskt, innan ett kort kan
styra den — det en klubbmedlem som sätter upp en andra enhet behöver innan
något annat på den här webbplatsen är till nytta.

## Gränssnittet: en enda krets { #the-interface-one-circuit }

Kortet talar inget tavelsystems eget protokoll. Det sluter och bryter **en
enda krets**, över en DB9-kontakt, och tavelanläggningens egen elektronik
sköter resten.

| DB9-stift | Funktion |
|---|---|
| 2 | Tavelstyrning — kortsluts mot jord för att manövrera tavelanläggningen |
| 5 | Jord — den gemensamma returen för stift 2 |

Elektriskt sluter kortet inte den kretsen självt — ett GPIO-stift levererar
bara några tiotal milliampere och bör inte möta tavelanläggningens spänning
direkt. En transistor sköter brytningen i stället:

```mermaid
flowchart LR
    subgraph ESP["ESP32-S3"]
        GPIO["GPIO5"]
        GND["GND"]
    end

    R["1 kΩ"]
    Q["BC547B<br/>NPN · 45 V · 100 mA"]

    subgraph TS["Tavelanläggning (DB9)"]
        P2["stift 2 — tavelstyrning"]
        P5["stift 5 — jord"]
    end

    GPIO --> R --> Q
    Q -- kollektor --> P2
    Q -- emitter --> GND
    GND --- P5
```

Ett GPIO-stift driver ett 1 kΩ-motstånd in i basen på en **BC547B**
NPN-transistor, som sköter själva brytningen. Transistorn är märkt för
**45 V och 100 mA** och ger ingen galvanisk isolation. Allt en tavelanläggning
kräver utöver de gränserna — en signal på nätspänningsnivå, eller en induktiv
last som en reläspole — behöver ett eget relä eller en egen optokopplare
mellan DB9-kontakten och lasten; det kan inte kopplas direkt till stift 2.

## Vad en tavelanläggning måste klara för att fungera { #what-a-target-system-has-to-do-to-work }

Inget i firmwaren är specifikt för någon enskild tavelanläggning — den byggdes
mot [Eigenbrod TP2](https://eigenbrod-schiessanlagen.de/en/products?tx_produkt_produkte%5Baction%5D=show&tx_produkt_produkte%5BL%5D=2&tx_produkt_produkte%5Bprodukt%5D=319&cHash=942340d5971be0a0ac3d26ff3c257c0b), men allt som
styrs på samma sätt bör fungera.

| Krav | Varför |
|---|---|
| Manövreras av en **kontaktslutning** — två anslutningar som kortsluts mot varandra | Det är hela gränssnittet. En anläggning som väntar sig ett seriellt protokoll, en egen buss eller en nätspänningssignal behöver hårdvara emellan |
| Vara **nivåstyrd**, eller ett **låsrelä** med skilda ingångar för visa och dölj — inte en växlare | En nivåstyrd tavelgrupp håller sin linje i ett läge under hela händelsen; en pulsstyrd pulsar en linje för att visa och en annan för att dölja (se [Låsreläer](#latching-relays)). En anläggning som växlar vid varje puls skulle hamna ur takt första gången en puls missas |
| Ha **två lägen** — framvänd och bortvänd | Programmens ordförråd är visa och dölj. Det finns ingen mellanvinkel att kommendera |
| Ta **en styrlinje per grupp av tavlor som ska röra sig tillsammans** | Varje linje är en *tavelgrupp*. En tavelgrupp är en kontaktslutning och rör sig som en; en enhet styr upp till åtta |
| Vara säker **framvänd** utan ström | Tavlorna vilar framvända och stannar så vid uppstart, med avsikt: någon kan befinna sig framför skjutlinjen när ett kort strömsätts, och en tavla som vänds av sig själv kan skada den personen |

## Tavelgrupper { #target-banks }

En **tavelgrupp** är en styrlinje: ett GPIO-stift, en transistor, en DB9-krets,
som flyttar alla tavlor som är kopplade till den tillsammans. En enhet styr
mellan en och åtta av dem, bokstaverade efter position — **A, B, C…** — och A
är den som diagrammet ovan visar. En klubb med en enda rad tavlor har
tavelgrupp A och inget mer, vilket är vad varje enhet som hittills levererats
är.

Tavelgrupper finns för att en skjutbana ska kunna exponeras en bana i taget:
tre banor på tre tavelgrupper kan visas en efter en från ett enda program, där
en enda linje bara kan vända alla tre på en gång.

Varje tavelgrupp är separat hårdvara. Den behöver **ett eget GPIO-stift** och
en egen transistor, och den har **sin egen polaritet** — om det är en låg nivå
som visar den — eftersom viloläget som måste vara säkert är en egenskap hos
den gruppens inkoppling, inte hos enheten. Att lägga till en är därför lödning
först och konfiguration sedan: koppla linjen, lägg sedan till tavelgruppen i
[Expertläge](expert-mode.md) med stiftet du kopplade den till, ett namn som de
som sköter enheten känner igen (`Vänster`, `Bana 3`) och den polaritet som
låter den vila där den ska. Enheten tar en ny tavelgrupp i bruk vid nästa
omstart.

Var tavlorna vilar vid uppstart är **en inställning för alla tavelgrupper**,
som bara ändras på seriekonsolen: den skyddar den som står framför
skjutlinjen, och det är ingen fråga per tavelgrupp.

### Låsreläer { #latching-relays }

En tavelgrupp kan i stället styra ett **låsrelä**, som håller sitt läge utan
ström och byter läge på en kort puls. En sådan grupp tar **två GPIO-stift**: en
puls på det första visar den, en puls på det andra döljer den, och båda vilar
släppta däremellan. Ställ in den i [Expertläge](expert-mode.md#hardware) med
styrningen satt till puls, båda stiften och pulslängden — 100 ms om inte
reläet kräver något annat. "Aktiv låg nivå" säger då om pulsen är låg.

Ett låsrelä kan inte läsas av, så enheten skickar pulsen för uppstartsläget
varje gång den startar, och hårdvarusidan visar vad den senast skickade i
stället för en stiftnivå. Tavelgrupper på samma enhet kan blanda de två
sorterna.

Vilken nivå som visar tavlorna, och resten av stifttilldelningen, är numera en
konfigurationsinställning snarare än en bygginställning — men den bestäms
fortfarande när en enhet sätts upp, inte inför varje skjutdag. Fullständiga
inkopplingsdetaljer, inklusive vilka kort som stöds och deras
`menuconfig`-alternativ, finns i
[`firmware/docs/HARDWARE.md`](https://github.com/Malmo-Skyttegille-Pistolsektionen/revolve_now/blob/main/firmware/docs/HARDWARE.md)
i repot.

**Valfri kringutrustning**, som var för sig kan stängas av vid byggtillfället:
ljud-DAC:en som spelar upp eldkommandona, och [statuslampan](status-led.md).
En tavla som bara vänds, utan ljud, är en konfiguration som stöds.

## Ethernet (valfritt) { #ethernet }

Ett kort kan förses med en **W5500 Ethernet-modul** — ett litet, billigt kort
med ett nätverksuttag — och sedan anslutas till skjutbanans router eller switch
med kabel, utöver eller i stället för WiFi. Där WiFi är opålitligt är det den
säkra vägen in.

Enheten letar efter modulen varje gång den startar. Hittar den en tar den en
adress från routern över kabeln och svarar där, bredvid WiFi; hittar den ingen
fortsätter den över WiFi som tidigare. Inget behöver slås på, och
[att ansluta](connecting.md#a-network-cable) kräver ingen installation.

Koppla den till de här stiften — samma på ESP32-S3-DevKitC-1 och på klubbens
eget Revolve Now-huvudkort, vars W5500 (`U10`) är kopplad till dem:

| Modulens stift | GPIO |
|---|---|
| SCLK | 41 |
| MOSI (ibland MI) | 39 |
| MISO (ibland MO) | 40 |
| SCS / CS | 42 |
| INT | 38 |
| RST | behövs inte |
| 3.3V (eller 5V, om modulen har en regulator) | 3.3V (eller 5V) |
| GND | GND |

Läs stiftnamnen från själva modulen — ordningen skiljer sig mellan tillverkare.
Andra stift kan ställas in i [Expertläge](expert-mode.md#hardware).

<!-- TODO: ett fotografi av DB9-kontakten och transistorn så som de faktiskt är kopplade -->
