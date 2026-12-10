---
title: Creare e gestire flussi di lavoro in uscita
description: Scopri come creare flussi di lavoro in uscita, scrivere e visualizzare in anteprima e-mail di punti di contatto personalizzate e rivedere l’estensione in [!DNL Adobe Marketo Qualifier].
feature: Agentic AI, Sales Insights, Account Journeys
role: User
TQID: 'https://experienceleague.adobe.com/n3FbuiM2zF9QSqaKx1bhBSdbsf-w7vEsEGjCQTBo3g4'
product_v2:
  - id: d98caee2-fd67-486e-9513-36435358ebff
    internal-label: Marketo Qualifier
feature_v2:
  - id: abf46024-b86e-4240-96ee-3f23636dfc27
    internal-label: Outbound Workflows
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: beb7a3c1-66ab-4786-b879-7621375b3c40
    internal-label: Email marketing
source-git-commit: 92d32a16dfd0db17d152b5c50deea23c08e0c55f
workflow-type: tm+mt
source-wordcount: '5279'
ht-degree: 0%
---

# Flussi di lavoro in uscita

Un flusso di lavoro in uscita è una cadenza di estensione guidata da un obiettivo. Puoi definire l’obiettivo e i criteri di targeting. L&#39;intelligenza artificiale propone quindi una cadenza multitouch. Scrivi tu stesso il contenuto dell’e-mail, utilizza sezioni scritte con IA o combina entrambe. Prima di attivare la cadenza, rivedi e approva ogni e-mail.

Per sfogliare i flussi di lavoro, seleziona **[!UICONTROL Flussi di lavoro in uscita]** nell&#39;area di navigazione a sinistra.

![Pagina di destinazione dei flussi di lavoro in uscita con la scheda Sfoglia e la tabella dei flussi di lavoro](assets/outbound-workflows-default.png){width="800" zoomable="yes"}

Un flusso di lavoro in uscita collega quattro elementi:

* **Obiettivo**: il risultato desiderato dall&#39;estensione, ad esempio la prenotazione di una chiamata di individuazione o l&#39;aumento della registrazione dell&#39;evento.
* **Filtri di targeting**—Condizioni che determinano quali potenziali clienti sono idonei.
* **Cadenza punto di contatto**: sequenza ordinata di passaggi di e-mail, telefonata e LinkedIn InMail.
* **Contenuto e-mail personalizzato**: è stata corretta la copia, i token di personalizzazione, le domande sui dati e le sezioni scritte da IA che vengono risolte per ogni potenziale cliente.

L’intelligenza artificiale utilizza l’obiettivo di suggerire filtri di targeting, progettare la cadenza, redigere i prompt dei punti di contatto e personalizzare ogni e-mail generata.

## Concetti chiave

| Concetto | Descrizione |
| --- | --- |
| **Flusso di lavoro in uscita** | Un’attività in uscita riutilizzabile definita da un obiettivo, da filtri di targeting, cadenza e impostazioni. |
| **Obiettivo** | Cosa dovrebbe fare la sensibilizzazione. |
| **Punto di contatto** | Un passaggio nella cadenza (e-mail, chiamata telefonica o LinkedInMail), pianificato in relazione all’iscrizione. |
| **Contenuto punto di contatto** | L’oggetto e il corpo configurati per un passaggio e-mail, inclusi testo fisso, token di personalizzazione, domande sui dati e istruzioni AI. |
| **Token Personalization** | Segnaposto per un campo CRM o Marketo, con testo predefinito facoltativo se il prospect non ha alcun valore. |
| **Domanda dati** | Una domanda la cui risposta viene recuperata dai dati Marketo del potenziale cliente e inserita nell’e-mail. |
| **Istruzione AI** | Le istruzioni per una sezione specifica che AI scrive per ogni prospect, mentre il testo esterno all’istruzione rimane come scritto. |
| **Anteprima** | Un esempio di e-mail generato per un prospect selezionato in modo da poter controllare il punto di contatto prima di aggiungere i potenziali clienti. La visualizzazione in anteprima non invia un’e-mail o registra il potenziale cliente. |
| **Cadenza** | La sequenza completa dei punti di contatto: quanti, in quale ordine e in quali giorni. |
| **Filtro di targeting** | Condizione che limita il flusso di lavoro in uscita a un sottoinsieme di potenziali clienti. |
| **Bozza** | Un’e-mail generata non ancora approvata. Ogni bozza mostra se ha superato tutti i controlli di qualità o se necessita di modifiche. |
| **Controlli di qualità** | Prima dell’approvazione, controlla che le bozze generate siano valutate rispetto a istruzioni, qualità di scrittura e formattazione. |
| **Motivazione** | Spiegazione dell’intelligenza artificiale di come ha scritto una determinata e-mail, inclusi i segnali e le origini dati utilizzati. |
| **Iscrizione** | Approvazione delle bozze di un potenziale cliente, che attiva la cadenza e mette in coda le e-mail da inviare durante la finestra di invio del flusso di lavoro in uscita. |

Le sezioni seguenti spiegano come creare un flusso di lavoro in uscita, esaminare le e-mail generate, approvare i potenziali clienti e gestire i flussi di lavoro in uscita.

## Creare un flusso di lavoro in uscita

L’esperienza di configurazione compatta organizza la configurazione del flusso di lavoro intorno a obiettivo, targeting, punti di contatto e impostazioni. Utilizza la navigazione della sezione per spostarti tra di essi. Per generare le e-mail, salva il flusso di lavoro e aggiungi i potenziali clienti.

1. Nel menu di navigazione a sinistra, seleziona **[!UICONTROL Flussi di lavoro in uscita]**.
1. Nella scheda **[!UICONTROL Sfoglia]**, seleziona **[!UICONTROL + Crea flusso di lavoro in uscita]** nell&#39;angolo superiore destro.

Gli amministratori possono assegnare il flusso di lavoro in uscita a un membro del team anziché all’amministratore. Prima di avviare il flusso di lavoro, seleziona **[!UICONTROL Assegna utente]** dal menu a discesa e scegli l&#39;utente assegnato.

### Definire l’obiettivo {#step-1-define-your-goal}

L’obiettivo definisce il risultato previsto e guida il targeting, la cadenza e la generazione di e-mail.

1. Per scrivere il tuo obiettivo, seleziona **[!UICONTROL Inizia da zero]** oppure per utilizzare un modello salvato, seleziona **[!UICONTROL Inizia da modello]**.

1. Seleziona uno dei **[!UICONTROL obiettivi consigliati]** corrispondenti alla tua azienda. Ogni raccomandazione include una breve spiegazione del perché. Per completare l’obiettivo, seleziona un consiglio. Per sfogliare l&#39;intero set di consigli, seleziona **[!UICONTROL Visualizza tutti]** oppure inserisci un obiettivo personalizzato. Puoi anche scegliere dall&#39;elenco **[!UICONTROL Obiettivi popolari]**.
1. Continua con il targeting.

Indica un risultato specifico nell’obiettivo. Ad esempio, immettere `Book a 15-minute discovery call with marketing leaders evaluating campaign automation` anziché `Promote campaign automation`.

L’intelligenza artificiale mantiene i requisiti dell’obiettivo esattamente nei punti di contatto generati. Includi frasi esatte, righe di apertura o chiusura necessarie, sessioni e date denominate o una struttura specifica quando il contenuto generato deve mantenerle.

### Configurare i filtri di targeting {#step-2-configure-targeting-filters}

I filtri di targeting definiscono quali potenziali clienti sono idonei. Quando si aggiungono i potenziali clienti in un secondo momento, nell&#39;elenco di selezione vengono visualizzati solo i potenziali clienti che corrispondono a questi filtri.

Descrivi i lead o contatti del CRM che desideri raggiungere in linguaggio semplice. Immettere ad esempio `Contacts with open opportunities closing in the next 30 days` o utilizzare un prompt di esempio predefinito. [!DNL Adobe Marketo Qualifier] converte la descrizione in filtri che è possibile rivedere e modificare prima di salvare. Se parte della descrizione non può essere convertita in un filtro, viene contrassegnata in modo da poter rivedere la condizione anziché ignorarla inconsapevolmente.

Il generatore di filtri utilizza la stessa esperienza dei [filtri degli elementi di rilievo marketing](prospects.md#filter-by-marketing-highlights) nella pagina Prospect. Utilizzala per aggiungere, modificare o cancellare condizioni.

1. Esamina i filtri generati dalla descrizione oppure seleziona un filtro per aggiungere manualmente una condizione.
1. Scegli l’operatore e inserisci o seleziona i valori per ciascuna condizione.
1. Aggiungi, modifica o cancella condizioni per perfezionare il pubblico.
1. Seleziona **[!UICONTROL Anteprima lead]** o **[!UICONTROL Anteprima contatti]** per vedere quali potenziali corrispondono.
1. Rivedi l’anteprima e, se necessario, regola i filtri prima di continuare con i punti di contatto.

Il targeting può utilizzare il tipo di attività, il punteggio, la valutazione e altri attributi disponibili. Combinare i criteri con [!DNL AND] o [!DNL OR] e utilizzare operatori quali è uguale a, contiene, maggiore di, minore di e tra.

Ogni filtro dagli elenchi **[!UICONTROL Lead]** e **[!UICONTROL Contatti]** può essere utilizzato nel targeting, inclusi i campi account, opportunità, record collegati e numero, lo stato del flusso di lavoro e le categorie di contatto. Gli amministratori scelgono i campi CRM filtrabili in [inbound mapping](integrations.md#map-crm-fields-inbound-mapping).

Tutti i filtri di targeting vengono salvati con il flusso di lavoro e applicati automaticamente quando aggiungi dei potenziali clienti. [I suggerimenti dell&#39;agente](tasks.md#agent-suggestions) utilizzano lo stesso set completo di filtri, pertanto i potenziali clienti consigliati corrispondono ai criteri di targeting.

### Ottieni consigli da approfondimenti marketing {#automatically-enroll-prospects-from-marketing-highlights}

Un flusso di lavoro in uscita può valutare i lead e l’attività da Marketing Highlights in base ai relativi criteri di targeting. Invia lead da una campagna avanzata in batch o trigger con il passaggio di flusso **[!UICONTROL Invia a Marketo Qualifier]** in [!DNL Marketo Engage]. Consulta [Configurare le caratteristiche di marketing](marketing-highlights-setup.md).

Quando i criteri corrispondono, [!DNL Marketo Qualifier] risolve il proprietario del lead da Salesforce o Microsoft Dynamics 365 e consiglia il lead solo al rappresentante assegnato. I lead non vengono iscritti automaticamente.

I consigli seguono questa sequenza:

1. Il rappresentante definisce i criteri di targeting del flusso di lavoro.
1. Arriva un lead in Marketing Highlights da una campagna Marketo Engage Smart.
1. Marketo Qualifier confronta il lead con il proprietario del sistema di gestione delle relazioni con i clienti e valuta il lead e l’attività rispetto ai flussi di lavoro idonei del proprietario.
1. Quando i criteri corrispondono, il proprietario assegnato riceve un consiglio in **[!UICONTROL Attività]** > **[!UICONTROL Suggerimenti agente]**.
1. Il proprietario assegnato esamina il prospect consigliato e le e-mail generate, quindi [approva e iscrive il prospect](#approve-and-enroll-prospects) prima dell&#39;inizio dell&#39;estensione.

Se un altro rappresentante sta già contattando il prospect, [!DNL Marketo Qualifier] visualizza un avviso prima dell&#39;avvio dell&#39;outreach duplicato.

### Configurare i punti di contatto {#step-3-generate-and-review-touchpoints}

Dopo aver configurato il targeting, l’intelligenza artificiale analizza l’obiettivo e i criteri di targeting, definisce la cadenza e suggerisce il contenuto per ogni punto di contatto. La cadenza può includere passaggi e-mail, telefonata e LinkedInMail.

Per configurare un&#39;e-mail durante la creazione del flusso di lavoro, apri **[!UICONTROL Punti di contatto]**, seleziona il relativo passaggio nella sequenza e seleziona **[!UICONTROL Modifica]**. Per modificare un flusso di lavoro esistente, apri **[!UICONTROL Configurazioni]** > **[!UICONTROL Obiettivi e punti di contatto]** e seleziona il passaggio e-mail.

![Editor punti di contatto con un oggetto, una copia fissa, un token CRM con testo predefinito, un&#39;istruzione AI e un collegamento di prenotazione](assets/touchpoint-editor-content.png){width="800" zoomable="yes"}

L&#39;editor consente di controllare quali parti rimangono fisse e quali cambiano per ciascun prospect:

| Contenuti | Cosa succede per ogni potenziale cliente |
| --- | --- |
| Testo fisso | La sua formulazione rimane come scritta. |
| Token Personalization | Il valore del campo CRM o Marketo selezionato sostituisce il token oppure, se manca il valore, viene utilizzato il relativo testo predefinito. |
| Domanda sui dati | La risposta dai dati Marketo del potenziale cliente viene inserita nell’e-mail. |
| Istruzione AI | AI scrive la sezione delimitata utilizzando le istruzioni e il contesto del prospect disponibile. |
| Collegamento prenotazione | Il collegamento di prenotazione configurato viene inserito con il testo di visualizzazione scelto. |

Un’e-mail senza istruzioni di intelligenza artificiale è un’e-mail statica: il suo corpo mantiene la formulazione, con i segnaposto di personalizzazione compilati. Non esiste un’impostazione separata per l’e-mail statica. Un soggetto vuoto viene gestito separatamente: AI scrive una riga dell’oggetto per ogni potenziale cliente anche quando hai scritto tu stesso il corpo.

Per visualizzare una spiegazione interattiva dell&#39;editor senza modificare il contenuto, espandere **[!UICONTROL Visualizza come funziona]**.

#### Scrivi l’oggetto e il corpo

1. Per utilizzare un oggetto personalizzato, immetterlo in **[!UICONTROL Oggetto]**.

   Puoi includere i token di personalizzazione nell’oggetto. Lascia vuoto l’oggetto se vuoi che AI lo scriva per ogni potenziale cliente.

1. Immettere il corpo del testo che si desidera mantenere invariato.
1. Utilizza la barra degli strumenti di formattazione per applicare enfasi, elenchi, allineamento o collegamenti.
1. Aggiungi token di personalizzazione, domande sui dati o sezioni scritte da IA in cui il contenuto dovrebbe variare.

La firma e-mail configurata in [Impostazioni profilo](profile-settings.md#email-settings) viene aggiunta automaticamente. Evita di digitare la stessa firma in ogni punto di contatto.

#### Inserire token di personalizzazione e testo di fallback

Utilizza i token per i valori già esistenti in CRM o Marketo, anziché richiedere ad AI di inventare un nome, un titolo o un’azienda.

1. Posizionare il cursore nel punto in cui il valore dovrebbe comparire nell&#39;oggetto o nel corpo.
1. Select **[!UICONTROL Personalizza]**, quindi scegli **[!UICONTROL CRM]** o **[!UICONTROL Marketo]**.
1. Cerca o sfoglia i campi disponibili e seleziona un token.

   I campi CRM sono raggruppati per oggetto di origine, inclusi **[!UICONTROL Lead]**, **[!UICONTROL Contact]** e **[!UICONTROL Account]**. Controllare l&#39;origine quando più oggetti hanno campi con lo stesso nome.

1. Per gestire un valore di campo mancante, immettere il testo di fallback in **[!UICONTROL Valore predefinito]** e selezionare **[!UICONTROL Aggiungi valore predefinito]**.

   Ad esempio, utilizza `there` come valore predefinito per un token di nome in modo che il messaggio di saluto indichi `Hello there,` quando il nome risulta mancante.

   ![Editor di valori predefiniti per un token di nome CRM con testo di fallback](assets/touchpoint-token-fallback.png){width="800" zoomable="yes"}

1. Per cambiare il fallback in un secondo momento, seleziona il token inserito, modifica **[!UICONTROL Valore predefinito]** e seleziona **[!UICONTROL Aggiorna]**.

È inoltre possibile digitare `/` nell&#39;oggetto o nel corpo per aprire l&#39;inserimento del token.

Per i lead, i token di contatto e di account utilizzano i record collegati del lead. Ad esempio, utilizza un token di qualifica del contatto per personalizzare l’e-mail di un lead con il ruolo del contatto collegato. I token CRM per i campi che si collegano a un altro record inseriscono il nome del record, ad esempio il nome della campagna, anziché il relativo ID.

#### Inserire una domanda di dati

Utilizza una domanda sui dati quando hai bisogno di una risposta sull’attività Marketo del potenziale cliente, anziché su un singolo campo memorizzato. Ad esempio, chiedi informazioni sul coinvolgimento significativo più recente del potenziale cliente o sull’ultimo evento a cui ha partecipato.

1. Posiziona il cursore nel punto in cui deve comparire la risposta e seleziona **[!UICONTROL Personalizza]** > **[!UICONTROL Marketo]**.

   ![Menu di personalizzazione di Marketo con domande sui dati suggerite e l&#39;opzione Scrivi la tua domanda](assets/touchpoint-marketo-questions.png){width="800" zoomable="yes"}

1. Select ha suggerito una domanda, ad esempio **[!UICONTROL Recente]**, oppure selezionare **[!UICONTROL Scrivi la domanda]** e digita la domanda nel segnaposto inserito.
1. Visualizza in anteprima il punto di contatto per i potenziali clienti con e senza attività rilevanti prima di utilizzare la risposta in outreach.

Conserva la copia circostante appropriata per la risposta. Una domanda inserisce una risposta nella posizione corretta; utilizza un’istruzione AI invece di quando desideri che AI scriva una frase o un paragrafo completo.

#### Aggiungere sezioni scritte da IA

Utilizza le istruzioni AI solo per le parti che devono essere scritte per ogni potenziale cliente. Conserva la dicitura approvata al di fuori delle istruzioni.

1. Per aggiungere una nuova istruzione, posizionare il cursore nel corpo e selezionare **[!UICONTROL Scrivi con IA]**.
1. Immetti cosa deve scrivere AI nella sezione evidenziata.

   Ad esempio, immettere `Write one brief sentence about lead qualification for a software marketing leader. Use no claims about recent activity.`

1. Per trasformare il testo esistente in un&#39;istruzione, selezionare il testo e selezionare **[!UICONTROL Scrivi con IA]**.
1. Visualizza l’anteprima del messaggio e-mail per controllare sia la sezione scritta con IA che la copia fissa intorno a essa.

L’editor mostra un conteggio dei token di personalizzazione e delle istruzioni AI sotto il corpo. Utilizza l’evidenziazione e i conteggi per verificare che il testo che intendi inviare letteralmente non sia stato contrassegnato come istruzione AI.

Per modificare le istruzioni di scrittura condivise, seleziona **[!UICONTROL Personalizza stile di scrittura]** sopra la sequenza, quindi apri **[!UICONTROL Istruzioni e-mail]** nelle impostazioni del profilo. Vedi [Contesto di bozza e-mail](profile-settings.md#email-drafting-context).

#### Inserisci il collegamento per la prenotazione

Configura il collegamento di prenotazione in [Impostazioni profilo](profile-settings.md#calendar-configuration) prima di utilizzarlo in outreach.

1. Posizionare il cursore nel punto desiderato per il collegamento e selezionare **[!UICONTROL Inserisci collegamento prenotazione]**.
1. In **[!UICONTROL Visualizza come]** immettere il testo che il destinatario deve visualizzare.

   Immettere ad esempio `Explore lead qualification together` o lasciare vuoto il campo per utilizzare **[!UICONTROL Registrare una riunione]**.

1. Select **[!UICONTROL Aggiungi etichetta]**.

Per modificare il testo in un secondo momento, seleziona il segnaposto del collegamento di prenotazione e aggiorna la relativa etichetta. Consulta [Prenotazione riunione](#meeting-booking) per informazioni sul comportamento e il monitoraggio della prenotazione.

#### Visualizzare l’anteprima di un’e-mail per un potenziale cliente

Visualizza in anteprima ogni punto di contatto e-mail prima di aggiungere i potenziali clienti. L’anteprima genera solo un esempio; non invia un’e-mail né registra il prospect selezionato.

1. Nel passaggio e-mail, passa da **[!UICONTROL Modifica]** a **[!UICONTROL Anteprima]**.
1. Accanto a **[!UICONTROL A]**, selezionare **[!UICONTROL Scegli origine prospect]**.
1. Scegli **[!UICONTROL Lead]**, **[!UICONTROL Contatti]**, **[!UICONTROL Elenco persone]** o **[!UICONTROL Elementi di rilievo marketing]**, quindi seleziona un potenziale cliente.
1. Attendi il completamento dell’anteprima, quindi controlla l’oggetto e il corpo risolti.

   Controlla la formulazione fissa, i valori dei token, il testo di fallback, le risposte ai dati e le sezioni scritte da IA. Verifica inoltre che un collegamento di prenotazione configurato e la firma vengano visualizzati come previsto.

   ![Anteprima punto di contatto completata per un prospect fittizio, con un saluto di fallback e una frase scritta da IA](assets/touchpoint-preview-result.png){width="800" zoomable="yes"}

1. Per perfezionare il risultato, torna a **[!UICONTROL Modifica]**, modifica il contenuto e passa di nuovo a **[!UICONTROL Anteprima]**.
1. Ripeti l’operazione con alcuni potenziali clienti, compresi quelli con valori di campo mancanti.

>[!NOTE]
>
>Un’anteprima non è l’e-mail finale salvata per l’invio. Le e-mail finali vengono generate quando aggiungi dei potenziali clienti e i dati o il contesto aggiornati dei potenziali clienti possono modificare il contenuto. L&#39;anteprima non sostituisce [la revisione e l&#39;approvazione delle e-mail finali](#review-and-refine-generated-emails).

#### Impostare il ritardo del punto di contatto

In **[!UICONTROL Invia]**, seleziona **[!UICONTROL Ora]** per non attendere. Per aggiungere un ritardo, selezionare **[!UICONTROL Dopo]**, immettere un importo e scegliere **[!UICONTROL Giorni]**, **[!UICONTROL Ore]** o **[!UICONTROL Minuti]**. Il ritardo è relativo all’iscrizione al primo punto di contatto o al completamento del punto di contatto precedente per i passaggi successivi. La finestra di invio del flusso di lavoro controlla ancora quando è possibile inviare le e-mail.

#### Rigenera la cadenza

Se la cadenza non è quella desiderata, selezionare **[!UICONTROL Rigenera]** e immettere un&#39;istruzione di ottimizzazione. Ad esempio:

* `Use three touchpoints across two weeks`
* `Lead with an executive briefing offer in the first email`
* `Add a nurture touch focused on a relevant case study`

AI riscrive la frequenza completa in base alle istruzioni. Per regolare un punto di contatto e-mail, modificane il contenuto invece di rigenerare l’intera cadenza.

#### Utilizzare il Knowledge Center nei prompt

Se la tua organizzazione ha creato un playbook del [Centro conoscenze](admin-settings.md#knowledge-center), fai riferimento a esso in un&#39;istruzione AI. Denomina il documento e descrivi il contesto da utilizzare. Immettere ad esempio `Use the ABC positioning guide from the Knowledge Center and focus on the security value proposition`.

Quando la cadenza e il contenuto sono pronti, continua con le impostazioni.

Perfeziona e visualizza in anteprima il contenuto dei punti di contatto prima di generare e-mail per potenziali clienti. Lo stesso modello viene utilizzato per ogni prospect selezionato.

### Configurare le impostazioni del flusso di lavoro in uscita {#step-4-configure-outbound-workflow-settings}

La sezione **[!UICONTROL Impostazioni]** controlla il funzionamento del flusso di lavoro in uscita.

![Pannello impostazioni](assets/create-workflow-settings.png){width="800" zoomable="yes"}

1. Rivedi il nome del flusso di lavoro in uscita **&#x200B;**&#x200B;e modificalo se necessario.
1. In **[!UICONTROL Numero massimo di potenziali clienti per flusso di lavoro in uscita]**, confermare il numero massimo di potenziali clienti che il flusso di lavoro in uscita può gestire contemporaneamente.
1. Imposta la **[!UICONTROL finestra di invio]** per le ore in cui le e-mail in uscita possono essere inviate.
1. Seleziona i giorni della settimana in cui le e-mail possono essere inviate. Per evitare gli invii di fine settimana, seleziona solo i giorni della settimana invece di utilizzare un&#39;impostazione **[!UICONTROL Ignora fine settimana]** separata.
1. Scegli se inviare durante le ore più attive di ogni prospect.
1. Per interrompere automaticamente i punti di contatto di follow-up quando un prospect registra una riunione, attivare **[!UICONTROL Pausa prenotazione riunione]**.
1. Scegli se utilizzare il fuso orario di ogni prospect o il flusso di lavoro in uscita **[!UICONTROL fuso orario]** per la tempistica di invio. Se utilizzi il fuso orario del flusso di lavoro in uscita, verifica che corrisponda al pubblico.
1. In **[!UICONTROL Autorizzazioni]**, mantieni **[!UICONTROL Privato]** (impostazione predefinita) o seleziona **[!UICONTROL Condiviso con tutti]**. Per ulteriori dettagli, vedere [Condividere un flusso di lavoro in uscita](#share-an-outbound-workflow).
1. Seleziona **[!UICONTROL Salva e aggiungi prospect]** per aprire la visualizzazione di selezione del prospect.

Per ripristinare i valori predefiniti della finestra di invio, del fuso orario, dei giorni, delle regole di completamento e fuori sede, della visibilità e della cadenza dei suggerimenti, attivare **[!UICONTROL Ripristina impostazioni predefinite]**. Il nome del flusso di lavoro in uscita viene lasciato invariato.

Un amministratore configura il piè di pagina di rinuncia a livello globale, che si applica alle e-mail in uscita indipendentemente dalle impostazioni del flusso di lavoro in uscita. Consulta [Configurare la rinuncia e-mail globale](integrations.md#configure-global-email-opt-out).

### Aggiungi potenziali clienti e avvia la generazione di e-mail {#step-5-add-prospects-and-start-email-generation}

Dopo il salvataggio, aggiungi i potenziali clienti dalla vista di selezione. Vengono applicati i filtri di targeting configurati.

Puoi anche aggiungere lead a un flusso di lavoro in uscita esistente da un [elenco Smart audience (Beta)](smart-audience.md#add-leads-to-an-outbound-workflow). Rivedi i lead selezionati e il flusso di lavoro prima di confermare. L’aggiunta di lead non sostituisce i passaggi di revisione e approvazione delle e-mail descritti di seguito.

1. Rivedi l&#39;elenco.

   Le righe in genere includono il nome del potenziale cliente, l’account, l’e-mail, la qualifica professionale, lo stato del coinvolgimento e lo stato del potenziale cliente.

1. Regolare i filtri qui se è necessario espandere o restringere l’elenco.
1. Seleziona i potenziali clienti utilizzando le caselle di controllo.

   Utilizza la casella di controllo seleziona tutto per selezionare i potenziali clienti in blocco. Per selezionare un intervallo, selezionare un prospect, quindi tenere premuto Maiusc e selezionarne un altro per includere i prospect idonei tra loro nell&#39;ordine di elenco corrente.

   Controlla il conteggio selezionato prima di continuare. Puoi deselezionare singoli potenziali clienti o cancellare la selezione. La selezione viene mantenuta mentre scorri o scorri la pagina nello stesso elenco e viene riportata a **[!UICONTROL Controlla punti di contatto]**. I potenziali clienti non ammissibili rimangono non disponibili, con il motivo indicato.

1. Per avviare la generazione di e-mail per ogni potenziale cliente, seleziona **[!UICONTROL Avanti: controlla i punti di contatto]**.

IA genera un’e-mail personalizzata per ogni potenziale cliente e punto di contatto e-mail selezionati. I punti di contatto Phone e LinkedInMail rimangono passaggi pianificati.

La pagina **[!UICONTROL Rivedi punti di contatto]** mostra lo stato di avanzamento durante la scrittura, il controllo e il punteggio delle bozze. Il riepilogo **[!UICONTROL Generation]** mostra il numero di bozze dei potenziali clienti pronte mentre il resto è ancora in fase di scrittura. Il grafico viene compilato al termine dei controlli e la pagina viene aggiornata automaticamente senza aggiornamento. Per continuare a lavorare durante la generazione, selezionare **[!UICONTROL Notifica quando pronto]**.

Per ogni potenziale cliente, Marketo Qualifier risolve i token di personalizzazione e le domande sui dati del punto di contatto e genera eventuali sezioni scritte dall’intelligenza artificiale. Le istruzioni di intelligenza artificiale possono utilizzare i dati di persone e account, la cronologia del coinvolgimento e le notizie recenti. Il testo fisso al di fuori di queste istruzioni rimane come scritto.

Le e-mail generate utilizzano qualsiasi dato aggiuntivo salvato su un potenziale cliente, inclusi [campi personalizzati importati con il potenziale cliente](prospects.md#build-your-prospect-list), pertanto le bozze sono più rilevanti. Non esiste un elenco fisso di campi supportati e i campi nuovi o personalizzati funzionano senza configurazioni aggiuntive. L’intelligenza artificiale utilizza questi dati quando sono rilevanti; se un potenziale cliente non ha dati aggiuntivi, la generazione di e-mail funziona come prima.

Le e-mail possono anche essere generate nel linguaggio del potenziale cliente, con i saluti corretti, il fraseggio naturale e il tono di business. Le lingue supportate sono il francese, il tedesco, lo spagnolo e altro ancora.

## Rivedere e perfezionare le e-mail generate

La pagina **[!UICONTROL Rivedi punti di contatto]** ti aiuta a trovare le bozze che richiedono attenzione prima di approvare l&#39;estensione. [!DNL Marketo Qualifier] controlla le bozze generate e riscrive automaticamente una bozza che non rispetta un controllo di qualità, quindi la controlla di nuovo. Se manca ancora un segno di spunta, il prospect viene contrassegnato per la revisione. I potenziali clienti segnalati non possono essere approvati e le loro e-mail non vengono inviate finché non correggi le bozze o non [salta la revisione](#skip-review-for-a-flagged-prospect).

1. Per aprire **[!UICONTROL Rivedi punti di contatto]** dalla visualizzazione dei dettagli del flusso di lavoro in uscita, seleziona **[!UICONTROL Rivedi bozze]** nel banner.
1. Rivedi il riepilogo **[!UICONTROL Generation]**. Mostra la percentuale e il numero di potenziali clienti le cui bozze hanno superato ogni controllo, con i potenziali clienti raggruppati per preparazione.

   ![Riepilogo della generazione con gruppi di preparazione alla bozza e punteggi in cinque controlli di qualità](assets/review-touchpoints-quality-checks.png){width="800" zoomable="yes"}

1. Per mettere a fuoco l&#39;elenco dei prospect, selezionare un gruppo:

   * **[!UICONTROL Tutti i controlli sono stati superati]**: ogni bozza ha superato ogni controllo di qualità.
   * **[!UICONTROL Contrassegnato per revisione]**: almeno una bozza ha un controllo da rivedere e correggere prima dell&#39;invio.
   * **[!UICONTROL Non generato]**: impossibile scrivere le bozze. Per capire il motivo, seleziona il prospect.

1. Per caricare i punti di contatto di un potenziale cliente a destra, selezionane il nome nell’elenco a sinistra. Per tornare all&#39;elenco completo, selezionare **[!UICONTROL Visualizza tutti i potenziali]**.
1. Per leggere l’oggetto e il corpo completi di un punto di contatto, espandilo.

### Verifica controlli di qualità

Il grafico **[!UICONTROL Controlli qualità]** classifica le bozze da 0 a 100 su cinque controlli:

* **[!UICONTROL Corrispondenza istruzioni flusso di lavoro]**: la bozza segue correttamente le istruzioni del punto di contatto, con dichiarazioni fattuali supportate dalle informazioni disponibili.
* **[!UICONTROL Corrispondenza istruzioni personalizzate]**: la bozza segue le istruzioni personalizzate per il tono, il testo e lo stile di scrittura.
* **[!UICONTROL Disponibilità per la copia]**: indica se l&#39;oggetto e il corpo contengono una copia completata per il destinatario, con personalizzazione risolta e materiale interno mantenuto.
* **[!UICONTROL Stile di scrittura naturale]**: indica se la bozza evita il linguaggio in scatola e il fraseggio.
* **[!UICONTROL Correttezza della formattazione]**: indica se la bozza evita trattini e elenchi interrotti non richiesti e include collegamenti alle riunioni correttamente posizionati e formattati quando necessario.

Per trovare dove devono funzionare le bozze, confronta **[!UICONTROL Tutti i prospect]**, **[!UICONTROL Tutti gli assegni sono stati superati]** e **[!UICONTROL Contrassegnati per la revisione]**. Per visualizzare la misura di un controllo e il punteggio assegnato a ogni gruppo, selezionare il controllo.

Ogni punto di contatto mostra **[!UICONTROL Tutti i controlli superati]** o **[!UICONTROL Modifiche necessarie]**. Per un prospect contrassegnato, un banner identifica il numero di controlli da rivedere e collega ai passaggi interessati.

1. Per aprire il punto di contatto interessato, seleziona il relativo collegamento di passaggio nel banner.
1. Espandi il punto di contatto contrassegnato **[!UICONTROL Modifiche necessarie]**.
1. In **[!UICONTROL Motivazione]**, controlla il **[!UICONTROL preventivo dalla bozza]**, il **[!UICONTROL problema]** e la **[!UICONTROL correzione suggerita]**.
1. Modificare o riscrivere la bozza, quindi esaminare il risultato prima di approvarlo.

### Ignora la revisione per un prospect segnalato

Ignora la revisione solo dopo aver letto le bozze contrassegnate e aver deciso che sono idonee da inviare come scritte. Se si ignora la revisione, vengono ignorati i controlli contrassegnati e il prospect viene contrassegnato come **[!UICONTROL Approvato e pronto per l&#39;invio]**.

1. Select il prospect contrassegnato e leggi i punti di contatto interessati.
1. Select **[!UICONTROL Ignora revisione]** nel banner.
1. Rivedi la conferma e conferma di voler saltare la revisione.

L&#39;azione è registrata nell&#39;**[!UICONTROL attività]** del prospect. Per invertirlo, seleziona **[!UICONTROL Annulla]** nel messaggio di conferma.

### Riscrivi bozze per i prospect selezionati

Per modificare le bozze per diversi potenziali clienti senza riavviare il flusso di lavoro in uscita, utilizzare **[!UICONTROL Riscrivi]**.

1. In **[!UICONTROL Rivedi punti di contatto]**, seleziona i potenziali clienti utilizzando le relative caselle di controllo.
1. Select **[!UICONTROL Riscrivi]**.
1. Per i potenziali clienti con bozze esistenti, scegli tutti i punti di contatto o punti di contatto specifici. Se necessario, aggiungere istruzioni personalizzate, ad esempio `Focus on the prospect's recent funding round`.
1. Conferma la riscrittura, quindi controlla le nuove bozze e i risultati del controllo di qualità.

Per i potenziali clienti in **[!UICONTROL Non generato]**, la funzione di riscrittura genera le bozze per tutti i punti di contatto utilizzando le istruzioni per i punti di contatto del flusso di lavoro in uscita. È possibile selezionare questi potenziali clienti insieme ai potenziali clienti che dispongono già di bozze. La selezione dei punti di contatto e le istruzioni personalizzate si applicano alle bozze esistenti; gli altri potenziali clienti ricevono le bozze per tutti i punti di contatto.

Per riscrivere una singola e-mail nell&#39;editor, utilizza invece **[!UICONTROL Genera con IA]**.

### Leggere il ragionamento dell’intelligenza artificiale

Per ogni e-mail generata, **[!UICONTROL Reasoning]** spiega come l&#39;intelligenza artificiale ha creato il messaggio, inclusi segnali, attributi e origini. Esamina queste informazioni e convalida la personalizzazione prima di approvare.

### Modifica direttamente le e-mail

Per piccole modifiche di testo o tono:

1. Per aprire l&#39;editor, seleziona l&#39;icona **[!UICONTROL Modifica]** sul punto di contatto espanso.
1. Modifica l&#39;oggetto o il corpo.
1. Seleziona **[!UICONTROL Salva]**.

### Ottimizzare le e-mail con l’intelligenza artificiale

Per modifiche strutturali o di enfasi, utilizza **[!UICONTROL Genera con IA]**. AI riscrive l’e-mail mantenendo il contesto di personalizzazione.

1. Nell&#39;editor e-mail, seleziona **[!UICONTROL Genera con IA]**.

1. Immettere un&#39;istruzione di cancellazione, ad esempio:
   * `Make it shorter and more direct. Keep it under 100 words.`
   * `Focus more on the prospect's role and how the solution helps them specifically.`
   * `Change the call-to-action to suggest a 15-minute introductory call instead.`
1. Rivedi la revisione e modificala se necessario.
1. Seleziona **[!UICONTROL Salva]**.

>[!TIP]
>
>Utilizza modifiche dirette per le modifiche di testo e tono. Utilizza **[!UICONTROL Genera con IA]** per riscrivere l&#39;e-mail.

## Approva e iscrivi potenziali clienti

L’approvazione attiva la cadenza per un potenziale cliente. Il sistema non invia e-mail a un potenziale cliente finché non li approvi e non li registri.

Per un prospect contrassegnato, correggere le bozze prima dell&#39;approvazione oppure utilizzare [Ignora revisione](#skip-review-for-a-flagged-prospect) per ignorare i controlli contrassegnati. La revisione ignorata contrassegna il prospect **[!UICONTROL Approvato e pronto per l&#39;invio]**.

1. In **[!UICONTROL Rivedi punti di contatto]**, seleziona i potenziali clienti di cui hai rivisto le e-mail e che sei pronto a inviare.

   Utilizza le singole caselle di controllo o la casella di controllo select-all. Controlla il conteggio selezionato, deseleziona i potenziali clienti che non sei pronto ad approvare, oppure cancella la selezione e riavvia.

1. Seleziona **[!UICONTROL Approva e iscrivi prospect]** nell&#39;angolo inferiore destro.

La selezione dei potenziali clienti non ne approva le e-mail o invia la portata. I requisiti di approvazione e idoneità si applicano alle selezioni in blocco come fanno per i singoli potenziali clienti.

Le e-mail approvate vengono inviate in base ai giorni selezionati, alla finestra di invio, all’opzione ore attive e all’impostazione del fuso orario del flusso di lavoro in uscita. Un punto di contatto con ritardo pari a zero invia immediatamente; ogni altro punto di contatto segue il ritardo configurato. I potenziali clienti in attesa di approvazione rimangono disponibili in **[!UICONTROL Punti di contatto per la revisione]**, raggruppati in **[!UICONTROL Tutti gli assegni sono stati superati]** o **[!UICONTROL Contrassegnati per la revisione]**. I potenziali clienti senza bozze vengono visualizzati in **[!UICONTROL Non generato]**.

## Condividere un flusso di lavoro in uscita

Ogni flusso di lavoro in uscita ha un&#39;impostazione **[!UICONTROL Autorizzazioni]**. I flussi di lavoro in uscita sono **[!UICONTROL Privati]** per impostazione predefinita. Per rendere disponibile al team un flusso di lavoro in uscita, il proprietario può selezionare **[!UICONTROL Condiviso con tutti]**.

>[!CAUTION]
>
>La condivisione è permanente. Dopo che un flusso di lavoro in uscita è impostato su **[!UICONTROL Condiviso con tutti]**, non può essere ripristinato su **[!UICONTROL Privato]**.

In un flusso di lavoro in uscita condiviso, i team possono registrare i propri potenziali clienti. Ogni persona può gestire o mettere in pausa solo i potenziali clienti a cui è iscritta, incluso l’utilizzo di azioni in blocco. Solo il proprietario del flusso di lavoro in uscita può modificare le impostazioni a livello di piano, ad esempio la finestra di invio e il fuso orario. Queste impostazioni sono di sola lettura per altri utenti. Per modificare i punti di contatto in un flusso di lavoro in uscita in esecuzione, duplicalo e modifica la copia.

Quando iscrivi i potenziali clienti in un flusso di lavoro in uscita condiviso, scegli se il messaggio e-mail viene inviato come amministratore del flusso di lavoro o come rappresentante assegnato di ciascun lead.

Utilizza questi filtri per mantenere attivi i flussi di lavoro in uscita condivisi e i risultati:

* Su **[!UICONTROL Prospect coinvolti]** e **[!UICONTROL Prestazioni]**, utilizza **[!UICONTROL Iscritto da]** per filtrare i prospect in base all&#39;utente che li ha iscritti. Il filtro utilizza come valori predefiniti i potenziali clienti che hai iscritto.
* Nella scheda **[!UICONTROL Panoramica]** della pagina Flussi di lavoro in uscita, utilizza **[!UICONTROL Registrato da]** per filtrare i risultati. Consulta [Panoramica sui flussi di lavoro in uscita](#review-the-outbound-workflows-overview).
* Nella scheda **[!UICONTROL Sfoglia]**, utilizza il filtro di condivisione per selezionare **[!UICONTROL Condiviso da me]**, **[!UICONTROL Condiviso con me]**, **[!UICONTROL Privato]** o **[!UICONTROL Tutto]**.

## Rivedere e inviare le risposte alle bozze AI

Quando un potenziale cliente risponde a un&#39;e-mail del flusso di lavoro in uscita, puoi rivedere, modificare e inviare una bozza di risposta di IA dalla vista **[!UICONTROL Prospect coinvolti]** del flusso di lavoro senza passare ad Attività. Per informazioni su come la bozza utilizza il contesto di conversazione e quali messaggi richiedono una risposta personale, vedere [Risposta a un potenziale cliente con un suggerimento di un agente](tasks.md#reply-to-a-prospect-with-an-agent-suggestion).

1. Apri il flusso di lavoro in uscita e seleziona **[!UICONTROL Prospect coinvolti]**.
1. Selezionare il tag **[!UICONTROL Risposta bozza IA da rivedere]** accanto a un prospect.

   L’icona delle informazioni del tag spiega che il potenziale cliente ha risposto ed è pronta una bozza. Puoi anche trovare la bozza sotto l&#39;e-mail che risponde nei punti di contatto del potenziale cliente, etichettati **[!UICONTROL Rispondi a questa e-mail]**.

1. Leggi il messaggio del potenziale cliente, visualizzato sopra la risposta suggerita.
1. Modificate la bozza in base alle esigenze.
1. Seleziona **[!UICONTROL Approva e invia]** per inviare la risposta oppure **[!UICONTROL Rifiuta risposta]** per ignorarla.

   Dopo una delle azioni viene visualizzata una conferma.

Per aprire la conversazione e-mail completa, selezionare **[!UICONTROL Visualizza thread]**.

Ogni bozza mostra il proprio stato: **[!UICONTROL In attesa di revisione]**, **[!UICONTROL Inviato]**, **[!UICONTROL Rifiutato]** o **[!UICONTROL Annullato]**. Solo il proprietario assegnato del prospect può approvare o rifiutare una bozza. Se non è possibile agire su una bozza, i pulsanti non sono disponibili e un messaggio spiega perché.

## Gestione delle risposte fuori sede

Quando un potenziale cliente risponde con un messaggio fuori sede, il flusso di lavoro in uscita lo gestisce automaticamente.

* **Ripresa automatica**: attivata per impostazione predefinita. Se la risposta fuori sede include una data di ritorno, il flusso di lavoro in uscita riprende la cadenza in tale data. Se non viene specificata una data di ritorno, il flusso di lavoro in uscita riprende dopo un buffer di ripresa dopo configurabile dal team.
* **Opzioni manuali**: un rappresentante può comunque selezionare **[!UICONTROL Riprendi ora]** o pianificare una data di ripresa specifica. Vedi [Gestione dei flussi di lavoro in uscita esistenti](#manage-existing-outbound-workflows).

### Richieste di rinuncia nelle risposte

Quando un prospect richiede di interrompere la ricezione dell&#39;e-mail, [!DNL Marketo Qualifier] contrassegna automaticamente il prospect come rifiutato. Questo stato è lo stesso **[!UICONTROL Stato e badge di rinuncia]** associato alla selezione del collegamento di rinuncia e non vengono inviati ulteriori punti di contatto. Qualsiasi aggiornamento di stato del CRM configurato funziona come per un collegamento di rinuncia.

Solo le richieste di cancellazione vengono conteggiate. Ad esempio, &quot;Non sono la persona giusta&quot; o &quot;Non al momento&quot; viene gestito come qualsiasi altra risposta, non come rinuncia. Non è necessaria alcuna configurazione; le rinunce di risposta funzionano insieme al collegamento di rinuncia configurato in [Impostazioni amministratore](admin-settings.md#configure-global-email-opt-out).

## Duplicare un flusso di lavoro in uscita

Puoi duplicare un flusso di lavoro in uscita creato o condiviso con te. Duplicarlo dall&#39;elenco dei flussi di lavoro in uscita della scheda **[!UICONTROL Sfoglia]** o dalla visualizzazione dei dettagli del flusso di lavoro.

La copia include l’obiettivo originale, il targeting, i punti di contatto e le impostazioni, ma non i relativi prospect. La copia inizia come **[!UICONTROL Bozza]** con autorizzazioni **[!UICONTROL Privato]**, in modo da poterla rivedere e modificare prima di aggiungere potenziali clienti o condividerla. Il flusso di lavoro originale e i relativi prospect non subiscono modifiche.

Per modificare i punti di contatto di un flusso di lavoro in uscita in esecuzione, duplicalo e modifica la copia. Aggiungi i potenziali clienti alla copia; i potenziali clienti già iscritti all’originale continuano a seguire la cadenza senza interruzioni. Ogni flusso di lavoro ha i propri risultati in [Prestazioni in uscita](performance.md).

## Gestisci flussi di lavoro in uscita esistenti

Nella pagina **[!UICONTROL Flussi di lavoro in uscita]**, la scheda **[!UICONTROL Sfoglia]** elenca tutti i flussi di lavoro in uscita disponibili. Ogni scheda mostra l’obiettivo, i punti di contatto configurati e le metriche delle prestazioni. Utilizzare questa visualizzazione per monitorare i flussi di lavoro in uscita, esaminare le bozze, aggiungere potenziali clienti o duplicare un flusso di lavoro.

### Rivedi la panoramica dei flussi di lavoro in uscita

Per visualizzare i risultati nei flussi di lavoro in uscita, selezionare la scheda **[!UICONTROL Panoramica]** nella pagina **[!UICONTROL Flussi di lavoro in uscita]**.

![Panoramica dei flussi di lavoro in uscita con il filtro Iscritto per cancellato per mostrare i risultati a livello di organizzazione](assets/outbound-workflows-overview.png){width="800" zoomable="yes"}

Il filtro **[!UICONTROL Registrato da]** viene impostato automaticamente per ogni utente, inclusi gli amministratori. Per visualizzare i risultati per l’intera organizzazione, cancella il filtro. Utilizza **[!UICONTROL Periodo di tempo]** per scegliere l&#39;intervallo di reporting.

La panoramica include le sezioni seguenti:

* **[!UICONTROL Potenziali attivi]**
* **[!UICONTROL E-mail inviate]**
* **[!UICONTROL Apertura e-mail]**
* **[!UICONTROL Clic e-mail]**
* **[!UICONTROL Risposte e-mail]**
* **[!UICONTROL Riunioni prenotate]**

Il grafico **[!UICONTROL Attività nel tempo]** mostra il coinvolgimento e le riunioni e-mail prenotate nel periodo selezionato. **[!UICONTROL Il coinvolgimento del potenziale cliente]** mostra i potenziali clienti coinvolti, attivi e completati.

I conteggi dei riquadri, del grafico e dei potenziali clienti coinvolti e attivi seguono il filtro **[!UICONTROL Iscritto da]** e il periodo di tempo selezionato. **[!UICONTROL Prospect completati]** è un conteggio di tutti i tempi e non segue questi controlli.

Per lo stesso filtro e lo stesso periodo di tempo, **[!UICONTROL Active Outlook]** e **[!UICONTROL Meeting prenotati]** corrispondono alla scheda **[!UICONTROL Overview]** in [Outbound performance](performance.md#overview-tab). Riunioni prenotate le prenotazioni effettuate durante il periodo selezionato, anziché i potenziali clienti il cui stato corrente è Riunione prenotata.

## Posta in uscita e-mail

Nella [Posta in uscita](email-outbox.md) sono elencate le e-mail automatizzate inviate per tuo conto ed eventuali risposte.

## Prenotazione riunione

La pagina di prenotazione personale in [!DNL Adobe Marketo Qualifier] consente ai potenziali clienti di pianificare il tempo con te utilizzando gli orari aperti dal calendario di Outlook o Google connesso. Le ore vengono visualizzate nel fuso orario del prospect.

* **Collegamenti prenotazione** - Connetti il calendario e imposta la disponibilità in [Impostazioni profilo](profile-settings.md#calendar-configuration). Marketo Qualifier crea il collegamento di prenotazione e lo aggiunge alle e-mail del flusso di lavoro in uscita. Non è necessario creare, incollare o gestire un URL di pianificazione.
* **Inserimento cadenza** - Marketo Qualifier inserisce il collegamento di prenotazione nei punti rilevanti di una cadenza. Per inserirlo personalmente, seleziona **[!UICONTROL Inserisci collegamento prenotazione]** nell&#39;editor punti di contatto e immetti il tuo testo in **[!UICONTROL Visualizza come]**, oppure lascialo vuoto per mostrare **[!UICONTROL Prenota una riunione]**. Consulta [Inserire il collegamento per la prenotazione](#insert-your-booking-link).
* **Pausa prenotazione** - Quando un prospect registra una riunione, **[!UICONTROL Pausa prenotazione riunione]** interrompe ulteriori follow-up. Vedere [Passaggio 4: Configurare le impostazioni del flusso di lavoro in uscita](#step-4-configure-outbound-workflow-settings).

I potenziali clienti immettono i propri dati in un breve modulo di prenotazione e scelgono un orario disponibile. I dettagli del modulo vengono salvati nel prospect in Marketo Qualifier e inviati a [!DNL Marketo Engage]. Dopo la prenotazione, il potenziale cliente riceve l’e-mail di conferma configurata nel tuo profilo. Nella conferma è possibile includere un collegamento alla riunione di Microsoft Teams.

Il collegamento di prenotazione funziona ovunque sia condiviso. Se un potenziale cliente inoltra la tua e-mail e un collega prenota attraverso il collegamento, la riunione viene prenotata con te e conteggiata per te.

Ogni prenotazione viene registrata e collegata al Flusso di lavoro in uscita e al relativo rappresentante. L’elenco degli incontri prenotati riunisce il prospect, la data e l’ora della riunione e il rappresentante. Tieni traccia di **[!UICONTROL riunioni prenotate]** nella pagina [Prestazioni in uscita](performance.md#meetings-booked).

Le riunioni prenotate vengono registrate anche sulla persona corrispondente in Marketo Engage tramite [sincronizzazione attività](integrations.md#configure-activity-sync-outbound-mapping).

## Best practice per i flussi di lavoro in uscita

* **Definisci un obiettivo specifico.** Il targeting, la cadenza e le e-mail derivano tutti dall’obiettivo. Indicare il risultato che si desidera ottenere con il flusso di lavoro in uscita.
* **Finalizzare il contenuto dei punti di contatto prima della generazione per singolo prospect.** Prima di generare le bozze, controlla quali parti sono fisse e quali sono istruzioni AI. Per perfezionare le bozze esistenti per diversi potenziali clienti, utilizzare **[!UICONTROL Riscrivi]**.
* **Anteprima di ogni punto di contatto e-mail con alcuni potenziali clienti.** Prima di aggiungere potenziali clienti, controlla i token, il testo di fallback e le sezioni scritte da IA, compresi i casi in cui mancano i valori dei campi o l’attività.
* **Usa il ragionamento come controllo qualità.** Se viene enfatizzato il segnale sbagliato o se manca un segnale rilevante, modifica l’e-mail o riscrivi le bozze selezionate con istruzioni più chiare.
* **Corrispondenza tra lo strumento di modifica e la modifica.** Utilizza modifiche dirette per la formulazione e il tono. Utilizza **[!UICONTROL Genera con IA]** per la ristrutturazione o la ridefinizione dei frame.
* **Approva solo ciò che hai rivisto.** Espandi i punti di contatto, leggi il contenuto e perfeziona eventualmente prima dell’iscrizione.
* **Inizia con le bozze contrassegnate.** Select **[!UICONTROL Contrassegnato per la revisione]** e utilizzo di ogni **[!UICONTROL correzione suggerita]** per risolvere i problemi. Ignora la revisione solo dopo aver letto le bozze e aver deciso che sono idonee da inviare come scritte.

>[!MORELIKETHIS]
>
>* [Attività](tasks.md)
>* [Centro conoscenze](admin-settings.md#knowledge-center)
>* [Prestazioni in uscita](performance.md)
