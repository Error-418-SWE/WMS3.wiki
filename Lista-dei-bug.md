La lista dei bug del software WMS3 riporta i seguenti dati:
- Nome: nome dalla task Jira associata all'errore;
- Severità:
  - Critico: impedisce completamente l'utilizzo del software o provoca una grave perdita di dati;
  - Alto: compromette la funzionalità principale del software o causa una significativa perdita di dati;
  - Medio: causa inconvenienti o impedisce l'utilizzo di alcune funzionalità;
  - Basso: introduce piccoli errori estetici o problemi minori.
- Componente: modulo o sezione specifica del software in cui si verifica il bug.
- Riproducibilità: descrizione dei passaggi da seguire per riprodurre il bug.
- Ticket: il codice identificativo del ticket Jira associato.

La lista dei bug è riferita all'[ultima versione rilasciata](https://github.com/Error-418-SWE/WMS3/releases/latest).

***

### Bug
#### Non appare alcun errore di importazione se il database non è contattabile
- Severità: Bassa;
- Componente: Form di creazione piano;
- Riproducibilità:
1. avvia il container wms3-app;
2. non avviare il container wms3-postgres;
3. compila il form di creazione del piano rettangolare o personalizzato;
4. includi l'importazione di prodotti o scaffali da database.

- Ticket: https://error418swe.atlassian.net/browse/WMS-143?atlOrigin=eyJpIjoiNmQwYmI1N2RhNWIxNGNmMzkyZGUzNjg2YzBiOTVkMTAiLCJwIjoiaiJ9

#### Contenuto clippato nel pannello Impostazioni per viewport < 768px
- Severità: Bassa;
- Componente: UI del sistema, ambiente visualizzazione piano 3D, barra laterale impostazioni;
- Riproducibilità:
1. crea un piano rettangolare o personalizzato;
2. apri il pannello impostazioni;
3. diminuisci la viewport finché il suo valore è inferiore a 768px;

- Ticket: https://error418swe.atlassian.net/browse/WMS-161?atlOrigin=eyJpIjoiN2I2NzExMWY0NTEwNDgyZWI3NzA4Mjc0YjAyM2Y1MTMiLCJwIjoiaiJ9

#### Errore visualizzazione valori dimensionali zone
- Severità: Bassa;
- Componente: barra laterale ispezione zona;
- Riproducibilità:
1. crea un piano rettangolare o personalizzato;
2. utilizzando il database fornito dal gruppo, apri il pannello di ispezione zona;
3. premi il pulsante di ispezione della zona con id 1;

- Ticket: https://error418swe.atlassian.net/browse/WMS-163?atlOrigin=eyJpIjoiYzYxNTkzYWU1MjE5NDNkMGE5N2E0YjliOWFkN2MwNDYiLCJwIjoiaiJ9

#### A volte viene permesso il riposizionamento di una zona in aree non libere
- Severità: Media;
- Componente: ambiente 3D;
- Riproducibilità:
1. crea un piano rettangolare o personalizzato;
2. crea due o più zone;
3. a volte, spostando la zona in una posizione adiacente ad un altra zona causa una compenetrazione;

- Ticket: https://error418swe.atlassian.net/browse/WMS-164?atlOrigin=eyJpIjoiNWI5N2IxMjUzODljNGU4MDk5MTljZGQ3NTliYjM1Y2MiLCJwIjoiaiJ9

#### Viene permesso il posizionamento delle zone fuori dal piano
- Severità: Bassa;
- Componente: ambiente 3D;
- Riproducibilità:
1. crea un piano rettangolare o personalizzato;
2. crea una zona;
3. spostando la zona al limite del piano viene permesso lo spostamento della zona completamente o parzialmente fuori dal piano;

- Ticket: https://error418swe.atlassian.net/browse/WMS-165?atlOrigin=eyJpIjoiMWI4NTg3OWYyNzgwNDhjZGJkMDM5NTRkOWQxZjMwZmYiLCJwIjoiaiJ9