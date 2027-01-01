# agenteca-gemini

The Agenteca extension for **Gemini CLI**. It adds the `hub` skill and connects to the hosted Agenteca MCP server, so you can search, inspect, install, update and remove AI agent packages without leaving the tool.

Agenteca is a catalog and manager for agent packages: skills, agents, commands, hooks and MCP servers, installed from git repositories into Gemini CLI and fifteen other coding assistants. Browse the catalog at [agenteca.org](https://agenteca.org).

## Install

```bash
gemini extensions install https://github.com/Agenteca/agenteca-gemini
```

Gemini CLI asks you to confirm, then loads the `hub` skill, the `/hub` command and the hosted MCP server. `gemini extensions update agenteca` updates it; `gemini extensions uninstall agenteca` removes it.

## Use

| Command                      | What it does                                               |
| ---------------------------- | ---------------------------------------------------------- |
| `/hub search <words>`        | Search the catalog                                         |
| `/hub info <package>`        | Show what a package contains before installing it          |
| `/hub install <package>`     | Install, after showing the plan and getting your agreement |
| `/hub update [package]`      | Update                                                     |
| `/hub remove <package>`      | Remove the package and its files                           |
| `/hub list`, `/hub outdated` | Installed packages, available updates                      |
| `/hub audit`                 | Checks again what is installed: known traps, lost files    |
| `/hub login`, `/hub spaces`  | Your company's private space: sign in, see what it accepts |

If another extension also has a `/hub` command, Gemini CLI names this one `/agenteca.hub`. You can also just ask, for example "find a skill that reviews pull requests".

## What this plugin connects to, runs and writes

Nothing here is hidden; this section lists all of it.

- **It connects to one remote MCP server, which only reads.** Searching and reading packages goes through the Agenteca MCP server at `https://agenteca.org/mcp` (`catalog_search`, `package_info`, `catalog_uses`, `catalog_packs`). Nothing is started on your computer for that.
- **It runs `ahub` only to install, update or remove, and to read the private space of your company, and only with your approval.** The skill has Gemini CLI run `npx -y @agenteca/cli@0.19.0 …` (with `--tool gemini` to install) in your project: `npx` downloads that exact version of [`@agenteca/cli`](https://github.com/Agenteca/agenteca-cli) and `@agenteca/core` from npm (open source, Apache-2.0). The skill first shows the plan (`--dry-run`) and applies it only after you agree. Installing needs Node.js 22 or later and [Git](https://git-scm.com/downloads) on the computer; searching and reading do not.
- **It fetches the git repositories of the packages you install.** `ahub` clones them with `git`. No code from a package is executed during installation.
- **It writes files in your project, after you agree.** Installing a package writes that package's agents, skills, commands, hooks and MCP server entries where Gemini CLI reads them, plus `apm.yml` and `apm.lock.yaml`. Every write is listed in a plan first, and a file you edited by hand is never overwritten without a separate agreement. What Gemini CLI cannot receive is listed as a warning, never guessed.
- **What it sends, and to whom.** The hosted MCP server receives your searches and the names of the packages you read. `ahub` contacts npm, the git hosts of the packages you install and the Agenteca catalog; when a package listed there is installed, updated, removed or fails to install, it tells the catalog the package name, its version (not for a removal), the target tool and, for a failure, the reason from a short fixed list, never the error message: no identifier, no IP address kept, nothing about your project. The first time, it explains this and sends nothing. To turn it off: `ahub config set install-count off` (or `DO_NOT_TRACK=1`). Details: [agenteca.org/privacy](https://agenteca.org/privacy).
- **It asks for no credentials.** Access to private repositories relies on your existing git configuration. If you sign in for the private space of your company (`/hub login`, with a code that you enter yourself on GitHub, on agenteca.org for the Google or Microsoft account of your company, or on the site of your company), `ahub` keeps that sign-in on your computer and sends it only to that server, which records who read or installed which extension of the space.
- **It has no hooks.**

Each package is scanned before installation (invisible Unicode, download-and-execute commands, and similar patterns). A package with a critical finding cannot be installed from the agent. The scan catches known tricks; it does not prove a package is safe, so read what you install.

## What is in this repository

| File | Role |
| ---- | ---- |
| `gemini-extension.json` | Gemini CLI extension manifest, with the hosted MCP server (`httpUrl`) |
| `commands/hub.toml` | The `/hub` command |
| `skills/hub/SKILL.md` | The `hub` skill |

## Status

Version 0.1.22. Searching and reading go through `https://agenteca.org/mcp`; installing runs `@agenteca/cli` 0.19.0, which supports Gemini CLI (`--tool gemini`). Checked: the manifests follow the Gemini CLI documentation of 2026-12-19, and `scripts/validate.mjs` passes. Tried on 24 December 2026 in Gemini CLI 0.74.1 on Linux, without an account: the plugin installs and loads, its command is offered and the MCP server connects. Not tried: a conversation with a model.

## Development

```bash
node scripts/validate.mjs
```

## License

Apache-2.0.
