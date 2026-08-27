# 🚀 Installazione (Release Pre-compilata)

Se stai utilizzando una release ufficiale di `am8xControl` (con i moduli `.jar` già pre-compilati e firmati con un certificato self-signed), segui attentamente questa guida per installare e autorizzare correttamente il modulo nel tuo ambiente Niagara Workbench.

---

## 0. Aggiornamento da una 3.x

Se sulla station c'è già una 3.x, **fai una copia del `config.bog` prima di sostituire i jar.**

```
<station home>/stations/<NomeStation>/config.bog
```

Nella 4.0 il servizio è passato da `BComponent` a `BAbstractService` — cambio necessario perché il componente potesse andare in fault e mostrare l'errore nell'albero. È una modifica additiva ed è stata verificata: caricando un `config.bog` scritto dalla 3.1.1, la configurazione del servizio, l'albero Modbus e il discovery report vengono conservati, e i cinque slot nuovi (`status`, `faultCause`, `enabled`, `displayNameFormat`, `moduleVersion`) compaiono con i valori di default. Anche il ritorno alla 3.1.1 funziona: gli slot che il codice vecchio non conosce vengono semplicemente ignorati.

Il test però è stato fatto su una station di prova con due centrali e 24 dispositivi, senza modifiche manuali all'albero. Su un impianto grande, o dove qualcuno abbia aggiunto link ed estensioni a mano, la copia di sicurezza resta la mossa giusta.

**Come aggiornare:**

1. Copia il `config.bog` da qualche parte al sicuro.
2. Ferma la station (su Windows il servizio tiene aperti i jar dei moduli: finché gira, la copia fallisce).
3. Sostituisci `am8xControl-rt.jar` e `am8xControl-wb.jar` nella cartella `modules`.
4. Riavvia la station e apri il servizio: la property `moduleVersion` deve riportare la versione e il commit della build che hai appena installato.

---

## 1. Importazione del Certificato nel User Trust Store

Poiché i moduli sono firmati con un certificato *self-signed* (autofirmato), Niagara bloccherà l'esecuzione dei moduli a meno che tu non importi il certificato di firma all'interno del tuo **User Trust Store**.

1. Avvia il tuo **Niagara Workbench**.
2. Apri la connessione alla **Platform** (es. _localhost_ Platform).
3. Vai in **Certificate Management** (Gestione Certificati).
4. Seleziona la scheda **User Trust Store**.
5. Clicca sul pulsante **Import** in basso.
6. Seleziona il file del certificato (solitamente allegato alla release, es. `code.pem` o `cert.pem`).
7. Conferma l'importazione. Ora Niagara si fiderà dei moduli firmati con questo certificato.

---

## 2. Installazione dei Moduli (.jar)

Una volta importato il certificato, puoi procedere all'installazione dei moduli fisici:

1. Scarica dalla [pagina della release](https://github.com/zEhmsy/am8xControl/releases/latest) i due file JAR allegati:
   - `am8xControl-rt.jar`
   - `am8xControl-wb.jar`
2. Chiudi il Niagara Workbench e **ferma il demone Niagara**. Non è un consiglio di prudenza: a demone acceso Windows tiene aperti i jar dei moduli e la copia fallisce con un errore di accesso.
3. Copia entrambi i file `.jar` all'interno della cartella `modules` della tua installazione Niagara.
   - *Percorso tipico su Windows:* `C:\Niagara\Niagara-4.15.x.x\modules\`
4. (Opzionale, per installazione su JACE/Edge) Se devi usare il modulo su un dispositivo target:
   - Usa il **Software Manager** dalla Platform del dispositivo remoto.
   - Seleziona i moduli `am8xControl-rt` (ed eventualmente `-wb` se serve interfaccia locale, anche se solitamente basta `-rt` sul controller) e procedi con il Commit.

---

## 3. Riavvio e Verifica

1. Avvia nuovamente il **Niagara Workbench** (ed eventuali Station interessate).
2. Apri la **Palette Sidebar** (`Ctrl+O` o `Window > Sidebars > Palette`).
3. Cerca la palette `am8xControl`.
   - Se la palette si apre correttamente e vedi i componenti all'interno, l'installazione e la validazione della firma sono andate a buon fine.
   - Se ricevi un errore di firma o "Untrusted certificate", torna al Punto 1 e assicurati che il certificato sia correttamente presente nel *User Trust Store*.

---

## 4. Guida all'Utilizzo (Workflow)

Una volta installato il modulo, ecco come importare la topologia della centrale antincendio all'interno della tua station:

1. **Aggiunta del Servizio:**
   - Apri la tua **Station**.
   - Dalla palette `am8xControl`, trascina il servizio `Am8xImportService` sotto la cartella `/Services` (o un'altra posizione a tua scelta) della tua Station.

2. **Avvio del Manager:**
   - Fai doppio clic sul servizio `Am8xImportService` appena inserito per aprire la relativa vista **Manager** (si aprirà automaticamente in modalità *Learn*).

3. **Discovery e Importazione XML:**
   - Clicca sul pulsante **Discover** in basso nella toolbar.
   - Apparirà un popup di configurazione. Clicca su **PC...** per caricare il file XML generato dal tool di configurazione della centrale AM-8200N.
   - Seleziona il **Tipo Device** dal menu a tendina (vedi sotto): `ModbusTcp` (default) oppure `ModbusGateway`.
   - Nello stesso popup, imposta l'**IP Modbus** della centrale, la **Porta** (di default 502) e il **Device Address Start** (indirizzo slave Modbus di partenza, default 101).
   - Clicca **OK**. Il file verrà caricato sulla station e il sistema leggerà automaticamente tutta la topologia (centrali, loop, sensori e sottomoduli M720).
   - Dalla 4.0 il discover è un **job Niagara**: sopra la tabella compare una barra con la percentuale e il pulsante di annullamento. Non serve più attendere a occhio, e un import lungo non lascia la tabella vuota. Il job è visibile anche sotto `/Services/JobService`.
   - Se qualcosa va storto (XML illeggibile, `/Drivers` assente, rete Modbus non creabile), il servizio va **in fault**: nell'albero appare in rosso con la causa leggibile nella property `faultCause`. Torna normale da solo al primo import riuscito.

   > **Tipo Device — `ModbusTcp` vs `ModbusGateway`**
   >
   > | Scelta | Rete creata | Device creati | Quando usarla |
   > |--------|-------------|---------------|----------------|
   > | **ModbusTcp** (default) | `BModbusTcpNetwork` | `BModbusTcpDevice` (IP/porta su ogni device) | Ogni centrale ha un proprio endpoint TCP dedicato |
   > | **ModbusGateway** | `BModbusTcpGateway` | `BModbusTcpGatewayDevice` (IP/porta condivisi dalla rete, device indirizzati per `deviceAddress`) | Più centrali dietro un unico gateway Modbus |
   >
   > I point creati sotto `points/` sono identici nei due casi. La creazione della rete è **IP-aware**: reti su IP diversi convivono senza problemi; se invece esiste già una rete sullo **stesso IP ma di tipo diverso**, l'import si interrompe con un messaggio di **Topology Conflict** invece di sovrascrivere la rete esistente.

4. **Revisione dei Dispositivi:**
   - Nel pannello superiore (Learn pane) apparirà un albero con le centrali trovate e, sotto ognuna, i relativi dispositivi ordinati per Loop e Posizione.
   - Puoi **selezionare/deselezionare** singoli dispositivi tramite l'apposita casella per decidere cosa importare nel database Niagara.
   - Cliccando su **Edit Device** (oppure facendo doppio clic sulla cella della tabella), puoi rinominare l'etichetta del dispositivo, assegnarlo a una zona diversa o modificare manualmente gli indirizzi dei registri di Stato e Analogico pre-calcolati.

5. **Commit nel Database Modbus:**
   - Una volta verificata la lista, clicca su **Commit** nella toolbar.
   - Il modulo eseguirà automaticamente le seguenti operazioni:
     - Creerà (o riuserà, in base all'IP) una rete `ModbusTcpNetwork` o `ModbusTcpGateway` sotto `/Drivers`, secondo il Tipo Device scelto.
     - Creerà un device speciale chiamato **CENTRALE** contenente i comandi generali (Silenzia, Reset, ecc.) e gli allarmi di tutte le zone.
     - Creerà un device specifico (`ModbusTcpDevice` o `ModbusTcpGatewayDevice`) per ogni centrale fisica importata.
     - Genererà l'albero completo per ogni Loop, inserendo i **Point Modbus** con gli indirizzi calcolati automaticamente per lo stato (Enum) e la misurazione (Numeric, letta come **signed integer** così la centrale che risponde `-1` sui registri non programmati viene interpretata correttamente), collegandoli logicamente.

A questo punto la rete Modbus sarà configurata in modo esatto e basterà avviarla per avviare il polling dalla rete antincendio!

---

## 5. Dopo l'import: tag, hierarchy e display name

Queste tre cose sono novità della 4.0 e non richiedono di rifare l'import: valgono anche su un albero già esistente.

### Tag `am8x`

Ogni punto importato porta i tag `am8x:panel`, `am8x:loop`, `am8x:position`, `am8x:channel`, `am8x:zone`, `am8x:deviceType` e `am8x:kind`. Sono **impliciti**, cioè calcolati al volo dal nome dello slot e dalla posizione nell'albero: non occupano spazio nel `config.bog` e non restano disallineati se un punto viene rinominato. Li trovi nella scheda *Tags* del property sheet e sono interrogabili da qualunque strumento che usi i tag Niagara.

Perché funzionino, trascina **`Am8xTagDictionary`** dalla palette `am8xControl` dentro `/Services/TagDictionaryService`. Essendo calcolati, i tag compaiono anche sugli alberi importati con versioni precedenti del modulo: non serve rifare l'import.

### Hierarchy

Nella palette ci sono due hierarchy pronte, da trascinare in `/Services/HierarchyService`. Non richiedono configurazione, ma **richiedono che `Am8xTagDictionary` sia già installato**: senza quello i tag `am8x:*` non esistono e le hierarchy restano vuote.

| Hierarchy | Struttura | Quando usarla |
|---|---|---|
| **`AM8x_PerCentrale`** | centrale → loop → zona → dispositivo | Consigliata con **più centrali**: i numeri di zona si ripetono fra centrali diverse, e una gerarchia che parte dalla zona le fonderebbe in un nodo solo |
| **`AM8x_PerZona`** | zona → dispositivo | Variante piatta per impianti a **centrale singola**, dove il livello centrale aggiungerebbe solo un nodo inutile |

> ⚠️ **Punti senza zona.** Il tag `am8x:zone` viene emesso solo se il dispositivo ha un indirizzo di zona. Un punto che ne è privo **non compare in nessuna delle due hierarchy**, e lo fa in silenzio: nessun errore, nessun fault. Resta comunque raggiungibile normalmente nell'albero del driver Modbus. Se sul tuo impianto il caso è frequente, [segnalalo in una issue](https://github.com/zEhmsy/am8xControl/issues): un livello di raccolta "senza zona" è fattibile, ma non sappiamo ancora quanto serva sui dati reali.

### Display name

Il nome dello slot resta canonico e stabile (`L01S002`) — è necessario perché un re-import ritrovi il punto invece di crearne un doppione. Accanto, nell'albero, viene mostrata l'etichetta del dispositivo.

Il formato si configura nella property `displayNameFormat` del servizio, con i segnaposto `%name%`, `%deviceLabel%`, `%loop%` e `%zone%`. Il default è `%name% — %deviceLabel%`. Per applicare un formato nuovo a un albero già importato, senza rifare l'import, invoca l'action **`applyDisplayNames`** sul servizio (tasto destro → Actions): gira come job, quindi con avanzamento e possibilità di annullare.

> Le etichette che contengono il carattere `%` vengono gestite correttamente: il testo dell'utente è protetto, non viene interpretato come espressione.

