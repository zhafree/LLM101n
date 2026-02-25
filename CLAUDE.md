# LLM101n — Let's build a Storyteller

This repository contains the curriculum and source code for **LLM101n**, a course on building a Storyteller AI Large Language Model (LLM) from scratch.

## Project Overview

The course builds a Storyteller LLM end-to-end — from basics to a functioning web app — using Python, C, and CUDA with minimal prerequisites.

## Repository Structure

- `README.md` — Course syllabus and overview
- `llm101n.jpg` — Header image

> The course is under active development by [Eureka Labs](https://eurekalabs.ai).

## Syllabus

- Chapter 01 **Bigram Language Model** (language modeling)
- Chapter 02 **Micrograd** (machine learning, backpropagation)
- Chapter 03 **N-gram model** (multi-layer perceptron, matmul, gelu)
- Chapter 04 **Attention** (attention, softmax, positional encoder)
- Chapter 05 **Transformer** (transformer, residual, layernorm, GPT-2)
- Chapter 06 **Tokenization** (minBPE, byte pair encoding)
- Chapter 07 **Optimization** (initialization, optimization, AdamW)
- Chapter 08 **Need for Speed I: Device** (device, CPU, GPU)
- Chapter 09 **Need for Speed II: Precision** (mixed precision training, fp16, bf16, fp8)
- Chapter 10 **Need for Speed III: Distributed** (distributed optimization, DDP, ZeRO)
- Chapter 11 **Datasets** (datasets, data loading, synthetic data generation)
- Chapter 12 **Inference I: kv-cache** (kv-cache)
- Chapter 13 **Inference II: Quantization** (quantization)
- Chapter 14 **Finetuning I: SFT** (supervised finetuning SFT, PEFT, LoRA, chat)
- Chapter 15 **Finetuning II: RL** (reinforcement learning, RLHF, PPO, DPO)
- Chapter 16 **Deployment** (API, web app)
- Chapter 17 **Multimodal** (VQVAE, diffusion transformer)

## Development Guidelines

- Code will be written in Python, C, and CUDA.
- Each chapter will have its own directory with standalone, well-commented source files.
- Prefer clarity over cleverness — this is an educational codebase.
- Avoid external dependencies where possible; implement from scratch to aid understanding.
