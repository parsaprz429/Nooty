# NootyCLI developer guide

<div dir="ltr" lang="en">


[Home](../README.md) · [Persian guide](cli-fa.md) · [CLI](../NootyCLI/README.md) · [Beta](../NootyCLI/Beta/README.md)

## 1. What is NootyCLI?

NootyCLI is a terminal interface for working with language models on programming tasks. It accepts natural-language requests and can operate on a selected project workspace. The repository contains two independent Go programs.

| Edition | Source | Scope |
| --- | --- | --- |
| Main | [nooty.go](../NootyCLI/nooty.go) | Chat and interactive agent workflow |
| Beta | [nooty.go](../NootyCLI/Beta/nooty.go) | Experimental provider selection, workspace map and additional modes |

Beta behavior can change. Choose the edition whose commands match your needs.

## 2. Build and launch

Install Go and run one of these commands from the repository root.

```bash
go build -o nooty NootyCLI/nooty.go
./nooty
```

For Beta

```bash
go build -trimpath -o nooty-beta NootyCLI/Beta/nooty.go
./nooty-beta
```

On Windows use an .exe output name and launch it from PowerShell. Each source file is built separately because both declare a main package and entry point. The programs use the Go standard library.

The Bash installers are in the respective source directories. Read them before running them because they may install dependencies and write to system directories.

## 3. First session

1. Launch the binary.
2. Run `/config` to configure the model and API connection. Hosted models require a compatible provider account.
3. Set an existing project directory with `/workspace set <path>`.
4. Use `/mode chat` for conversation or `/mode cli` for interactive project work.
5. Enter a task in natural language and review the proposed plan before approving it.

Example request

```text
Explain the structure of this Go project and suggest a small documentation improvement.
```

## 4. Commands

| Command | Purpose |
| --- | --- |
| `/help` | Show the edition's command reference |
| `/config` | Open configuration |
| `/model list` | Browse available models |
| `/mode chat` | Select conversational mode |
| `/mode cli` | Select interactive agent mode |
| `/workspace show` | Display the project directory |
| `/workspace set <path>` | Select an existing directory |
| `/memory list` | List saved notes |
| `/memory add <note>` | Add a persistent note |
| `/memory forget <id>` | Remove a note |
| `/history` | Display session history |
| `/exit` | End the session |

Beta also provides `/provider`, `/map` and `/mode auto`. Automatic mode can approve actions without asking for each plan. Use interactive mode when you want to review the plan.

## 5. How the program works

The entry point loads configuration and saved notes from the user's .nooty directory. The interactive loop reads lines from standard input. Slash-prefixed input is dispatched to command handlers. Ordinary text is sent through the chat or agent path according to the active mode.

In Beta, the agent path requests a plan, displays it and then processes model responses in a bounded loop. The interactive mode asks for plan approval. The workspace map identifies selected source declarations using patterns, so it may omit declarations it cannot recognize.

## 6. Source map

| Function | Responsibility |
| --- | --- |
| `main` | Initialize application state and start the interface |
| `repl` | Read and route terminal input |
| `handleSlashCommand` | Dispatch interactive commands |
| `handleChat` | Select chat or agent processing |
| `buildMessages` | Assemble conversation context |
| `streamResponse` | Display streamed model output |
| `runAgentLoop` | Coordinate planning and iterative execution |
| `loadConfig` / `saveConfig` | Read and write configuration |
| `loadMemories` / `saveMemories` | Read and write persistent notes |

Function details vary by edition. Read the corresponding source file for implementation details.

## 7. Local state

Configuration is stored in `~/.nooty/config.json` and notes in `~/.nooty/memories.json`. Configuration can contain an API key. Keep these files private and exclude them from version control. The Beta configuration includes provider name, endpoint, model, mode and workspace fields.

## 8. Troubleshooting

- If Go cannot be found, install the Go toolchain and reopen the terminal.
- If the provider rejects a request, verify the selected model, account and endpoint.
- If a workspace cannot be selected, check that the directory exists.
- If commands differ from this guide, check `/help` in the running edition.

## 9. Contributing

See [CONTRIBUTING](../CONTRIBUTING.md) and [LICENSE](../LICENSE). Include the edition and reproduction steps when reporting a problem.


</div>
