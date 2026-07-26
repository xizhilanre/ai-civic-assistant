# Git 团队协作规范

> 适用团队：两人协作开发 | 最后更新：2026-07-25

---

## 一、分支策略

采用 **简化版 Git Flow**，避免过度复杂，适合两人团队。

### 1.1 分支类型

| 分支类型            | 命名格式                | 说明                   | 生命周期           |
| ------------------- | ----------------------- | ---------------------- | ------------------ |
| `main`              | —                       | 主分支，**始终可部署** | 永久               |
| `dev`               | —                       | 开发集成分支           | 永久               |
| `feature/<功能名>`  | `feature/policy-search` | 功能开发分支           | 合入 dev 后删除    |
| `fix/<问题名>`      | `fix/login-error`       | 修复 bug 分支          | 合入目标分支后删除 |
| `docs/<内容>`       | `docs/api-guide`        | 文档更新分支           | 合入目标分支后删除 |
| `release/v<版本号>` | `release/v0.2.0`        | 发布准备分支           | 合入 main 后删除   |

### 1.2 分支流向

```
feature/* ──→ dev ──→ main
   ↑           ↑
 fix/* ────────┘
```

**规则**：

- **feature/fix** 从 `dev` 拉出，开发完成后合回 `dev`
- **hotfix**（线上紧急修复）从 `main` 拉出，修完同时合入 `main` 和 `dev`
- **release** 从 `dev` 拉出，最终合入 `main` 并打 Tag，同时反向合入 `dev`

### 1.3 分支命名细则

```
feature/<简短功能名>      例: feature/ai-chat
fix/<简短问题描述>        例: fix/token-expired
docs/<文档内容>          例: docs/setup-guide
release/v<主.次.修订>     例: release/v0.1.0
```

- 全小写英文，单词用 `-` 连接
- 功能名简洁明了，不超过 3-4 个单词

---

## 二、工作流程

### 2.1 日常开发流程

```bash
# 1. 开始一个新功能
git checkout dev
git pull origin dev
git checkout -b feature/xxx

# 2. 开发中，小步提交
git add -A
git commit -m "feat: xxxx"

# 3. 开发完成，推送前先同步 dev
git checkout dev
git pull origin dev
git checkout feature/xxx
git merge dev          # 或 git rebase dev（推荐）

# 4. 解决冲突后推送
git push origin feature/xxx

# 5. 在 GitHub 创建 Pull Request → 合入 dev

# 6. 合入后删除本地和远程功能分支
git branch -d feature/xxx
git push origin --delete feature/xxx
```

### 2.2 发布流程

```bash
# 1. dev 稳定后，拉 release 分支
git checkout dev
git checkout -b release/v0.1.0

# 2. 在 release 分支上做最后的修修补补（只改 bug，不加功能）

# 3. 合入 main 并打 Tag
git checkout main
git merge release/v0.1.0
git tag -a v0.1.0 -m "首个 MVP 版本"
git push origin main --tags

# 4. 反向合入 dev（确保 dev 包含 release 上的修复）
git checkout dev
git merge release/v0.1.0
git push origin dev

# 5. 删除 release 分支
git branch -d release/v0.1.0
```

---

## 三、提交信息规范

采用 **Conventional Commits** 格式：

```
<type>(<scope>): <简短描述>

<详细说明（可选）>
```

### 3.1 Type 类型

| Type       | 说明                    | 示例                                 |
| ---------- | ----------------------- | ------------------------------------ |
| `feat`     | 新功能                  | `feat(chat): 添加AI对话模块`         |
| `fix`      | Bug 修复                | `fix(auth): 修复token过期未刷新问题` |
| `docs`     | 文档更新                | `docs: 更新Git协作规范`              |
| `style`    | 格式调整（不影响逻辑）  | `style: 统一缩进为2空格`             |
| `refactor` | 重构（不增功能不修bug） | `refactor(api): 抽取公共请求拦截器`  |
| `perf`     | 性能优化                | `perf(search): 优化检索响应速度`     |
| `test`     | 测试相关                | `test: 添加对话模块单元测试`         |
| `chore`    | 构建/工具/依赖          | `chore: 添加 ESLint 配置`            |

### 3.2 提交粒度

- **一次提交只做一件事**
- 提交信息用**中文或英文**均可，但要统一风格（建议英文 type + 中文描述）
- 避免 `WIP` 提交合入 `dev`，可以用 `git stash` 暂存
- **禁止提交**：`node_modules`、`.env`、IDE 个人配置、构建产物

### 3.3 好的提交 vs 不好的提交

```
✅ feat(chat): 添加多轮对话上下文管理
✅ fix(search): 修复特殊字符搜索异常
✅ docs: 添加项目初始配置说明
✅ refactor(api): 统一错误码返回格式

❌ update
❌ 修了个bug
❌ 改了改
❌ fix bug & add feature & update doc  ← 一次做了太多事
```

---

## 四、Pull Request 规范

两人团队中，**任何代码都不能直接 push 到 `main` 或 `dev`**，必须走 PR。

### 4.1 PR 标题

与 commit 格式一致：`feat(scope): 描述`

### 4.2 PR 描述模板

```markdown
## 变更说明

简要描述本次 PR 做了什么

## 变更类型

- [ ] 新功能
- [ ] Bug修复
- [ ] 文档更新
- [ ] 重构

## 测试情况

- [ ] 本地测试通过
- [ ] 无新增报错

## 截图/录屏（如有UI变更）

（粘贴截图地址）
```

### 4.3 Code Review 规则

- **必须**另一个人 Review 并 Approve 后才能合入
- Review 关注点：逻辑正确性、代码可读性、是否有潜在 bug、是否符合项目规范
- 看到什么问题直接在 PR 里 Comment，**对事不对人**
- 小的建议可以标注 `nit:`（nitpick，小挑剔），作者可以选择性采纳

---

## 五、冲突处理

```
两个人改了同一个文件 → 出现冲突
```

### 5.1 预防优先

- 拉新分支前**先 pull 最新 dev**
- 尽量**不在同一个文件上同时工作**
- 如果有重叠工作，**先沟通再开工**
- 功能分支的生命周期尽量短，**不要超过 2-3 天**

### 5.2 冲突解决流程

```bash
# 当前在 feature/xxx，准备合入 dev
git checkout dev && git pull origin dev
git checkout feature/xxx
git merge dev

# 如果有冲突，VS Code 会高亮显示
# 1. 和搭档沟通，确认保留谁的改动（或整合两边）
# 2. 手动解决，删除 <<<<< ===== >>>>> 标记
# 3. 确认代码正确
git add .
git commit -m "chore: 解决与dev的合并冲突"
```

---

## 六、禁止事项 🚫

| 禁止操作                           | 原因                            |
| ---------------------------------- | ------------------------------- |
| `git push --force` 到 `main`/`dev` | 会覆盖队友的提交                |
| 直接 push 到 `main`/`dev`          | 绕过 Review，失去质量保障       |
| 提交 `node_modules`、`.env`        | 泄露密钥、仓库臃肿              |
| 大文件提交（>10MB 二进制）         | 拖慢仓库，用 Git LFS 或外部存储 |
| 分支长期不合并（>3天）             | 冲突累积，合并地狱              |
| commit 中包含 TODO 却不跟进        | 要么做完要么提 Issue            |

---

## 七、两人团队的好习惯

1. **每天开工前** `git pull origin dev`，确保本地是最新的
2. **收工前 push** 你当天的分支（即便没做完），防止电脑意外丢失代码
3. **一个分支一个功能**，不要在一个分支里混多个不相关的改动
4. **善用 Issue**：大功能先在 GitHub Issue 里讨论清楚，再动手写代码
5. **善用 Projects**：可以用 GitHub Projects 看板管理任务进度
6. **多做沟通**：两人团队最大的优势就是沟通成本低，有问题直接聊，别闷头写

---

## 八、快速参考卡片

```
开新功能:  git checkout dev && git pull && git checkout -b feature/xxx
提交代码:  git add -A && git commit -m "feat(xxx): 做了什么"
推送分支:  git push origin feature/xxx
同步 dev:  git checkout dev && git pull && git checkout feature/xxx && git merge dev
打版本:    git tag -a v0.1.0 -m "版本说明" && git push origin --tags
```

---

> 📝 这份规范不是一成不变的，在协作过程中遇到不顺的地方，随时沟通调整。规范是为效率服务的，不是用来束缚人的。
