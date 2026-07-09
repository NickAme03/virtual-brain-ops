# Caccia alle skill — 2026-07-09

Ricerca settimanale su novità riguardanti Claude skills, agent skills e workflow, filtrate per rilevanza rispetto al mio ecosistema personale (studio, semiotica, design/branding, game dev, gestione progetti, verifica delle fonti).

## Fatto

### 1. Concatenamento di più skill in un solo comando (`/skill-a /skill-b ...`)
- **Cosa fa**: da Claude Code v2.1.199 (rilasciata il 2 luglio 2026), invocare più slash-skill in testa a un messaggio (es. `/skill-a /skill-b fai XYZ`) ora carica correttamente tutte le skill indicate in testa (fino a 5), invece di caricarne solo una. Prima era un comportamento non affidabile.
- **Perché utile a me**: ho ~25 skill personali divise per dominio (semiotica, verifica fonti, design, project management...). Questo fix rende affidabile comporre più skill in un'unica richiesta — es. `/semiotica /verifica-fonti analizza questa pubblicità` — senza dover invocarle una alla volta o sperare che il caricamento funzioni.
- **Fonte**: [Claude Code Releases — anthropics/claude-code, v2.1.199](https://github.com/anthropics/claude-code/releases)

### 2. Skill ufficiale `/dataviz` (chart, dashboard, palette)
- **Cosa fa**: skill integrata da Anthropic (Claude Code v2.1.198, 1 luglio 2026) con linee guida di design per grafici, dashboard e data viz, più un validatore di palette colori eseguibile. Copre scelta forme grafiche, palette accessibili in light/dark, stat tile, sparkline, heatmap, legende.
- **Perché utile a me**: utile per presentazioni di dati di ricerca/tesi e per la parte "design/branding" quando devo produrre grafici o dashboard coerenti con un sistema visivo, invece di improvvisare colori a caso.
- **Fonte**: [Claude Code Releases — anthropics/claude-code, v2.1.198](https://github.com/anthropics/claude-code/releases)

### 3. `claude-skills-journalism` — pacchetto skill per verifica delle fonti e ricerca accademica
- **Cosa fa**: repository di ~40 skill open source (Joe Amditis, MIT license, 311 star) organizzate in plugin: verifica delle fonti, fact-checking, richieste FOIA, scrittura accademica, web archiving/paywall-bypass (Unpaywall), monitoraggio pagine, oltre a skill di design per report PDF e dashboard interattive. Ultima release v2.2.0 del 24 giugno 2026.
- **Perché utile a me**: è il pacchetto più mirato che ho trovato per la categoria "verifica delle fonti" — copre esattamente il tipo di lavoro (controllo fonti, ricerca accademica, citazioni) che faccio per gli studi. Installabile via `/plugin marketplace add jamditis/claude-skills-journalism` in Claude Code.
- **Nota onestà**: la release è del 24 giugno, quindi ~2 settimane fa e non strettamente "ultima settimana" — la segnalo comunque perché è la scoperta più pertinente trovata in questo giro e non l'avevo ancora vista.
- **Fonte**: [github.com/jamditis/claude-skills-journalism](https://github.com/jamditis/claude-skills-journalism)

## Non riuscito

- Non ho trovato nessuna skill nuova specifica per **semiotica** o **game design** pubblicata nell'ultima settimana: le ricerche restituiscono solo articoli SEO/marketing generici ("i migliori 100 skill", directory promozionali) senza contenuti realmente nuovi o verificabili.
- Ho trovato una skill di fact-checking (`fdaudens/claude-fact-checker-skill`) ma il repository ha solo 3 commit, nessuna release e nessuna data verificabile di aggiornamento recente — sembra un progetto fermo, quindi l'ho scartata per non forzare una candidata dubbia.
- Non sono riuscito a verificare direttamente le release notes ufficiali su support.claude.com (pagina bloccata, HTTP 403) né il blog "Agent Skills relaunch" di Agentman.ai (stesso errore) — quest'ultimo sembra comunque un prodotto di terze parti orientato a team/aziende (condivisione skill in azienda), non rilevante per un uso individuale, quindi l'ho escluso anche solo come possibile candidata.
- Non ho accesso a Reddit/community private per verificare discussioni informali su skill emergenti questa settimana.

## Mi serve da te

- Vuoi che installi/testi per te la skill `/dataviz` (già disponibile in questa sessione Claude Code) su un caso reale, tipo un grafico per la tesi?
- Per `claude-skills-journalism`: confermi che va bene installarla come plugin marketplace nel tuo ambiente Claude Code personale? Aggiunge ~40 skill (alcune fuori target, es. "Dev Toolkit" e "Security Toolkit") che potresti non voler tenere tutte — se vuoi, la prossima volta filtro e ti propongo solo il subset "Journalism Core" + "Research Toolkit".
- Se hai accesso a fonti che io non ho (newsletter, Discord/Slack di community Claude, account X/Twitter seguiti) fammelo sapere: la ricerca web generica questa settimana è stata piena di siti-directory SEO e poco segnale reale.
