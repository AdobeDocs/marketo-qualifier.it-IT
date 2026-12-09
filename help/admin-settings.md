---
title: Impostazioni di amministrazione
description: Scopri come gestire i campi di gestione delle relazioni con i clienti, la sincronizzazione delle attività, la rinuncia alle e-mail e altre impostazioni di amministrazione [!DNL Adobe Marketo Qualifier].
feature: Agentic AI, Sales Insights, Account Journeys
role: Admin
internal-label: Administration
autotag-review: '2026-10-08T17:58:28.029Z'
TQID: 'https://experienceleague.adobe.com/2eccZWj1XY7qP20n6GcnBe6PZwNkp0ALhZfOhljwZF8'
product_v2:
  - id: d98caee2-fd67-486e-9513-36435358ebff
    internal-label: Marketo Qualifier
feature_v2:
  - id: f8f8b877-7295-5853-989f-e21f73bc94c4
    internal-label: Administration
  - id: ace0d1fc-8e69-4e6a-a442-37fc40985eea
    internal-label: Account Qualification Agent
subfeature_v2:
  - id: bdb3c167-3513-52b9-948f-cab8397ca360
    internal-label: Knowledge center
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: d869dc2cd17714a4ce23c39c625cb70dbbe00036
workflow-type: tm+mt
source-wordcount: '1565'
ht-degree: 0%
---

# Impostazioni di amministrazione

Utilizza **[!UICONTROL Impostazioni amministratore]** per configurare le integrazioni CRM, gestire il Knowledge Center e configurare la rinuncia e-mail.

Per aprire la pagina di amministrazione, selezionare **[!UICONTROL Amministrazione]** > **[!UICONTROL Impostazioni amministratore]** nel menu di navigazione a sinistra.

![Pagina di destinazione Impostazioni amministratore che mostra il CRM di Salesforce connesso e la mappatura dei campi](assets/admin-settings-default.png){width="800" zoomable="yes"}

[!DNL Adobe Marketo Qualifier] Si connette a Salesforce o Microsoft Dynamics 365. La connessione offre a Account Qualification Agent (AQA) una visualizzazione coerente di lead, account, contatti, attività e proprietari. Marketo Qualifier può anche scrivere le attività di outreach e lo stato di rinuncia al CRM e sincronizzare le attività di outreach con Marketo.

Per configurare le connessioni CRM, il mapping dei campi e la sincronizzazione delle attività, passare a **[!UICONTROL Amministrazione]** > **[!UICONTROL Impostazioni amministratore]** > **[!UICONTROL Connessioni CRM]**. Gli utenti standard possono utilizzare i dati e i filtri CRM configurati, ma non possono modificare queste impostazioni. Per connettere un CRM per la prima volta, vedere [Introduzione](getting-started.md#connect-your-crm).

>[!IMPORTANT]
>
>L&#39;accesso a **[!UICONTROL Impostazioni amministratore]** richiede l&#39;appartenenza ai gruppi di utenti `Marketo Qualifier` e `Marketo Qualifier Admins`.

## MCP CRM e il plug-in incorporato

Marketo Qualifier funziona con il tuo sistema di gestione delle relazioni con i clienti nei seguenti modi:

* **Query MCP CRM**: Account Qualification Agent esegue query sui dati CRM in tempo reale in modo che le risposte e le informazioni riflettano lo stato corrente dei record.
* **Plug-in incorporato**. Il plug-in CRM visualizza informazioni e dati di agente [!DNL Marketo Sales Insights] (MSI) nel CRM. Utilizzare il plug-in per aggiungere un prospect a [!DNL Marketo Qualifier]. Per l&#39;installazione e la configurazione delle azioni di Salesforce, vedere [Configurare il plug-in di gestione delle relazioni con i clienti](crm-plugin-setup.md).
* **Sincronizzazione attività** - Quando un amministratore attiva **[!UICONTROL Sincronizzazione attività]**, le attività di outreach vengono sincronizzate con CRM e Marketo.

### Assegnare la priorità ai lead nel plug-in CRM

Il plug-in CRM fornisce una home predefinita in cui i rappresentanti possono assegnare la priorità ai lead senza uscire dal CRM. Le schede disponibili organizzano il lavoro per origine e intento:

* **[!UICONTROL Elementi di maggiore rilevanza]**: suggerimenti lead pronti per l&#39;azione.
* **[!UICONTROL Elenco oggetti osservati]** - Lead che si stanno monitorando.
* **[!UICONTROL Attività Web]** - Visite recenti al sito da lead noti.
* **[!UICONTROL Attività Web anonima]**—Visite da visitatori non identificati.
* **[!UICONTROL E-mail]**: coinvolgimento e-mail associato ai lead.
* **[!UICONTROL Webinar]**: registrazione e partecipazione al webinar.

Ogni lead può includere un&#39;anteprima e-mail di [!DNL Marketo], un collegamento ai dettagli del lead e una ricerca LinkedIn. Le schede e i dati a cui puoi accedere dipendono dalla configurazione del plug-in di gestione delle relazioni con i clienti.

## Ambito di accesso CRM

Marketo Qualifier legge gli utenti, i contatti, le mappature dei proprietari, i lead, gli account, le opportunità e le attività dal CRM. Scrive solo le attività di outreach registrate e lo stato di rinuncia al CRM e sincronizza le attività di outreach con Marketo. L’amministratore del sistema di gestione delle relazioni con i clienti prepara l’accesso API in Salesforce o Dynamics. Un amministratore di Marketo Qualifier connette quindi il sistema CRM, mappa i campi in entrata e sceglie se sincronizzare le attività.

>[!NOTE]
>
>I passaggi delle credenziali in [Introduzione](getting-started.md#connect-your-crm) descrivono l&#39;accesso in lettura agli oggetti CRM. Per concedere l’accesso in scrittura corrispondente richiesto dalla configurazione del sistema di gestione delle relazioni con i clienti, rivolgiti al tuo amministratore del sistema di gestione delle relazioni con i clienti se attivi la sincronizzazione delle attività o la rinuncia al write-back.

## Mappa campi CRM (mappatura in entrata)

Dopo aver connesso il CRM, selezionare **[!UICONTROL Gestisci]** per la connessione e aprire **[!UICONTROL Mappatura in entrata]**. La mappatura in entrata controlla quali campi di gestione delle relazioni con i clienti vengono estratti da Marketo Qualifier nell’applicazione.

1. **[!UICONTROL Aggiungi sezione]** di Select.
1. Immettere un nome e una descrizione per la sezione.
1. Select un tipo di entità. Il sistema seleziona **[!UICONTROL Potenziali]** per impostazione predefinita. Sono inoltre disponibili **[!UICONTROL Contatti]**, **[!UICONTROL Account]** e **[!UICONTROL Opportunità]**.
1. Per importare i campi CRM, selezionali.

   Ogni riga di campo visualizza il relativo **[!UICONTROL Nome visualizzato]**, **[!UICONTROL Nome campo]** e **[!UICONTROL Tipo di dati]**.

1. Attiva **[!UICONTROL Filterable]** per ogni campo di prospect, contatto, account o opportunità che desideri rendere disponibile come filtro nell&#39;elenco **[!UICONTROL Prospect]** e nel [targeting di flussi di lavoro in uscita](outbound-workflows.md#step-2-configure-targeting-filters).

   I tipi supportati includono campi che si collegano a un altro record del sistema di gestione delle relazioni con i clienti: Proprietario, Campagna, Account principale oppure campi numerici, ad esempio No. dei dipendenti. Un campo è filtrabile se il relativo tipo di dati supporta il filtro o se è già utilizzato in un’altra sezione.

1. Visualizzare l&#39;anteprima della sezione e selezionare **[!UICONTROL Aggiungi]**.

I campi mappati vengono visualizzati nelle aree corrispondenti di Marketo Qualifier:

* I campi prospect vengono visualizzati nella scheda **[!UICONTROL Persona]**.
* I campi dei contatti mappati possono essere visualizzati come colonne nell&#39;elenco **[!UICONTROL Lead]**. I campi dei contatti e degli account filtrabili sono disponibili anche come filtri dei lead, utilizzando la stessa configurazione dell&#39;elenco **[!UICONTROL Contatti]**.
* I campi Account vengono visualizzati nella scheda **[!UICONTROL Account]**. In una sezione con il tipo di entità **[!UICONTROL Account]**, rendi i campi filtrabili in modo che i rappresentanti possano filtrare i contatti in base agli attributi del proprio account associato, ad esempio settore, area geografica o tipo di account.
* I campi dell&#39;opportunità vengono visualizzati nella sezione **[!UICONTROL Opportunità account]**. I campi delle opportunità filtrabili vengono inoltre visualizzati come colonne proprie in **[!UICONTROL Contatti opportunità personali]**, con etichette quali **[!UICONTROL Fase (opportunità)]** per distinguerli dai campi dei contatti.

I campi di collegamento a un altro record CRM mostrano il nome del record collegato negli elenchi dei potenziali clienti, nelle pagine dei potenziali clienti e nei token di personalizzazione e-mail.

Il filtro dei campi account è disponibile per Salesforce e Microsoft Dynamics 365. I rappresentanti possono combinare i campi filtrabili account, contatto e opportunità per trovare contatti e definire criteri di targeting per i flussi di lavoro in uscita.

## Configurare la sincronizzazione delle attività (mappatura in uscita)

Activity Sync scrive le attività e-mail e il follow-up delle vendite dai flussi di lavoro in uscita alla persona corrispondente in [!DNL Marketo Engage]. Oltre a tenere traccia del coinvolgimento e-mail, registra **[!UICONTROL Riunione vendite prenotata]**, **[!UICONTROL Attività vendite collegate]** e **[!UICONTROL Chiamata telefonica vendite]** quando i rappresentanti completano tali attività.

Le attività includono il nome del flusso di lavoro in uscita, il rappresentante e i dettagli della riunione o dell’attività. Gli addetti al marketing possono utilizzarli in elenchi avanzati, campagne, punteggi e rapporti. Vengono registrati automaticamente in background e sono disponibili in Nord America, EMEA e Australia. Per informazioni dettagliate sull&#39;attività e un esempio di elenco avanzato, vedere [Configurare la sincronizzazione attività](integrations.md#configure-activity-sync-outbound-mapping).

1. Da **[!UICONTROL connessioni CRM]**, selezionare **[!UICONTROL Gestisci]** per il CRM connesso.
1. Apri **[!UICONTROL Mappatura in uscita]**.
1. Attiva **[!UICONTROL Sincronizzazione attività]** per sincronizzare nuovamente le attività di Marketo Qualifier Outreach con CRM e Marketo.

Quando la sincronizzazione delle attività è disattivata, Marketo Qualifier continua a utilizzare i dati CRM in entrata ma non sincronizza le attività di distribuzione con il tuo CRM o Marketo.

## Configurare le regole di sincronizzazione CRM

Marketo Qualifier può riscrivere automaticamente gli aggiornamenti dello stato del lead in Salesforce e Microsoft Dynamics quando un potenziale cliente si sposta attraverso un flusso di lavoro in uscita, in modo che i rappresentanti non aggiornino più il sistema CRM manualmente.

### Funzionamento delle regole di sincronizzazione CRM

Un aggiornamento può eseguire il targeting del record **[!UICONTROL Lead]**, **[!UICONTROL Contatto]**, **[!UICONTROL Account]** o **[!UICONTROL Opportunità]**, non solo del lead.

Gli aggiornamenti vengono attivati nei seguenti momenti del flusso di lavoro in uscita:

* Aggiunto a un flusso di lavoro, a una risposta o a una riunione prenotata
* Rimosso da un rappresentante o da un flusso di lavoro completato senza risposta
* Rinuncia o e-mail non recapitata

I valori dei campi possono essere personalizzati con token dinamici in modo che l’aggiornamento del sistema di gestione delle relazioni con i clienti rifletta il percorso effettivo del potenziale cliente anziché un valore statico. I token forniscono dettagli quali il nome del rappresentante, il nome del flusso di lavoro in uscita e la data e l’ora della riunione.

Vengono scritti solo valori compatibili con CRM, un campo non riuscito non blocca gli altri e i problemi temporanei vengono ritentati automaticamente. Ogni aggiornamento viene tracciato in modo da poter vedere cosa è sincronizzato e cosa richiede attenzione.

### Configurare le regole di sincronizzazione CRM

Per impostare le regole di sincronizzazione CRM:

1. Nel menu di navigazione a sinistra, espandi **[!UICONTROL Amministrazione]** e seleziona **[!UICONTROL Impostazioni amministratore]** > **[!UICONTROL Connessioni CRM]**.
1. Select **[!UICONTROL Gestione]** per il CRM connesso, quindi selezionare **[!UICONTROL Regole di sincronizzazione]**.
1. Scegli l’entità CRM di destinazione e i campi, mappali ai momenti del flusso di lavoro riportati sopra e attiva l’opzione.

Con le regole di sincronizzazione CRM configurate, i team di vendita visualizzano lo stato accurato e aggiornato di lead, contatti, account e opportunità, riducendo il ritardo dei dati e il lavoro manuale.

## Crea un playbook per un Knowledge Center {#knowledge-center}

Il **[!UICONTROL Centro conoscenze]** consente al Account Qualification Agent (AQA) di accedere ai materiali di vendita. Marketo Qualifier utilizza questi materiali per generare ricerche, approfondimenti sulle qualifiche e attività di sensibilizzazione che riflettono il modo in cui l’organizzazione vende. Solo gli amministratori possono creare e gestire la playbook.

![Centro conoscenze](assets/knowledge-center.png){width="800" zoomable="yes"}

1. Nel menu di navigazione a sinistra, espandi **[!UICONTROL Amministrazione]**, seleziona **[!UICONTROL Impostazioni amministratore]** e seleziona **[!UICONTROL Centro conoscenze]**.
1. Imposta **[!UICONTROL Nome società]** e **[!UICONTROL URL società]** utilizzati da Marketo Qualifier per eseguire ricerche nella società e bozze di e-mail.
1. Carica giochi di vendita, profili cliente ideali (ICP), guide di posizionamento e altro materiale promozionale in formato PDF, PPTX o DOCX.
1. **[!UICONTROL Genera playbook]** Select.

La pagina mostra lo stato dell’ultimo playbook creato e fornisce l’azione successiva dopo il caricamento del contenuto. Per recuperare lo stato più recente dopo una compilazione, selezionare **[!UICONTROL Aggiorna]**.

In ogni documento caricato viene inoltre visualizzato il relativo stato di elaborazione, ad esempio **[!UICONTROL Pronto]**, e la data dell&#39;ultimo aggiornamento.

>[!NOTE]
>
>L&#39;elaborazione di un playbook può richiedere fino a 24 ore.

Quando il playbook è pronto, i rappresentanti possono utilizzarlo in due posizioni:

* **Prompt e-mail in uscita** - In un prompt punto di contatto, assegnare un nome al documento e descrivere il contesto da utilizzare. Immettere ad esempio `Use the ABC positioning guide from the Knowledge Center and focus on the security value proposition`. Consulta [Configurare i punti di contatto](outbound-workflows.md#step-3-generate-and-review-touchpoints).
* **Chat AI**: fare riferimento al Centro informazioni nella domanda. Immettere ad esempio `From the Knowledge Center, help me position the security solution for ABC Corp before tomorrow's call`. Vedi [Chat AI](ai-assistant.md).

In entrambi i casi, il contenuto generato riflette i messaggi nel playbook anziché la ricerca generica.

## Configurare la rinuncia e-mail globale

1. Nel menu di navigazione a sinistra, espandi **[!UICONTROL Amministrazione]** e seleziona **[!UICONTROL Impostazioni amministratore]**.
1. Seleziona **[!UICONTROL Impostazioni e-mail]** in **[!UICONTROL Conformità]**.
1. Per aggiungere un piè di pagina per l&#39;annullamento dell&#39;iscrizione alle e-mail in uscita, attiva **[!UICONTROL Includi collegamento di rinuncia in ogni e-mail]**.
1. In **[!UICONTROL Modello per messaggi di rinuncia]** immettere il testo del piè di pagina. Includi il token `{opt_out_link}` in cui viene visualizzato il collegamento per annullare l&#39;abbonamento.

Le impostazioni vengono salvate automaticamente.

Quando un prospect seleziona il collegamento, Marketo Qualifier interrompe l’invio di e-mail al prospect e sincronizza lo stato di rinuncia al CRM connesso. Marketo Qualifier riconosce le richieste di rinuncia nella risposta e-mail di un potenziale cliente, ad esempio &quot;smettila di inviarmi e-mail&quot; o &quot;annulla l’iscrizione&quot;, e contrassegna il potenziale cliente come rifiutato. Vengono applicati gli stessi **[!UICONTROL stati e badge di rinuncia]** e non vengono inviati ulteriori punti di contatto. Non sono necessarie configurazioni aggiuntive. Le risposte che non richiedono chiaramente di interrompere, come ad esempio &quot;non al momento&quot;, non vengono trattate come rinunce. Vedi [Richieste di rinuncia nelle risposte](outbound-workflows.md#opt-out-requests-in-replies).

## Riferimento: parametri API di esempio

Il team di gestione delle relazioni con i clienti può utilizzare questi esempi per confermare che l’accesso in lettura restituisca i campi lead previsti.

### Esempio di Dynamics OData

```text
$select=fullname,_ownerid_value,leadid,emailaddress1,jobtitle,statuscode,createdon,modifiedon,statecode
$filter=_ownerid_value eq '<crmUserId>' [AND additional filters]
$expand=Lead_ActivityPointers(...),parentaccountid(...)
$orderby=modifiedon desc
```

### Esempio di SOQL per Salesforce

```sql
SELECT Id, Salutation, FirstName, LastName, Name, Title, Company, Email,
  LeadSource, Status, OwnerId, LastModifiedDate, LastActivityDate, CreatedDate,
  (SELECT Id, Subject, ActivityDate, Status FROM Tasks ORDER BY ActivityDate DESC LIMIT 1),
  (SELECT Id, Subject, ActivityDateTime FROM Events ORDER BY ActivityDateTime DESC LIMIT 1)
FROM Lead
WHERE OwnerId = '<crmUserId>' AND IsDeleted = false
ORDER BY LastModifiedDate DESC
```

>[!MORELIKETHIS]
>
>* [Introduzione](getting-started.md)
>* [Potenziali clienti](prospects.md)
