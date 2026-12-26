<!-- entire-agent:begin -->
Read .entire/agent-guide.md for this repository's workflow, source inspection, and verification guidance.
@.entire/agent-guide.md
<!-- entire-agent:end -->

## Git remotes and checkpoint sync

This repository uses two remotes with separate jobs:

| Remote | Holds | Visibility |
|---|---|---|
| `origin` (GitHub) | Code: branches, tags, pull requests | Public |
| `entire-private` (`et/jessearmand/claude-decisions-mod`) | Entire checkpoints (`refs/entire/checkpoints/*`) and a copy of pushed branches | Private |

Checkpoints contain full session transcripts, so they must never reach
`origin`. `checkpoint_push_remote` in `.entire/settings.json` routes them to
`entire-private`. Push code to `origin` as usual; that push does not carry
checkpoints. Pushing a branch to `entire-private` does:

    entire checkpoint list --outgoing   # what is waiting
    git push entire-private <branch>    # upload it along with the branch
    entire checkpoint push --all        # upload only checkpoints (needs a terminal)

Without a terminal, `--all` is refused: name each checkpoint as
`<checkpoint-id>@<commit>`, from `entire checkpoint list --outgoing --json`.
Agents upload only when the user asks.

Git remotes are not cloned, so set this up once per clone (needs `entire login`
and access to the private repository):

    entire repo remote add entire-private et/jessearmand/claude-decisions-mod
    entire enable --agent claude-code   # installs the git hooks
    entire status                       # "Checkpoints sync to: entire-private"

`entire enable` may also rewrite `.claude/settings.json` and
`.entire/settings.json`; review that diff before committing it.

Clone the code from GitHub. `entire repo clone /et/jessearmand/claude-decisions-mod`
is not a substitute: its branches are only as current as the last push there,
and the clone names its remote `origin`, not `entire-private`.

- Without the remote, `entire status` reports `Checkpoints NOT syncing`. Add the
  remote; do not remove `checkpoint_push_remote` or point it at `origin`.
- Do not push `refs/entire/*` to `origin`, or use `git push --mirror` there.
