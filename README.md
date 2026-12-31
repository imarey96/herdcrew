# crew

`crew` opens a [herdr](https://herdr.dev) workspace and starts a team of Claude Code agents in it. Each agent runs in its own pane. The orchestrator takes instructions from the user and assigns work to the other agents.

## Install

Requirements:

- [Claude Code](https://code.claude.com)
- [herdr](https://herdr.dev) (`brew install herdr`)
- Python 3.9+

Clone the repo and link the script:

    git clone https://github.com/imarey96/herdcrew.git
    cd herdcrew
    mkdir -p ~/.local/bin
    ln -s "$PWD/crew" ~/.local/bin/crew

`~/.local/bin` must be on your `PATH`. Keep the clone in place, because `crew` reads the `roles/` folder from it.

Tested on macOS with herdr 0.9.5 and Python 3.9.6.

## Permissions and cost

Each agent is a Claude Code session that can edit files and run commands on your machine. Agents start in Claude's `auto` permission mode, which asks for approval less often than `manual`. To approve actions yourself, pass `--permission-mode manual`. Only run `crew` in folders you trust.

Every agent uses tokens from your Claude plan or API account, so a team of three costs more than one session.

## Usage

    crew new myapp
    crew new myapp --task "Build a recipe sharing app with Next.js and Postgres"
    crew new myapp --agents orchestrator,backend,frontend,tester
    crew new myapp --agents orchestrator,developer,tester:opus
    crew new myapp --effort xhigh
    crew new myapp --dir ~/code/existing-repo

`crew new` creates a folder at `~/projects/<name>` and runs `git init` in it. It then opens the workspace and starts the agents. Set `CREW_ROOT` to change the parent folder, or pass `--dir` to use an existing one.

The default team is `orchestrator,developer,tester`. Use `--agents` to change it.

Claude asks whether to trust a new folder. Answer in the orchestrator's pane, and the other agents start afterwards.

### Models

The orchestrator runs on Opus. The other roles that come with `crew` run on Sonnet. To override a role, use `role:model`, where the model is an alias such as `opus` or a full model ID.

The defaults are set in `DEFAULT_MODELS` in the `crew` script. Roles missing from that table use the model set in Claude Code.

### Effort

The orchestrator runs at `high` effort. Pass `--effort xhigh` for more thinking, which uses more tokens. The flag also accepts `low`, `medium` and `max`. Other agents use the effort set in Claude Code.

The default is set in `DEFAULT_LEAD_EFFORT` in the `crew` script.

## Messages

    crew msg developer "The login form needs a loading state"
    crew msg all < notes.md
    crew status

`crew msg` sends a message to one agent, or to the whole team with `all`. Agents use the same command to message each other. Messages are logged in `.crew/messages.log`.

`crew status` shows the state of each agent.

## Roles

`crew roles` lists the roles. Each role is a Markdown file in `roles/`, and its first line is the description that teammates see. To add a role, add a file. The text in `roles/_protocol.md` is appended to every role.

`crew new` copies the roles to `.crew/roles/` in the project, where they can be edited for that project. Existing copies are kept. Delete them to pick up changes to a role or to the team.

Git ignores `.crew/`.

## License

MIT. This is an independent project, separate from Anthropic and herdr.
