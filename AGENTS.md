## Shared Logic guidance

At session start and before preparing a PR, locate the source of `logic-start-work`. Prefer the sibling `../logic-agents`. If absent, clone `https://github.com/kubesmarts/logic-agents.git` into the ignored `.logic-agents/source` directory on first use and update that cached checkout with `git pull --ff-only` on subsequent uses.

Open `.agents/skills/logic-start-work/SKILL.md` **in that source checkout** and follow it, passing this product root to its sync script. Read the refreshed [.logic-agents/AGENTS.md](.logic-agents/AGENTS.md). For PRs, load `logic-prepare-pr` from [.agents/skills/logic-prepare-pr/SKILL.md](.agents/skills/logic-prepare-pr/SKILL.md). Report a missing skill or unavailable source so the human can verify the revision.
