# 0009. Agent peer review under a separate GitHub account

- Status: Accepted
- Date: 2026-12-24

## Context

The owner wants AI agents to develop, review and approve changes without a person in the middle,
when a task allows it. Agents push and open pull requests as `redwolf3`, and GitHub does not let
an account approve its own pull request. `redwolf3-agents` has write access to this repository,
and `redwolf3/anchorswarm` already posts reviews under it.

## Decision

A reviewing agent posts its review as `redwolf3-agents`. That account's `gh` login lives in its
own config directory, `~/.config/gh-bots/redwolf3-agents/`, the same layout as anchorswarm.
It is used only for reviews, one command at a time. Commits, pushes and pull requests stay on
the default account. Agent approval is opt-in. The procedure is in
[development.md](../guidelines/development.md#agent-peer-review).

## Alternatives considered

- **`gh auth switch` to the agents account.** The active account is shared by every session on
  the PC, so another agent could push or merge as the wrong identity.
- **An SSH key for the agents account.** SSH covers git transport only and cannot post a review.
- **A fine-grained access token.** It cannot reach a repository owned by another user account.

## Consequences

- An agent approval is a real GitHub approval and counts toward the ruleset's one required review.
- The two accounts record who reviewed. They are not a security boundary: an agent on this PC
  can also reach the owner's admin login.
- Merging is unchanged. The `main` ruleset lets only admins update the branch.
