# swarmshell — Homebrew tap

**`docker exec`, logs and port-forward for any container in a Docker Swarm** —
from one terminal, without SSH to the node that runs the task and without
publishing a port. Plus a terminal UI across several clusters. Apache-2.0.

```sh
brew install ekrotov/swarmshell/swarmshell
```

It installs as `swarmshell`, with `swarmexec` beside it as a symlink: the
client was called swarmexec before v2.0.0, and the old name keeps existing
scripts and aliases working.

- **Website and documentation:** https://swarmshell.dev
- **Source, issues and releases:** https://github.com/ekrotov/swarmexec
- **Installing without Homebrew:** https://swarmshell.dev/docs/install

This tap carries nothing but the formula, written by the release pipeline in
the source repository. Report problems there, not here.
