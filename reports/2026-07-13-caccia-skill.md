# Caccia alle skill — 2026-07-13

Ricerca settimanale (6–13 luglio 2026) su novità riguardanti Claude skills, agent skills e workflow, filtrate per rilevanza rispetto al mio ecosistema personale (studio, semiotica, design/branding, game dev, gestione progetti, verifica delle fonti).

## Fatto

Questa settimana ho trovato **una sola** novità che supera il filtro "davvero nuova, verificabile e pertinente" — non forzo altre 2 candidate solo per arrivare a 3.

### 1. Claude Code corregge due bug nel motore delle skill (duplicazione di contesto e path con parentesi)
- **Cosa fa**: due fix consecutivi nel changelog ufficiale di Claude Code:
  - **v2.1.202 (6 luglio 2026)**: "Fixed re-invoking an already-loaded skill appending a duplicate copy of its instructions to context" — richiamare una skill già caricata nella stessa sessione non ne duplica più le istruzioni nel contesto.
  - **v2.1.207 (11 luglio 2026)**: "Fixed malformed bracket patterns in rules globs, skill paths, `.ignore`, and `.worktreeinclude` breaking file reads, file suggestions, and worktree creation" — path di skill con pattern a parentesi non rompono più la lettura dei file.
- **Perché utile a me**: con ~25 skill personali che richiamo spesso in combinazione (vedi report scorso su `/skill-a /skill-b`), il bug della duplicazione di contesto era esattamente il tipo di spreco silenzioso che gonfia il context window nelle sessioni lunghe di studio/ricerca senza che me ne accorga. Non è una skill nuova da installare, ma un miglioramento diretto all'affidabilità dell'infrastruttura su cui gira tutto il mio ecosistema.
- **Fonte**: [Claude Code Changelog](https://code.claude.com/docs/en/changelog) — verificato anche su [Releases · anthropics/claude-code](https://github.com/anthropics/claude-code/releases) (v2.1.202, 06 Jul; v2.1.207, 11 Jul).

## Non riuscito

- Nessuna skill nuova trovata questa settimana per **semiotica**, **game design** o **project management personale**: le skill di project management che circolano (es. `alirezarezvani/claude-skills` PM toolkit) sono orientate a team aziendali con Jira/Confluence/Scrum, non al mio uso da studente, e comunque non hanno release nell'ultima settimana.
- Ho controllato l'aggiornamento di **Claude Design** (import di design system, comando `/design-sync`, sincronizzazione con Claude Code) perché sembrava pertinente per design/branding, ma non sono riuscito a verificarne la data esatta: la pagina ufficiale Anthropic (anthropic.com/news/claude-design-anthropic-labs) e l'articolo VentureBeat che la descrive hanno entrambi risposto HTTP 403. Da altre fonti indirette risulta pubblicato a fine giugno, quindi probabilmente fuori dalla finestra dell'ultima settimana — l'ho scartato per non forzarlo.
- Ho ricontrollato il pacchetto `claude-skills-journalism` (segnalato nel report scorso): nessuna nuova release dopo la v2.2.0 del 24 giugno, quindi nessuna novità aggiuntiva questa settimana.
- Ho verificato gli ecosistemi PKM/Zettelkasten per Obsidian (`AgriciDaniel/claude-obsidian`, `wondelai/skills`) perché potenzialmente utili per "studio": ultimo release/commit rilevante rispettivamente il 28 maggio e il 5 luglio (solo un aggiornamento README), quindi niente di genuinamente nuovo in finestra.
- Ho scartato come rumore/hype la maggior parte dei risultati di ricerca: directory tipo "345/425/2810 skill" (claude-skills, awesome-agent-skills, tonsofskills.com) sono cataloghi aggregatori senza segnale su cosa sia effettivamente nuovo questa settimana, e un plugin "mnemos" segnalato come "pick della settimana" da un aggregatore risulta invece fermo a un'ultima release di marzo 2026 — l'ho escluso perché non è una novità reale, solo ripescato da una newsletter.

## Mi serve da te

- Confermi che l'aggiornamento del motore skill (v2.1.202/v2.1.207) è comunque il tipo di segnalazione che ti interessa, anche quando non è una "skill nuova da installare" ma un miglioramento infrastrutturale? Se preferisci che segnali solo skill/plugin installabili, la prossima volta filtro più stretto e probabilmente alcune settimane il report sarà vuoto.
- Vuoi che la prossima ricerca includa anche fonti che non ho (newsletter di settore, community Discord/Slack, persone che segui su X)? La ricerca web pubblica di questa settimana era povera di segnale reale per i tuoi domini più di nicchia (semiotica, game design accademico).
- Se ti interessa comunque l'aggiornamento Claude Design (design system import, `/design-sync`), fammelo sapere e la prossima volta provo a verificarlo con un'altra fonte, dato che i link ufficiali mi hanno dato errore 403.
