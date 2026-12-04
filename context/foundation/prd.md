---
project: printIT
version: 1
status: draft
created: 2026-10-16
context_type: greenfield
product_type: web-app
target_scale:
  users: small
  qps: low
  data_volume: small
timeline_budget:
  mvp_weeks: 5
  hard_deadline: null
  after_hours_only: true
---

## Vision & Problem Statement

Osoba prywatna szuka konkretnego wydruku (święta / impreza / walentynki) i nie ma publicznego, tematycznego katalogu z widoczną ceną. Dziś nikt jeszcze nie pyta — sklep ma powstać zanim będą klienci.

Insight: własny katalog tematyczny, nie listing na OLX/Etsy. Przy skali ×100 reguła ceny zostaje: jedna policzona liczba na karcie.

## User & Persona

**Primary — kupujący prywatny.** Osoba zainteresowana zakupem konkretnego wydruku (prezenty, imprezy, święta). Moment: wchodzi na stronę, przegląda katalog tematyczny, widzi cenę, wybiera. Bez logowania.

### Secondary persona

Natalia — admin katalogu. Dodaje pozycje ręcznie (plik lub link) oraz kategorie. MVP służy kupującemu; panel admina jest środkiem do wystawienia oferty.

## Success Criteria

### Primary
- Kupujący przechodzi: strona główna (logo, powitanie, wideo drukowania w tle) → zakładka „dostępne wydruki” → sekcja tematyczna → karta wydruku z kosztem.
- Admin wchodzi ukrytym linkiem, loguje się i dodaje nowy wydruk, który pojawia się w katalogu.

### Secondary
- Podstrony „o nas” i „kontakt” oraz czas oczekiwania / kolory / materiały na karcie — nice-to-have, poza must-have MVP.

### Guardrails
- Cena na karcie wydruku jest widoczna — bez „napisz po cenę”.

## User Stories

### US-01: Kupujący widzi wydruk z ceną

- **Given** gość na stronie głównej (logo, powitanie, wideo)
- **When** wchodzi w „dostępne wydruki”, wybiera sekcję i otwiera wydruk
- **Then** widzi koszt (z filamentu + prądu + marży) — bez logowania i bez „napisz po cenę”

#### Acceptance Criteria
- Cena na karcie jest widoczna
- Kupujący nie musi się logować
- Koszt jest liczony z filamentu, prądu i marży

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

## Non-Functional Requirements

- Gdy wydruk jest w katalogu, cena na karcie jest widoczna.
- Przeglądanie katalogu nie wymaga konta ani podawania danych.
- Strona daje się użyć w aktualnym Chrome i Firefox na komputerze.
- Kupujący może przejść ścieżkę katalogu na telefonie.

## Business Logic

Aplikacja pokazuje cenę wydruku policzoną z filamentu, prądu i marży.

Admin przy dodawaniu wydruku podaje filament, prąd i marżę osobno dla każdej pozycji. Wynik to jedna cena. Kupujący widzi tylko tę gotową cenę na karcie wydruku — bez rozbicia na składniki.

## Access Control

Publiczny katalog: kupujący bez konta, bez logowania. Panel admina: tylko po zalogowaniu (Natalia). Dwie role — kupujący i admin. Brak konta kupującego, brak dodatkowych operatorów w MVP. Niezalogowany, który wejdzie na panel, nie dodaje artykułów ani kategorii.

## Non-Goals

- Brak konta kupującego, koszyka i płatności online — v1 kończy się na katalogu z widoczną ceną.
- Brak importu z Printables/Thingiverse przez API — stretch, nie MVP (ustalone w seedzie).

## Open Questions

None recorded. Quality cross-check status: accepted. No gaps mirrored from shape-notes.
