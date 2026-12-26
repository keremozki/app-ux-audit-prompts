# App UX Audit Prompts

**By @ozkgainz**

Two prompts that make an AI coding agent audit your app's UI/UX. The agent reads your code, maps the screens and user journeys, finds the friction and builds an interactive report you can click through.

## Which one to use

| Prompt | Use it for |
| --- | --- |
| [Universal](universal-app-ux-audit-prompt.md) | Any type of app |
| [Fitness](fitness-app-ux-audit-prompt.md) | Fitness apps: workouts, nutrition, AI coach |

## How to use it

1. Open your app's repository in an AI coding agent that can read your files, such as Claude Code.
2. Open the prompt you want and copy the whole file.
3. Fill in the optional section about your app, or leave it blank.
4. Send it to the agent.

## What you get

- `audit/ux-audit.html`: the interactive report, with flow maps, a screen inventory, problems and recommendations. It works offline.
- `audit/ux-audit.md`: the detailed written audit.

The prompts tell the agent not to change your source code. It only adds the report files.

A large app can take a while and use a lot of tokens. AI agents make mistakes, so check the findings before you act on them.

## Licence

[CC BY 4.0](LICENSE). You can use, share and adapt these prompts, including commercially, as long as you credit **@ozkgainz** and link to this repo and the licence, and say if you made changes.
