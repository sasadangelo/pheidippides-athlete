# Pheidippides Athlete 🏃 — il mio diario di corsa

<p align="center">
  <img src="docs/icon.png" alt="Pheidippides, coach di corsa AI: un giovane corridore greco con la corona d'alloro, i sandali alati e le cuffie" width="220">
</p>

Questo repository è il mio lato di [Pheidippides](https://github.com/sasadangelo/pheidippides), il
coach di corsa AI per Claude Code. Qui ci sono il profilo, la stagione, i piani, ogni corsa, il
recupero, l'alimentazione, la forza e le dashboard. Il plugin contiene i coach, qui ci sono io.

> **Prima la salute, poi la prestazione.** Quando salute e prestazione si scontrano, vince sempre la salute.

<p align="center">
  <a href="#da-dove-partire">Da dove partire</a> ·
  <a href="#come-è-organizzato">Come è organizzato</a> ·
  <a href="#come-si-usa">Come si usa</a> ·
  <a href="#la-teoria">La teoria</a> ·
  <a href="https://sasadangelo.github.io/pheidippides-athlete/">Dashboard</a>
</p>

## Da dove partire

| | |
|---|---|
| 🏃 **Il piano di oggi** | [training-plan.md](training-plan.md): Training Plan (Period 2), 14 settimane dal 7 dicembre 2026 al 13 marzo 2027. Le gare sono la CorriFregene 10K del 14 febbraio, sotto l'ora se il test dei 7' lo conferma, e l'Acea 5K del 13 marzo, sotto 30' con margine. Il Period 1 è in archivio in [history/2026/](history/2026/training-plan-p1.md) |
| 🎯 **Gli obiettivi a lungo termine** | [season-plan.md](season-plan.md): dalla 10K sotto l'ora alla prima mezza maratona, con probabilità stimate e limiti realistici |
| 👤 **Chi sono come atleta** | [athlete-profile.md](athlete-profile.md): dati, storia, obiettivi, disponibilità, salute, preferenze e ultime decisioni |
| 📊 **Le dashboard** | sul [sito](https://sasadangelo.github.io/pheidippides-athlete/), con le sorgenti in [docs/](docs/). Ci sono i [risultati del Period 2](https://sasadangelo.github.io/pheidippides-athlete/dashboard-p2.html), il [piano settimana per settimana](https://sasadangelo.github.io/pheidippides-athlete/piano-p2.html), i [progressi per tipo di seduta](https://sasadangelo.github.io/pheidippides-athlete/progressi.html), la [salute](https://sasadangelo.github.io/pheidippides-athlete/salute.html) e la [nutrizione](https://sasadangelo.github.io/pheidippides-athlete/nutrizione.html). Il Period 1 è in archivio: [dashboard](https://sasadangelo.github.io/pheidippides-athlete/dashboard-p1.html) e [piano](https://sasadangelo.github.io/pheidippides-athlete/piano-p1.html) |
| 📚 **Teoria e appunti** | [teoria/](teoria/README.md): quello che imparo, con me stesso come cavia (esperimento N=1) |

## Come è organizzato

| Cartella o file | Cosa contiene | Chi lo scrive |
|---|---|---|
| [athlete-profile.md](athlete-profile.md) | il profilo e il registro delle decisioni | il running coach |
| [season-plan.md](season-plan.md), [training-plan.md](training-plan.md) | la stagione e il macrociclo in corso | il running coach, con me |
| [training-log/](training-log/) | una pagina per settimana: le corse con giri, FC, potenza e meteo, le mie note e il `## Coach Review` | il sync da Garmin e il running coach |
| [health-log/](health-log/) | FC a riposo, HRV, sonno, pesate e dolori | il sync e l'health coach |
| [nutrition-log/](nutrition-log/) | diario dei pasti, sintesi e misure | l'health coach |
| [strength-log/](strength-log/) | piano di forza, test mensile e sedute | lo strength coach |
| [running-metrics-log/](running-metrics-log/) | zone, soglia, VO2max, Endurance e Capacity Score, economia, carico e profilo mensile | gli script del sync |
| [coaching-log/](coaching-log/) | i temi che vanno oltre una settimana | il running coach |
| [history/](history/) | le corse dal 2016 e i piani chiusi | il sync |
| [docs/](docs/) | il sito delle dashboard (GitHub Pages) | il running coach e gli script |
| [teoria/](teoria/README.md) | il mio libro di teoria della corsa | io |
| [.pheidippides/](.pheidippides/) | le impostazioni del plugin: [config.yml](.pheidippides/config.yml) (periodi, sito, bande di ritmo) e [training-zones.yaml](.pheidippides/training-zones.yaml) (FC max, FC a riposo, soglia, potenza). Le credenziali Garmin stanno in `.pheidippides/.env`, che non entra mai nel repository | l'onboarding e il sync |

## Come si usa

Serve [Claude Code](https://claude.com/claude-code) con il plugin Pheidippides:

```shell
claude plugin marketplace add sasadangelo/pheidippides
claude plugin install pheidippides@pheidippides --scope project
```

Poi si parla con il coach in questa cartella. Per esempio:

- "com'è andata la corsa di oggi?"
- "facciamo la review della settimana"
- "come sto recuperando?"
- "ho mangiato..."
- "prepara la forza di venerdì"

[CLAUDE.md](CLAUDE.md) fa partire ogni sessione con il running coach. Quando serve, lui passa la
parola all'health coach, allo strength coach o al sync. I comandi sono
`/pheidippides:running-coach`, `/pheidippides:health-coach`, `/pheidippides:strength-coach` e
`/pheidippides:platform-sync`.

## La teoria

[teoria/](teoria/README.md) raccoglie gli appunti di teoria dell'allenamento su cui poggia il mio
modo di allenarmi: 18 capitoli e un'appendice. Ogni capitolo segue quattro passi:

1. il principio;
2. cosa dice la scienza;
3. cosa è successo a me;
4. cosa vale per tutti.

È in italiano perché è mio, e perché un giorno potrebbe diventare una pubblicazione. Quello che il
coach applica davvero (ritmi, soglia, progressione) sta nelle reference del plugin, in inglese.
Quando un'idea di qui deve cambiare il modo di allenare, la si riscrive là.

## Avvertenza

È un progetto personale. I coach sono strumenti AI, non medici: stime e metriche hanno margini di
errore. Sintomi come dolore persistente, palpitazioni, vertigini o fastidio al petto vanno sempre
fatti vedere da un professionista.
