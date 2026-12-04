# IDEF0 model – IS maloprodajnog butika garderobe

Autori: Stefan Jovanović, Ognjen Anđelković, Nikola Stevanović
Predmet: Projektovanje informacionih sistema

IDEF0 model poslovanja maloprodajnog butika garderobe, izrađen na osnovu
projektnog zahteva (ISO/IEC/IEEE 29148-2023) i slučajeva korišćenja UK-01 do UK-17.

## Sadržaj

| Fajl | Opis |
|------|------|
| `IDEF0_butik_garderobe.pdf` | Sva tri dijagrama u jednom PDF-u |
| `A-0_kontekstni_dijagram.png/.svg` | Kontekstni dijagram (A-0) |
| `A0_dijagram_dekompozicije.png/.svg` | Dijagram dekompozicije (A0) |
| `stablo_aktivnosti.png/.svg` | Stablo aktivnosti |
| `gen.py` | Python skripta koja generiše dijagrame |

## Dijagrami

**A-0 – Poslovanje maloprodajnog butika garderobe** (13 ulaza, 10 izlaza, 7 kontrola, 8 mehanizama)

**A0 – dekompozicija na 5 aktivnosti:**

| Kod | Aktivnost | Pokriveni slučajevi korišćenja |
|-----|-----------|--------------------------------|
| A1 | Provera artikala i promocija | UK-05, UK-06 |
| A2 | Prodaja i nagrađivanje članova | UK-02, UK-03, UK-04, UK-07 |
| A3 | Izdavanje i prijem paketa | UK-08, UK-09 |
| A4 | Prijem robe i upravljanje zalihama | UK-10, UK-11, UK-12 |
| A5 | Upravljanje nalozima i izveštavanje | UK-01, UK-13, UK-14, UK-15, UK-16, UK-17 |

**Veze između aktivnosti:** A1 → A2 (cena i status promocije), A2 → A4 (prodate količine),
A2 → A5 (podaci o prodaji), A3 → A5 (podaci o paketima), A4 → A5 (podaci o prijemu) i
povratna veza A4 → A1 (stanje zaliha po veličinama).

## Pravila modelovanja (prema materijalu sa predavanja)

- Aktivnost ima naziv u obliku glagolske imenice i kod u formatu A + broj.
- Ulazi (leva strana), izlazi (desna strana), kontrole (gore) i mehanizmi (dole) su imenice.
- Svaka aktivnost ima bar jedan ulaz, jedan izlaz i jednu kontrolu.
- Na dijagramu dekompozicije je od 2 do 6 aktivnosti (ovde 5).
- Strelice sa granice dijagrama A0 odgovaraju strelicama kontekstnog dijagrama.

## Ponovno generisanje

```bash
pip install cairosvg
python gen.py
```

Podaci u zaglavlju (autori, datum, projekat) menjaju se na vrhu `gen.py`
(`AUTHOR`, `PROJECT`, `DATE`, `REV`). Skripta upisuje SVG, PNG i PDF fajlove u trenutni folder.
