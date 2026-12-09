# BHVKlaar.nl - Certificaat Generator

## Wat dit doet
Als iemand je vraagt een certificaat te maken, gebruik dan de HTML-templates in deze map om professionele certificaten te genereren.

## Beschikbare certificaattypes

| Type | Template | Instructeur | Geldigheid |
|------|----------|-------------|------------|
| BHV | template-bhv.html | Ilias El Allati | 1 jaar |
| Weerbaarheid | template-weerbaarheid.html | Ilias El Allati | 1 jaar |
| Medicatie | template-medicatie.html | Wendy Tiemens | 1 jaar |

## Hoe een certificaat te maken

1. **Lees de juiste template** (bijv. `template-bhv.html`)
2. **Vervang alle placeholders:**
   - `NAAM INVULLEN` → volledige naam cursist
   - `DD-MM-JJJJ` (geboortedatum) → geboortedatum cursist
   - `DD-MM-JJJJ` (behaald op) → datum waarop cursist is geslaagd
   - `DD-MM-JJJJ` (geldig tot) → behaald datum + 1 jaar
   - `XXXX-JJJJ-NNNNN` → certificaatnummer (zie nummering hieronder)
3. **Sla op** als `voornaam-achternaam-type.html` (lowercase, streepjes)

> Het op het certificaat getoonde nummer bevat de **suffix** (bijv.
> `BHV-2026-00334-R4M7`), gelijk aan de sleutel in `certificaten-data.json`. De
> suffix is `<eerste letter voornaam><cijfer><eerste letter achternaam><cijfer>`.

## PDF genereren

De certificaten zijn ontworpen voor Chrome-print (Ctrl/Cmd+P → liggend → PDF).
Zonder browser kun je de PDF ook met WeasyPrint maken:

```bash
bash setup-fonts.sh                      # eenmalig per omgeving (fonts + tools)
python3 render-pdf.py voornaam-achternaam-type.html
```

`render-pdf.py` genereert de QR-code, tekent de schuine zijbalk als SVG en sluit
de lokale fonts (Montserrat/Playfair Display) in — zo benadert het de Chrome-print.

> **Altijd meesturen:** stuur bij het afleveren van certificaten (PDF's) altijd
> ook `certificaten-data.json` mee, zodat de gebruiker de bijgewerkte
> bron-van-waarheid direct heeft.

## Certificaatnummering

Formaat: `TYPE-JAAR-VOLGNUMMER` (5 cijfers, met voorloopnullen)

**Bron van waarheid:** `certificaten-data.json`. Dit bestand bevat alle uitgegeven
certificaten. Bereken het eerstvolgende nummer altijd uit dit bestand: pak per
`TYPE` het hoogste bestaande volgnummer en tel er 1 bij op. Werk het bestand bij
na elke afgifte (voeg een record toe met sleutel `<certificaatnummer>-<suffix>`).

Eerstvolgende beschikbare nummers (peildatum 08-06-2026, uit `certificaten-data.json`):

| Type | Omschrijving | Eerstvolgende |
|------|--------------|---------------|
| BHV | Bedrijfshulpverlening | `BHV-2026-00404` |
| WB | Weerbaarheid | `WB-2026-00171` |
| MED | Medicatietoediening | `MED-2026-00179` |
| EPI | Epilepsiezorg | `EPI-2026-00254` |
| INS | Diabeteszorg (insuline) | `INS-2026-00046` |
| TIL | Werken met Tilliften | `TIL-2026-00037` |
| WZD | Wet Zorg en Dwang (e-learning) | `WZD-2026-00031` |
| AGR | Agressiehantering | `AGR-2026-00028` |
| HP | Herhaling Voorbehouden Handelingen | `HP-2026-00022` |
| SLIK | Slikscholing | `SLIK-2026-00021` |
| SOND | Sondevoeding | `SOND-2026-00017` |
| VH | 12 Voorbehouden Handelingen | `VH-2026-00017` |
| WOND | Wondzorg (rood/geel/zwart) | `WOND-2026-00028` |
| TRC | Triple-C Methodiek | `TRC-2026-00030` |
| DEW | De-escalerend Werken (Agressieregulatie) | `DEW-2026-00032` |
| VTV | Verpleegtechnische Vaardigheden (niveau 3 & 4) | `VTV-2026-00024` |
| MA | Medicatie Aanreiken | `MA-2026-00028` |
| DEM | Omgaan met Dementie | `DEM-2026-00012` |
| EHBO | Eerste Hulp Bij Ongelukken | `EHBO-2026-00017` (2 jaar) |
| KAT | Katheterzorg | `KAT-2026-00002` |
| ZUUR | Zuurstoftoediening (O₂-therapie) | `ZUUR-2026-00018` |
| LVB | Omgaan met LVB (e-learning) | `LVB-2026-00002` |

> HTML-templates bestaan voor BHV, WB, MED, Voorbehouden Handelingen (VH),
> Epilepsiezorg (EPI), Wondzorg (WOND), Sondevoeding (SOND), Triple-C (TRC),
> Diabeteszorg/insuline (INS), Agressiehantering (AGR), Slikscholing (SLIK), Wet
> Zorg en Dwang (WZD), Werken met Tilliften (TIL), De-escalerend Werken (DEW) en
Omgaan met Dementie (DEM), EHBO (Eerste Hulp Bij Ongelukken), Katheterzorg (KAT)
Zuurstoftoediening (ZUUR, `template-zuurstoftoediening.html`, Wendy Tiemens, 1 jaar)
en Omgaan met LVB (LVB, `template-lvb.html`, e-learning → instructeur "E-learning BHVKlaar.nl", 1 jaar).
> De overige types staan wel in de nummering, maar hebben (nog) geen template.
>
> **VTV (Verpleegtechnische Vaardigheden):** gebruik altijd
> `template-verpleegtechnische-vaardigheden.html` én de bijbehorende
> `template-verpleegtechnische-vaardigheden-competentielijst.html` (A4 staand, 12
> competentiegebieden / 45 onderdelen, incl. PEG-sonde, "Verzorgen van een rode wond
> volgens protocol" en "Zwachtelen van het onderbeen volgens protocol"). Titel en inhoud
> zijn bewust algemeen gehouden (geen niveau- of functievermelding). Lever certificaat +
> competentielijst altijd samen.

**Belangrijk:** Houd de nummering bij! Na elk certificaat gaat het volgnummer +1
omhoog. De tabel hierboven is een momentopname — `certificaten-data.json` is leidend.

## Bedrijfsgegevens (staan al in de templates)

- **Bedrijf:** BHVKlaar.nl – Onderdeel van Novasphere
- **Adres:** Ambachtweg 50, 3542 DH Utrecht
- **Tel:** 085 303 5849
- **Email:** info@bhvklaar.nl
- **Plaats op certificaat:** Utrecht

> Telefoonnummer gewijzigd per 04-11-2026. De oude nummers (+31 6 49820638 en
> +31 6 85489411) staan nog op eerder uitgegeven documenten; die blijven zoals ze
> verstuurd zijn. Maak je een nieuw document (factuur, betalingsbewijs, e-mail,
> e-learning-certificaat) op basis van een eerder document, vervang het oude
> nummer dan altijd door 085 303 5849.

## QR-code (verificatie)

De QR-code verwijst naar de verificatiepagina met het certificaatnummer (incl.
suffix) als `code`-parameter — hetzelfde formaat als de officieel uitgegeven
certificaten:

```
https://bhvklaar.nl/verificatie?code=<certificaatnummer>
```

Bijvoorbeeld: `https://bhvklaar.nl/verificatie?code=BHV-2026-00335-B3H7`. Zowel de
templates (JS leest het nummer uit het certificaat) als `render-pdf.py` bouwen
deze URL automatisch op uit het ingevulde certificaatnummer.

## Voorbeeld interactie

Gebruiker zegt: "Maak BHV certificaat voor Jan de Vries, geboren 15-03-1990, behaald 10-04-2026"

Jij doet:
1. Lees `template-bhv.html`
2. Vervang:
   - NAAM INVULLEN → Jan de Vries
   - Geboortedatum DD-MM-JJJJ → 15-03-1990
   - Behaald op DD-MM-JJJJ → 10-04-2026
   - Geldig tot DD-MM-JJJJ → 10-04-2027
   - XXXX-JJJJ-NNNNN → BHV-2026-00284
3. Sla op als `jan-de-vries-bhv.html`
4. Geef de gebruiker het bestandspad

## E-mail template (optioneel)

Als de gebruiker vraagt om een e-mail op te stellen:

```
Beste [NAAM],

Hierbij ontvang je jouw [TYPE] certificaat van BHVKlaar.nl.

Certificaatnummer: [NUMMER]
Behaald op: [DATUM]
Geldig tot: [DATUM + 1 JAAR]

Je kunt het certificaat openen in je browser en printen via Ctrl+P (kies liggend/landscape formaat).

Mocht je vragen hebben, neem gerust contact op.

Met vriendelijke groet,
Ilias El Allati
BHVKlaar.nl
085 303 5849
info@bhvklaar.nl
```

Voor een **HTML-e-mail** in huisstijl gebruik je `template-email-certificaat.html`
(certificaten versturen) of `template-email-afspraakbevestiging-bhv.html`
(afspraakbevestiging BHV-cursus). Vul de hoofdletter-placeholders in; beide hebben al
het nieuwe telefoonnummer 085 303 5849.

## WhatsApp-bericht bij certificaten

Geef bij afgeleverde certificaten een kort WhatsApp-bericht om mee te sturen.
**Altijd zonder emoji's/emoticons.** Vetgedrukte datums met `*...*` mag (WhatsApp-opmaak).

```
Hoi [VOORNAAM],

Hierbij je certificaten!

*[Dag] [datum voluit]*
- [Cursus] – geldig t/m [DD-MM-JJJJ]

Wil je even controleren of je gegevens goed op de certificaten staan (naam, geboortedatum en datums)?

Heb je een tweede toestel bij de hand? Scan dan ook even de QR-codes, zodat je zeker weet dat ze goed werken.

Klopt er iets niet? Laat het gerust weten, dan passen we het direct aan.
```

## Belangrijk

- Certificaten zijn HTML-bestanden, ontworpen voor A4 liggend (landscape) printen
- Gebruik altijd UTF-8 encoding bij het opslaan
- Wijzig NOOIT de CSS, SVG-graphics, of layout — alleen de persoonlijke gegevens invullen
- Kies je zelf (willekeurige) behaaldatums, gebruik dan alleen werkdagen (ma–vr), nooit een weekend
