# Machina Analytica

![Versione](https://img.shields.io/badge/brevetto%20meccanico-1.1.1-b08a45)
![Licenza](https://img.shields.io/badge/licenza-AGPL--3.0-blue)
![Formato](https://img.shields.io/badge/formato-HTML%20singolo-lightgrey)

Machina N° 011 della serie **OFFICINA DEGLI ENIGMI**. Emulatore didattico, in un unico file HTML, della Macchina Analitica di Charles Babbage: una macchina programmabile con schede, con un linguaggio di tipo assembly. Il linguaggio è ispirato a quello di Fourmilab (Analytical Engine emulator) e di 101 Computing, semplificato per l'insegnamento.

[Puoi usarla qui](https://tagtthespellcaster.github.io/Machina-Analytica/)

## Contenuto

- **Tutorial**: nove passi, con programmi dimostrativi eseguibili scheda per scheda.
- **Funzionamento**: 10 esercizi di difficoltà crescente (F1–F10) sulle parti della macchina: Magazzino, caricamento nel Mulino, somma, sottrazione, moltiplicazione e divisione con i due assi di uscita, leva di run-up, azzeramento, scorrimento, stampa/campanello/arresto.
- **Programmazione**: 14 esercizi di difficoltà crescente (P1–P14): da un programma di tre numeri fino a media, scambio, valore assoluto, massimo, cicli, somma 1..n, fattoriale, potenze, somma delle cifre, Fibonacci, MCD, numeri primi.
- **Laboratorio**: editor libero con esempi e dati iniziali del Magazzino.
- **Repertorio**: tutte le schede con forma, definizione, spiegazione ed esempi provabili nel Laboratorio; regole generali, elenco rapido, glossario, ricerca.
- Ogni esercizio ha suggerimenti, VERIFICA (esegue tutte le prove), SOLUZIONE commentata e stelle (3 meno i suggerimenti usati, minimo 1; 1 se si guarda la soluzione), salvate in `localStorage`. Tutti gli esercizi sono accessibili subito.
- **Macchina**: lettore di schede con scheda corrente, Mulino (ingressi, uscite, operazione, leva), Magazzino a 100 colonne, stampante con carta e campanello. Una riga di testo descrive ogni azione; i numeri viaggiano fra le parti. Comandi: ESEGUI UNA SCHEDA (anche con la barra spaziatrice), ESEGUI, CORSA RAPIDA (senza animazione), STOP, AZZERA.
- **Velocità**: fissa, non regolabile (1,4 s per scheda con ESEGUI UNA SCHEDA, 0,5 s con ESEGUI). Per i programmi lunghi c'è CORSA RAPIDA. Nella 1.0 c'erano manovella e regolatore (volano e manometro): tolti nella 1.1 su richiesta; il file è passato da circa 600 KB a circa 96 KB.
- **Suoni** sintetizzati (Web Audio): scatto (lettura/spostamento), ding (scheda B), colpo grave (scheda P), campana (esercizio risolto), ronzio (errore). SUONO ON/OFF e volume logaritmico (da −50 a 0 dB), con legenda.

## Il linguaggio

Una scheda per riga. Schede: `N col numero`, `L col`, `Z col`, `S col` (con apice `col'` per gli assi con apice), `+ − × ÷`, `<n`, `>n`, `CF+ / CF? / CB+ / CB?` (numero di schede o etichetta), `P`, `B`, `H`. Commenti: riga che inizia con `.` o testo dopo « .». Etichette `:nome`.

Modello della macchina: Magazzino di 100 colonne (0–99); numeri con segno fino a 50 cifre; assi di ingresso primo, secondo e con apice; assi di uscita normale e con apice; leva di run-up. Moltiplicazione: 50 cifre basse in uscita, 50 alte in uscita con apice. Divisione: dividendo = ingresso con apice·10^50 + primo ingresso; quoziente in uscita con apice, resto in uscita. La macchina si ferma con H, a fine mazzo, per errore o dopo 200000 schede.

## Scelte e assunzioni (da confermare)

- Le **etichette** non esistono nelle schede originali né in Fourmilab: sono una comodità del simulatore, convertite in distanze di salto.
- **Leva di run-up**: ricalcolata a ogni operazione; si accende se il segno del risultato è diverso da quello del primo operando (zero positivo), per overflow a 50 cifre o per divisione per zero; non è azzerata dai salti. È una mia interpretazione semplificata.
- **P** stampa l'uscita dopo +/−, il prodotto completo (100 cifre) dopo ×, il quoziente dopo ÷.
- Divisione per zero: risultati 0 e leva accesa. Segni della divisione: quoziente troncato verso zero, resto con il segno del dividendo.
- Le dimensioni originali (colonne, cifre) variano nelle fonti; 100 colonne e 50 cifre sono la scelta dei simulatori di riferimento.
- Il nome «Machina Analytica» e il numero 011 sono provvisori.

## Uso

Aprire `macchina-analytica.html` in un browser moderno. Nessuna dipendenza, nessuna rete.

## Verifiche

Verificato con test automatici:
- Nucleo (Node): somma, divisione 10000÷28, valore assoluto, divisione scalata, moltiplicazione grande, overflow e leva, conto alla rovescia con etichette, errori, ciclo infinito, commenti.
- 24 esercizi, 84 prove: tutte le soluzioni commentate le superano (max 1016 schede eseguite).
- Esempi del Repertorio, dimostrazioni del tutorial ed esempi del Laboratorio: assemblano ed eseguono.
- Chromium (Playwright): tutte le 24 soluzioni risultano «risolto» tramite l'interfaccia; una soluzione errata viene respinta con il motivo; esecuzione guidata del tutorial (dopo la 1.1: tutto riprovato) (vista coerente con la macchina), CORSA RAPIDA (fattoriale 15 = 1307674368000), ESEGUI automatico, «Prova nel Laboratorio» dal Repertorio; nessun errore di script.
- Nessuna barra di scorrimento orizzontale a 375, 1000 e 1400 px di larghezza.

Non verificato:
- Ascolto effettivo dei suoni e loro equilibrio.
- Fedeltà storica e rispetto a Fourmilab/101 Computing di leva, segni della divisione e P (le regole sono le mie semplificazioni).
- Comprensibilità e livello dei testi per medie inferiori e superiori: non provati da lettori esterni; difficoltà degli esercizi non tarata.
- Tocco su dispositivi reali, Safari, Firefox; aspetto mobile solo emulato.
- Comodità delle due durate fisse (1,4 s e 0,5 s per scheda).
- Schermate dell'interfaccia di esercizi e repertorio a 375 px non esaminate una per una.

## Licenza

GNU Affero General Public License v3.0 (AGPL-3.0). Licenza assunta, da confermare.

---
OFFICINA DEGLI ENIGMI · Machina N° 011 — BREVETTO MECCANICO 1.1.1 – 1894
