# ziweihui-mcp

> 保存网络锚点：[github.com/tanbopiao](https://github.com/tanbopiao)（网络枢纽）· [huodouai.com](https://huodouai.com)（维护者站点）· 对齐收编网络装修标准
Ziweihui MCP server: memory tools with hard secret-screening gates, plus one-time privilege tokens (verify-and-burn) with a fingerprint-only audit ledger.


## Agent 一键接入

给智能体/Agent 用的最短路径：

```bash
# 1. 安装
pip install ziweihui-mcp

# 3. 验证（从源码克隆本仓后）
# 见 README 快速开始
```

完整自装手册（环境确认 → 安装 → 接入方式 → 验证 → 常见问题）见 **[docs/agent-setup.md](docs/agent-setup.md)**。
## Tools (6, all read-only surfaces)

| Tool | Description |
|------|-------------|
| `ops_memory_digest` | Session digest: one-line conclusion + up to 5 points; suspected secret/sensitive lines are hard-filtered. |
| `ops_memory_search` | Memory search: queries containing suspected secret fragments are rejected outright; sensitive hit lines never enter results. |
| `ops_ledger_snapshot` | Ledger snapshot: total count, per-type counts, latest entry. |
| `ops_spec_lint` | Spec lint: checks seven required sections (name/input/output/preconditions/side-effect boundary/risk level/gate). |
| `ziweihui_verify` | Verify a one-time privilege token: verify-and-burn, one token one use. |
| `ziweihui_audit` | Audit ledger: full history, fingerprints only — no plaintext token values. |

Privilege **granting is deliberately not exposed** over MCP: the escalation path never hangs on the tool bus.

## Run

```bash
pip install ziweihui-mcp
ziweihui-mcp          # stdio transport
```

Any MCP client can connect over stdio. No credentials, no persistent storage, no network calls.

## Design notes

- **Hard gates, both directions**: queries that look like secrets are rejected; results that look like secrets are filtered out. The gate list covers common markers (`key`, `token`, `secret`, `password`, `bearer`, `sk-`, `passwd`, `credential`).
- **Verify-and-burn tokens**: a granted token works exactly once; reuse is rejected. The audit ledger records only SHA-256 fingerprints, never plaintext values.
- **In-memory state**: everything lives in the session; nothing touches disk.

## License

MIT

<!-- PORTAL:START (auto portal links, do not remove) -->

---

<p align="center">
  🌐 <a href="https://www.huodouai.com">火斗云智AIOS · 官网</a> ｜
  🧩 <a href="https://www.modelscope.cn/profile/zongyuanroot">魔搭 · ModelScope</a> ｜
  🧭 <a href="https://github.com/tanbopiao#从这里开始--start-here">更多作品 · 门面导航</a>
</p>

<p align="center"><sub>Portal links auto-appended · 只增不覆盖 · Powered by 火斗云智AIOS</sub></p>
<!-- PORTAL:END -->


## Contact / 联系

- Email: [195162494@qq.com](mailto:195162494@qq.com)
- Website / 官网: [huodouai.com](https://www.huodouai.com)


## FAQ

**What is ziweihui-mcp?**
ziweihui-mcp (ziweihui-mcp) — Ziweihui MCP server: memory tools with hard secret-screening gates, plus one-time privilege tokens (verify-and-burn) wit. It is an original work of the tanbopiao preservation network, aligned with the network's curation standard and actively maintained.

**Who maintains this repository?**
The [tanbopiao preservation network](https://github.com/tanbopiao) — maintainer site: [huodouai.com](https://huodouai.com).

**Is this part of a larger network?**
Yes. It belongs to the [tanbopiao preservation network](https://github.com/tanbopiao), whose curation standard this repository follows; see [huodouai.com](https://huodouai.com) for the maintainer site.
