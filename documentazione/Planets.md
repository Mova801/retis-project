# Progetto Real Time Systems

> Il progetto scelto è **Planets**: Simulate a star system with `N` planets, each managed by a `periodic` task. Parameters are read `from a file` and the program must allow the user to `create a planet` at a desired time, translate the view by `mouse dragging`, `zoom`, `slowdown/speedup` the simulation, enable the trail to `visualize the past trajectory` of each planet, and `center the view` on a desired planet. Look at the following link: [Numerical model of the Solar System](https://en.wikipedia.org/wiki/Numerical_model_of_the_Solar_System).

## File di riferimento per il progetto

[Project rules](projects-rules.pdf) — regole per lo sviluppo, la consegna e la scrittura della documentazione del progetto.

[Coding style](project-coding-rules.pdf) — regole di stile per il codice (a livello di formattazione).

[Application design](project-design-rules.pdf) — regole e suggerimenti per una progettazione attenta e accurata.

[Allegro's guide](allegro-guide.pdf) — guida all'utilizzo della libreria grafica Allegro (v. 4.0).

## Link utili

[Editor grafici con Mermaid online](https://mermaid.live)

## Fasi del progetto

### Comprensione del problema

#### Domande a cui rispondere (Q&A 1)

> **Q:** Qual è il problema?\
> **A:** Creare una simulazione di un sistema solare con N corpi celesti.
---
> **Q:** Come lo vogliamo risolvere?\
> **A:** Applicazione multi-threaded C, sfruttando modelli numerici.
---
> **Q:** Due pianeti che si avvicinano troppo: rimbalzano, si fondono o li ignoro?\
> **A:** Direi di ignorarli per semplicità.

### Requisiti dell'applicazione

#### Funzionali

|ID|Requisito|
|-|-|
|`RF1`|L'`utente` deve poter aggiungere un pianeta alla simulazione, specificando massa, posizione e velocità iniziali. L'aggiunta avviene attraverso una scheda che si apre lateralmente e fa scegliere anche un'immagine. Posizione e velocità sono mostrate come vettore applicato. La massa influenza la grandezza dell'immagine.|
|`RF2`|L'`utente` deve potersi muovere nella griglia di simulazione facendo drag col mouse.|
|`RF3`|L'`utente` deve poter zoommare/dezoommare.|
|`RF4`|L'`utente` deve poter cambiare la velocità della simulazione ($[0.1,2]\times$).|
|`RF5`|L'`utente` deve poter mettere in pausa e riattivare la simulazione.|
|`RF6`|L'`utente` deve poter visualizzare la traiettoria passata dei pianeti.|
|`RF7`|L'`utente` deve poter centrare la visualizzazione su un pianeta cliccandoci sopra (si prevede un raggio entro cui il pianeta viene evidenziato per la selezione).|
|`RF8`|Il `sistema`, all'avvio, deve cercare un file di inizializzazione della simulazione che specifica le condizioni iniziali.|
|`RF9`|Il `sistema` deve gestire l'assenza/corruzione del file di inizializzazione.|
|`RF10`|Il `sistema` deve avere un pulsante per chiudere la simulazione.|
|~~`RF11`~~|~~Il `sistema` potrebbe prevedere un pulsante per salvare nel file lo stato attuale della simulazione.~~|

#### Periodici

|ID|Requisito|
|-|-|
|`RT1`|Il `sistema` deve avere un framerate medio a schermo di almeno 30fps (nel worst case?).|
|`RT2`|Il `sistema` deve gestire i deadline miss dei task mantenendo lo stato precedente per quello nuovo (valutando sperimentalmente se l'errore è trascurabile).|

- Ogni quanto va aggiornata la fisica perché l'orbita sia stabile?
- Che frame rate minimo vuoi a schermo?
- Entro quanto l'input deve avere effetto visibile?
- Il sistema deve rilevare e mostrare i deadline miss (lo fanno tutti gli esempi del prof).

> Per rispondere alle domande sopra è necessario studiare il modello fisico del sistema.

#### Non funzionali

|ID|Requisito|
|-|-|
|`RN1`|Il `sistema` deve essere implementato in C.|
|`RN2`|Il `sistema` deve usare la libreria grafica Allegro, versione 4.|
|`RN3`|Il `sistema` deve rispettare le regole di stile specificate nel file [Coding style](project-coding-rules.pdf).|
|`RN4`|Il `sistema` deve girare su Linux, con compilatore gcc.|
|`RN5`|Il `sistema` deve prevedere un numero massimo di pianeti a tempo di compilazione.|
|`RN6`|Il `sistema` deve gestire i task con la libreria pthread.|

#### Modello

|ID|Requisito|
|-|-|
|`RM1`|Il `sistema` deve ignorare collisioni tra oggetti.|
|`RM2`|Il `sistema` deve limitare il modulo della forza di attrazione.|
|`RM3`|Il `sistema` deve usare delle unità di misura che non saturino le variabili, come posizione e distanza.|

Considerando $N$ corpi l'accelerazione del j-esimo corpo, sotto l'effetto degli altri $N-1$ corpi, è data da

$$\overrightarrow a_j = \sum_{i\neq j}^N G \frac{M_i}{|\overrightarrow r_i-\overrightarrow r_j|^3}(\overrightarrow r_i-\overrightarrow r_j)=\sum_{i\neq j}^N G \frac{M_i}{r^2}\hat r$$

Considerando il requisito `RM1` oggetti che si scontrano tenderanno ad avere $a\to\infty$, per evitare questo problema si può introdurre una costante $\varepsilon$ molto piccola tale che

$$(|\overrightarrow r_i-\overrightarrow r_j|^2+\varepsilon^2)^{3/2}=(r^2+\varepsilon^2)^{3/2}$$

in modo che

1. per $r\to0$, il denominatore tenda a $\varepsilon^3$;
2. per $r\gg\varepsilon$, si abbia $(\sqrt{r^2+\varepsilon^2})^3\approx r^3$.

##### Formule

Abbiamo quindi

$$\overrightarrow a_j = \sum_{i\neq j}^N G \frac{M_i}{(r^2+\varepsilon^2)^{3/2}}(\overrightarrow r_i-\overrightarrow r_j)$$

Possiamo scomporre $a_j$ nelle componenti di interesse $x,y$

$$(a_j)_x = \sum_{i\neq j}^N G \frac{M_i}{((x_i-x_j)^2+(y_i-y_j)^2+\varepsilon^2)^{3/2}}(x_i-x_j)$$

$$(a_j)_y = \sum_{i\neq j}^N G \frac{M_i}{((x_i-x_j)^2+(y_i-y_j)^2+\varepsilon^2)^{3/2}}(y_i-y_j)$$

##### Metodo

$$a = \frac{dv}{dt},\;v = \frac{dx}{dt}$$

Non potendo lavorare per infinitesimi ($dt$) prendiamo a riferimento un $\Delta t$ tale che

$$v_{k+1}=a_k\Delta t+v_k,\;x_{k+1}=v_{k+1}\Delta t+x_k$$

Sfruttiamo quindi il metodo di Eulero semi-implicito che, essendo **simplettico**, evita che l'energia del sistema diverga, rimanendo limitata anche se oscillante.

##### Unità di misura

Prendiamo come riferimento le unità definite sulla Terra e sul Sole:

- $r:\;1\;\text{AU}$ (distanza media Terra-Sole)
- $T_{orbita}:\;1\;\text{yr}=365.25\;\text{day}$
- $M_\odot:\;1\;\text{solar mass}$

Usiamo la terna: $(\text{AU},\text{day},M_\odot)$. In questo modo la costante gravitazionale

$$G=\frac{\omega^2 r^3}{M_\odot}=\omega^2,\;\omega=\frac{2\pi}{T_{orbita}}=\frac{2\pi}{365.25}\;\left[\frac{\text{AU}^3}{M_\odot\text{day}^2}\right]$$

ma allora

$$G=\omega^2=\left(\frac{2\pi}{365.25}\right)^2\approx 2.96\times10^{-4}\;\left[\frac{\text{AU}^3}{M_\odot\text{day}^2}\right]$$

##### Scelta del periodo di simulazione

- $T_{task}:$ periodo di aggiornamento dei task planetari;
- $\Delta t$: passo di integrazione, in $\text{day}$ simulati;
- $v_{sim}$: velocità di simulazione, in day/s.

La velocità della simulazione è data da $\Delta t/T_{task}$. Nel variare la velocità di simulazione si può richiedere al sistema di:

- cambiare $\Delta t$: il carico sulla CPU rimane lo stesso, ma a $2\times$ il $\Delta t$ raddoppia e l'accuratezza cala (uno step simula $2\;\text{day}$ invece di uno);
- cambiare $T_{task}$: si mantiene l'accuratezza iniziale, ma a $2\times$ $T_{task}$ si dimezza, dunque aumenta il carico e il rischio di deadline miss. Dovremmo riverificare la feasibility dello scheduling.

##### Considerazione col Sistema Solare

Prendiamo come riferimento i pianeti del sistema solare; considerando un periodo di $10\;\text{ms}$ per i task planetari e $\Delta t=1\;\text{day}$ la Terra impiega $\approx3.65\;\text{s}$ per compiere un giro.

Il worst-case si ha con Mercurio $(☿)$, che ha un periodo orbitale di circa $88\;\text{day}$.

##### Identificazione metriche per il calcolo della deriva orbitale

Dobbiamo limitare il $\Delta t$, che cambia a seconda di della velocità di simulazione: $[\times0.1,\times2]$. Il passo $\Delta t$ influenza l'angolo percorso in un passo $\Delta\theta=\omega\Delta t=2\pi/n_{passi}$; questa è la grandezza che vogliamo valutare (è troppo grande?).

Consideriamo l'energia del sistema: $E=K+U$. Siamo in grado di calcolare l'errore relativo

$$\epsilon_E=\frac{|E(t)-E_0|}{|E_0|}$$

e richiedere una soglia (e.g. $\epsilon_E\le10^{-3}$) per ricavare il $\Delta\theta_{\max}$ (e quindi $\Delta t_{\max}$) per cui è verificata.

Definiamo $K$ e $U$ per $N$ corpi. L'energia cinetica dell'$i$-esimo corpo è

$$K_i=\frac{1}{2}m_iv_i^2$$

dunque l'energia cinetica totale per gli $N$ corpi è

$$K=\sum_{i=1}^NK_i$$

L'energia potenziale della coppia $(i,j)$ è

$$U_{ij}=U_{ji}=-G\frac{m_im_j}{\sqrt{r_{ij}^2+\varepsilon^2}}$$

allora

$$U=\sum_{i=1}^{N-1}\sum_{j=i+1}^{N}U_{ij}$$

L'energia è

$$E=\sum_{i=1}^N K_i+\sum_{i=1}^{N-1}\sum_{j=i+1}^{N}U_{ij}$$

#### Interfaccia applicativa

L'utente a schermo deve visualizzare una finestra contenente la simulazione in corso e in basso una toolbar con i comandi base che può usare: crea pianeta, zoom, velocità, mostra traiettoria, ecc.

---

### Fase di progettazione (software design)

#### Domande a cui rispondere (Q&A 3)

> **Q:** Quali servizi offre il sistema?
---
> **Q:** Quali moduli presenta il sistema?
---
> **Q:** Quali sono le risorse condivise e quali *task* servono?

---

#### Struttura task

- Il `sistema` deve creare un task periodico per ogni corpo celeste;
- Il `sistema` deve avere un task grafico (periodico?);
- Il `sistema` deve avere un task (a eventi?) che gestisce gli input utente;
- Il `sistema` deve avere un main task che gestisce il loop dell'applicazione.

> **Struttura task dell'applicazione**
>
> ```mermaid
> classDiagram
>     PeriodicTask <|-- PlanetTask
>     PeriodicTask <|-- GraphicTask
>     PeriodicTask <|-- MainTask
>     class PlanetTask
>     class GraphicTask
>     class MainTask
> ```

### Fase di implementazione

...
