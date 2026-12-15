---
name: Snake DNN
tagline: Deep Q-Learning scritto a mano, non importato
description: Snake in Pygame con un agente di reinforcement learning in Keras, con dodici sensori in ingresso, tre strati e quattro azioni. Memoria, campionamento e decadimento di epsilon scritti a mano, senza framework di RL.
highlight: DQN a mano · 12 sensori · 4 azioni
stack:
  linguaggi: [Python]
  dati: [NumPy]
  machine-learning: [Keras]
  giochi: [Pygame]
types: [game, tool]
priority: 4
status: finished
start_date: 2020-12
end_date: 2020-12
---

Un serpente che impara a giocare da solo, con un Deep Q-Learning scritto a mano invece di importato da una libreria.

## Contesto

Dicembre 2020, open day del mio istituto. Serviva qualcosa da mostrare a chi doveva scegliere la scuola: un programma che si vedesse, non una slide. Snake è il gioco giusto, perché le regole stanno in due righe e l'errore si vede subito.

L'idea era questa: il serpente non segue una strategia scritta da me, la impara giocando. La rete lo guarda muoversi e migliora.

## Il mio ruolo

Progetto personale, interamente mio: il gioco, l'agente, il ciclo di addestramento e la configurazione delle ricompense.

## Video

La dimostrazione registrata all'open day: https://www.youtube.com/watch?v=YonsX9rwZJw

![Il serpente che impara a cercare la mela](https://raw.githubusercontent.com/TechAle/snake-DNN/master/docs/screenshots/demo.gif)

## Cosa fa

- **Gioca**: la stessa classe gestisce il serpente, le collisioni e la mela, e può essere guidata dall'umano o dall'agente.
- **Impara**: a ogni passo l'agente riceve lo stato, sceglie una delle quattro direzioni, ottiene una ricompensa e la salva in memoria; ogni tanto rilegge un campione della memoria e aggiorna la rete.
- **Esplora e sfrutta**: all'inizio sceglie a caso, poi riduce piano la casualità e usa quello che ha imparato.
- **Si configura da un file**: ricompense, learning rate, dimensione dei batch e struttura della rete stanno in `ml_configurazioni.json`, così si sperimenta senza toccare il codice.

## Architettura

Tre pezzi. `snake_class.py` è il gioco: griglia, serpente, mela, collisioni, punteggio. `rete_neurale.py` è l'agente: memoria, politica epsilon-greedy, calcolo dei target e addestramento con Keras. `snake.py` è il ciclo: disegna con Pygame, fa un passo, calcola la ricompensa e chiama il replay.

L'agente legge **dodici valori**: per ognuna delle tre direzioni (dritto, sinistra, destra) se c'è un pericolo, se c'è cibo e quale direzione prendere per avvicinarsi; più la direzione attuale e la posizione relativa della mela. L'uscita è una delle quattro direzioni.

## Il progetto in numeri

- **12 sensori** in ingresso e **4 azioni** in uscita.
- **Tre strati** da 128 neuroni.
- Griglia **8×8**, **30 FPS**, massimo **100 passi** per partita.
- Un file di configurazione con **13 parametri**, dalle ricompense al learning rate.

## Tutto scritto a mano

Nessuna libreria che fa il lavoro al posto mio.

- **Il gioco**: griglia, serpente, mela, collisioni, punteggio e disegno. Pygame fornisce la finestra e i rettangoli, la logica è nel codice.
- **L'agente**: memoria delle esperienze, campionamento del batch, politica epsilon-greedy, calcolo dei target e aggiornamento. Niente framework di reinforcement learning, niente agente già pronto: Keras dà solo i layer e l'optimizer.
- **Le ricompense**: la tabella che decide cosa impara il serpente è mia, e i suoi numeri sono la parte di design più difficile del progetto.

## Perché è interessante

**Il Deep Q-Learning scritto a mano, non importato.** La memoria, il campionamento del batch, il calcolo `reward + gamma × max Q(next)` e il decadimento di epsilon sono tutti nel file, in circa settanta righe. È il modo in cui si capisce cosa fa un algoritmo, invece di usarlo come una scatola.

**Le ricompense sono il vero progetto.** Mela +20, morte −100, avvicinarsi +1, allontanarsi −1.7, ogni passo in avanti −20. Quei numeri sembrano dettagli e sono tutto: con una ricompensa sbagliata l'agente impara a girare in tondo, o a suicidarsi per evitare la penalità del tempo. Il comportamento che vedi è la conseguenza di quella tabella.

**Un progetto che si spiega da solo.** All'open day bastava far vedere lo schermo: il serpente prendeva la mela, e chi guardava capiva cosa fosse una rete neurale meglio che con una lezione.

## Scelte tecniche

- **Ricompense a forma di guida**: premiare l'avvicinamento e penalizzare l'allontanamento dà un segnale anche quando la mela non si prende, e il training converge molto prima.
- **Penalità per il passo**: senza un costo per ogni mossa, l'agente può girare all'infinito evitando il rischio; il −20 per passo lo spinge a concludere.
- **Memoria con campionamento casuale**: si riusa l'esperienza senza seguire l'ordine in cui è arrivata, così le transizioni consecutive non sbilanciano l'addestramento.
- **Configurazione esterna**: cambiare `eps_decay` o il learning rate è una modifica al JSON, non al codice, e questo ha reso possibile provare decine di combinazioni.

## Stato e limiti

Progetto concluso: era una dimostrazione per l'open day, e ha funzionato per quello.

I limiti, e li dico perché sono la parte che mi ha insegnato di più: l'uscita usa **softmax** su valori che dovrebbero essere Q-value, e in un problema di questo tipo la softmax comprime i valori e rallenta l'apprendimento; il modello non viene salvato, quindi ogni esecuzione riparte da zero; è rimasto un `import` di un file che non esiste più, quindi il progetto così com'è non parte senza togliere quella riga; e i dodici input sono fissi, quindi il serpente non generalizza a griglie diverse.
