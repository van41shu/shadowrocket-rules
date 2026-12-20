# shadowrocket-rules 仓库维护规则

本仓库用于管理 GitHub 账号 `van41shu` 下的 Shadowrocket（小火箭）自定义 `RULE-SET` 规则集。

## 1. Git 与 GitHub 账号规则

- 本仓库归属 `van41shu/shadowrocket-rules`，已在 `.git/config` 中单独配置局部提交身份与专属凭据助手（自动读取 `gh auth token --user van41shu`）。
- 日常修改直接执行 `git add` / `git commit` / `git push` 即可。
- **禁止**执行 `gh auth switch` 改变全局活跃账号（全局保持 `van14shu`）。
- 若需在本仓库执行 `gh` 命令（如 `gh repo view`、`gh api`），在单条命令前临时注入：`GH_TOKEN=$(gh auth token --user van41shu) gh ...`。

## 2. 规则集编写规范（`rules/*.list`）

- 写入规则前必须**去重**。
- **不要**在 `.list` 文件中填写末尾策略名（如 `PROXY`、`DIRECT`、`REJECT` 或节点名），策略在小火箭导入 `RULE-SET` 时统一指定。
- `IP-CIDR` / `IP-CIDR6` 规则保留 `,no-resolve`，避免触发不必要的本地 DNS 解析。

## 3. 推送后必做流程（刷新缓存 & 输出链接）

每次修改并推送规则集到 `main` 分支后，必须按顺序完成以下操作：

1. **主动刷新 jsDelivr CDN 缓存**，并校验最新线上内容：
   ```bash
   curl -fsSL https://purge.jsdelivr.net/gh/van41shu/shadowrocket-rules@main/rules/custom.list
   ```
   （若修改的是其他 `rules/<name>.list`，路径相应替换。）
2. **在最终回复中固定给出以下三个链接**：
   - **GitHub Raw**：`https://raw.githubusercontent.com/van41shu/shadowrocket-rules/main/rules/custom.list`
   - **jsDelivr CDN**：`https://cdn.jsdelivr.net/gh/van41shu/shadowrocket-rules@main/rules/custom.list`
   - **jsDelivr 刷新缓存**：`https://purge.jsdelivr.net/gh/van41shu/shadowrocket-rules@main/rules/custom.list`
   （若修改的是其他 `rules/<name>.list`，路径相应替换。）
