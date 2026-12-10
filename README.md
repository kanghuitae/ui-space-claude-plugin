# UI Space for Claude

UI Space connects Claude to one project's saved design system. Claude can read
design tokens, light and dark CSS variables, component source and usage guides,
image assets, and project files. The included skills help Claude apply those
materials when implementing an interface in a project you are working on.

The connection is read-only. It does not create, edit, delete, or publish content
in UI Space. Your API key selects the project, so no workspace ID or project ID
needs to be copied into the plugin. Unsaved edits in the UI Space application
are not returned until you save them.

**Version:** 1.0.0 · **Publisher:** UI Space (kanghuitae)

## Claude Code 설치

최신 Claude Code에서 다음 두 명령을 실행합니다.

```sh
claude plugin marketplace add https://ui-studio-web-staging.up.railway.app/plugins/marketplace.json
claude plugin install ui-space@ui-space
```

Claude Code 대화 안에서는 다음 명령을 사용할 수 있습니다.

```text
/plugin marketplace add https://ui-studio-web-staging.up.railway.app/plugins/marketplace.json
/plugin install ui-space@ui-space
```

1. [UI Space](https://ui-studio-web-staging.up.railway.app)에서 연결할 프로젝트를 선택합니다.
2. **프로젝트 관리 → 내보내기 · API**에서 해당 프로젝트의 읽기 전용 API 키를 만듭니다. 키 생성에는 관리자 권한이 필요합니다.
3. Claude Code가 표시하는 **UI Space API key** 보안 입력란에 키를 입력합니다. 설정 창을 다시 열려면 `/plugin configure ui-space@ui-space`를 사용합니다.
4. 새 세션을 시작하거나 `/reload-plugins`로 플러그인을 다시 읽고, 아래와 같이 요청합니다.

> UI Space에 연결된 프로젝트의 토큰과 컴포넌트를 확인해서 로그인 화면을 구현해줘.

직접 실행할 수 있는 스킬은 `/ui-space:apply-design-tokens`와
`/ui-space:use-components`입니다. 키를 대화창, 소스 코드, 커밋, 설치 명령에
붙여 넣지 마세요. 다른 프로젝트로 연결하려면 그 프로젝트에서 발급한 키로
플러그인 설정을 변경합니다.

## Claude 앱 · Cowork 연결

Claude 앱과 Cowork는 Claude Code의 플러그인 API 키 입력을 자동으로 공유하지
않습니다. **Customize → Connectors → Add custom connector**에서 다음과 같이
같은 서버를 직접 연결합니다.

- 이름: **UI Space**
- 서버 URL: `https://ui-studio-web-staging.up.railway.app/mcp`
- 인증: **API key**
- Send as: **Authorization: Bearer**
- 값: 선택한 프로젝트의 API 키만 입력합니다.

예전 설정 화면에 API key 선택지가 없으면 **No sign-in**을 선택한 뒤
**Request headers**에서 `Authorization`을 추가하고 값에 `Bearer `와 API 키를
함께 입력합니다. 이 입력 방식에서는 `Bearer `를 자동으로 붙여주지 않습니다.
두 인증 설정 방식을 동시에 적용할 필요는 없습니다.

Team 또는 Enterprise에서는 관리자가 등록한 고정 키를 조직 구성원이 함께
사용합니다. 공유하려는 프로젝트에 대해서만 연결하세요. 연결한 뒤에는 Claude에
UI Space 프로젝트의 토큰 또는 컴포넌트를 읽어 달라고 요청합니다.

이 ZIP의 `userConfig` API 키 입력과 자동 MCP 헤더 설정은 **Claude Code용**입니다.
Cowork는 기본값이 없는 플러그인 설정값을 입력받지 않으므로 위 수동 커넥터
연결이 필요합니다. 플러그인 ZIP을 Claude 앱에 업로드해 스킬을 사용하는 경우에도
서버 인증은 수동으로 설정해야 합니다.

## Available tools

| Tool | Returns |
| --- | --- |
| `get_project` | Connected project and brand context |
| `list_tokens` | Saved design token values |
| `get_token_css` | Exported light/dark CSS variables |
| `list_components` | Component summaries |
| `get_component` | One component's code, types, and usage guide |
| `list_assets` | Asset metadata |
| `get_asset` | One asset's content |
| `list_files` | Project file metadata |
| `get_file` | One project file's content |

Use the input fields advertised by each tool. List responses can be paginated.
The plugin does not expose member management, invitations, comments, version
restoration, or a write API. Claude can still edit a local application when you
ask it to; those edits use Claude's other tools and do not update UI Space.

## Privacy and data flow

The distributed plugin contains Markdown instructions, JSON configuration,
and the UI Space icon.
It contains no executable program, installation hook, telemetry code, or API
key. It does not scan your filesystem or upload a local repository by itself.

For each tool call, Claude sends the tool arguments and the configured bearer
credential over HTTPS to the UI Space server shown above. UI Space checks the
key against the project it was issued for, reads the requested saved data, and
returns it to Claude. Retrieved project content therefore enters your Claude
session and is handled under your Claude account's settings and terms. The
plugin does not introduce a separate analytics destination or data store.

The API key remains valid until it is revoked in the project's **내보내기 · API**
screen. UI Space stores the key's hash rather than its plaintext value. Key
creation and revocation are recorded in the workspace audit log. The plugin
does not add a separate retention policy for your project records or Claude
conversations; managing those records remains with the respective applications.

Never put credentials in URLs or upload them with the plugin. If a key was
exposed, revoke it in UI Space and configure a replacement through the secure
input. The downloadable files are generic and contain no project data.

Read the [plugin privacy information](https://ui-studio-web-staging.up.railway.app/claude/privacy.html)
and [installation guide](https://ui-studio-web-staging.up.railway.app/claude/) for
the published connection details.

## Update, remove, and troubleshoot

Update an installed copy:

```sh
claude plugin update ui-space@ui-space
```

Remove it:

```sh
claude plugin uninstall ui-space@ui-space
```

Uninstalling does not revoke your UI Space API key. Revoke the key separately
when it should no longer grant access. When changing a Claude app connector's
credential, remove and re-add that connector with the replacement key if its
settings do not support editing authentication.

- **Unauthorized / API key error:** check that the key is from the intended project and has not been revoked. Use the secure configuration screen to replace it.
- **No components:** a new UI Space project can have an empty component library. Create and save components in UI Space before requesting them from Claude.
- **Old values:** save the UI Space project, then call the tools again.
- **Archive source or configuration unsupported:** update Claude Code. Do not work around the error by hardcoding a key in the downloaded files.
- **Network error:** verify that the published UI Space application is reachable and that your organization's network permits its HTTPS host.

This is a directly distributed UI Space plugin. Distribution from this URL does
not mean it has been listed, reviewed, or endorsed by Anthropic. Use is governed
by the included [limited-use license](LICENSE).
