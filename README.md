# opensource-preflight

开源发布前的综合飞行检查。一次扫描覆盖 6 个维度：密钥泄露、个人信息、内部引用、许可证合规、开源规范文件、Git 历史。

A comprehensive pre-open-source-release flight check. One scan covers 6 dimensions: secret leaks, PII, internal references, license compliance, standard files, and Git history.

## 安装 / Installation

```bash
npx skills add dragonking-T/opensource-preflight@opensource-preflight -g -y
```

## 使用 / Usage

在 Claude Code 中调用 / Invoke in Claude Code:

```
/opensource-preflight
/opensource-preflight --mode quick
/opensource-preflight --mode strict
/opensource-preflight --scope diff
/opensource-preflight --scope staged
/opensource-preflight --output json
```

## 扫描层 / Scan Layers

| 层 / Layer | 内容 / Content | quick | standard | strict |
|----|------|-------|----------|--------|
| 1 | 密钥与凭证 / Secrets & Credentials | O | O | O |
| 2 | 个人信息与本机路径 / PII & Local Paths | O | O | O |
| 3 | 内部引用与 Docker/CI / Internal Refs & Docker/CI | O | O | O |
| 4 | 许可证合规 / License Compliance | - | O | O |
| 5 | 开源规范文件 / OSS Standard Files | - | O | O |
| 6 | Git 历史 / Git History | - | 最近50次 / Last 50 | 全部 / All |

## 扫描范围 / Scan Scope

| 范围 / Scope | 扫描文件 / Files Scanned | 典型场景 / Use Case |
|---|---|---|
| `full`（默认 / default） | 全仓库 / Entire repo | 首次开源前全量扫描 / Full pre-release scan |
| `diff` | `git diff` 变更文件 / Changed files | Ship/CI 增量检查 / Incremental check. 支持 ref：`--scope diff HEAD~3` |
| `staged` | `git diff --cached` 暂存文件 / Staged files | Pre-commit hook |

当 scope 为 `diff`/`staged` 时，第 1-3 层仅扫描变更文件；第 4-5 层仍按全仓库检查；第 6 层跳过。

When scope is `diff`/`staged`, layers 1-3 scan only changed files; layers 4-5 still check repo-wide; layer 6 is skipped.

## 输出格式 / Output Formats

| 格式 / Format | 文件 / File | 用途 / Purpose |
|---|---|---|
| `terminal` (默认 / default) | 无 / None | 终端摘要 / Terminal summary |
| `markdown` | `opensource-preflight-report.md` | 人类可读的完整报告 / Human-readable full report |
| `json` | `opensource-preflight-report.json` | 程序化消费（CI/CD、其他工具） / Programmatic use (CI/CD, other tools) |
| `all` | 两者 / Both | 同时生成 / Generate both |

## 基线机制 / Baseline

已审查的发现可标记为 accepted，后续扫描不再报告。基线文件：`.opensource-preflight-baseline.json`。

Reviewed findings can be marked as accepted and won't be reported in future scans. Baseline file: `.opensource-preflight-baseline.json`.

- CRITICAL 级别不可添加到基线 / CRITICAL findings cannot be baselined
- 基线条目基于内容指纹，行号变化不影响匹配 / Baseline entries use content fingerprints, unaffected by line number changes
- 文件删除或内容大幅变更后，对应条目自动失效 / Entries auto-expire when files are deleted or content changes significantly

## 扫描模式 / Scan Modes

- **quick** — 快速扫描，仅检测密钥、PII（含本机路径）和内部引用（含 Docker/CI）（第 1-3 层）。适合日常开发中的快速检查。
  Fast scan covering only secrets, PII (including local paths), and internal references (including Docker/CI) (layers 1-3). Suitable for quick checks during daily development.

- **standard**（默认 / default）— 标准扫描，覆盖全部 6 层，Git 历史扫描最近 50 次提交。
  Standard scan covering all 6 layers with Git history limited to the last 50 commits.

- **strict** — 严格扫描，覆盖全部 6 层，Git 历史扫描全部提交，规范文件要求更高。
  Strict scan covering all 6 layers with full Git history and stricter requirements for standard files.

## 工具集成 / Tool Integration

本工具采用混合扫描策略 / This tool uses a hybrid scanning strategy:

- **有外部工具时 / When external tools are available:** 优先使用 [gitleaks](https://github.com/gitleaks/gitleaks) 和 [trufflehog](https://github.com/trufflesecurity/trufflehog) 进行高精度扫描。
  Prioritizes gitleaks and trufflehog for high-accuracy scanning.

- **无外部工具时 / When no external tools are available:** 使用 Claude 原生 grep/glob 正则扫描 + AI 上下文分析，零依赖即可运行。
  Falls back to Claude's native grep/glob regex scanning + AI context analysis. Zero dependencies required.

## 配置 / Configuration

在项目根目录创建 `.opensource-preflight.yml` 进行自定义配置。
Create `.opensource-preflight.yml` in the project root for custom configuration.

参见 / See: [`.opensource-preflight.example.yml`](.opensource-preflight.example.yml)

```yaml
mode: standard          # quick / standard / strict
scope: full             # full / diff / staged
output: terminal        # terminal / json / markdown / all
exclude:
  - node_modules
  - vendor
internal_domains:       # 你公司的内网域名 / Your company's internal domains
  - mycompany.internal
allowed_emails:         # 允许出现的邮箱 / Allowed emails
  - oss-team@mycompany.com
allowed_paths:          # 允许的本机路径前缀 / Allowed local path prefixes
  # - /opt/build/
skip_layers:            # 跳过的扫描层 / Layers to skip
  # - history
scan_tests: false       # 是否扫描测试目录 / Whether to scan test directories
baseline: .opensource-preflight-baseline.json
```

## 报告输出 / Report Output

扫描完成后将输出 / After scanning, the tool outputs:

1. **终端摘要 / Terminal Summary** — 按严重等级分类的问题列表和总体结论。
   A categorized issue list by severity and overall verdict.

2. **完整报告文件 / Full Report File** — 生成 `opensource-preflight-report.md`，包含每层的详细发现和修复建议。
   Generates `opensource-preflight-report.md` with detailed findings and fix suggestions per layer.

3. **JSON 报告 / JSON Report** — 生成 `opensource-preflight-report.json`，供 CI/CD 和其他工具程序化消费。
   Generates `opensource-preflight-report.json` for programmatic consumption by CI/CD and other tools.

4. **自动修复建议 / Auto-fix Suggestions** — 对 CRITICAL/HIGH 问题提供修复方案，安全操作可自动执行。
   Provides fix plans for CRITICAL/HIGH issues. Safe operations can be auto-applied with user confirmation.

## 严重等级 / Severity Levels

| 等级 / Level | 含义 / Meaning | 结论影响 / Verdict Impact |
|------|------|----------|
| CRITICAL | 必须修复才能开源 / Must fix before open-sourcing | not_ready |
| HIGH | 强烈建议修复 / Strongly recommended to fix | needs_review |
| MEDIUM | 建议修复 / Recommended to fix | ready_with_suggestions |
| LOW | 可选优化 / Optional improvement | ready |

## 免责声明 / Disclaimer

本工具仅作为辅助扫描工具，扫描结果不构成专业的法律或安全建议。详见 [DISCLAIMER.md](DISCLAIMER.md)。

This tool is provided as an assistive scanning tool only. Scan results do not constitute professional legal or security advice. See [DISCLAIMER.md](DISCLAIMER.md) for details.

## 贡献 / Contributing

欢迎贡献！请阅读 [CONTRIBUTING.md](CONTRIBUTING.md) 了解如何参与。

Contributions welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details.

## 许可证 / License

[MIT](LICENSE)
