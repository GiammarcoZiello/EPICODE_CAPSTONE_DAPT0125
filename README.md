1. Obiettivo del Report

Questo report ha due scopi principali:
Analisi sportiva: valutare l’evoluzione delle performance di piloti, team, circuiti e qualifiche dal 1950 al 2024.
Analisi business: individuare i piloti e team più attrattivi per gli sponsor, valutando:

- Visibilità (podi, pole, vittorie)
- Affidabilità (% gare finite, %DNF)
- Consistenza (stabilità dei risultati)
- Spettacolarità (posizioni guadagnate in gara)
- KPI chiave analizzati
- Punti Totali e per Gara
- Vittorie, Podi e Pole Position
- % Vittorie / % Podi / % Gare a Punti
- % Gare Finite (Affidabilità)
- Indice Visibilità Ponderato (podi + pole + vittorie pesati)
- Indice Podio/Vittoria e Indice Pole/Vittoria
- Delta Efficienza (posizioni guadagnate in gara)


2. Dataset Utilizzati

Origine: Kaggle: Formula 1 World Championship (1950–2024), basato su Ergast API.
Periodo coperto: stagioni dal 1950 al 2024, incluse le Sprint Race (dal 2021).
Formato: CSV multipli relazionati.

Tabelle principali:

- Results: risultati di gara: Posizioni, punti, tempo, status.
- Sprint_Results: Risultati delle Sprint Race.
- Drivers: Anagrafica piloti (nome, nazionalità, data di nascita).
- Constructors: Dati scuderie (nome, nazionalità).
- Races: Calendario gare, anno, round, circuito.
- Circuits: Dettagli tracciati (nome, località, coordinate).
- Qualifying: Dati di qualifica (Q1–Q3, posizione).
- Status: Motivi di ritiro (DNF).
- PitStops:Dettagli soste ai box (numero, durata, giro).
- DriverStandings / ConstructorStandings: Classifiche stagionali.
- Calendar (aggiunta in Power BI): Tabella data per analisi temporali.


3. Modellazione Dati

Schema a stella con tabella fatti Results (e Sprint_Results) e dimensioni Drivers, Constructors, Races, Circuits, Status.

Relazioni principali:

- Results[driverId] → Drivers[driverId]
- Results[constructorId] → Constructors[constructorId]
- Results[raceId] → Races[raceId] → Circuits[circuitId]
- Results[statusId] → Status[statusId]

Trasformazioni Power Query:

- Normalizzazione denominazioni team (es. Red Bull / Red Bull Racing / Toro Rosso).
- Conversione tempi (Q1, Q2, Q3, fastestLapTime) in formato durata.

5. Visualizzazioni Presenti

- Overview
- Analisi Piloti
- Analisi Team
- Analisi Circuiti
- Analisi Sponsor

Analisi Approfondite

- Hamilton: Punti, vittorie, pole, distribuzione punti per scuderia (include Sprint).
- Verstappen: Punti, vittorie, pole, distribuzione punti per scuderia (include Sprint).
- Schumacher: Punti, vittorie, pole, distribuzione punti per scuderia (no Sprint, non esistevano).
- Ferrari: Punti, vittorie, pole, distribuzione punti per pilota (include Sprint).
- Mercedes: Punti, vittorie, pole, distribuzione punti per pilota (include Sprint).
- Red Bull: Punti, vittorie, pole, distribuzione punti per pilota (include Sprint).


6.  Come Navigare il Report

- Slicer principali: Anno, Pilota, Team, Circuito.
- Drill-through: da pilota: pagina dettagliata; da team → pagina dedicata.
- Tooltip personalizzati: spiegazione misure complesse (es. indici di visibilità).
- Pulsanti di navigazione: per passare rapidamente tra pagine (Home, Piloti, Team, Sponsor).


📌 Note e Limitazioni

Valori null in campi storici (tempi, fastest lap, coordinate).

Denominazioni team non uniformi → normalizzate in Power Query.

Differenze con dati ufficiali FIA possibili per gare interrotte, penalità o cambi regolamentari.

Sprint Race incluse solo dal 2021 in poi.

Appendice

Glossario:

- DNF: Did Not Finish → ritiro.
- Pole: miglior tempo in qualifica.
- Punti/Gara: media punti per gara.
- Indice Visibilità: metrica sintetica di esposizione sportiva.

Fonti:

- Kaggle: Formula 1 World Championship (1950–2024).
- Ergast API: http://ergast.com/mrd/
- Wikipedia & Formula1.com.

Creazione tabella calendario da Races[date].
Gestione valori null con COALESCE() o sostituzioni.
