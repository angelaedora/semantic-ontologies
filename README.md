# semantic-ontologies

A reference repo for **semantic ontologies**: what they are, how to build one by hand or with LLM agents, whether "auto-ontology"
exists (it does: NVIDIA's), and what "semantic primitives" means. Researched **2026-12-10**, every claim linked.

The content is one self-contained folder, [`ontology/`](ontology/), built to be dropped into other repos.
It includes a small working example and a one-command validator. See [ontology/PORTING.md](ontology/PORTING.md).

```mermaid
flowchart LR
  A[Competency questions] --> B[Reuse vocabularies]
  B --> C[Draft: human or LLM agent]
  C --> D{{Gates: parse, lint,<br/>reasoner, SHACL, CQs}}
  D -- fail --> C
  D -- pass --> E[Human certifies]
  E --> F[Publish and serve<br/>files, SPARQL, MCP]
  F -. new questions .-> A
```

## Start here

- Short version: [ontology/README.md](ontology/README.md)
- Is there an auto-ontology? [ontology/docs/auto-ontology.md](ontology/docs/auto-ontology.md)
- What is new in 2026: [ontology/docs/latest-2026.md](ontology/docs/latest-2026.md)
- Build one, step by step: [ontology/docs/how-to-build.md](ontology/docs/how-to-build.md)
- Semantic primitives: [ontology/docs/semantic-primitives.md](ontology/docs/semantic-primitives.md)
- Tools table: [ontology/docs/tools-and-repos.md](ontology/docs/tools-and-repos.md)
- Sources: [ontology/references.md](ontology/references.md)

## Table of contents

1. [What is an ontology?](ontology/docs/what-is-an-ontology.md)
2. [Latest (2025 to Dec 2026)](ontology/docs/latest-2026.md)
3. [How to build one](ontology/docs/how-to-build.md)
4. [Auto-ontology](ontology/docs/auto-ontology.md)
5. [Semantic primitives](ontology/docs/semantic-primitives.md)
6. [LLMs and ontologies](ontology/docs/llms-and-ontologies.md)
7. [Tools and repos](ontology/docs/tools-and-repos.md)
8. [References](ontology/references.md)

## Run the example

```bash
cd ontology
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
.venv/bin/python validate.py
```

## Reuse in another repo

Copy the `ontology/` folder, or `npx degit angelaedora/semantic-ontologies/ontology ontology`, or call the reusable workflow
`angelaedora/semantic-ontologies/.github/workflows/ontology-validate.yml@main`. Details in [ontology/PORTING.md](ontology/PORTING.md).

## Layout

```
ontology/                  everything portable (docs, example, validator, agent files)
.github/workflows/
  ontology-validate.yml    reusable workflow (workflow_call)
  ci.yml                   thin local caller
LICENSE                    MIT
```

MIT licensed.
