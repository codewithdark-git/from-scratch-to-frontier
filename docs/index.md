# From Scratch to Frontier

**An on-campus course in AI/ML engineering and research, from first principles to frontier models.**

- **Format:** On-campus · 14 weeks · 3–4 credit hours per week
- **Status:** Draft v0.2. The plan will be refined as the course takes shape.

---

## Course philosophy

Every major concept is taught twice:

1. **Build it from scratch.** Students implement it in plain Python and NumPy (later raw PyTorch) to understand the math and the mechanics.
2. **Use it like an engineer.** Students then use the production library or framework (scikit-learn, PyTorch, Hugging Face, and so on) and compare it with their own version.

By the end, students should be able to read a paper, implement it, train it, evaluate it, ship it inside a working system, and explain the trade-offs.

## Course structure at a glance

| Phase | Weeks | Focus |
|---|---|---|
| [**1. Foundations**](phases/phase-1-foundations.md) | 1–3 | Python, scientific computing, math for AI |
| [**2. Machine Learning**](phases/phase-2-machine-learning.md) | 4–6 | Linear and logistic regression in depth: backpropagation, optimization algorithms, initialization, normalization |
| [**3. Deep Learning**](phases/phase-3-deep-learning.md) | 7–11 | ANNs, CNNs, RNNs, then transformers and LLMs built and trained from scratch |
| [**4. Other Models and Topics**](phases/phase-4-specializations.md) | 12–13 | Modules chosen by student interest: image models, video models, advanced LLMs, agentic AI, speech, multimodal |
| [**5. Showcase**](phases/phase-5-showcase.md) | 14 | Project presentations, case study and project submission, awards |

```mermaid
flowchart LR
    P1["<b>1. Foundations</b><br/>Weeks 1–3<br/>Python · Math for AI"] --> P2["<b>2. Machine Learning</b><br/>Weeks 4–6<br/>Linear & logistic regression"]
    P2 --> P3["<b>3. Deep Learning</b><br/>Weeks 7–11<br/>ANN · CNN · RNN · LLMs"]
    P3 --> P4["<b>4. Other Models</b><br/>Weeks 12–13<br/>Image · Video · Agents · ..."]
    P4 --> P5["<b>5. Showcase</b><br/>Week 14<br/>Presentations & awards"]
```

## Learning outcomes

By the end of the course, students will be able to:

1. Write clean, tested, vectorized Python for data and model work.
2. Derive and implement core ML algorithms from first principles: losses, gradients, backpropagation, optimizers, initialization, and normalization.
3. Build, train, and debug deep neural networks (ANNs, CNNs, RNNs) and explain why they work or fail.
4. Implement a GPT-style transformer from scratch, pretrain it on a custom corpus, and fine-tune it.
5. Apply deep learning to a specialized area of their choice, such as image models, video models, agentic AI, or advanced LLMs.
6. Run a project end to end, from idea to case study, and present it to a technical audience.

## Weekly session format (suggested)

Each week is **one combined session** of 3 or 4 hours.

| Session length | Lecture (theory) | Break | Lab (build) | Activity and project time |
|---|---|---|---|---|
| 3 hours | 1.5 hr | 10 min | ~1 hr 20 min | Folded into the lab; labs finish as homework |
| 4 hours | 1.5 hr | 10–15 min | 1.5 hr | ~45 min: in-class activity, paper discussion, project stand-ups |

Each session covers:

- **Lecture:** concepts, math, intuition
- **From-scratch lab:** implement the core idea without high-level libraries
- **Engineering lab:** the same idea with production tools
- **In-class activity:** quiz, paper discussion, whiteboard derivation, or a short pair-programming challenge (counts toward participation)
- **Reading:** one or two chapters or papers

## Evaluation in one line

The course is graded mainly on a **project** (individual or teams of up to three) with a **case study** and a **final presentation**. Labs and class participation make up the rest. See [Assessment](assessment.md) and [Projects](projects.md).
