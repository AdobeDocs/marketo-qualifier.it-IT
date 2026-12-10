---
title: Note sulla versione di [!DNL Adobe Marketo Qualifier]
description: Scopri le novità di [!DNL Adobe Marketo Qualifier].
feature: Agentic AI, Sales Insights, Account Journeys
role: User
product_v2:
  - id: d98caee2-fd67-486e-9513-36435358ebff
    internal-label: Marketo Qualifier
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 92d32a16dfd0db17d152b5c50deea23c08e0c55f
workflow-type: tm+mt
source-wordcount: '1228'
ht-degree: 8%
---
# Note sulla versione di [!DNL Adobe Marketo Qualifier]

## Prossima versione

È necessario determinare la data di pubblicazione di questi aggiornamenti.

* Scrivi le e-mail dei punti di contatto nel nuovo editor utilizzando una copia fissa, sezioni scritte da AI o entrambe. Personalizza soggetti e corpi con token CRM e Marketo e testo di fallback, inserisci il collegamento di prenotazione e visualizza in anteprima l’e-mail di un potenziale cliente prima di aggiungere potenziali clienti. [Ulteriori informazioni](outbound-workflows.md#step-3-generate-and-review-touchpoints).
* Revisione delle bozze sulla pagina riprogettata Revisione dei punti di contatto. Scopri quali potenziali clienti hanno superato tutti i controlli, sono stati segnalati per la revisione o non sono stati generati e confronta i punteggi tra cinque controlli di qualità. Utilizza un feedback specifico per correggere le bozze, saltare la revisione quando una bozza è adatta come scritta o riscrivere le bozze per i potenziali clienti selezionati. [Ulteriori informazioni](outbound-workflows.md#review-and-refine-generated-emails).
* Le schede Panoramica in Flussi di lavoro in uscita e Prestazioni in uscita si aprono sui risultati e mostrano gli stessi numeri di Prospettive attive e Riunioni prenotate per lo stesso filtro e periodo di tempo. Deseleziona il filtro per visualizzare l’intera organizzazione. Ordina la tabella Campagne nelle prestazioni in uscita in base a qualsiasi colonna. [Ulteriori informazioni](performance.md#overview-tab).

## Versione di novembre 2026

* Mostra i dettagli dei contatti collegati di ciascun lead nell’elenco Lead, filtra i lead in base ai campi contatto e account e personalizza le e-mail ai lead con token di contatto e account. [Ulteriori informazioni](prospects.md#show-contact-details-in-the-leads-list).
* Seleziona i potenziali clienti in blocco quando li aggiungi a un flusso di lavoro in uscita o ne approvi le e-mail. Usa Maiusc + clic per selezionare un intervallo durante l’aggiunta di prospect. [Ulteriori informazioni](outbound-workflows.md#step-5-add-prospects-and-start-email-generation).
* Le riunioni prenotate, LinkedInMails e le telefonate da flussi di lavoro in uscita vengono ora visualizzate come attività in [!DNL Marketo Engage], pertanto gli addetti al marketing possono utilizzarle in elenchi smart, trigger e report. [Ulteriori informazioni](integrations.md#configure-activity-sync-outbound-mapping).
* Descrivi gli account Smart audience (Beta) con i campi del tuo account CRM, inclusi i campi personalizzati e i valori della lista di selezione della tua organizzazione, ad esempio Industria. [Ulteriori informazioni](smart-audience.md#describe-and-preview-accounts).
* Per trovare rapidamente i risultati dell’e-mail di un rappresentante, cerca i membri del gruppo nella scheda E-mail delle prestazioni in uscita. [Ulteriori informazioni](performance.md#emails-tab).
* I potenziali clienti prenotano ora le riunioni nella pagina di prenotazione in [!DNL Adobe Marketo Qualifier], con gli orari di apertura dal calendario di Outlook o Google visualizzati nel relativo fuso orario. Il collegamento di prenotazione viene aggiunto alle e-mail di sensibilizzazione per te, ogni prenotazione viene conteggiata, comprese le prenotazioni da e-mail inoltrate, e le riunioni prenotate vengono elencate in un unico luogo. [Ulteriori informazioni](outbound-workflows.md#meeting-booking).
* I campi CRM che si collegano a un altro record, come Proprietario, Creato da, Campaign e Account principale, ora mostrano il nome del record negli elenchi dei potenziali clienti, nelle pagine dei potenziali clienti e nella personalizzazione delle e-mail. Gli amministratori possono rendere filtrabili i campi collegati e i campi numerici, in modo che i rappresentanti possano filtrare i potenziali clienti per nome, filtrare i contatti in base ai record collegati del proprio account e filtrare in base a numeri quali No. dei dipendenti. [Ulteriori informazioni](prospects.md#filter-and-find-prospects).
* Invia lead da [!DNL Marketo Engage] a [!DNL Marketo Qualifier] aggiungendo il passaggio di flusso **[!UICONTROL Invia a Marketo Qualifier]** a qualsiasi Smart Campaign in batch o trigger, senza webhook o credenziali API da configurare. I lead che corrispondono a un flusso di lavoro in uscita vengono consigliati al proprietario per la revisione. [Ulteriori informazioni](marketing-highlights-setup.md).
* Descrivi chi desideri raggiungere in linguaggio semplice e trasformalo in filtri per lead e contatti del CRM, utilizza ogni filtro Lead e Contatti nel targeting del flusso di lavoro in uscita e visualizza in anteprima i potenziali clienti corrispondenti prima di salvare. [Ulteriori informazioni](outbound-workflows.md#step-2-configure-targeting-filters).
* Filtra i potenziali clienti per diversi valori alla volta in campi di testo, ad esempio Titolo processo e E-mail, con un massimo di cinque valori per filtro. [Ulteriori informazioni](prospects.md#filter-and-find-prospects).
* Rivedi, modifica e invia le risposte alle bozze AI alle risposte dei potenziali clienti direttamente da un flusso di lavoro in uscita, oppure rifiuta le bozze che non rientrano nella categoria. [Ulteriori informazioni](outbound-workflows.md#review-and-send-ai-draft-replies).
* Installa [!DNL Adobe Marketo Qualifier] in Salesforce o Microsoft Dynamics 365 e aggiungi potenziali clienti ai flussi di lavoro in uscita o alle campagne Marketo dalle visualizzazioni elenco e pagine record di Salesforce. [Ulteriori informazioni](crm-plugin-setup.md).
* Introduzione più rapida a Smart audience (Beta): una procedura guidata, opzioni di aggiunta rapida durante la creazione di un pubblico ed elenchi più chiari con conteggi di record, una colonna Account che rimane visualizzata e punteggi con codici colore. [Ulteriori informazioni](smart-audience.md).
* Con Smart audience (Beta) puoi trovare e assegnare la priorità agli account e ai lead giusti. Descrivi gli account desiderati in linguaggio semplice, aggiungi dati CRM e segnali di crescita, rivedi i lead con punteggio e aggiungili a un flusso di lavoro in uscita. [Ulteriori informazioni](smart-audience.md).
* Filtra i contatti in base ai campi account, insieme ai campi contatto e opportunità, per trovare i contatti giusti ed eseguire il targeting dei flussi di lavoro in uscita in modo più preciso. [Ulteriori informazioni](prospects.md#filter-and-find-prospects).
* I contatti mostrano il nome dell’account e del proprietario associati; nella pagina di un potenziale cliente sono ora visualizzati 90 giorni di attività di marketing, rispetto ai 30 di prima. [Ulteriori informazioni](prospects.md#review-prospect-details).

## 10-08-2026

Questa versione include:

* Riutilizzare un flusso di lavoro in uscita o modificare i punti di contatto di un flusso di lavoro in esecuzione, duplicarlo e modificare la copia. La copia viene avviata come bozza privata senza prospettive e il flusso di lavoro originale rimane invariato. [Ulteriori informazioni](outbound-workflows.md#duplicate-an-outbound-workflow).
* Configura i flussi di lavoro in uscita in un layout compatto con la navigazione tra obiettivo, targeting, punti di contatto e impostazioni. [Ulteriori informazioni](outbound-workflows.md#create-an-outbound-workflow).
* Le richieste di rinuncia chiare nelle risposte e-mail vengono riconosciute automaticamente. Il prospect è contrassegnato come rinuncia e non vengono inviati ulteriori punti di contatto. [Ulteriori informazioni](outbound-workflows.md#opt-out-requests-in-replies).
* Preparati per le riunioni con un unico resoconto che combina ricerche web e casi di studio di clienti specifici per prodotto, con punti di discussione classificati in base alla rilevanza e alle fonti identificate. [Ulteriori informazioni](prospects.md#generate-meeting-prep).
* Le e-mail generate vengono verificate in base alle linee guida sulla qualità e riscritte quando necessario prima di rivederle. Puoi comunque rivedere, modificare e approvare ogni e-mail prima che venga inviata. [Ulteriori informazioni](outbound-workflows.md#review-and-refine-generated-emails).

## 09-22-2026

Questa versione include:

* Visualizzare [!DNL Marketo Sales Insights] e i dati agente nel plug-in CRM incorporato e aggiungere potenziali clienti a [!DNL Marketo Qualifier]. [Ulteriori informazioni](admin-settings.md#crm-mcp-and-the-embedded-plugin).
* Dai priorità ai lead di gestione delle relazioni con i clienti con gli elementi di maggiore rilevanza, il mio elenco di controllo, l’attività web, il coinvolgimento nelle e-mail e l’attività del webinar. [Ulteriori informazioni](admin-settings.md#prioritize-leads-in-the-crm-plugin).
* Ottieni consigli per i potenziali clienti la cui attività [!DNL Marketo] corrisponde ai criteri di targeting di un flusso di lavoro in uscita. Il rappresentante proprietario esamina e approva i potenziali clienti prima dell’iscrizione e della sensibilizzazione. [Ulteriori informazioni](outbound-workflows.md#automatically-enroll-prospects-from-marketing-highlights).
* Rivedi il contesto del prospect, esporta l’elenco dei prospect e visualizza i riepiloghi delle persone di IA per l’analisi nelle istanze di Prime e Ultimate [!DNL Marketo Optimizer]. [Ulteriori informazioni](prospects.md#review-prospect-context-and-export-the-list).
* Rivedi e approva le e-mail dei potenziali clienti generate dalla coda delle attività e rispondi con i suggerimenti degli agenti durante un flusso di lavoro in uscita. [Ulteriori informazioni](tasks.md).

## 09-08-2026

Questa versione include:

* Nelle impostazioni del profilo, imposta il tuo stile di bozza delle e-mail una volta e ogni e-mail generata lo segue. [Ulteriori informazioni](profile-settings.md#email-drafting-context).
* Genera una preparazione riunione personalizzata o basata su obiettivo dalla pagina di un prospect, in una nuova scheda Ricerca riunione. [Ulteriori informazioni](prospects.md#generate-meeting-prep).
* Gli amministratori possono assegnare un flusso di lavoro in uscita a un team e ripristinare le impostazioni predefinite del flusso di lavoro. [Ulteriori informazioni](outbound-workflows.md#create-an-outbound-workflow).
* Mappa i campi personalizzati durante l’importazione di prospect da un CSV e utilizza tali valori nelle e-mail generate. [Ulteriori informazioni](prospects.md#build-your-prospect-list).
* Le e-mail generate utilizzano qualsiasi dato di prospettiva aggiuntivo che importi e possono essere scritte in modo nativo nel linguaggio del potenziale cliente. [Ulteriori informazioni](outbound-workflows.md#step-5-add-prospects-and-start-email-generation).
* Prestazioni in uscita mostra il tasso di apertura e il tasso di clic per impostazione predefinita, con un&#39;opzione per i conteggi non elaborati e i potenziali totali a livello di organizzazione. [Ulteriori informazioni](performance.md).
* Le regole di sincronizzazione CRM aggiornano automaticamente lo stato di CRM quando un potenziale cliente si sposta attraverso un flusso di lavoro in uscita. [Ulteriori informazioni](admin-settings.md#configure-crm-sync-rules).
* Fai domande su Chat AI nei tuoi dati di [!DNL Marketo Qualifier], CRM, [!DNL Marketo] e [!DNL Marketo Optimizer]. [Ulteriori informazioni](ai-assistant.md#ask-ai-chat-across-your-connected-data).

## 08-17-2026

[!DNL Marketo Qualifier] è ora disponibile come app autonoma. Supporta [!DNL Marketo Engage] e [!DNL Marketo Optimizer].

Questa versione include:

* Assegnazione di priorità a potenziali clienti e account con riepiloghi di attività generati dall’intelligenza artificiale e punteggi basati su segnali. [Ulteriori informazioni](prospects.md#review-prospect-details) sui potenziali clienti o [account](accounts.md#account-insights).
* Flussi di lavoro in uscita basati sugli obiettivi con cadenze proposte dall’intelligenza artificiale e bozze di e-mail. [Ulteriori informazioni](outbound-workflows.md).
* Una coda di attività unificata per le telefonate, le e-mail LinkedIn e le revisioni e-mail. [Ulteriori informazioni](tasks.md).
* Prenotazione automatica delle riunioni tramite integrazione del calendario. [Ulteriori informazioni](outbound-workflows.md#meeting-booking).
* Un centro di conoscenza per la messa a terra dell’attività di intelligenza artificiale nei tuoi materiali per il playbook. [Ulteriori informazioni](admin-settings.md#knowledge-center).
* Chat basata su IA per domande in lingua naturale basate sui dati del CRM, del coinvolgimento e del Knowledge Center. [Ulteriori informazioni](ai-assistant.md).
* Rapporti sulle prestazioni di prenotazione di e-mail e riunioni. [Ulteriori informazioni](performance.md).
* Plug-in per browser ed e-mail per l’accesso in CRM o Outlook. [Ulteriori informazioni](admin-settings.md#crm-mcp-and-the-embedded-plugin).
* Supporto per le integrazioni Salesforce e Microsoft Dynamics 365. [Ulteriori informazioni](integrations.md).
