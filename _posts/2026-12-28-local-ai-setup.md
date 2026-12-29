---
layout: post
title: "Setting Up Local AI: A Beginner-Friendly Guide"
---

**[Blog is Work in Progress]**

## Introduction

December 2026 was a great time for Local AI tinkerers, Alibaba released [Qwen 4](https://www.alibabagroup.com/en-US/document-2060139246777270272), Meta released [Muse Glimmer 1.5](https://research.meta.ai/blog/muse-glimmer-1-5) and Mistral released [Mistral 5 Nano](https://mistral.ai/news/mistral-5/) - the benchmarks for all these models show that they've pushed the capabilities of these models beyond what was possible a few months ago. It was exciting to set up my hardware and software to serve all these models on my home network. However, I had to research through several materials online and ask around on Reddit to get everything ready and I wished there was a simpler tutorial - so here's my attempt to create that. 

This article assumes you've bought your hardware to run AI locally, and maybe even tried out [Ollama](https://ollama.com/) or [LM Studio](https://lmstudio.ai/) and run a local model. So, what do you do next? You'd probably want it to re-search information from the Internet for you or you want it as a coding agent or you'd like to access your local AI server from across the house through your laptop or you found an amazing App that uses AI and want to connect it to your machine or just all of the above. 

A lot of the materials on-line were for a Ubuntu based Linux distro or Mac OS, my guide should work for Linux and most of it for Mac OS too. Let's first start with some background

### Hardware

- You'd need 2 important things to run Local AI - a good GPU (either discrete or integrated) and fast RAM
- The GPU does all the computation needed to run AI and the RAM stores all the weights of the model
- My configuration is an [Nvidia RTX 5090](https://www.nvidia.com/en-us/geforce/graphics-cards/50-series/rtx-5090/) with 32GB VRAM running [Ubuntu 26.04](https://ubuntu.com/)
- If you're looking to buy hardware, I've done my fair share of research on it too and will write about it and share a blog here soon.

### Inference Engine and Harnesses

An inference engine is what runs your downloaded model on your local hardware and there are several of them to choose from - [llama-cpp](https://llama.app/), [vLLM](https://vllm.ai/), [Basalt](https://basaltllm.com/) and [muse-inference](https://github.com/meta-models/muse-inference) to name a few. And then there are apps like [Ollama](https://ollama.com/) and [LM Studio](https://lmstudio.ai/) that add a layer of convenience on top of an inference engine.

Most, if not all, inference engines provide something called an "**OpenAI-compatible APIs**" -these APIs provide a way for another software to request a response from the model. Apps or harnesses that use AI communicate with your local model using this API. 

The diagram below shows how a typical stack looks like -

![Local AI Stack]({{ "/assets/images/local-ai-stack.svg" | relative_url }})

Now, if all you want to do is run a model and chat with it, you can do that very easily with Ollama and LM Studio. If you also want a harness that does more, ollama also shares ways to launch the harness with a one line command.

```bas
ollama launch opencode --model qwen4
```

For a while, that was all I did. But if you're like me, you'll soon want more from your expensive hardware. Here's everything I wanted as my next step 

- Serve Muse Glimmer 1.5 and Qwen 4 as fast as my hardware allows without much loss in accuracy. For this, I chose to setup Basalt as it's built specifically for Nvidia GPUs, it supports NVFP4 and provides significant speed-ups in both Prefill (the part of inference that reads your prompt and all of the input documents) and Decode (the part that generates outputs)
- Have this model served to all the devices on my Home WiFi, so both my wife and I can use it on our laptops and phones. You could potentially set up service over the Internet too, but I know nothing about software security vulnerabilities and hence decided to only serve it on devices on my WiFi for now. 
- Configure a coding agent on both our laptops and the desktop to make it access the models through OpenAI-compatible endpoints. I use Claude Code and Codex at work and OpenCode is apparently the easiest one to transition to, so that's what I chose. 
- Configure a chat client for our laptops and phones that can not just chat but also search the Internet whenever a query needs it. I chose OpenWebUI - a light-weight client that can be installed as PWA Apps on the phone and stores chat history for multiple accounts.
- Start everything automatically when I start my desktop
- Lastly, as a precautionary step, reduce my GPU's maximum power limit so it can run cool (read less-hot) on long agentic tasks.

## Basalt - Inference Engine

## OpenCode -  Coding Harness

## OpenWebUI - A Chatbot

## Wrapping Up

