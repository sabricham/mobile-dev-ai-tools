# mobile-dev-ai-tools

The starting point for all our mobile apps: shared method, roles, rules and tools, to create apps that are consistent with each other, in less time and with higher quality.

## Structure

| Path | Content |
|---|---|
| `method/` | The method, the same for all apps: rules, templates, decisions |
| `.claude/` | The roles (`agents/`) and the procedures (`skills/`) |
| `projects/` | The apps, one folder each with its own code and memory |

## How it works

Every app moves forward in **rounds**. A round has a single goal, goes through the roles it needs, is reviewed by someone who did not produce it and closes with your approval.

- [The cycle](method/workflow/cycle.md): the stages of a round, where it starts, when it closes
- [The interview](method/workflow/interview.md): what you are asked before starting
- [The ladder](method/workflow/ladder.md): who decides what, how assignments and questions are passed on
- [Projects](method/workflow/projects.md): how a project is made, what is global and what is not
- [Language](method/workflow/language.md): what is in English and what is not
- [Decisions](method/decisions/README.md): what we chose, why, and what is still open

## How to use it

From Claude Code, opened in this folder:

```
/new-app <project-name> <idea>
/update-app <project-name> <what to change>
```

One sentence is enough: you are asked for whatever is missing. `/update-app <project-name>` on its own resumes the open round.

## Status

First version, still to be tried out. Only **Product** and **Reviewer** are active: a round goes as far as the approved spec. Designer, Architect and Developer will be added after the trial.
