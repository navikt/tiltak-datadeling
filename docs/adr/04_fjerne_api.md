# 04 - Vi fjerner API-et

**Status:** Godkjent

Vi fjerner GraphQL-API-et og det ubrukte admin-endepunktet, sammen med Spring Security, Entra ID-appen,
tilgangsreglene og ingressene. Appen leser fortsatt avtaler fra Kafka og lagrer dem i Postgres, og Datastream
speiler dem til BigQuery som før.

ADR-en erstatter [ADR 03](03_apiteknologi.md) og delen av [ADR 01](01_datakilde.md) som handler om et API for
andre team.

## Kontekst

I prod var det bare `tiltakshistorikk` fra team-mulighetsrommet som hadde tilgang til API-et. Tiltakshistorikk
gikk 2. september 2026 over til å lese Kafka-topicet `arbeidsgiver.tiltak-avtale-hendelse-compact` direkte
([navikt/mulighetsrommet#8091](https://github.com/navikt/mulighetsrommet/pull/8091)). Det var et av alternativene
vi forkastet i ADR 01. Mimir viser ingen kall til API-et i prod fra den dagen til 16. desember 2026.

## Konsekvenser

### Fordeler

- Vi har mindre kode og færre avhengigheter å vedlikeholde, og oppgraderingen til Spring Boot 4 blir enklere.
- Appen har ikke lenger et endepunkt som gir ut personopplysninger.

### Ulemper

- Team som trenger avtaledata, må lese Kafka-topicet selv eller bruke dataene i BigQuery.
- Et nytt API krever ny autentisering og en ny ADR.

## Alternativer

Vi kunne beholdt API-et, men da måtte vi fortsatt oppgradere og sikre kode som ingen bruker.

Vi kunne også stengt API-et og latt koden stå. Det er lett å reversere, men vi måtte fortsatt vedlikeholde koden.
Koden ligger uansett i git-historikken.
