# 修改记录（data.md）

> 规范：每次修改记录「修改时间、修改位置、修改原因、修改的大致内容」。

---

## 2026-07-08 18:27 — 项目初始化与发布准备

| 字段 | 内容 |
|---|---|
| 修改时间 | 2026-07-08 18:27 (GMT+8) |
| 修改位置 | `C:\Users\lyh\Desktop\大创\skills\` 根目录及子目录 |
| 修改原因 | 用户需要将 skills 传到 GitHub 并安装到 WorkBuddy 用户级目录；按用户规范要求补充项目文档与修改记录 |
| 修改的大致内容 | 1) 新增 `.gitignore`（排除 `.workbuddy/memory/` 个人记忆与系统临时文件）；<br>2) 初始化 git 仓库（分支 `main`）并提交首个 commit，含 SKILL 包、HTML 演示页、JSON 数据；<br>3) 将 `prob-dist-viz` skill 复制到用户级目录 `C:\Users\lyh\.workbuddy\skills\prob-dist-viz\`；<br>4) 新增 `README.md`（项目文档 + 接口文档）；<br>5) 新增 `data.md`（本修改记录）。 |

### 待完成（依赖 GitHub 凭证）
| 字段 | 内容 |
|---|---|
| 修改时间 | 待定 |
| 修改位置 | GitHub 远程仓库（新建） |
| 修改原因 | gh CLI 下载被沙箱网络拦截（GitHub release CDN 连接重置），需用户凭证创建仓库并 `git push` |
| 修改的大致内容 | 新建 GitHub 仓库并推送本地 main 分支；需用户提供 PAT 或手动建仓后给 URL |
