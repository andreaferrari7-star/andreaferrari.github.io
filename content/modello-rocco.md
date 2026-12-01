---
tags: [prompt-engineering, cbt, clinical-reasoning, coast-framework, llm4cbt]
tipo_fonte: [scientifica, interna]
source_papers: ["10-02 Riunione_ Corso AI per terapeuti e valutazione software-Summary.md", "11-10 Riunione_ Progettazione corso sull'uso dell'IA in ambito clinico-transcript.txt", "Ricerca Prompting LLM Clinico Sanitario.pdf", "Ricerca AI In Psicoterapia.docx"]
---

# Modello R.O.C.C.O.

## Definizione Operativa
- Griglia didattica per la stesura di prompt usata nel corso del gruppo: nel Modulo 1 i partecipanti partono da un prompt spontaneo, lo riscrivono esplicitando i cinque elementi dell'acronimo **R.O.C.C.O.** (**Ruolo, Obiettivo, Contesto, Criteri, Formato/Output**), iterano con almeno tre richieste successive e confrontano gli output adattandoli a due destinatari diversi (cfr. riunioni del gruppo del 2 ottobre e del 10 novembre 2026).
- Nella progettazione del Modulo 1 la griglia è presentata non come formula rigida o invito a scrivere prompt lunghissimi, ma come guida al ragionamento per osservare come cambia l'output aggiungendo ciascun elemento e selezionando solo il contesto rilevante senza introdurre «rumore» (cfr. riunione del gruppo del 10 novembre 2026).
- **Utilità CBT / Applicativa:** Euristica didattica pensata per aiutare il clinico a esplicitare le variabili contestuali e i criteri che altrimenti il modello decide da sé; l'efficacia empirica della griglia nel ridurre allucinazioni o errori clinici non è stata verificata [da verificare].

## Evidenze dalla Letteratura
- Il *Chain-of-Thought* non vincolato peggiora le prestazioni nell'86,3% dei 95 LLM valutati su 87 compiti con testi clinici reali (Wu et al., 2025). L'ipotesi che una griglia prescrittiva come R.O.C.C.O. contenga questo effetto non è stata verificata empiricamente [da verificare].
- Abdulnour et al. (2025) distinguono due modalità di collaborazione con l'IA: *Centauro*, in cui il clinico delega compiti definiti e a basso rischio e riserva a sé diagnosi e formulazione del caso, e *Cyborg*, in cui umano e IA lavorano in modo fuso su ogni compito, con un rischio clinico più alto. Gli autori segnalano anche il rischio di *deskilling* e *mis-skilling*. Una griglia che delimita il compito affidato all'IA, come R.O.C.C.O., è coerente con la modalità Centauro (cfr. [[human-in-the-reasoning]]).

## Riferimenti Bibliografici
- Abdulnour, R. E., Gin, B., & Boscardin, C. K. (2025). Educational strategies for clinical supervision of artificial intelligence use. *The New England Journal of Medicine*, *393*(8), 786–797. https://doi.org/10.1056/NEJMra2503232
- Wu, J., Xie, K., Gu, B., Krüger, N., Lin, K. J., & Yang, J. (2025). *Why chain of thought fails in clinical text understanding* (arXiv:2509.21933). arXiv. https://doi.org/10.48550/arXiv.2509.21933

## Relazioni
- Vedi anche: [[coast-framework-clinical-prompting]], [[LLM4CBT]], [[clinical-chain-of-thought-paradox]], [[stepwise-cot]], [[human-in-the-reasoning]]
