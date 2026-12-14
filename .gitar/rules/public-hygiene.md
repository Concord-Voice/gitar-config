---
title: "Public repository hygiene"
description: "No other comms product names or internal details in public repositories"
type: check
when: "Any push to a PR in Self-Hosted, Desktop, Concord-Voice, concordvoice-com, Agentic-Dev-Tooling, The-Bazaar, .github or gitar-config. Never in Internal-Dev-Tooling or any other private repository."
actions: "Comment listing each offending line"
---

Apply this rule only in the public repositories named above. In a private repository, mark it not applicable: private names and links are expected there.

Check added lines, the PR title and the PR body. Fail on:
1. The name of any other real-time communications, chat or video-meeting product. Suggest "major comms platforms" or a description of the behavior.
2. Internal hostnames, private repository names other than Concord-Voice-Alpha, or links into private repositories. Public tooling may name Internal-Dev-Tooling when identifying its source. This exception covers the repository name only.
