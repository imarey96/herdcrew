# crew

Starts a team of Claude Code agents in a new herdr workspace. Needs `herdr`, `claude` and Python 3.9+.

    crew new myapp
    crew new myapp --task "Build a recipe sharing app with Next.js and Postgres"
    crew new myapp --agents orchestrator,backend,frontend,tester
    crew new myapp --agents orchestrator,developer,tester:opus
    crew new myapp --dir ~/code/existing-repo

`crew new` creates `~/projects/<name>` (set `CREW_ROOT` to change the parent), runs `git init`, opens a workspace and starts one agent per pane. The default team is `orchestrator,developer,tester`. Talk to the orchestrator.

The orchestrator runs on Opus and the other built-in roles on Sonnet. Override a role with `role:model`, using an alias such as `opus` or a full model ID. Defaults are in `DEFAULT_MODELS` in `crew`. Roles you add use your Claude Code default model unless you list them there.

Claude asks whether you trust a new folder. Answer in the orchestrator pane and the other agents start afterwards.

Agents run in Claude's `auto` permission mode. Use `--permission-mode` to change it.

## Messaging

    crew msg developer "The login form needs a loading state"
    crew msg all < notes.md
    crew status

Agents use the same `crew msg` command with each other. Messages are logged in `.crew/messages.log`.

## Roles

`crew roles` lists them. Each is a Markdown file in `roles/`, and its first line is the description teammates see. Add a file to add a role. `roles/_protocol.md` is appended to every role.

Roles are copied to `.crew/roles/` in the project, where you can edit them for that project. `crew new` keeps existing copies, so delete them to pick up changes or a different team. `.crew/` is ignored by git.
