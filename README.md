# UI Space for Claude

Sign in to UI Space to connect your account's saved design systems to Claude.
No API key is required. Claude opens UI Space's login and permission screen;
after you approve read-only access, it can list accessible projects and read
the project you choose. The included skills help apply saved design tokens,
light and dark CSS variables, component source and usage guides, image assets,
and project files when implementing your interface.

This connection does not create, edit, delete, or publish content in UI Space.
Choose a project for each task. Unsaved edits are not returned until you save
them in UI Space.

**Version:** 1.2.1 · **Publisher:** UI Space (kanghuitae)

## Claude Code 설치

최신 Claude Code에서 다음 두 명령을 실행합니다.

```sh
claude plugin marketplace add https://ui-space.up.railway.app/plugins/marketplace.json
claude plugin install ui-space@ui-space
```

Claude Code 대화 안에서는 다음 명령을 사용할 수 있습니다.

```text
/plugin marketplace add https://ui-space.up.railway.app/plugins/marketplace.json
/plugin install ui-space@ui-space
```

1. 새 세션을 시작하거나 `/reload-plugins`로 플러그인을 불러옵니다.
2. `/mcp`를 실행하고 UI Space 서버를 선택해 로그인합니다.
3. 브라우저에서 기존 UI Space 계정으로 로그인하고, 계정과 읽기 권한을 확인한 뒤 **연결 허용**을 누릅니다. 이미 로그인했다면 승인 화면으로 이어집니다.
4. Claude로 돌아와 사용할 프로젝트를 선택합니다.

> UI Space에서 접근 가능한 프로젝트를 보여줘. 내가 선택한 프로젝트의 토큰과 컴포넌트로 로그인 화면을 구현해줘.

스킬은 `/ui-space:apply-design-tokens`와 `/ui-space:use-components`입니다.
프로젝트를 바꿀 때 다시 로그인할 필요는 없습니다. 대상이 불분명하고 여러
프로젝트가 있으면 Claude가 어떤 프로젝트를 사용할지 물어봅니다.

## Claude 앱 · Cowork 연결

Claude의 **Customize → Connectors → Add custom connector**에서 연결합니다.

| 설정 | 값 |
| --- | --- |
| 이름 | UI Space |
| 서버 URL | `https://ui-space.up.railway.app/mcp` |
| 인증 | OAuth 로그인 / 지금 로그인 |

서버 주소를 입력한 뒤 연결하면 UI Space 로그인·승인 화면이 열립니다.
기존 UI Space 계정으로 로그인하고 읽기 권한을 승인한 뒤 Claude로 돌아옵니다.
클라이언트 ID, 클라이언트 시크릿 또는 요청 헤더를 직접 입력할 필요가 없습니다.
Claude에서 연결을 켜고 먼저 접근 가능한 프로젝트 목록을 요청하세요.
계정별 승인으로 연결되므로 각 사용자는 자신이 접근할 수 있는 프로젝트를 읽습니다.

## Available tools

| Tool | Returns |
| --- | --- |
| `list_projects` | Accessible projects, workspace names, roles, and item counts |
| `get_project` | Selected project and brand context |
| `list_tokens` | Saved design token values |
| `get_token_css` | Exported light/dark CSS variables |
| `list_components` | Component summaries |
| `get_component` | One component's code, types, and usage guide |
| `list_assets` | Asset metadata |
| `get_asset` | One asset's content |
| `list_files` | Project file metadata |
| `get_file` | One project file's content |

Start with `list_projects`, then pass a returned `id` as `projectId` to the
other nine tools. The account connection requires an explicit project; the
server never silently selects one. Follow each tool's input schema and
pagination. Current workspace membership and connection validity are checked
on every request. Removing membership blocks that workspace's projects on the
next request. Account access can expand when you join another workspace.

The plugin does not expose member management, invitations, comments, version
restoration, or a write API. Claude can still edit your local application when
you ask; those changes use Claude's other tools and do not update UI Space.

## Connection and privacy

The plugin contains Markdown instructions, JSON configuration, and the UI Space
icon. It contains no executable program, installation hook, telemetry code,
password, or token. It does not scan your filesystem or upload a repository.

Login uses OAuth authorization code flow with PKCE. Your password is entered
only on UI Space's login page. Claude receives an access token for this MCP
server, not your UI Space password or browser session. Each approval is a
separate connection that you can revoke in **계정 메뉴 → 설정 → 연결된 앱**.

Access tokens last up to one hour. Claude can refresh them automatically within
the connection's 30-day lifetime; refreshing rotates the refresh token. After
the connection expires or is revoked, sign in and approve again. UI Space stores
only hashes of issued authorization codes and tokens, together with the client,
account, permission, expiry, and revocation records needed to manage access.

For a tool call, Claude sends its token and arguments over HTTPS to UI Space.
UI Space checks the connection and current membership, then returns the
requested saved data. Returned project content enters your Claude session and
is handled under your Claude account's settings and terms. The plugin adds no
separate analytics destination. Revocation stops future calls; it does not
delete content already sent to Claude.

Read the [connection data information](https://ui-space.up.railway.app/claude/privacy.html)
and [installation guide](https://ui-space.up.railway.app/claude/).

## Update and remove

Version 1.2.1 moves the connection to `https://ui-space.up.railway.app`.
If your marketplace still uses the previous address, open `/plugin` →
**Marketplaces**, select `ui-space`, and remove that registration after reviewing
the plugins shown in the confirmation. Then run the installation commands above
to register the new address and reinstall UI Space. For a custom connector,
replace its server URL with `https://ui-space.up.railway.app/mcp`, or add a new
connector with that URL. Sign in and approve the connection again; authorization
for the previous server address does not transfer to the new one.

Once your marketplace uses the new address, update with:

```sh
claude plugin marketplace update ui-space
claude plugin update ui-space@ui-space
```

Version 1.2.0 removes the API-key field and static Authorization header. Reload
the plugin and authenticate through `/mcp`. If you manually configured a custom
connector with an Authorization header, remove that header and reconnect using
OAuth. A manually supplied bearer header prevents Claude Code from starting
OAuth when that credential fails.

Uninstall with `claude plugin uninstall ui-space@ui-space`. Revoke its UI Space
connection separately in **설정 → 연결된 앱** when access should end.

Existing account API keys remain available for manual integrations and the
REST export API. Existing project-only keys keep their original project scope;
they are not converted to account access. Manage account keys in account
settings and revoke project-only keys from the project's export screen.
Previously issued keys are not revoked by updating the plugin.

## Troubleshooting

- **Sign-in required:** open `/mcp` in Claude Code and authenticate the UI Space server, or reconnect in the Claude app's connector settings.
- **Approval expired:** start the connection again from Claude. Use the same browser from login through approval.
- **OAuth does not start:** remove a manually configured Authorization header and reconnect. Update Claude Code if needed.
- **Project required / inaccessible:** call `list_projects`, choose the project, and pass its returned `id` as `projectId`. Check your UI Space membership if it is missing.
- **No components / old values:** create and save the content in UI Space, then read it again.
- **Network error:** verify that the published UI Space application is reachable and your network permits its HTTPS host.

This is a directly distributed UI Space plugin. This distribution does not mean
it has been listed, reviewed, or endorsed by Anthropic. Use is governed by the
included [limited-use license](LICENSE).
