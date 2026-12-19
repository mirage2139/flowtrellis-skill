# FlowTrellis Agent Skill

Run local static analysis on a Python repository and get findings with file locations and confidence. The skill guides agents to run a deterministic check after editing, fix confirmed issues, and verify again. The analyzer can flag candidate unused code, complex code paths, and import cycles without importing or executing the application being reviewed. It is an instruction file, not a second copy of the analyzer.

## 1. Install FlowTrellis

The skill needs the **FlowTrellis CLI** (Python 3.11+) in the environment where your agent runs shell commands. Use a fresh virtual environment. Install the wheel if you have it, or build/install the pinned upstream source:

```sh
# Install from the wheel you downloaded:
python -m pip install ./flowtrellis-0.1.0a1-py3-none-any.whl

# Or install from the matching upstream Git commit (requires Git and network access):
python -m pip install "flowtrellis @ git+https://github.com/mirage2139/FlowTrellis.git@f5e52216152619f3e712b5f667da64e6de2d70a7"

flowtrellis --version
```

Choose one installation command. This alpha is not published to PyPI. If the agent cannot find the command, start it from the activated environment or select the Python environment that contains FlowTrellis. Do not install the dependencies of the repository you are reviewing just to run a static scan.

## 2. Install the skill

Download or clone this repository. Copy the complete [`skills/flowtrellis`](skills/flowtrellis) folder into the target project, **not** into the analyzer's installation directory:

| Agent | Final path in your project | Example invocation |
| --- | --- | --- |
| [Codex](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills) | `.agents/skills/flowtrellis/SKILL.md` | `$flowtrellis review this repository for unused Python code and give file locations` |
| [Claude Code](https://code.claude.com/docs/en/skills#choose-where-skills-load) | `.claude/skills/flowtrellis/SKILL.md` | `/flowtrellis find Python import cycles in this repository` |
| Other [Agent Skills](https://agentskills.io/specification) clients | Copy the same folder to the client's documented skill directory | Use the client's own skill picker or invocation syntax |

Use the already installed copy or review differences before replacing a same-named skill. If the skill does not show up, check its path from the project root and restart your session.

The standalone folder was discovered by Codex CLI in a clean test project. Claude Code paths follow its documentation; Claude Code execution and other clients were not tested. Chat-only environments with no local shell or no access to the target repository cannot run the analyzer.

## 3. Run the write-check-fix loop

```sh
flowtrellis verify . --scope code --changed HEAD
flowtrellis verify .
```

Check after editing, confirm each finding at its code location, fix only changes you are authorized to make, then repeat the same command. Findings are candidates, not proof of dead code. An incomplete report is not a clean result. The offline examples do not require a provider account or API key. The skill does not change application files or enable source excerpts by default.

## Source and license

This repository mirrors the skill bundled with [FlowTrellis 0.1.0a1](https://github.com/mirage2139/FlowTrellis/tree/f5e52216152619f3e712b5f667da64e6de2d70a7/src/flowtrellis/skills/flowtrellis). To update the mirror, copy `SKILL.md` unchanged from the selected upstream revision, update the pinned install command and [NOTICE](NOTICE), and verify discovery and a small offline scan again.

Licensed under [Apache-2.0](LICENSE).
