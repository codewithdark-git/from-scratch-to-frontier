# Phase 4: Other Models and Topics (Weeks 12–13)

This phase follows students' interests. A poll in Week 8 decides which modules run; instructors run two or three of them, in parallel or in sequence depending on staffing. Each student follows the module closest to their project.

Every module keeps the course pattern: **Week 12** covers foundations and a from-scratch build, and **Week 13** covers state-of-the-art tools and bringing the topic into the student's project.

**Project milestone:** checkpoint 3 (Week 12). **Activity:** case study clinic and rehearsal presentations (Week 13).

## Module menu

### A. Image models
- Vision Transformers (ViT), CLIP and contrastive learning
- Generative models: autoencoders, VAEs (ELBO, reparameterization trick), GANs
- Diffusion models: the forward and reverse process (DDPM), U-Net, latent diffusion, classifier-free guidance
- **From scratch:** a ViT and a small DDPM. **Tools:** Hugging Face `diffusers`; image generation and editing

### B. Video models
- Video understanding: 3D CNNs, video transformers, temporal modeling
- Video generation: diffusion transformers (DiT), temporal consistency
- World models (overview)
- **From scratch:** a video classifier on short clips. **Tools:** pretrained video models

### C. Advanced LLMs
- Alignment: RLHF (reward models, PPO overview), Direct Preference Optimization (DPO), GRPO
- Reasoning models and reinforcement learning with verifiable rewards
- Mixture of Experts, long-context techniques, state-space models (Mamba), distillation
- **From scratch:** DPO on a small preference dataset. **Tools:** TRL, Unsloth

### D. Agentic AI
- LLM APIs, prompting, and structured outputs
- Retrieval-augmented generation (RAG): embeddings, vector search, chunking, reranking
- Tool use, the agent loop (ReAct), memory, Model Context Protocol (MCP)
- Multi-agent orchestration, evaluation, and safety (including prompt injection)
- **From scratch:** an agent loop and a RAG system without frameworks, powered by your own Week 11 model. **Tools:** LangGraph or an agent SDK

### E. Speech and audio
- Audio representations: spectrograms, mel features, audio tokenizers
- Speech recognition (Whisper-style encoder–decoder) and text-to-speech
- **From scratch:** a small keyword-spotting model. **Tools:** fine-tune a pretrained ASR model

### F. Multimodal models
- Vision-language models (LLaVA-style): connecting an image encoder to an LLM
- Multimodal pretraining and instruction tuning
- **From scratch:** attach a vision encoder to your Week 11 LLM. **Tools:** open vision-language models

New modules can be added as student interests and the field evolve.
