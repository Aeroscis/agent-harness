# agent-harness

存放 agent skills 的仓库：`skills/<name>/SKILL.md` 是每个 skill 的源。自研 skill 提交入库；
第三方 skill 以 `_ext-` 前缀放在同一目录但不提交（见 `.gitignore`）。

部署两条路：`link_skills.ps1` 把 `%USERPROFILE%\.agents\skills` 做成指向本仓库 `skills/` 的
junction（主用法，只有一份文件）；`deploy_skills.py` 复制同步到 `~/.agents/skills`（目标必须是
真实副本或要同步到别的位置时用）。

## 分支与发版

日常开发在 `develop` 分支进行，不直接向 `main` 提交。

- `develop`：开发分支。所有改动先提交到这里。
- `main`：发版分支。只接受从 `develop` 合并过来的提交，tag 只在 `main` 上打。
- 发版步骤：把 `develop` 合并到 `main`，在 `main` 上打 tag，然后推送 `main` 与 tag。
