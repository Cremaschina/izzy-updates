# izzy-updates

Cartella di aggiornamento e di controllo licenze per Izzy Ink Studio.
Non modificare a mano i file .json/.gz: vengono rigenerati e firmati dal
Generatore di codici di Isabel.

- `update.json` — manifesto firmato dell'ultima versione disponibile.
- `revoke.json` — elenco firmato dei dispositivi la cui licenza è stata revocata.
- `Izzy-*.html.gz` — il programma compresso, firmato.

Questo repository deve restare **pubblico**: il programma legge questi file
in sola lettura tramite raw.githubusercontent.com, senza autenticazione.
