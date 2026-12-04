# meetme

**Let AI get to know you.**

Introduce yourself once, then reuse the personal context you choose to share. meetme is an Agent Skill for people who want a new AI to understand their needs without writing a long prompt.

## Start

For coding agents that support the [skills CLI](https://github.com/vercel-labs/skills/blob/main/docs/commands.md), the documented install syntax is:

```sh
npx skills add kevinchan0820/meetme --skill meetme
```

Native installation of this package has not yet been tested. Check that the installed skill includes SKILL.md, references/domains.md and assets/USER-template.md. If supporting files are missing, use the full folder from GitHub.

For a chat AI without skill installation, provide [SKILL.md](SKILL.md), [the domain guide](references/domains.md) and [the profile template](assets/USER-template.md) as documents, then ask the AI to follow the interview.

1. Say **"Start meetme. Help my AI get to know me."**
2. Select what AI should help with and how involved it should be.
3. Accept a short suggested scope or customize up to 12 topics. You can also skip setup.
4. Select answers where native controls are supported, or use voice or text. Skip anything you do not want to disclose.
5. Review and export your approved `USER.md`. Give it to another AI only if you want to share the included data.

繁體中文：直接講「開始 meetme，幫 AI 認識我」，再揀用途、分享範圍同了解深度。

## Your choice

| Depth | Meaning |
|---|---|
| L0 | Do not collect this topic |
| L1 | Basic useful context |
| L2 | Goals, preferences and constraints |
| L3 | Relevant experiences, reasons and examples |

You can select a different depth for each of 12 topics. You do not need to complete all topics. No account, API key or external service is required by the skill. Real buttons, file export and memory depend on the host.

## Privacy

The public repository contains instructions and fictional examples, not user profiles. Keep your personal profile outside this repository. Do not upload secrets, identifying documents, payment details or private third-party information. An AI provider's own retention and privacy settings still apply. A profile is context, not permission for AI to act.

## Status

v0.1.1 public preview. See [evaluation cases](evals/evals.json), [author walkthroughs](evals/author-walkthrough.md) and [validation notes](evals/README.md). Independent model evaluations, native installation, actual button interaction, cross-host transfer and human usability are not yet verified. The skill and its repository documentation are available under the [MIT License](LICENSE). Personal profiles created by users are not part of this repository and are not licensed by this notice.

## References

- [Agent Skills specification](https://agentskills.io/specification)
- [Anthropic Skill Creator](https://github.com/anthropics/skills/tree/main/skills/skill-creator) (authoring methodology, not a runtime dependency).
