## Project guidance (Codex)

- `_worker.js` 是 Worker 入口，`protocol.wasm` 由 `wrangler.toml` 的 CompiledWasm 规则加载。
- 在仓库根目录运行 `npx wrangler deploy --dry-run` 检查打包。生产认证信息通过 Workers Secrets 配置，免费套餐使用默认 CPU 限额。
