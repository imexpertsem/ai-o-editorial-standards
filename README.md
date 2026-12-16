# AI-O editorial standards

The rules AI-O uses to review, audit and check content, in one place, for use in Claude, ChatGPT
and Content Pal. Private: for the AI-O team.

## What is here

| Folder | Holds | State |
| --- | --- | --- |
| [standards/](standards/) | Numbered rules, one file per area. The only place a rule is written. | Draft, phase 1 |
| skills/ | Agent skills (editorial-audit first) that load the rules each job needs | Phase 2 |
| evals/ | Sample pages and the rule IDs an audit must and must not raise | Phase 2 |
| build/ | Scripts that package the skills for Claude and ChatGPT, and generate Content Pal's rules file | Phases 3 and 5 |
| .claude-plugin/ | Claude plugin and marketplace manifests | Phase 3 |

Start with [standards/README.md](standards/README.md) for the rule format, severities and ID
prefixes.

## Ground rules

- A rule is written once, in `standards/`. Everything else cites it by ID.
- Audits report risk signals. They never state or imply Google, AdSense, policy or legal approval.
- Platform policy is summarised and linked, with a review date. Style guides and policy pages are
  never copied.
- Australian English by default.
- Rule IDs are never reused.

## Changing a rule

1. Edit the rule in `standards/` and say why in the pull request.
2. If the rule came from Content Pal, note whether Content Pal's code needs the same change.
3. Once evals exist, run them and include the result.
