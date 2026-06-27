# econometrics-research

Codex skill for econometric method selection and Stata implementation support.

## What It Does

This is the merged version of two previously separate skills:

- `analysis-methods`: method selection and handoff contracts
- `econometrics-stata`: Stata implementation support after method selection

The merged skill exposes one public entrypoint:

```text
econometrics-research
```

Internally it still keeps a strict two-stage workflow:

1. Choose the econometric method, estimator, diagnostics, robustness checks, and package requirements.
2. If Stata support is needed, implement the decided method context in Stata.

The Stata stage must not choose methods itself.

## Package Layout

```text
econometrics-research/
├── SKILL.md
├── methods/
│   ├── contracts/
│   ├── families/
│   └── deep/
└── stata/
    └── references/
        ├── packages/
        ├── policy/
        └── topics/
```

## Install

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/wendyzhao530/econometrics-research.git ~/.codex/skills/econometrics-research
```

Restart Codex or reload skills after installation.

## Related Repositories

The original split packages remain available:

- [analysis-methods](https://github.com/wendyzhao530/analysis-methods)
- [econometrics-stata](https://github.com/wendyzhao530/econometrics-stata)

For new users, install this merged package unless you specifically want the two-skill handoff model.
