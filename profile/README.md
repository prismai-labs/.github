<!-- Prism AI Labs organization profile -->
<p align="center">
  <img src="https://raw.githubusercontent.com/prismai-labs/.github/main/profile/assets/prism-logo-dark.svg#gh-dark-mode-only" alt="Prism AI Labs" width="620">
  <img src="https://raw.githubusercontent.com/prismai-labs/.github/main/profile/assets/prism-logo-light.svg#gh-light-mode-only" alt="Prism AI Labs" width="620">
</p>

<p align="center">
  <strong>Research. Writing. Developer tools.</strong><br>
  Focused software for clearer thinking and practical AI workflows.
</p>

<p align="center">
  <a href="https://github.com/prismai-labs/Prism-Ai/releases/latest">Get Prism AI for Windows</a> ·
  <a href="https://prismai-labs.github.io/Prism-Ai/browser-demo.html">Explore the browser demo</a> ·
  <a href="https://github.com/prismai-labs/Prism-Ai/tree/Main/docs">Read the handbook</a>
</p>

---

## The main product

### [Prism AI for Windows](https://github.com/prismai-labs/Prism-Ai)

A Windows-first research and writing workspace for Markdown and LaTeX, built around two companion applications:

| Prism Chat | Prism Studio |
| :--- | :--- |
| Organize projects, conversations, source material, and Markdown notes. | Write LaTeX papers and presentations, manage BibTeX references, review AI-proposed edits, and compile PDFs. |

Choose local model inference through Ollama or configure a supported cloud provider with your own API key. Chat and Studio have separate AI settings. The public browser experiences are previews, not substitutes for the packaged Windows applications.

<sub><strong>Main product</strong> · Windows · Early-stage software</sub>

[Windows releases](https://github.com/prismai-labs/Prism-Ai/releases) · [Installation guide](https://github.com/prismai-labs/Prism-Ai/blob/Main/docs/installation.md) · [Project handbook](https://github.com/prismai-labs/Prism-Ai/tree/Main/docs) · [Issues and feedback](https://github.com/prismai-labs/Prism-Ai/issues)

## Developer tools

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/prismai-labs/prism-zero">Prism Zero</a></h3>
      <p>Offline-first Python tooling for generating candidate outputs, checking explicit rules, curating accepted examples, and optionally preparing local LoRA fine-tuning data.</p>
      <p><sub>Experimental toolkit · Not a hosted AI service</sub></p>
      <a href="https://github.com/prismai-labs/prism-zero/blob/main/VALIDATION.md">Validation notes</a>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/prismai-labs/prism-git-panic">Prism Git Panic</a></h3>
      <p>A local-first Rust CLI for inspecting the Git reflog, previewing recovery, and explicitly preserving an available commit on a new branch. Search and preview are read-only.</p>
      <p><sub>Developer CLI · Local-first</sub></p>
      <a href="https://github.com/prismai-labs/prism-git-panic#safety-contract">Safety contract</a>
    </td>
  </tr>
</table>

## Supporting projects

| Project | What it contains | Maturity |
| :--- | :--- | :--- |
| [Prism Docs](https://github.com/prismai-labs/prism-docs) | Cross-project documentation index and navigation. | Documentation workspace |
| [Prism Web Workspace](https://github.com/prismai-labs/pr) | React and Vite browser workspace interface published as a separate web demo. | Browser demo |
| [Prism SDK](https://github.com/prismai-labs/prism-sdk) | A small TypeScript endpoint-construction helper. | Early-stage |
| [TypeScript Starter](https://github.com/prismai-labs/prism-ai-typescript-starter) | A minimal TypeScript workspace scaffold. | Starter / experimental |

These supporting components are not mature hosted services. Their READMEs document what is implemented and what remains outside their current scope.

## Choose a starting point

<details>
  <summary><strong>I want to use Prism AI on Windows</strong></summary>

  Start with the [latest Windows release](https://github.com/prismai-labs/Prism-Ai/releases/latest), then follow the [installation guide](https://github.com/prismai-labs/Prism-Ai/blob/Main/docs/installation.md). Verify the installer checksum before running it.
</details>

<details>
  <summary><strong>I want to explore before installing</strong></summary>

  Open the [interactive browser demo](https://prismai-labs.github.io/Prism-Ai/browser-demo.html). It uses sample responses and fictional sources unless connected to a local Ollama server. It does not provide live web search, source retrieval, or citation verification.
</details>

<details>
  <summary><strong>I want to build or contribute</strong></summary>

  Browse the [public repositories](https://github.com/orgs/prismai-labs/repositories), read the relevant project README, and follow the organization [contribution guide](https://github.com/prismai-labs/.github/blob/main/CONTRIBUTING.md).
</details>

## How we work

- **Accurate claims:** project pages distinguish shipped functionality, prototypes, and planned work.
- **Visible boundaries:** explain when data stays local and when a configured external provider receives it.
- **Reviewable actions:** prefer inspect and preview steps before operations that change files or repositories.
- **Evidence over badges:** a CI pass proves only the checks that ran. Synthetic fixtures are not real user or model evidence.
- **Clear ownership:** product-specific setup belongs with the project it describes. Shared community health files live here.

## Contribute and get support

- [Public organization repositories](https://github.com/orgs/prismai-labs/repositories)
- [Prism AI issues](https://github.com/prismai-labs/Prism-Ai/issues)
- [Prism AI discussions](https://github.com/prismai-labs/Prism-Ai/discussions)
- [Contribution guide](https://github.com/prismai-labs/.github/blob/main/CONTRIBUTING.md)
- [Code of Conduct](https://github.com/prismai-labs/.github/blob/main/CODE_OF_CONDUCT.md)
- [Security policy](https://github.com/prismai-labs/.github/blob/main/SECURITY.md)

We keep project maturity, capabilities, and limitations explicit. Experimental tools should not be described as production services, and private application or service credentials do not belong in public repositories.
