---
layout: post
title: "GateWatch: a technical explanation"
date: 2026-12-16 12:00:00+0200
description: How GateWatch monitors LLMs with tiny Boolean circuits over SAE features (draft).
tags: interpretability ai-security
categories: research
giscus_comments: false
related_posts: false
toc:
  sidebar: left
---

> Draft post. The sections marked TODO still need writing. Full details are in the [paper](https://arxiv.org/abs/2611.24619).

## Motivation

Monitoring LLMs with activation probes forces a trade-off between accuracy, interpretability and serving overhead. GateWatch aims to get all three: monitors that are accurate, readable as explicit logic, and almost free to run at inference time.

TODO: expand.

## Method

Each GateWatch classifier is a small Boolean circuit over a few binarized sparse autoencoder (SAE) features. GateWatchServe computes only the SAE features that the circuits need, streams their binary values across layers, and evaluates many classifiers in parallel with lookup tables.

TODO: explain how circuits are built under a gate budget.

## Experiments

On Gemma-2-9B across 24 tasks, GateWatch reaches 80.49% mean test accuracy with about 3.8 SAE features and 3.5 gates per probe, 1.17 points below full 16K-feature SAE probes, with 99.98% less probe memory. In vLLM, 1,000 concurrent classifiers keep 97-98% of baseline throughput.

TODO: add figures.

## Takeaways

TODO: what we learned, limitations and next steps.

Paper: [arXiv:2611.24619](https://arxiv.org/abs/2611.24619)
