# Packing Optimizer — Manuale utente

Versione 2.6.0

Il programma aiuta a disporre i pezzi dentro le casse di legno. Lavora su questo computer: i dati non vengono inviati a nessuno. Internet serve solo per cercare gli aggiornamenti.
Misure sempre in **millimetri**, pesi in **chilogrammi**. La lingua si sceglie in **Strumenti** (nel programma completo, in alto): italiano, inglese, francese, spagnolo, tedesco o arabo. L'arabo si legge da destra; i disegni restano come sono. I nomi scritti da te non vengono tradotti.

## Modo semplice (magazzino)

Il programma si apre in modo semplice. La pagina iniziale chiede **Che cosa vuoi caricare?**

- **Da lista Excel**: i colli vengono letti dalla tua lista di carico.
- **Nuova spedizione**: scegli **In una cassa** (pezzi dalla libreria) o **Su un mezzo** (scrivi tu i colli).
- **Spedizioni recenti**: clicca una riga per aprirla. Nei tre puntini accanto ci sono **Salva file** ed **Elimina**.

Poi i passi sono sempre gli stessi quattro, scritti in alto. Premi **Continua** per andare avanti, oppure clicca un passo per andarci subito.

| | Cassa | Mezzo |
|---|---|---|
| **1 Che cosa?** | Premi + accanto a ogni pezzo da caricare. | Scrivi ogni collo: contenuto, misure, peso lordo. |
| **2 In che cosa?** | **Best Fit**, **Dalla libreria** o **Su misura**. | Scegli la figura del mezzo, poi la misura. |
| **3 Controlla** | Guarda la disposizione e correggila a mano. | Lo stesso. |
| **4 Fine** | Stampa il piano di carico in PDF. | Spunta quello che ti serve, poi premi **Crea**. |

La spedizione si salva da sola. **Inizio** torna alla pagina iniziale, **Strumenti** apre lingua, tema, prezzi, azienda, aggiornamenti e cartelle, **Avanzate** apre il programma completo. Quello che serve meno spesso è dietro **Altro** in basso e **Dettagli** in alto. **Esc** chiude ciò che è aperto di lato.

### Spostare il carico a mano

La riga colorata in alto in **Controlla** dice come stanno le cose: verde, ci sta tutto; arancione, c'è qualcosa da sapere; rossa, c'è qualcosa da correggere.

Trascina un collo nel disegno dall'alto, in quello di lato o in **3D**. Funziona ovunque allo stesso modo:

1. Vicino a una parete o a un altro collo si accosta da solo. Tieni premuto **Ctrl** per metterlo dove vuoi.
2. Si ferma contro il fianco di un altro collo.
3. Se continui a spingere sale sopra, ma solo se il collo sotto regge altri colli e c'è abbastanza altezza. Altrimenti resta di fianco e la riga in alto dice perché.
4. Trascinato fuori, aspetta accanto al carico. **Rimetti** in basso lo riporta dentro.
5. Un collo con un altro sopra resta dov'è: sposta prima quello sopra.

In 3D trascina un punto vuoto per girare la vista e usa la rotella per lo zoom.

Clicca un collo per vedere i suoi pulsanti: **Gira**, **Blocca**, **Togli** e **Altro**. **Blocca** lo tiene fermo: non si trascina e **Sistema tu** non lo sposta. Compare un piccolo lucchetto, e il pulsante dice **Sblocca** finché non lo premi di nuovo. **Annulla** (Ctrl+Z) toglie l'ultima modifica. **Altro → Sistema tu** in basso rimette tutto in ordine.

## La mia azienda

Si apre da sola al primo avvio; poi da **Strumenti → La mia azienda**. Scrivi nome, contatti, testo in alto, testo in fondo, valuta e colore, e scegli il logo. A destra vedi come verrà la pagina stampata.

Questi dati compaiono sullo schermo, nei PDF e negli Excel. Tutto è facoltativo: senza dati le pagine restano neutre. **Salva file azienda…** e **Apri file azienda…** portano gli stessi dati su un altro PC.

Il riquadro **Packing list** contiene ciò che serve solo ai packing list: un'immagine di intestazione e una di piè di pagina larghe quanto la pagina (PNG o JPG), il luogo scritto davanti alla data e il mittente. Senza le immagini il packing list stampa nome, contatti e il testo in fondo.

## Aggiungi dal fornitore

Porta in libreria molti oggetti insieme, dai file ufficiali scaricati dal sito del fornitore. Si apre da **Strumenti** o dalla Libreria Oggetti.

1. Scrivi il **nome del fornitore**. Puoi aggiungere un testo davanti ai codici e una categoria.
2. Scegli il file:
   - **Excel o CSV**: controlla sopra ogni colonna che cosa contiene, poi unità e segno dei decimali. La volta dopo è già pronto.
   - **Catalogo PDF**: cerca la pagina, trascina il mouse attorno alla tabella con le sue intestazioni, premi **Leggi tabella**. Se la tabella continua nello stesso punto scrivi le pagine, per esempio 12-15. Le pagine scannerizzate non si leggono.
   - **Cartella di file STEP**: misure e forma arrivano dai modelli, il peso lo scrivi tu.
3. **Controlla le righe**. Nuove e cambiate sono già spuntate. **Da controllare** vuol dire che una cifra sembra sbagliata: guardala prima di spuntarla. **Da completare** vuol dire che manca qualcosa: scrivilo nella riga.
4. **Salva le righe spuntate**. Prima viene fatto un backup.

Un oggetto già in libreria mantiene le sue regole (appoggio, rotazione); cambiano nome, misure, peso e note.

**Pacchetti di libreria**: una categoria in un solo file `.popack`, da aprire su un altro PC.

## Prezzi delle casse

**Prezzi casse** (in **Strumenti**): scrivi il prezzo di ogni cassa o pallet, senza IVA, nella valuta della pagina **La mia azienda**, e premi Invio. È già salvato, con la data. **Storico** mostra i prezzi precedenti. Un campo vuoto vuol dire "senza prezzo".

Se cambia il mercato scrivi la **Variazione %** (5 aumenta, -3 ribassa), premi **Calcola su tutte** o **Calcola sulle spuntate**, controlla i prezzi nuovi e poi **Salva nuovi prezzi**.

**Best Fit** prende la cassa più economica fra quelle che contengono tutto, ma solo se hanno tutte il prezzo. Se ne manca qualcuno prende la più piccola e dice quali prezzi mancano. Le casse si confrontano con le casse e i pallet con i pallet.

I prezzi restano nel programma: non compaiono nei PDF e nei file Excel.

## Spedizioni con mezzi ed Excel

**Partire dalla lista di carico**

1. **Da lista Excel**. La prima volta scegli il file; poi il programma lo ricorda. Il file viene solo letto, anche se è aperto in Excel.
2. Scegli il foglio (il più recente è già scelto). Vedi i mezzi per colore, i colli, il pianale necessario e cosa manca.
3. **Carica questo foglio**.

**Partire da zero**: **Nuova spedizione**, poi **Su un mezzo**.

Una spedizione nuova si salva dopo la prima modifica: se la apri per sbaglio e la lasci com'è, non resta nell'elenco.

**1 Che cosa?** Una riga per ogni collo. **Aggiungi un collo** aggiunge una riga. Un campo che serve ancora è colorato, e la riga sotto il titolo dice che cosa manca. I tre puntini accanto a una riga aprono il resto: tutto il contenuto, numero, tipo, tara, peso netto, **Regge altri colli**, e copia o togli.

**Più mezzi nella stessa spedizione.** Sopra l'elenco c'è un pulsante per ogni mezzo, nel colore della lista Excel; il quadratino accanto a ogni collo ha lo stesso colore.

- **Premi** un pulsante: i colli sono raggruppati mezzo per mezzo. **Ordine dell'elenco** torna all'ordine di prima.
- **Trascina** un pulsante per cambiare l'ordine. Il primo è PACKING LIST 1, il secondo PACKING LIST 2. Un mezzo senza colli non conta.
- **Tre puntini** sul pulsante: **Seleziona** mostra solo i colli di quel mezzo, **Nascondi** li toglie dallo schermo senza cancellare niente (il pulsante resta grigio: premilo per rivederli), **Elimina** cancella subito il mezzo con tutti i suoi colli. **Annulla** lo riporta com'era, finché la spedizione resta aperta.
- **Tre puntini** su un collo: scegli un colore e il collo passa a quel mezzo.

Ordine e mezzi nascosti sono salvati con la spedizione. Se il foglio Excel viene cambiato dopo e premi **Aggiorna**, i mezzi e i colli eliminati qui ma ancora nel foglio tornano.

In **Altri dati** il contenuto è una tabella con le stesse colonne del packing list: **Q.tà**, **Descrizione**, **Tag**. C'è sempre una riga vuota in fondo per la voce successiva; **Invio** passa alla riga dopo. Separa più tag con una virgola. Puoi incollare un elenco intero, anche da Excel: ogni riga diventa una voce. Una riga scritta per esteso, come "5 valvole (V-101, V-102)" o "- 2 staffe", va da sola nelle sue colonne.

**2 In che cosa?** Scegli la figura, poi la misura. Le cifre sono usuali o pubblicate: **vanno confermate con il trasportatore o sul mezzo**. Se il pianale non basta il programma lo dice.

In **Altro**:

- **Nome**, **Data** e **Ora** del viaggio.
- Le misure, per un mezzo che non è nell'elenco. Scrivile, dai un nome e premi **Salva misura**: restano sotto **Le mie misure** per le prossime spedizioni. **Togli misura dall'elenco** le elimina; le spedizioni che le usano tengono i loro numeri.
- **Passaruota**: la larghezza del pianale tra i passaruota, in mm. Vuoto se non ci sono. Il programma dice quali colli sono troppo larghi per passarci e quali stanno contro una parete, dove i passaruota possono dare fastidio.
- **Portata kg**: quanto può portare il mezzo. Due misure, Daily 17,5 e 19,6 m³, non ce l'hanno: scrivila dal libretto. Fino ad allora il programma dice che manca e non controlla il peso.
- **Un altro mezzo**: quando uno solo non basta. Ogni collo può allora scegliere il suo nel passo 1.

Le misure segnate **(tipica)** o **(tipico)** sono allestimenti comuni dei camion piccoli. La porta non è nota: il programma usa la misura interna e scrive **Porta non verificata** finché non scrivi la porta.

**3 Controlla.** Cabina a sinistra e porte a destra. La sagoma del mezzo serve solo a orientarsi: è generica e non entra nei controlli. Con più mezzi, il pulsante di ognuno sotto i disegni lo mostra. Come si spostano i colli è spiegato in [Spostare il carico a mano](#spostare-il-carico-a-mano). Nel menu **Altro** di un collo:

- **Regge altri colli**: solo così un altro collo può andare sopra. All'inizio nessun collo ne regge altri.
- **Sposta su…**: mette il collo su un altro mezzo.

**Mostra il carico**: nella vista **3D**, il pulsante in basso fa vedere il carico un collo alla volta, nell'ordine del piano di carico. Il collo che entra è arancione. Con la barra vai indietro, in pausa, avanti e più veloce; la **✕** la chiude. Intanto puoi girare la vista, ma non spostare i colli. Nelle casse funziona allo stesso modo, con i pezzi che scendono dall'alto.

La riga arancione riguarda porte, passaruota, equilibrio, portata mancante e pesi mancanti. Se mancano pesi, peso totale ed equilibrio non sono sicuri.

**4 Fine.** Spunta quello che ti serve e premi **Crea**:

- **Piano di carico**: un PDF per mezzo.
- **Packing list**: una per ogni mezzo, in PDF ed Excel (vedi sotto).
- **Lista Excel**: una lista di carico nuova con le stesse colonne, colori e formule. Non sovrascrive mai un file. I titoli delle colonne sono nella lingua del programma; si caricano liste con titoli in una qualsiasi di queste lingue.
- **Etichetta**: un PDF per mezzo con un foglio A4 orizzontale per ogni collo: numero grande, destinatario, contenuto, pesi e misure. **Due copie per collo** ne stampa due e resta scelto per la volta dopo. **Nascondi il contenuto** toglie il contenuto dal foglio e dal codice; parte sempre spento.
- **Vista per tablet**: c'è solo se la accendi nelle **Impostazioni** (vedi sotto).

Con più mezzi, sotto **Per quali mezzi?** ogni mezzo ha la sua spunta: i documenti sono creati solo per quelli spuntati. Un mezzo nascosto nel passo 1 parte senza spunta; puoi metterla a mano. I numeri delle packing list non cambiano se ne lasci fuori uno.

I file si aprono da soli, e **Apri cartella** mostra dove sono.

**Etichette**:

- Il numero è quello del collo, come nella lista Excel. Un collo senza numero diventa "U1", "U2"… come sul packing list, e il programma lo dice prima di creare: quel numero cambia se cambi l'elenco. Per un numero fisso scrivilo nel passo 1.
- Se manca un peso o una misura c'è una riga da riempire a penna.
- Se il contenuto è lungo il testo diventa più piccolo; quello che non ci sta è contato, con "vedi packing list".
- Il codice quadrato si legge con la fotocamera di un telefono, senza internet: contiene lo stesso testo dell'etichetta.
- Le parole seguono la lingua del packing list.

**Vista per tablet**: nel programma completo apri **Impostazioni**, spunta **Mostra 'Vista per tablet' nell'ultimo passo di un mezzo** e premi **Salva Impostazioni**. **Crea** scrive allora un file `.html` per mezzo, da copiare sul tablet e aprire nel browser, senza internet. Mostra un collo alla volta nell'ordine di carico, con il suo posto nel disegno. Premi **Caricato** e passa al successivo. Le spunte restano su quel tablet e non tornano al programma. Alcuni tablet non aprono questi file o non ricordano le spunte: provalo prima di usarlo.

**Packing list**: con **Packing list** spuntato, **Crea** scrive un packing list per ogni mezzo che porta colli: "PACKING LIST 1" per il primo, "2" per il secondo, e così via. Ognuno è un PDF e un file Excel con lo stesso contenuto.

1. Sotto **Per la packing list** scrivi ciò che aggiunge l'ufficio: destinatario, destinazione finale, trasportatore, paese di origine, resa (Incoterms), numero fattura. **Tutti i dati** apre il resto: codice doganale, credito documentario, dettagli di consegna per ogni mezzo, e le righe di ordini, fatture o DDT. Un campo vuoto è stampato "N/A". I dati restano con la spedizione.
2. Per una lista in inglese, francese, spagnolo o tedesco, premi **Descrizioni** e scrivi il testo da stampare per ogni riga (vedi sotto).
3. In **Altro** scegli la **Pagina**: orizzontale o verticale. Il **Testo (pt)** parte da 12 in orizzontale e da 15 in verticale; cambialo da 8 a 18 quando una lista deve essere più grande o più piccola.
4. Lì scegli anche le **Colonne**: **Solite**, oppure una serie tua (vedi sotto).
5. Premi **Crea**.

Che cosa la lista prende dai colli:

- Numero, tipo, misure in centimetri e pesi. Un collo senza numero diventa "U1", "U2"…; senza tipo è "Sfuso" e la sua prima riga è la sua descrizione.
- Le righe di un collo sono numerate 21.1, 21.2…; una riga scritta in Excel una colonna più a destra sta dentro la riga sopra (21.1.1).
- I tag scritti nella colonna **Tag** del collo vanno nella colonna **Tag n.** così come sono. Vale anche per i tag tra parentesi in fondo a una riga della lista Excel, come "(HV-201, HV-202)".
- Un peso netto o lordo o una misura mancante è stampato "n/d", con una nota sotto la tabella. I totali sommano ciò che c'è; una tara mancante vale 0.
- Con il codice doganale si stampa la tabella di ordini e fatture; senza, o con **Spedizione nazionale**, la tabella dei DDT.

Le parole del packing list seguono la lingua del programma in italiano, inglese, francese, spagnolo e tedesco. Con l'arabo il packing list è in inglese.

**Colonne del packing list**: **Altro → Scegli colonne…** mostra le colonne della lista.

1. Togli il segno alle colonne da non stampare. Le descrizioni restano sempre, e devono restare almeno quattro colonne.
2. Sposta una colonna con le frecce: la prima riga è la prima colonna a sinistra.
3. Scrivi un altro titolo dove serve. Vale per la lingua della lista indicata lì; una casella vuota tiene il titolo solito.
4. Dai un nome alle colonne e premi **Salva e chiudi**. I prossimi packing list le usano finché non ne scegli altre. **Elimina** le toglie dall'elenco.

Senza la colonna **Tag n.** i tag sono stampati tra parentesi dopo la descrizione. La colonna del valore resta in fondo. Le colonne solite non si possono cambiare: puoi sempre tornare a quelle.

**Descrizioni nella lingua della lista**: il programma non traduce. **Descrizioni** mostra una volta ogni riga di descrizione della lista di carico, e accanto una casella per il testo da stampare sul packing list in inglese, francese, spagnolo o tedesco.

1. Scrivi il testo accanto alle righe che vuoi, e premi **Salva e chiudi**.
2. Da allora quella riga è stampata con il tuo testo, in questa spedizione e in tutte le successive. Maiuscole, accenti e spazi non contano; la quantità e i tag non fanno parte della riga.
3. Sotto una casella vuota il programma può mostrare **Simile, da controllare:** con il testo salvato per una riga quasi uguale, per esempio la stessa macchina con un altro numero di modello, e la riga da cui viene. **Usa** mette quel testo nella casella: correggilo lì. Non è mai stampato se non lo usi.
4. Se svuoti una casella che aveva un testo, il programma mostra **Salvato nel glossario:** con quel testo sotto la casella. **Usa** lo rimette. Una casella lasciata vuota è salvata vuota: **Salva e chiudi** toglie allora quel testo dal glossario.
5. **Chiudi senza salvare** chiude le descrizioni e lascia il glossario com'era.
6. Una riga lasciata vuota è stampata come scritta. Dopo aver creato le liste, il programma dice quante righe sono ancora così.

Con il programma in italiano la lista stampa le descrizioni come scritte. I testi restano in un file su questo PC. **Esporta glossario…** ne scrive una copia da portare su un altro PC. **Importa glossario…** prende le righe di una copia: aggiunge ciò che manca e non sostituisce mai un testo scritto qui.

**Colli ritirati in un altro luogo**: quando la lista di carico segna dei colli con il colore di un luogo di ritiro, il packing list li stampa dopo gli altri, sotto un titolo con il nome del luogo ("CARICO PRESSO: …"). Per avere una sola tabella nell'ordine del camion, togli la spunta a **Colli ritirati in un altro luogo sotto un titolo con il nome del luogo** in **Tutti i dati**.

**Copia con prezzi**: in **Tutti i dati** scrivi il **Valore della merce** di un camion accanto ai suoi dettagli di consegna, per esempio 12500,00 o 12.500,00. Il programma scrive allora un secondo packing list per quel camion, "… (con prezzi)". Ha una colonna in più, **Valore**, lasciata vuota accanto a ogni collo, e il valore della lista nella riga "TOTALE PL1:" sotto il totale. La valuta è quella di **La mia azienda**. Un valore che non si riesce a leggere è segnalato, e la copia non viene fatta.

Se il foglio cambia in Excel dopo il caricamento, compare un avviso con le differenze: **Aggiorna** le prende e lascia i colli dove sono.

**File e cartelle** (in **Strumenti**): lista di carico, cartella di uscita, seconda copia dei backup (rete o USB), cartella degli aggiornamenti.

**Salva file** (tre puntini accanto a una spedizione recente) e **Strumenti → Apri da file…** portano una spedizione su un altro PC. **Strumenti → Crea segnalazione problema** prepara un file zip da allegare a una e-mail; contiene anche la spedizione aperta.

## 1. Installazione

1. Fai doppio clic su `PackingOptimizer_Setup_v2.6.0.exe`. Non servono i diritti di amministratore.
2. Se Windows avvisa che l'editore è sconosciuto, scegli **Ulteriori informazioni → Esegui comunque**.
3. Segui le domande e apri il programma dal menu Start.

Disinstallando il programma i tuoi dati **restano** in `%LOCALAPPDATA%\PackingOptimizer`.

## 2. Il giro normale

1. **Libreria Casse** → Nuovo → scrivi misure interne, tara e portata → **Salva**.
2. **Libreria Oggetti** → Nuovo → misure, peso, vincoli → **Salva**.
3. **Nuova Spedizione** → scegli la cassa, aggiungi i colli (**Aggiungi**) → **Salva**.
4. Premi **Ottimizza**, scegli una soluzione, controlla con **Apri in 3D**.
5. Premi **Esporta PDF** e stampa il piano di carico.

## 3. Libreria Casse

- **Interno** è lo spazio utile. Le misure esterne si calcolano dagli spessori.
- **Gioco** è lo spazio da lasciare libero lungo ogni parete.
- Portata e peso lordo massimo non vengono mai superati dal calcolo.

## 4. Libreria Oggetti

- **Orientamento**: se il pezzo deve stare in piedi, lascia "Mantieni in piedi".
- **Appoggio**: quanta base deve essere sostenuta. "Solo sul fondo" non lo mette mai sopra altri colli.
- **Carico massimo sopra**: vuoto significa nessun limite.
- **Duplica** crea una copia da modificare. **Allega foto...** collega una foto di riferimento.
- La voce **DA RIVEDERE** indica un oggetto non ancora approvato: non entra nel calcolo.

## 5. Costruttore 3D

Per pezzi fatti di più parti: **Aggiungi forma**, scrivi misure e posizione, ruota di 90° o **Allinea** rispetto a
un'altra forma, poi **Salva**. L'oggetto finisce nella Libreria Oggetti, dove puoi completare i vincoli.

## 6. Importa da CAD

Nel Costruttore 3D premi **Importa da CAD**. Formati: STEP (`.stp`, `.step`), STL, OBJ.

1. Scegli il file. Con STL e OBJ scegli anche l'unità.
2. Controlla l'ingombro. Se il pezzo è coricato scegli **Y in alto**.
3. Scrivi nome e peso, poi **Salva in libreria**.

I file Inventor vanno prima esportati in STEP: vedi [Esportare da Inventor](CAD_EXPORT.md).

## 7. Foto → 3D

1. Fotografa il pezzo di fronte, di lato o dall'alto su uno sfondo uniforme.
2. Scrivi **una misura nota** e premi **Analizza**.
3. Controlla ogni misura. L'etichetta dice da dove viene:
   **Misurata**, **Inserita** (scritta da te), **Stimata** (approssimativa), **Sconosciuta** (la devi scrivere).
4. Spunta "Ho controllato le misure" e premi **Approva e salva**, oppure **Salva da rivedere**.

Le misure ricavate da foto sono stime: misura il pezzo prima di chiudere una cassa stretta.

## 8. Ottimizzazione

Il programma prova molte disposizioni e mostra le migliori. **Non è garantito l'ottimo.**
"Parziale" significa che qualche collo resta fuori: il motivo è scritto sotto.
**Annulla calcolo** ferma la ricerca.

Nella vista 3D: trascina per ruotare, rotella per lo zoom, clic per scegliere un collo, **Isola** per vedere solo quello.

## 9. Piano di carico PDF

Contiene dati della cassa, lista materiali, peso e baricentro, sequenza di carico numerata e viste.
In fondo a ogni pagina ci sono i dati aziendali, il logo e il numero di pagina, come nella lista Excel esportata.
Carica nell'ordine dei numeri. Se il file è già aperto, chiudilo prima di salvarlo di nuovo.

## 10. Progetti

**Progetti** mostra le spedizioni salvate: cercale, riaprile, duplicale e ricalcola.

## 11. Impostazioni e copie di sicurezza

In **Impostazioni** regoli le tolleranze e crei un backup. I backup sono in
`%LOCALAPPDATA%\PackingOptimizer\backups`.

### Password delle impostazioni

All'inizio non c'è nessuna password. Per metterne una:

1. Apri **Impostazioni**, riquadro **Password delle impostazioni**.
2. Scrivi la password due volte (almeno 4 caratteri) e premi **Imposta password**.

Da quel momento il programma la chiede ogni volta che apri **Impostazioni**, oppure **File e cartelle** in **Strumenti**. Nello stesso riquadro la cambi o la togli.

La password evita modifiche per sbaglio; non è una protezione contro chi sa aprire i file del programma.

**Password dimenticata:** chiudi il programma, apri con il Blocco note `%LOCALAPPDATA%\PackingOptimizer\config\settings.json`, cancella il testo tra le virgolette dopo `"settingsPassword":` (devono restare `""`), salva e riapri il programma.

### Temi e colori

Scegli il tema in **Strumenti** (nel programma completo, dall'elenco in alto a destra): **Chiaro**, **Scuro**, **Oceano**, **Foresta**, **Sabbia**, **Grafite** o **Alto contrasto**. I colori cambiano subito e la scelta resta salvata.

Per avere colori tuoi, premi **Strumenti → Temi e componenti**:

1. Scegli il tema da cui partire.
2. Sotto **I miei colori** scegli sfondo, riquadri, testo, fascia a sinistra e pulsanti principali: clicca un campione o scrivi le sei cifre di un colore, per esempio 1F5FA8. Il programma li mostra mentre scegli.
3. Premi **Salva**. Nell'elenco dei temi sono **I miei colori**. **Annulla** torna al tema in uso.

Un testo che non si leggerebbe sui colori scelti viene schiarito o scurito da solo. Il colore di **La mia azienda** va sui pulsanti dei temi del programma, tranne **Alto contrasto**. **I miei colori** e i temi dei componenti aggiuntivi tengono i loro.

### Componenti aggiuntivi

Un componente aggiuntivo è un file, `.poaddon`, che aggiunge cose al programma: temi, misure di camion, oggetti, casse, colonne del packing list e lingue. Contiene solo dati, mai programmi. I componenti stanno con i tuoi dati e un aggiornamento non li tocca.

- **Importa file…** in **Temi e componenti** legge il file, mostra che cosa contiene e chiede conferma prima di aggiungerlo. Un file con un errore è rifiutato, e il programma dice dov'è l'errore. Un componente con lo stesso nome sostituisce quello di prima.
- **Spegni** toglie le sue cose senza cancellarlo; **Accendi** le riporta. **Togli** lo cancella da questo PC.
- Gli oggetti e le casse che hai già non sono mai sostituiti. Quando un componente è spento o tolto, gli oggetti e le casse che hai modificato restano, e così le casse usate da una spedizione o con un prezzo.
- **Crea un componente**: scrivi un nome, segna che cosa metterci (i tuoi colori, le tue misure di camion, le tue colonne del packing list, una categoria di oggetti o di casse) e premi **Salva componente…**. Importa il file su un altro PC.
- **File per una nuova lingua…** scrive un file con tutti i testi del programma in italiano e in inglese. Cambia i testi inglesi nella nuova lingua, il nome e il codice della lingua (`"culture"`), e importalo. Un testo che manca resta in inglese. Lascia come sono le parti tra parentesi graffe, come `{0}`.

### Aggiornamenti

All'avvio il programma guarda se c'è una versione nuova e lo dice; non installa niente da solo. Si può togliere la spunta nelle **Impostazioni**.

1. Premi **Strumenti → Cerca aggiornamenti** (nel programma completo: **Impostazioni**, riquadro **Aggiornamenti**). Se c'è una versione nuova, il programma chiede conferma.
2. Confermando, fa una copia di sicurezza, scarica l'installazione, ne controlla la firma, si chiude, si aggiorna e si riapre.
3. Se ci sono solo oggetti nuovi per la libreria, li mostra da controllare: non serve reinstallare.

I dati salvati non vengono toccati. Un file senza la firma di chi pubblica il programma viene rifiutato.

## 12. Cosa il programma NON fa

Non verifica la resistenza della cassa, il fissaggio del carico, gli urti del trasporto né i mezzi di sollevamento.
La responsabilità del carico resta dell'operatore.

## 13. Se qualcosa non va

- La vista 3D non parte: aggiorna il driver della scheda video. Il resto del programma funziona.
- Un collo non viene caricato: leggi il motivo nella finestra di ottimizzazione.
- Errore inatteso: chiudi, riapri e invia al responsabile i file in
  `%LOCALAPPDATA%\PackingOptimizer\logs`.
