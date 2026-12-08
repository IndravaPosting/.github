# Indrava

**Indrava** is a social media scheduler: plan, approve, publish and measure posts across your
channels, from the app or from code. Everything the app does is also an API, an MCP server and a
command line, and this organization holds the open-source toolkit around them.

- App: <https://app.indrava.net>
- API: `https://api.indrava.net/api/v1` (bearer API keys, made under **Developers** in the app)
- Remote MCP server: `https://api.indrava.net/mcp`
- Docs: <https://indrava.forumulate.com>

## Start in 30 seconds

```sh
export INDRAVA_API_KEY=<a key from the Developers screen>
curl -H "Authorization: Bearer $INDRAVA_API_KEY" https://api.indrava.net/api/v1/channels
```

Or pick an SDK below, or add the MCP server to your AI client with `npx -y @indrava/mcp`.

## Repositories

### SDKs

| Repo | Language | Package |
| --- | --- | --- |
| [indrava-node](https://github.com/IndravaPosting/indrava-node) | TypeScript / Node | `@indrava/sdk` |
| [indrava-python](https://github.com/IndravaPosting/indrava-python) | Python | `indrava` |
| [indrava-go](https://github.com/IndravaPosting/indrava-go) | Go | Go module |
| [indrava-ruby](https://github.com/IndravaPosting/indrava-ruby) | Ruby | gem |
| [indrava-php](https://github.com/IndravaPosting/indrava-php) | PHP | Composer package |
| [indrava-java](https://github.com/IndravaPosting/indrava-java) | Java | Maven artifact |
| [indrava-dotnet](https://github.com/IndravaPosting/indrava-dotnet) | C# / .NET | NuGet package |
| [indrava-rust](https://github.com/IndravaPosting/indrava-rust) | Rust | crate |

### CLI and MCP

| Repo | What it is |
| --- | --- |
| [indrava-cli](https://github.com/IndravaPosting/indrava-cli) | The `indrava` command: every API operation is a command (`@indrava/cli`) |
| [indrava-mcp](https://github.com/IndravaPosting/indrava-mcp) | `npx -y @indrava/mcp`: stdio bridge to the remote MCP server for Claude, Cursor, VS Code, Windsurf |

### Automation

| Repo | What it is |
| --- | --- |
| [n8n-nodes-indrava](https://github.com/IndravaPosting/n8n-nodes-indrava) | Community nodes for n8n |
| [indrava-zapier](https://github.com/IndravaPosting/indrava-zapier) | Zapier integration |
| [indrava-make](https://github.com/IndravaPosting/indrava-make) | Make (Integromat) app |
| [indrava-action](https://github.com/IndravaPosting/indrava-action) | GitHub Action: post from a workflow |

### Quickstarts

| Repo | Stack |
| --- | --- |
| [indrava-quickstart-node](https://github.com/IndravaPosting/indrava-quickstart-node) | Node |
| [indrava-quickstart-python](https://github.com/IndravaPosting/indrava-quickstart-python) | Python |
| [indrava-quickstart-nextjs](https://github.com/IndravaPosting/indrava-quickstart-nextjs) | Next.js |
| [indrava-quickstart-cloudflare](https://github.com/IndravaPosting/indrava-quickstart-cloudflare) | Cloudflare Workers |
| [indrava-quickstart-go](https://github.com/IndravaPosting/indrava-quickstart-go) | Go |
| [indrava-quickstart-curl](https://github.com/IndravaPosting/indrava-quickstart-curl) | curl and shell |
| [indrava-examples](https://github.com/IndravaPosting/indrava-examples) | Larger worked examples |

### Tools

| Repo | What it is |
| --- | --- |
| [indrava-openapi](https://github.com/IndravaPosting/indrava-openapi) | The OpenAPI 3 spec every SDK is generated from, with rendered docs |
| [indrava-postman](https://github.com/IndravaPosting/indrava-postman) | Postman collection and environment |
| [indrava-skills](https://github.com/IndravaPosting/indrava-skills) | Agent skills (Claude and others) for writing, repurposing and scheduling posts |

## Contributing and support

Read [CONTRIBUTING](https://github.com/IndravaPosting/.github/blob/main/CONTRIBUTING.md),
[SUPPORT](https://github.com/IndravaPosting/.github/blob/main/SUPPORT.md) and the
[security policy](https://github.com/IndravaPosting/.github/blob/main/SECURITY.md).
Everything here is MIT licensed.
