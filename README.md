# PAK 助手 · 云端静态站点

> 本仓库只是 **发布产物**（由 `PAK全能助手/build_html.py --out <此目录> --cloud` 生成），源码不在这里。

## 地址

- 入口：https://serein7-lk.github.io/pak-assistant/
- 完整版：https://serein7-lk.github.io/pak-assistant/pak-full.html
- 知识点版：https://serein7-lk.github.io/pak-assistant/pak-kb.html
- OA 版：https://serein7-lk.github.io/pak-assistant/pak-oa.html

## 说明

- 三个 HTML 都是单文件离线应用（数据 gzip+base64 内嵌），打开即用；AI 对话需在「设置」里填网关 Key（内网网关 `http://10.10.4.5:4000/v1`，公网不可达）。
- `oa_snapshot.json`：OA 快照（**不含任何账号密码/凭据**）。`pak-full.html` / `pak-oa.html` 打开时会自动从本仓库的 `oa_snapshot.json` 刷新；采集机每轮采集后覆盖本文件并 push 即可，**不需要重建 HTML**。
- `pak-kb.html` 不含 OA 数据，不注入快照地址。
- ⚠️ 仓库为 public：内容含公司数据（OA 任务/供应商/流程、料号/SAP 物料等），任何拿到链接的人都可下载。
