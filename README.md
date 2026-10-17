# ArgoLab

**Experiments in composing reusable AI agent Skills around concrete outcomes.**

[![CI](https://github.com/boussecsou/argos-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/boussecsou/argos-lab/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

ArgoLab explores how independent Skills can work together toward a recurring result:
writing an article, resolving a difficult bug, or producing content for a specific
publication. It contains prototype packages, controlled experiments, evaluation
scripts, and published results.

**Status: experimental / pre-specification.** This is a repository of instructions
and research artifacts. There is no application build or standalone agent runtime.

## The idea

A **Skill** provides instructions for one capability. An **argo** groups relevant
Skills around a shared outcome, called a **Destination**.

For an evidence-backed article, that can mean combining an editorial brief,
research, drafting, and quality review. Each Skill remains independently reusable.
The package describes participation requirements; the agent or runtime chooses
execution order and tools.

The research question is whether making these compositions explicit provides
useful structure compared with giving an agent the same Skills independently.
Benefits must be demonstrated through use and evaluation.

## Explore the prototypes

| Prototype | Intended outcome | Participation model |
| --- | --- | --- |
| [Write an article](prototypes/argo-write-article/SKILL.md) | A publishable article supported by evidence, with an editorial brief and QA. | Four required capabilities, plus optional supporting Skills; includes a manifest and resolution rules. |
| [Resolve a hard bug](prototypes/argo-resolve-hard-bug/SKILL.md) | A validated root cause, a fix protected by regression tests, and a reviewed patch. | Required diagnosis, test-driven fixing, and code review; optional design support. |
| [Produce an article](prototypes/argo-prod-article/SKILL.md) | A complete article adapted to its intended use, including publication-specific formats when relevant. | Flexible selection: no member Skill is mandatory by default. |

The two article packages explore different participation models. The flexible
prototype should not be assumed to have the same evaluation results as the
required-capability package.

## Start here

1. Open a prototype's root `SKILL.md` to understand its Destination and rules.
2. Inspect its member Skills and any referenced implementations.
3. In an agent environment that can read these files, provide a concrete task and
   ask it to use the chosen package. Tool access and Skill resolution depend on
   that environment; cloning the repository does not install an integration.
4. Review the resulting artifacts against the package's completion criteria.

For example, with `argo-write-article`, provide an audience, topic, length,
available sources, and intended publication. Review both the article and the
evidence and QA artifacts before publishing.

## What the experiments show

[E1.1](experiments/e1.1/README.md) compares the article argo with independent
Skills across five model blocks.

| Batch | Setup | Recorded result |
| --- | --- | --- |
| [Batch 1](experiments/e1.1/results/summary.md) | The same four required capabilities exposed independently or through an argo. | Inconclusive: both conditions reached full measured coverage; no routing advantage was isolated. |
| [Batch 2](experiments/e1.1/batch-2/results/summary.md) | A 20-capability registry, adding sixteen irrelevant or conditional capabilities. | Did not support H1: Argo won coverage in two of five model blocks, below the three required by the decision rule. |

In batch 2, mean required-capability coverage was **0.483 for free Skills** and
**0.600 for Argo**; mean blind quality scores were **9.29** and **9.40 / 10**.
All free-Skills runners selected the four required capabilities, so selection and
material participation must be distinguished.

These results do not establish a routing advantage. The reported limitations
include one runner per model-condition cell, explicit artifact requirements in
the prompts, and incomplete measurement of stochastic variation. See each
summary for the protocol, deviations, and interpretation.

## Repository map

| Location | Contents |
| --- | --- |
| [`prototypes/`](prototypes/) | Argo packages, member Skills, supporting references, and manifests where provided. |
| [`experiments/e1.1/`](experiments/e1.1/) | Protocols, tasks, raw runs, blinded outputs, evaluations, results, and Node.js scripts. |
| [`docs/`](docs/README.md) | Planned specification structure; currently a placeholder. |
| [`ARGO_PROD_ARTICLE.md`](ARGO_PROD_ARTICLE.md) | Article-production design document. |

The root `SKILL.md` in each prototype is authoritative for that package.
Where `argo.json` exists, it must agree with the root instructions.

## Development and validation

Use Node.js for the experiment scripts. There is no package-manager setup.

```bash
git clone https://github.com/boussecsou/argos-lab.git
cd argos-lab
git diff --check
node --check experiments/e1.1/batch-2/scripts/aggregate-results.mjs
```

The experiment scripts can regenerate blinded artifacts and aggregate results.
Read the relevant batch documentation before running them: they write generated
files. CI checks whitespace, JavaScript syntax, and JSON validity; it does not
establish the quality of the Argo approach.

## Contributing

Useful contributions include trying a prototype on a real task, reporting a
failure with reproducible evidence, improving documentation, or designing a
controlled experiment.

Read [AGENTS.md](AGENTS.md) and [CONTRIBUTING.md](CONTRIBUTING.md) before making
changes. Preserve experimental conditions and disclose protocol deviations.
For security reports, follow [SECURITY.md](SECURITY.md).
Community participation follows the [Code of Conduct](CODE_OF_CONDUCT.md).

## License

Repository license: [MIT](LICENSE). Check package provenance and upstream terms
when reusing third-party Skills.
