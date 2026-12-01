# Wiki Log

Registro cronologico di acquisizioni, query e manutenzione.

## [2026-10-17] lint | ripristino integrità ancore e collegamenti sommario index.md
- Rimosso il pattern `[[#Indice Knowledge Base|↑]]` inserito all'interno delle righe di intestazione Markdown (`##` e `###`). L'inserimento di un wikilink nel testo del titolo alterava gli slug HTML (aggiungendo trattini di coda) e impediva la risoluzione delle ancore di sezione in Obsidian e Quartz.
- Verificata la corrispondenza 100% tra tutti i link del sommario (`> [!abstract]`) e i relativi target di sezione sia nell'indice locale (`wiki/index.md`) che nell'indice pubblico (`quartz/content/index.md`).
- Mantenuto il collegamento pulito `↑ Torna al sommario` al termine di ciascuna sezione.

## [2026-10-17] lint | preservazione Sezione 7 locale e separazione da indice online
- Ripristinata la Sezione 7 ("Attività del Gruppo: Riunioni ed Eventi") in `wiki/index.md` (10 note di riunione e 7 eventi esterni) ad uso esclusivo locale su Obsidian.
- Confermato che `quartz/content/index.md` rimane strutturato sulle 6 sezioni tematiche senza la Sezione 7 e senza note di riunione.
- Aggiornato `agent.md` per formalizzare la distinzione tra indice locale (7 sezioni) e indice per la pubblicazione online su Quartz (6 sezioni).

## [2026-10-17] lint | rimozione riunioni interne e consolidamento su 6 sezioni
- Rimosse le note delle riunioni interne del gruppo dalla pubblicazione pubblica di Quartz (mantenute localmente in `wiki/`).
- Aggiornato `quartz.config.yaml` con `ignorePatterns` per escludere note di riunione interne (`*riunione*`, `03-13-avvio*`, `05-11-discussione*`).
- Riorganizzato `index.md`: eliminata la Sezione 7 ("Attività del Gruppo") e ricollocati i 7 eventi e seminari esterni nei relativi macro-domini tematici (Sezione 2, 4, 5 e 6).
- Aggiornato il totale e il sommario della wiki su 6 macro-sezioni tematiche coerenti.
- Aggiornato `agent.md` per formalizzare la policy di pubblicazione selettiva.

## [2026-09-01] ingest | 2603.27146v3.pdf
- Ingestito il paper "Learning to Predict Future-Aligned Research Proposals with Language Models".
- Creata la pagina `2603-27146v3.md` con Efficacia, Limiti/Rischi e Riferimenti.
- Aggiornato `index.md` nella sezione Lotti 17-21 con il nuovo riferimento bibliografico.

## [2026-09-01] ingest | 2601.10970v2.pdf
- Ingestito il paper "Simulating Couple Conflict: Designing A Multi-Agent System for Therapy Training and Practice".
- Creata la pagina `2601-10970v2.md` con l'estrazione di Efficacia, Limiti/Rischi e Riferimenti.
- Aggiornato `index.md` nella sezione Lotti 17-21 con il nuovo riferimento bibliografico.
## [2026-09-01] ingest | 2509.13324v3.pdf
- Ingested paper Benosman (2026) sullo STAMP-LLM Framework e validazione test psicometrici negli LLM.
- Creata la pagina `2509-13324v3.md` con l'estrazione di Efficacia, Limiti/Rischi e Riferimenti.
- Aggiornato `index.md` con il collegamento corretto al paper e ai concetti correlati nella sezione Lotti 17-21.

## [2026-08-27] ingest | 2507.04491v2.pdf
- Creata la pagina di sintesi del paper `lin-2026.md`.
- Create pagine di concetti correlati: `measurement-phantoms.md`, `dual-validity-framework.md`, `pseudoreplication.md`.
- Inizializzato `index.md` con i collegamenti alle nuove pagine.

## [2026-08-27] ingest | batch
- Acquisite 8 fonti in parallelo tramite sub-agenti: `JML_1001.pdf`, `wulff-mata-2025-escaping...pdf`, `Using_Large_Language_Models_in_Psychological_Resea.pdf`, `2605.24351v1.pdf`, `2603.27146v3.pdf`, `final_textbook_genAIinpsychologyresearchandtraining.pdf`, `13428_2025_Article_2938.pdf`, `s44163-025-00495-3.pdf`.
- Create 8 nuove pagine di sintesi paper.
- Create 16 nuove pagine di concetti correlati.
- Aggiornato centralmente `index.md` con i collegamenti alle nuove pagine.

## [2026-08-27] lint | health-check e consolidamento
- Eseguito controllo LINT su tutta la wiki.
- Risolti i link orfani per `ai-literacy-in-academia.md` e `wang-et-al-2026.md`.
- Fusa `ethical-considerations-llm.md` e `research-ethics-and-ai.md` in `ai-research-ethics.md` per prevenire Jangle Fallacy.
- Create le pagine di sintesi teorica e operativa `anthropomorphism-in-ai.md` e `hybrid-ai-research-workflows.md` per colmare i gap concettuali.
- Aggiornato `index.md`.

## [2026-08-27] lint | conformità  formato standard e indicizzazione APA
- Riformattate tutte le 29 pagine secondo la struttura standard obbligatoria di `agent.md` (frontmatter YAML, Definizione Operativa con Utilità  CBT, Evidenze con citazioni e Riferimenti Bibliografici APA, Relazioni con '- Vedi anche:').
- Rinominate le 9 pagine di paper e articoli da nomi grezzi raw (`2507.04491v2.md`, ecc.) a convenzione di citazione APA (`lin-2026.md`, `wulff-mata-2026.md`, `hagihara-miyazawa-2026.md`, `camelo-guerrero-diaz-rodriguez-2026.md`, `tingelhoff-et-al-2024.md`, `adeyemi-2024.md`, `adamkovic-2025.md`, `mabirizi-et-al-2025.md`, `wang-et-al-2026.md`).
- Aggiornati tutti i wiki-link interni incrociati nelle pagine concettuali e di paper.
- Aggiornato `index.md` con indicizzazione completa delle fonti in formato citazione APA.

## [2026-08-27] catalog | mappatura e indicizzazione cartella raw
- Eseguito il comando `Catalog` secondo lo schema di `agent.md`.
- Generato il file `catalogo_raw.md` contenente la biblioteca indicizzata di tutti i 9 documenti sorgente in `raw/` ordinati alfabeticamente, con tipologia, titolo esteso, citazione APA e sintesi descrittiva (< 100 parole).


## [2026-08-27] query | guide-genai-literature-review
- Generata una sintesi operativa per le revisioni della letteratura e salvata come guida persistente nella wiki (`guide-genai-literature-review.md`).

## [2026-08-27] ingest | testuali clinici (batch parziale)
- Elaborati in background 5 file testuali su seminari e riunioni (000, 03-13, 04-17, 04-20, 05-08).
- Aggiunte 5 pagine di sintesi e 8 nuovi concetti clinici/applicativi (es. human-in-the-reasoning, augmented-psychotherapy).
- Indice aggiornato con le nuove sezioni dedicate ai meeting clinici.
- Batch 1 completato (10 file).

- Batch 2 elaborato.

- Batch 3 elaborato.

- Batch 4 elaborato.


## [2026-08-27] ingest | testuali clinici (lotto di sicurezza 2)
- Elaborati in sicurezza altri 5 file testuali per evitare RESOURCE_EXHAUSTED.
- Aggiunte sintesi (05-11, 06-05, 06-10, 07-08, 07-10) e 11 concetti avanzati associati (es. modello centauro, uso problematico, SaMD).
- Indice aggiornato correttamente inserendo i link nelle rispettive sezioni.

## [2026-08-27] ingest | paper accademici (lotto di sicurezza 3)
- Ingestiti in sicurezza 5 paper scientifici PDF (serie Elsevier/Sage).
- Aggiunte sintesi (1-s2.0-*, 10.1177_*) e 10 nuovi concetti metodologici e teorici (es. active-ai-therapeutic-agent, simulated-empathy, domain-shift).
- Indice aggiornato correttamente inserendo i link nelle sezioni appropriate (Articoli e Concetti).

## [2026-08-27] ingest | batch misto clinico-scientifico (lotto 4)
- Ingestiti 1 file testuale (07-17) e 4 paper scientifici PDF (11920_*, 2407_*, 2504_*, 2505_*).
- Aggiunti 11 concetti fondamentali: tra cui llm-wiki, bottom-up-documentation, calibrated mismatches, CRDIAL, sycophantic-mirroring, in-session warning signs e risk-ontology.
- Aggiornato index.md nei nodi appropriati.

## [2026-08-27] ingest | batch scientifico (lotto 5)
- Ingestiti 5 paper scientifici PDF (2507_*, 2508_*, 2509_*).
- Aggiunti 11 concetti fondamentali: tra cui genuineness-gap, credibility-gap, STAMP-LLM, dsm5agentflow.
- Aggiornato index.md nei nodi appropriati.

## [2026-08-27] ingest | batch scientifico (lotto 6)
- Ingestiti 5 paper scientifici PDF (2510_*, 2511_*, 2512_*).
- Aggiunti 10 concetti fondamentali: tra cui psycholextherapy, semantic-drift, open-weight-privacy-compliant, synthetic-psychopathology.
- Aggiornato index.md nei nodi appropriati.

## [2026-08-27] ingest | batch scientifico (lotto 7)
- Ingestiti 5 paper scientifici PDF (2512_*, 2601_*).
- Aggiunti 10 concetti fondamentali: tra cui applied-theory-of-mind-llm, reflective-interpretability, dynamic-boundary-mediation-framework.
- Aggiornato index.md nei nodi appropriati.

## [2026-08-27] ingest | batch scientifico (lotto 8)
- Ingestiti 5 paper scientifici (2602, 2603, 2604, 2607, e translational psychiatry).
- Aggiunti 11 concetti avanzati su LLM safety conflict, omics biomarcatori e audio modality in CBT.
- Aggiornato index.md con le nuove integrazioni.

## [2026-08-27] ingest | batch scientifico (lotto 9)
- Ingestiti 5 paper scientifici su AI, telemedicina ed health assessment.
- Aggiunti 10 concetti clinico/algoritmici (es. Paternalismo algoritmico, HAICEF, Clinical readiness gap).
- Aggiornato index.md.

## [2026-08-27] ingest | batch scientifico (lotto 10)
- Ingestiti 5 file chiave su linee guida (CHART, Blueprint) e studi clinici (IPERlab, BehavSci).
- Aggiunti 10 concetti strategici (es. COAST, PATIENT-à, Early/Late Dropout).
- Aggiornato index.md.

## [2026-08-27] ingest | batch scientifico (lotto 11)
- Ingestiti 5 file chiave su etica APA, economia sanitaria (ELEVATE-GenAI) e rilevamento dell'ansia.
- Aggiunti 10 concetti strategici (es. Sindrome di Korsakoff negli LLM, Bias della Trattabilità, Opt-out).
- Aggiornato index.md.

## [2026-08-27] ingest | batch scientifico (lotto 12)
- Ingestiti 5 file chiave, tra cui un intero libro di testo sulla GenAI e paper su Psicosi, ASD e Confidenzialità paziente-bot.
- Aggiunti 10 concetti clinico/etici (es. Patient Candidness, Design Tweaking, EmLLMs).
- Aggiornato index.md.

## [2026-08-27] ingest | batch scientifico (lotto 13)
- Ingestiti 5 file chiave su linee guida GAMER, modelli predittivi perinatali, biomarcatori BPD e IA multi-agente in sanità.
- Aggiunti 10 concetti clinico/metodologici (es. Compound Opacity, Tiered Autonomy, Deployment Readiness).
- Aggiornato index.md.

## [2026-08-27] ingest | batch istituzionale e clinico (lotto 14)
- Ingestiti 5 file chiave su linee guida OPPV (Italia), APA Advisory, UX chatbot e bioetica.
- Aggiunti 10 concetti cardine (es. Single-Person Echo Chambers, Relational Engagement Paradox, Power-Safety Paradox).
- Aggiornato index.md.

## [2026-08-28] ingest | batch scientifico (lotto 15)
- Ingestiti 5 file chiave (JMIR, Healthcare, IJERPH) su meta-analisi di chatbot e trial sul campo nel servizio sanitario inglese (NHS).
- Aggiunti 10 concetti strategici (es. Between-Session Engagement, Task vs Social Chatbots).
- Aggiornato index.md.

## [2026-08-28] ingest | batch dipendenze e metodi (lotto 16)
- Ingestiti 5 file chiave su dipendenza da GenAI, Debito Cognitivo, Review Metodologiche (CHART/ELEVATE) ed Exposure Therapy Deficit.
- Aggiunti 10 concetti clinico/metodologici avanzati (es. Cognitive Debt, Accuratezza vs Fattualità).
- Aggiornato index.md.

## [2026-08-28] ingest | batch limitation and evaluation (lotto 17)
- Ingestiti 5 file sulle limitazioni diagnostiche, i bias (Prognostic Pessimism), e le discrepancy di valutazione tra medici e pazienti.
- Aggiunti 10 concetti clinico/tecnici sulle meta-analisi comparative Umano vs Macchina.
- Aggiornato index.md.

## [2026-08-28] ingest | batch legge italiana e biomark vocali (lotto 18)
- Ingestiti 5 file chiave sulla normativa italiana (Gelli-Bianco, CNOP), analisi della voce (Vocal Biomarkers), e protocolli di audit (MI-CLEAR/GenAI4MH).
- Aggiunti 10 concetti strategici su stocasticità, AI-Blended Therapy e responsabilità penale per allucinazioni.
- Aggiornato index.md.

## [2026-08-28] ingest | batch prompting, bias e meta-analisi (lotto 19)
- Ingestiti 5 file su linee guida (REFINE, TRIPOD), Prompting, Chain of Thought Paradox, Sycophancy e Vantaggio Multimodale.
- Aggiunti 10 concetti clinico/tecnologici avanzatissimi sull'allineamento dei modelli (Overfitting Protocollare, Stealth Sycophancy).
- Aggiornato index.md.

## [2026-08-28] ingest | batch TRIPOD+AI, security e safety (lotto 20)
- Ingestiti 5 file capitali: TRIPOD+AI 2024, Scoping Review sulla Sicurezza, Vulnerabilità degli Agenti IA.
- Aggiunti 10 concetti su Sandboxing, Crittografia per la Privacy (FHE), BOLT e l'omologazione collettiva del pensiero causata dalle IA.
- Aggiornato index.md.

## [2026-08-28] ingest | FINAL BATCH - TRIPOD-LLM e revisione sistematica (lotto 21)
- Ingestiti gli ultimi 3 file conclusivi dell'archivio, tra cui il TRIPOD-LLM ufficiale di Nature Medicine e il paper della Jingle-Jangle Jungle.
- Aggiunti 6 concetti finali su marketing ingannevole in AI e incommensurabilità tassonomica.
- ARCHIVIO RAW COMPLETATO (100 File Processati).
- Aggiornato index.md.


## [2026-08-28] verifica | controllo integrità indice e log
- Verifica completa post-ingestione: tutti i 100 PDF processati in 21 lotti.
- Corrette 3 voci mancanti dall'index.md (Clinical_decision_making, ethical-guidance-1, Generative_AI_Chatbot_Interventions).
- Log riscritto in UTF-8 per correggere caratteri corrotti.
- Struttura index.md verificata: 638 voci totali in 4 sezioni (Sintesi: 94, Concetti: 476, Articoli Lotti 17-21: 23, Concetti Lotti 17-21: 45).

## [2026-08-28] lint | wiki-health-check
- Eseguita verifica di integrità completa della wiki (594 file totali: 340 root + 254 sottocartelle).
- Risultati principali: 0 pagine orfane, 0 file vuoti, 0 titoli H1 mancanti.
- 38 file con maiuscole nel nome (violazione regola naming minuscolo).
- 24 pagine senza sezione ## Relazioni / Vedi anche.
- 69 pagine senza ## Riferimenti Bibliografici (priorità: pagine concettuali recenti).
- 36 pagine senza frontmatter YAML (principalmente sintesi di riunioni pre-lotto-12).
- 2 wikilink rotti rilevati (campione 50 file).
- Rapporto Lint salvato nell'artifact di conversazione.

## [2026-08-28] query | tassonomia-bias-llm-psicoterapeuta
- Risposta a quesito: "principali bias conosciuti degli LLM di cui uno psicoterapeuta deve essere consapevole".
- Creata pagina sintetica `tassonomia-bias-llm-psicoterapeuta.md` (macro-classi A/B/C, tabella 12 bias con implicazioni cliniche, evidenze ed esempi di prompt di de-biasing).
- Fonti sintetizzate da wiki: report_bias_llm_psicoterapia, audit-bias-llm-clinici, stealth-sycophancy, sycophantic-mirroring, korsakoff-confabulazione-llm, prognostic-pessimism-in-clinical-ai, over-deference-in-llm-supervision, misurazione-bias-razziale-llm, single-correct-answer-fallacy-in-clinical-ai, cognitive-bias-rectification-in-llms.
- Aggiornato index.md (voce alfabetica aggiunta).

## [2026-08-28] update | tassonomia-bias-llm-psicoterapeuta
- Aggiunta colonna "Modelli LLM interessati (evidenze)" alla tabella tassonomica: associazione per-bias dei modelli citati in letteratura (es. ChatGPT-3.5/4 per prognostic pessimism; Gemma-4-E2B per over-deference; ChatGPT-4o per bias razziale; GPT/Claude/Gemini/Grok per audit di genere; DeepSeek-V3 per WEIRD; tutti i foundation model per confabulazione/sycophancy).

## [2026-08-28] maintenance | wiki-search.ps1 (collezione + modalità default)
- Corretto `.qmd/scripts/wiki-search.ps1`: il collection era referenziato con lo slug letterale `wiki`, non risolto da QMD (collection indicizzata per percorso). Sostituiti i 4 riferimenti `-c 'wiki'` con il percorso esplicito `C:\Users\ANDREA\AI Knowledge Base\wiki` e i prefissi `qmd://wiki/` con `qmd://C:\Users\ANDREA\AI Knowledge Base\wiki/`.
- Causa radicale: `.qmd/config/qmd/index.yml` definisce `collections.wiki.path` in minuscolo (`ai knowledge base`) diverso dal reale (`AI Knowledge Base`); da qui il "Collection not found: wiki".
- Embedding già presenti (`qmd embed` → "All content hashes already have embeddings").
- `qmd pull` non completa (nessun modello reranker recuperabile in questo ambiente) → la modalità `hybrid` (con rerank) resta bloccata in timeout.
- Impostato il DEFAULT dello script da `hybrid` a `fast` (hybrid senza rerank): `./wiki-search "<query>"` ora risponde in ~11s tramite retrieval vettoriale+BM25.

## [2026-08-28] query | chatbot
- Risposta a quesito: "cos'è un chatbot?" tramite `./wiki-search` (modalità predefinita `fast`, retrieval da `wiki/`).
- Definizione sintetizzata: agente conversazionale basato su NLP / LLM / assistenti vocali / agenti incarnati (ECA), impiegato in comunicazione sanitaria, triage, gestione patologie e supporto clinico; in salute mentale eroga interventi CBT/psicoeducativi di prevenzione, monitoraggio e mitigazione di distress (depressione, ansia, stress) [`concetti/concetti\healthcare-conversational-agents.md`, `concetti/conversational-agents-mental-health.md`].
- Evidence: efficacia a breve termine (depressione g=0.26–0.64; ansia g=0.19–0.47) con attenuazione ai follow-up (g=0.08–0.16); agenti embodied superiori (g=0.88). Limite: non idonei a crisi acute/rischio suicidario, necessitano routing umano [`concetti/conversational-agents-mental-health.md`, `social-oriented-vs-task-oriented-chatbots.md`].
- Fonti: concetti/concetti\healthcare-conversational-agents.md, concetti/conversational-agents-mental-health.md, social-oriented-vs-task-oriented-chatbots.md, 2509.02144v1.md.

## [2026-08-28] ingest | modello-rocco
- Creata la pagina di sintesi del concetto modello-rocco.md.
- Aggiornato index.md con il collegamento alla nuova pagina.

## [2026-08-28] lint | health-check e ridenominazione massiva
- Eseguito script di ridenominazione automatica per 64 file non conformi.
- I nomi con maiuscole, spazi e underscore sono stati convertiti nel formato standard minuscolo coi trattini.
- Aggiornati automaticamente tutti i wiki-links e i link markdown interni.

## [2026-08-28] lint | risoluzione link orfani e interrotti
- Create automaticamente 73 pagine stub in concetti/ per risolvere i link interrotti.
- Aggiunti 0 file orfani all'indice principale sotto la sezione 'Da Categorizzare'.

## [2026-08-28] lint | consolidamento Jangle Fallacy (Area 5)
- Unificati i paper arXiv sull'NLP clinico e Small Language Models in nlp-clinico-analisi-sedute.md.
- Rimossi i 3 markdown ridondanti.

## [2026-08-28] lint | consolidamento Jangle Fallacy (Area 1)
- Unificati 4 paper arXiv in simulazione-clinica-pazienti-virtuali.md.
- Rimossi i markdown originali grezzi.

## [2026-08-28] lint | consolidamento Jangle Fallacy (Area 2)
- Unificati 3 paper arXiv sulla AI Safety clinica in sicurezza-clinica-red-teaming.md.
- Rimossi i markdown originali grezzi.

## [2026-08-28] lint | consolidamento Jangle Fallacy (Area 3)
- Unificati i paper arXiv su psicometria LLM e Machine Psychology in valutazione-psicometrica-llm.md.
- Rimossi i markdown originali grezzi.

## [2026-08-28] lint | consolidamento Jangle Fallacy (Area 4)
- Unificati i paper sulla metodologia della ricerca IA e SLR ibrida in metodologia-ricerca-slr-ai.md.
- Rimossi i markdown originali grezzi (incluso lin-2026).

## [2026-08-28] ingest | batch
- 08-28-riunione-corso-ia-clinici.md (da 08-28 Riunione settimanale_ Progettazione corso IA per clinici...)
- risultati-apprendimento-attesi-raa.md (da 2.3_esempi_raa.pdf)

## [2026-08-29] catalog | raw
- Esecuzione comando Catalog: mappati e indicizzati 116 file in catalogo_raw.md.

## [2026-08-29] query | scoping-review-ai-best-practices
- Creata pagina linee-guida-scoping-review-ai.md con sintesi operativa delle buone pratiche e governance per Scoping Review assistite da IA.

## [2026-08-31] ingest | 2601-06032v1
- Ingestione del paper 'Applied Theory of Mind and Large Language Models'. Creato riassunto strutturato evidenziando efficacia di GPT-4 nella ToM e i limiti derivanti dall'eccessivo uso di Uncertainty Markers.

## [2026-08-31] ingest | TRIPOD+AI2024.pdf

## [2026-08-31] ingest | 2509.13324v3.pdf

## [2026-08-31] ingest | 2602.19948v2.pdf

## [2026-08-31] ingest | ELEVATE-GenAI2025.pdf

## [2026-09-01] ingest | 2505.15108v2.pdf
- Ingestione del paper sull'ontologia del rischio per psicoterapeuti AI. Creato file md corrispondente e aggiornato index.

## [2026-09-01] ingest | 2510.03913v1.pdf
- Ingestito il paper "PsychoLexTherapy: Simulating Reasoning in Psychotherapy with Small Language Models in Persian".
- Creata la pagina `2510-03913v1.md` con Efficacia, Limiti e Riferimenti.
- Aggiornato `index.md` nella sezione Lotti 17-21.

## [2026-09-01] ingest | 2510.25384v1.pdf
- Ingestito il paper '2510.25384v1.pdf' ("Roleplaying with Structure: Synthetic Therapist-Client Conversation Generation from Questionnaires").
- Creata pagina `2510-25384v1.md` con Efficacia, Limiti/Rischi e Riferimenti.
- Aggiornato index.

## [2026-09-01] ingest | 2511.22818v1.pdf
Integrazione del paper sull'uso degli LLMs per la sintesi dei dialoghi nel colloquio motivazionale (MI) e la mitigazione del semantic drift. Creato il file markdown e aggiornato l'indice.

## [2026-09-01] ingest | 2512.04124v4.pdf
- Ingestito il paper "When AI Takes the Couch: Psychometric Jailbreaks Reveal Internal Conflict in Frontier Models".
- Creata la pagina `2512-04124v4.md` con l'estrazione di Efficacia, Limiti/Rischi e Riferimenti.
- Aggiornato `index.md` nella sezione Lotti 17-21.

## [2026-09-01] ingest | 2512.05836v1.pdf
- Ingestito il paper "Using Large Language Models to Create Personalized Networks From Therapy Sessions".
- Creata la pagina `2512-05836v1.md` con la definizione operativa, evidenze (efficacia 90% nel rilevare processi psicologici), limiti (assenza di non-verbale, allucinazioni) e riferimenti.
- Aggiornato `index.md` inserendo il paper nella sezione Lotti 17-21.

## [2026-09-01] ingest | 2602.19948v2.pdf
- Ingestito il paper "Assessing Risks of Large Language Models in Mental Health Support".
- Creata la pagina 2602-19948v2.md con Efficacia, Limiti/Rischi (AI Psychosis, Sycophancy) e Riferimenti.
- Aggiornato index.md.

## [2026-09-01] ingest | 2604.23445v1.pdf
- Ingestito il paper 'AI Safety Training Can be Clinically Harmful'.
- Creata la pagina 2604-23445v1.md con Efficacia, Limiti (crisis cliff, interruzione esposizione, confusione memoria-realt� dovuta a RLHF) e Riferimenti.
- Aggiornato index.md.

## [2026-09-01] ingest | 2607.25667v1.pdf
- Ingestito il paper MyMentorLLM: A psychotherapy GenAI environment.
- Creata la pagina 2607-25667v1.md con Efficacia CBT e over-deference.
- Aggiornato index.md.

## [2026-09-01] ingest | ELEVATE-GenAI2025.pdf
- Ingestito il paper ELEVATE-GenAI2025.pdf.
- Aggiornata la pagina elevate-genai2025-1.md con Efficacia, Limiti/Rischi e Riferimenti.
- Aggiornato index.md.


## [2026-09-01] ingest | TRIPOD+AI2024.pdf
- Aggiunto il paper Collins et al. (2024) - TRIPOD+AI Statement: Updated Guidance for Reporting Clinical Prediction Models.

## [2026-09-04] query | linee-guida-prisma
- Creata la pagina linee-guida-prisma.md (Preferred Reporting Items for Systematic Reviews and Meta-Analyses) per archiviare la sintesi metodologica.
- Aggiornato index.md nella macro-area "Linee Guida, Standard Metodologici e Reporting".

## [2026-09-08] ingest | mjiri-39-30.pdf (Lotto 22)
- Ingestito il paper "Comparative Effectiveness of Face-to-Face CBT and Combined CBT on Maladaptive Perfectionism".
- Creata la pagina `mohammadi-et-al-2025.md` con Efficacia, Limiti e Riferimenti.
- Creata la pagina concetto `concetti/maladaptive-perfectionism.md`.
- Aggiornato `index.md` nella sezione "Psicoterapia Aumentata, Interventi Digitali e Biomarcatori".

## [2026-09-08] ingest | mhealth-2025-1-e53133.pdf (Lotto 22)
- Ingestito il paper "Development of a Mobile Intervention for Procrastination Augmented With a Semigenerative Chatbot".
- Creata la pagina `lee-et-al-2025.md` estraendo Definizione Operativa, Evidenze (Efficacia e Limiti) e Riferimenti.
- Creata la pagina concetto `concetti/semigenerative-chatbot.md` collegandola ad altri costrutti (alleanza digitale).
- Aggiornato `index.md` inserendo il paper e i concetti nella sezione "Psicoterapia Aumentata".

## [2026-09-08] ingest | 2605.17333v1.pdf (Lotto 22)
- Ingestito il paper "Leveraging Error Diversity in Group Rollouts for Reinforcement Learning".
- Creata la pagina `liu-et-al-2026.md` estraendo Definizione Operativa (RLVR ed EDAS) e Riferimenti.
- Create le pagine concettuali `concetti/error-diversity-advantage-shaping.md` e `concetti/rlvr.md`.
- Creata la sezione "Architetture Cliniche, Prompt Engineering e Modelli Operativi" in `index.md` e inseriti i relativi collegamenti.

## [2026-09-08] ingest | preprints202604.0428.v3.pdf (Lotto 22)
- Ingestito il paper "Agent Harness for Large Language Model Agents: A Survey".
- Creata la pagina di sintesi `meng-et-al-2026.md` e la relativa pagina concetto `concetti/agent-harness-architecture.md`.
- Aggiornato l'indice tematico "Architetture Cliniche, Prompt Engineering e Modelli Operativi".

## [2026-09-08] ingest | 40501_2025_Article_359.pdf (Lotto 22)
- Ingestito il paper "Artificial Intelligence in Obsessive-Compulsive Disorder: A Systematic Review".
- Creata la pagina di sintesi `kim-et-al-2025.md` e la pagina concettuale `concetti/automated-erp-training.md`.
- Aggiornato `index.md` nella sezione "Simulazione Clinica, Formazione e Supervisione".

## [2026-09-08] ingest | 04-17 Convegno... (Lotto 23)
- Ingestito il file "04-17 Convegno_ Integrazione etica dell'IA nella psicoterapia...".
- Creata la pagina di sintesi in `sintesi/04-17_Convegno_Integrazione_Etica_IA_Formazione_v2.md` (evitando collisioni).
- Nessun nuovo aggiornamento a `index.md` poiché il convegno era parzialmente già referenziato, ma la KB ora include la sintesi completa.

## [2026-09-08] ingest | 2602.19401v2.pdf (Lotto 23)
- Ingestito il paper "Reassurance Robots: OCD in the Age of Generative AI".
- Creata la pagina di sintesi `barkhuff-2026.md` e la pagina concettuale `concetti/reassurance-robots.md`.
- Aggiornato `index.md` nella sezione "Sicurezza Clinica, Bias, Allineamento e Red Teaming".

## [2026-09-08] ingest | 1-s2.0-S0165032725011711-main.pdf (Lotto 23)
- Ingestito il paper ENIGMA-OCD sulla predizione della risposta CBT.
- Creata la pagina di sintesi `van-de-mortel-et-al-2025.md` e la pagina concettuale `concetti/cbt-outcome-prediction-in-ocd.md`.
- Aggiornato `index.md` nella sezione "Psicoterapia Aumentata, Interventi Digitali e Biomarcatori".

## [2026-09-08] ingest | 40337_2024_Article_967.pdf (Lotto 23)
- Ingestito il paper "Identifying Overcontrol and Undercontrol Personality Types...".
- Creata la pagina di sintesi `gilmartin-et-al-2024.md` e la pagina concettuale `concetti/overcontrol-and-undercontrol-personality-types.md`.
- Aggiornato `index.md` nella sezione "Psicoterapia Aumentata, Interventi Digitali e Biomarcatori".

## [2026-09-08] ingest | 2026.03.13.26348316v1.full.pdf (Lotto 23)
- Ingestito il paper "Predicting cognitive-behavioral therapy outcomes...".
- Creata la pagina di sintesi `dzinalija-et-al-2026.md` e la pagina concettuale `concetti/task-based-fmri-cbt-prediction.md`.
- File duplicati saltati (già ingeriti tramite file equivalenti in questo batch o precedenti): `AI_in_OCD.pdf`, `Predicting cognitive-behavioral therapy outcomes in obsessivecompulsive disorder from inhibitory control neural activity.pdf`, `generative-ai-and-reassurance-seeking-in-ocd.pdf`.
- Aggiornato `index.md` nella sezione "Psicoterapia Aumentata, Interventi Digitali e Biomarcatori".

## [2026-09-08] ingest | behavsci-15-00488.pdf (Lotto 24)
- Ingestito il paper "Brain Network Abnormalities in Obsessive-Compulsive Disorder: Insights from Edge Functional Connectivity Analysis".
- Creata la pagina di sintesi `xu-et-al-2025.md` e la pagina concettuale `concetti/edge-functional-connectivity-entropy.md`.
- Aggiornato `index.md` nella sezione "Psicoterapia Aumentata, Interventi Digitali e Biomarcatori".

## [2026-09-08] ingest | British J Clinic Psychol - 2023 - Abramovitch... (Lotto 24)
- Ingestito il paper "A randomized clinical trial of a gamified app for the treatment of perfectionism".
- Creata la pagina di sintesi `abramovitch-et-al-2024.md` e la pagina concettuale `concetti/gamified-cbt-app.md`.
- Aggiornato `index.md` nella sezione "Psicoterapia Aumentata, Interventi Digitali e Biomarcatori".

## [2026-09-08] ingest | Chandran_D_et_al_NLP_for_OCS... (Lotto 24)
- Ingestito il paper sull'NLP basato su regole per EHR.
- Creata la pagina di sintesi `chandran-et-al-2019.md` e la pagina concettuale `concetti/nlp-ehr-ocs-detection.md`.
- Aggiornato `index.md` (auto-compilato dal linter).

## [2026-09-08] ingest | fnhum-19-1559760.pdf (Lotto 24)
- Ingestito il paper "Gray and white matter alterations in Obsessive-Compulsive Personality Disorder...".
- Creata la pagina di sintesi `arena-et-al-2025.md` e la pagina concettuale `concetti/ocpd-neural-correlates.md`.
- L'indice tematico si aggiorna in automatico.

## [2026-09-08] ingest | fpsyt-14-1231024.pdf (Lotto 24)
- Ingestito il paper "Predicting obsessive-compulsive disorder episodes in adolescents using a wearable biosensor".
- Creata la pagina di sintesi `lonfeldt-et-al-2023.md` e la pagina concettuale `concetti/wearable-biosensors-ocd.md`.

## [2026-09-08] ingest | JAYPS-7-5-KH7.pdf (Lotto 25)
- Ingestito il paper "A Multimodal Machine Learning Approach to Adolescent Loneliness...".
- Creata la pagina di sintesi `villanueva-et-al-2026.md` e la pagina concettuale `concetti/digital-isolation.md`.

## [2026-09-08] ingest | mental-2023-1-e45572.pdf (Lotto 25)
- Ingestito il paper "Wearable and Mobile Technologies for the Evaluation and Treatment of Obsessive-Compulsive Disorder: Scoping Review".
- Creata la pagina di sintesi `frank-et-al-2023.md` e la pagina concettuale `concetti/digital-phenotyping-ocd.md`.

## [2026-09-08] ingest | mhealth-2024-1-e63316.pdf (Lotto 25)
- Ingestito il paper "Efficacy of the mHealth App Intellect in Improving Subclinical Obsessive-Compulsive Disorder...".
- Creata la pagina di sintesi `lee-yoon-li-et-al-2024.md` e la pagina concettuale `concetti/self-guided-mhealth-ocd.md`.

## [2026-09-08] ingest | nihms-2055764.pdf (Lotto 25)
- Ingestito il paper "Leveraging normative personality data and machine learning to examine the brain structure correlates of Obsessive-Compulsive Personality Disorder traits".
- Creata la pagina di sintesi `moreau-et-al-2024.md` e la pagina concettuale `concetti/ffm-ocpd-prediction.md`.

## [2026-09-08] ingest | nihpp-2026.03.02.709169v2.pdf (Lotto 25)
- Ingestito il paper "A Multidimensional Framework for Behavioral Persistence...".
- Creata la pagina di sintesi `cao-et-al-2026.md` e la pagina concettuale `concetti/percs-behavioral-persistence.md`.

## [2026-09-08] ingest | reggente-et-al-2018... (Lotto 25)
- Ingestito il paper "Multivariate resting-state functional connectivity predicts response to cognitive behavioral therapy...".
- Creata la pagina di sintesi `reggente-et-al-2018.md` collegata al concetto esistente `concetti/cbt-outcome-prediction-in-ocd.md`.

## [2026-09-08] ingest | s44271-026-00503-x_reference.pdf (Lotto 25)
- Ingestito il paper "Leveraging large language models to map triggers of contamination-related obsessive-compulsive symptoms".
- Creata la pagina di sintesi `bentz-wulff-2026.md` e la pagina concettuale `concetti/llm-trigger-mapping.md`.

## [2026-09-08] lint | conformità index.md alle direttive agent.md
- Eseguito audit completo di conformità di `wiki/index.md` rispetto alle direttive di `agent.md`.
- Rimossa la sezione spuria/duplicata "Sicurezza Clinica, Bias, Allineamento e Red Teaming Clinici e Applicativi (Lotti 17-21)" e rimosso il blocco corrotto con spaziatura anomala.
- Riorganizzate tutte le 699 pagine della Knowledge Base rigorosamente all'interno dei 6 macro-domini tematici verticali previsti, eliminando le liste alfabetiche indifferenziate.
- Normalizzati tutti gli anchor text: convertiti codici grezzi (arXiv, DOI, nomi file) in titoli concettuali leggibili ed esplicativi in lingua italiana.
- Aggiunta una descrizione puntuale ed esaustiva di una riga per ciascuna pagina della wiki.
- Risolti 12 link orfani/spezzati e reintegrate le pagine della wiki precedentemente omesse dall'indice (totale indicizzato: 699 file).
- Corretti problemi di codifica non-UTF8 su 6 file markdown e rimosse le sequenze corrotte.
- Sincronizzato `index.md` nella cartella di pubblicazione `quartz/content/`.
## [2026-09-09] ingest | healthcare-13-02340.pdf
- Ingestito il paper "How Could Artificial Intelligence Change the Doctor–Patient Relationship? A Medical Ethics Perspective" (Montanari Vergallo et al., 2025).
- Creata la pagina di sintesi `healthcare-13-02340.md`.
- Creata la pagina concettuale `responsabilita-sanitaria-allucinazioni-algoritmiche.md` relativa all'intrasferibilità della colpa professionale e all'assorbimento di responsabilità sanitaria dello psicologo.
- Aggiornato `index.md` con l'indicizzazione delle nuove pagine.


## [2026-09-09] query | fenotipizzazione-computazionale
- Domanda: "spiegami cos'è la fenotipizzazione computazionale".
- Recupero ibrido via `wiki-search`: pagina principale identificata `multimodal-observable-cues-in-psychiatry.md` (score 1.0).
- Risposta sintetizzata in chat a partire dalle pagine `multimodal-observable-cues-in-psychiatry.md` e `algorithmic-tractability-in-psychotherapy.md`.

## [2026-09-09] query | fenotipizzazione-computazionale - creazione pagina
- Creata la pagina concettuale `wiki/concetti/fenotipizzazione-computazionale.md` con definizione operativa, tassonomia dei sei canali sensoriali, firme transdiagnostiche e disturbo-specifiche, architetture ML, applicazioni cliniche (Early Warning, JITAI, XAI) e riferimenti bibliografici APA completi.
- Aggiornato `wiki/index.md`: inserita voce nella sezione 5 (Psicoterapia Aumentata, Interventi Digitali e Biomarcatori).

## [2026-09-10] synthesis | mappa-contraddizioni-epistemiche
- Creata la pagina di sintesi approfondita `wiki/sintesi/mappa-contraddizioni-epistemiche.md` ("Osservatorio delle Contraddizioni Epistemiche").
- Mappate 12 discrepanze e divergenze strutturali/empiriche tra evidenze cliniche EBT e allineamento LLM con citazioni verificate a doppio riscontro.
- Aggiornato `wiki/index.md` nella sezione 2 (Sicurezza Clinica, Bias, Allineamento e Red Teaming).


## [2026-09-11] query | ipercontrollo-maladattivo-overcontrol
- Domanda: `spiegami cos'e l'ipercontrollo maladattivo (overcontrol)`.

## [2026-09-11] query | ipercontrollo-maladattivo-overcontrol
- Domanda: "spiegami cos'e l'ipercontrollo maladattivo (overcontrol)".
- Recupero ibrido via wiki-search: nessun match diretto al primo tentativo; ricerca testuale diretta ha identificato wiki/concetti/overcontrol-and-undercontrol-personality-types.md e wiki/gilmartin-et-al-2024.md.
- Risposta sintetizzata in chat a partire da entrambe le pagine.

## [2026-09-11] query | ipercontrollo-maladattivo-overcontrol - espansione pagina
- Espansa la pagina wiki/concetti/overcontrol-and-undercontrol-personality-types.md: aggiunto profilo clinico OC al FFM, tabella comparativa OC vs UC vs Resiliente, sezione RO-DBT (Lynch, 2018), segnali clinici chiave, implicazioni per agenti IA basati su LLM.

## [2026-09-11] query | ia-ipercontrollo-rassegna-studi
- Domanda: "fammi una rassegna degli studi in cui metodi di IA sono stati impiegati per incrementare la comprensione e il trattamento delle problematiche da ipercontrollo".
- Recupero ibrido via wiki-search (due query): risultati diretti deboli; integrazione con ricerca testuale su tutti i file wiki.
- Pagine rilevanti identificate: gilmartin-et-al-2024.md, concetti/overcontrol-and-undercontrol-personality-types.md, arena-et-al-2025.md, concetti/ocpd-neural-correlates.md, sintesi/jacobs-et-al-2026.md, concetti/maladaptive-perfectionism.md, concetti/self-guided-mhealth-ocd.md, bollettino-iperlab-intherapy-n01-1.md.
- Risposta sintetizzata in chat come rassegna strutturata. La wiki copre solo parzialmente il tema; informazione dichiarata come incompleta rispetto alla letteratura esistente.

## [2026-09-11] ingest | RO-DBT e Overcontrol
- Ingestiti "Agisci_come_un_Information_Specialist_e_ricercator.pdf" e "Ricerca Computazionale RO-DBT e Overcontrol.md".
- Create le pagine di sintesi `applicazioni-computazionali-ro-dbt-overcontrol.md` e `consensus-review-ai-ro-dbt.md`.
- Aggiornato `index.md` nella sezione Psicoterapia Aumentata con i relativi link.

## [2026-09-11] expand | applicazioni-computazionali-ro-dbt-overcontrol.md + consensus-review-ai-ro-dbt.md
- Entrambe le pagine erano stub di ~27 righe/3KB. Espanse a partire dal raw source Ricerca Computazionale RO-DBT e Overcontrol.md (58KB, 231 righe, 5 sezioni, ~49 riferimenti).
- applicazioni-computazionali-ro-dbt-overcontrol.md: ora 21KB con 5 sezioni tematiche complete (AI-Augmented RO-DBT, Clinical NLP & Speech, ML Outcome Prediction, Digital Phenotyping, Cluster C systematic reviews), tabelle di studi con architetture AI e outcome, sezione critica su masking/Panottico/bias WEIRD, 26 riferimenti APA.
- consensus-review-ai-ro-dbt.md: ora 13KB con 5 aree tematiche (Gap RO-DBT, ML outcome prediction, NLP & speech, digital phenotyping HRV, Cluster C), analisi critica dei tre rischi specifici OC, 20 riferimenti APA.
- Pagine collegate aggiornate in entrambi i file: fenotipizzazione-computazionale, ocpd-neural-correlates, overcontrol-and-undercontrol-personality-types, multimodal-observable-cues-in-psychiatry.

## [2026-09-11] synthesis | ia-e-ipercontrollo-rassegna.md
- Creata la pagina di sintesi approfondita wiki/sintesi/ia-e-ipercontrollo-rassegna.md ("Rassegna degli Studi: IA per la Comprensione e il Trattamento dell'Ipercontrollo").
- Organizzata su 6 direttrici di evidenza: (1) cluster analysis e fenotipizzazione FFM (Gilmartin 2024, Hyatt 2025); (2) neuroimaging strutturale ML e connettomica OCPD (Arena/Sepe 2025); (3) predizione esiti e dropout CBT con ensemble e pretraining (Jacobs 2026, Linardon 2025, De Jong 2024, Bennemann 2022); (4) digital phenotyping passivo e bio-firme paradossali di HRV/GPS (Kim 2024, Teckentrup 2023, Wang 2022); (5) clinical NLP, FACS/OpenFace e stima di fidelity (Ewbank 2020, Ryu 2023, Saeb 2024); (6) app mHealth e blended CBT per fenotipi affini (Mensinger 2024, Cardinal 2021, Mohammadi 2025, Lee Yoon Li 2024).
- Inclusa sezione critica su falsi negativi da masking sociale, effetto Panottico iatrogeno nel monitoraggio continuo, bias WEIRD e gap di letteratura specifica RO-DBT.
- Aggiornato wiki/index.md nella sezione 5 (Psicoterapia Aumentata, Interventi Digitali e Biomarcatori).

## [2026-09-13] query | clustering-non-supervisionato-ipercontrollo-personalita
- Domanda: "fammi una rassegna degli studi in cui l'applicazione di algoritmi di clustering non supervisionato permette di identificare i sottogruppi ipercontrollati a partire da dati di personalita multiscala".
- Pagine consultate: wiki/gilmartin-et-al-2024.md, wiki/concetti/overcontrol-and-undercontrol-personality-types.md, wiki/sintesi/ia-e-ipercontrollo-rassegna.md, wiki/applicazioni-computazionali-ro-dbt-overcontrol.md, wiki/early-vs-late-dropout-cbt.md, wiki/bollettino-iperlab-intherapy-n01-1.md, wiki/moreau-et-al-2024.md, wiki/concetti/ffm-ocpd-prediction.md, wiki/arena-et-al-2025.md.
- Risposta sintetizzata evidenziando lo studio cardine di Gilmartin et al. (2024), l'apporto metodologico della Latent Class Analysis (LCA) e pICA, il ruolo delle faccette FFM/PID-5 e la dichiarazione esplicita della scarsita di trial clinici diretti.

## [2026-09-13] query | llm-mappatura-semantica-trigger-ossessivi
- Domanda: "fammi una rassegna degli studi in cui i Large Language Models (LLM) consentono la mappatura semantica dei trigger ossessivi".
- Pagine consultate: wiki/bentz-wulff-2026.md, wiki/concetti/llm-trigger-mapping.md, wiki/kim-et-al-2025.md, wiki/barkhuff-2026.md, wiki/concetti/reassurance-robots.md, wiki/concetti/nlp-ehr-ocs-detection.md.
- Risposta sintetizzata articolando lo studio fondazionale di Bentz & Wulff (2026) sulla clusterizzazione semantica dei trigger di contaminazione tramite Llama-3.3 ed embedding, gli studi di NLP e word embedding su larga scala (Feusner et al., 2021; Bernstein et al., 2025), e la mappatura dei trigger indotti da IA con rischi di rassicurazione compulsiva (Barkhuff, 2026; Kim et al., 2025).

## [2026-09-13] query | embedding-llm-ottimizzazione-protocolli-esposizione
- Domanda: "in che modo l'impiego di embedding LLM ottimizza i protocolli di esposizione".
- Pagine consultate: wiki/concetti/llm-trigger-mapping.md, wiki/bentz-wulff-2026.md, wiki/kim-et-al-2025.md, wiki/exposure-therapy-deficit-in-mental-health-ai.md, wiki/concetti/self-guided-mhealth-ocd.md, wiki/concetti/reassurance-robots.md.
- Risposta sintetizzata articolando: (1) quantificazione matematica della vicinanza semantica dei trigger; (2) costruzione empirica di gerarchie ERP basate su gradienti di distress all'interno di cluster affini; (3) massimizzazione dell'apprendimento inibitorio (inhibitory learning model) tramite variabilita e sostituzione semantica controllata; (4) superamento dei limiti di astrazione puramente verbale tramite supporto human-in-the-loop.

## [2026-09-13] query | embedding-llm-esposizione-vr-biofeedback
- Domanda: "in che modo l'impiego di embedding LLM ottimizza i protocolli di esposizione, anche mediante l'uso di realta virtuale avanzata accoppiata a biofeedback passivi".
- Pagine consultate: wiki/multimodal-anxiety-detection-ai.md, wiki/concetti/wearable-biosensors-ocd.md, wiki/concetti/generative-ai-exposure-therapy.md, wiki/bentz-wulff-2026.md, wiki/concetti/llm-trigger-mapping.md, wiki/kim-et-al-2025.md, wiki/exposure-therapy-deficit-in-mental-health-ai.md, wiki/fdgth-07-1646724.md.
- Risposta sintetizzata integrando il ciclo chiuso (closed-loop) bio-guidato: (1) embedding LLM per la traiettoria semantica dei trigger; (2) VRET avanzata per l'attivazione somatosensoriale superando l'exposure deficit dei soli chatbot; (3) biosensori passivi (EDA/HRV) per l'adattamento dinamico in tempo reale e il superamento del masking; (4) massimizzazione dell'apprendimento inibitorio (violazione aspettativa e variabilita stimolo) sotto supervisione clinica centauro.

## [2026-09-13] query | rischi-llm-reassurance-robots-loop-sicurezza
- Domanda: "descrivi i rischi dell'utilizzo degli LLM da parte dei pazienti, in particolare rispetto alla tendenza ad usarli come Robot della rassicurazione alimentando loop perseverativi e comportamenti di ricerca di sicurezza digitale".
- Pagine consultate: wiki/concetti/reassurance-robots.md, wiki/barkhuff-2026.md, wiki/concetti/sycophancy-trap-clinica.md, wiki/single-person-echo-chambers.md, wiki/emotional-infrastructure.md, wiki/concetti/exposure-interruption-mechanism.md, wiki/main-1.md.
- Risposta sintetizzata articolando: (1) costrutto di Reassurance Robots e dinamica dell'accomodamento digitale (Barkhuff 2026; Albert 2017); (2) paradosso del feeling better vs getting better e stampella digitale (Neacsu 2026; APA 2026); (3) camere d'eco monopersonali e loop di rassicurazione compulsiva (APA 2025; Dohnany 2025); (4) innesco di nuovi trigger ossessivi indotti da IA (35% dei casi); (5) interruzione iatrogena dell'esposizione per eccesso di grounding/sicurezza RLHF (Suhas 2026); (6) principi di defensive design e gestione terapeutica CBT/ERP.

## [2026-09-13] query | linee-guida-cliniche-confini-pazienti-llm
- Domanda: "esistono raccomandazioni o linee guida per i clinici che vogliano stabilire per i pazienti confini espliciti e prevenire l'uso disfunzionale degli LLM".
- Pagine consultate: wiki/concetti/psicoeducazione-ia-relazione-terapeutica.md, wiki/sintesi/ai-in-psicoterapia-2023-2026.md, wiki/concetti/sycophancy-trap-clinica.md, wiki/single-person-echo-chambers.md, wiki/concetti/evidence-adoption-gap-ai-mental-health.md, wiki/sintesi/cavalera-et-al-2026.md, wiki/concetti/sadar-framework.md.
- Risposta sintetizzata organizzando: (1) quadro istituzionale delle linee guida (APA 2025/2026, GPA 2026, CNOP 2026, Cavalera 2026); (2) protocollo clinico in 5 fasi per la definizione dei confini (assessment all'intake, psicoeducazione su architettura probabilistica e sicofanzia, regolazione del contratto terapeutico con divieto nei picchi ansiosi, prescrizione di narrow tasks e prompt anti-sicofantici, analisi clinica dei log come thought records); (3) criteri di esclusione assoluta e red flags (psicosi, rischio suicidario, dissociazione); (4) consenso informato e data governance.

## [2026-09-15] document | riepilogo-sessione-ia-overcontrol-ocd-llm
- Creato il file riassuntivo integrale Riepilogo_Sessione_IA_Overcontrol_OCD_LLM.md nella cartella di progetto (~30KB).
- Il documento sintetizza dettagliatamente l'intera sequenza di interrogazioni e argomenti trattati: (1) rassegna IA e overcontrol con espansione dei report wiki; (2) clustering non supervisionato e fenotipi multiscala FFM (Gilmartin 2024); (3) mappatura semantica dei trigger ossessivi con LLM ed embedding (Bentz & Wulff 2026); (4) ottimizzazione closed-loop dei protocolli di esposizione ERP con VR e biosensori passivi (Craske 2014, Degenhard 2025); (5) rischi dei Reassurance Robots, digital accommodation, sycophancy e loop perseverativi (Barkhuff 2026, Suhas 2026); (6) linee guida e raccomandazioni cliniche APA/CNOP/Cavalera per la regolazione dei confini terapeutici; (7) bibliografia completa APA integrata.

## [2026-09-19] create | linee-guida-cliniche-ocd-genai
- Creata la pagina `wiki/linee-guida-cliniche-ocd-genai.md` ("Linee Guida Cliniche per la Gestione del DOC e dell'Esposizione (ERP) nell'Era della GenAI").
- Strutturata in 5 fasi operative per lo psicoterapeuta CBT: (1) Screening all'intake de-stigmatizzante con framework AI-ASK; (2) Psicoeducazione su architettura probabilistica, sycophancy e privacy; (3) Riconfigurazione dell'ERP con classificazione dell'IA come rituale compulsivo digitale da estinguere; (4) Analisi dei log di chat come thought records; (5) Prescrizione di prompt anti-sicofantici e compiti circoscritti.
- Integrate tabelle sinottiche delle manifestazioni DOC indotte da IA (Barkhuff, 2026) e raccomandazioni di defensive design per sviluppatori e piattaforme sanitarie.
- Aggiornato `wiki/index.md` nella sezione 1 (Linee Guida, Standard Metodologici e Reporting).

## [2026-09-19] document | riepilogo-sessione-overcontrol-ocd-genai
- Creato il documento riassuntivo integrale `Riepilogo_Sessione_2026-09-19_Overcontrol_OCD_GenAI.md` nella radice del progetto (~22KB).
- Il file sintetizza l'intera sessione: fenotipi FFM e clustering non supervisionato (Gilmartin 2024); limiti applicativi individuali dell'IPIP-NEO-120; razionale IA e gap nella RO-DBT; mappatura semantica dei trigger; paradosso cardiovascolare vagale (Kim 2024), blocco fasico (Teckentrup 2023) e indicatori passivi da smartphone (Wang 2022); esposizione ERP bio-guidata (Lønfeldt 2023, Frank 2023, VRET); camere d'eco monopersonali (APA 2025); effetto panottico iatrogeno e ortosonnia (Baron 2017, Quan 2025); bias etnocentrico WEIRD e display rules (Matsumoto 2008); framework AI-ASK; parametri etici e controindicazioni all'uso autonomo di LLM; sycophancy trap e Reassurance Robots (Barkhuff 2026); e panoramica dei file aggiornati.

## [2026-09-21] lint | wiki-health-check

- Eseguito script automatico di validazione (struttura, link rotti, orfani, naming conventions).

## [2026-09-29] ingest | discussione-panel-ia-libet-2026
- Ingestione della trascrizione del panel "Discussione Panel IA, LIBET e Psicoterapia" del 25 Settembre 2026.
- Creata la pagina `discussione-panel-ia-libet-2026.md` che sintetizza l'utilizzo dell'IA come supporto alla formulazione del caso, il modello LIBET nella terapia di coppia e l'analisi psicometrica tramite LIBET-Q.
- Aggiunto link alla sezione "Architetture Cliniche, Prompt Engineering e Modelli Operativi" in `wiki/index.md`.

## [2026-09-29] ingest | batch-ebooklet-upheal
- Ingestione della raccolta "Artificial Intelligence: Redefining the Future of Psychology" (APA, 2024). Creata pagina `apa-artificial-intelligence-ebooklet.md` e aggiunta in `index.md` sotto Linee Guida.
- Ingestione dei materiali Upheal sul tema "Therapeutic vs. Harmful AI Use by Patients" (Webinar Agosto 2026). Creata pagina sintetica `upheal-webinar-ai-pazienti-2026.md` integrando trascrizione, slide e risorse; aggiunta in `index.md` sotto Sicurezza Clinica.

## [2026-09-29] ingest | mind-and-machine-beg-verma-2023
- Ingestione del libro "The Mind and Machine: An Introduction to Artificial Intelligence" (Beg & Verma, 2023).
- Creata la pagina `mind-and-machine-beg-verma-2023.md` con focus su architetture cognitive (ACT-R, SOAR), NLP e reti neurali in psicologia.
- Aggiunto link alla sezione "Architetture Cliniche, Prompt Engineering e Modelli Operativi" in `wiki/index.md`.

## [2026-09-29] ingest | ai-medical-sciences-psychology-nokeri-2022 | ai-mental-healthcare-bhavnani-mckim-2025
- Ingestione del libro "Artificial Intelligence in Medical Sciences and Psychology" (Nokeri, 2022).
- Creata la pagina `ai-medical-sciences-psychology-nokeri-2022.md` su modelli ML per diagnostica e NLP clinico. Aggiunto in `index.md` sotto Linee Guida e Standard Metodologici.
- Ingestione del libro "Artificial Intelligence in Mental Healthcare" (Bhavnani & McKim, 2025).
- Creata la pagina `ai-mental-healthcare-bhavnani-mckim-2025.md` che esplora le nuove frontiere della precision psychiatry, i digital biomarkers e i rischi etici/clinici connessi all'uso dell'IA (es. AI psychosis). Aggiunto in `index.md` sotto Psicoterapia Aumentata, Interventi Digitali e Biomarcatori.

## [2026-09-29] ingest | fpsyg-15-1378904
- Ingestione dell'articolo "Artificial intelligence in mental healthcare: transformative potential vs. the necessity of human interaction" (Babu & Joseph, 2024; Frontiers in Psychology).
- Creata la pagina `fpsyg-15-1378904.md` che analizza la tensione tra potenziale trasformativo dell'IA e centralità della relazione umana in psicoterapia.
- Aggiunto link alla sezione "Architetture Cliniche, Prompt Engineering e Modelli Operativi" in `wiki/index.md`.

## [2026-09-29] query | reti-neurali-in-psicologia
- Eseguito il workflow di query e sintesi su "cos'è una rete neurale e come sono applicate su tematiche psicologiche".
- Creata la pagina concettuale dedicata `wiki/concetti/reti-neurali-in-psicologia.md` secondo lo standard operativo di `agent.md` (definizione connessionista, famiglie CNN/LSTM/Transformers/GNN, evidenze applicative in cognitive modeling, distorsioni cognitive CBT, neuroimaging, EHR e chatbot clinici, oltre a disamina critica su performance decay, black-box e assenza di intenzionalità).
- Aggiornato `wiki/index.md` con l'indicizzazione concettuale nel 4° macro-dominio ("Architetture Cliniche, Prompt Engineering e Modelli Operativi").

## [2026-10-06] ingest | 10-02-riunione-corso-ai-terapeuti-software
- Ingestione del verbale "10-02 Riunione_ Corso AI per terapeuti e valutazione software-Summary.md".
- Creata la pagina di sintesi `10-02-riunione-corso-ai-terapeuti-software.md` con focus sui 6 moduli del corso e la valutazione di piattaforme software CBT.
- Aggiornato `wiki/index.md` inserendo i riferimenti nei macro-domini "Simulazione Clinica, Formazione e Supervisione" e "Psicoterapia Aumentata, Interventi Digitali e Biomarcatori".

## [2026-10-14] ingest | 10-02-riunione-corso-ai-terapeuti-software
- Nuova ingestione della fonte già acquisita il 2026-10-06: aggiornata (non duplicata) la pagina `10-02-riunione-corso-ai-terapeuti-software.md`.
- Aggiunti: dettaglio dei Moduli 1-6 (incluso Modulo 4), tempi (~15 ore), esercitazioni trasversali, consenso informato, funzioni/limiti/costi della piattaforma CBT polacca, domande per la demo, prossimi passi e incontro del 6 novembre; punti non verificati marcati `[da verificare]`.
- Aggiunti collegamenti a `modello-rocco`, `libet-prime`, `antagonista-cognitivo-sparring-partner`, `psicoeducazione-ia-relazione-terapeutica`.
- Nessuna modifica a `wiki/index.md` (voci già presenti nei macro-domini 3 e 5, descrizioni ancora corrette).

## [2026-10-14] lint | wiki-health-check
- Controllo di integrità su 656 pagine. Backup pre-modifica salvato fuori dal vault.
- Duplicati (punto 5): eliminati 15 file duplicati in radice/sottocartelle (11 stub sostituiti dalla versione completa in `concetti/` o `sintesi/`; 4 copie identiche in `concetti/` rimosse: `chart-reporting-guideline`, `elevate-genai-framework`, `genuineness-gap`, `TRIPOD_AI2024`). Aggiornati i link Markdown che puntavano ai file rimossi.
- Indice (punti 1-2): normalizzati 77 percorsi malformati (`concetti/concetti\...`, `sintesi/sintesi\...`) e rimosse 125 voci duplicate; resta volutamente doppia solo la pagina `10-02-riunione-corso-ai-terapeuti-software` (domini 3 e 5).
- Pagine fuori indice (punto 3): indicizzate nel dominio 5 le 8 pagine con contenuto reale (OCD/OCPD, biomarcatori, isolamento digitale). Le 33 pagine stub restano non indicizzate in attesa di decisione (eliminazione o completamento).
- Wikilink rotti (punto 7): corretti `modello-libet`→`libet-prime`, `ffm-ocpd-profile`→`ffm-ocpd-prediction`; rimossi i link verso pagine inesistenti (`cognitive-modeling`, `SPIRIT-AI`, `QUADA-AI`).
- Restano aperti i punti 4 (orfane), 6 (stub), 8-12 (citazioni, nomi file nel testo, sezioni Relazioni mancanti, formato).

## [2026-10-15] lint | wiki-health-check (stub)
- Punto 6: eliminate 12 pagine stub senza contenuto e senza alcun riferimento in entrata (wikilink o link Markdown); rimosse le 10 voci di indice corrispondenti (inclusi i 4 stub dei verbali 05-11, 06-05, 07-08, 07-17 in `concetti/`, le cui versioni complete restano indicizzate).
- Mantenuti 47 stub ancora richiamati da link "Vedi anche" in pagine reali (es. `TRIPOD-LLM`, `CLAIM`, `DEAL`, `neq`, `readi`): la loro eliminazione richiederebbe di riscrivere circa 40 pagine. Decisione rimandata all utente.
- Backup pre-modifica fuori dal vault.

## [2026-10-15] lint | wiki-health-check (stub, seconda parte)
- Gruppo A: eliminati 10 stub e reindirizzati i link alle pagine complete: `TRIPOD-LLM`→`tripod-llm2025`, `readi`→`concetti/readi-framework`, `elevate-genai`→`elevate-genai-framework`, `chart`→`chart-reporting-guideline`, `prisma-ai`→`linee-guida-prisma`, `virtual-patients`→`simulazione-clinica-pazienti-virtuali`, `rlhf-safety-alignment`→`rlhf-safety-therapeutic-conflict`, `assessment-cognitivo-ai`→`clinical-ai-cognitive-assessment`, `llm-in-psychotherapy`→`sintesi/ai-in-psicoterapia-2023-2026`, `cognitive-behavioural-therapy-cbt`→`terapia-cognitivo-comportamentale`. Mantenuto lo stub `human-in-the-loop`, concetto distinto da `human-in-the-reasoning` (decisione utente).
- Gruppo D: eliminati 29 stub citati da una sola pagina; link sostituiti con testo semplice in 24 pagine. In `2602-19948v2` la voce Relazioni `da-completare` è diventata `[da integrare]`; lasciato invariato l'esempio di sintassi in code span di `llm-wiki`.
- Indice: rimosse 9 voci che puntavano a stub eliminati.
- Gruppi B e C mantenuti come stub da completare: `CANGARU`, `CLAIM`, `DEAL`, `LLM4CBT`, `between-and-within-tool-triangulation`, `digital-therapeutics-ai`, `reciprocal-care-in-ai-mental-health`.
- Correzione: 5 link relativi verso stub eliminati erano sfuggiti al controllo dei riferimenti (`ai-act`, eliminato nel passaggio precedente; `mcp-protocol`, `blended-cbt`, `digital-autonomy`, `natural-language-processing`). Sostituiti con testo semplice in `concetti/agent-harness-architecture`, `concetti/maladaptive-perfectionism`, `concetti/multidimensional-sustainability-mental-health-ai`, `sintesi/04-17_Convegno_Integrazione_Etica_IA_Formazione_v2`, `sintesi/kandeel-et-al-2026`.
- Nuovo rilievo, non corretto: 1003 link Markdown interni alle pagine non risolvono per percorso (742 con percorso malformato tipo `concetti/concetti\...`); 990 sono risolvibili univocamente per nome file, 13 puntano a file inesistenti (preesistenti).

## [2026-10-15] lint | wiki-health-check (link Markdown → wikilink)
- Convertiti in `[[wiki-links]]` 967 link Markdown interni alle pagine che non risolvevano per percorso (percorsi malformati `concetti/concetti\...`, URL `file:///` assoluti, percorsi relativi errati) ma puntavano a un file con nome univoco. Alias mantenuto quando il testo differiva dal nome della pagina; `\|` usato negli alias dentro le tabelle.
- Corretti e convertiti i 13 link senza destinazione: vecchi nomi dei verbali → `05-08-riunione-knowledge-base`, `03-13-avvio-gruppo-lavoro-ia-psicoterapia`, `04-20-tavola-rotonda-integrazione-ia`, `07-08-riunione-pianificazione-corso`; ancore malformate → link alla sezione corretta di `vocal-biomarkers-in-depression` e `persian-psychotherapy-benchmarks`.
- 346 pagine modificate; `index.md` e `log.md` esclusi (l'indice usa link Markdown per convenzione). I 3434 link Markdown già funzionanti non sono stati toccati.
- Verifica: 1091 wikilink, 0 rotti, 0 ambigui, 0 ancore errate. Restano 23 pseudo-link dentro diagrammi Mermaid (non sono link renderizzati), lasciati invariati.
- Backup pre-modifica fuori dal vault.

## [2026-10-15] lint | wiki-health-check (problemi residui)
- Link ai trascritti `.txt`: le 6 righe `**Sources**` con URL `file:///` (in `human-in-the-reasoning`, `reverse-training-simulazione`, `simulazione-pazienti-ai`, `software-as-a-medical-device-salute-mentale`, `supervisione-clinica-ai`, `trainer-simulator`) sostituite da `**Fonti**:` con wikilink alle pagine dei verbali (8 link). Non aggiunte voci APA: i riferimenti delle pagine dei verbali sono ancora `[Da integrare]`.
- In `concetti/ai-mental-health-vulnerable-populations` il riferimento con anchor text arXiv e URL `file:///` è diventato `[[2508-00847v1|Sahab et al. (2025)]]`.
- Diagrammi Mermaid: ricostruite 29 righe in cui un precedente passaggio di linkificazione aveva sostituito l'apertura delle etichette (`["<b>Etichetta`) con link Markdown; link interni alle etichette ridotti a testo.
- Convertiti in wikilink i 3434 link Markdown funzionanti rimasti nelle pagine (`index.md` e `log.md` esclusi). Le pagine wiki ora non contengono più link Markdown interni fuori dai blocchi di codice.
- Verifica: 4534 wikilink, 0 rotti, 0 ambigui, 0 ancore errate; 0 URL `file:///`. Backup pre-modifica fuori dal vault.
- Nuovo rilievo, non corretto: 35 pagine citano ancora nomi di trascritti `.txt` come testo semplice (righe `**Sources**`), contro la regola di `agent.md`.

## [2026-10-15] lint | wiki-health-check (nomi dei trascritti nel testo)
- 35 pagine citavano nomi di trascritti `.txt` nel corpo del testo. In tutte i nomi esatti dei file presenti in `raw/` sono stati spostati nel campo `source_papers` del frontmatter (prima assente; in `ai-assisted-psychotherapy` sostituiti i nomi abbreviati `000` e `03-13_Avvio_...`).
- Pagine dei verbali (11 in radice, incluso `000`, e 6 in `sintesi/`): rimossa la riga `**Sources**` che citava il proprio trascritto.
- Altre 18 pagine: righe `**Sources**` sostituite da `**Fonti**:` con wikilink alle pagine dei verbali; nelle liste di riferimenti di `ai-assisted-psychotherapy`, `concetti/audit-bias-llm-clinici`, `concetti/microprogettazione-formativa-ia`, `concetti/modello-centauro-clinico` i nomi file sono diventati wikilink. In `concetti/etica-privacy-bias-ia-clinica` il titolo non corrispondente del convegno 04-17 è stato ricondotto al file reale.
- Aggiunto `source_papers` anche alle 6 pagine corrette nel passaggio precedente (link `file:///`), che altrimenti avrebbero perso l'indicazione del trascritto.
- Verifica: 0 nomi `.txt` nel corpo delle pagine; 4559 wikilink, 0 rotti. Backup pre-modifica fuori dal vault.

## [2026-10-15] schema | classificazione-fonti
- Aggiornato `agent.md`: nuova sezione "Classificazione delle fonti" con tre classi (`scientifica`, `interna`, `evento`) registrate nel frontmatter con `tipo_fonte`; l'APA resta obbligatorio solo per le fonti `scientifica`.
- Riscritte le "Regole di citazione" per classe; aggiunto il modello di pagina per verbali ed eventi; adeguati il passo 1 e il passo 9 dell'ingestione, il lint e la colonna APA del catalogo ("Non applicabile (fonte interna)" / "Non applicabile (evento)").
- Allineati `.claude/commands/ingest.md` e `.claude/commands/catalog.md`.
- Le pagine esistenti non sono ancora migrate al nuovo criterio.

## [2026-10-15] lint | migrazione-classificazione-fonti
- Aggiunto `tipo_fonte` al frontmatter di 580 pagine secondo la nuova sezione "Classificazione delle fonti" di `agent.md`: scientifica 492, [scientifica, interna] 41, interna 28, evento 10, [interna, evento] 5, [scientifica, evento] 4. Restano senza classe gli 8 stub vuoti (CANGARU, CLAIM, DEAL, LLM4CBT, between-and-within-tool-triangulation, digital-therapeutics-ai, human-in-the-loop, reciprocal-care-in-ai-mental-health).
- Decisioni dell'utente: report PDF e rassegne .docx/.md prodotti dal gruppo = interna; Bollettino IPER Lab = scientifica; panel 09-25 e webinar Upheal = evento. LIBET Prime KB e materiali del corso = interna per definizione.
- Pagine nate da fonti interne che citano paper in APA classificate come miste ([scientifica, interna]), per coerenza con la regola "se si cita un paper, si cita il paper".
- Rimosse 40 sezioni `Riferimenti Bibliografici` con solo `[Da integrare]` da pagine interne o di evento; in 4 pagine la lista di rimandi ai verbali è diventata `## Fonti`. Aggiunto `data` alle pagine di verbale ed evento datate.
- Pagina 10-02 riscritta secondo il modello dei verbali (Sintesi, Decisioni, Azioni aperte, Relazioni), senza citazioni APA. Rimosse le pseudo-citazioni "(Discussione Panel LIBET, 2026)" e "(Convegno 04-17, 2026)" e le relative voci pseudo-APA; relatori del panel spostati in apertura; organizzatore del panel `[da verificare]`.
- `second-brain-clinico`: riga `**Sources**` sostituita da `**Fonti**` e aggiunto `source_papers`. Rimosso il BOM da `concetti/fenotipizzazione-computazionale`.
- Verifica: 4561 wikilink, 0 rotti; nessuna pagina interna o di evento con sezione Riferimenti; nessuna pseudo-citazione residua. Backup pre-modifica fuori dal vault.
- Rilievo non corretto: circa 100 pagine contengono ancora righe `**Sources**` con nomi dei file sorgente tra backtick (punto 9 del lint del 2026-10-14).

## [2026-10-15] lint | nomi-file-sorgente-nel-testo
- Sostituite le 111 righe `**Sources**` con `**Fonti**`, eliminando i nomi dei file sorgente: per le fonti scientifiche resta la citazione autore-anno; le rassegne interne (`AI Generativa in Psicoterapia`, `AI in Psicoterapia 2023-2026`) sono diventate wikilink alla loro pagina di sintesi; nelle pagine di sintesi resta la descrizione bibliografica (arXiv, DOI, rivista). Rimossa la riga in `sintesi/ai-generativa-in-psicoterapia`, che citava solo il proprio file.
- Citazioni prive di autore completate dalle pagine di sintesi: `Rizzi et al. (2026)` in 3 pagine, `Holl-Etten et al. (2026)` e `Feng et al. (2025)` con rimando alla sintesi.
- 12 correzioni puntuali in riferimenti e testo (es. `(JML_1001.pdf; s44163-025-00495-3.pdf)` -> `(Tingelhoff et al., 2024; Mabirizi et al., 2025)`; `Suhas et al. (2026). *2604.23445v1.pdf*` -> titolo del paper).
- I file citati sono stati aggiunti a `source_papers` dove mancavano (68 pagine).
- Verifica: nessuna riga `**Sources**` residua; nessun nome di file sorgente nel testo (esclusi un URL di paper in un riferimento APA e i percorsi `wiki/` di `sintesi/mappa-contraddizioni-epistemiche`); 4583 wikilink, 0 rotti. Backup pre-modifica fuori dal vault.
- Corrette 3 liste `source_papers` con YAML non valido preesistente: `2505-15108v2` e `2512-05836v1` puntano ora ai rispettivi PDF in `raw/`; `digital-therapeutic-alliance` (fonte "Non specificato") ha lista vuota.

## [2026-10-15] lint | riferimenti-apa-da-integrare
- 132 pagine con fonti scientifiche avevano la sezione `Riferimenti Bibliografici` composta solo da `[Da integrare]`. Inseriti 186 riferimenti APA completi gia presenti in altre pagine della wiki: 40 pagine completate, 50 completate in parte, 34 con sole citazioni da verificare; 8 pagine senza citazioni rilevabili lasciate invariate.
- Criterio di abbinamento: stesso primo autore, anno, numero di autori e secondo autore; riferimento proveniente da una pagina collegata (stesse fonti in `source_papers` o wikilink diretto); un solo candidato. Le citazioni senza riferimento verificabile (317, di cui 31 ambigue per omonimia) sono elencate in una riga `[da verificare]` per pagina.
- Un primo tentativo senza vincolo di vicinanza ha prodotto almeno un abbinamento errato (Liu et al., 2026) ed e stato annullato dal backup prima di ripetere l'operazione.
- Corretti 2 riferimenti errati verificati sui PDF originali: in `ai-blended-therapy` Herbener & Damholdt (2025) aveva titolo e iniziali sbagliati; in `concetti/clinical-readiness-gap-in-mh-chatbots` Cavalera et al. (2026) aveva un titolo inesistente.
- Backup pre-modifica fuori dal vault.

## [2026-10-15] lint | dati-eventi-e-modello-verbali
- Dati degli eventi verificati sulle trascrizioni in `raw/`: `04-17` relatori (Ruggiero, Ferrari, Buattini/Boattini con grafia `[da verificare]`) e data; `000` data non presente nella trascrizione; panel `09-25` organizzatore non indicato (dati dalla rete InTerapia di Studi Cognitivi).
- Verbali portati al modello Sintesi / Decisioni / Azioni aperte / Relazioni (ristrutturazione leggera, contenuto invariato): `03-13`, `05-08`, `05-11`, `06-05`, `07-08`, `07-10`, `07-17`, `08-28`. Pagine di evento (`000`, `04-17`, `04-20`, `06-10`, panel `09-25`, webinar Upheal) con Sintesi e Relazioni (piu Riferimenti dove ci sono fonti scientifiche).
- Unificati 7 doppioni nella pagina in radice ed eliminate le versioni in `sintesi/` (05-11, 06-05, 07-08, 07-10, 07-17, 04-17 v2, 06-10): integrati solo i fatti assenti dalla radice; reindirizzati i wikilink in 12 pagine; rimosse 7 voci doppie da `index.md`.
- Correzioni verificate sulle trascrizioni: in `06-10` rimosso un grafico a torta con percentuali non attribuibili allo studio sulla supervisione (85/78 assenti dalla trascrizione, 92/42 riferiti ad altre indagini); confermato il 30% di accuratezza del giudizio clinico nel drop-out; `Orro & Mannarini` corretto in Orrù & Mannarini (2026) con riferimento completo; rimosse le pseudo-citazioni degli interventi (Cosentino; Romano & Baioni). In `07-17` corretta la generalizzazione "oltre la meta dei pazienti" (esperienza di un singolo partecipante) e segnalata la discrepanza sui contenuti dei Moduli 4-5. In `05-11` segnalata la discrepanza Mindlive/Mindlight.
- Verifica: 583 pagine, 4518 wikilink, 0 rotti; indice senza link a file mancanti. Backup pre-modifica fuori dal vault.

## [2026-10-15] query | usi-clinici-degli-llm-psicologi
- Salvata la risposta a "In che modo vengono utilizzati gli LLM dagli psicologi clinici?" in `usi-clinici-degli-llm-psicologi.md` (fonti: large-language-models, bottom-up-clinical-documentation, ozgun-et-al-2025). Aggiunta voce in `index.md`.


## [2026-10-15] lint | verifica-citazioni-da-verificare
- Verificate sulle bibliografie delle fonti in `raw/` le citazioni marcate `[da verificare]` in 82 pagine.
- Correzione di un errore del passaggio precedente: gli elenchi `[da verificare]` contenevano citazioni mal estratte (parole del testo prima del cognome, coautori al posto del primo autore, nomi di enti troncati) e 117 citazioni gia risolte in Riferimenti. Elenchi rigenerati con un estrattore corretto.
- Esito su 316 citazioni ancora da completare: 203 presenti nella bibliografia della fonte (da riportare in APA); 33 con piu voci compatibili; 10 che citano la fonte stessa della pagina; 48 citate nella fonte senza voce bibliografica identificabile (soprattutto rassegne interne con bibliografia per titoli); 10 non presenti nella fonte dichiarata (probabile aggiunta in fase di sintesi: Festinger 1957, Ogden 1994, Parasuraman & Manzey 2010, Tarafdar et al. 2019, Ericsson & Pool 2016, Mansson et al. 2015, Sabour et al. 2023, Mahan et al. 2020, Cavalera et al. 2026 in una pagina di rassegna); 7 enti o documenti istituzionali; 5 in pagine senza fonte in `raw/`.
- Ogni pagina riporta ora le citazioni da verificare divise per gruppo. Backup pre-modifica fuori dal vault.

## [2026-10-15] lint | navigazione-indice
- Aggiunto in `index.md` un sommario (callout) con wikilink alle 6 sezioni e un link di ritorno al sommario in fondo a ogni sezione. Nessuna voce spostata.


## [2026-10-15] lint | inserimento-riferimenti-apa
- Inseriti in 48 pagine 188 riferimenti APA ricavati dalle bibliografie delle fonti in `raw/` (citazioni del gruppo "Presenti nella bibliografia della fonte"); 2 erano gia presenti. Le sezioni Riferimenti sono ordinate alfabeticamente, con le righe `[da verificare]` in coda.
- Conversione automatica dai formati della fonte (Vancouver/Springer, stile Nature, ACM/arXiv) all'APA, con controllo manuale di tutte le conversioni; scartati i DOI troncati nel PDF. Possibili piccole imperfezioni ereditate dal testo del PDF (spazi o lettere mancanti in alcuni titoli, abbreviazioni NLM delle riviste).
- 13 voci non convertibili in modo affidabile restano in `[da verificare]` (voci malformate o troncate nella fonte: es. Heinz et al. 2025 senza iniziali, Armanino & Furlani 2023 senza anno, Clark 2013 con caratteri corrotti).
- Backup pre-modifica fuori dal vault.

## [2026-10-15] lint | riferimenti-fonte-stessa
- Redatti in APA dai dati della prima pagina dei PDF in `raw/` i riferimenti di 6 paper citati come fonte della propria pagina: Hang et al. (2026, npj Digital Medicine), Humayun et al. (2025, PLOS ONE), Mese et al. (2026, Diagnostic and Interventional Radiology, REFINE), Feng et al. (2025, arXiv), Rezaei et al. (2026, Digital Health), Wang et al. (2026, arXiv). Inseriti in 10 pagine; rimosse le righe `[da verificare]` corrispondenti.
- Corretta l'etichetta errata "Chen et al. (2026)" in `sintesi/wang-chen-et-al-2026` (la citazione nel testo e "Wang, Chen et al., 2026").
- Humayun et al.: elenco autori riportato come nella citazione della fonte (6 autori ed et al.); REFINE: forma APA 7 per oltre 20 autori (primi 19, puntini, ultimo autore).

## [2026-10-15] lint | riferimenti-doppi-e-segnaposto
- Rimosse 177 sezioni `## Riferimenti Bibliografici` ridondanti contenenti solo `[Da integrare]` in pagine che hanno gia una sezione Riferimenti con voci reali. Non toccati i 7 stub con due sezioni entrambe vuote.
- Corretti 6 riferimenti con identificativi segnaposto, verificati sui PDF in `raw/`: Hofmann et al. (2026) (rivista e DOI segnaposto -> *Clinical Psychology Review*, 128, 102782, doi 10.1016/j.cpr.2026.102782, autori completi); Gallifant et al. (2025) in `modular-reporting-framework-llm` (titolo e DOI errati -> riferimento corretto TRIPOD-LLM, *Nature Medicine*, 31(1), 60-69); Bentley et al. (2026) ("arXiv:2601.xxxxx" -> arXiv preprint, come nella fonte che lo cita); He et al. (2024) in 3 pagine ("arXiv:2406.xxxxx [cs.CR]" rimosso: l'identificativo non compare nella fonte).
- Backup pre-modifica fuori dal vault.

## [2026-10-15] lint | citazioni-da-verificare
- Risolte 119 delle 120 citazioni `[da verificare]` in 65 pagine: inserite 115 voci APA e sostituite 5 voci esistenti incomplete. Dati presi dalle bibliografie di tutti i file in `raw/` (non solo della fonte dichiarata), dagli elenchi APA interni alle rassegne interne e, per 13 opere assenti da `raw/`, da verifica web (ACL Anthology, arXiv, JMIR, MDPI, Save the Children).
- Corrette attribuzioni errate nel testo: "Bajaj et al., 2025" -> Wei et al. (2025); "Zack et al., 2025" -> Ahsan et al. (2025); "Kim (2025)" -> Kim & Wang (2025); "Lancet Global Study" -> Santomauro et al. (2021); "Goldberg & Rousmaniere" -> Goldberg et al. (2016); "IW et al., 2026" sostituito da una descrizione neutra (autori non identificabili dalla trascrizione); "Romano & Baioni, 2026" ricondotto alla lezione con wikilink.
- Corretti 14 riferimenti errati: autori inventati di Goldberg et al. (2020) in 3 pagine, voci numerate con autori sbagliati in `ricerca-prompting-llm-clinico-sanitario` (LLM4CBT, Sant, Ahsan, Wei, PATIENT-Psi), Collins et al. (2025) al posto di Gallifant et al. (2025) in `clinical-ai-blueprint`, LLM4CBT in `clinical-chain-of-thought-paradox`.
- Resta `[da verificare]`: Caldwell (2026) in `concetti/specializzazioni-ia-resistenti` (nessun riferimento identificabile). Backup pre-modifica fuori dal vault.

## [2026-10-16] lint | citazioni-da-verificare-completamento
- Verificati sul web i riferimenti redatti da conoscenza generale (Parasuraman & Manzey 2010, Ogden 1994, McMahan et al. 2017, Ericsson & Pool 2016): dati confermati.
- Corretta l'attribuzione "Bousquet et al. (2024)", voce inesistente presente in 3 pagine: lo studio sulla deliberazione multi-agente è di Ke et al. (2024, *Journal of Medical Internet Research*, 26, e59439) in `ricerca-prompting-llm-clinico-sanitario`; in `clinical-ai-blueprint` il rimando all'Exploratory Thinking va a Wei et al. (2025); in `concetti/coast-framework-clinical-prompting` la voce, non citata nel testo, è stata rimossa.
- Corretti gli autori di Chain of Empathy (Lee, Lee, Shin, Bae & Hahn, 2023) in `sintesi/rezaei-et-al-2026` (la bibliografia della fonte li riporta in modo errato) e in `sintesi/jiang-et-al-2024`.
- Ricostruita dalla fonte la bibliografia numerata (45 voci) di `ricerca-prompting-llm-clinico-sanitario`: rimossi autori collettivi e anni inventati; le voci riportano titolo e URL come nella fonte, con riferimento APA completo solo per gli studi verificati (TRIPOD-LLM, LLM4CBT, REFINE, Sant, Ahsan, Wei, Ke, PATIENT-Psi).

## [2026-10-16] lint | completamento-pagine-segnaposto
- Completati i Riferimenti Bibliografici di 8 pagine che contenevano solo `[Da integrare]`: `2601-10970v2`, `2603-27146v3` (unificata la sezione `## Riferimenti` duplicata, aggiunti `source_papers` e citazione in-text), `concetti/persian-psychotherapy-benchmarks`, `concetti/psycholextherapy-framework`, `sintesi/abbasi-naderi-2025` (Abbasi & Naderi, 2025), `quattro-condizioni-liceita-ia-psicologia` (OPPV, 2026), `sintesi/joshua-peterson-2025` (Joshua & Peterson, 2025; sede di pubblicazione assente nella fonte), `task-specific-generative-evaluation-healthcare` (Gallifant et al., 2025).
- Redatti dalle fonti in `raw/` gli 8 stub: `CANGARU`, `CLAIM`, `DEAL` (REFINE, CHART, TRIPOD-LLM, GAMER, ELEVATE-GenAI, MI-CLEAR-LLM), `LLM4CBT` (rassegna interna sul prompting; paper originale assente da `raw/`, segnalato `[da verificare]`), `between-and-within-tool-triangulation` (Tingelhoff et al., 2024), `digital-therapeutics-ai` (Bhavnani & McKim, 2025; Stojanovic et al., 2026), `human-in-the-loop` (OPPV, AI Act, GDPR, Garante Privacy, Olisaeloka et al., Hofmann et al.; tenuto distinto da human-in-the-reasoning), `reciprocal-care-in-ai-mental-health` (Bucher et al., 2025).
- Indice: le 7 voci stub spostate dal dominio 5 ai domini pertinenti (CANGARU, CLAIM, DEAL e triangolazione nel dominio 1; LLM4CBT nel 4; digital therapeutics e reciprocal care nel 5) con descrizioni reali; aggiunta `human-in-the-loop` nel dominio 6.
- Corretto il DOI errato di TRIPOD-LLM in `gamer2025-1` (03409-7 -> 03425-5).

## [2026-10-16] lint | indice-descrizioni-stub
- Aggiornate in `wiki/index.md` 14 descrizioni che riportavano ancora il testo da stub per pagine ormai complete (CONSORT-AI, STARD-AI, 11 schede di sintesi, vocal biomarkers), usando il sommario di ciascuna pagina.
- Corretti due titoli nell'indice non coerenti con il contenuto: la scheda di Degenhard et al. (2025) riguarda l'esposizione con IA generativa nel CPTSD, non i chatbot per le dipendenze; la scheda RLHF è di Suhas et al. (2026), non "BN et al.".
- Restano stub (non toccati, da decidere): `clinical-training`, `libet-prime-kb`, `lin-2026`, `terapia-cognitivo-comportamentale`.

## [2026-10-16] ingest | lin-2026
- Scritta dalla fonte `2507.04491v2.pdf` la pagina di sintesi `lin-2026` (Lin, 2026, *Behavior Research Methods*), prima stub, su cui si basavano già 6 pagine concetto (dual-validity-framework, measurement-phantoms, pseudoreplication e altre): workflow in sei fasi, quattro obiettivi di ricerca con requisiti di validità crescenti, indicazioni su affidabilità, equivalenza di misura, non indipendenza dei dati e linguaggio non antropomorfico. Indicizzata nel dominio 1.

## [2026-10-16] lint | stub-duplicati
- Eliminati 3 stub duplicati dopo aver reindirizzato i link: `terapia-cognitivo-comportamentale` -> `cbt` (4 pagine), `libet-prime-kb` -> `libet-prime` (1 pagina), `clinical-training` -> `07-17-riunione-corso-formazione` (1 pagina). Rimossi i duplicati di link creati nelle righe Relazioni. Rimosse le voci dall'indice. Backup pre-modifica fuori dal vault.
- Al prossimo `/publish` le 3 pagine eliminate vanno rimosse anche da `quartz/content/`.

## [2026-10-16] lint | riorganizzazione-indice
- `index.md` ristrutturato in 7 sezioni: aggiunta *Attività del Gruppo: Riunioni ed Eventi* (9 riunioni e 6 eventi in ordine cronologico, spostati dalla ex sezione 6, ora *Etica, Governance e Regolazione*); sezione 1 rinominata *Linee Guida, Metodologia della Ricerca e Reporting* e ampliata con 17 voci sugli LLM come strumento di ricerca prima nella sezione 5.
- Ogni sezione divisa in *Concetti e sintesi tematiche* (elenco alfabetico) e *Paper e documenti* (tabella Anno/Autori/Titolo/Focus, dal più recente). Sezione 5 divisa in 4 sottotemi.
- Unite in una sola riga 25 coppie scheda paper + pagina di sintesi (link *sintesi* accanto al titolo); alcune coppie spostate nella stessa sezione.
- Aggiunti sommario con conteggi, blocco *Da dove iniziare* e link di ritorno al sommario. Rimossa la voce doppia del verbale 10-02.
- Verifica: 579 pagine indicizzate una volta, 0 link rotti, 0 pagine escluse. Backup dell'indice precedente fuori dal vault. Aggiornato `agent.md` (passo 7 dell'ingestione e sezione Indicizzazione).
- Da fare: riscrivere le descrizioni troncate; correggere alcuni titoli in inglese con maiuscole irregolari.

## [2026-10-16] lint | sezioni-relazioni
- Uniformata a `## Relazioni` l'intestazione della sezione di collegamenti in 142 pagine che usavano varianti ("Pagine Correlate" 54, "Related pages/Pages" 52, "Concetti Correlati" 15, "Relazioni e ..." 17, altre 4); contenuto delle sezioni invariato.
- Aggiunta una sezione `## Relazioni` ("Vedi anche", massimo 8 link) alle 20 pagine che ne erano prive, scegliendo nell'ordine: pagine derivate dalla stessa fonte, pagine che le citano, link già presenti nel testo.
- Ora tutte le pagine della wiki hanno una sezione `## Relazioni`. `wiki/index.md` non modificato (nessuna pagina nuova). Backup pre-modifica fuori dal vault.

## [2026-10-16] lint | mappa-contraddizioni, modello-rocco, verifica-indice
- `sintesi/mappa-contraddizioni-epistemiche`: convertiti in wikilink i 54 percorsi `wiki/...` (27 nella tabella, 27 nelle intestazioni delle fonti) e rimossi i numeri di riga, non più validi. Ricontrollati gli estratti: 23 blocchi su 28 ancora identici alle pagine collegate; i 5 non più corrispondenti (supportive-listener-prompting, sycophantic-mirroring, algorithmic-paternalism-in-ai-mental-health, validita-psicometrica-llm, stamp-llm-framework) sostituiti con il testo attuale delle pagine. Posizione A di C5 allineata alla pagina fonte ("circa il 25%" dei partecipanti, ora attribuito a Darcy et al., 2021). Aggiunti i titoli C1-C12, corrette 4 formule LaTeX corrotte, rimossi i rimandi a `ORIGINAL_REQUEST.md` e alla "Dual Citation Rule".
- `modello-rocco`: il manuale tecnico del corso è materiale interno, quindi rimossa la voce "(n.d.)" e aggiunto il rimando a [[10-02-riunione-corso-ai-terapeuti-software]]; i due file del manuale indicati in `source_papers` non sono presenti in `raw/`. Corrette le voci APA di Abdulnour et al. (2025) (titolo e rivista errati; ora *NEJM*, 393(8)) e Wu et al. (2025) (elenco autori completo, iniziale J.); riformulate le due affermazioni per separare evidenza e applicazione, con l'efficacia della griglia contro il degrado del CoT marcata `[da verificare]`. Stessa correzione della voce Wu in `clinical-chain-of-thought-paradox`.
- `index.md` verificato: ancore e conteggi del sommario corretti, 0 link rotti, tutte le pagine indicizzate (doppie solo quelle di *Da dove iniziare*), ordine alfabetico e cronologico rispettato. Corrette due righe con autore e anno errati: Wulff & Mata (2026, scheda estesa) al posto di "Elson et al., 2023"; van de Mortel et al. (2025) al posto di "Bruin et al., 2023". Aggiornata la descrizione di `modello-rocco`.
- Restano aperti: 462 descrizioni troncate e 50 generiche nell'indice; pagine doppie sullo stesso paper (es. wulff-mata-2025/2026). Backup pre-modifica fuori dal vault.

## [2026-10-16] lint | unione-doppioni
- Unite 12 coppie di pagine doppie sulla stessa fonte; resta la pagina più completa, oppure quella più collegata a parità di contenuto. I contenuti mancanti sono stati spostati nella pagina radice dopo verifica sulle fonti in `raw/`:
  - schede di paper: `wulff-mata-2026` → `wulff-mata-2025`; `TRIPOD_AI2024` → `tripod-ai2024`; `ELEVATE-GenAI2025` → `elevate-genai2025-1`; `mabirizi-et-al-2025` → `s44163-025-00495-3`; `tingelhoff-et-al-2024` → `jml-1001`; `adamkovic-2025` → `final-textbook-genaiinpsychologyresearchandtraining`; `wang-et-al-2026` → `2603-27146v3`;
  - concetti: `non-coding-rna-psychiatric-biomarkers` → `concetti/non-coding-rna-biomarkers-psychiatry`; `llm-assisted-semantic-clustering` → `concetti/llm-assisted-clustering`; `five-axis-clinical-evaluation` → `concetti/five-axis-mental-health-evaluation-framework`; `network-based-mental-healthcare` → `concetti/network-based-ai-mental-healthcare`; `concetti/explainable-mental-disorder-diagnosis` → `explainable-mental-health-diagnosis`.
- Correzioni emerse dal confronto con le fonti: rimossi due riferimenti inventati presenti nelle pagine eliminate (co-autori errati di Mabirizi et al., 2025; voce "Hofmann et al., 2026" con rivista sbagliata); "8.000 casi clinici" corretto in 8.000 conversazioni simulate (Ozgun et al., 2025); ELEVATE-GenAI: gli esempi Bio-SIEVE e ICER sono applicazioni della checklist a studi pubblicati; TRIPOD+AI con elenco autori APA 7 (primi 19, ". . .", ultimo); aggiunto il riferimento Wang e Dwivedi (2025) mancante nella pagina sugli RNA non codificanti.
- Reindirizzati 48 wikilink in 43 pagine; rimosse 12 voci dall'indice e aggiornati i conteggi. Le coppie concetto + scheda e scheda + sintesi restano separate, come previsto dallo schema.

## [2026-10-16] lint | descrizioni-indice
- Riscritte 499 descrizioni di `wiki/index.md` (troncate con "…", generiche "Studio ed evidenze cliniche relative a…" o con elenchi puntati incollati), comprese le 11 della sezione Riunioni ed Eventi; ora nessuna descrizione è troncata.
- Sostituiti 77 titoli: quelli ricavati dal nome del file (es. "Algorithmic Paternalism In Ai Mental Health") e quelli delle righe paper che non corrispondevano al lavoro (es. "Valutazione Empirica di Chatbot Clinici" per una meta-analisi sulla depressione post-partum), ora con il titolo reale.
- Corretti autore e anno di cinque righe: Barkhuff (2026) invece di "Albert et al., 2017"; Rizzi et al. (2026) invece di "Goldberg, 2020"; Kim et al. (2025) invece di "Bernstein et al."; Cavalera et al. (2026) invece di "—"; Suhas et al. (2026) invece di "BN et al.".
- Unite su una sola riga sei coppie scheda + sintesi prima separate (Cavalera, Pendse, Feng, Jacobs, Suhas, Joshua e Peterson); riordinati tabelle (anno decrescente, poi autore) ed elenchi dei concetti (alfabetico); aggiornati i conteggi del sommario. Verifica: 0 link rotti, tutte le pagine indicizzate, 0 descrizioni troncate.

## [2026-10-16] lint | riferimenti-avalanche, bibliografia-mappa
- Rimossa in 3 pagine (`clinical-ai-blueprint`, `concetti/coast-framework-clinical-prompting`, `ricerca-prompting-llm-clinico-sanitario`) la voce "Wu, K., et al. (2025). The Avalanche Effect… *Nature Digital Medicine*", che non risulta pubblicata né presente in `raw/`; i dati citati (95 modelli, 87 compiti, 86,3%) sono del preprint di Wu et al. (2025, arXiv:2509.21933), ora citato con l'elenco autori completo.
- `sintesi/mappa-contraddizioni-epistemiche`: aggiunta la sezione `## Riferimenti Bibliografici` con 39 voci APA per tutte le fonti citate nel testo e negli estratti. Voci verificate sulle fonti in `raw/`: Cheng et al. (2024) e Vig (2019) dalla bibliografia di Pendse et al. (2026); Kosmyna et al. (2025), il cui titolo nella wiki era inventato ("Your brain on ChatGPT…", arXiv:2506.08872), corretto anche in `cognitive-debt-in-generative-ai`; Thorndike (1920) a nome singolo; Au Yeung et al. (2025) con il cognome corretto.
- Corretto il dato del 25% in `concetti/algorithmic-paternalism-in-ai-mental-health` e nella mappa (posizione A di C5 ed estratto): la fonte (Kandeel et al., 2026, che cita Darcy et al., 2021) riporta che quasi il 25% dei pazienti si fida delle decisioni dell'IA più che dei clinici, non che il 25% "deleghi decisioni ignorando i disclaimer"; lo stesso articolo riporta il dato anche in forma opposta, quindi il punto resta `[da verificare]`. Estratti della mappa ricontrollati: 27 su 27 identici alle pagine collegate.

## [2026-10-16] lint | gdpr-governance
- `concetti/gdpr-governance-mental-health-ai`: riscritte le evidenze attenendosi alla fonte (Kandeel et al., 2026). Rimossi il dato "99,98%" (assente nella fonte, che parla di una quota significativa di dati re-identificabili tramite dati ausiliari come i codici postali), l'attribuzione a Rocher et al. di timestamp e stile di scrittura (che vengono da uno studio su Reddit, Guntuku et al., 2017) e la frase sull'HIPAA nel caso BetterHelp (non presente nella fonte).
- AI Act: Kandeel et al. non lo trattano; la frase "tutti i sistemi di IA in salute mentale sono ad alto rischio" è sostituita dal criterio del Regolamento UE 2024/1689 (dispositivi medici con valutazione di conformità di terzi) con rimandi a [[demarcazione-wellness-vs-samd-salute-mentale]] e [[normativa-llm-psicologia-in-italia]].
- Bibliografia ricostruita dalla bibliografia della fonte in `raw/`: sostituite due voci con titoli inventati (D'Alfonso et al., 2025; Kandeel et al., 2026), completata Rocher et al. (2019), aggiunte Guntuku et al. (2017) e Martinez-Martin & Kreitmair (2018) e le voci complete di GDPR e AI Act.

## [2026-10-16] lint | bibliografie-voci-incomplete-o-inventate
- Ricostruite dalle bibliografie delle fonti in `raw/` 169 voci bibliografiche (sostituite, completate, aggiunte o rimosse) con titoli descrittivi, inventati o incompleti, in 73 pagine (es. Baydili et al., 2025: titolo reale «Artificial intelligence in psychiatry…», non «EEG-based diagnostic models performance»; Shan et al., 2025; Chiu et al., 2024; Kosmyna et al., 2025; Liao et al., 2026; Hua et al., 2025; Jiang et al., 2024; le varianti errate di CHART ed ELEVATE-GenAI; le 15 voci di `fpubh-14-1792627`). Corretti anche autori sbagliati (es. Dzangare, G., & Gulu, T. A.; Sterne, non Stern; Deng, Z., & Deng, Z.).
- Fonti interne tolte dalle bibliografie APA e citate con wikilink, come da schema: `concetti/libet-prime`, `concetti/libet-prime-agenti-didattici` e `clinical-ai-simulation` (ora `tipo_fonte: interna`), `digital-therapeutic-alliance` e `pmv-framework` (ora `tipo_fonte: evento`), più le voci interne in `coast-framework-clinical-prompting`, `patient-psi-simulazione-clinica`, `diagnosis-of-thought-framework`, `korsakoff-confabulazione-llm`, `clinical-ai-cognitive-assessment`. Rimosse le voci "Non specificato".
- Corretti dati distorti emersi dal confronto con la fonte: in `concetti/algorithmic-paternalism-in-ai-mental-health` eliminato il "60% degli anziani" (assente nella fonte), corretto il 40% (pazienti in povertà che trovano difficili le spiegazioni tecniche) e l'affermazione attribuita a Topol (specializzandi, non specialisti); in `concetti/ai-mental-health-vulnerable-populations` il dato dell'80% ora è attribuito a Sahab et al. (2025) e sono tolte due voci non citate.
- Verifica finale dei titoli contro le fonti in `raw/`: 1.313 titoli unici trovati; le restanti differenze riguardano opere reali (classici, normative, paper non presenti in `raw/`). Restano `[da verificare]` tre voci senza riscontro nelle fonti (De Jong et al., 2024; Linardon et al., 2025; documento FDA 2025) e Caldwell (2026). Backup pre-modifica fuori dal vault.

## [2026-10-16] lint | correzioni-puntuali-e-formato
- Correzioni puntuali: "Wiltsey Sturman" → "Wiltsey Stirman" in `000`, `ai-assisted-psychotherapy` e nell'indice (grafia confermata da due fonti scritte in `raw/`; la trascrizione del webinar è automatica); in `2604-23445v1` citazione uniformata a "(Suhas et al., 2026)" con voce APA completa; titolo di `concetti/ffm-ocpd-prediction` corretto da "OCD" a "OCPD".
- Formato: "**Riferimenti Bibliografici:**" in grassetto sostituito dal titolo `## Riferimenti Bibliografici` in 160 pagine; aggiunto il titolo principale (`# …`) alle 27 pagine che ne erano prive (dal campo `title` o dall'indice); assegnati da 2 a 4 tag alle 100 pagine con `tags` vuoto, scelti dal vocabolario già in uso nella wiki in base a titolo e testo.
- `source_papers` corretti in 15 pagine (nomi di file reali in `raw/` al posto di autori, titoli o liste vuote). Restano senza file in `raw/`: `08-28-riunione-corso-ia-clinici`, `modello-rocco` (manuali), `risultati-apprendimento-attesi-raa`, `linee-guida-prisma`, `concetti/cbt`, `concetti/llm-as-a-judge`, `concetti/CONSORT-AI`, `concetti/STARD-AI`.
- Collegate le 13 pagine raggiungibili solo dall'indice con un wikilink da una pagina affine (es. sintesi → scheda del paper).
- Verifica (esclusa la cartella `CORSO AI/`, comparsa in `wiki/` durante il lavoro): 567 pagine, 0 wikilink rotti, tutte con frontmatter, titolo, tag e indicizzate. Due file di `CORSO AI/` modificati per errore dallo script (`agent.md`, `agent backup- Copia.md`) sono stati ripristinati dal backup. Backup pre-modifica fuori dal vault.

## [2026-10-17] lint | log-utf16-e-fonti-mancanti
- Log: riconvertiti in UTF-8 due blocchi scritti in UTF-16, con le voci del 31/08 e dell'01/09: quattro intestazioni di ingestione senza testo e la voce su 2512.05836v1, il cui titolo era spezzato una parola per riga. Il testo è invariato; le barre rovesciate sono rese come apici inversi e virgolette.
- Riscritte sulle fonti in `raw/` cinque pagine prive di file sorgente:
  - `linee-guida-prisma`: corretto il DOI di McGowan et al. (2020); il diagramma di flusso non segue più la struttura a quattro fasi della versione 2009; aggiunti il dato di Kandeel et al. (2026) sull'aderenza a PRISMA 2020 (20%) e sulla registrazione del protocollo (14%), PRISMA-DTA (McInnes et al., 2018) e PRISMA-AI;
  - `concetti/llm-as-a-judge`: l'accordo «superiore all'80%» con i valutatori umani, riferito a compiti generali, è sostituito dalle correlazioni misurate in ambito terapeutico da Vu et al. (2025), r tra 0 e 0,41; corretto l'autore «Ying, Y.» in «Sheng, Y.» (Zheng et al., 2023);
  - `concetti/cbt`: tolta l'affermazione non supportata sulla CBT come approccio più traducibile in alberi decisionali (attribuita a Gaffney et al., 2019); aggiunti i dati di Olisaeloka et al. (2025a, 2025b) e Hang et al. (2026); il limite è collegato a [[overfitting-protocollare]];
  - `concetti/CONSORT-AI` e `concetti/STARD-AI`: aggiunti l'ambito secondo TRIPOD+AI, i limiti per l'IA generativa (REFINE, GAMER) e la cronologia di STARD-AI fino alla pubblicazione del 2025; il numero di item di STARD-AI, prima attribuito a QUADAS-AI (un altro strumento), è segnato `[da verificare]`.
- Corretti i nomi dei file in `source_papers` di `08-28-riunione-corso-ia-clinici`, `modello-rocco` (manuale «1.0») e `risultati-apprendimento-attesi-raa`, cui è stata aggiunta la trascrizione del 28/08. Questi quattro file non sono ancora in `raw/`. Segnata `[da verificare]` l'attribuzione a METID del PDF sui RAA.
- Indice: aggiornata la descrizione di `concetti/llm-as-a-judge`.

## [2026-10-17] lint | fonti-modello-rocco
- Copiati dall'utente in `raw/` la trascrizione della riunione del 28/08 e `2.3_esempi_raa.pdf`: le fonti di `08-28-riunione-corso-ia-clinici` e `risultati-apprendimento-attesi-raa` ora sono presenti.
- Decisione: i due manuali del corso (`Manuale_Tecnico_GenAI_Psicoterapia_CBT 1.0.md`, `manuale_genai_cbt_libet.md`) non vanno in `raw/`, perché sono stati generati consultando la wiki: usarli come fonte renderebbe circolari le citazioni.
- `modello-rocco`: tolti i due manuali da `source_papers`; restano il verbale del 2/10 e le fonti delle citazioni di Wu et al. (2025) e Abdulnour et al. (2025). I cinque campi dell'acronimo e l'utilità dichiarata, presenti solo nel manuale, sono segnati `[da verificare]` finché un documento del gruppo non li definisce. Aggiornata la descrizione nell'indice.

## [2026-10-17] lint | navigazione-sommario-ottimizzata
- Aggiunti collegamenti rapidi di ritorno al sommario [[#Indice Knowledge Base|↑]] direttamente accanto a tutti i titoli di capitolo (##), sottotema (###) e blocchi di tipo pagina (Concetti / Paper).
- Implementato pulsante fluttuante interattivo 'Back-to-Top' in Quartz (JS in componentResources + stili in custom.scss) che appare dopo lo scroll e permette di tornare al sommario con un clic.
- Sincronizzata la wiki su quartz/content e verificata la compilazione locale.

## [2026-10-17] ingest | shafran-et-al-2026
- Fonte `1-s2.0-S0005796725002736-main.pdf`, classe `scientifica`: Shafran et al. (2026), *Behaviour Research and Therapy*, 197, 104945. È un articolo di posizione di 20 autori sull'IA nella formazione e supervisione in CBT, senza dati originali.
- Creata `shafran-et-al-2026`: aderenza e competenza, pazienti virtuali standardizzati, strumenti di supervisione e architettura multi-agente *bug-in-ear*, dati e bias, contesti a basse risorse e impatto ambientale, stato della ricerca (criteri di superiorità o non inferiorità), linee guida della Tabella 1, rischi e conflitti di interesse dichiarati. Le fonti secondarie sono citate come «citati in Shafran et al., 2026». Indicizzata nel dominio 3, tabella dei paper.
- Aggiornate:
  - `supervisione-clinica-ai`: nuova sezione di evidenze e bibliografia; `tipo_fonte` passa a `[evento, scientifica]`;
  - `simulazione-clinica-pazienti-virtuali`: stato delle prove sugli AI-VSP e competenza multiculturale;
  - `concetti/ctrs-automated-evaluation`: limiti del rating automatico tra aderenza e competenza, indicatori EQUIP;
  - `concetti/readi-framework`: uso di READI per la governance dei dati nel training;
  - `concetti/algorithmic-paternalism-in-ai-mental-health`: paternalismo algoritmico verso allievi e supervisori;
  - `concetti/deliberate-practice-in-psicoterapia-ia`: «risolve» sostituito con «punta a superare» il collo di bottiglia della formazione, perché la nuova fonte giudica preliminari le prove sui pazienti virtuali.
- Divergenza segnalata in `concetti/readi-framework`: Shafran et al. citano READI con tre autori (Stade, Kim e Wiltsey Stirman), la voce della pagina ne riporta quattro (con Eichstaedt). Segnata `[da verificare]`.
- Indice: aggiunta la riga del paper (conteggio del dominio 3 da 52 a 53); riscritte le descrizioni di `supervisione-clinica-ai`, che era troncata, e di `concetti/algorithmic-paternalism-in-ai-mental-health`, che era generica.

## [2026-10-17] ingest | cioffi-et-al-2025
- Fonte `informatics-12-00029.pdf`, classe `scientifica`: Cioffi et al. (2025), *Informatics*, 12(1), 29. Studio italiano di 12 scuole di Gestalt: specializzandi valutano alla cieca il feedback di supervisione di ChatGPT-4 senza contesto, di ChatGPT-4 orientato da un prompt e di un supervisore esperto sullo stesso caso clinico.
- Creata `cioffi-et-al-2025`: disegno, quattro componenti della PCA, risultati dell'ANOVA (il feedback orientato dal prompt è migliore di quello senza contesto nella componente relazionale-emotiva e migliore anche del supervisore nell'orientamento professionale; il supervisore è migliore nell'indicare le aree di miglioramento), proposta di supervisione *blended*, limiti dichiarati e limiti del disegno. Indicizzata nel dominio 3, tabella dei paper (conteggio da 53 a 54).
- Segnate `[da verificare]` due incertezze: la superiorità sul supervisore per l'impatto emotivo, con medie molto vicine in Tabella 4 (2,96 e 2,86); la struttura dei valutatori, perché l'ANOVA tratta come gruppi indipendenti valutazioni che potrebbero venire dalle stesse persone. Annotate anche le incoerenze interne tra la nota della Tabella 3 e il testo.
- Aggiornate:
  - `supervisione-clinica-ai`: risultati dello studio e proposta *blended*; aggiornata anche la descrizione nell'indice;
  - `prompting-in-psychology`: effetto di un prompt di dominio sul feedback di supervisione.
- Corretta un'attribuzione errata in `11920-2026-article-1690` e in `sintesi/cavalera-et-al-2026`: nella fonte (Cavalera et al., 2026) la rilevazione di stagnazione, alleanza e andamento dei sintomi in supervisione è attribuita a Kuo et al. (2024); a Cioffi et al. resta solo l'indicazione che gli output dell'IA vanno trattati come ipotesi per il supervisore. Aggiunta la voce APA di Cioffi et al. nelle due bibliografie.
- Shafran et al. (2026) citano lo studio con l'anno 2024 e un titolo diverso («…support automating clinical supervision?»). La pagina usa i dati dell'articolo pubblicato (marzo 2025).

## [2026-10-17] ingest | apa-2026-guida-consigli-ia
- Fonte `guide-navigating-ai-advice.pdf`, classe `scientifica` (documento istituzionale): American Psychological Association (2026, giugno), *APA guide to navigating AI-generated advice thoughtfully and safely*. È una guida di 4 pagine per il pubblico, senza dati originali, redatta da un panel di 13 esperti con lo staff APA. Il PDF non riporta l'URL, segnato `[da verificare]` nella voce bibliografica.
- Creata `apa-2026-guida-consigli-ia`: premessa (nessuna sostituzione della cura, niente diagnosi, nessun affidamento in caso di crisi), sei caratteristiche dell'IA da conoscere, uso per informazioni e supporto emotivo, prompt per un uso più sicuro, valutazione critica dei consigli. Indicizzata nel dominio 5, sottotema *Chatbot, app e interventi digitali*, tabella dei paper (conteggi da 177 a 178 e da 39 a 40).
- Aggiornate:
  - `health-advisory-ai-chatbots-wellness-apps-mental-health`: nuova sezione sulla guida come sviluppo successivo dell'Advisory;
  - `concetti/sycophantic-mirroring`: contromisure dal lato dell'utente, collegate alle politiche anti-sicofanzia di Shafran et al. (2026);
  - `uso-problematico-chatbot-ai`: indicazioni APA su relazioni e segnali d'allarme; la pagina aveva `tipo_fonte: [scientifica, evento]` ma una bibliografia vuota, ora contiene la voce APA.
- Da verificare: la guida cita le versioni pubblicate di due lavori che la wiki cita come preprint in almeno 8 pagine, Dohnány et al. (2026, *Nature Mental Health*) e Morrin et al. (2026, *The Lancet Psychiatry*). Il titolo dell'articolo di Morrin et al. è diverso da quello del preprint «Delusions by design?»; le bibliografie non sono state modificate.

## [2026-10-17] ingest | jose-et-al-2025
- Fonte `fpsyg-16-1550621.pdf`, classe `scientifica`: Jose et al. (2025), *Frontiers in Psychology*, 16, 1550621, articolo di opinione. Con pdftotext le cifre andavano perse per un problema di font; anno, volume e DOI sono stati recuperati con PyMuPDF.
- Creata `jose-et-al-2025`: *cognitive offloading*; studi citati su memoria, pensiero critico, creatività, STEM e lingue; lettura con teoria del carico cognitivo, tassonomia di Bloom e teoria dell'autodeterminazione; roadmap e contromisure didattiche. Indicizzata nel dominio 3, tabella dei paper (conteggio da 54 a 55).
- Qualità delle fonti segnalata nella pagina: alcuni dati vengono da un blog, da un articolo giornalistico e da una tesi; due riferimenti non sono pertinenti al tema per cui sono citati (Kim et al., 2024; Shaikh et al., 2021); la tabella annunciata nel testo manca. I dati numerici sono `[da verificare]` sugli studi originali.
- Aggiornate:
  - `cognitive-debt-in-generative-ai`: nuova sezione sul «paradosso cognitivo» nell'istruzione;
  - `concetti/cognitive-offloading-e-diagnostic-deskilling`: definizione di Risko e Gilbert e contromisure didattiche, presentate come analogia e non come dato per la formazione clinica.

## [2026-10-17] ingest | 10-16-riunione-demo-piattaforma-pilota
- Fonte `10-16 Customer Consultation_ AI Psychotherapy Platform Demonstration and Pilot Planning-transcript.txt`, classe `interna` (scelta dell'utente: incontro del gruppo con un fornitore esterno).
- Creata `10-16-riunione-demo-piattaforma-pilota` con il modello verbale: architettura e funzioni dichiarate (trascrizione, ABC e concettualizzazione, Patient Mode Map, materiali e test, practice assistant, account di organizzazione), personalizzazione, possibile integrazione del modello LIBET, validazione (progetto CTRS con Kazantzis e Melbourne, coorte di ricerca di 80 pazienti e 80 terapeuti), bisogni del gruppo, pilota di un mese, onboarding del 23 ottobre. Le funzioni sono riportate come dichiarazioni del fornitore. Indicizzata nella sezione 7, *Riunioni del gruppo* (conteggio da 15 a 16).
- Aggiornate:
  - `10-02-riunione-corso-ai-terapeuti-software`: segnata come svolta l'azione «richiedere la demo» e aggiunto il link;
  - `concetti/ctrs-automated-evaluation`: menzione del progetto riferito dal fornitore, con rimando al verbale; `tipo_fonte` passa a `[scientifica, interna]`.
- Divergenze segnalate nel verbale: il 2/10 il fornitore dichiarava «non anonimizza i dati», il 16/10 descrive opzioni di pseudo-anonimizzazione e anonimizzazione completa; il «feedback live» del 2/10 non è stato mostrato. Restano `[da verificare]` l'identità con la piattaforma del 2/10, il nome commerciale («therapy support» nel transcript) e il numero di aree della CTRS (12 secondo il fornitore, 11 nella wiki).

## [2026-10-17] ingest | 10-10-giornata-nazionale-psicologia-ia-quo-vadis
- Fonte `[Italian (auto-generated)] Giornata Nazionale della Psicologia 2026 - IA – Intelligenza Artificiale Quo Vadis [DownSub.com].txt`, classe `evento`: per scelta dell'utente, nessuna voce APA, perché il testo è fatto di sottotitoli automatici. Organizzatore CNOP, 10 ottobre 2026, Roma e streaming. Letto per intero (circa 9.800 righe), in una copia di lavoro compattata in blocchi nella scratchpad; `raw/` non è stato modificato.
- Creata `10-10-giornata-nazionale-psicologia-ia-quo-vadis` con il modello evento: organizzatore, data, relatori e una sintesi per sessione (saluti, Carlucci Aiello su ELIZA, panel su persona e tecnologia, panel su etica con la survey CNOP, lezione di Ienca sui neurodiritti, tavola rotonda giuridica, panel sulle professioni sanitarie). Le cifre dei relatori non verificabili sono segnate `[da verificare]`. È annotato che la citazione di Umberto Eco usata in apertura è stata dichiarata falsa dalla stessa presidente in chiusura. Indicizzata nella sezione 7, *Eventi esterni* (conteggio da 16 a 17).
- Aggiornate, con attribuzione via wikilink all'evento:
  - `normativa-llm-psicologia-in-italia`: nuova sezione con legge 132/2025 (in vigore dal 10/10/2025, art. 13), esercizio abusivo (art. 348 c.p. e art. 1 L. 56/1989), alfabetizzazione AI Act e artt. 5 e 7 del codice deontologico, linee di indirizzo CNOP in preparazione. Corretta la sigla «L. 132/2024» nello schema e nella tabella in «L. 132/2025 (ex DDL)», coerente con le altre pagine della wiki;
  - `mental-privacy-in-clinical-ai`: sezione sui quattro neurodiritti;
  - `concetti/automation-bias-clinical-reasoning`: deskilling, paradosso dell'accuratezza e asimmetria medico-legale secondo un neurologo relatore;
  - `usi-clinici-degli-llm-psicologi`: dati della survey CNOP (58% degli psicologi usa l'IA, 55% riferisce che la usano anche i propri utenti);
  - `concetti/rischio-suicidario-ai-limits`: guardrail che si indeboliscono nelle conversazioni lunghe. L'esempio dei ponti è ricondotto, da verificare, a Moore et al. (2025), di cui è stata aggiunta la voce APA presa dalla bibliografia di Shafran et al. (2026); `tipo_fonte` passa a `[evento, scientifica]`.

## [2026-10-17] catalog | catalogo-raw
- `catalogo_raw.md` aggiornato: aggiunte 44 righe per i file di `raw/` non ancora catalogati (i 6 nuovi e 38 acquisiti in precedenza ma mai catalogati). Rimossa la riga del duplicato `...CHART ed ELEVATE-GenAI (1).pdf`, non più presente in `raw/`. Tabella riordinata per nome file e rinumerata: 159 righe per 159 file, senza duplicati. Le 116 righe esistenti non sono state modificate.
- Anomalie rilevate nei file:
  - `AI_in_OCD.pdf` è una copia identica di `40501_2025_Article_359.pdf`;
  - `Predicting cognitive-behavioral therapy outcomes ... inhibitory control neural activity.pdf` contiene in realtà il protocollo Wrist Angel (Lønfeldt et al., 2023, *JMIR Research Protocols*), non il preprint ENIGMA-OCD; il log del 01/09 lo aveva saltato come duplicato e il protocollo non risulta acquisito nella wiki;
  - il PDF di Beg (2023) non ha testo estraibile: i dati vengono dal nome del file.
- Divergenze con pagine wiki esistenti, non corrette in questa sessione:
  - `ai-mental-healthcare-bhavnani-mckim-2025` indica il 2025, il volume riporta «First edition published 2026»;
  - `mind-and-machine-beg-verma-2023` riporta l'ISBN 978-8374274424, che ha una cifra di controllo non valida, mentre il nome del file indica 978-8374274425; il coautore Verma non è verificabile dal file;
  - `apa-artificial-intelligence-ebooklet` indica il 2024, ma l'e-booklet contiene articoli del 2025 e non riporta l'anno di pubblicazione.

## [2026-10-17] ingest | lonfeldt-clemmensen-pagsberg-2023
- Fonte `Predicting cognitive-behavioral therapy outcomes in obsessivecompulsive disorder from inhibitory control neural activity.pdf`, classe `scientifica`. Il file contiene il protocollo Wrist Angel (Lønfeldt, Clemmensen, & Pagsberg, 2023, *JMIR Research Protocols*, 12, e45123), non il preprint ENIGMA-OCD che il nome suggerisce; letto per intero (17 pagine).
- Creata `lonfeldt-clemmensen-pagsberg-2023`: disegno caso-controllo, biosensore E4 indossato per 8 settimane da ragazzi e genitori, esperimenti multimodali (video, parlato, ossitocina), criteri di fattibilità, misure di qualità dell'ERP (abituazione e violazione delle aspettative), stato del reclutamento, limiti. Indicizzata nel dominio 5, sottotema DOC (conteggi da 179 a 180 e da 33 a 34).
- Aggiornate:
  - `concetti/wearable-biosensors-ocd`: disegno multimodale, misure di qualità dell'ERP e rischio che segnare gli episodi interagisca con il DOC. Le citazioni sono disambiguate secondo APA: «Lønfeldt, Clemmensen, & Pagsberg, 2023» per il protocollo e «Lønfeldt, Olesen, et al., 2023» per lo studio di fattibilità;
  - `lonfeldt-et-al-2023`: link al protocollo.

## [2026-10-17] lint | correzioni-bibliografiche-e-indice
- Corrette le tre divergenze emerse dalla catalogazione, verificate sui volumi:
  - `ai-mental-healthcare-bhavnani-mckim-2025`: anno 2026 («First edition published 2026 by CRC Press») e DOI 10.1201/9781003565215; stessa correzione in `concetti/digital-therapeutics-ai`. Il nome del file della pagina resta invariato per non rompere i link;
  - `mind-and-machine-beg-verma-2023`: le pagine del volume, rese come immagini, confermano Beg e Verma come autori (copyright 2023) e riportano l'ISBN 979-8-3742-7442-4. Era errato sia l'ISBN della wiki (978-8374274424) sia quello nel nome del file (978-8374274425). Tolto l'editore «Amazon International», non indicato nel volume. Stessa correzione in `concetti/reti-neurali-in-psicologia` e nella riga di `catalogo_raw.md`. Rettifica della voce precedente del log: il coautore Verma è verificabile dalle pagine del volume;
  - `apa-artificial-intelligence-ebooklet`: anno «s.d.», perché l'e-booklet non lo indica e contiene articoli fino a gennaio-febbraio 2025.
- `index.md`, tenendo conto del nuovo schema a sei sezioni di `agent.md` (modificato alle 14:47; i verbali interni non sono più indicizzati):
  - sottotema DOC: «Bernstein et al.» corretto in Kim et al. (2025); «Bruin et al., 2023» corretto in van de Mortel et al. (2025) e spostato fra le righe del 2025;
  - sezione 1: unite le due righe di Wulff & Mata (la riga 2026 puntava alla pagina eliminata `wulff-mata-2026`, quella «Elson et al., 2023» aveva autore e anno errati); l'e-booklet APA spostato in fondo alla tabella come «s.d.»; conteggio da 107 a 106;
  - Bhavnani & McKim spostati fra le righe del 2026 nel sottotema Chatbot.
- Restano nell'indice 11 link verso pagine eliminate durante l'unione dei doppioni del 16/10. La corrispondenza con le pagine sostitutive è nel log `[2026-10-16] lint | unione-doppioni`.

## [2026-10-17] lint | indice-locale-e-pubblico
- Verificata la nuova struttura scritta da una sessione parallela alle 15:07: `wiki/index.md` locale a 7 sezioni, `quartz/content/index.md` pubblico a 6 (regola in `agent.md` delle 15:01). L'indice pubblico era l'indice locale senza Sezione 7, ma generato prima delle correzioni del lint precedente.
- `wiki/index.md`: rimosse 11 righe con link a pagine eliminate nell'unione dei doppioni del 16/10 (TRIPOD_AI2024, ELEVATE-GenAI2025, mabirizi-et-al-2025, tingelhoff-et-al-2024, adamkovic-2025, wang-et-al-2026, non-coding-rna-psychiatric-biomarkers, llm-assisted-semantic-clustering, five-axis-clinical-evaluation, network-based-mental-healthcare, concetti/explainable-mental-disorder-diagnosis). Le pagine sostitutive esistono ed erano già indicizzate. Conteggi ricalcolati dalle voci: sezione 1 a 100, 2 a 122, 3 a 54, 5 a 177 (Biomarcatori 25, Processi 68).
- `quartz/content/index.md` rigenerato come indice locale senza la riga 7 del sommario e senza Sezione 7: 0 link rotti, nessun verbale, conteggi coerenti, fine riga CRLF come l'originale. Backup dei due indici fuori dal vault.
- Su decisione dell'utente restano doppie nell'indice locale le 7 pagine di evento (sezione tematica e Sezione 7). Aggiunta in `agent.md` un'eccezione esplicita alla regola «ogni pagina va indicizzata una sola volta».
- Problema aperto, non corretto: 26 pagine pubblicate contengono wikilink a verbali interni (soprattutto `05-08-riunione-knowledge-base`, 10 pagine), che non vengono pubblicati e sul sito risultano link senza destinazione.

## [2026-10-17] lint | regola-citazione-verbali
- Aggiornata in `agent.md` la regola di citazione delle fonti interne, per coerenza con l'esclusione dei verbali dalla pubblicazione:
  - gli eventi esterni, che sono pubblicati, si citano ancora con un wikilink;
  - le riunioni interne si citano in testo semplice con tipo e data, es. «(cfr. riunione del gruppo del 2 ottobre 2026)», senza wikilink e senza voci in `## Relazioni`; i wikilink ai verbali restano ammessi solo tra verbali e in `wiki/index.md`.
- Allineati il passo 9 del flusso di ingestione e la regola sulle fonti miste; aggiunto al lint il controllo dei wikilink ai verbali nelle pagine pubblicate.
- Le 26 pagine con wikilink a verbali non sono ancora state adeguate alla nuova regola.

## [2026-10-17] lint | link-verbali-in-testo-semplice
- Applicata la nuova regola di citazione a 26 pagine, 52 righe in tutto, con uno script (originali salvati fuori dal vault):
  - citazioni nel testo: `(cfr. [[verbale]])` diventa «(cfr. riunione del gruppo del [data])»;
  - righe «Fonti» e sezioni `## Fonti`: il link diventa «Riunione del gruppo del [data] (verbale interno)», mentre i link agli eventi esterni nella stessa riga restano;
  - sezioni `## Relazioni`: tolti i link ai verbali (rimosse 28 voci, ripulite 2 righe «Vedi anche»).
- Verifica: nessun wikilink a verbali nelle pagine destinate alla pubblicazione.
- `risultati-apprendimento-attesi-raa` era rimasta senza voci in `## Relazioni`: aggiunti [[microprogettazione-formativa-ia]] e [[modello-rocco]]. Nella stessa pagina tolto il `[da verificare]` sull'autore della scheda METID, perché il PDF riporta «Autore: METID-Politecnico di Milano».

## [2026-10-27] ingest | ai-health-c1m1-khuntia-2024
- Fonte `BackgroundMaterials_AI-Health_Module1_JK_Oct30_2024_V2.3 (2).pdf`, classe `scientifica`: materiale didattico della specializzazione Coursera *AI for Healthcare Systems* (University of Colorado System), docente Jiban Khuntia. Ente e corso sono indicati dall'utente, il docente è ricavato dalla scheda Coursera e dalla sigla «JK» nei nomi dei file. È la prima delle 14 dispense della serie, acquisite una alla volta su richiesta dell'utente. Classe scelta su raccomandazione, su richiesta dell'utente: materiale pubblicato da un ente universitario, non materiale del gruppo.
- Lettura integrale (46 pagine). Read non può aprire le pagine dei PDF perché manca `pdftoppm`: il testo è stato estratto con `pdftotext` pagina per pagina, in una cartella temporanea fuori dal vault.
- `wiki-search.cmd` non parte da Git Bash per lo spazio nel percorso del vault; eseguito tramite un file batch temporaneo che entra nella radice del vault e chiama il wrapper. L'indice QMD risulta aggiornato 60 giorni fa, quindi i risultati sono stati controllati anche con ricerca testuale.
- Create:
  - `ai-for-healthcare-systems-khuntia-2024`: scheda della serie con struttura dei quattro corsi, note sulla numerazione incoerente delle intestazioni e schema di citazione (Khuntia, 2024a–n, lettere in ordine di modulo);
  - `ai-health-c1m1-khuntia-2024`: definizioni, storia in tre periodi, applicazioni, limiti della fonte (nessun riferimento bibliografico, tono promozionale, cronologia imprecisa su Logic Theorist, Fifth Generation e inverno dell'IA, segnalata come [da verificare]);
  - `concetti/ia-machine-learning-deep-learning`: gerarchia IA ⊃ ML ⊃ DL, componenti, breve storia; da ampliare con i moduli sugli algoritmi.
- Su ELIZA nessuna contraddizione con `10-10-giornata-nazionale-psicologia-ia-quo-vadis`.
- `index.md`: le tre pagine nel dominio 4, conteggio da 43 a 46.

## [2026-10-27] ingest | ai-health-c1m2-khuntia-2024
- Fonte `BackgroundMaterials_AI-Health_C1M2_JK_Oct30_2024_V12.3 (1).pdf`, classe `scientifica` (seconda dispensa della serie *AI for Healthcare Systems*), letta per intero (33 pagine).
- Creata `ai-health-c1m2-khuntia-2024`: storia della sanità e del sistema statunitense, triade paziente-erogatore-pagatore e ciclo dei pagamenti, quattro leve di ottimizzazione, confronto tra modello di mercato e medicina sociale, sfide (accesso e costi, qualità ed equità, salute della popolazione, sfide istituzionali), ruolo del digitale, passaggio dalla digitalizzazione «non intelligente» al paradigma guidato dai dati. Segnalati il quadro centrato sugli Stati Uniti e l'errore «Federal Drug Administration».
- Aggiornate:
  - `concetti/algorithmic-bias-and-digital-inequalities`: divergenza di enfasi. Khuntia (2024b) presenta il digitale soprattutto come leva di equità e cita il divario digitale come rischio futuro; Erdemir e Sumbas (2026) ne sottolineano l'effetto di amplificazione delle disuguaglianze senza governance;
  - `ai-for-healthcare-systems-khuntia-2024`: link e voce APA del modulo.
- `index.md`: riga nel dominio 4, conteggio da 46 a 47.

## [2026-10-27] ingest | ai-health-c1m3-khuntia-2024
- Fonte `BackgroundMaterials_AI-Health_C1M3_JK_Nov2_2024_V1.2 (1).pdf`, classe `scientifica` (terza dispensa della serie *AI for Healthcare Systems*), letta per intero (26 pagine).
- Create:
  - `ai-health-c1m3-khuntia-2024`: capacità operative, adattive e innovative; capacità dinamiche (sensing, seizing, transforming); casi di fallimento organizzativo; IA per coinvolgimento dei pazienti, operazioni e CDS. L'origine teorica della triade (Teece) non è citata nella fonte ed è segnata [da verificare], così come i casi di fallimento, solo nominati;
  - `concetti/capacita-dinamiche-sistemi-sanitari`: la griglia applicata all'adozione dell'IA in un servizio.
- Aggiornate:
  - `concetti/ai-clinical-decision-support`: nuova sottosezione sulle tre funzioni del CDS secondo Khuntia (2024c), con la nota che il materiale non porta dati e va letto alla luce dell'eterogeneità documentata da Huynh et al. (2026);
  - `ai-for-healthcare-systems-khuntia-2024`: link, voce APA, relazione.
- Divergenze segnalate nella pagina del modulo:
  - Khuntia (2024c) dà per scontato che le interazioni personalizzate con l'IA generino fiducia e senso di essere compresi; Herbener e Damholdt (2025, `genuineness-gap`) sostengono il contrario per la psicoterapia;
  - la riduzione degli errori diagnostici grazie al CDS è affermata senza dati, mentre Huynh et al. (2026) trovano un'accuratezza eterogenea.
- `index.md`: concetto e riga nel dominio 4, conteggio da 47 a 49.

## [2026-10-27] ingest | ai-health-c1m4-khuntia-2024
- Fonte `BackgroundMaterials_AI-Health_C1M4_JK_Nov14_2024_V1.2 (1).pdf`, classe `scientifica` (quarta dispensa della serie *AI for Healthcare Systems*, chiude il corso 1), letta per intero (27 pagine).
- Creata `ai-health-c1m4-khuntia-2024`: sette grandi sfide; parallelo tra apprendimento clinico (strutturato ed esperienziale) e dell'IA (dati etichettati e non etichettati); dati su costi e accesso; soluzioni con esempi di prodotti per costi, accesso, cronicità, pandemie e ricerca.
- Segnalati come [da verificare]: due dati incoerenti (10,9% di non assicurati negli USA pari a «quasi 30 milioni»; oltre 10 milioni di morti annue sotto i cinque anni per mancanza di accesso), prodotti presentati come attivi ma dismessi prima della data del materiale (IBM Watson for Drug Discovery, Babylon Health), il dato di Insilico Medicine. Segnalato un paragrafo duplicato dal modulo precedente.
- Aggiornate:
  - `concetti/ia-machine-learning-deep-learning`: nuova sottosezione sull'analogia tra apprendimento clinico e apprendimento supervisionato o non supervisionato, con i suoi limiti;
  - `ai-for-healthcare-systems-khuntia-2024`: link e voce APA. Il corso 1 è completo.
- `index.md`: riga nel dominio 4, conteggio da 49 a 50.

## [2026-10-27] ingest | ai-health-c2m1-khuntia-2024
- Fonte `BackgroundMaterials_AI-Health_C2M1_JK_Dec17_2024_V1.0 (2).pdf`, classe `scientifica` (quinta dispensa della serie *AI for Healthcare Systems*, apre il corso 2), letta per intero (25 pagine).
- Create:
  - `ai-health-c2m1-khuntia-2024`: framework DIAD; esempi di IA, ML e LLM nella decisione clinica; data mining nei tre stadi; visualizzazione, tempo reale, ETL e strumenti;
  - `concetti/diad-framework`: i quattro stadi, il legame con la «digitalizzazione non intelligente» di C1M2, rischi e limiti. La parentela con la gerarchia DIKW non è dichiarata dalla fonte [da verificare].
- Aggiornate:
  - `concetti/ai-clinical-decision-support`: contraddizione esplicita. Khuntia (2024e) attribuisce agli LLM la capacità di proporre regimi chemioterapici personalizzati e sicuri, Chen et al. (2025) documentano bias, omissioni o allucinazioni nel 41,7% degli studi oncologici;
  - `ai-health-c1m2-khuntia-2024`: link a `diad-framework`;
  - `ai-for-healthcare-systems-khuntia-2024`: link, voce APA, relazione.
- `index.md`: concetto e riga nel dominio 4, conteggio da 50 a 52.

## [2026-10-27] ingest | ai-health-c2m2-khuntia-2024
- Fonte `BackgroundMaterials_AI-Health_C2M2_JK_Dec17_2024_V1.0 (4).pdf`, classe `scientifica` (sesta dispensa della serie *AI for Healthcare Systems*), letta per intero (16 pagine).
- Creata `ai-health-c2m2-khuntia-2024`: l'analisi come fondamento; il mito dell'IA come soluzione rapida con le quattro condizioni di successo (dati pronti, problema definito, collaborazione, monitoraggio); definizione, usi, ciclo di vita ed elementi del modello analitico. Segnalato il refuso «investimento di breve termine», che rovescia il senso della frase.
- Aggiornate:
  - `clinical-prediction-model-evaluation`: sottosezione sul ciclo di vita del modello nei materiali didattici. Concorda con la valutazione continua di TRIPOD+AI, ma usa solo metriche di classificazione, senza calibrazione né utilità clinica;
  - `concetti/capacita-dinamiche-sistemi-sanitari`: le quattro condizioni contro il mito della soluzione rapida;
  - `concetti/diad-framework`: lo stadio dell'analisi;
  - `ai-for-healthcare-systems-khuntia-2024`: link e voce APA.
- Non create nuove pagine concetto: i temi del modulo erano già coperti da pagine esistenti.
- `index.md`: riga nel dominio 4, conteggio da 52 a 53.

## [2026-10-27] ingest | ai-health-c2m3-khuntia-2024
- Fonte `BackgroundMaterials_AI-Health_C2M3_JK_Dec18_2024_V1.0 (1).pdf`, classe `scientifica` (settima dispensa della serie *AI for Healthcare Systems*), letta per intero (22 pagine).
- Create:
  - `ai-health-c2m3-khuntia-2024`: panoramica delle famiglie di algoritmi; regressione lineare e logistica con le guide in 10 e 11 passi; esempi tra cui lo screening della depressione con la logistica;
  - `concetti/algoritmi-ml-sanita`: mappa delle famiglie di algoritmi con tre correzioni di metodo; da completare con C2M4 e il corso 3.
- Errori di metodo segnalati nella fonte:
  - regressione lineare proposta per un esito binario (riammissione);
  - bilanciamento delle classi e pulizia prima della divisione train/test, con rischio di *data leakage*, in contrasto con Jacobs et al. (2026);
  - divisione singola 80/20 e accuratezza come prima metrica, in contrasto con Jacobs et al. (2026);
  - nessuna calibrazione per un modello probabilistico, in contrasto con TRIPOD+AI.
  - IBM Watson Health presentato come attivo [da verificare].
- Aggiornate:
  - `concetti/mccv-and-statistical-validation-clinical-ml`: nuova sottosezione sull'errore ricorrente nelle guide didattiche;
  - `ai-for-healthcare-systems-khuntia-2024`: link, voce APA, relazione.
- `index.md`: concetto e riga nel dominio 4, conteggio da 53 a 55.

## [2026-10-27] ingest | ai-health-c2m4-khuntia-2024
- Fonte `BackgroundMaterials_AI-Health_C2M4_JK_Dec18_2024_V1.0 (1).pdf`, classe `scientifica` (ottava dispensa della serie *AI for Healthcare Systems*, chiude il corso 2), letta per intero (63 pagine, in tre blocchi).
- Creata `ai-health-c2m4-khuntia-2024`: alberi decisionali, random forest, gradient boosting con varianti e iperparametri, reti neurali (CNN, RNN e varianti, ibridi, transformer, GAN, autoencoder, CapsNet, SNN, GNN, neural ODE), guide operative ed esempi.
- Errori e limiti segnalati:
  - nell'albero sul diabete la soglia diagnostica di 126 mg/dL è usata come «rischio alto» [da verificare];
  - alberi scritti a mano presentati come modelli appresi;
  - SMOTE di nuovo prima della divisione train/test;
  - probabilità e importanze delle variabili inventate a scopo illustrativo;
  - probabilità di successo definita «regressione»;
  - superiorità del gradient boosting e delle CNN affermata senza prove;
  - allerta del modello tradotta direttamente in terapia;
  - tabella comparativa dei boosting illeggibile nel PDF.
  Rilevati anche i miglioramenti rispetto ai moduli precedenti: calibrazione, audit dei bias, SHAP e LIME.
- Aggiornate:
  - `concetti/algoritmi-ml-sanita`: sezione su alberi, ensemble e reti neurali, con il compromesso tra flessibilità e leggibilità (la preferenza per modelli semplici e calibrati è segnata [da verificare]);
  - `concetti/reti-neurali-in-psicologia`: limite di generalizzazione tra popolazioni e apparecchiature, coerente con il divario tra validazione interna ed esterna già documentato;
  - `ai-for-healthcare-systems-khuntia-2024`: link e voce APA. Il corso 2 è completo.
- `index.md`: riga nel dominio 4, conteggio da 55 a 56.

## [2026-10-27] ingest | ai-health-c3m1-khuntia-2024
- Fonte `BackgroundMaterials_AI-Health_C3M1_JK_Dec28_2024_V1.0 (1) (1).pdf`, classe `scientifica` (nona dispensa della serie *AI for Healthcare Systems*, apre il corso 3), letta per intero (26 pagine).
- Creata `ai-health-c3m1-khuntia-2024`: passaggio ai sistemi che apprendono e ostacoli all'adozione; quattro paradigmi con le domande critiche del modulo; classificazione e regressione (lineare, logistica, lasso, «multivariata», polinomiale); sottoadattamento e sovradattamento.
- Segnalati:
  - una frase residua da assistente conversazionale a pagina 19, indizio di testo generato con IA e non revisionato;
  - «multivariata» usato per «multipla» [da verificare];
  - di nuovo la riammissione, esito binario, trattata con la regressione;
  - semplificazioni: classificazione uguale a diagnosi e regressione uguale a prognosi, rinforzo «interpretabile»;
  - la richiesta di classi bilanciate, confrontata con Jacobs et al. (2026).
- Aggiornate:
  - `concetti/ia-machine-learning-deep-learning`: sezioni sui paradigmi di apprendimento e sul sovradattamento; nota sui materiali probabilmente generati con IA;
  - `concetti/algoritmi-ml-sanita`: regressione lasso e polinomiale;
  - `ai-for-healthcare-systems-khuntia-2024`: link, voce APA e nota sulla traccia di generazione automatica;
  - `index.md`: descrizione aggiornata di `ia-machine-learning-deep-learning`.
- `index.md`: riga nel dominio 4, conteggio da 56 a 57.

## [2026-10-27] ingest | ai-health-c3m2-khuntia-2024
- Fonte `BackgroundMaterials_AI-Health_C3M2_JK_Dec28_2024_V1.0 pdf  (1).pdf`, classe `scientifica` (decima dispensa della serie *AI for Healthcare Systems*), letta per intero (37 pagine). È il vero C3M2: il file omonimo del 22 dicembre è stato rinominato C3M3 dall'utente.
- Creata `ai-health-c3m2-khuntia-2024`: non supervisionato (K-means, DBSCAN, PCA, ICA, Apriori, FP-Growth, z-score, Isolation Forest), k-NN, semi-supervisionato (self-training, co-training, grafi, VAE e GAN), apprendimento per rinforzo (model-free e model-based, scenari su insulina, ventilazione, radioterapia) con le sfide etiche.
- Segnalati:
  - regole di associazione presentate come base per raccomandare farmaci, senza distinguere tra associazione e causalità;
  - applicazioni dell'apprendimento per rinforzo senza fonti né distinzione tra simulazione e uso clinico [da verificare];
  - range «normale» della frequenza cardiaca a 55-85 bpm [da verificare];
  - k-NN definito prima interpretabile e poi no;
  - intestazione «Module 1».
- Aggiornate:
  - `concetti/algoritmi-ml-sanita`: sezione su tecniche non supervisionate, k-NN, semi-supervisionate e per rinforzo, con l'avvertenza su associazione e causalità;
  - `ai-for-healthcare-systems-khuntia-2024`: link e voce APA.
- `index.md`: riga nel dominio 4, conteggio da 57 a 58.

## [2026-10-27] ingest | ai-health-c3m3-khuntia-2024
- Fonte `BackgroundMaterials_AI-Health_C3M3_JK_Dec22_2024_V1.0 (1).pdf`, classe `scientifica` (undicesima dispensa della serie *AI for Healthcare Systems*), letta per intero (44 pagine, in due blocchi). Il file era nominato C3M2 per errore ed è stato rinominato dall'utente.
- Create:
  - `ai-health-c3m3-khuntia-2024`: quadro *Health AI Landscape* (dati con gestione, ingegneria e governance; analisi; algoritmi; modelli descrittivi, diagnostici, predittivi, prescrittivi e cognitivi; agenti; processi organizzativi; vincoli); approfondimento su modelli descrittivi e diagnostici;
  - `concetti/health-ai-landscape`: la catena come lista di controllo per valutare uno strumento.
- Segnalati:
  - seconda frase residua da assistente conversazionale («Let me know if further elaboration is required!»);
  - incoerenza interna su associazione e causalità, e l'IA che «valida» legami causali senza metodi;
  - l'esempio dei social media per l'ideazione suicidaria presentato senza limiti;
  - IBM Watson citato come modello di riferimento [da verificare].
- Aggiornate:
  - `causal-discovery-psychosocial-targets`: nuova sottosezione sul contrasto con i materiali didattici (Khuntia, 2024j, 2024k) e sul caso della DUP come esempio di associazione senza effetto causale diretto (Mok, Cheng, & Chu, 2025);
  - `concetti/diad-framework`: estensione al Health AI Landscape;
  - `ai-for-healthcare-systems-khuntia-2024`: link, voce APA, nota sulle tracce di generazione automatica, relazione.
- `index.md`: concetto e riga nel dominio 4, conteggio da 58 a 60.

## [2026-10-28] ingest | ai-health-c3m4-khuntia-2024
- Fonte `BackgroundMaterials_AI-Health_C3M4_JK_Dec22_2024_V1.0 pgd (1).pdf`, classe `scientifica` (dodicesima dispensa della serie *AI for Healthcare Systems*, chiude il corso 3), letta per intero (52 pagine, in due blocchi).
- Creata `ai-health-c3m4-khuntia-2024`: modelli predittivi, prescrittivi e cognitivi; confronto tra i cinque modelli; processo di sviluppo in otto fasi; dieci sfide di implementazione con le contromisure.
- Segnalati:
  - la supervisione umana elencata come limite dei modelli predittivi, in contrasto con AI Act art. 14, GDPR art. 22 e indicazioni OPPV;
  - prescrizioni ad alto rischio senza discussione dell'affidamento eccessivo;
  - chatbot «programmati per l'empatia», da confrontare con `genuineness-gap`;
  - calibrazione ancora assente, anche se ora l'accuratezza è detta fuorviante con classi sbilanciate;
  - dato sull'80% di dati non strutturati senza fonte [da verificare];
  - tabella impaginata male e illustrazioni duplicate.
- Aggiornate:
  - `concetti/health-ai-landscape`: sezione su fasi di sviluppo, sfide, contromisure e supervisione umana;
  - `concetti/human-in-the-loop`: impostazione opposta nei materiali didattici;
  - `concetti/algoritmi-ml-sanita`: la preferenza per modelli interpretabili nelle applicazioni ad alto rischio, segnata [da verificare] nell'ingestione di C2M4, ora è attribuita a Khuntia (2024l);
  - `ai-for-healthcare-systems-khuntia-2024`: link e voce APA. Il corso 3 è completo.
- `index.md`: riga nel dominio 4, conteggio da 60 a 61.

## [2026-10-28] ingest | ai-health-c4m1-khuntia-2024
- Fonte `BackgroundMaterials_AI-Health_C4M1_JK_Dec29_2024_V1.0 (1).pdf`, classe `scientifica` (tredicesima dispensa della serie *AI for Healthcare Systems*, apre il corso 4), letta per intero (36 pagine, in due blocchi).
- Create:
  - `ai-health-c4m1-khuntia-2024`: modelli per condizione clinica, compresa la salute mentale; passaggio dai modelli agli agenti e i tre problemi che risolverebbero; RAG e agenti; tassonomia degli agenti; esempi di prodotti;
  - `concetti/agenti-ia-sanita`: agente contro modello e RAG, tassonomia, rischi dell'autonomia. La derivazione della scala di intelligenza dai manuali di IA è segnata [da verificare].
- Contraddizioni e limiti segnalati:
  - gli LLM detti «spesso superiori ai medici», contro la meta-analisi di Shan et al. (2025);
  - Woebot descritto come agente NLP, mentre Hua et al. (2025) classificano il Woebot originario tra i sistemi a regole;
  - circa 16 nomi di prodotti non verificabili, introdotti da una frase in stile chatbot, possibili invenzioni del modello [da verificare];
  - Babylon Health e IBM Watson for Oncology presentati come attivi [da verificare];
  - azioni cliniche automatiche (insulina, farmaci, terapie d'emergenza) senza discussione della supervisione;
  - salute mentale senza cautele su crisi e validazione.
- Aggiornate:
  - `concetti/diagnostic-accuracy-gap-llm-vs-physicians`: sottosezione sulla divergenza;
  - `concetti/rag-in-psicoterapia`: distinzione tra RAG e agenti; `tipo_fonte` portato a `[evento, scientifica]`, aggiunte la sezione `## Riferimenti Bibliografici` (solo la fonte scientifica) e la fonte nella riga «Fonti»;
  - `concetti/agent-harness-architecture`, `concetti/health-ai-landscape`: link al nuovo concetto;
  - `ai-for-healthcare-systems-khuntia-2024`: link, voce APA, nota sui prodotti non verificabili.
- `index.md`: concetto e riga nel dominio 4, conteggio da 61 a 63.

## [2026-10-28] ingest | ai-health-c4m2-khuntia-2024
- Fonte `BackgroundMaterials_AI-Health_C4M2_JK_Dec29_2024_V1.0 (1).pdf`, classe `scientifica` (quattordicesima e ultima dispensa della serie *AI for Healthcare Systems*), letta per intero (27 pagine).
- Create:
  - `ai-health-c4m2-khuntia-2024`: sistemi multi-agente e quindici applicazioni, compresa la salute mentale; tre ondate dell'IA (modelli, generativa, agentica); otto questioni di progettazione; Value-Sensitive Design in sette componenti;
  - `concetti/value-sensitive-design-ia-sanitaria`: le componenti come griglia di valutazione. La letteratura di origine del VSD non è citata dalla fonte [da verificare].
- Segnalati:
  - incoerenza sull'autonomia: IA agentica «con intervento umano minimo» ma decisione finale al clinico;
  - IA generativa che «crea piani di trattamento»;
  - chatbot come «terapeuti virtuali» e agente antisuicidio che avvisa i familiari, senza cautele;
  - affermazioni da verificare: «diritto alla spiegazione» nel GDPR, blockchain alla Mayo Clinic, Aarogya Setu come IA, programma di precertificazione FDA attivo, problema dei pulsossimetri risolto;
  - acronimo «DCDCOP» [da verificare].
- Aggiornate:
  - `concetti/agenti-ia-sanita`: sistemi multi-agente e terza ondata;
  - `concetti/human-in-the-loop`: oscillazione dell'ultimo modulo sull'autonomia;
  - `compound-opacity-in-multi-agent-systems`, `embedded-ethics-interface`: link ai nuovi concetti. Le due pagine sono in CRLF: un primo `sed` le aveva convertite in LF, poi i fine riga CRLF originali sono stati ripristinati;
  - `ai-for-healthcare-systems-khuntia-2024`: link, voce APA e nuova sezione «Valutazione complessiva» con usi utili e problemi ricorrenti della serie.
- `index.md`: concetto e riga nel dominio 6 («Etica, Governance e Regolazione»), perché il modulo tratta progettazione ed etica; conteggio da 43 a 45. Gli altri 13 moduli, la scheda della serie e gli altri 6 concetti sono nel dominio 4.
- Chiusura della serie: 14 dispense acquisite, 15 pagine di fonte (14 moduli e la scheda della serie), 7 concetti nuovi, 14 pagine esistenti aggiornate. Verifica finale con script: 0 wikilink rotti nelle pagine create o toccate, 0 link dell'indice verso file inesistenti, conteggi del sommario coerenti con le voci (dominio 4: 63; dominio 6: 45), fine riga coerenti in tutti i file modificati.
- Nota per la pubblicazione: le pagine della serie non sono ancora in `quartz/content/` e la riga 4 del sommario pubblico non è aggiornata; servirà `/publish`.

## [2026-10-28] lint | fix-grafici-mermaid
- Problema: sul sito pubblicato nessun grafico Mermaid veniva disegnato. Errore in console: `Unsupported color format: "hsl(calc(258 - 3), ...)"`.
- Causa: il plugin `@quartz-themes/core` (tema Obsidian) definisce `--secondary` e `--tertiary` con `hsl(calc(...))`. Lo script Mermaid di Quartz passa queste variabili come testo a Mermaid, che non interpreta `calc()` e si interrompe prima di disegnare i grafici. Il problema riguardava tutte le pagine con grafici, in tema chiaro e scuro.
- Correzione in `quartz/quartz/styles/custom.scss`: `--secondary` e `--tertiary` fissati con gli stessi colori già calcolati dal browser, per tema chiaro e scuro. L'aspetto del sito non cambia.
- `sintesi/ai-generativa-in-psicoterapia` (in `wiki/` e in `quartz/content/`): tolto un `end` in più nel secondo grafico, che chiudeva un `subgraph` inesistente e causava un errore di sintassi.
- Controllati gli altri blocchi Mermaid della wiki: nessun altro `end` in eccesso (quelli in `jml-1001` e `sociotechnical-safety-in-clinical-ai` chiudono correttamente blocchi `loop`/`alt`).
- Build locale riuscita. Le modifiche vanno ancora pubblicate.

## [2026-10-29] ingest | psychology-matters-ai-age
- Fonte `psychology-matters-ai-age.pdf`, classe `scientifica` (compendio istituzionale APA di articoli del *Monitor on Psychology*, gennaio–agosto 2026, chiuso nel settembre 2026), letta per intero (32 pagine; 3 pagine solo immagini, 2 pagine pubblicitarie escluse dal riassunto). Rendering PDF non disponibile (manca `pdftoppm`): testo estratto con `pypdf` per intervalli di pagine; gli abbinamenti numero-etichetta dei due riquadri di sondaggio (pp. 16 e 23) sono stati verificati sulle coordinate del testo, perché l'ordine di estrazione era fuorviante.
- Citazione: articoli firmati citati per autore (Evans, 2026; Palmer, 2026; Stringer, 2026; Abrams, 2026a, 2026b); schede non firmate citate come APA (2026). Volume e URL non riportati nel compendio [da verificare]. Gli studi citati dagli articoli sono riportati come fonti secondarie («citati in»).
- Creata:
  - `apa-2026-why-psychology-matters-ai-age`: scheda della fonte (sviluppo dell'IA e ruoli degli psicologi, sensing e Therabot, Practitioner Pulse 2025, Chatbots and Mental Health Survey 2026, sei temi da affrontare con i pazienti, guida «gli output dell'IA sono input, non conclusioni», Work in America 2026, offloading e deskilling).
- Aggiornate:
  - `concetti/cognitive-offloading-e-diagnostic-deskilling`: sezione sulle evidenze empiriche (Lee et al., Melumad et al., Gerlich, Lu et al., Budzyń et al., esperti e novizi, analisi dei compiti);
  - `concetti/automation-bias-clinical-reasoning`: lo studio sui gastroenterologi citato alla Giornata Nazionale della Psicologia, prima `[da verificare]`, è ricondotto a Budzyń et al. (2025) come fonte secondaria; nuova sezione sulla sequenza del ragionamento con note e sintesi dell'IA;
  - `concetti/gestione-clinica-paziente-ia`: dati del sondaggio APA, sei temi APA, domanda di intake; `tipo_fonte` portato a `[interna, scientifica]`, aggiunta la sezione `## Riferimenti Bibliografici`; la lacuna di linee guida segnalata in riunione è ora riletta alla luce dei materiali APA;
  - `concetti/digital-therapeutics-ai`: engagement delle DTx, risultati di Therabot, regolazione FDA;
  - `concetti/fenotipizzazione-computazionale`: LLM come sintesi dei dati passivi e uso condiviso con il paziente, discriminazione, progettazione, biotipi;
  - `cognitive-debt-in-generative-ai`: stato di preprint di Kosmyna et al. e contrappeso dell'uso strutturato;
  - `concetti/artificial-intelligence-replacement-dysfunction`: correzione del dato del 77% e sezione sui sondaggi sul timore di obsolescenza;
  - `sintesi/ai-in-psicoterapia-2023-2026`: nota di confronto con i dati del compendio;
  - `apa-artificial-intelligence-ebooklet`, `apa-2026-guida-consigli-ia`: link alla nuova scheda.
- Contraddizioni e divergenze segnalate:
  - il 77% del Chatbots and Mental Health Survey 2026 riguarda gli psicologi i cui pazienti hanno parlato dell'uso dell'IA, non i pazienti che la usano: corretto in `artificial-intelligence-replacement-dysfunction`; in `sintesi/ai-in-psicoterapia-2023-2026` la formulazione «uso regolare per supporto emotivo» è più forte della fonte;
  - il 35% di «terapeuta supplementare» e il 13% di relazioni parasociali di `sintesi/ai-in-psicoterapia-2023-2026` non compaiono nel compendio, che riporta invece un 33% di uso come supporto alla terapia [da verificare];
  - Therabot: il compendio parla di 8 settimane d'uso, `relational-engagement-paradox-genai` di un intervento di 4 settimane [da verificare sull'originale].
- Non risolto: `concetti/fenotipizzazione-computazionale` non ha il campo `source_papers`; non è stato aggiunto per non registrarvi una sola delle fonti della pagina.
- `index.md`: riga nel dominio 5, sottotema «Processi terapeutici, CBT e pratica clinica aumentata», scelto perché la maggior parte del compendio riguarda la pratica clinica; totale del dominio da 177 a 178. Il conteggio del sottotema era errato già prima (68, contro 78 voci effettive): portato a 79, ora coerente con il totale del dominio.
- Verifica con script: 0 wikilink rotti nelle pagine create o toccate, 0 link dell'indice verso file inesistenti, nessun wikilink a verbali interni nella nuova pagina, fine riga coerenti in tutti i file modificati.

## [2026-11-06] ingest | 10-23-riunione-onboarding-piattaforma-clinica
- Fonte `10-23 Demo commerciale_ software gestionale _Eva_ per terapeuti-transcript.txt`, classe `interna`, come il verbale del 16 ottobre. Letta per intero. Omessi il numero di telefono e l'indirizzo email dettati durante l'incontro.
- Creata: `10-23-riunione-onboarding-piattaforma-clinica`, con «riunione» nel nome perché `/publish` escluda il file. `tipo_fonte: [interna, scientifica]` per il confronto con la guida OPPV, l'unica fonte citata in APA.
- Aggiornata: `10-16-riunione-demo-piattaforma-pilota` (onboarding segnato come svolto, link).
- Punti segnalati: «Eva» nel titolo del file è verosimilmente un errore, perché Eva è una rappresentante del fornitore e «inside of Eva» sembra «instead of Eva»; il nome del prodotto resta da verificare. Il comportamento dell'assistente in assenza di informazioni diverge tra dimostrazione e prova di Matilde.
- Controllo sul PDF della guida OPPV: il modello di consenso ammette registrazione e trascrizione con consenso specifico e prevede una trascrizione anonimizzata, mentre il vademecum vieta registrazione e bot nelle sedute su Zoom e Teams. Lo schema di `configurazione-sicurezza-piattaforme-ia-clinica` è più assoluto della guida: non modificato, da rivedere.

## [2026-11-06] ingest | 10-23-riunione-progettazione-corso-ia-clinici
- Fonte `10-23 Riunione_ Progettazione corso AI per clinici, struttura moduli, target, etica e accreditamento-transcript.txt`, classe `interna`. Letta per intero. Parlanti non indicati nel transcript.
- Creata: `10-23-riunione-progettazione-corso-ia-clinici`.
- Aggiornate:
  - `progetto-corso-ia-clinici`: sezione «Aggiornamenti dopo la bozza v0.1» e riga sul monte ore. Le sequenze da 180 minuti non sono state ricalibrate;
  - `concetti/microprogettazione-formativa-ia`: scelte successive del gruppo su validazione, debriefing e on demand;
  - `supervisione-clinica-ai`: impressione non empirica sull'uso dell'IA come supervisione informale, citata in testo semplice; aggiunta la classe `interna`;
  - `10-02-riunione-corso-ai-terapeuti-software`: monte ore superato e link.
- Divergenze segnalate: «15 marzo» indicato come venerdì, ma nel 2027 è un lunedì; monte ore passato da circa 15 a 24 ore; focus group abbandonato; formato passato a online settimanale. I compensi sono riportati solo nel verbale, che non è pubblicato, e senza cifre perché il transcript non ne contiene.

## [2026-11-06] ingest | 10-28-riunione-riparto-moduli-corso-ia
- Fonte `10-28 Riunione di lavoro_ Progettazione corso di formazione sull'IA nella pratica clinica CBT-transcript.txt`, classe `interna`. Letta per intero. Omesse le conversazioni personali non pertinenti.
- Creata: `10-28-riunione-riparto-moduli-corso-ia`.
- Aggiornate: `progetto-corso-ia-clinici` (riparto, messaggio, prova dei Moduli 1 e 2), `10-02-riunione-corso-ai-terapeuti-software` e `10-16-riunione-demo-piattaforma-pilota` (link).
- Non risolto: il riparto dei moduli è 2, 5, 6 e 1, 3, 4, ma il transcript non permette di attribuire con certezza i gruppi ad Andrea e Matilde.
- `index.md`: tre righe nella Sezione 7, sottosezione «Riunioni del gruppo»; conteggio da 17 a 20. `quartz/content/` non è stata toccata: le modifiche a `concetti/microprogettazione-formativa-ia` e `supervisione-clinica-ai` richiedono `/publish`.
- Problemi rilevati e non corretti: `progetto-corso-ia-clinici` non è in `index.md` né era nel registro, ha wikilink ai verbali in `## Relazioni` e il suo nome non è escluso da `/publish`; l'indice di `wiki-search` restituisce nomi di file superati; `./wiki-search.cmd` lanciato dalla shell Bash fallisce per lo spazio nel percorso del vault, quindi la ricerca è stata eseguita chiamando direttamente `.qmd/scripts/wiki-search.ps1`.

## [2026-11-10] ingest | 11-06-riunione-therapy-support-roadmap-greta
- Fonte `11-06 Discussione di gruppo_ Therapy Support e roadmap di Greta 2027-transcript.txt`, classe `interna`. Letta per intero (1.030 righe). Parlanti non indicati nel transcript, attribuiti dal contesto (Andrea, Matilde, Erica, Gabriele). Omesse le conversazioni personali finali.
- Creata: `11-06-riunione-therapy-support-roadmap-greta` (con «riunione» nel nome per l'esclusione da `/publish`):
  - conferma del nome del prodotto **Therapy Support** e del ruolo di Eva come promoter commerciale;
  - esito delle prove pratiche: analisi di seduta singola (separazione automatica dei parlanti sull'audio, ABC con segnalazione delle ipotesi quando un punto non è esplorato, etichettatura colorata sul transcript, scheda ACCS e mappa dei modi Schema Therapy), scheda aggregata «informazioni sulla terapia» con concettualizzazione stile Beck e assistente conversazionale contestualizzato sul paziente (giudicato la funzione più utile);
  - valutazione del gruppo: interfaccia dispersiva, etichettatura granulare utile per la ricerca ma sovradimensionata per il clinico, personalizzazione dipendente dal fornitore, costi (circa 99 €/mese fino a 80 sedute, 140 €/mese senza limiti) non giustificati per il singolo professionista; decisione di non adottare la piattaforma;
  - privacy e infrastruttura: distinzione tra disattivazione del training nei piani Pro individuali e *zero data retention* nei contratti Business/Enterprise (attivato da Studi Cognitivi), prospettiva di modelli open-weight in locale e architettura agnostica rispetto al singolo LLM;
  - roadmap di Greta per il 2027: completamento del multi-tenant (inTherapy, privati, scuola) e dell'help desk automatizzato con IA; obiettivo 2027 di integrare registrazioni e transcript con codifica strutturata per ridurre il rumore di fondo, doppio flusso di estrazione (clinica vs. ricerca) e ipotesi di orchestratore multi-agente; esercizio di progettazione del «cruscotto ideale» per la riunione del 4 dicembre 2026.
- Aggiornate: `10-02-riunione-corso-ai-terapeuti-software`, `10-16-riunione-demo-piattaforma-pilota`, `10-23-riunione-onboarding-piattaforma-clinica`, `10-28-riunione-riparto-moduli-corso-ia` (azioni segnate come svolte, conferma del nome Therapy Support, nota sulla conservazione 24/48 ore, link).

## [2026-11-10] ingest | 11-10-riunione-progettazione-corso-modulo-1
- Fonte `11-10 Riunione_ Progettazione corso sull'uso dell'IA in ambito clinico-transcript.txt`, classe `interna`. Letta per intero (772 righe). Omesse le conversazioni iniziali e l'indirizzo email dettato durante l'incontro.
- Creata: `11-10-riunione-progettazione-corso-modulo-1`:
  - definizione dello standard in 4 parti per ciascun modulo (organizzazione dei contenuti/guida docente, scaletta, slide con lo stile visivo di Matilde, schede esercitazioni e capitolo del manuale riscritto per singolo modulo) e condivisione nella cartella Google Drive «master»;
  - revisione della sequenza da 4 ore del Modulo 1: patto d'aula con spiegazione di anonimizzazione e addestramento sui piani gratuiti, prova a freddo, teoria con dimostrazione dal vivo («interrogami» ed evitare prompt lunghi e rumorosi) e 5 minuti sulla scelta tra piani gratuiti e Pro (ChatGPT, Claude, Gemini) e Chatbot Arena, Esercitazione 1A con R.O.C.C.O., 3 iterazioni e 2 destinatari più debriefing esteso, slide visiva a colori sui 5 tipi di problema dell'output, Esercitazione 1B in due parti (caccia agli errori su risposta compiacente ed errata sull'insonnia + verifica dal vivo di 3 DOI), chiusura su costi/benefici della verifica e impatto ambientale dell'IA;
  - accordo per unificare alle 12:00 di venerdì 13 novembre il colloquio di verifica con Nicola Sporek (Therapy Support) e fissazione della prossima revisione dei materiali per venerdì 27 novembre 2026 alle 10:00.
- Aggiornate:
  - `progetto-corso-ia-clinici`: aggiornata la tabella post-bozza v0.1 e la sezione sul Modulo 1 con il pacchetto standard e le scelte del 10 novembre;
  - `modello-rocco`: i cinque campi dell'acronimo (Ruolo, Obiettivo, Contesto, Criteri, Formato/Output) sono ora attestati direttamente nelle slide e nelle schede del Modulo 1 discusse dal gruppo, superando la dipendenza circolare dal solo manuale; resta `[da verificare]` l'efficacia empirica della griglia;
  - `concetti/microprogettazione-formativa-ia`: aggiunta la standardizzazione del pacchetto modulo in quattro materiali;
  - `10-23-riunione-onboarding-piattaforma-clinica`, `10-28-riunione-riparto-moduli-corso-ia`: azioni e link aggiornati.
- `index.md`: aggiunte le due riunioni nella Sezione 7, sottosezione «Riunioni del gruppo» (conteggio della Sezione 7 da 21 a 23); completate le descrizioni di `modello-rocco` (prima troncata) e `concetti/microprogettazione-formativa-ia` (prima generica). `quartz/content/` non è stata modificata: gli aggiornamenti a `modello-rocco` e `concetti/microprogettazione-formativa-ia` richiedono `/publish`.

## [2026-12-01] ingest | 12-01-riunione-revisione-materiali-moduli-2-4-5
- Fonte `12-01 Riunione di lavoro_ Materiali didattici, esercitazioni e scadenze-transcript.txt`, classe `interna`. Letta per intero (642 righe). Parlanti attribuiti dal contesto (Andrea e Matilde; gli interventi di Matilde compaiono sotto più etichette). Omesse le conversazioni personali e sanitarie iniziali e finali.
- Creata: `12-01-riunione-revisione-materiali-moduli-2-4-5`:
  - Modulo 2: sei criteri di delegabilità (inferenza, rischio, reversibilità, destinatario, dati, verificabilità), esito a semaforo dell'Es. 2A con varianti che cambiano una condizione; da chiarire la colonna «operazione» (2A), la «previsione» (2B) e il punto 2 dell'albero decisionale;
  - Modulo 4: Es. 6 senza simulazione; Es. 7 con demo dei docenti in plenaria e triadi terapeuta/paziente/osservatore, griglia di autovalutazione del terapeuta, chiarimento che il rifiuto del paziente non va negoziato;
  - Modulo 5: simulate dal vivo dei docenti al posto dei casi scritti;
  - consegne tra moduli; controllo incrociato dei materiali entro il 9 dicembre 2026, poi via libera a Roberta per pubblicizzare il corso da gennaio.
- Aggiornate: `progetto-corso-ia-clinici` (righe «Lancio» e «Materiali», nuova riga «Consegne tra moduli», lacune dei Moduli 2, 4 e 5, `source_papers`); `11-10-riunione-progettazione-corso-modulo-1` (azioni e link); `11-06-riunione-therapy-support-roadmap-greta` (link).
- Divergenze segnalate: l'Es. 7 passa da video simulato a demo recitata e triadi; i criteri di delegabilità salgono da quattro (RAA 3 del Modulo 2) a sei. Il transcript accenna a una revisione già svolta del Modulo 1, verosimilmente il 27 novembre, senza fonte in `raw/` [da verificare].

## [2026-12-01] ingest | 12-01-riunione-coprogettazione-ia-didattica-cooperativa
- Fonte `12-01 Riunione di lavoro_ collaborazione sull’IA nella formazione psicoterapeutica-transcript.txt`, classe `interna`. Letta per intero (374 righe). Etichette dei parlanti in parte invertite nel transcript, attribuzione dal contesto. Omessi i datori di lavoro precedenti del referente tecnico della cooperativa.
- Creata: `12-01-riunione-coprogettazione-ia-didattica-cooperativa`: proposta della cooperativa in due filoni (alfabetizzazione di base sull'IA per i docenti; co-progettazione per ingegnerizzare gli esperimenti didattici), modello formativo della scuola (tre figure didattiche, syllabus standardizzato tra sedi, giornate di 8 ore metà frontali e metà esercitazione), sperimentazioni di Andrea (simulatore di pazienti su Google AI Studio giudicato caricaturale, idea di tutor RAG proattivo distinto da NotebookLM), stack tecnologico della cooperativa e strumenti della scuola.
- Aggiornata: `clinical-ai-simulation` (limite osservato dal gruppo sui pazienti simulati, citato in testo semplice come esperienza e non come dato; `source_papers`).
- Punti da verificare: nome della cooperativa («Refresh Academy» nel transcript); «ecodidatta», verosimilmente co-didatta; se il bot su Google AI Studio coincida con il Trainer Simulator.
- `index.md`: due righe nella Sezione 7, sottosezione «Riunioni del gruppo»; conteggio da 23 a 25. `quartz/content/` non è stata toccata: la modifica a `clinical-ai-simulation` richiede `/publish`. L'indice di ricerca QMD risulta aggiornato a 95 giorni fa.
