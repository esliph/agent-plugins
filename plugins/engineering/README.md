# engineering

An engineering method, written down as skills. Claude loads each one on its own when
the conversation calls for it, and you can also call one by name.

| Skill                                  | Use it to                                                                                                                                                                                            |
| -------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `/engineering:architectural-decisions` | Turn a choice between approaches, a design or code review, an optimization or an ADR into a justified decision: trade-offs, cohesion and coupling, cost of abstractions, data layout and benchmarks. |
| `/engineering:code-style`              | Write, review and plan code to one style at the syntax level: where blank lines go, and which comments stay, go out, or become a name, a type or a constant.                                         |

## Agents

Subagents that the main session dispatches for one step of the method. Each one
gets a narrow brief and returns a short report; the main session decides.

| Agent                                  | Dispatch it to                                                                                                                                                                                                                                                                                                                                                                                                       |
| -------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `engineering:contract-consumer`        | Get a blind consumer's read of a proposed API: given only the public surface and a consumer's task, it writes the consumer's code, tries to misuse the API and reports each guess and each misuse that passes without warning.                                                                                                                                                                                       |
| `engineering:style-reviewer`           | Review the changed lines of a diff against `code-style`: by file, each line that breaks a rule, the rule by name and the concrete fix. It reads and runs `git diff`, and never edits.                                                                                                                                                                                                                                |
| `engineering:code-mapper`              | Map a scope of code before anyone judges it: modules and entry points, the dependency graph, declared against real responsibility, and the real consumer's call path, each cited as `file:line`, in at most 60 lines. It describes and never judges.                                                                                                                                                                 |
| `engineering:decision-critic`          | Get an independent red team of a recommendation from someone who did not make it: the strongest rejected alternative, the condition that would flip the choice, each claim labeled fact, inference or hypothesis, and a verdict to keep, adjust or reverse.                                                                                                                                                          |
| `engineering:performance-investigator` | Find out why something is slow without flooding the session with profiler and benchmark output: where the cost is, with evidence, ranked hypotheses, the experiment and, when the brief allows running it, the measured numbers with spread and environment. It runs commands, and never applies the optimization.                                                                                                   |
| `engineering:architecture-reviewer`    | Get an independent architecture review of something that already exists (a diff, a git ref, a pull request, a module or a plan) from someone who neither wrote nor decided it: at most about ten findings by severity, each with `file:line` evidence, why it matters and the smallest fix, then what is good and the order of action. It reads and runs only `git diff`, `git log` and `git show`, and never edits. |

## Install

```text
/plugin marketplace add esliph/agent-plugins
/plugin install engineering@esliph
```

The plugin has no toolchain and needs nothing on the machine.
