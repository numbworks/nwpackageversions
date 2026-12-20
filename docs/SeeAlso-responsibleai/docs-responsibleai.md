# responsibleai
Contact: numbworks@gmail.com

## Revision History

| Date | Author | Description |
|---|---|---|
| 2026-12-15 | numbworks | Created. |
| 2026-12-15 | numbworks | Last update. |

## Introduction

AI is an exceptional tool, but it also has significant drawbacks. It is necessary to define the boundaries within which we use it and apply them with self-discipline 

Therefore, all my public projects adopt and promote the **Responsible AI Manifesto** described in this document.

## The Drawbacks of AI

Using AI in software development comes with the following key drawbacks:

| ID | Drawback | Description |
|---|---|---|
| D1 | **Cognitive Offloading** | Research suggests that, when AI is used to build applications on your behalf, it can **reduce active cognitive engagement**, **encourage cognitive offloading**, and affect learning and skill retention. |
| D2 | **Detail Unawareness** | Offloading the core logic and core components of an application to AI can leave you **unaware of how the application works in detail** and unable to answer in-depth questions when asked or when presenting it. |
| D3 | **The End Product Is Not The Goal** | For some, software development is not solely about the end product, but it is also **a form of self-expression**, like music or art, and a way to improve their craft. |
| D4 | **High Costs** | Subscriptions, **vendor lock-in, no offline development**, privacy concerns, and environmental impact. |

## The Self-Imposed Boundaries

To mitigate these drawbacks, the following boundaries are enforced:

| ID | Boundary |
|---|---|
| B1 | **NO** to **AI-powered coding assistants**. |
| B2 | **NO** to **Agentic AI**. |
| B3 | **OK** to **zero-shot** and **few-shot prompting** for **non-core activities** and with human manipulation of the response. |
| B4 | **OK** to use **zero-shot and few-shot prompting** (provide code examples to the model together with a spec-driven description of what you want it to generate according to your style and specs). |
| B5 | **OK** to use **local AI models as software components** to add narrow-scope intelligence to your application (e.g., `GGUF` files). |
| B6 | **OK** to enrich **local AI models** with domain-specific information via **RAG**. |

## Examples of "Non-Core Activities"

Below are practical examples of acceptable non-core activities where prompting is permitted:

| ID | Activity |
|---|---|
| E1 | To help with **feasibility discussions** during feature ideation. |
| E2 | To help **debug error messages**. |
| E3 | To help **naming things** (one of the most difficult activities in software development). |
| E4 | To help with **documentation** (e.g., English proofreading, converting textual descriptions into Mermaid diagrams, ...). |
| E5 | To write, fine-tune, or expand **configuration files** (e.g., `.csproj`, YAML files, Dockerfiles, ...) and **glue code** that adopts an obsolete syntax (e.g., Bash scripts, makefiles, ...). |
| E6 | To **transform data** from one format to another (e.g., CSV rows to object initializations). |

## Badges

![Responsible AI Logo_01](<Badges/Responsible AI Logo_01.png>)
![No Agentic AI Used_01](<Badges/No Agentic AI Used_01.png>)

## Markdown Toolset

Suggested toolset to view and edit this Markdown file:

- [Visual Studio Code](https://code.visualstudio.com/)
- [Markdown Preview Enhanced](https://marketplace.visualstudio.com/items?itemName=shd101wyy.markdown-preview-enhanced)
- [Markdown PDF](https://marketplace.visualstudio.com/items?itemName=yzane.markdown-pdf)