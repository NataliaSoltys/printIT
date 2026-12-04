---
project: printIT
context_type: greenfield
created: 2026-10-16
updated: 2026-10-16
product_type: web-app
target_scale:
  users: small
  qps: low
  data_volume: small
timeline_budget:
  mvp_weeks: 5
  hard_deadline: null
  after_hours_only: true
checkpoint:
  current_phase: 8
  phases_completed: [1, 2, 3, 4, 5, 6, 7]
  gray_areas_resolved:
    - topic: who has the pain
      decision: primary persona is the buyer; Natalia is admin/operator
    - topic: cost today
      decision: no one is asking yet — the shop is being built before customers exist
    - topic: pain category
      decision: missing capability — there is no public catalog with a visible price
    - topic: insight
      decision: own thematic catalog (holidays / parties / Valentine's), not a listing on OLX/Etsy
    - topic: primary persona scope
      decision: private individuals / niche (gifts, parties, holidays), not a company
    - topic: auth strategy
      decision: buyer has no account; admin logs in via a hidden login link; two roles only
    - topic: mvp scope
      decision: keep the full described first flow (home+video, sections, detail, about, contact, admin add); 5-week timeline accepted
    - topic: price source
      decision: displayed cost is computed from filament, electricity, and margin (not a typed flat price)
    - topic: product framing
      decision: web app; small scale; no hard deadline; after-hours only; 5-week MVP
    - topic: non-goals
      decision: no buyer account, cart, or online payments in MVP; Printables/Thingiverse API import remains stretch (from seed)
  frs_drafted: 8
  quality_check_status: accepted
---

## Seed idea (verbatim)

Aplikacja z ofertami wydruków 3D, które mogę komuś zrobić.
Użytkownik przegląda katalog; ja dodaję pozycje ręcznie (plik lub link).
Cena liczona z filamentu, prądu i marży.
Termin: 6 grudnia 2026.

Ustaliliśmy: import z Printables/Thingiverse przez API to stretch, nie MVP.
Do ustalenia: kto się loguje (tylko ja / też klient) i ile godzin tygodniowo mam.
Jestem programistką ~4 lata, małe doświadczenie z zaawansowaną pracą z agentem.

## Forward: constraints volunteered

- Hard deadline 2026-12-06 was volunteered in the seed, then Phase 6 locked `hard_deadline: null`.
- Stretch / not MVP: import from Printables/Thingiverse via API.
- Open: weekly hours available.
- Builder context: ~4 years as a programmer; limited experience with advanced agent-assisted work.

## Vision & Problem Statement

Osoba prywatna szuka konkretnego wydruku (święta / impreza / walentynki) i nie ma publicznego, tematycznego katalogu z widoczną ceną. Dziś nikt jeszcze nie pyta — sklep ma powstać zanim będą klienci.

Insight: własny katalog tematyczny, nie listing na OLX/Etsy. Przy skali ×100 reguła ceny zostaje: jedna policzona liczba na karcie.

Volunteered product shape (not yet FRs): podstrony tematyczne (np. wydruki świąteczne, imprezowe, walentynkowe); pokazana cena; zwykły użytkownik bez logowania; panel admina do dodawania artykułów i kategorii. Import z Printables/Thingiverse przez API jest stretch, nie MVP.

## User & Persona

**Primary — kupujący prywatny.** Osoba zainteresowana zakupem konkretnego wydruku (prezenty, imprezy, święta). Moment: wchodzi na stronę, przegląda katalog tematyczny, widzi cenę, wybiera. Bez logowania.

### Secondary persona

Natalia — admin katalogu. Dodaje pozycje ręcznie (plik lub link) oraz kategorie. MVP służy kupującemu; panel admina jest środkiem do wystawienia oferty.

## Access Control

Publiczny katalog: kupujący bez konta, bez logowania. Panel admina: tylko po zalogowaniu (Natalia). Dwie role — kupujący i admin. Brak konta kupującego, brak dodatkowych operatorów w MVP. Niezalogowany, który wejdzie na panel, nie dodaje artykułów ani kategorii.

## Success Criteria

### Primary
- Kupujący przechodzi: strona główna (logo, powitanie, wideo drukowania w tle) → zakładka „dostępne wydruki” → sekcja tematyczna → karta wydruku z kosztem.
- Admin wchodzi ukrytym linkiem, loguje się i dodaje nowy wydruk, który pojawia się w katalogu.

### Secondary
- Podstrony „o nas” i „kontakt” oraz czas oczekiwania / kolory / materiały na karcie — nice-to-have, poza must-have MVP.

### Guardrails
- Cena na karcie wydruku jest widoczna — bez „napisz po cenę”.

## Timeline acknowledgment

Acknowledged on 2026-10-16: 5-week MVP requires sustained dedication; user accepted. Phase 6: no hard deadline; after-hours only.

## Functional Requirements

### Public catalog
- FR-001: Kupujący widzi stronę główną: logo, powitanie, wideo drukowania w tle. Priority: must-have
  > Socrates: Counter-argument considered: wideo/home zje uwagę albo opóźni pierwszą cenę. Resolution: kept as written.
- FR-002: Kupujący otwiera „dostępne wydruki” i przegląda sekcje tematyczne. Priority: must-have
  > Socrates: Counter-argument considered: przy małej liczbie pozycji sekcje są pustą nawigacją. Resolution: kept as written.
- FR-003: Kupujący otwiera kartę wydruku z kosztem. Priority: must-have
  > Socrates: Counter-argument considered: „w v1 wystarczy cena; czas oczekiwania, kolory i materiały opóźniają start.” Resolution: revised — v1 karta pokazuje koszt; czas/kolory/materiały poza must-have.

### Content pages
- FR-004: Kupujący otwiera podstronę „o nas”. Priority: nice-to-have
  > Socrates: Counter-argument considered: „o nas” nie pomaga wybrać wydruku. Resolution: demoted to nice-to-have (out of MVP must-have).
- FR-005: Kupujący otwiera podstronę „kontakt”. Priority: nice-to-have
  > Socrates: Counter-argument considered: kontakt nie jest potrzebny, gdy cena jest na karcie. Resolution: demoted to nice-to-have (out of MVP must-have).

### Admin
- FR-006: Admin wchodzi ukrytym linkiem i loguje się. Priority: must-have
  > Socrates: Counter-argument considered: ukryty URL to nie ochrona / zwykły login wystarczy. Resolution: kept as written.
- FR-007: Admin po zalogowaniu dodaje nowy wydruk do katalogu. Priority: must-have
  > Socrates: Counter-argument considered: statyczna lista bez panelu wystarczy na start. Resolution: kept as written.

### Pricing
- FR-008: Koszt na karcie jest liczony z filamentu, prądu i marży. Priority: must-have
  > Socrates: Counter-argument considered: wzór będzie zły albo szybciej wpisać gotową cenę. Resolution: kept as written.

## User Stories

### US-01: Kupujący widzi wydruk z ceną

- **Given** gość na stronie głównej (logo, powitanie, wideo)
- **When** wchodzi w „dostępne wydruki”, wybiera sekcję i otwiera wydruk
- **Then** widzi koszt (z filamentu + prądu + marży) — bez logowania i bez „napisz po cenę”

#### Acceptance Criteria
- Cena na karcie jest widoczna
- Kupujący nie musi się logować
- Koszt jest liczony z filamentu, prądu i marży

## Business Logic

Aplikacja pokazuje cenę wydruku policzoną z filamentu, prądu i marży.

Admin przy dodawaniu wydruku podaje filament, prąd i marżę osobno dla każdej pozycji. Wynik to jedna cena. Kupujący widzi tylko tę gotową cenę na karcie wydruku — bez rozbicia na składniki.

## Non-Functional Requirements

- Gdy wydruk jest w katalogu, cena na karcie jest widoczna.
- Przeglądanie katalogu nie wymaga konta ani podawania danych.
- Strona daje się użyć w aktualnym Chrome i Firefox na komputerze.
- Kupujący może przejść ścieżkę katalogu na telefonie.

## Non-Goals

- Brak konta kupującego, koszyka i płatności online — v1 kończy się na katalogu z widoczną ceną.
- Brak importu z Printables/Thingiverse przez API — stretch, nie MVP (ustalone w seedzie).

## Quality cross-check

All greenfield gates present: Access Control, Business Logic (one-sentence rule), project artifacts, timeline-cost acknowledgment (5-week sustained-effort accepted), Non-Goals. No gaps. Status: accepted.
