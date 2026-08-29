---
name: git-commit
description: "使用 /git-commit 检查当前 Git 变更，按正确顺序提交主仓库和递归 submodule；有远程仓库则提交后自动 push，无远程仓库则只 commit，并根据实际 diff 生成简短、准确的 commit message。适用于 Obsidian Git 无法提交 submodule 变更的场景。"
argument-hint: "可选：指定提交范围、message 偏好或是否拆分提交"
user-invocable: true
---

# 提交 Git 变更

## 适用场景

当用户要求执行 `/git-commit`、根据当前变更生成 commit message、提交知识库变更，或处理包含 Git submodule 的仓库提交时使用。

## 目标与边界

- 对每个待处理仓库先检查 remote：已关联 remote 的仓库在 commit 成功后自动执行 `push`；没有 remote 的仓库只执行 commit。除按此规则执行的 `push` 外，不执行 `pull`、`reset`、`checkout`、`rebase`、`merge` 或自动 `stash`。
- 主仓库中的 submodule 只是一个 gitlink；在主仓库执行 `git add` 不能提交 submodule 内部文件，必须先在 submodule 自己的仓库中创建 commit，再在上层仓库提交新的 SHA 指针。
- 必须按最深层 submodule 到主仓库的顺序处理：子仓库 commit 成功后，才能提交引用它的新 SHA 的父仓库；需要 push 的仓库也必须按此顺序逐层 push。
- 默认把当前仓库中所有非 ignored 的变更作为候选，包括已暂存、未暂存、删除和未跟踪文件。发现明显无关变更、疑似凭据或用户未授权的范围时，先暂停并请求范围，不要擅自打包。
- 不使用 `--no-verify` 或 `--force` 绕过保护，不修改用户已有 commit，不自动创建或切换分支。对已关联 remote 的仓库，push 前确认当前分支和 remote/upstream 可用；缺失或无法确定 push 目标时先暂停，不擅自创建 upstream。

## 流程

1. 从工作区根目录确认当前仓库和整体状态：

   ```sh
   git rev-parse --show-toplevel
   git status --short --branch --ignore-submodules=none
   git submodule status --recursive
   git diff --submodule=log --stat
   ```

   若不在 superproject 根目录，先切换到 `git rev-parse --show-toplevel` 返回的目录。记录每个 submodule 的路径、当前分支和是否有 `+`、`-`、`U` 状态。

2. 递归发现所有 submodule，并按路径层级从深到浅处理。可用以下命令获取路径：

   ```sh
   git submodule foreach --recursive 'printf "%s\n" "$displaypath"'
   ```

   对每个仓库分别检查：

   ```sh
   git -C <repo> status --short --branch
   git -C <repo> diff --stat
   git -C <repo> diff --cached --stat
   git -C <repo> ls-files --others --exclude-standard
   ```

   阅读已暂存和未暂存 diff；对未跟踪文件按需读取内容。检查是否存在冲突标记（如 `UU`、`AA`、`DD`、`AU`、`UA`、`DU`）。如果仓库是 detached HEAD，先暂停并报告，不要自行切换分支。

3. 为每个确实有变更的仓库生成独立的短 message。优先沿用仓库已有风格，通常使用不超过 72 个字符的：

   ```text
   <type>: <简短、具体的祈使式摘要>
   ```

   `type` 应由实际变更决定，例如 `fix`、`feat`、`docs` 或 `chore`。不要使用无信息量的 `update`、`changes` 或只写 submodule SHA。若上层仓库只记录 submodule 指针变化，message 应说明被更新的内容或 submodule，例如 `chore: update wiki submodule pointers`。

4. 在最深层 submodule 中先提交，再逐层向上处理；每个仓库都依据其 remote 状态决定是否在 commit 成功后立即 push：
   - 仅在审阅范围和 diff 后，在当前仓库根目录执行 `git add -A`；该命令只作用于当前仓库。
   - 执行 `git diff --cached --check`，确认没有空白错误，并再次检查暂存统计。
   - 使用生成的 message 执行 `git commit -m "<message>"`，不绕过 hooks。
   - 提交成功后记录 commit SHA，并确认该仓库的 `git status --short --branch`。
   - 如果该仓库已关联 remote，执行不带 force 的 `git push`，确认远端接受后再继续；push 失败时停止，不处理上层仓库。
   - 若仓库只因更深层 submodule 的 SHA 改变而变脏，也要在该层暂存 gitlink 并创建自己的 commit。
   - 若仓库已关联 remote，且工作树干净但父仓库指向该仓库尚未上传的 commit，只在确认该 commit 属于本次变更后 push；不要把无关的本地提交一并上传。

5. 所有子仓库的 commit 成功后，再处理父仓库；需要 push 时，所有子仓库的 push 也必须成功后再处理父仓库：
   - 重新检查父仓库状态，确认 submodule 路径指向刚创建的 commit。
   - 将父仓库自身变更和更新后的 submodule gitlink 一起审阅、暂存并提交；如果两者明显属于不同主题，应拆成清晰的独立 commit。
   - 父仓库 commit 的 message 描述内容变化，不把内部 SHA 当作摘要。
   - 若父仓库已关联 remote，父仓库 commit 成功后执行不带 force 的 `git push`。

6. 最后验证每一层：

   ```sh
   git status --short --branch --ignore-submodules=none
   git submodule status --recursive
   git submodule foreach --recursive 'git status --short --branch'
   git --no-pager log -1 --oneline
   ```

   预期所有相关仓库工作树干净，submodule 状态没有 `+`、`-` 或 `U`，且父仓库记录的是刚提交的子仓库 SHA。向用户汇报每个仓库的路径、commit SHA、message、remote 状态和 push 结果；无 remote 的仓库明确说明未执行 push。

## 异常处理

- 没有任何变更时直接报告，无需创建空 commit。
- 发现冲突、疑似敏感文件、明显无关变更或 detached HEAD 时停止提交并说明阻塞点。
- 已关联 remote 的仓库若 remote、upstream 或权限检查失败，在开始该仓库 commit 前停止；若子仓库 commit 成功但 push 或上层 commit 失败，不回滚已成功的子仓库 commit，也不继续 push 上层仓库，报告其 SHA、push 状态和错误。
- hook、签名或权限导致 commit 失败时保留现场，报告原始错误，不使用绕过参数重试。
