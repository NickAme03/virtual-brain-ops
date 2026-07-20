# Caccia alle skill — 2026-07-20

Ricerca settimanale su novità riguardanti Claude skills, agent skills e workflow, filtrate per rilevanza rispetto al mio ecosistema personale (studio, semiotica, design/branding, game dev, gestione progetti, verifica delle fonti). Copre il periodo dall'ultimo report (9 luglio) a oggi.

## Fatto

### 1. `/doctor` (alias `/checkup`) diventa un audit completo dell'installazione, incluse le skill
- **Cosa fa**: da Claude Code v2.1.205 (settimana 6-10 luglio), `/doctor` non è più un report di sola lettura ma un vero checkup che diagnostica e può correggere problemi: trova skill, server MCP e plugin **inutilizzati rispetto al loro costo di contesto**, deduplica i file `CLAUDE.md` locali contro quelli già committati, propone di sfoltire contenuti di `CLAUDE.md` che Claude può già dedurre dal codice, e segnala hook lenti. Riporta prima i risultati e chiede conferma prima di modificare qualsiasi cosa.
- **Perché utile a me**: è letteralmente lo strumento giusto per il mio caso — ho ~25 skill personali e questo è il primo modo *ufficiale* per capire quali pesano sul contesto senza portare valore, invece di doverlo stimare a occhio. Lo userei come manutenzione periodica del mio ecosistema, in accoppiata con questo stesso report settimanale.
- **Fonte**: [Claude Code — Week 28, July 6–10, 2026](https://code.claude.com/docs/en/whats-new/2026-w28)

### 2. `/verify` e `/code-review` non partono più da soli
- **Cosa fa**: da Claude Code v2.1.215 (19 luglio), Claude non esegue più autonomamente le skill `/verify` e `/code-review` di propria iniziativa durante una sessione — vanno invocate esplicitamente quando le vuoi.
- **Perché utile a me**: è un cambio di comportamento silenzioso ma rilevante per chi, come me, ha skill personali che potrebbero contare su o essere disturbate da questi auto-trigger (es. durante game dev o script di verifica fonti). Da sapere per non restare sorpreso se un controllo che prima scattava da solo ora non scatta più.
- **Fonte**: [GitHub — anthropics/claude-code releases, v2.1.215](https://github.com/anthropics/claude-code/releases)

### 3. Gli artifact pubblicati possono chiamare i tuoi connettori MCP a ogni visualizzazione (dati live)
- **Cosa fa**: da Claude Code v2.1.207–212 (settimana 13-17 luglio), un artifact pubblicato può richiamare i connettori MCP (es. GitHub, Google Drive) ogni volta che qualcuno lo apre, mostrando dati aggiornati e potendo eseguire azioni on-demand invece di uno snapshot congelato al momento della creazione. Ogni chiamata passa dall'account di chi guarda, che deve approvare l'accesso al primo utilizzo.
- **Perché utile a me**: apre un uso concreto per "gestione-progetti" e "dataviz" — potrei costruire una dashboard-artifact di un progetto (es. stato branding/game dev, PR aperte, task) che si aggiorna da sola ogni volta che la riapro, invece di rifarla a mano ogni settimana.
- **Fonte**: [Claude Code — Week 29, July 13–17, 2026](https://code.claude.com/docs/en/whats-new/2026-w29)

## Non riuscito

- Non ho trovato nessuna skill nuova specifica per **semiotica** pubblicata in questa finestra: le ricerche restituiscono solo directory SEO/marketing generiche (23.400+ skill, 2.600+ marketplace catalogati — numeri di vetrina, non segnale di novità reale).
- Per il game dev ho trovato "Claude-Code-Game-Studios" (49 agenti, 72+ skill, 23.2k stelle dichiarate su GitHub) ma **l'ho scartata**: risale al 13 maggio 2026 (non è novità di questa settimana) e il rapporto tra stelle dichiarate e profondità reale del contenuto (pagine che non caricano, dati sui contributor mancanti) puzza di gonfiaggio — non l'ho potuta verificare come progetto solido, quindi niente hype forzato.
- Non sono riuscito ad accedere a `open-design.ai/plugins` (HTTP 403) per verificare se il loro marketplace di plugin per design system/branding contenga qualcosa di genuinamente nuovo questa settimana.
- Non ho trovato aggiornamenti verificabili e datati per la categoria "verifica delle fonti" oltre a quanto già segnalato la settimana scorsa (`claude-skills-journalism`): i risultati sono gli stessi repository già noti, senza release nuove in questa finestra.
- Non ho accesso a Reddit/Discord/community private per intercettare discussioni informali su skill emergenti.

## Mi serve da te

- Vuoi che lanci `/doctor` su questa sessione per fare un primo audit reale delle tue ~25 skill (quali pesano senza essere usate) prima di ripeterlo come rito settimanale?
- Sul cambio di comportamento di `/verify`/`/code-review`: li stavi usando affidandoti al fatto che partissero da soli in certi flussi? Se sì, vale la pena controllare insieme le tue skill che potrebbero assumerlo implicitamente.
- Ti interessa che ti prototipi un artifact-dashboard "live" (via connettore MCP GitHub) per uno dei tuoi progetti in `gestione-progetti`, così vedi la funzionalità del punto 3 in azione invece di leggerla soltanto?
