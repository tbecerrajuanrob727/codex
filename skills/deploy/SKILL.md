---
name: deploy
description: 将 go-tunnel 的客户端文件及 .github 上传到本地 GH_PAT 所属账号的 gost 仓库，按需 fork 上游。用于部署或更新这套隧道客户端。
---

# 部署 gost

使用随 skill 附带的 `scripts/deploy.py`，需要 Python 3.10+。脚本直接调用 GitHub.com API。

上传范围固定为项目根目录的 `client.go`、`client.yaml`、`common.go`、`go.mod`、`go.sum`，以及 `.github` 内全部普通文件。脚本读取项目根目录的 `GH_PAT` 文件，调用 `/user` 确定目标账号，并使用该令牌上传文件。工作流自身通过内置 `GITHUB_TOKEN` 鉴权。

## 执行

将下列命令的脚本路径替换为本 skill 内脚本的绝对路径，`--source` 明确指定用户要部署的项目目录：

```powershell
python <skill-dir>/scripts/deploy.py --source D:/workspace/go-tunnel --dry-run
python <skill-dir>/scripts/deploy.py --source D:/workspace/go-tunnel
```

部署前先检查并优先使用本机已有的 Python，不要为了这个无额外依赖的脚本默认创建或配置新环境。用 PowerShell 定位解释器：

```powershell
Get-Command python, py -ErrorAction SilentlyContinue | Select-Object Name, Source
```

此脚本仅使用 Python 标准库。不要把 Python 环境配置或安装工具作为部署的默认前置步骤；必须先用上面的 PowerShell 命令检查本机解释器。若找到 `python`，运行 `python --version`；否则使用 `py --version`。版本为 3.10+ 时直接运行上面的 dry-run，通过后再部署。只有确认本机没有解释器或版本过低时，才配置/安装 Python。

若确实需要配置工具但它无响应或返回 `cancelled`，不要据此声称用户取消，不要连续重试同一个卡住的调用；如实说明工具未完成、部署脚本尚未运行及远端尚未修改。版本无法确认时停止，不要猜测部署状态。

`--dry-run` 只校验本地文件并列出清单，不访问网络，令牌缺失或为空时仍可预览。实际部署前需有效的 `GH_PAT`。不要输出令牌、把令牌放进命令参数，或从 Git remote、其他已登录账号替代读取。若文件为空，完成工具和本地检查后告知用户在本机填写，无需让用户在聊天中发送令牌。

目标仓库已存在时直接更新。若不存在，按用户已选定的默认来源 `go-gost/gost` fork 为其个人账号下的 `gost`；用户要求其他来源时通过 `--upstream OWNER/REPO` 覆盖。用户已明确要求部署时，可直接执行其授权范围内的上传，无需重复确认。

脚本向目标默认分支创建单次提交，信息精确为 `Add files via upload`。按路径更新上传清单里的文件，保留远端其余文件。文件内容完全相同时跳过提交。分支更新使用 fast-forward。并发更新、权限不足或网络失败时报错并停止，已完成的 fork 可能保留。先检查输出和远端状态，再决定是否重跑。

部署结束检查脚本输出的仓库、分支和提交验证结果，再报告成功。`ci.yml` 通过 `workflow_dispatch` 启动，按用户要求触发并验证运行结果。新 fork 的 Actions 可能需要启用。定时任务是否成功触发以实际运行记录为准。

令牌须有权访问目标仓库并写入内容和工作流。权限不足时按 GitHub 的具体错误补齐权限；不要擅自切换账号或放宽仓库设置。

API 行为参考：[fork](https://docs.github.com/en/rest/repos/forks#create-a-fork)、[Git trees](https://docs.github.com/en/rest/git/trees#create-a-tree)、[更新引用](https://docs.github.com/en/rest/git/refs#update-a-reference)。
