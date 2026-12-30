# crew

Starts a team of Claude Code agents in a new [herdr](https://herdr.dev) workspace, one agent per pane.

## Install

You need [herdr](https://herdr.dev) (`brew install herdr`), [Claude Code](https://code.claude.com) and Python 3.9+. Then:

    git clone https://github.com/imarey96/herdr-crew.git
    cd herdr-crew
    mkdir -p ~/.local/bin
    ln -s "$PWD/crew" ~/.local/bin/crew

`~/.local/bin` has to be on your `PATH`. Keep the clone, because `crew` reads its `roles/` directory.

Developed on macOS with herdr 0.9.5 and Python 3.9.6. Other platforms are untested.

## Before you run it

Each agent is a full Claude Code session that can edit files and run commands on your machine. They start in Claude's `auto` permission mode, which asks you for approval less often than `manual`. Use `--permission-mode manual` if you want to approve actions yourself, and only point `crew` at directories you trust.

Every agent uses tokens from your Claude plan or API account, so a team of three costs more than a single session.

## Usage

    crew new myapp
    crew new myapp --task "Build a recipe sharing app with Next.js and Postgres"
    crew new myapp --agents orchestrator,backend,frontend,tester
    crew new myapp --agents orchestrator,developer,tester:opus
    crew new myapp --dir ~/code/existing-repo

`crew new` creates `~/projects/<name>` (set `CREW_ROOT` to change the parent), runs `git init`, opens a workspace and starts one agent per pane. The default team is `orchestrator,developer,tester`. Talk to the orchestrator.

The orchestrator runs on Opus and the other built-in roles on Sonnet. Override a role with `role:model`, using an alias such as `opus` or a full model ID. Defaults are in `DEFAULT_MODELS` in `crew`. Roles you add use your Claude Code default model unless you list them there.

Claude asks whether you trust a new folder. Answer in the orchestrator pane and the other agents start afterwards.

## Messaging

    crew msg developer "The login form needs a loading state"
    crew msg all < notes.md
    crew status

Agents use the same `crew msg` command with each other. Messages are logged in `.crew/messages.log`.

## Roles

`crew roles` lists them. Each is a Markdown file in `roles/`, and its first line is the description teammates see. Add a file to add a role. `roles/_protocol.md` is appended to every role.

Roles are copied to `.crew/roles/` in the project, where you can edit them for that project. `crew new` keeps existing copies, so delete them to pick up changes or a different team. `.crew/` is ignored by git.

## License

MIT. This is an independent project, not affiliated with Anthropic or herdr.
