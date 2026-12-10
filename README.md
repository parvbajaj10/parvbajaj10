## Parv Bajaj

**Product Security Engineer** · Gurugram, India

I secure cloud-native and AI-powered products: threat modeling and architecture reviews,
security tooling that runs in CI/CD, and production incident response. 5+ years across
application security, product security and cloud security, in fintech and in consulting, where
I ran penetration tests and security programmes for client engineering teams.

Right now I spend most of my time on **AI/LLM and MCP security**: what happens when a model's
output, or a tool's description, is controlled by someone other than the user.

### AI / LLM security tooling

Covering the lifecycle of an AI system, from source code to model artifacts to runtime to the SOC:

| Project | Where it acts | What it does |
|---|---|---|
| [**parvsec**](https://github.com/parvbajaj10/parvsec) | agent / all lanes | Multi-lane security agent for Claude Code: source-code review across 8 languages, authorization-gated blackbox web/API testing, and autonomous CTF solving, on one engine with a swappable per-engagement context pack. 68 vulnerability patterns, a dedup/judge/verify pipeline, 475 tests. |
| [**llm-security-semgrep**](https://github.com/parvbajaj10/llm-security-semgrep) | static (code) | 17 Semgrep rules (12 taint-tracking) for LLM apps and MCP servers: model output into `exec` / shell / SQL / HTML / SSRF, request data into system prompts, MCP tool arguments into commands and paths. CWE + OWASP LLM Top 10. |
| [**mcp-audit**](https://github.com/parvbajaj10/mcp-audit) | config (MCP) | Static scanner for Model Context Protocol setups across 8 AI clients: secrets, unpinned servers, over-privileged containers, tool poisoning, shadowing and rug pulls. SARIF + a GitHub Action. |
| [**ml-model-auditor**](https://github.com/parvbajaj10/ml-model-auditor) | supply chain (model files) | Scans PyTorch / pickle / NumPy / Keras / joblib model files for unsafe deserialization and code execution, by disassembling them without ever loading them. safetensors-aware, SARIF. |
| [**llm-io-firewall**](https://github.com/parvbajaj10/llm-io-firewall) | runtime (defense) | A runtime policy layer over LLM inputs, outputs and tool calls: secret/PII egress redaction, unsafe-output-rendering guards, and tool-argument / URL allowlists. SDK-agnostic, zero deps. |
| [**ai-threat-detections**](https://github.com/parvbajaj10/ai-threat-detections) | detection (blue team) | 14 Sigma-style detection rules + a self-testing matcher for AI/LLM/MCP/agent abuse in logs: indirect injection, tool poisoning, tool-call SSRF, output exfiltration, unsafe model loads. ATLAS + OWASP LLM. |

### AppSec / offensive

| Project | What it does |
|---|---|
| [**SubShot**](https://github.com/parvbajaj10/SubShot) | Async attack-surface recon: passive subdomain enumeration, wildcard-aware brute force, HTTP probing, subdomain-takeover detection, screenshots and an XSS-safe HTML report. |
| [**Terminal of Truth**](https://r00tp4rv.github.io) ([source](https://github.com/r00tp4rv/r00tp4rv.github.io)) | A live source-based web CTF I built: an obfuscated core with layered decoys (fake flags, red-herring config and `robots` files) and one real flag to recover by reading the source. Try it. |

Everything is tested in CI, scanned with CodeQL and a secret scanner, and pins its GitHub
Actions to commit SHAs.

### Threat modeling

[**agentic-ai-threat-model**](https://github.com/parvbajaj10/agentic-ai-threat-model): a worked
threat model of an AI support agent that reads customer accounts, sends emails and can issue
refunds. Data flow and trust boundaries, 23 scored threats mapped to MITRE ATLAS and the OWASP LLM
Top 10, design-level mitigations, a verification plan, and a reusable template.

### What I work on

- **Threat modeling and design review**: STRIDE for conventional systems, MAESTRO-style layered
  models for agentic AI; monoliths, microservices, event-driven and LLM/agent architectures.
- **Identity**: OAuth, SAML, WebAuthn/passkeys, step-up for money movement, service-to-service
  identity.
- **Cloud and platform**: AWS/EKS (IRSA, RBAC, NetworkPolicy, Kyverno), Vault, ArgoCD, Wiz.
- **Software supply chain**: SAST/SCA gates, secret detection and rotation, registry policy,
  reachability/KEV/EPSS-based triage.
- **Offensive testing**: web, API, mobile, thick client, network and Active Directory.

### Research and writing

- [From STRIDE to MAESTRO: why traditional threat modeling falls short for agentic AI](https://medium.com/@parvbajaj2000/from-stride-to-maestro-why-traditional-threat-modeling-falls-short-for-agentic-ai-d7e0b31923e7)
- [Wizard Gallery CTF: exploiting ImageMagick CVE-2022-44268 for arbitrary file read](https://medium.com/@parvbajaj2000/wizard-gallery-ctf-exploiting-imagemagick-cve-2022-44268-for-arbitrary-file-read-c82a4c71056e)
- [Exploiting a hidden developer route for cookie-based authentication](https://medium.com/@parvbajaj2000/exploiting-hidden-developer-route-for-cookie-based-authentication-63ffbc00a454)
- [CVE-2025-56146](https://www.cve.org/CVERecord?id=CVE-2025-56146): reported in the Indian Bank IndSMART Android app ([write-up](https://medium.com/@parvbajaj2000/cve-2025-56146-missing-ssl-certificate-validation-in-indian-bank-indsmart-android-app-9db200ac1c69))
- Hall of Fame: NCIIPC (four acknowledgements) and hippovideo.io, for responsible disclosure
- Author, *Cloud Security: The Future of Data Storage*, [Springer book series](https://link.springer.com/book/10.1007/978-981-16-3961-6)
- Speaker, *Automating Information Security with Python*

### Certifications

CRTP · eWPTX · CCSK · CCZT · CEH

### Contact

[LinkedIn](https://www.linkedin.com/in/parvbajaj) · [Medium](https://medium.com/@parvbajaj2000)
