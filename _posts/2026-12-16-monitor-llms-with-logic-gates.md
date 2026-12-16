---
layout: post
title: "Can we monitor an LLM with a handful of logic gates?"
date: 2026-12-16 12:00:00+0200
description: The idea behind GateWatch, explained without the paper's notation.
tags: interpretability ai-security efficient-inference
categories: research
giscus_comments: false
related_posts: false
toc:
  sidebar: left
---

LLMs and LLM agents now read private data, call tools and act inside organizations. Someone has to watch what they do. One cheap way to do that is an **activation probe**: a small classifier that reads the model's internal activations, which are computed anyway during inference, and flags unsafe or unwanted behaviour.

In [GateWatch](https://arxiv.org/abs/2611.24619), joint work with [Yaniv David](https://yanivmd.github.io/), we ask how small and how readable such a probe can be. Our answer: on average, **about 3.8 features and 3.5 logic gates**.

## The problem with today's probes

A production system may need many monitors running side by side with the model. Each one has to be:

- **accurate** enough to act on,
- **small** enough to sit next to hundreds of other monitors,
- **fast** enough not to slow down serving, and
- **interpretable** enough that you can explain and debug its decisions.

Existing probes give up at least one of these. Linear and MLP probes on raw activations can be accurate, but their inputs are dense vectors with no human meaning, and their full-width weights add up when you deploy many of them. Probes on **sparse autoencoder (SAE)** features use inputs that often have readable descriptions, but they usually combine those features additively. An additive rule over many features is still hard to read, and it cannot express some simple interactions, such as "exactly one of these two concepts is present".

## A probe that is a circuit

A GateWatch probe turns a handful of SAE features into **bits**. A feature either fires (its activation is above the SAE's threshold) or it does not. Because the signal does not always show up at the last token, each feature gives three bits:

- **Last:** did it fire at the final token?
- **Any:** did it fire anywhere in the input?
- **Count2:** did it fire at least twice?

The probe's entire decision rule is then a tiny Boolean circuit over these bits, built from AND, OR, NOT and XOR gates. Here is a real one, for detecting 5-star Amazon reviews:

<figure>
  <img src="{{ '/assets/img/gatewatch/teaser.png' | relative_url }}" alt="A GateWatch circuit for 5-star reviews, and mean accuracy versus memory per probe" style="width: 100%; max-width: 560px; display: block; margin: auto; background: white; border-radius: 8px;">
  <figcaption style="text-align: center;">(a) A complete GateWatch probe. A review is 5 stars <i>unless</i> it shows repeated frustration AND (accountability OR (negative claims AND service problems)). (b) Averaged over 24 tasks, GateWatch comes close to the full SAE probe in accuracy with 4,380× less memory.</figcaption>
</figure>

You can read that rule out loud. That is the point.

## How a probe is built

<figure>
  <img src="{{ '/assets/img/gatewatch/builder_fig.png' | relative_url }}" alt="GateWatchBuilder pipeline: extract features, select, construct, validate, package" style="width: 100%; display: block; margin: auto; background: white; border-radius: 8px;">
</figure>

GateWatchBuilder runs labelled data through the LLM and its SAEs, turns the features into bits, keeps the most useful few, and then builds a circuit under a gate budget in one of three ways:

- **Compile** trains a logistic regression over the binary features, turns its rounded decision rule into an equivalent Boolean circuit with hardware logic synthesis, and prunes it against validation accuracy until it fits the budget.
- **Search** looks for a compact Boolean expression directly, using symbolic regression.
- **Train** learns the circuit with differentiable logic gate networks.

No method wins everywhere. Search gives the most accurate compact probe on 12 of the 24 tasks, Compile on 8 and Train on 4, so GateWatch keeps all three and picks per task.

## How it is served

<figure>
  <img src="{{ '/assets/img/gatewatch/serving_fig.png' | relative_url }}" alt="GateWatchServe: extract features as each layer runs, track them across tokens, and look up each probe's truth table" style="width: 100%; display: block; margin: auto; background: white; border-radius: 8px;">
</figure>

GateWatchServe runs inside vLLM. As each selected layer executes, it projects the hidden states onto **only the SAE encoder rows the probes need**, not the whole 16K-feature dictionary. It updates the Last, Any and Count2 bits as tokens arrive, and evaluates every probe as a small **lookup table**. We call this layer streaming: hidden states are used as their layer runs and are never stored. Only firing bits and small counters persist, and each feature is computed once and shared by all probes.

## Results

On Gemma-2-9B with Gemma Scope SAEs, across 24 tasks:

- **80.49%** mean test accuracy, only **1.17 points** below full 16K-feature SAE probes (81.66%);
- GateWatch **matches or beats** the SAE probe on **10 tasks**;
- **99.98%** less probe memory;
- inside vLLM, **1,000 concurrent** multi-layer, multi-token probes keep **97–98%** of baseline throughput and **99.8%** of KV-cache capacity.

Readable rules also surface things dense probes hide: inspecting the circuits revealed **dataset shortcuts** that would be hard to spot in a dense probe.

## What's next

We see explicit logic over sparse features as a practical bridge between interpretability research and the memory and latency limits of real LLM monitoring. Next steps include selecting features jointly rather than one at a time, pairwise features, and real-time, real-world datasets.

Read the full paper: [arXiv:2611.24619](https://arxiv.org/abs/2611.24619).
