# sattyamjjain/scoop-bucket

Scoop bucket for [AgentAuditKit](https://github.com/sattyamjjain/agent-audit-kit), a
security scanner for MCP-connected AI agent pipelines.

```console
> scoop bucket add sattyamjjain https://github.com/sattyamjjain/scoop-bucket
> scoop install sattyamjjain/agent-audit-kit
> aak --version
```

The manifest installs the standalone Windows build (x64 or arm64) from the GitHub
release and puts both `aak` and `agent-audit-kit` on your path.

Each AgentAuditKit release writes `bucket/agent-audit-kit.json` here, rendered from the
release's checksums file by
[`scripts/render_packaging.py`](https://github.com/sattyamjjain/agent-audit-kit/blob/main/scripts/render_packaging.py).
The next release overwrites any hand edit, so change the template,
[`packaging/scoop/agent-audit-kit.json.tmpl`](https://github.com/sattyamjjain/agent-audit-kit/blob/main/packaging/scoop/agent-audit-kit.json.tmpl),
instead. Security issues go to AgentAuditKit's
[security policy](https://github.com/sattyamjjain/agent-audit-kit/blob/main/SECURITY.md).
