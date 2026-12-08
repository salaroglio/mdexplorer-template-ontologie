# CHANGELOG

## 3.0.0 — 2026-12-08
- ⚠️ incompatibile: il workflow è nella forma nuova (versione 4) e chiede MdExplorer 2026.12.06.14 o più nuovo. Il giro comincia avviando il workflow, con il documento del dominio; ogni agente fa un lavoro solo, con il suo prompt. L'agente `ontologie-ontologo` non c'è più: lo schema lo fa `ontologie-ontologist`, gli esempi `ontologie-populator`. Cosa fare: aggiorna MdExplorer prima del template; dai di nuovo fiducia agli agenti, e prendi «È mio» per il nuovo `ontologie-populator` nel documento delle responsabilità. I giri aperti con la versione 2 finiscono con quella.
- Il documento del workflow si chiama ora `ontologia.workflow.md`, come il suo JSON: nell'albero ha accanto l'icona per avviarlo. Un progetto con la versione 2 va ricreato, o il percorso va corretto a mano in `.development.yml`.

## 2.0.0 — 2026-10-21
- ⚠️ incompatibile: il template è nel formato 2 e chiede MdExplorer 2026.10.21.2 o più nuovo. Agenti, ruoli e workflow arrivano solo con la città degli agenti accesa; le skill stanno nella cartella del template e MDE le copia in .claude/skills/. Cosa fare: aggiorna MdExplorer prima di aggiornare il template; senza la città, accendila dalle impostazioni del progetto per avere gli agenti.

## 1.4.0 — 2026-10-20
- Il metodo parla anche inglese: i rami `en` (struttura) ed `example` (esempio), con agenti, workflow, skill, file iniziali e teoria in inglese. Le due lingue vanno di pari passo: stessa versione su tutti i rami.

- Le schede dell'ontologo e del verificatore hanno le sette sezioni di tutte le schede (al verificatore mancavano «Cosa leggi», «I tuoi due output», «Quando lavori»; all'ontologo «Formato dell'artefatto»).
## 1.3.1 — 2026-10-20
- La presentazione ha la slide della teoria, in italiano e in inglese (la teoria è per ora solo in italiano).

## 1.3.0 — 2026-10-20
- La teoria del metodo (`theory`): che cos'è un'ontologia, partire dalle domande, TBox e ABox, le regole SHACL, le query SPARQL, Fuseki in MdExplorer, lavorare con il MarkAgent. Si chiede alla creazione del progetto o si scarica dopo, e arriva in `teoria/ontologie/`. Serve MdExplorer 2026.10.19.14 o più nuovo.

## 1.2.0 — 2026-10-19
- La presentazione nello stile di MdExplorer (tema `mde-space`): paesaggi spaziali in apertura e in chiusura, un'icona per titolo; le slide inglesi hanno anche «How to start». Serve MdExplorer 2026.10.19.11 o più nuovo.

## 1.1.0 — 2026-10-19
- La presentazione per la vetrina di «Crea nuovo progetto» (`slides`), in italiano e in inglese: a che cosa serve il metodo, il giro, le parole, chi fa che cosa. Serve MdExplorer 2026.10.19 o più nuovo.

## 1.0.0 — 2026-10-18
- Prima versione: il disegno di un'ontologia dalle domande di competenza alla decisione, con la verifica di `rdf_check`.
- Tre agenti (analista, ontologo, verificatore) e due ruoli (Responsabile del dominio, Ontologo).
- I file iniziali del gruppo in `ontology/`; la skill `ontologie-domande`.
