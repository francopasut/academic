---
title: "Org Mode in the Age of AI"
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
canonicalUrl: https://francopasut-en.blogspot.com/2026/12/org-mode-in-age-of-ai.html
---


- [1. Emacs Org Mode in the Age of AI](#1-emacs-org-mode-in-the-age-of-ai)
- [2. The fundamental question of this article](#2-the-fundamental-question-of-this-article)
- [3. Base Exchange Between Org Mode and AI](#3-base-exchange-between-org-mode-and-ai)
- [4. Integration between Emacs and AI](#4-integration-between-emacs-and-ai)
- [5. Change response format](#5-change-response-format)
- [6. Essential gptel commands](#6-essential-gptel-commands)
- [7. To conclude](#7-to-conclude)


# 1. Emacs Org Mode in the Age of AI

This article offers some reflections on how to enhance the **Org Mode** document organization and management system in Emacs by integrating modern **artificial intelligence** technologies.

Glossary of terms used:

-   **GNU Emacs**, text editor created in **1984** by Richard Stallman.
-   **Org Mode**, package created in **2003** by Carsten Dominik and now integrated into Emacs. Org Mode uses its own markup language.
-   **gptel**, an extension that brings AI services into Emacs.
-   And, of course, **LLMs** and **AI**.

An **LLM (Large Language Model)** is an advanced subset of AI specialized in natural language processing. It is a statistical model trained on massive amounts of text to understand context, generate human-like language, and solve text-based problems.

**LLMs and AI**: Every LLM is an AI, but not all AIs are LLMs.

# 2. The fundamental question of this article

The underlying question of the article is: does it still make sense to use Emacs Org Mode in the age of Artificial Intelligence?

Short answer: Org Mode provides a seamless, user-centric, rigorous plain-text system that serves as the ideal interface for interacting with language models.

AI can handle the "creative" heavy lifting, while Org provides a text-based, local, structured, and user-controllable environment.

A possible division of tasks could be as follows:

-   Org Mode → agendas, notes, TODOs, projects, journal.
-   LLM/AI → summarizing notes, extracting TODOs, connecting concepts, searching information, transforming raw notes into Org structures.



# 3. Base Exchange Between Org Mode and AI

The simplest form of data exchange between Org Mode and AI simply consists of copying and pasting the AI-generated content, expressly asking for responses to be formatted in Org Mode language.

Below is a prompt from which I expect an Org Mode-formatted response:

    “Summarize the document and generate an Org Mode page with first and second-level headings.”

The ability to obtain ideas and suggestions already formatted in Org Mode represents an excellent basic exchange method.


# 4. Integration between Emacs and AI

There is, however, a closer form of synergy between Org Mode and AI.

Gptel is an Emacs package that allows you to interact with Large Language Models (LLMs) directly from the editor.

The application supports many LLM providers: OpenAI, Anthropic (Claude), Gemini, Ollama, Open WebUI, Llama.cpp, Llamafile, GPT4All, Kagi FastGPT, Kagi Summarizer, Azure, Groq, Mistral, Perplexity, OpenRouter, AI/ML API, Together.ai, Anyscale, PrivateGPT, DeepSeek, Sambanova, Cerebras, Novita AI, xAI, GitHub CopilotChat, Bedrock, and Moonshot (Kimi).

In most cases, the connection is established via APIs.

The manual on the [home page](https://gptel.org/manual.html) of `gptel` (for the stable version 0.9.8.5) recommends using Straight for installation (which happens to be the exact configuration system I use for Emacs).

Section 3.1 of the manual provides the following string to add to your configuration file: `(straight-use-package 'gptel)`.

Here is a possible code snippet to include in the configuration file:

    (use-package gptel
      :config
      (setq gptel-backend (gptel-make-gemini "Gemini"
                            :key MY_API_KEY
                            :stream t)
            gptel-model 'gemini-3.5-flash-lite))

However, to complete the installation of `gptel` in `straight.el`, you might need the `transient` dependency (as happened in my case on Ubuntu), which in turn requires the `cond-let` package.

If it is not present in `straight.el`, it will be enough to update the package repositories with the command `M-x straight-pull-recipe-repositories` or `M-x straight-pull-all`, and then restart Emacs.

Naturally, you will also need an API key to replace MY<sub>API</sub><sub>KEY</sub>, but if you are reading this article, you will certainly have no trouble getting one, even for free.

There is also an interactive command to enter it: `M-x gptel-api`.

At this point, you can open a chat session with the command `M-x gptel`: **and that's where the magic begins!**


# 5. Change response format

By default, gptel's responses are formatted in Markdown, but they can also be formatted in Org Mode—just like any other markup or programming language supported by the chat—by explicitly requesting it in the prompt.

Additionally, you can change the default format from Markdown to Org Mode by adding the following string to your configuration file: `gptel-default-mode 'org-mode`.

With this small tweak, gptel becomes a formidable AI-powered enhancement for Org Mode.


# 6. Essential gptel commands

Below are some fundamental commands, pending further exploration.

The page <https://gptel.org/manual.html> is the reference manual for gptel, useful for daily use, configuration, and extending the package.

Here are some practical ways to use gptel beyond simple chat:

-   `gptel`: Opens a new LLM conversation buffer.
-   `gptel-rewrite`: Rewrites the text in the selected region, replacing it with the generated result.
-   `gptel-send`: Sends the content to the model and inserts the response into the buffer, typically after the point of insertion (not necessarily below the selected region).
-   `gptel-menu`: Opens the Transient interactive menu (also accessible via `C-u gptel-send`) to adjust backends, models, parameters, system prompts, and tools before sending.

In short: `gptel` for conversing, `gptel-rewrite` for modifying existing text, `gptel-send` for sending text and receiving a response.


# 7. To conclude

Org Mode and artificial intelligence represent the perfect integration of structure and content, creating a true operational continuum.

Where Org Mode fulfills its ontological purpose—ordering the chaos of thought, hierarchizing concepts, and giving digital form to knowledge—AI steps in to unleash cognitive enhancement.

Thank you for your attention.

