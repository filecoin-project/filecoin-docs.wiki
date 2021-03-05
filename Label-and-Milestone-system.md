## Milestones

A milestone-per-week system will be active, cycling every Wednesday. These are linearly numbered -- for example, "Week 9, 2021" and have due dates set a week from the date of opening. 

For examples, see [the IPFS milestone history](https://github.com/ipfs/ipfs-docs/milestones).

## Labels

Label list: https://github.com/filecoin-project/filecoin-docs/labels

- `bounty` - Has a bounty! See issue for details.
- `dif/*` - Can be `easy`, `expert`, `hard`, `medium`, or `trivial`.
- `effort/*` - Can be `days`, `hours`, `weeks`.
- `feature-request` - Requested feature for documentation site itself
- `good-first-issue` - Good issue for new contribturos
- `help wanted` - Seeking public contribution on this issue
- `kind/*` - Can be `architecture`, `bug`, `discussion`, `enhancement`, `maintenance`, `question`, `suggestion`, `support`, or `test`
- `need/*` - Can be `need`, `analysis`, `author-input`, `community-input`, `maintainers-input`, `triage`
- `P0` - Critical: Tackled by core team ASAP
- `P1` - High: Likely tackled by core team if no one steps up
- `P2` - Medium: Good to have, but can wait until someone steps up
- `P3` - Low: Not priority right now
- `security` - Issue that addresses security vulnerability
- `status/*` - Can be `blocked`, `deferred`, `duplicate`, `in-progress`, `inactive`, or `ready`.
- `topic/*` - Can be `dependencies`, `design-content`, `design-front-edn`, `design-ux`, `design-video`, `design-visual`, `docs`, or `infra`

## Triage process

- New issue opened, gets `need/triage` label automatically 
- Reply in comments during triage, also adjust title if needed. Ideally this should happen within 48 business hours.
- Make a "tasks" comment outlining the exit conditions, or the tasks that need to be documented - basically the net TODO of the issue. e.g. https://github.com/filecoin-project/filecoin-docs/issues/701#issuecomment-784377601

## Semantic pull request titles for documentation

Using these rules when creating a pull request title _won't_ make you a better person, but it might improve your projects repository.

### Types

These are the available types:

| Type | Description | Example |
| ---- | ----------- | ------- |
| `feat` | Adds a **new** section or page. New paragraphs to existing documentation is not a feature. | `feat/desktop-install` |
| `add` | Adds a **new** paragraph, sentence, or image to existing documentation. | `add/desktop-install-screenshots` |
| `remove` | Removes **existing** paragraphs, sentences, or images from existing documentation | `remove/browser-disclaimer` |
| `fix` | Fixes an **existing** typo, spelling, grammar, or formatting mistake. | `feat/desktop-broken-repo-link` |
| `refactor` | Completely changes an **existing** section or page, while keeping the origial narrative/purpose. Refactors are changes to documentation that do not result from a platform/package/software release. | `refactor/simplifies-dht-explanation` |
| `update` | Changes to **existing** documentation as a result of platform/package/software releases. Updates to documentation as a direct result of updates to platforms/packages/software releases. | `update/install-section-go-ipfs-0-7` |
| `chore` | Updates automation, CircleCI tasks, linting rules, etc. Chores do not fix documentation. | `chore/redirects-for-concepts-section` |

### Example

```
feat/ipfs-desktop-install
^--^  ^------------^
|     |
|     +-> Summary in present tense.
|
+-------> Type: chore, docs, feat, fix, refactor, style, or test.
```

### Forked from

This document was created as a fork from [joshbuchea's](https://gist.github.com/joshbuchea) [`semantic-commit-messages.md`](https://gist.github.com/joshbuchea/6f47e86d2510bce28f8e7f42ae84c716).