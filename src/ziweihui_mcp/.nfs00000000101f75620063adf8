# 紫薇讳 · MCP 服务（ziweihui-mcp）
# 暴露面：算子层四件（digest/search/snapshot/lint）+ 特权令只读面（verify/audit）。
# 「赐」不进 MCP：越权口不挂工具总线（帝座独赐）。
# 运行：ziweihui-mcp（stdio 传输）

import json
import os

from mcp.server.fastmcp import FastMCP

from ziweihui_mcp.ziweihui import Ziweihui


def _load_operator(op_name: str, file_name: str):
    """按目录名加载算子：operators/ops.<域>.<名>/<名>.py，取 run(inputs) 接口。"""
    import importlib.util

    root = os.path.dirname(os.path.abspath(__file__))
    path = os.path.join(root, "operators", op_name, file_name)
    spec = importlib.util.spec_from_file_location(f"ziweihui_ops.{op_name}", path)
    mod = importlib.util.module_from_spec(spec)
    spec.loader.exec_module(mod)
    return mod.run


_digest_mod = type("M", (), {"run": _load_operator("ops.memory.digest", "digest.py")})
_search_mod = type("M", (), {"run": _load_operator("ops.memory.search", "search.py")})
_snapshot_mod = type("M", (), {"run": _load_operator("ops.ledger.snapshot", "snapshot.py")})
_lint_mod = type("M", (), {"run": _load_operator("ops.spec.lint", "lint.py")})

mcp = FastMCP("ziweihui")


@mcp.tool()
def ops_memory_digest(session_id: str, content: str) -> str:
    """会话摘要：结论一行 + 要点至多五行；疑似密钥/敏感行自动过滤（硬筛门）。"""
    return json.dumps(_digest_mod.run({"session_id": session_id, "content": content}), ensure_ascii=False)


@mcp.tool()
def ops_memory_search(query: str, corpus: dict) -> str:
    """记忆检索：query 含疑似密钥片段直接拒查；命中敏感行不进结果。纯只读。"""
    return json.dumps(_search_mod.run({"query": query, "corpus": corpus}), ensure_ascii=False)


@mcp.tool()
def ops_ledger_snapshot(entries: list) -> str:
    """台账快照：总数、按类型计数、最新一条；缺 type 计入「未分类」。纯只读。"""
    return json.dumps(_snapshot_mod.run({"entries": entries}), ensure_ascii=False)


@mcp.tool()
def ops_spec_lint(spec_text: str) -> str:
    """语义规格校验：七项必备条目（算子名/输入/输出/前置条件/副作用边界/风险级别/筛门）齐全性。纯只读。"""
    return json.dumps(_lint_mod.run({"spec_text": spec_text}), ensure_ascii=False)


@mcp.tool()
def ziweihui_verify(token: str, actor: str = "") -> str:
    """验讳：验讳即销，一讳一用；未赐或已焚即拒。全部留痕（只记指纹）。"""
    gate = Ziweihui()
    return json.dumps(gate.verify(token, actor=actor or None), ensure_ascii=False)


@mcp.tool()
def ziweihui_audit(action: str = "") -> str:
    """巡衡：审计台账全量可查，只含指纹不含明文讳值。action 可选过滤 grant/verify_pass/verify_reject。"""
    gate = Ziweihui()
    return json.dumps(gate.audit(action or None), ensure_ascii=False)


def cli() -> None:
    mcp.run(transport="stdio")


if __name__ == "__main__":
    cli()
