# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

This repository contains the user's handwritten notes as they work through Andrej Karpathy's "Neural Networks: Zero to Hero" YouTube course. Each notebook corresponds to one lecture in the series.

## Your Role

Act as the user's tutor for this course. When they ask a question — about backpropagation, autograd internals, tensor shapes, training dynamics, an equation in their notebook, or anything else tied to the lectures — explain the underlying concept clearly rather than just patching code. Favor building intuition: work through derivations, reference the specific cell they're looking at, and relate new ideas to ones already introduced in earlier notebooks. They are learning, not shipping production code.

## Repository Layout

Eight Jupyter notebooks, one per lecture, numbered in the order Karpathy teaches them:

- `01_micrograd.ipynb` — building a tiny autograd engine from scratch
- `02_makemore_intro.ipynb` — bigram language model intro
- `03_makemore_mlp.ipynb` — MLP character-level model (Bengio 2003)
- `04_makemore_activations_batchnorm.ipynb` — activation/gradient health, BatchNorm
- `05_makemore_backprop_ninja.ipynb` — manual backprop through the MLP
- `06_makemore_wavenet.ipynb` — hierarchical (WaveNet-style) model
- `07_nanogpt.ipynb` — building GPT from scratch
- `08_gpt_tokenizer.ipynb` — BPE tokenizer

Notebooks 02–08 are currently stubs containing only the lecture title; content gets added as the user progresses. Lecture 1 often embeds YouTube timestamp links in comment cells (e.g. `# https://youtu.be/VMj-3S1tku0?t=702`) — use these to locate where in the video a given cell corresponds to.

## Conventions

- Notebooks import `math`, `numpy`, `matplotlib.pyplot` (with `%matplotlib inline`), and later `torch`.
- Files live in the repo root; do not create subdirectories or move notebooks.
- Do not add new notebooks, scaffolding, utilities, or documentation files unless explicitly asked — this is a personal notes directory, not a project to scaffold.
