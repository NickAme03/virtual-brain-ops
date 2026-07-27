# Caccia alle skill — 2026-07-27

Ricerca settimanale su novità riguardanti Claude skills, agent skills e workflow, filtrate per rilevanza rispetto al mio ecosistema personale (studio, semiotica, design/branding, game dev, gestione progetti, verifica delle fonti).

## Fatto

### 1. "Record a Skill" in Claude Cowork — crei una skill registrando lo schermo, non scrivendo un prompt
- **Cosa fa**: da Claude Cowork (menu "+" della app desktop, 21 luglio 2026), registri schermo + voce mentre esegui un compito una volta (click, navigazione, ragionamento spiegato a voce), e Claude analizza la registrazione e la trasforma in una skill riutilizzabile ed eseguibile di nuovo in autonomia. Disponibile su piani Pro, Max, Team.
- **Perché utile a me**: abbasso l'ostacolo più grosso nel costruire nuove skill del mio ecosistema — tradurre in istruzioni scritte un workflow che so fare ma faccio fatica a descrivere bene (es. come strutturo una board kanban per un progetto di design, come applico il mio metodo di sintesi a un testo diverso dal solito, o passaggi ripetitivi di produzione asset). Invece di scrivere a mano il SKILL.md, registro me stesso che lo faccio una volta.
- **Fonte**: [Dataconomy — Anthropic Adds Screen-recorded Teaching Feature To Claude AI](https://dataconomy.com/2026/07/22/anthropic-teach-claude-screen-recording-feature/), confermato anche da [AlphaSignal](https://alphasignal.ai/news/anthropic-s-claude-cowork-lets-you-teach-ai-by-recording-your-screen) e [Android Authority](https://www.androidauthority.com/claude-cowork-record-skills-feature-3689919/).

### 2. Le skill "pesanti" ora girano in background di default, invece di occupare la conversazione
- **Cosa fa**: in Claude Code v2.1.215 (19 luglio) Claude ha smesso di lanciare da solo `/verify` e `/code-review` — vanno invocate esplicitamente. In v2.1.218 (22 luglio) è cambiato anche il comportamento delle skill con `context: fork`: ora girano in background per default (disattivabile per singola skill con `background: false`), e `/code-review` stesso gira come subagent in background così non riempie più la conversazione principale.
- **Perché utile a me**: alcune delle mie skill più pesanti — `verifica-rigore`, `report-personale`, `chat-organizer` — fanno ricerche o letture lunghe che finora intasavano la conversazione principale. Se le marco con `context: fork` nel frontmatter, ora partono in background per default e mi restituiscono solo il risultato, lasciandomi libero di continuare a lavorare nel frattempo — senza dover riconfigurare nulla lato mio oltre al frontmatter.
- **Fonte**: [Claude Code Changelog ufficiale](https://code.claude.com/docs/en/changelog), voci v2.1.215 e v2.1.218.

## Non riuscito

- Zero novità verificabili e datate a questa settimana per **semiotica** o **game dev** specificamente: le ricerche restituiscono solo repository mega-collezione (300-400+ skill generiche, es. `alirezarezvani/claude-skills`, `jeremylongshore/claude-code-plugins-plus-skills`) o articoli SEO/listicle senza una vera novità puntuale — li ho scartati come rumore, come richiesto.
- Per **design/branding** ho trovato solo contenuti di posizionamento marketing (Claude Design vs Figma AI vs Canva AI) o retrospettive su skill Figma/Canva già esistenti da mesi (dicembre 2025 / marzo 2026, non nuove) — niente di genuinamente nuovo di questa settimana da segnalare.
- Non ho potuto verificare in prima persona se "Record a Skill" sia già attivo sul tuo account/piano specifico (dipende dal piano Cowork), né testare la qualità delle skill generate — l'informazione viene solo da testate terze, non da un test diretto.
- Non ho accesso a community private (Discord/Slack Claude, X) dove spesso emergono segnali più deboli ma più mirati prima che arrivino sui blog.

## Mi serve da te

- Hai accesso a Claude Cowork sul tuo piano? Se sì, vale la pena provare "Record a Skill" su un workflow reale (es. come impagini una board di verifica fonti) per vedere se la skill generata è abbastanza buona da sostituire una scritta a mano — se vuoi te lo preparo come test guidato la prossima volta.
- Per il punto 2: vuoi che passi in rassegna le tue ~25 skill e ti proponga quali marcare con `context: fork` (candidate naturali: verifica-rigore, report-personale, chat-organizer, sintesi-generativa sui testi più lunghi)? È una modifica di frontmatter, reversibile, ma preferisco chiedere prima di toccare le tue skill esistenti.
