---
{title: Shell Sandboxing,linkTitle: Shell sandboxing,weight: 40,group: Tools}
---

# Shell Sandboxing

AIVAX offers a virtual shell environment that can be used by agent assistants to execute terminal commands during inference. This feature is especially useful for tasks such as data manipulation, API calls, script execution, and workflows that are easier to express as command-line operations.

The shell environment allows moving selected model tools to the shell side, turning them into commands invoked through the shell's unified `tool` command. This is useful when you have many tools and do not want to expose all of them directly to the model, or when a tool is easier to use with JSON arguments and pipes.

When you enable virtual Bash in an AI Gateway or a Chat Completions request, the model sees a `shell` tool with one argument: `command`. Commands run in a sandboxed shell with a workspace mounted at `/home/workspace`. Each command has a time limit and a cap on the output returned to the model; see [Pricing and limits](#pricing-and-limits).

## Enable virtual Bash for one request

With a private API key, add `sandboxing` to a [Chat Completions request](/docs/inference/chat-completions/concepts.md#endpoint). The required `mode` accepts only `virtualbash`. This example gives the model a temporary workspace without network commands:

```json
{
    "model": "@openai/gpt-6-luna",
    "messages": [
        { "role": "user", "content": "Use the shell to sort these names: Zoe, Ana, Luca." }
    ],
    "sandboxing": {
        "mode": "virtualbash",
        "options": { "allowInternetAccess": false }
    }
}
```

If `model` names an AI Gateway, omit `options` to keep its shell settings. Supplying `options` replaces those settings for this request. For example, if the gateway disables network commands and you send only `culture`, network commands are enabled again by default. Include `allowInternetAccess: false` to keep them disabled.

| Field in `sandboxing.options` | Default | Effect |
| --- | --- | --- |
| `allowInternetAccess` | `true` | Enables [network commands](#internet-access). |
| `allowDataPersistence` | `false` | Set to `true` and send a nonempty top-level `user` to [keep files](#data-persistence) across requests for that user. |
| `toolList` | `[]` | Matches server-side tool names, ignoring case. Use `*` for any sequence of characters and `?` for one character. |
| `toolExclusionMode` | `WhiteList` | Moves matching tools into the shell's `tool` command. Use `BlackList` to move eligible tools that do not match instead. See [Adapting tools for shell](#adapting-tools-for-shell). |
| `culture` | `""` (invariant) | Sets the language for day and month names, for example `pt-BR`. |

## Design for the limits

The command timeout and output cap shape how shell tools should behave. Keep commands fast and their output narrow: filter server-side with `grep`, `awk`, or query flags before printing, and prefer tools that return CSV or line-delimited rows the model can slice with pipes. When a result legitimately exceeds the cap, split the work — one command to list or count, follow-ups to fetch slices — or write the full output to a workspace file and read the relevant part back through the Shell file API below.

Long-running operations do not belong in an inference command. Move exports, bulk transforms, and polling loops to [Batch](../inference/batch/workflows.md) or an external job, and let the shell handle the interactive slices.

## Adapting tools for shell

In the virtual shell interface, standard command-line utilities and registered shell modules are available, along with a single `tool` command that invokes the tools moved into the shell. The `tool` command accepts JSON arguments that match the tool's JSON Schema, so you can still combine its output with the shell's text manipulation tools, for example:

```bash
tool get_users -d '{"filter": "active", "format": "csv"}' | grep "John Doe" | awk -F, '{print $1, $2}'
```

In the line above, `get_users` is a custom tool that returns a list of users in CSV format. The `grep` command filters the results to find "John Doe", and `awk` extracts and formats the desired columns. This tool may have been defined by [MCP](/docs/tools/mcp), [built-in tools](/docs/tools/builtin-tools) or be a [protocol tool](/docs/tools/protocol-functions).

Tools moved into the shell are no longer exposed as direct model functions, except reserved tools such as `shell` and `read_skill`. Configure the shell tool list as either:

- `WhiteList`: only listed tools are available through the `tool` command.
- `BlackList`: listed tools remain direct model tools, and the other non-reserved tools are available through the `tool` command.

Use the runtime function name when listing tools, such as `web_search`, `open_url`, `request`, or a protocol/MCP function name. The `tool` command supports:

```bash
tool <tool_name> -d '{"argument": "value"}'      # pass arguments as JSON
echo '{"argument": "value"}' | tool <tool_name>  # read arguments from standard input
cat arguments.json | tool <tool_name>            # read arguments from a file
tool <tool_name>                                 # invoke a tool with no arguments, or read piped JSON
```

Run `tool` or `tool --help` to list the available tools and their descriptions. Run `tool <tool_name> --help` to see a tool's argument schema, notes, and example.

Prefer the whitelist when the model needs a small, predictable command set. Prefer the blacklist when most tools are shell-friendly and only a few must stay as direct functions.

## Data persistence

It is possible to define data persistence for the shell environment. When `allowDataPersistence` is enabled and the inference context has a user external ID, AIVAX mounts a persistent workspace scoped to the account and user. This allows the agent to keep files across conversations and sessions for that identified user.

If persistence is disabled, or the inference context has no user external ID, the shell uses an in-memory filesystem and the workspace is discarded after the inference iteration.

Enable persistence only for data the user expects to survive — working documents, generated reports, configuration they manage. Keep secrets, credentials, and other users' data out of the persistent workspace: anything written there endures beyond the session that created it.

## Internet access

By default, the shell has internet access through `curl`, `wget` and `ping`. To remove these commands, set `sandboxing.options.allowInternetAccess` to `false` in the request or `bashOptions.allowInternetAccess` to `false` in the gateway. `toolList` controls which tools move into the shell, not which native commands are available.

## Pricing and limits

See [Shell limits](/docs/pricing/plans-and-limits.md#shell).

## Shell file API

AIVAX also exposes Shell I/O endpoints under `/api/v1/shell/io` for authenticated accounts. Every request requires the `X-Shell-User-Id` header, which scopes the filesystem sandbox the endpoint operates on.

With these endpoints, you can list directories, download files, inspect file metadata, create temporary public file addresses, upload files, create directories, and delete files or directories. Uploads have a maximum request body size; see [Pricing and limits](#pricing-and-limits).

Reference:

<script src="https://inference.aivax.net/apidocs?embed-target=List%20Directory&r=https%3A%2F%2Finference.aivax.net%2Fapidocs"></script>
<script src="https://inference.aivax.net/apidocs?embed-target=Download%20File&r=https%3A%2F%2Finference.aivax.net%2Fapidocs"></script>
<script src="https://inference.aivax.net/apidocs?embed-target=Get%20File%20Details&r=https%3A%2F%2Finference.aivax.net%2Fapidocs"></script>
<script src="https://inference.aivax.net/apidocs?embed-target=Get%20File%20Public%20Address&r=https%3A%2F%2Finference.aivax.net%2Fapidocs"></script>
<script src="https://inference.aivax.net/apidocs?embed-target=Upload%20File&r=https%3A%2F%2Finference.aivax.net%2Fapidocs"></script>
<script src="https://inference.aivax.net/apidocs?embed-target=Create%20Directory&r=https%3A%2F%2Finference.aivax.net%2Fapidocs"></script>
<script src="https://inference.aivax.net/apidocs?embed-target=Delete%20File&r=https%3A%2F%2Finference.aivax.net%2Fapidocs"></script>
<script src="https://inference.aivax.net/apidocs?embed-target=Delete%20Directory&r=https%3A%2F%2Finference.aivax.net%2Fapidocs"></script>
