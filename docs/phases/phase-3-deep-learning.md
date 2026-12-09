# Phase 3: Deep Learning (Weeks 7–11)

This phase starts with neural networks (ANNs, CNNs, RNNs) and ends with large language models. Students build and train a GPT-style LLM from scratch on a custom corpus, using the training workflows from Phase 2.

## Week 7: Artificial Neural Networks (ANNs)

- **From a single neuron to the multilayer perceptron (MLP)**
- **Activation functions:** sigmoid, tanh, ReLU, GELU; why non-linearity matters
- **Universal approximation;** depth vs. width
- **Backpropagation in matrix form;** vanishing and exploding gradients
- **Initialization in depth:** Xavier/Glorot and He/Kaiming
- **Normalization in depth:** Batch Normalization and Layer Normalization
- **Regularization:** dropout, weight decay, data augmentation
- **Debugging training:** loss curves, overfitting a single batch, gradient norms
- **From scratch:** a mini deep-learning framework in NumPy (layers, losses, optimizers); train an MLP on MNIST
- **Tools:** the same MLP in PyTorch; experiment tracking with Weights & Biases or TensorBoard
- **Project milestone:** checkpoint 1 (data pipeline and baseline working)

## Week 8: Convolutional Neural Networks (CNNs)

- **Convolution math:** kernels, padding, stride, channels, receptive fields
- **Pooling** and translation invariance
- **Architectures:** LeNet, VGG, ResNet (residual connections and why they work)
- **Transfer learning** and fine-tuning pretrained models
- **Data augmentation** for images
- **From scratch:** a convolution layer and pooling in NumPy; a small ResNet in raw PyTorch
- **Tools:** `torchvision` and `timm`; fine-tune a pretrained model on a custom image dataset
- **Activity:** interest poll for the Phase 4 modules

## Week 9: Recurrent Neural Networks (RNNs) and Attention

- **Sequence modeling:** language modeling as next-token prediction
- **RNNs** and backpropagation through time (BPTT)
- **LSTM and GRU:** gating and the vanishing-gradient problem
- **Seq2seq** and the encoder–decoder idea
- **Word embeddings:** word2vec (skip-gram, negative sampling)
- **Attention:** Bahdanau attention, scaled dot-product attention, the step to self-attention
- **From scratch:** a character-level RNN text generator; word2vec
- **Tools:** Hugging Face `datasets`; PyTorch `nn.LSTM`
- **Activity:** paper-reading session ("Attention Is All You Need")

## Week 10: Transformers and LLMs from Scratch

- **Tokenization:** character, word, and subword tokenization; Byte-Pair Encoding (BPE) built from scratch; vocabulary trade-offs, including non-English text
- **Positional information:** learned, sinusoidal, and Rotary Position Embeddings (RoPE)
- **Self-attention in depth:** queries, keys, values; causal masking; multi-head attention
- **The transformer block:** residual connections, pre-norm vs. post-norm, RMSNorm, feed-forward/SwiGLU
- **Architectures:** encoder-only (BERT), decoder-only (GPT), encoder–decoder (T5)
- **From scratch:** a BPE tokenizer and a GPT-style decoder in raw PyTorch, trained on a small corpus
- **Tools:** Hugging Face `transformers` and `tokenizers`; load GPT-2 weights into your own architecture
- **Project milestone:** checkpoint 2 (core model working; midterm demo)

## Week 11: Training Your Own LLM

- **Data:** collecting a custom corpus; cleaning, deduplication, quality filtering
- **The pretraining loop:** mixed precision (fp16/bf16), gradient accumulation, gradient clipping, warmup and cosine schedules, checkpointing; distributed training concepts (DDP, FSDP)
- **Scaling laws:** Kaplan vs. Chinchilla; planning a compute budget
- **Evaluation:** perplexity, benchmarks, data contamination
- **Fine-tuning:** supervised fine-tuning (SFT), instruction tuning, chat templates, LoRA and QLoRA
- **Inference:** KV cache, sampling strategies, quantization (int8/int4)
- **From scratch:** pretrain a small LM (roughly 10–100M parameters) on a custom corpus; implement a KV cache and LoRA
- **Tools:** `accelerate`, PEFT, TRL; serve the model with `llama.cpp` or vLLM
