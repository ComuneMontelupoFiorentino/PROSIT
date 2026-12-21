# Rilasci di Prosit

Ogni rilascio indica le versioni dei componenti; il dettaglio è in [`prosit.yml`](prosit.yml).

## 2026.11 – in preparazione

Primo rilascio del repository centrale.

- Elenco dei componenti, architettura e ordine di installazione.
- Topic `prosit` su tutti i repository dei componenti.
- Componenti: prosit-api 2.0.1, prosit-web 2.1.1, prosit-monitor 1.0.0, GTFS sync 1.0.0, lizmap-realtime 1.3.0,
  lizmap-tema-pa-it, Twproject sync, ANNCSU sync, CKAN sync 2.0.0, mail sender, IMAP-extract-body-mail2pg.
- Pubblicato IMAP-extract-body-mail2pg (repository privato) con la versione in esercizio; in revisione
  le correzioni di sicurezza (verifica del certificato, whitelist mittenti, filtro XSS).
- Da pubblicare: strumenti di esercizio (aggiorna_lizmap.sh).
- Tolti da Prosit e dal monitor: Rekla notify, EXECUTE, UPSERT, utenti Lizmap su
  PostgreSQL, TRANSFER-DB.
- Licenze: EUPL-1.2 per i componenti del Comune, MPL-2.0 per il tema e lizmap-realtime.
