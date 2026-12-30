# AGENTS.md — CookbookPyCode

> Repository-wide guidance for contributors and coding agents. This **public** repository is a collection of example notebooks, setup guides, teaching experiments and small demonstration data. It is **not** a universal executable product, model service, data warehouse, or the [Agents Cookbook](https://github.com/Hugloss/agentsCookbook) canonical skill-prompt catalog.

## Mission and actual source layout

This repository collects inspectable Python/Jupyter educational examples. Each notebook may use its own libraries, sample data, execution environment and hardware; examples in different topic directories are not a single integrated runtime.

| Directory | Owns | Review boundary |
| --- | --- | --- |
| `ai_anonymizer/` | Tutorials for personal-data masking/anonymization and related NLP libraries | Synthetic text and authorized fixtures only; no real person's data |
| `ai_install_setup/`, `win_setup/` | Host/WSL/Linux/Python/CUDA/proxy installation guides and notebook demos | Validate documented versions/commands; do not modify user machine or OS automatically |
| `ai_llm/`, `tokenizer/`, `text_classification/`, `text_processing/` | Model/tokenizer examples and exploratory comparisons | No hidden model downloads, provider credentials or unqualified performance claims |
| `datasets/`, `generate/`, `image_processing/` | Small dataset/visualization/generation examples | No bulk publisher datasets, unlicensed assets or disguised privacy-sensitive fixtures |
| `math/`, `basics/`, `utils/` | Independent pedagogical Python calculations, snippets and helper experiments | Avoid replacing correct exact arithmetic with unsafe floating-point approximations |
| `crawlers/`, `pcap_analyze/` | Bounded network/data inspection examples | Respect website, network and capture permissions; no arbitrary scraping or private traffic |
| `dockerfiles/` | Example container definitions and local configuration templates | Never execute untrusted privileged builds or commit live secrets |
| `_data/resource/`, `_data/texts/` | Existing illustrative sample files referenced by notebooks | No new identity documents, real private IDs, student/patient content or unclear licensed media |
| `win_setup/verify_docs.py`, `.github/workflows/wsl-docs.yml` | WSL documentation and example syntax/link validation | Does not certify Docker/CUDA working on every platform |

There is currently **no general root README or single project `pyproject.toml`**, and no required unified dependencies. Do not invent one heavyweight install just to edit a markdown guide or one Jupyter notebook.

## Notebook development and reproducibility

1. Scope work to the **one** notebook/tutorial and its documented prerequisites. Identify its Python/runtime version, libraries, downloaded models, data sources, expected output and platform. Do not silently update unrelated notebooks or assume they share a virtual environment.
2. Prefer code that runs with the smallest practical dependency set. Expensive PyTorch, CUDA, TensorRT, deep-learning model files and external APIs should be explicit optional *notebook-specific* steps, not import-time actions or global requirements.
3. Keep tutorial execution under manual user control. A notebook cell must not unexpectedly download multi-GB models, crawl a service, submit real input to a provider, rewrite system settings or launch a container/daemon without an explicit warning and choice.
4. Preserve reproducibility where possible: deterministic seeds, representative small synthetic fixtures, exact model ID/revision, package versions, platform/hardware notes and evaluation denominators. Mark non-deterministic GPU results and dependency-specific changes.
5. Do not commit volatile Jupyter execution metadata, large cell outputs, hidden credentials, full downloaded datasets, temporary prompts or generated model weights. Use cleared/brief approved examples and external pointers for large content.
6. **Privacy over convenience:** anonymization examples should use fictional data. An automatic PII detector is not proof that released content is anonymous; review for residual direct and indirect identifiers before publishing.
7. Prefer fictional examples and ordinary public references for private learning. Check actual access restrictions and reuse applicable permission and attribution evidence. Resolve training, publication or redistribution conditions before the corresponding use.
8. Explain simplified/educational assumptions and true limitations. A notebook that shows one result is not scientific evidence of superiority or security; compare on independently held-out data when making measured claims.
9. Keep changes local to the example. Update the instructions a reader uses if a command, dependency or output changes. Avoid maintaining unused notebook variants.

## Model, data and security safeguards

- **Public repository:** do not add actual passport/license cards, personal addresses, private workplace documents, private poker tables, patient/student records, credentials, secret tokens, API responses with identifiers or unredacted packet captures. Existing sample assets are not a blanket right to add more.
- Notebook output and metadata can leak local usernames, absolute paths, environment variables and API keys. Strip these before committing; do not include real provider outputs in public reviews.
- Python/PyTorch/CUDA images and models can execute arbitrary native code or require GPU drivers. Use trusted pinned sources, avoid `sudo` by default, and distinguish verified local setup from illustrative commands.
- Store actual large datasets, trained weights and experiment archives **outside Git**, with rights, immutable hash and recovery location. A script that generates synthetic examples is not a data catalog or a license-granting service.
- For network crawlers and packet captures, require permission from the system owner. Bound requests and output sizes, redact private content, and avoid automation that circumvents rate limits/authentication.
- Do not introduce background tasks, paid account calls, persistent local services or hosted training jobs as implicit installation steps.

## Relationship to agent tooling and evaluation

This repository teaches Python/data tools. [agentsCookbook](https://github.com/Hugloss/agentsCookbook) owns portable reviewer/agent methodology, [EvalShot](https://github.com/Hugloss/EvalShot) owns independent evaluation, and [Hashmarks](https://github.com/Hugloss/Hashmarks) owns repository observation. Do not copy or fork their libraries here merely to explain one notebook; link to the canonical source when relevant. A model evaluation notebook is a domain demonstration, not the independent owner of those projects' benchmark/oracle data.

## Local checks and cost discipline

Use the owning notebook's explicitly documented environment. For WSL/setup documentation, the existing verifier runs without launching Docker or downloading model data:

```sh
python3 win_setup/verify_docs.py
```

For a Python notebook, validate syntax and execute only **safe, bounded cells** in an isolated environment with synthetic inputs. Do not run GPU/model/provider/crawler cells during a documentation review. Hosted checks are limited to the WSL paths configured in `.github/workflows/wsl-docs.yml`; a green link check is not a functional cross-platform install qualification.

For strictly documentation-only changes, use local reference validation and a `[skip ci]` commit only when no code, dependency, notebook payload, executable command or workflow behavior changed. A skipped job is not a pass.

## PR checklist

- Does the change belong to this teaching repo rather than a canonical reusable product?
- Are the example environment, source/data licensing, size/cost and platform assumptions explicit?
- Are notebooks clear of live outputs, private data, hidden keys, unsafe import-time actions and large binaries?
- Did the exact safe example tests (where runnable) pass, with failures/unknowns reported honestly?
- Are examples comprehensible and self-contained, with no unadvertised machine modification or background work?
