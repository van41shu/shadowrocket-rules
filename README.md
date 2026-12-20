# shadowrocket-rules

由 GitHub 账号 `van41shu` 管理的 Shadowrocket（小火箭）自定义 `RULE-SET` 规则集仓库。

## 目录结构

```text
.
├── .gitignore
├── README.md
└── rules/
    └── custom.list   # 通用自定义规则集（模板）
```

## 订阅地址

- **GitHub Raw**：
  ```text
  https://raw.githubusercontent.com/van41shu/shadowrocket-rules/main/rules/custom.list
  ```
- **jsDelivr CDN**（国内访问通常更稳定）：
  ```text
  https://cdn.jsdelivr.net/gh/van41shu/shadowrocket-rules@main/rules/custom.list
  ```
- **jsDelivr 刷新缓存**（推送更新后如需立即生效，访问该链接）：
  ```text
  https://purge.jsdelivr.net/gh/van41shu/shadowrocket-rules@main/rules/custom.list
  ```

## 导入小火箭（Shadowrocket）

### 方式一：App 内图形界面添加

1. 打开 Shadowrocket，切换到 **配置** 页面。
2. 点击当前正在使用配置右侧的 **`ⓘ`** → **规则**。
3. 点击右上角 **`+`** 新增规则。
4. **类型** 选择 `RULE-SET`。
5. **策略** 选择该规则集要走的策略（如 `PROXY`、`DIRECT`、`REJECT` 或自定义策略组）。
6. 将上方任意订阅地址填入 **规则集 URL** 栏并保存。
7. 确保该条 `RULE-SET` 规则位于 `GEOIP` / `FINAL` 等兜底规则**之前**。

### 方式二：直接编辑 `.conf` 文件

在 `[Rule]` 段（`GEOIP`、`FINAL` 之前）加入：

```ini
RULE-SET,https://raw.githubusercontent.com/van41shu/shadowrocket-rules/main/rules/custom.list,PROXY
```

如需走直连或拦截，将末尾的 `PROXY` 替换为 `DIRECT` 或 `REJECT`。

## 规则语法速查

> **提示**：`.list` 规则集文件内**不要**写策略名（如 `PROXY` / `DIRECT` / `REJECT`），策略由小火箭引用 `RULE-SET` 时统一指定。

| 类型 | 示例 | 说明 |
| --- | --- | --- |
| `DOMAIN` | `DOMAIN,example.com` | 精确匹配域名 |
| `DOMAIN-SUFFIX` | `DOMAIN-SUFFIX,example.org` | 匹配域名及其所有子域名 |
| `DOMAIN-KEYWORD` | `DOMAIN-KEYWORD,example-keyword` | 匹配包含关键字的域名 |
| `IP-CIDR` | `IP-CIDR,198.51.100.0/24,no-resolve` | 匹配 IPv4 网段，建议加 `no-resolve` 避免不必要的 DNS 解析 |
| `IP-CIDR6` | `IP-CIDR6,2001:db8::/32,no-resolve` | 匹配 IPv6 网段，建议加 `no-resolve` |
| `USER-AGENT` | `USER-AGENT,*ExampleApp*` | 匹配请求 User-Agent（支持通配符） |

## 维护更新

- **网页端直接编辑**：在 GitHub 打开 [`rules/custom.list`](rules/custom.list)，编辑并提交到 `main` 分支即可。
- **本地 Git 推送**：
  ```bash
  git add rules/custom.list
  git commit -m "chore: update custom rules"
  git push
  ```
- 推送后在小火箭中更新规则集（若使用 jsDelivr，可先访问上方 `purge` 链接刷新缓存）。
