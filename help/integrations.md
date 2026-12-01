---
title: Gestire le integrazioni
description: Scopri come connettere Outlook, gestire le connessioni CRM, mappare i campi in entrata, sincronizzare le attività e configurare la rinuncia e-mail globale in Adobe Marketo Qualifier.
feature: Agentic AI, Sales Insights, Account Journeys
role: User, Admin
product_v2:
  - id: d98caee2-fd67-486e-9513-36435358ebff
    internal-label: Marketo Qualifier
feature_v2:
  - id: da701e37-3227-4187-b68a-914277252a79
    internal-label: Integrations
  - id: f8f8b877-7295-5853-989f-e21f73bc94c4
    internal-label: Administration
subfeature_v2:
  - id: d2fe5f36-5653-5902-937c-9d3026104284
    internal-label: CRM integrations
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: df401a2a-327d-468c-a5e4-b7b7ccd071a0
    internal-label: Data integration
source-git-commit: f8c7c9fa4c2f55360bf4521a3dc6b901af985ac0
workflow-type: tm+mt
source-wordcount: '1770'
ht-degree: 0%
---

# Integrazioni

Connetti Outlook per inviare e-mail, riconoscere le risposte dei potenziali clienti e pianificare le riunioni. Per rendere disponibili i lead, i contatti, gli account, le opportunità, le attività e i proprietari per Account Qualification Agent (AQA) e i flussi di lavoro in uscita, è inoltre possibile collegare Adobe Marketo Qualifier a Salesforce o Microsoft Dynamics 365. Marketo Qualifier legge i dati CRM, può riscrivere le attività di outreach e lo stato di rinuncia al CRM e può sincronizzare le attività di outreach con Marketo. In caso contrario, non modifica i record CRM.

Questo articolo spiega come connettere Outlook, gestire una connessione CRM, mappare i campi, sincronizzare le attività e configurare la rinuncia alle e-mail. Per connettere un CRM per la prima volta, vedere [Introduzione](getting-started.md#connect-your-crm).

Per rendere disponibili le informazioni e le azioni di Marketo Qualifier in Salesforce o Microsoft Dynamics 365, consulta [Configurare il plug-in CRM](crm-plugin-setup.md).

>[!IMPORTANT]
>
>La connessione Outlook è per rappresentante. Le impostazioni di gestione delle relazioni con i clienti e di conformità descritte più avanti in questo articolo si applicano all’intera organizzazione. Per accedere a tali impostazioni a livello di organizzazione, è necessario appartenere ai gruppi di utenti `Marketo Qualifier` e `Marketo Qualifier Admins`. Gli utenti standard possono utilizzare i dati e i filtri CRM configurati, ma non possono modificare le impostazioni.

## Connetti Outlook

Ogni rappresentante connette il proprio account di Outlook:

1. Selezionare **[!UICONTROL Connetti Outlook]**.
1. Accedi con il tuo account Microsoft.
1. Rivedi e approva l’accesso richiesto.

La connessione consente a Marketo Qualifier di inviare messaggi dalla cassetta postale, riconoscere quando un potenziale cliente risponde e pianificare riunioni nel calendario.

Quando ti connetti, approvi l’accesso che consente a Marketo Qualifier di:

* Riconoscere le risposte dei potenziali clienti.
* Crea e invia e-mail per tuo conto.
* Utilizzare il calendario per pianificare le riunioni.
* Leggi il fuso orario della tua cassetta postale e le ore lavorative per la pianificazione.
* Rimani connesso automaticamente in modo che queste funzioni continuino a funzionare senza richiedere di nuovo l&#39;accesso.

### Approvazioni di Outlook (se necessario)

Per impostazione predefinita, non è richiesta alcuna azione da parte dell’amministratore. Ogni rappresentante approva autonomamente l&#39;accesso quando connette Outlook.

Se l’organizzazione ha disattivato il consenso degli utenti alle app di terze parti in Microsoft 365 o Microsoft Entra, un amministratore Microsoft 365 o Entra deve approvare Marketo Qualifier una volta per l’intera organizzazione. L&#39;amministratore completa l&#39;approvazione prima che i rappresentanti connettano i propri account di Outlook. Dopo l’approvazione a livello di organizzazione, ogni rappresentante può collegare il proprio account.

### Gestione dei dati delle cassette postali in Marketo Qualifier

Marketo Qualifier legge solo le risposte alle e-mail inviate, non il resto della casella in entrata. Non memorizza gli allegati o le e-mail in arrivo al di fuori di un progetto attivo. Le credenziali di accesso archiviate sono crittografate.

## Apri impostazioni CRM

Nel menu di navigazione a sinistra, espandi **[!UICONTROL Amministrazione]** e seleziona **[!UICONTROL Impostazioni amministratore]**. Le impostazioni sono organizzate in due gruppi:

| Gruppo | Elementi |
| --- | --- |
| **[!UICONTROL Integrazioni]** | **[!UICONTROL Connessioni CRM]**, **[!UICONTROL Centro informazioni]** |
| **[!UICONTROL Conformità]** | **[!UICONTROL Impostazioni e-mail]** |

Per il Centro informazioni, vedere [Creare un playbook del Centro informazioni](admin-settings.md#knowledge-center).

## Gestire le connessioni CRM

Seleziona **[!UICONTROL connessioni CRM]**. La pagina contiene schede per **[!UICONTROL Salesforce]** e **[!UICONTROL Microsoft]** (Microsoft Dynamics 365). Ogni scheda mostra uno dei seguenti stati:

| Stato | Significato |
| --- | --- |
| **[!UICONTROL Connesso]** | La connessione è attiva e autenticata. |
| **[!UICONTROL Non attivo]** | Nessuna connessione configurata per questo CRM. |
| **[!UICONTROL Autorizzazioni richieste]** | La connessione è autenticata, ma mancano gli ambiti richiesti. Nella scheda sono elencati gli ambiti mancanti. |

>[!NOTE]
>
>Può essere attivo un solo CRM alla volta. Quando un CRM è connesso, l&#39;altra scheda è disabilitata. Disconnetti il CRM attivo prima di connetterne uno diverso.

Una scheda non configurata mostra **[!UICONTROL Connetti]**. Una scheda configurata mostra **[!UICONTROL Gestisci]** e un menu **[!UICONTROL Altro]** con **[!UICONTROL Modifica configurazione]** e **[!UICONTROL Disconnetti]**.

### Connettere o modificare una connessione

1. Per creare una connessione, selezionare **[!UICONTROL Connetti]** nella scheda CRM. Per aggiornare una connessione esistente, selezionare **[!UICONTROL Altro]** > **[!UICONTROL Modifica configurazione]**.
1. Immettere le credenziali dall&#39;amministratore del sistema CRM.

   >[!BEGINTABS]

   >[!TAB Salesforce]

   Immetti **[!UICONTROL ID client (chiave consumer)]**, **[!UICONTROL URL istanza]** e **[!UICONTROL Segreto client]**. Utilizzare il modulo URL dell&#39;istanza canonica `https://{{mydomain}}.my.salesforce.com`.

   ![Credenziali Salesforce](assets/crm-salesforce-config.png){width="800" zoomable="yes"}

   >[!TAB Microsoft Dynamics]

   Immetti **[!UICONTROL ID client (chiave consumer)]**, **[!UICONTROL ID tenant]**, **[!UICONTROL URL istanza Microsoft Dynamics]** e **[!UICONTROL Segreto client]**. Utilizzare il modulo URL dell&#39;istanza canonica `https://{{mydomain}}.crm.dynamics.com`.

   >[!ENDTABS]

1. Seleziona **[!UICONTROL Connetti]** (o **[!UICONTROL Salva]** durante la modifica).

Se Marketo Qualifier rifiuta le credenziali, identifica la causa, ad esempio credenziali non valide o scadute, autorizzazioni mancanti o un tenant Dynamics non riconosciuto. Correggi il valore e riprova.

>[!IMPORTANT]
>
>Non inviare i segreti del cliente tramite e-mail. Utilizza il canale sicuro approvato della tua organizzazione per condividere le credenziali con chi le immette in Marketo Qualifier.

### Disconnettere una connessione

1. Sulla scheda CRM connessa, selezionare **[!UICONTROL Altro]** > **[!UICONTROL Disconnetti]**.
1. Rivedi l’avviso. Per confermare, selezionare **[!UICONTROL Disconnetti]**.

>[!WARNING]
>
>Quando si disconnette un CRM, i flussi di lavoro in uscita vengono sospesi per tutti i potenziali clienti dell&#39;organizzazione e nessun nuovo potenziale viene sincronizzato dal CRM fino alla riconnessione.

## Mappa campi CRM (mappatura in entrata) {#map-crm-fields-inbound-mapping}

La mappatura in entrata controlla quali campi CRM importa in Marketo Qualifier e dove compaiono. I campi sono raggruppati in sezioni e ogni sezione appartiene a un tipo di entità.

![Mappatura in entrata](assets/crm-conn-salesforce.png){width="800" zoomable="yes"}

1. Sulla scheda CRM connessa, selezionare **[!UICONTROL Gestione]**.
1. Nella scheda **[!UICONTROL Inbound mapping]**, selezionare **[!UICONTROL Add section]**.

   ![Aggiungi sezione](assets/crm-add-section.png){width="800" zoomable="yes"}

1. Nel passaggio **Seleziona sezione**, scegli il tipo di entità, quindi seleziona **[!UICONTROL Successivo]**:

   | Entità | Dove vengono visualizzati i campi |
   | --- | --- |
   | **[!UICONTROL Potenziali clienti]** | Scheda **[!UICONTROL Persona]** di un prospect. |
   | **[!UICONTROL Contatti]** | Record del contatto. I campi dei contatti mappati possono essere visualizzati anche come colonne nell&#39;elenco **[!UICONTROL Lead]**. |
   | **[!UICONTROL Account]** | Scheda **[!UICONTROL Account]**. Vedi [Account](accounts.md). |
   | **[!UICONTROL Opportunità]** | I dettagli dell’opportunità dell’account. |

1. Immettere un **[!UICONTROL nome sezione]** e una **[!UICONTROL descrizione]** facoltativa. Quindi, seleziona **[!UICONTROL Avanti]**.
1. Nel passaggio **[!UICONTROL Aggiungi campo]**, per importare campi CRM, cercarli e selezionarli. Quindi, per continuare, seleziona **[!UICONTROL Avanti]**. Ogni campo contiene **[!UICONTROL Nome visualizzato]**, **[!UICONTROL Nome campo]** e **[!UICONTROL Tipo dati]**.
1. Per le sezioni **[!UICONTROL Potenziali]**, **[!UICONTROL Contatti]**, **[!UICONTROL Account]** e **[!UICONTROL Opportunità]**, attiva **[!UICONTROL Filterabile]** per ogni campo necessario ai rappresentanti nell&#39;elenco [Potenziali](prospects.md#filter-and-find-prospects) o nel [Flusso di lavoro in uscita](outbound-workflows.md#step-2-configure-targeting-filters).

   I tipi supportati includono campi che si collegano a un altro record CRM, ad esempio Proprietario, Creato da, Campagna o Account principale, e campi numerici, ad esempio No. dei dipendenti. Un campo non può essere reso filtrabile se il relativo tipo di dati non supporta il filtro o se è già utilizzato in un’altra sezione.

   I campi dell’account filtrabili consentono ai rappresentanti di filtrare i contatti in base agli attributi dell’account associato, ad esempio settore, area geografica o tipo di account. Possono combinare i filtri account, contatto e opportunità per definire quali contatti sono idonei per un flusso di lavoro in uscita. Il filtro dei campi account è disponibile per Salesforce e Microsoft Dynamics 365.

   I campi dei contatti e degli account filtrabili sono disponibili anche nell&#39;elenco **[!UICONTROL Lead]**. I rappresentanti possono combinare questi campi con i filtri dei lead per trovare i lead in base ai dettagli provenienti dal contatto e dall’account collegati. Gli stessi mapping di campi supportano sia gli elenchi Lead che Contatti.

   In **[!UICONTROL Contatti opportunità personali]**, i campi delle opportunità filtrabili vengono visualizzati come colonne separate con etichette quali **[!UICONTROL Fase (opportunità)]**. Il suffisso distingue gli attributi opportunità dai campi del contatto associato.

1. Nel passaggio **[!UICONTROL Anteprima]**, conferma la selezione e seleziona **[!UICONTROL Aggiungi]**.

I campi collegati a un altro record CRM mostrano il nome del record collegato negli elenchi dei potenziali clienti, nelle pagine dei potenziali clienti e nei token di personalizzazione CRM nelle e-mail.

Per modificare una sezione in un secondo momento, selezionare **[!UICONTROL Modifica]** nella scheda della sezione. Per rimuovere una sezione, selezionare **[!UICONTROL Rimuovi]** nella scheda della sezione. Per rimuovere un singolo campo, seleziona l’azione di eliminazione nella riga del campo. Confermare ogni rimozione.

## Configurare la sincronizzazione delle attività (mappatura in uscita) {#configure-activity-sync-outbound-mapping}

Sincronizzazione attività scrive le attività di Marketo Qualifier outreach nel CRM e in [!DNL Marketo Engage]. Le attività di invio, apertura, clic e risposta dei messaggi e-mail includono il nome del flusso di lavoro in uscita. Anche le riunioni prenotate, le e-mail LinkedIn e le telefonate da flussi di lavoro in uscita vengono registrate nel **[!UICONTROL registro attività]** della persona corrispondente in Marketo Engage:

| Attività | Quando viene registrato |
| --- | --- |
| **[!UICONTROL Riunione vendite prenotata]** | Un potenziale cliente prenota una riunione tramite il collegamento di prenotazione di un rappresentante. |
| **[!UICONTROL Attività di vendita LinkedIn]** | Un rappresentante contrassegna un&#39;attività LinkedInMail come completata. |
| **[!UICONTROL Telefonata di vendita]** | Un rappresentante contrassegna un&#39;attività di telefonata come completata. |

Queste attività di vendita includono il nome del flusso di lavoro in uscita, il rappresentante e dettagli quali l’ora della riunione, il contenuto InMail o le note della chiamata. Vengono registrati automaticamente in background, senza azioni aggiuntive per i rappresentanti, e sono disponibili in tutte le aree di produzione: Nord America, EMEA e Australia.

Gli addetti al marketing possono utilizzare le attività in elenco avanzato trigger e filtri, campagne, punteggi e rapporti. Utilizzare ad esempio il filtro **[!UICONTROL Riunione vendite prenotate]** per trovare le persone che hanno prenotato una riunione vendite da un flusso di lavoro in uscita specifico negli ultimi 30 giorni. Le attività di riunione hanno anche un trigger **[!UICONTROL Riunione vendite libri]** e un filtro **[!UICONTROL Riunione vendite non prenotate]**.

Per configurare la sincronizzazione delle attività:

1. Sulla scheda CRM connessa, selezionare **[!UICONTROL Gestione]**.
1. Apri la scheda **[!UICONTROL Mapping in uscita]**.
1. Attiva **[!UICONTROL Sincronizzazione attività]**. L&#39;impostazione viene salvata immediatamente.

Quando la sincronizzazione delle attività è disattivata, Marketo Qualifier continua a utilizzare i dati CRM in entrata ma non sincronizza le attività di outreach con il sistema CRM o Marketo.

>[!NOTE]
>
>La sincronizzazione delle attività richiede l’accesso in scrittura nel CRM. Se manca l&#39;autorizzazione richiesta, lo switch è disabilitato e Marketo Qualifier richiede di contattare l&#39;amministratore. Per concedere l’accesso in scrittura all’attività, rivolgiti al tuo amministratore CRM.

## Configurare gli elementi di rilievo del marketing {#turn-on-marketo-engagement-filtering}

Marketing Highlights consente ai rappresentanti di trovare e assegnare la priorità ai potenziali clienti in base al loro coinvolgimento live [!DNL Marketo], ad esempio aperture di e-mail e clic. Vedi [Filtra per evidenziazioni marketing](prospects.md#filter-by-marketing-highlights).

Aggiungi il passaggio di flusso **[!UICONTROL Invia a Marketo Qualifier]** a una campagna avanzata in batch o trigger in [!DNL Marketo Engage] per inviare lead qualificati, senza webhook o credenziali API da configurare. Consulta [Configurare gli elementi di rilievo del marketing](marketing-highlights-setup.md) per i prerequisiti e i passaggi.

Marketing Highlights è disponibile in tutte le aree di produzione: Nord America, EMEA e Australia.

## Configurare la rinuncia e-mail globale {#configure-global-email-opt-out}

L’impostazione di rinuncia aggiunge un piè di pagina per l’annullamento dell’iscrizione a ogni e-mail in uscita. Gli utenti standard non possono disattivarla per un singolo messaggio e-mail.

1. Nel menu di navigazione a sinistra, espandi **[!UICONTROL Amministrazione]** e seleziona **[!UICONTROL Impostazioni amministratore]**.
1. Seleziona **[!UICONTROL Impostazioni e-mail]** in **[!UICONTROL Conformità]**.
1. Attiva **[!UICONTROL Includi collegamento di rinuncia in ogni e-mail]**.
1. In **[!UICONTROL Modello per messaggi di rinuncia]** immettere il testo del piè di pagina. Includi il token `{opt_out_link}` in cui dovrebbe essere visualizzato il collegamento per l&#39;annullamento dell&#39;abbonamento cliccabile.

   Ad esempio: `If you'd prefer not to receive these emails, you can {opt_out_link}.`

L’impostazione e il modello vengono salvati automaticamente.

Quando un prospect seleziona il collegamento, Marketo Qualifier smette di inviare e-mail a tale prospect e sincronizza lo stato di rinuncia al CRM connesso. Marketo Qualifier riconosce inoltre chiare richieste di rinuncia nella risposta e-mail di un potenziale cliente, ad esempio &quot;smetti di inviarmi e-mail&quot; o &quot;annulla l’abbonamento&quot;, e contrassegna il potenziale cliente come automaticamente escluso. Vengono applicati gli stessi **[!UICONTROL stati e badge di rinuncia]** e non vengono inviati ulteriori punti di contatto. Non sono necessarie configurazioni aggiuntive. Le risposte che non richiedono chiaramente di interrompere, come ad esempio &quot;non al momento&quot;, non vengono trattate come rinunce. Vedi [Richieste di rinuncia nelle risposte](outbound-workflows.md#opt-out-requests-in-replies).

## Ambito di accesso CRM

Marketo Qualifier legge le entità del sistema di gestione delle relazioni con i clienti di cui ha bisogno e riscrive solo un set definito di dati:

* **Lettura**: utenti, contatti, mapping proprietari, lead, account, opportunità e attività.
* **Scrittura** - Attività di outreach registrate (quando [sincronizzazione attività](#configure-activity-sync-outbound-mapping) è attiva) e stato di rinuncia.

L’amministratore del sistema di gestione delle relazioni con i clienti prepara l’accesso API in Salesforce o Dynamics. Un amministratore di Marketo Qualifier connette quindi il sistema CRM, mappa i campi in entrata e sceglie se sincronizzare le attività. La connessione iniziale richiede l&#39;accesso in sola lettura. La sincronizzazione delle attività e la rinuncia al write-back richiedono l’accesso in scrittura corrispondente.

>[!MORELIKETHIS]
>
>* [Introduzione](getting-started.md)
>* [Account](accounts.md)
