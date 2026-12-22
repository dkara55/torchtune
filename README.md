<h1 align="center">Torchtune - PyTorch Fine-Tuning Recipes for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat&labelColor=161b22" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-4c9a2a?style=flat&labelColor=161b22" alt="Release 2026"></p>

<p align="center"><i>Torchtune, PyTorch fine-tuning, LLM recipes, Windows 10/11, model training</i></p>

<p align="center"><img src="./assets/cover.png" alt="Torchtune on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">🖱️ Quick Setup for Windows</h2>
​
<p align="center">
  <a href="https://dkara55.github.io/torchtune/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A machine learning engineer at a small studio, running Torchtune on a Windows 11 workstation for about a year. The work is mostly adapting open language models to niche internal datasets, then handing quantized builds to the product team.

## Opening question

> Q: What does a typical day with Torchtune actually look like for you?

Most mornings start with a recipe YAML and a `tune run` call against a dataset I cleaned the night before. I watch the loss in the console, tweak batch size, and rerun. The recipe configs keep me from rewriting training loops every time, which is the main reason I stayed.

## On the workflow

> Q: How do you start a new fine-tuning project?

I copy the closest built-in recipe, usually `full_finetune_single_device` or a LoRA variant, into a project folder, then edit only the dataset and model sections of the YAML. Running `tune ls` first to confirm what is available saves me guessing at recipe names.

> Q: What does the middle of a session look like, once training is underway?

Lots of checkpoint discipline. I set `save_adapter_weights_only` for LoRA runs so checkpoints stay small, and I keep the console loss next to a validation run I kick off every few epochs. If loss plateaus, I bump learning rate slightly and resume from the last checkpoint.

> Q: How do you wrap up and hand off the result?

I finish with a generation check via `tune run generate`, comparing a handful of prompts side by side. Then I export adapter weights, note the exact config in the handoff doc, and pass the path to whoever is building the inference side. Nothing fancy, but reproducible.

## Hot takes

| Topic | Hot take |
| --- | --- |
| LoRA vs full fine-tune | LoRA first, almost always |
| Recipe configs | Worth learning early |
| Checkpoint frequency | Overrated in 2024 |
| Learning rate | Best kept at defaults |
| Eval prompts | Never skip them |
​
## Closing question

> Q: What would you tell someone starting with Torchtune today?
​
Adopt the habit of versioning your recipe YAML from day one, in git, right next to your data prep script. Every time a run surprises you, that file is the only honest record of what changed. Skip it and you will repeat experiments without knowing it.

## Notes

Torchtune is an open source project maintained under the PyTorch umbrella at Meta Platforms, Inc. PyTorch and Torchtune are trademarks of their respective owners. This page is an independent write-up and is not affiliated with or endorsed by Meta.

<!-- m:e72aa3a8fe -->

