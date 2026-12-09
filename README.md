# From Scratch to Frontier

An on-campus course in AI/ML engineering and research, from first principles to frontier models. Over 14 weeks, students go from Python basics to building and training their own large language models from scratch.

**Course site:** https://codewithdark-git.github.io/from-scratch-to-frontier/

## Structure

| Phase | Weeks | Focus |
|---|---|---|
| 1. Foundations | 1–3 | Python, scientific computing, math for AI |
| 2. Machine Learning | 4–6 | Linear and logistic regression in depth: backpropagation, optimization, initialization, normalization |
| 3. Deep Learning | 7–11 | ANNs, CNNs, RNNs, then transformers and LLMs built and trained from scratch |
| 4. Other Models and Topics | 12–13 | Modules chosen by student interest: image, video, advanced LLMs, agentic AI, speech, multimodal |
| 5. Showcase | 14 | Project presentations, submissions, awards |

Every concept is taught twice: first built from scratch, then used with production tools. Students are graded mainly on a project (individual or teams of up to three) with a case study and a final presentation.

## Repository layout

```
docs/                 Course site content (published with GitHub Pages)
  index.md            Overview
  phases/             Week-by-week plan for each phase
  assessment.md       Grading, milestones, awards
  projects.md         Project requirements and case study structure
  resources.md        Books, papers, compute
mkdocs.yml            Site configuration
```

Weekly materials (slides, notes, labs) will be added as the course is developed.

## Preview the site locally

```bash
pip install mkdocs-material
mkdocs serve
```

Then open http://127.0.0.1:8000.

## License

- **Course content** (text, slides, notes, figures): [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE-CONTENT). You may share and adapt it, including commercially, as long as you give credit.
- **Code** (labs, notebooks, scripts, examples): [MIT License](LICENSE).
