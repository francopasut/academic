---
title: "Org Mode ai tempi dell'IA"
date: 2026-12-22
slug:  org_mode_ia
categories:
  - Blog
tags:
  - Org Mode
  - AI
  - Artificial Intelligence
image:
  placement: 3
  preview_only: false 
  caption: 'Org Mode and AI'
canonicalUrl: https://francopasut.blogspot.com/2026/12/org-mode-ai-tempi-dellia.html
---


- [1. Emacs Org Mode ai tempi dell'IA](#1-emacs-org-mode-ai-tempi-dellia)
- [2. La domanda fondamentale di questo articolo](#2-la-domanda-fondamentale-di-questo-articolo)
- [3. Scambio di base tra Org Mode e IA](#3-scambio-di-base-tra-org-mode-e-ia)
- [4. Integrazione tra Emacs e IA](#4-integrazione-tra-emacs-e-ia)
- [5. Modifica del formato delle risposte](#5-modifica-del-formato-delle-risposte)
- [6. I comandi fondamentali di gptel](#6-i-comandi-fondamentali-di-gptel)
- [7. In conclusione](#7-in-conclusione)


# 1. Emacs Org Mode ai tempi dell'IA

In questo articolo trovate alcune riflessioni su  come potenziare il sistema di organizzazione e gestione dei documenti **Org Mode** in Emacs attraverso l'integrazione delle moderne tecnologie di **intelligenza artificiale**.

Sintesi dei termini utilizzati:

-   **GNU Emacs**, editor di testo nato nel **1984** (ideato da Richard Stallman).
-   **Org Mode**, pacchetto creato nel **2003** (da Carsten Dominik) ed attualmente integrato in Emacs. Org Mode utilizza un proprio linguaggio di marcatura.
-   **gptel**, estensione per rendere utilizzabile un servizio di IA in Emacs.
-   e, naturalmente, di **LLM** e **IA**.

Il **LLM (Large Language Model)** è un sottoinsieme avanzato dell'IA specializzato nell'elaborazione del linguaggio naturale. È un modello statistico addestrato su enormi volumi di testo per comprendere il contesto, generare linguaggio umano e risolvere problemi basati sul testo.

**LLM e IA**: ogni LLM è un'IA, ma non tutte le IA sono LLM.


# 2. La domanda fondamentale di questo articolo

La domanda posta alla base dell'articolo è: ha ancora senso usare Org Mode in Emacs nell’era dell’Intelligenza Artificiale?

Risposta in breve:  Org Mode offre un sistema perfetto, un formato in puro testo, rigoroso e orientato all'utente, che funge da interfaccia ideale per dialogare con i modelli linguistici.

L’IA può occuparsi della parte “creativa”, mentre Org offre un formato testuale, locale, strutturato e controllabile dall'utente.

Una possibile ripartizione dei compiti potrebbe essere la seguente:

-   Org Mode → agenda, note, TODO, progetti, diario.
-   LLM/IA → riassumere note, estrarre TODO, collegare concetti, cercare informazioni, trasformare appunti grezzi in strutture Org.


# 3. Scambio di base tra Org Mode e IA

La più semplice  forma di scambio dati tra Org Mode e IA  consiste semplicemente nel copiare e incollare i contenuti generati dall'IA, chiedendo espressamente che le risposte siano formattate in linguaggio Org Mode.

Di seguito riporto un prompt da cui mi attendo una risposta formattata  in Org Mode:

    “Fai una sintesi del documento e genera  una pagina scritta in Org Mode con titoli di primo e secondo livello.”

La possibilità di ottenere idee e suggerimenti già formattati in Org Mode rappresenta un ottimo metodo di scambio di base.


# 4. Integrazione tra Emacs e IA

Esiste, tuttavia, una forma di sinergia più stretta tra Org Mode e IA.

*Gptel* è un pacchetto per Emacs che permette di interagire con modelli linguistici (LLM) direttamente dall'editor.

L'applicazione supporta molti providers LLM: OpenAI, Anthropic (Claude), Gemini, Ollama, Open WebUI, Llama.cpp, Llamafile, GPT4All, Kagi FastGPT, Kagi Summarizer, Azure, Groq, Mistral, Perplexity, OpenRouter, AI/ML API, Together.ai, Anyscale, PrivateGPT, DeepSeek, Sambanova, Cerebras, Novita AI, xAI, GitHub CopilotChat, Bedrock, Moonshot (Kimi).

Nella maggior parte dei casi il collegamento avviene attraverso API.

Il manuale contenuto nella [home page](https://gptel.org/manual.html) (relativo alla versione stabile 0.9.8.5) di `gptel` consiglia di utilizzare Straight per l'installazione (guarda  caso, è esattamente il sistema di configurazione che utilizzo per Emacs).

Al paragrafo 3.1 del manuale è riportata la seguente stringa da inserire nel file di configurazione: `(straight-use-package 'gptel)`.

Ecco un possibile frammento di codice da inserire nel *file* di configurazione:

    (use-package gptel
      :config
      (setq gptel-backend (gptel-make-gemini "Gemini"
                            :key MY_API_KEY
                            :stream t)
            gptel-model 'gemini-3.5-flash-lite))

Tuttavia per completare l'installazione di  `gptel` in `stright.el` potrebbe essere necessaria, come avvenuto nel mio caso in Ubuntu, la dipendenza `transient`, che a sua volta cerca il pacchetto `cond-let`.

Se non fosse presente in `straight.el`  sarebbe sufficiente aggiornare  repository  con il comando  `M-x straight-pull-recipe-repositories` oppure  `M-x straight-pull-all` e riavviare Emacs.

Naturalmente è necessaria anche  una chiave API da inserire al posto di MY<sub>API</sub><sub>KEY</sub> ma se stato leggendo questo articolo non avrete certamente alcun problema per ottenerne una, anche gratuita.

È previsto anche un comando per inserirla in modo interattivo: `M-x gptel-api`.

Arrivati a questo punto potete aprire  una sessione di chat con  il comando: `M-x gptel`: **e qui inizia la magia!**


# 5. Modifica del formato delle risposte

Le risposte di gptel sono, di *default*, formattate in Markdown ma possono essere formattate anche in Org Mode, come in un qualsiasi altro linguaggio di marcatura o di programmazione supportato dalla chat, se si richiede esplicitamente nel *prompt*.

Inoltre è possibile modificare il formato di *default* da Markdown a Org Mode aggiungendo la seguente stringa al *file* di configurazione: `gptel-default-mode 'org-mode`.

Con questa piccola modifica *gptel* diventa un **formidabile potenziamento di Org Mode ai tempi dell'IA**.


# 6. I comandi fondamentali di gptel

Di seguito riporto alcuni comandi fondamentali, con riserva di futuri approfondimenti.

La pagina <https://gptel.org/manual.html> è il manuale di riferimento di gptel, utile per l'uso quotidiano, la configurazione e l'estensione del pacchetto.

Ecco alcuni modi pratici per usare gptel oltre alla semplice chat:

-   `gptel`: apre un nuovo buffer di conversazione con l'LLM.
-   `gptel-rewrite`: riscrive il testo della regione selezionata, sostituendolo con il risultato generato.
-   `ptel-send`: invia il contenuto al modello e inserisce la risposta nel buffer, normalmente dopo il punto di inserimento (non necessariamente sotto la regione selezionata).
-   `gptel-menu`: Apre il menu interattivo Transient (richiamabile anche con `C-u gptel-send`) per regolare backend, modelli, parametri, system prompt e strumenti prima dell'invio.

Quindi, in breve: `gptel` per conversare, `gptel-rewrite` per modificare testo esistente, `gptel-send` per inviare testo e ricevere una risposta.


# 7. In conclusione

Org Mode e l'intelligenza artificiale rappresentano la perfetta integrazione tra struttura e contenuto, dando vita a un vero e proprio *continuum* operativo.

Laddove Org Mode assolve alla sua finalità ontologica — ordinare il caos del pensiero, gerarchizzare i concetti e dare forma digitale alla conoscenza — l'IA interviene facendo esplodere il potenziamento cognitivo.

Vi ringrazio per l'attenzione.

