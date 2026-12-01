---
tags: [psychotherapy, automation-bias, large-language-models]
tipo_fonte: [scientifica, interna]
source_papers: ["AI in Psicoterapia 2023-2026.docx", "fpsyg-16-1550621.pdf", "psychology-matters-ai-age.pdf"]
---

# Cognitive Offloading e Diagnostic Deskilling in Psicoterapia

**Summary**: Processo di decadimento neurocognitivo e professionale in cui la delega sistematica all'IA dei processi di memorizzazione anamnestica, sintesi tematica e formulazione diagnostica produce "debito cognitivo", atrofia della memoria di lavoro in seduta e vulnerabilità all'automation bias.
**Fonti**: Signorini & Paganin (2026, *Frontiers in Psychology*, DOI: 10.3389/fpsyg.2026.1690291); Parasuraman & Manzey (2010); [[ai-in-psicoterapia-2023-2026|AI in Psicoterapia 2023-2026 (rassegna interna)]].
**Last updated**: 2026-08-27
---

## Il Meccanismo del "Cognitive Offloading" (Scaricamento Cognitivo)

Il **Cognitive Offloading** clinico si verifica quando il terapeuta affida all'infrastruttura algoritmica (come trascrittori intelligenti, AI scribes e sintetizzatori automatici di seduta) compiti cognitivi complessi:
- La memorizzazione e l'aggiornamento dei dettagli anamnestici;
- L'estrazione tematica dei nuclei emotivi ricorrenti;
- La strutturazione delle note di avanzamento della terapia.

Se a breve termine questo meccanismo riduce il carico percepito, a lungo termine genera un severo **"debito cognitivo"**:

```mermaid
flowchart TD
    subgraph Deleghe ["Delega all'Infrastruttura Algoritmica"]
        D1["AI Scribes / Trascrizione Continua"]
        D2["Sintesi Automatica delle Sedute"]
        D3["Formulazioni Diagnostiche Predittive"]
    end

    subgraph ImpattoCognitivo ["Conseguenze Neurocognitive"]
        I1["Disuso della Memoria di Lavoro Clinica"]
        I2["Perdita di Prontezza nel Connettere i Temi in Real-Time"]
        I3["Dipendenza Disfunzionale dalle Note dell'IA"]
    end

    subgraph Deskilling ["Esiti Clinici e Deontologici"]
        E1["Diagnostic Deskilling: Atrofia del Ragionamento Diagnostico"]
        E2["Automation Bias: Accettazione Acritica degli Output"]
        E3["Incapacità di Cogliere Dettagli Idiosincratici e Non Verbali"]
    end

    Deleghe --> ImpattoCognitivo
    ImpattoCognitivo --> Deskilling
```

---

## Diagnostic Deskilling e Automation Bias

### 1. Diagnostic Deskilling (De-professionalizzazione Diagnostica)
L'apprendimento e il mantenimento dell'expertise clinica richiedono un faticoso e continuo esercizio di:
- Formulazione di ipotesi multiple;
- Confronto con segnali deboli e contraddittori;
- Test e scarto attivo di piste diagnostiche.

Quando il clinico viene costantemente anticipato o sollevato da ipotesi pre-confezionate dall'IA, questo circuito neurofunzionale si atrofizza, rendendo il terapeuta progressivamente dipendente e insicuro nell'elaborazione autonoma.

### 2. Automation Bias
L'**Automation Bias** è la tendenza euristica a sovrastimare l'affidabilità, la correttezza e l'esaustività di un sistema automatizzato.
- Dinanzi a un testo redatto dall'LLM con un linguaggio tecnico assertivo, impeccabile grammatica e ricchi rimandi concettuali, il clinico tende ad abbassare la soglia di vigilanza critica.
- Si rischia di ignorare o svalutare evidenze relazionali, corporee o idiosincratiche manifeste che contraddicono la categorizzazione dell'algoritmo.

---

## Tabella Comparativa degli Impatti Cognitivi

| Funzione Clinica | Esercizio Tradizionale | Delega all'IA (Offloading) | Presidio Protocollato ([[sadar-framework\|SADAR]]) |
| :--- | :--- | :--- | :--- |
| **Memoria di Lavoro** | Allenamento continuo in seduta per associare temi | Atrofia da disuso; consultazione continua di note | Stimolata nel richiamo differito post-seduta |
| **Generazione Ipotesi** | Faticosa esplorazione intuitivo-analitica | Accettazione passiva di pattern suggeriti | **L'IA è costretta a produrre 3 ipotesi divergenti** |
| **Vigilanza Critica** | Revisione e dubbio sistematico | Illusione di accuratezza (Automation Bias) | Rigetto attivo delle allucinazioni e integrazione umana |
| **Focus in Seduta** | Attenzione fluttuante e sintonizzazione corporea | Distrazione da dashboard / registrazione | **Nessuna tecnologia durante la seduta** |

---

## Contromisure e Standard Operativi

- **Intenzionale Attrito Cognitivo**: Rifiutare l'automazione totale dei processi decisionali; impiegare prompt che costringano al ragionamento divergente (come previsto dal metodo 3-2-1 del [[sadar-framework|SADAR]]).
- **Mantenimento di Compiti Mentali Non Delegabili**: La stesura della concettualizzazione del caso e la formulazione diagnostica devono rimanere atti intellettuali prioritariamente umani.
- **Formazione Continua sui Bias Tecnologici**: Inserimento dell'automation bias nei curricula ECM e di specializzazione per psicoterapeuti.

### Il cognitive offloading nell'istruzione
- Il *cognitive offloading* è l'uso di supporti esterni per svolgere compiti cognitivi (Risko & Gilbert, 2016, citati in Jose et al., 2025). In ambito educativo, Jose et al. (2025) osservano che l'IA facilita il compito ma riduce le occasioni di richiamo attivo e di problem solving.
- Le contromisure didattiche che propongono sono vicine all'«attrito cognitivo intenzionale» descritto sopra: rielaborare con parole proprie le risposte dell'IA, sessioni periodiche di lavoro senza IA, discussione tra pari (Jose et al., 2025). L'articolo riguarda gli studenti, non i clinici: l'estensione alla formazione in psicoterapia è un'analogia, non un dato. Vedi [[jose-et-al-2025]].

### Evidenze empiriche sull'offloading verso l'IA
Gli studi seguenti sono riportati da un articolo divulgativo del *Monitor on Psychology* (Abrams, 2026b) e non sono stati verificati sugli originali.
- **Perché si delega:** si delega un compito quando lo strumento lo svolge meglio o quando fa risparmiare fatica, perché le persone tendono a scegliere la via cognitivamente meno costosa (*cognitive misers*; Fiske & Taylor, 1984, citati in Abrams, 2026b). Delegare la memoria migliora la prestazione finché l'informazione salvata è disponibile; se manca, si ricorda meno che affidandosi solo alla memoria (Grinschgl et al., 2021, citati in Abrams, 2026b). L'uso del GPS è stato associato a un peggiore senso dell'orientamento (Miola et al., 2024; Dahmani & Bohbot, 2020, citati in Abrams, 2026b).
- **Pensiero critico:** in uno studio su 319 lavoratori della conoscenza, chi aveva più fiducia nell'IA generativa dichiarava di esercitare meno pensiero critico quando la usava (Lee et al., 2025, citati in Abrams, 2026b). Chi si documentava con strumenti di IA invece che con una normale ricerca web scriveva consigli più brevi e meno dettagliati, giudicati dai lettori meno utili e meno affidabili (Melumad et al., 2025, citati in Abrams, 2026b). Lo studio EEG del MIT su [[cognitive-debt-in-generative-ai|debito cognitivo]] è indicato dall'articolo come non ancora sottoposto a revisione (Kosmyna et al., 2025, citati in Abrams, 2026b).
- **Uso strutturato:** su 150 partecipanti, i saggi scritti con ChatGPT guidato da prompt strutturati (riflessione autonoma, ricerca mirata, revisione critica dell'argomento) hanno ottenuto i punteggi più alti dagli esperti, rispetto a senza IA e a ChatGPT senza guida (Gerlich, 2025, citato in Abrams, 2026b). Gerlich propone di rovesciare il prompting abituale: ragionare prima da soli, porre domande puntuali senza rivelare il progetto, poi dare all'IA domanda e soluzione chiedendo un riscontro, per ridurre l'ancoraggio. La logica è la stessa dell'«attrito cognitivo intenzionale» descritto sopra.
- **Metacognizione:** in un esperimento su 250 dipendenti di una società di consulenza, l'accesso a ChatGPT ha prodotto lavori giudicati più creativi soprattutto in chi aveva alte capacità metacognitive, che usava l'IA in modo deliberato e non passivo (Lu et al., 2025, citati in Abrams, 2026b).
- **Deskilling in medicina:** in un esperimento naturale in Polonia, il tasso di rilevazione dei polipi nelle colonscopie eseguite senza IA è sceso dal 28,4% al 22,4% nei 3 mesi successivi all'introduzione dell'IA nel flusso di lavoro (Budzyń et al., 2025, citati in Abrams, 2026b). È probabilmente lo studio sui gastroenterologi citato alla Giornata Nazionale della Psicologia 2026 (vedi [[automation-bias-clinical-reasoning]]). Un progetto finanziato dalla NSF studia in radiologia e chirurgia laparoscopica se l'IA accelera il decadimento di abilità già apprese, se chi si forma con l'IA impara meno a fondo e se l'IA rende i clinici troppo sicuri di sé (Abrams, 2026b).
- **Esperti e novizi:** gli esperti valutano meglio gli output dell'IA, i novizi faticano a riconoscerne gli errori; le organizzazioni però non sanno sempre distinguere gli uni dagli altri. Una proposta è l'analisi dei compiti, che separa i compiti da completare da quelli che servono ad apprendere (Abrams, 2026b). Per la formazione clinica questo suggerisce di tenere la concettualizzazione del caso tra i compiti di apprendimento non delegabili, che è un'inferenza, non un dato.

---

## Relazioni
- [[moral-buffering-e-deskilling-etico]]
- [[sadar-framework]]
- [[digital-analytic-third]]
- [[sindrome-impostore-ia-specifica]]
- [[artificial-intelligence-replacement-dysfunction]]
- [[tecnostress-e-paradosso-sovradocumentazione]]
- [[ai-in-psicoterapia-2023-2026]]
- [[jose-et-al-2025]]
- [[cognitive-debt-in-generative-ai]]
- [[apa-2026-why-psychology-matters-ai-age]]
- [[automation-bias-clinical-reasoning]]

## Riferimenti Bibliografici
- Abrams, Z. (2026b, luglio/agosto). How AI is reshaping human skills and thinking. *Monitor on Psychology*. Raccolto in American Psychological Association (2026), *Why psychology matters in the AI age*. Volume e URL non riportati [da verificare].
- Jose, B., Cherian, J., Verghis, A. M., Varghise, S. M., S, M., & Joseph, S. (2025). The cognitive paradox of AI in education: Between enhancement and erosion. *Frontiers in Psychology*, *16*, 1550621. https://doi.org/10.3389/fpsyg.2025.1550621
- Parasuraman, R., & Manzey, D. H. (2010). Complacency and bias in human use of automation: An attentional integration. *Human Factors*, *52*(3), 381–410. https://doi.org/10.1177/0018720810376055
- Signorini, S., & Paganin, W. (2026). Artificial intelligence as a digital analytic third: The SADAR framework for reflective supervision in psychotherapy. *Frontiers in Psychology*, *17*, 1690291. https://doi.org/10.3389/fpsyg.2026.1690291
