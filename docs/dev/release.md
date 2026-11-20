# 发布流程

## 目录

- [适用条件与原则](#适用条件与原则)
- [交付物与版本约定](#交付物与版本约定)
- [发布步骤](#发布步骤)
- [失败与重试](#失败与重试)

## 适用条件与原则

- 仅在用户明确要求发布指定版本时执行本流程. 单纯修改代码, 本地打包验证或维护文档不触发提交, tag 或远端发布.
- 推送前须满足共享 Git 规则的明确授权要求.
- 下文 `<version>` 和 `<tag>` 为占位符, 执行时替换为已确认版本号和 `v<version>`.
- PowerShell 中逐条检查原生命令退出码, 任一步失败立即停止后续步骤.

## 交付物与版本约定

- 发布方式为本地 Windows x64 打包后通过 GitHub CLI 上传 GitHub Release, 复用 `npm run build:win` 和 `electron-builder.yml`, 不引入额外发布脚本或 GitHub Actions.
- 分支策略: 日常开发在 `develop` 进行, 仅发布时以 `--no-ff` 合并到 `main`, 保留明确的 merge commit. 所有发布产物和 tag 必须对应同一个已验证且已推送的 `main` merge commit; 发布完成后切回 `develop`.
- 版本号以 `package.json` 的 `version` 为准. 使用 `npm version <version> --no-git-tag-version` 同步更新 `package.json` 与 `package-lock.json`, 不手工修改 lockfile, 不让 npm 提前提交或打 tag.
- 用户提供 `X.Y.Z` 或 `vX.Y.Z` 时去掉前导 `v`, 由 npm 校验版本合法性. 支持 SemVer 预发布版本 (如 `X.Y.Z-beta.1`); tag 固定为 `v<version>`, 预发布版本在 GitHub 标记为 prerelease.
- 打包固定传入 `--x64`. `npm run build:win` 已包含一次 `--publish never`, 禁止在命令行再次传入 `--publish never` (重复传入会变成数组并意外触发自动发布). 发布输出目录通过命令行覆盖 `directories.output`, 避免污染默认 `release/`.
- 正式交付物为同一次构建产出的三个文件, 缺一不可:
  - `release/v<version>/HarnessAlign-<version>-setup.exe` (包含 Electron 运行环境的 NSIS 安装包)
  - `release/v<version>/HarnessAlign-<version>-setup.exe.blockmap`
  - `release/v<version>/latest.yml`
- `win-unpacked/` 仅用于本地核验打包结果, 不能只取其中的 `HarnessAlign.exe` 分发; 不上传 `dist/`, `out/`, 整个 `release/` 或用户配置.
- 当前未配置代码签名:
  - `electron-builder.yml` 中 `win.verifyUpdateCodeSignature` 保持 `false` (未签名安装包没有可核对的发行者), 下载完整性由同一次构建的 `latest.yml` sha512 校验. 未来启用代码签名后再改为 `true`.
  - Release Notes 需注明实际签名状态, 提醒未签名安装包可能触发 Windows 安全提示. 不在仓库或 Release Notes 中保存签名凭据.
- 安装版通过 `electron-updater` 跟随 `SnowyLake/HarnessAlign` 最新正式版 (`app-update.yml` 在打包时写入). 早于自动更新功能的旧安装版需手动安装一次新版.

## 发布步骤

1. 读取共享 Git 规则, 检查 `git status --short --branch`, `git remote -v` 和 `gh auth status`, 确认当前分支为 `develop`, 目标远端为本仓库的 `origin`. 执行 `git fetch origin --tags` 刷新远端状态, 区分本次改动与用户已有改动; 若远端存在本地未包含提交, 按 Git 规则停止并报告, 不自动 pull, rebase 或合并.
2. 确认本地与远端均不存在目标 tag, 并通过 `gh release view <tag>` 确认不存在同名 Release (含草稿). 仅明确的 "不存在" 结果可继续; 网络或权限错误不得视为不存在. 在 `develop` 按主题提交并推送本次发布涉及的源码, 脚本, 文档和资源改动, 不混入无关修改或生成产物.
3. 在 `develop` 执行 `npm version <version> --no-git-tag-version`, 确认 `package.json`, `package-lock.json` 顶层及 `packages[""].version` 一致. 将两个版本文件以 `upgrade: <version>` 单独提交并推送. 若版本已经一致, 保留现状, 不使用 `--allow-same-version` 制造空提交.
4. 再次确认工作区干净, `develop` 与 `origin/develop` 同步, 且目标 tag 与 Release 尚不存在. 执行 `git switch main`, 确认工作区干净且 `main` 与 `origin/main` 同步后, 执行 `git merge --no-ff develop -m "feat: 合并 develop 以发布 v<version>"`. 遇冲突立即停止并报告.
5. 推送 `main`, 确认远端 `main` 指向该 merge commit, 并记录 `git rev-parse HEAD` 作为本次发布 commit.
6. 在 Windows 上确认 Node 24 与 npm 11, 依次执行以下命令 (`build:win` 已包含 `npm run build`, 无需重复执行). 依赖或 Electron / NSIS 下载失败必须解决后重跑, 不可跳过验证:

   ```powershell
   npm ci
   npm run verify
   npm run build:win -- --x64 --config.directories.output=release/v<version>
   ```

7. 核验本次构建生成了非空的 `release/v<version>/HarnessAlign-<version>-setup.exe`, `release/v<version>/HarnessAlign-<version>-setup.exe.blockmap`, `release/v<version>/latest.yml`, `release/v<version>/win-unpacked/HarnessAlign.exe` 和 `release/v<version>/win-unpacked/resources/app.asar`. 核对 `latest.yml` 中的 `version` 与 `path`, 以及打包后应用的版本与目标一致, 不以旧产物代替本次构建成功. 干净环境安装/升级/卸载测试为可选验证; 不在开发机真实用户目录执行 Setup 作为发布测试, 不把未执行的测试报告为通过.
8. 对比上一个已发布 tag 到本次发布 commit 的实际 diff (首次发布则依据当前功能), 由 AI 归纳合并同类改动, 编写面向用户的 Markdown Release Notes, 剔除纯发布, 格式化与内部维护噪声. 不直接粘贴 commit 列表, 不使用 `--generate-notes`, 不写入 diff 未证实的功能. 将说明保存到 `.agent-sessions/<YYYYMMDD>-release-v<version>/release-notes.md`, 并交代 Windows x64 安装包及当前签名状态.
9. 再次确认工作区干净, HEAD 仍为已验证的 `main` merge commit, 且远端 `main` 指向该 commit. 创建 annotated tag 并仅推送该 tag (不使用 `git push --tags`):

   ```powershell
   git tag -a v<version> -m "Harness Align v<version>"
   git push origin v<version>
   ```

10. 使用显式产物路径和 Release Notes 创建 Release (`--verify-tag` 要求远端 tag 已存在). 正式版使用以下命令; 预发布版额外追加 `--prerelease --latest=false`:

    ```powershell
    gh release create v<version> `
      "release/v<version>/HarnessAlign-<version>-setup.exe" `
      "release/v<version>/HarnessAlign-<version>-setup.exe.blockmap" `
      "release/v<version>/latest.yml" `
      --title "Harness Align v<version>" `
      --notes-file ".agent-sessions/<YYYYMMDD>-release-v<version>/release-notes.md" `
      --verify-tag
    ```

11. 使用 `gh release view v<version> --json url,tagName,isDraft,isPrerelease,assets` 核对 Release URL, tag, 发布状态以及三个附件的名称与大小. 将远端安装包下载至本次会话目录, 使用 `Get-FileHash -Algorithm SHA256` 与本地产物逐一比对. 确认 tag 指向已验证的 merge commit, `main` 与 `origin/main` 同步且工作区干净.
12. 核验通过后执行 `git switch develop` 切回开发分支, 确认工作区干净且 `develop` 与 `origin/develop` 同步, 再报告发布结果与 Release 链接.

## 失败与重试

- 验证或打包失败时禁止创建 tag 或 Release; 不得通过修改测试, 关闭安全检查或屏蔽真实错误换取通过.
- tag 或 Release 已存在时停止并报告状态, 不覆盖或移动 tag. 仅在用户明确同意后使用 `gh release upload --clobber` 替换附件.
- push 被 non-fast-forward 拒绝时遵守共享 Git 规则, 不 force push, 不自动删除已推送 tag 或撤销已公开 Release.
- 若 tag 已推送但 Release 创建或附件上传失败, 先查询远端实际状态, 确认 tag commit 与安装包来源一致后再补齐缺失步骤; 不盲目重复创建 Release, 也不把基于后续源码重建的包上传到旧 tag.
- 修改发布命令前核对已安装版本的 CLI 帮助与官方文档: [npm version](https://docs.npmjs.com/cli/v11/commands/npm-version/), [electron-builder CLI](https://www.electron.build/cli/) 和 [gh release create](https://cli.github.com/manual/gh_release_create).
