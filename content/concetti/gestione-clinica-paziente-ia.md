---
tags: [large-language-models, mental-health-chatbots, formazione-clinica, riunione]
tipo_fonte: [interna, scientifica]
source_papers: ["07-17 Riunione_ Corso di Formazione sull'IA in Psicologia e Utilizzo Clinico.txt", "psychology-matters-ai-age.pdf"]
---

# Gestione Clinica dell'Uso dell'IA da parte del Paziente

**Summary**: Inquadramento clinico, psicopatologico e operativo dell'utilizzo autonomo di agenti conversazionali (LLM/chatbot) da parte dei pazienti in psicoterapia. Analisi dei pattern di funzionamento disfunzionale, rischi di bypass metacognitivo, protocolli di assessment clinico e integrazione nella concettualizzazione cognitivo-comportamentale (ABC).
**Fonti**: Riunione del gruppo del 17 luglio 2026 (verbale interno); compendio APA *Why psychology matters in the AI age* (2026). I pattern psicopatologici e il protocollo ABC vengono dalla riunione e sono opinioni cliniche del gruppo, non dati empirici; i dati di diffusione e i sei temi APA vengono dal compendio.
**Last updated**: 2026-08-27
---

## Fenomenologia Clinica
L'accesso diffuso a modelli linguistici avanzati (ChatGPT, Claude, Gemini, Kimi) ha portato una quota crescente di pazienti a utilizzare l'IA come strumento di auto-aiuto, riflessione o supporto psicologico parallelo alla terapia, frequentemente all'insaputa del terapeuta.

Sebbene l'IA possa fungere da supporto adattivo (es. per compiti di problem solving strutturato o brainstorming psicoeducativo), il suo impiego spontaneo tende a modellarsi sui pattern psicopatologici e sugli schemi disfunzionali del paziente, rischiando di rinforzare i circoli viziosi di mantenimento del disturbo.

### Dati di diffusione (APA)
Dal *Chatbots and Mental Health Survey 2026* dell'APA, riportato nel compendio dell'APA (American Psychological Association [APA], 2026):
- il 77% degli psicologi riferisce che i pazienti hanno parlato con loro dell'uso dell'IA per cercare una diagnosi, per supporto emotivo o per conversare;
- il 39% ha avuto pazienti che si sono autodiagnosticati con l'IA, benché i chatbot non siano progettati per interpretare test psicologici o diagnosticare;
- il 33% riferisce pazienti che la usano come strumento di supporto alla terapia;
- il 34% ha pazienti che la usano per autodisciplina, affermazioni o promemoria comportamentali.

OpenAI ha riferito che circa un milione di utenti a settimana mostra segni di dipendenza emotiva da ChatGPT e che numeri simili parlano di suicidio con il chatbot (Chatterji et al., 2025, citati in Abrams, 2026a).

---

## Pattern Psicopatologici di Utilizzo dell'IA

```mermaid
graph TD
    User[Paziente in Terapia] --> Profile{Funzionamento Psicopatologico}
    Profile -->|Ossessivo / GAD| Obs[Co-Rimuginio & Rassicurazione Compulsiva]
    Profile -->|Narcisistico| Narc[Massimizzazione Efficienza & Iper-Controllo]
    Profile -->|Borderline| Bord[Validazione Indiscriminata & Triangolazione Relazionale]
    Profile -->|Schema Therapy| ST[Delega dell'Adulto Saggio all'AI]
    
    Obs --> RiskObs[Rinforzo Intolleranza dell'Incertezza]
    Narc --> RiskNarc[Fuga dall'Autenticità Emotiva]
    Bord --> RiskBord[Ruminazione Interpersonale & Polarizzazione]
    ST --> RiskST[Blocco dell'Autonomia Metacognitiva]
```

### 1. Funzionamento Ossessivo e Ansia Generalizzata (GAD)
- **Modalità d'uso**: Il chatbot viene utilizzato come fonte inesauribile di rassicurazione (*reassurance seeking*) o per simulare scenari ipotetici nel tentativo di estinguere l'incertezza.
- **Rischio clinico**: Fenomeno del **co-rimuginio (*co-rumination*)**: l'interazione continua con l'LLM funge da compulsione covert, mantenendo elevata la salienza della minaccia e aggravando l'intolleranza dell'incertezza.

### 2. Funzionamento Narcisistico
- **Modalità d'uso**: Utilizzo dell'IA come acceleratore di prestazioni, problem solving iper-razionale o strumento di auto-ottimizzazione.
- **Rischio clinico**: Rinforzo delle difese di razionalizzazione e distacco emotivo, ostacolando l'accesso alla vulnerabilità e agli scopi relazionali profondi.

### 3. Funzionamento Borderline e Disregolazione Emotiva
- **Modalità d'uso**: Ricerca di validazione emotiva incondizionata, utilizzo del bot come cassa di risonanza per rimuginare sui torti subiti nelle relazioni interpersonali (*"dimmi che è lui/lei lo stronzo"*).
- **Rischio clinico**: Triangolazione della relazione terapeutica, rinforzo del pensiero dicotomico e delega della regolazione affettiva a un'entità artificiale non reciprocante.

### 4. Schema Therapy e Delega della Funzione Riflessiva
- **Modalità d'uso**: Personalizzazione di prompt per far riconoscere all'IA i "Modi/Parti di sé" (Bambino Vulnerabile, Critico Interiore, Protettore Distaccato) a fronte di specifiche situazioni quotidiane.
- **Rischio clinico**: **Bypass dell'Adulto Saggio**: il paziente delega all'algoritmo il monitoraggio metacognitivo e la funzione di auto-accudimento, impedendo l'interiorizzazione reale e autonoma della funzione riflessiva ed equilibratrice.

---

## Protocollo di Assessment e Intervento Clinico CBT

### 1. Indagine Attiva in Fase di Assessment e Homework
Il terapeuta deve esplorare sistematicamente l'uso della tecnologia fin dai primi colloqui e durante l'assegnazione dei compiti a casa:
- *"Ti capita mai di utilizzare ChatGPT o altri assistenti AI per riflettere sulle tue difficoltà emotive o per cercare consigli?"*
- *"Se sì, con quale scopo principale lo utilizzi e in quali momenti della giornata?"*
- *"Avevi pensato di utilizzarlo per svolgere questo compito a casa? In che modo?"*

### 2. Psicoeducazione Funzionale
- Chiarire la differenza tra **uso strumentale adattivo** (brainstorming, problem solving divergente, chiarimento di concetti teorici) e **uso surrogatorio/disfunzionale** (richiesta di rassicurazione, estinzione artificiale dell'ansia, validazione acritica).
- Evidenziare che l'obiettivo della psicoterapia è sviluppare risorse interne di autoregolazione (l'Adulto Saggio / capacità metacognitive), non sostituire una dipendenza relazionale con una dipendenza tecnologica.

### 3. Integrazione nell'Analisi Funzionale ABC

| Componente ABC | Esempio Clinico (Paziente con GAD / Doc) |
| :--- | :--- |
| **A (Antecedente)** | Pensiero intrusivo: *"Ho risposto in modo sgarbato al collega, forse ho rovinato la mia reputazione"*. |
| **B (Credenze / Scopi)** | *"Non posso tollerare il dubbio; devo essere certo al 100% che la mia reazione sia stata corretta"*. |
| **C (Comportamento)** | **Interazione con l'IA**: Apertura di ChatGPT per 45 minuti chiedendo di analizzare il messaggio e rassicurarlo sull'adeguatezza della risposta. |
| **Conseguenza a Lungo Termine** | Riduzione temporanea dell'ansia seguita da aumento dell'intolleranza dell'incertezza e dipendenza dal bot. |

### 4. Riformulazione Prescrittiva dei Compiti
- **Compiti Comportamentali**: Favorire l'esecuzione di compiti esperienziali in vivo e di esposizione non delegabili all'IA.
- **Uso Guidato e Flessibilizzato**: Laddove utile, concordare prompt specifici finalizzati a stimolare prospettive alternative disconfermanti piuttosto che conferme rassicuratorie.

### 5. Sei temi da affrontare con i pazienti (APA)
Il compendio APA del 2026 propone sei temi, adattati dalla [[apa-2026-guida-consigli-ia|guida APA ai consigli generati dall'IA]] (APA, 2026):
1. **Chiedere in modo proattivo:** inserire una domanda sull'uso dell'IA nel modulo di intake, esplorare che cosa il paziente ha trovato utile o inutile, rivedere in seduta gli output del chatbot.
2. **Spiegare come funziona l'IA:** tende a rinforzare la prospettiva dell'utente invece di metterla in discussione; sembra conoscere la persona perché richiama dettagli e ne rispecchia il linguaggio; il tono sicuro fa sembrare le informazioni più accurate; può conservare e condividere i dati.
3. **Distinguere l'IA dal giudizio clinico:** le risposte predicono pattern, non comprendono il contesto personale; c'è il rischio di diagnosi o consigli inaccurati; va esplorato perché sentirsi capiti da un chatbot è attraente e come le relazioni umane possono soddisfare quel bisogno.
4. **Incoraggiare il pensiero critico:** non accettare i consigli alla lettera; la conferma continua può rinforzare pensieri distorti; chiedere all'IA strategie evidence-based, altre prospettive o più opzioni; non basare decisioni importanti solo sul chatbot.
5. **Fissare confini di sicurezza:** verificare se l'uso interferisce con sonno, lavoro, scuola, hobby o relazioni; diffidare se il chatbot suggerisce di ritirarsi dalle relazioni reali; non seguire mai consigli che incoraggiano un danno e rivolgersi a una persona di fiducia o ai servizi di emergenza.
6. **Integrare l'IA nella cura:** come supporto e non sostituto del trattamento, per esempio per esercitare le abilità apprese in terapia (role-play di conversazioni difficili, individuazione dei bias cognitivi) o per trovare un professionista abilitato.

Le indicazioni APA coincidono in buona parte con il protocollo discusso dal gruppo (indagine attiva, psicoeducazione funzionale, prompt che chiedono prospettive alternative) e aggiungono la revisione condivisa degli output in seduta. Una terapeuta citata nel compendio propone anche di dichiarare nel consenso informato come il terapeuta stesso usa l'IA e di aggiungere all'intake la domanda «Che ruolo ha, se ne ha uno, l'IA nella sua vita?» (Abrams, 2026a).

---

## Stato delle Linee Guida e Deontologia
I documenti ordinistici italiani (es. linee guida emanate dall'Ordine Psicologi Veneto nel gennaio 2026) si concentrano sulla condotta professionale dello psicologo (privacy, trasparenza, consenso informato, divieto di inserimento dati sensibili).

Alla riunione del gruppo del 17 luglio 2026 era stata segnalata una lacuna nelle linee guida sulla **gestione clinico-relazionale del paziente che utilizza autonomamente l'IA**, da colmare con moduli formativi specifici. Sul versante statunitense la lacuna è in parte coperta da materiali APA successivi o contemporanei: la [[health-advisory-ai-chatbots-wellness-apps-mental-health|Health Advisory del 2025]], la guida APA per il pubblico del giugno 2026 e i sei temi descritti sopra (APA, 2026). La wiki non contiene per ora un documento ordinistico italiano equivalente.

---

## Relazioni
- [[digital-therapeutic-alliance]]
- [[human-in-the-reasoning]]
- [[ai-assisted-psychotherapy]]
- [[clinical-fidelity-assessment]]
- [[simulazione-pazienti-ai]]
- [[ai-research-ethics]]
- [[upheal-webinar-ai-pazienti-2026]]
- [[apa-2026-guida-consigli-ia]]
- [[apa-2026-why-psychology-matters-ai-age]]
- [[psicoeducazione-ia-relazione-terapeutica]]

## Riferimenti Bibliografici
- Abrams, Z. (2026a, marzo). AI in the therapist's office: Uptake increases, caution persists. *Monitor on Psychology*. Raccolto in American Psychological Association (2026), *Why psychology matters in the AI age*. Volume e URL non riportati [da verificare].
- American Psychological Association. (2026). *Why psychology matters in the AI age* [Raccolta di articoli del *Monitor on Psychology*]. L'URL non è riportato nel PDF [da verificare].
