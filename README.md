# Secluded 词库开发技能

帮助 Agent 编写、修改和审查 Secluded QQ 机器人词库（`.txt`）。具体语法以变量大全为准；逐项核对函数和参数，不套用业务示例。

## 文件

- `SKILL.md`：工作流程与来源规则。
- `AGENTS.md`：加载和更新检查。
- `references/Secluded变量大全.txt`：唯一语法与函数来源。
- `references/词库校验规范.md`：交付前静态检查清单。
- `SOUL.md`：简短风格约定。
- `meta.json`：技能版本与变量大全 SHA。
- `CHANGELOG.md`：版本变更记录。

旧业务词库示例和管理/娱乐子技能已删除，不属于技能安装内容。

## 安装

```bash
git clone https://github.com/cy-api/secluded-skill.git
```

将仓库放入所用 Agent 框架支持的技能目录，并配置框架加载根目录 `SKILL.md`。安装目录和注册方式由具体框架决定。也可从 GitHub 选择 **Code → Download ZIP** 后按框架文档安装。

## 更新

Git 安装在仓库目录执行 `git pull`；ZIP 安装请下载新包并在替换前备份本地改动。`AGENTS.md` 说明如何比较 `meta.json` 中的版本号和变量大全 SHA；此检查不会自动覆盖文件。

## 验证

写具体功能前检索变量大全及相邻说明。完成后按校验规范静态检查。只有实际在 Secluded 引擎中加载执行过，才标为运行验证。

## 许可

当前仓库根目录没有 `LICENSE` 文件。